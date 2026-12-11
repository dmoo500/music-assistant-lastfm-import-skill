# Last.fm history import skill

Import your Last.fm listening history into Music Assistant with an AI agent that supports skills. The skill compares existing plays first and lets you choose whether to import unmatched tracks into statistics as non-playable history.

## Requirements

- Music Assistant running a version that includes [music-assistant/server#8786](https://github.com/music-assistant/server/pull/8786). The skill cannot be used with a released server until the PR is merged and included in that release.
- Access to the Music Assistant MCP tools, with permission to read and import play history.
- An active [Last.fm Pro](https://www.last.fm/pro) account and access to your history through a configured tool, a local API client, or an export you are permitted to use. API access requires a [Last.fm API key](https://www.last.fm/api/account/create).
- An AI agent that supports `SKILL.md` files.

Review the [Last.fm API terms](https://www.last.fm/api/tos), including the restrictions on systematic collection and permanent copies. Never share your API key or password in chat.

## Install

Download `SKILL.md` and place it in `~/.copilot/skills/lastfm-history-import/SKILL.md` for a personal GitHub Copilot skill. For other agents, follow their skill installation instructions.

Ask your agent to import your Last.fm history into Music Assistant. Provider searches can take a long time, depending on the providers and number of artists; artist names are sent to the selected music services through Music Assistant.

The comparison can flag possible duplicates but cannot identify every duplicate or distinguish all recordings. Unmatched plays are not playable, and some album, genre and duration statistics may be incomplete.
