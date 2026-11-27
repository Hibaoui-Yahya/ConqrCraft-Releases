# ConqrCraft releases

Public downloads for ConqrCraft. The source code is private; nothing here builds it.

## Compatibility list

`compat/compat.json` says which versions of the Assistant's outside tools (Claude Code, OpenAI Codex) work
with ConqrCraft: the minimum, the versions ConqrCraft verified, the one it recommends, versions known not to
work, and the official way to install or update each one (winget, Homebrew, npm or the tool's own updater).

ConqrCraft reads it at most once a day and takes it only when:

- `compat/compat.json.sig` is a valid Ed25519 signature by one of the keys built into the app,
- its `serial` is higher than the list the app already has (an old list can't be replayed),
- its `expires` day hasn't passed.

Otherwise the app keeps the last list it accepted, or the one built into it. A list can only describe
versions and official package-manager commands; it can't make the app download or run anything else.

Public keys: signing `728db2cbb319bcbf8f09fc09af893d7cc02c86a9e281184210d4d393c7fe190f`, recovery
`6f24e2d20a493e2fc2cd14bb4188731d3de87793a4543b2ba92bb9e2dd8c14bf`.

## Installers

Test builds are published as pre-releases first and promoted to stable only after they pass real installs.
macOS testers: [MAC-PREVIEW.md](MAC-PREVIEW.md) says how to install and what to send back.
