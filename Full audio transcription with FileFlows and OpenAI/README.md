# 🎙️ Full Audio Transcription with FileFlows and OpenAI

## Description

This is a comprehensive audio transcription solution that combines **n8n**, **FileFlows**, and **OpenAI Whisper API** to transcribe long audio files. The system automatically splits large audio files into manageable segments, transcribes each segment using OpenAI's Whisper API, merges the results, and emails the complete transcription to the user.

**Why FileFlows for splitting?** OpenAI's Whisper API has a **25 MB file size limit**, which equals approximately 20 minutes of audio at standard quality. This is too short for most meetings, conferences, or long-form content. By using FileFlows with FFmpeg to split audio into 15-minute segments, we can:
- Handle audio files of any length (hours-long recordings)
- Stay well under the 25 MB limit per API call
- Process segments in parallel or sequentially
- Maintain high transcription quality across the entire file

This workflow is designed to handle audio files of any length by:
1. Splitting large files into 15-minute segments using FileFlows and FFmpeg
2. Transcribing each segment individually with OpenAI (staying under the 25 MB limit)
3. Merging all transcriptions into a single text file
4. Emailing the result automatically

## Features

- **Web Form Interface**: User-friendly form for file upload and email submission
- **Large File Support**: Handles audio files of any length through intelligent chunking
- **Automated Splitting**: Uses FileFlows and FFmpeg to split audio into 15-minute segments
- **OpenAI Whisper Integration**: High-quality transcription using OpenAI's Whisper API
- **Multi-language Support**: Configured for French, but easily customizable
- **Batch Processing**: Processes segments sequentially with rate limiting
- **Email Delivery**: Automatically sends transcription via email when complete
- **Error Handling**: Comprehensive error notifications at each stage
- **Rate Limit Protection**: Built-in delays to respect API limits

## Architecture

This solution consists of two workflows:

### 1. FileFlows Workflow (`FileFlows - Split audio for n8n.json`)
A FileFlows flow that handles the audio splitting to overcome OpenAI's 25 MB file size limitation:
- Receives audio files from n8n (uploaded in 4 MiB chunks)
- Splits them into 15-minute segments using FFmpeg (well under the 25 MB limit)
- Stores segments in `/media/segments/{filename}/`
- Sends segment information back to n8n via webhook

### 2. n8n Workflow (`n8n - Full audio transcription with FileFlows and OpenAI.json`)
The main orchestration workflow with these stages:
- **Upload Stage**: Web form + chunked file upload to FileFlows
- **Processing Stage**: FileFlows splits audio into segments
- **Transcription Stage**: OpenAI transcribes each segment
- **Delivery Stage**: Merges transcriptions and emails result

## Workflow Steps (n8n)

### Stage 1: File Upload

1. **GET Form** (`formTrigger`)
   - Web form accessible at `/audio-transcription`
   - Accepts MP3 files
   - Requires email address for delivery
   - Returns confirmation message immediately

2. **Configuration** (`set`)
   - Sets global configuration:
     - `chunk_size`: 4 MiB (FileFlows upload chunk size)
     - `fileflows_url`: FileFlows API endpoint
     - `flowUid`: FileFlows workflow identifier

3. **Make 4MiB Chunks** (`code`)
   - Splits uploaded file into 4 MiB chunks
   - Required for FileFlows API upload limits
   - Preserves file metadata and MIME type

4. **Loop Over Chunks** (`splitInBatches`)
   - Iterates through each chunk for upload

5. **Upload Chunk** (`httpRequest`)
   - Uploads each chunk to FileFlows API
   - Endpoint: `/api/library-file/upload`
   - Multipart form-data with chunk metadata

6. **Filter Temporary Files**
   - Removes `.temp` files from results
   - Ensures only complete uploads proceed

### Stage 2: Audio Splitting

7. **If Succeed** (`if`)
   - Checks if file upload completed successfully
   - Routes to splitting or error notification

8. **Split Audio File** (`httpRequest`)
   - Triggers FileFlows workflow via API
   - Endpoint: `/api/library-file/manually-add`
   - Passes callback URL for results
   - Custom variables include `callbackUrl` for webhook resume

9. **Wait** (`wait`)
   - Pauses execution for up to 30 minutes
   - Resumes when FileFlows sends webhook callback
   - Receives segmented audio files

### Stage 3: Transcription

10. **Split Audio** (`code`)
    - Parses binary files from FileFlows response
    - Creates individual items for each audio segment

11. **Loop Over Segments** (`splitInBatches`)
    - Iterates through each 15-minute segment

12. **OpenAI** (`openAi`)
    - Transcribes audio using Whisper API
    - Language: French (`fr`)
    - Retries on failure with 5-second delay
    - Continues on error to process remaining segments

13. **Rate Limit Delay** (`wait`)
    - Adds delay between API calls
    - Prevents rate limit errors

### Stage 4: Delivery

14. **Merge Transcription** (`code`)
    - Combines all segment transcriptions into single text
    - Concatenates text from all segments sequentially

15. **Convert to File** (`convertToFile`)
    - Creates `transcription.txt` file
    - UTF-8 encoding

16. **Send Email with Transcription** (`gmail`)
    - Sends email to user-provided address
    - Attaches transcription file
    - Success notification

### Error Handling

- **Send Error** - Transcription API errors
- **Send Error1** - File splitting errors

## FileFlows Workflow Details

The FileFlows workflow (`FileFlows - Split audio for n8n.json`) contains three nodes:

### 1. Upload Audio File
- Accepts audio file input
- Triggers the splitting process

### 2. Split Segments (Function)
- Uses FFmpeg to split audio into 15-minute (900 second) segments
- Command: `ffmpeg -i input -f segment -segment_time 900 -c copy`
- Saves segments to `/media/segments/{filename}/segment_NNN.mp3`
- Publishes file list via `outputFiles` property

### 3. Send Results to n8n (Function)
- Builds multipart form-data request
- Uploads all segments to n8n callback URL
- Includes metadata: original filename, segment directory, count
- Uses curl with proper MIME types for each file

## Setup Instructions

### Prerequisites

1. **n8n Instance** (self-hosted or cloud)
2. **FileFlows Instance** with FFmpeg installed
3. **OpenAI API Account** with Whisper API access
4. **Gmail Account** (or other email service) for delivery
5. **Network Access** between n8n and FileFlows
6. **Storage** for audio segments (NAS or local storage)

### FileFlows Setup

1. **Import FileFlows Workflow**
   - Open FileFlows UI
   - Go to Flows → Import
   - Import `FileFlows - Split audio for n8n.json`
   - Note the Flow UID (needed for n8n configuration)

2. **Configure Storage**
   - Ensure `/media/segments/` directory exists
   - Set appropriate permissions for FileFlows to write
   - Configure your NAS mount if using network storage

3. **Verify FFmpeg**
   - Ensure FFmpeg is installed and accessible
   - Test: `ffmpeg -version`

### n8n Setup

1. **Import n8n Workflow**
   - Import `n8n - Full audio transcription with FileFlows and OpenAI.json`
   - The workflow will be inactive by default

2. **Configure OpenAI Credentials**
   - Go to Credentials → Add Credential
   - Select "OpenAI API"
   - Enter your OpenAI API key
   - Assign to the `OpenAI` node

3. **Configure Gmail Credentials**
   - Set up Gmail OAuth2 credentials
   - Assign to all Gmail nodes:
     - `Send Email with Transcription`
     - `Send Error`
     - `Send Error1`

4. **Update Configuration Node**
   - Click on `Configuration` node
   - Update these values:
     - `fileflows_url`: Your FileFlows URL (e.g., `http://172.19.0.2:5000`)
     - `flowUid`: The UID from your FileFlows workflow
     - `chunk_size`: Keep at 4194304 (4 MiB) unless FileFlows requires different

5. **Configure Language** (Optional)
   - Click on `OpenAI` node
   - Change `language` parameter if not transcribing French
   - Options: `en`, `es`, `de`, etc.

6. **Activate Workflow**
   - Click "Active" toggle in top-right
   - Note the form URL (e.g., `https://your-n8n.com/form/audio-transcription`)

## Usage

### For End Users

1. Navigate to the form URL: `https://your-n8n.com/form/audio-transcription`
2. Upload your audio file (MP3 format)
3. Enter your email address
4. Click "Submit"
5. You'll receive a confirmation message
6. Wait for email with transcription (typically 2-15 minutes depending on file length)

### Expected Processing Time

- **Upload**: < 1 minute
- **Splitting**: 1-3 minutes (FileFlows)
- **Transcription**: ~1 minute per 15-minute segment
- **Total**: For a 1-hour audio file, expect ~10-15 minutes

## Configuration Details

### Chunk Size (4 MiB)
FileFlows API has upload size limits. The workflow chunks large files into 4 MiB pieces for reliable upload.

### Segment Length (15 minutes)
**The Critical Limitation:** OpenAI Whisper API has a **25 MB file size limit**, which is approximately 20 minutes of audio at standard quality. This is problematic for:
- Long meetings (typically 1-3 hours)
- Conference recordings
- Podcasts and interviews
- Full-length presentations

**Why 15 minutes?** We chose 15-minute segments to:
- **Stay safely under the 25 MB limit** (15 minutes ≈ 18-20 MB for typical MP3)
- **Balance API efficiency**: Fewer segments = fewer API calls = lower cost
- **Maintain quality**: Shorter segments ensure better context preservation
- **Enable reliable processing**: Smaller files are less likely to timeout or fail
- **Allow buffer room**: Different audio qualities/bitrates won't exceed the limit

This segment length handles virtually any audio file length while maintaining optimal transcription quality.

### Rate Limiting
The workflow includes delays between OpenAI API calls to avoid rate limits. Adjust the `Rate Limit Delay` node if needed.

### Language Detection
The workflow is configured for French (`fr`). To change:
- Edit the `OpenAI` node
- Update the `language` option
- Or remove it entirely for auto-detection

## File Structure

```
/media/segments/
└── {original-filename}/
    ├── segment_000.mp3
    ├── segment_001.mp3
    ├── segment_002.mp3
    └── ...
```

## Troubleshooting

### Upload Fails
- Check FileFlows is accessible from n8n
- Verify `fileflows_url` in Configuration node
- Check FileFlows logs for upload errors
- Ensure chunk size matches FileFlows limits

### Splitting Never Completes
- Check FileFlows flow is active
- Verify FFmpeg is installed
- Check `/media/segments/` permissions
- Review FileFlows logs for errors
- Ensure callback URL is accessible from FileFlows

### Transcription Errors
- Verify OpenAI API key is valid
- Check API quota and rate limits
- Ensure segments are valid audio files
- Review segment file sizes (should be < 25 MB)

### No Email Received
- Check Gmail credentials are valid
- Verify email address is correct
- Check spam/junk folders
- Review n8n execution logs

### Rate Limit Errors
- Increase delay in `Rate Limit Delay` node
- Reduce concurrent processing (already set to sequential)
- Check OpenAI API tier and limits

## Customization Ideas

### Support More Audio Formats
- Update form to accept `.m4a`, `.wav`, `.ogg`
- Modify FileFlows to handle different formats
- Update MIME type detection in FileFlows callback

### Add Progress Notifications
- Send email when splitting starts
- Send email when transcription starts
- Include progress percentage

### Store Transcriptions
- Add database storage node
- Save to cloud storage (S3, Google Drive)
- Keep archive of all transcriptions

### Multi-language Support
- Add language selector to form
- Pass language parameter to OpenAI node
- Support language detection

### Speaker Diarization
- Use OpenAI's speaker identification features
- Format transcript with speaker labels
- Require additional API parameters

### Custom Segment Length
- Add form field for segment length
- Pass to FileFlows as variable
- Adjust based on audio quality/file size

## API Endpoints

### FileFlows API

**Upload Chunk**
```
POST /api/library-file/upload
Content-Type: multipart/form-data

fileName: string
chunkNumber: number
totalChunks: number
file: binary
```

**Trigger Flow**
```
POST /api/library-file/manually-add
Content-Type: application/json

{
  "FlowUid": "string",
  "Files": ["string"],
  "CustomVariables": {
    "callbackUrl": "string"
  }
}
```

### n8n Callback

**FileFlows Callback**
```
POST {resumeUrl}
Content-Type: multipart/form-data

files[]: binary (multiple)
original: string
segment_dir: string
segment_count: number
```

## Cost Estimation

### OpenAI Whisper API Costs
- Whisper API: $0.006 per minute of audio
- 1-hour audio file: ~$0.36
- Processing fees may vary by region and API tier

### Infrastructure Costs
- n8n: Self-hosted (free) or cloud subscription
- FileFlows: Self-hosted (free)
- Storage: Depends on retention policy

## Important Notes

- **Audio Quality**: Higher quality audio = better transcription accuracy
- **File Size**: Very large files may require longer wait times
- **API Limits**: OpenAI has rate limits; adjust delays as needed
- **Storage**: Segments are stored in `/media/segments/` - implement cleanup if needed
- **Privacy**: Audio files are sent to OpenAI - ensure compliance with data policies
- **Webhook Timeout**: Wait node has 30-minute timeout - very long files may need adjustment

## License Compliance

- **n8n**: Apache 2.0 (self-hosted) / Commercial (cloud)
- **FileFlows**: Check FileFlows license
- **OpenAI**: Subject to OpenAI Terms of Service
- **FFmpeg**: LGPL/GPL (depending on build)
