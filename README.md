# Last.fm history import skill

Import your Last.fm listening history into Music Assistant with an AI agent that supports skills. The skill compares existing plays first and imports only tracks matched to your library or a music provider.

## Requirements

- Music Assistant running a version that includes [music-assistant/server#8786](https://github.com/music-assistant/server/pull/8786). The skill cannot be used with a released server until the PR is merged and included in that release.
- Access to the Music Assistant MCP tools, with permission to read and import play history.
- An active [Last.fm Pro](https://www.last.fm/pro) account and access to your history through a configured tool, a local API client, or an export you are permitted to use. API access requires a [Last.fm API key](https://www.last.fm/api/account/create).
- An AI agent that supports `SKILL.md` files.

Review the [Last.fm API terms](https://www.last.fm/api/tos), including the restrictions on systematic collection and permanent copies. Never share your API key or password in chat.

## Install

Download `SKILL.md` and place it in a `lastfm-history-import` folder in your AI agent's skills directory. The location depends on the agent; for example, Claude Code uses `~/.claude/skills/`, Codex uses `~/.agents/skills/`, and GitHub Copilot uses `~/.copilot/skills/`. Follow your agent's instructions to load or reload the skill.

Ask your agent to import your Last.fm history into Music Assistant. Provider searches can take a long time, depending on the providers and number of tracks; artist names and, when needed, track titles are sent to the selected music services through Music Assistant.

The comparison can flag possible duplicates but cannot identify every duplicate or distinguish all recordings. Bulk provider searches request up to 50 tracks per artist and provider; when at least 20 are returned, unmatched tracks are also searched by artist and title because results may have been truncated. Providers with limits below 20 may still be missed. You can also select an unresolved track for a manual search and correct its details. Searches are bounded, so some tracks may still not be found or imported.
