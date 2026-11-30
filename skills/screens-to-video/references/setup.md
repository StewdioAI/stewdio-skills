# Setup: the Revyl CLI and Stewdio's MCP server

Phase 1 reads the app's screens with the Revyl CLI; phase 3 builds the film in Stewdio
over MCP. Check both before phase 1, so an install can be approved while phases 1-2 run.

## Revyl CLI

- **Installed:** `revyl version` prints a version. If it doesn't, try `~/.revyl/bin/revyl version`
  (the installer edits shell profiles, not the shell that's already open). If neither runs,
  install it with `curl -fsSL https://revyl.com/install.sh | sh` (or `brew install RevylAI/tap/revyl`).
  Either way, run `export PATH="$HOME/.revyl/bin:$PATH"` in the shell that runs the atlas commands.
- **Signed in:** `revyl auth status` shows `Authenticated`. If it doesn't, run `revyl auth login` in
  the background and give the user the approval URL it prints as a clickable link. The request
  expires after 10 minutes; if it does, run it again. If browser approval isn't possible, ask the
  user for a `REVYL_API_KEY` and export it in the shell. Never write it into a file.
- **The app is in Atlas:** `revyl app list` shows it. Revyl needs an account and an app that has
  already been mapped. If the app isn't there, stop and tell the user instead of guessing.

## Stewdio MCP server

Stewdio is a motion-graphics editor driven over MCP.

- **Claude Code**, in this order:
  1. Already there: Stewdio's tools are in the session, or `claude mcp list` shows it. Done.
  2. The connector, when Claude Code is signed in with a Claude account: the user connects
     Stewdio from Claude's connector directory (on Team and Enterprise plans an admin adds it
     for the organization), then runs `/mcp`, where Stewdio is listed under claude.ai. One
     sign-in then covers Claude on the web, desktop and Claude Code.
  3. The official plugin, when the connector can't load (Claude Code authenticates with
     `ANTHROPIC_API_KEY`, an `apiKeyHelper`, Bedrock or Vertex, or a `claude setup-token`
     token) or the user can't add it:
     `claude plugin marketplace add StewdioAI/plugin && claude plugin install stewdio@stewdio --scope user`,
     then the user runs `/mcp`, selects Stewdio and signs in.

  Both reach the same server with the same tools; never install the plugin on top of a
  working connector. If it is unclear how Claude Code is signed in, ask instead of guessing.
- **Codex:** `codex mcp list`; if missing, `codex mcp add stewdio --url https://mcp.stewdio.ai/mcp`,
  then `codex mcp login stewdio` for the user's browser sign-in.
- **Other agents:** add the remote server `https://mcp.stewdio.ai/mcp` (HTTP, OAuth sign-in)
  through the agent's own MCP setup, or ask the user to add it. Tell the user to approve it
  and sign in to Stewdio, then carry on with phases 1-2; only phase 3 waits.
- It needs a Stewdio account; the desktop app is optional. The Free plan allows 30
  content-changing MCP calls a week and puts a small "Made with Stewdio" mark on exports;
  Premium removes both. Mention this when installing.
- Connected means `read_documentation({ topic: "overview" })` returns and `list_files`
  answers (an empty list is fine). Tool names here are the server's; some agents list
  them in camelCase (`read_xml` is `tools.stewdio.readXml`).
