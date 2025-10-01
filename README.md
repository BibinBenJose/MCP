# MCP Server Configuration

This repository contains the configuration for Model Context Protocol (MCP) servers used with Windsurf IDE.

## What is MCP?

The Model Context Protocol (MCP) is a standard that connects AI systems with external tools and data sources. MCP servers extend AI capabilities by providing access to specialized functions, external information, and services.

## Current Configuration

### GitHub MCP Server

This configuration enables GitHub integration through a Docker-based MCP server.

**Location**: `~/.codeium/windsurf/mcp_config.json`

```json
{
  "mcpServers": {
    "github": {
      "command": "docker",
      "args": [
        "run",
        "-i",
        "--rm",
        "-e",
        "GITHUB_PERSONAL_ACCESS_TOKEN=YOUR_TOKEN_HERE",
        "ghcr.io/github/github-mcp-server"
      ]
    }
  }
}
```

## Setup Instructions

### Prerequisites

1. **Docker**: Ensure Docker is installed and running
   ```bash
   docker --version
   ```

2. **GitHub Personal Access Token**: Generate a token with appropriate permissions
   - Go to GitHub → Settings → Developer settings → Personal access tokens
   - Generate a new token with required scopes (repo, read:org, etc.)

### Installation Steps

1. **Create the configuration file**:
   ```bash
   mkdir -p ~/.codeium/windsurf
   ```

2. **Add your configuration**:
   - Copy the configuration above to `~/.codeium/windsurf/mcp_config.json`
   - Replace `YOUR_TOKEN_HERE` with your actual GitHub Personal Access Token

3. **Pull the Docker image**:
   ```bash
   docker pull ghcr.io/github/github-mcp-server
   ```

4. **Restart Windsurf**:
   - Quit Windsurf completely (Cmd+Q on Mac)
   - Reopen Windsurf

5. **Verify the setup**:
   - Go to "Manage MCP" in Windsurf
   - The GitHub server should appear in the list
   - Check that it's connected without errors

## Features

With the GitHub MCP server enabled, you can:

- **List & Search**: Browse repositories, issues, PRs, branches
- **Create & Update**: Create issues, PRs, comments
- **Read Content**: View file contents, commits, diffs
- **Manage**: Handle labels, milestones, projects
- **Search**: Advanced code and issue search across repositories

## Troubleshooting

### Server not appearing in Manage MCP
- Verify the config file exists and has valid JSON
- Check that Docker is running
- Ensure the file is not empty (0 bytes)
- Restart Windsurf after making changes

### "GITHUB_PERSONAL_ACCESS_TOKEN not set" error
- Ensure the token is in the correct format: `-e GITHUB_PERSONAL_ACCESS_TOKEN=your_token`
- Don't use a separate `env` object with Docker
- Verify your token is valid and not expired

### Docker image pull fails
- Check your internet connection
- Verify Docker has permission to pull from ghcr.io
- Try pulling manually: `docker pull ghcr.io/github/github-mcp-server`

## Security Notes

⚠️ **Important Security Practices**:

- Never commit your actual GitHub token to version control
- Use environment variables or secure secret management
- Rotate tokens regularly
- Grant minimal required permissions to tokens
- Revoke tokens immediately if exposed

## Additional Resources

- [MCP Documentation](https://modelcontextprotocol.io/)
- [GitHub MCP Server](https://github.com/github/github-mcp-server)
- [Windsurf Documentation](https://docs.codeium.com/windsurf)

## License

This configuration is provided as-is for personal use.

---

**Last Updated**: October 1, 2025
