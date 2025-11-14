# 🔄 Save Your Workflows into a GitLab Repository

## Description

This n8n workflow automatically backs up all your n8n workflows to a GitLab repository. It retrieves all workflows from your n8n instance, compares them with existing files in GitLab, and creates or updates files as needed. This provides version control, backup, and collaboration capabilities for your n8n workflows.

## Features

- **Automatic Synchronization**: Backs up all workflows from your n8n instance to GitLab
- **Smart Comparison**: Detects differences between n8n and GitLab versions
- **Status Tracking**: Reports which workflows are new, updated, unchanged, or have errors
- **Batch Processing**: Efficiently processes multiple workflows in a loop
- **Error Handling**: Gracefully handles errors and continues processing

## Workflow Steps

### 1. **Manual Trigger** (`When clicking "Test Workflow"`)
   - Manually triggered workflow (click "Test Workflow" button)
   - Use this to run the backup on-demand

### 2. **Configuration** (`Globals`)
   - Set global configuration variables:
     - `repo.owner`: GitLab username or group slug (e.g., "owner-slug")
     - `repo.name`: Repository name/slug (e.g., "repo-slug")
     - `repo.branch`: Target branch (e.g., "main" or "branch-slug")
     - `repo.path`: Path within repository where workflows are stored (e.g., "workflows/")

### 3. **Retrieve Workflows** (`Retrieve all workflows`)
   - Uses n8n API to fetch all workflows from your instance
   - Returns array of all workflow objects

### 4. **Loop Processing** (`Loop Over Workflows`)
   - Iterates through each workflow one at a time
   - Uses Split in Batches node for efficient processing

### 5. **Fetch from GitLab** (`Get file`)
   - Attempts to retrieve the corresponding JSON file from GitLab
   - File path: `{repo.path}/{workflow.id}.json`
   - If file doesn't exist, error output is used (handled gracefully)

### 6. **Extract JSON** (`Extract From File`)
   - Converts binary file data from GitLab to JSON object
   - Stores as `workflow-from-gitlab`

### 7. **Compare Versions** (`File status`)
   - Custom JavaScript code compares n8n workflow with GitLab version
   - Ignores certain fields (e.g., `updatedAt`, `global`) that change without meaningful workflow modifications
   - Determines status:
     - **new**: File doesn't exist in GitLab
     - **same**: Workflow is identical to GitLab version
     - **diff**: Workflow has changes compared to GitLab
     - **error**: Unexpected error occurred

### 8. **Route by Status** (`Switch`)
   - Routes workflow to appropriate action based on status:
     - **new** → Create file
     - **same** → Skip (no action needed)
     - **diff** → Update file
     - **error** → Log error

### 9. **Create New File** (`Create file`)
   - Creates new JSON file in GitLab for workflows that don't exist
   - Commit message: "Create file for workflow {workflow.name}"
   - Author: n8n 

### 10. **Update Existing File** (`New file version`)
   - Updates existing JSON file in GitLab with new workflow version
   - Commit message: "New file version for workflow {workflow.name}"

### 11. **Status Reporting**
   - Creates status summary for each workflow:
     - `Status new`: Workflow was created in GitLab
     - `Status same`: No changes needed
     - `Status diff`: Workflow was updated in GitLab
     - `Status error`: Error occurred during processing

### 12. **Results** (`Result`)
   - Aggregates all status reports when loop completes
   - Shows summary of all processed workflows

## Setup Instructions

### Prerequisites

1. **GitLab Access Token**
   - Create a GitLab Personal Access Token with `api` scope
   - Go to GitLab → Settings → Access Tokens
   - Required permissions: `api` (full API access)

2. **n8n API Credentials**
   - Configure n8n credentials in the workflow
   - The `Retrieve all workflows` node needs access to your n8n instance

### Configuration Steps

1. **Import the Workflow**
   - Import [Save your workflows into a Gitlab repository.json](Save your workflows into a Gitlab repository.json) into your n8n instance

2. **Configure GitLab Credentials**
   - Click on any GitLab node (e.g., `Get file`)
   - Add new GitLab API credentials
   - Enter your GitLab access token

3. **Configure n8n Credentials**
   - Click on `Retrieve all workflows` node
   - Add n8n API credentials for your instance

4. **Update Global Variables** (`Globals` node)
   - Set `repo.owner`: Your GitLab username or group
   - Set `repo.name`: Your repository name
   - Set `repo.branch`: Target branch (usually "main")
   - Set `repo.path`: Path within repo (e.g., "workflows/")

5. **Activate and Test**
   - Click "Test Workflow" to run a manual backup
   - Check the Results node to see status of each workflow
   - Verify files were created in your GitLab repository

## Usage

### Manual Backup
1. Open the workflow in n8n
2. Click "Test Workflow" button
3. Review the results to see which workflows were backed up

### Scheduled Backup
To run automatically on a schedule:
1. Replace the `When clicking "Test Workflow"` node with a **Cron** or **Schedule Trigger** node
2. Configure your desired schedule (e.g., daily at midnight)
3. Activate the workflow

## Output Status Meanings

- **new**: Workflow was backed up to GitLab for the first time
- **same**: Workflow already exists in GitLab with identical content (no action taken)
- **diff**: Workflow was updated in GitLab because changes were detected
- **error**: An error occurred (check error message for details)

## Important Notes

### Comparison Logic
The workflow intelligently compares workflows by:
- Ignoring `updatedAt` field (changes every time workflow is saved)
- Ignoring `global` field (runtime-specific data)
- Performing deep object comparison for all other fields

### File Naming
- Files are named using workflow IDs: `{workflow.id}.json`
- This ensures consistent file paths even if workflow names change

### Error Handling
- The workflow continues processing even if individual workflows fail
- Errors are captured and reported in the results
- Use `onError: "continueErrorOutput"` on GitLab nodes

### GitLab Repository Structure
```
repository/
└── workflows/          (or your configured path)
    ├── workflow-id-1.json
    ├── workflow-id-2.json
    └── workflow-id-3.json
```

## Customization Ideas

- **Change Commit Author**: Update the `author` field in `Create file` and `New file version` nodes
- **Custom Commit Messages**: Modify commit message templates to include more details
- **Slack/Email Notifications**: Add notification nodes to alert when workflows are backed up
- **Filter Workflows**: Add a Filter node after `Retrieve all workflows` to only backup specific workflows
- **Multi-Repository Support**: Duplicate the workflow to backup to multiple repositories
- **Add Workflow Tags**: Include workflow tags in commit messages for better tracking

## Troubleshooting

### "The resource you are requesting could not be found"
- This is normal for new workflows that don't exist in GitLab yet
- The workflow handles this gracefully and creates the file

### Authentication Errors
- Verify your GitLab access token has `api` scope
- Check that your n8n API credentials are valid
- Ensure repository owner and name are correct

### Files Not Being Created
- Verify the repository and branch exist in GitLab
- Check that the path ends with `/` (e.g., "workflows/")
- Ensure your GitLab token has write permissions to the repository

### All Workflows Show as "diff"
- Check the comparison logic in `File status` node
- Verify ignored fields match your n8n version
- Consider adding more fields to ignore if needed
