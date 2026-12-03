These instructions explain how the tool may be started as an MCP Server directly in VSCode or VSCodium and used by any conversational agent.

## Using the tool in VS Code

> Prerequisites: VS Code with Copilot Chat in Agent mode, plus `uv` (a [single installer command](https://docs.astral.sh/uv/)). Updates are picked up when `uvx` refreshes its cache.

Create (or extend if it already exists) the file `.vscode/mcp.json` in your project workspace, and add the following entry in it:

```json
{
  "servers": {
    "code-quality-checker": {
      "type": "stdio",
      "command": "uvx",
      "args": [
        "--from", "osslens[mcp]",
        "coding-best-practices-for-oss-mcp",
        "--root", "${workspaceFolder}"
      ]
    }
  }
}
```

Note: `uvx` downloads the [tool package](https://pypi.org/project/osslens/) into an isolated, cached environment and runs it, so nothing is installed into your own Python environment.

`${workspaceFolder}` makes the server analyze whichever project is open. If you commit this file to your repositories, you get the server automatically when you open the project.

To install the server once for all projects, the same entry may be added in the VS Code user configuration instead.


### Installing the MCP with a single command

To add the MCP server to your user profile in a single command, execute the following command in a console:

```
code --add-mcp '{"name":"code-quality-checker","command":"uvx","args":["--from","osslens[mcp]","coding-best-practices-for-oss-mcp"]}'
```

This must be run only once and the server is available in every workspace.

More information about MCP servers in VSCode may be found [here](https://code.visualstudio.com/docs/copilot/customization/mcp-servers).


## Using the tool in VSCodium

Copilot Chat is not present in Codium, a third-party agent (such as [Cline](https://marketplace.visualstudio.com/items?itemName=saoudrizwan.claude-dev)) must thus be installed as an extension and configured appropriately.


## Using the tool in Claude Code

The same `uvx` command also works in Claude Code:

```bash
claude mcp add code-quality-checker --uvx --from "coding-best-practices-for-oss[mcp]" cbp-oss-mcp --root .
```
