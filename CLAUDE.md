# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is a collection of n8n workflow configurations. Each workflow is stored as a JSON file within its own directory alongside documentation.

## Repository Structure

- Each workflow lives in its own directory named after its purpose
- Directory contains:
  - `*.json` - The n8n workflow configuration file (importable into n8n)
  - Workflow documentation is embedded within the JSON as a sticky note node

## n8n Workflow Format

n8n workflows are JSON files with the following key structure:

- `nodes[]` - Array of workflow nodes, each with:
  - `type` - Node type (e.g., `n8n-nodes-base.webhook`, `n8n-nodes-base.convertToFile`)
  - `parameters` - Node-specific configuration
  - `position` - Canvas position `[x, y]`
  - `id` - Unique node identifier
  - `name` - Display name

- `connections` - Defines data flow between nodes using node names as keys

- `repo` - GitHub repository metadata for version control integration:
  - `owner` - GitHub username
  - `name` - Repository name
  - `path` - Path within repository

- Sticky note nodes (`n8n-nodes-base.stickyNote`) contain workflow documentation in their `parameters.content` field (markdown format)

## Working with Workflows

When creating or modifying workflows:

1. **Documentation**: Always include a sticky note node with comprehensive documentation describing:
   - Workflow purpose and description
   - Step-by-step breakdown of each node
   - Usage instructions (e.g., how to integrate with external systems)
   - Important notes and limitations

2. **Structure**: Organize each workflow in its own directory named descriptively

3. **Node IDs**: Each node requires a unique UUID in the `id` field

4. **Connections**: Update the `connections` object when adding/removing nodes to maintain proper data flow

## Importing Workflows

To use a workflow:
1. Copy the JSON file content
2. In n8n, go to Workflows → Import from File/URL
3. Paste the JSON content
4. Activate and configure any necessary credentials or webhook paths
