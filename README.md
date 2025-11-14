# My Interesting n8n Workflows

A curated collection of useful n8n workflow automations. Each workflow is organized in its own directory with comprehensive documentation and ready-to-import JSON files.

## 📚 Available Workflows

### 1. [Transparent Tracking Pixel for Email Open Detection](Transparent%20Tracking%20Pixel%20for%20Email%20Open%20Detection/)

Track email opens using a 1x1 transparent PNG served via webhook.

**Features:**
- Serves transparent pixel image via webhook
- Captures recipient ID through query parameters
- Placeholder for custom logging logic
- Privacy-compliant email campaign tracking

**Use Cases:** Email marketing campaigns, engagement tracking, open rate analytics

[📖 Full Documentation](Transparent%20Tracking%20Pixel%20for%20Email%20Open%20Detection/README.md) | [📥 Download Workflow](Transparent%20Tracking%20Pixel%20for%20Email%20Open%20Detection/Pixel%20Tracking.json)

---

### 2. [Save Your Workflows into a GitLab Repository](Save%20your%20workflows%20into%20a%20Gitlab%20repository/)

Automatically backup all your n8n workflows to a GitLab repository with version control.

**Features:**
- Retrieves all workflows from n8n instance via API
- Smart comparison detects changes between versions
- Creates or updates files in GitLab automatically
- Batch processing with comprehensive error handling
- Status reporting (new/same/diff/error)

**Use Cases:** Workflow backup, version control, collaboration, disaster recovery

[📖 Full Documentation](Save%20your%20workflows%20into%20a%20Gitlab%20repository/README.md) | [📥 Download Workflow](Save%20your%20workflows%20into%20a%20Gitlab%20repository/Save%20your%20workflows%20into%20a%20Gitlab%20repository.json)

---

## 🚀 Getting Started

### Importing a Workflow

1. Navigate to the workflow directory you want to use
2. Download the `.json` file
3. In your n8n instance, go to **Workflows** → **Import from File/URL**
4. Upload or paste the JSON content
5. Follow the setup instructions in each workflow's README
6. Configure required credentials (API keys, webhooks, etc.)
7. Activate the workflow

### Prerequisites

- n8n instance (self-hosted or cloud)
- Appropriate credentials for external services (GitLab, webhooks, etc.)
- Basic understanding of n8n workflow concepts

## 📖 Documentation

Each workflow includes:
- **README.md** - Comprehensive documentation with:
  - Workflow description and features
  - Step-by-step breakdown of nodes
  - Setup and configuration instructions
  - Usage examples
  - Troubleshooting guide
- **JSON file** - Ready-to-import n8n workflow

## 🤝 Contributing

This is a personal collection of workflows, but feel free to:
- Use and modify these workflows for your own needs
- Report issues or suggest improvements
- Share your own variations

## 📝 License

See [LICENSE](LICENSE) file for details.

## 🔗 Resources

- [n8n Documentation](https://docs.n8n.io/)
- [n8n Community](https://community.n8n.io/)
- [n8n GitHub Repository](https://github.com/n8n-io/n8n)
