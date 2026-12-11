---
name: lastfm-history-import
description: Preview and selectively import Last.fm listening history into Music Assistant while checking for possible duplicates.
license: Apache-2.0
---

# Import Last.fm listening history

Last.fm's terms restrict systematic collection and permanent copies as a substitute for API access. Do not assume that a Pro subscription overrides these restrictions.

Help the user compare their Last.fm scrobbles with their Music Assistant (MA) listening history and, only with explicit approval, import selected plays, including their entire history when permitted. Do not start playback, add tracks to the library, scrobble tracks, modify player state, or change live data by any other route.

## Last.fm access

1. Explain that the current [Last.fm API terms](https://www.last.fm/api/tos) require an active Pro account for API use other than scrobbling. Pro permits API use subject to those terms, including restrictions on systematic collection and permanent copies.
2. If the user needs Pro, direct them to [Last.fm Pro](https://www.last.fm/pro), where they can sign in or register, review the currently displayed plans and prices, and subscribe themselves. Prices and availability can vary; do not promise a fixed price or initiate a purchase.
3. Ask the user to confirm Pro is active. If they need an API key, direct them to [create a Last.fm API account](https://www.last.fm/api/account/create); the documented `user.getRecentTracks` method needs an API key and username, but no user authentication. Let the user enter any key through a private, approved mechanism, never in chat. Do not ask for passwords, payment details or other credentials in chat.
4. Before accessing real data, confirm the account, intended range and purpose with the user and check the current terms. The intended scope can include the user's entire history; explain relevant restrictions without claiming that every API use requires separate confirmation from Last.fm.
5. If no Last.fm tool is configured, an agent with local execution can use the documented `user.getRecentTracks` API. Obtain the API key through a secure user-facing input or an approved private configuration, never a command-line argument or chat message. Do not log request URLs or expose the key in errors. Keep the history private and respect current request limits.

## Prerequisites

- Verify the current [Last.fm API terms](https://www.last.fm/api/tos) and any permissions needed for the intended use. Do not assume an export or a different tool bypasses those restrictions.
- Access to the user's Last.fm history through a configured tool, a local API client, or an export the user is permitted to use. Do not ask for credentials in chat.
- Access to the target MA instance and account through its MCP server, with the appropriate read and write permissions.
- Discover the MA tools `get_play_history_events`, `search_history_candidates` and `import_track_play` and inspect their current schemas. When using an API-backed MCP bridge instead, discover `statistics/play_history_events`, `statistics/search_history_candidates` and `statistics/import_track_play`. If a required tool is unavailable, explain that the MA version or MCP integration does not expose it; never check out a branch, update MA, or substitute `mark_played`.
- The current implementation comes from [music-assistant/server#8786](https://github.com/music-assistant/server/pull/8786) and may change before release. Verify the available tools and behavior instead of assuming a release version.

## Prepare

Tell the user that resolving tracks and artists can take a long time, depending on the providers and the number of artists, and report progress during the search.

1. Confirm the Last.fm account, the target MA instance and user, and the time range to compare. Read only the data needed for that range. Respect tool access prompts and rate limits.
2. Before any writes, explain the limits below and ask the user to arrange an appropriate MA backup. Do not create or restore one without their approval.
3. Retrieve Last.fm scrobbles and MA play-history events with timestamps, including all pages needed for the selected range. Exclude Last.fm's currently playing entry when it has no completed-play timestamp. Preserve timestamps in Unix seconds and do not assume both services use identical timestamp semantics.
4. Match scrobbles against existing local library tracks and provider mappings, including items not marked as in the library. Compare artist, title, version, album, duration and identifiers where available. Explain that artist names will be sent to the music services through MA and obtain the user's approval for the search scope, which may include all artists. MA automatically selects music sources the user can access that support track searches, unless the user selects specific providers. An enabled source that is not loaded causes an explicit error instead of being silently omitted; report it and ask before searching a subset. Process the approved scope in steps of at most five artists and 200 tracks using `search_history_candidates` with parallel lists of titles, artists, albums and verified MusicBrainz recording IDs; use empty strings where album or recording ID is unknown. A Last.fm track MBID is not automatically proven to be a recording ID. The Core performs at most one search per artist and provider per step, limited to 50 tracks; titles outside those results cannot be resolved through that provider search. Never search providers once per track in a bulk import.
5. Interpret the returned results in input order: `null` means no candidate was found in incomplete results, an empty list means no supported candidate was found, and multiple candidates are ambiguous. Candidate lists can also be incomplete: even a single candidate does not rule out other matches. If an MCP bridge reports a truncated response, do not interpret omitted entries as missing matches; ask before retrying with a smaller group. A candidate remains a proposed match, not proof: compare all available source and provider metadata and do not guess. Use the actual selected provider instance from the provider mapping, not a library ID or an unrelated provider. Do not add tracks to the library. Explain that provider search was bounded, not exhaustive. Show unresolved tracks and offer to search again with title, artist or album details corrected by the user; preserve the original Last.fm data and timestamps for comparison. Provider candidate matching also requires an album or a verified recording MBID, so correcting only the title or artist may not be enough. Use the same bounded MA search, batching corrected entries where possible and obtaining approval for the search scope. Do not silently correct artist or title spellings. Skip and report any plays that remain unresolved; never import them without a library or provider match.
6. Compare the selected plays with MA history, including possible matches with different timestamps. The server checks exact timestamps and either library identity or matching title and artist for the same user; `would_import` is not proof that a play is new. Matching titles and artists can also describe distinct recordings. Ask the user how to handle uncertain matches and potential timestamp differences. Never silently discard a distinct repeated play.
7. Call `import_track_play` with `dry_run=true` for each matched candidate and summarize proposed imports, possible duplicates, unresolved tracks, and errors. For every provider candidate, supply `search_artist` with the first artist spelling in the corresponding case-insensitive group, stripped of surrounding whitespace, and the selected provider instance. MA uses its normal search path, which may contact the provider again. If a candidate is missing or a search fails, report the error. Never omit `search_artist` for provider imports. A dry run does not reserve anything; data may change before import.

## Import

1. Show the user the precise target account, time range and proposed number of plays. Obtain explicit confirmation for those specific entries before writing. Leave potential duplicates out unless the user explicitly decides that particular play should be imported.
2. Import only the approved entries using the appropriate import tool with `dry_run=false`. Set `allow_duplicate=true` only for individual possible duplicates the user has explicitly approved. Respect the MCP integration's own confirmation requirements; never bypass authorization or rate limits.
3. Record and report `imported`, `possible_duplicate`, failures and skipped items separately. Do not treat an error as success or automatically retry an uncertain write. Re-read MA history to verify the result, while noting that an exact match is not proof of cross-service deduplication.
4. Tell the user that imports do not update playback progress, library play counts or last-played fields, and do not send play reports to providers. Album, genre and listening-duration statistics may be incomplete when the required details are unavailable.
5. On a later run, repeat matching, history comparison and the preview. A previously imported play with the same track identity and timestamp should be reported as `possible_duplicate`; this does not detect all pre-existing MA plays with different timestamps and cannot distinguish all distinct plays sharing a timestamp.

Treat listening history as private. Apart from the explicitly confirmed artist searches through MA, do not post it publicly, send it to Last.fm or another third party, or save an export unless the user requests it. If the operation is interrupted, report the confirmed results and uncertainty before offering to resume.
