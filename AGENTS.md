# AGENTS.md

The entry point for any AI agent (Claude Code, Codex, Cursor and others) working in this repository.

## What this is

A draft of a Python command line tool for reviewing cloud architecture, cost and security on AWS, Azure and GCP. The files have no extensions yet and the modules return placeholder values, so it does not run today.

## Start here

1. [README.md](README.md)
2. [llms.txt](llms.txt)
3. [Readme File](Readme%20File)
4. [Main Execution File](Main%20Execution%20File)
5. [Configuration FIle](Configuration%20FIle)

## MCP server

There is no MCP server yet, because there is no runnable app in this repository. The pull request that adds the first runnable app code also adds `mcp/` (a small read only server using the official MCP SDK, with tests and a CI workflow), a root `.mcp.json` so agents can connect to it, and links to both here and in `llms.txt`.

## Rule: every change keeps the AI links and MCP server current

1. Any feature that adds data or an action people use adds or updates an MCP tool in the same pull request, with a test.
2. MCP tools are read only by default. A write tool needs the app's own auth, is off unless an environment flag turns it on, and never moves money, sends messages outside the company or deletes data.
3. The MCP server calls the app through its normal API or code paths, so the app's permissions apply. It never holds its own copy of secrets and never logs tokens or personal information.
4. When docs, APIs or commands move, update llms.txt and AGENTS.md in the same pull request.
