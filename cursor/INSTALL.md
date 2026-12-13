# Install FinKeel in Cursor

FinKeel's connector is read-only: Cursor can read the totals FinKeel has already computed for the
one mode you approve. It cannot change anything in FinKeel. This setup asks only for totals and
receipt coverage, so item-level access (transactions, receipt items, accounts) is not offered by it.

## Option 1: one-click link

Copy this link into your browser's address bar and press Enter. Your browser asks to open Cursor;
allow it, and Cursor shows the FinKeel server ready to add.

```
cursor://anysphere.cursor-deeplink/mcp/install?name=finkeel&config=eyJ1cmwiOiJodHRwczovL21jcC5maW5rZWVsLmFwcCIsImF1dGgiOnsiQ0xJRU5UX0lEIjoiY3Vyc29yLWZpbmtlZWwiLCJzY29wZXMiOlsiZmluYW5jaWFsOnJlYWQiLCJyZWNlaXB0czpyZWFkIl19fQ%3D%3D
```

(GitHub does not make `cursor://` links clickable, which is why it is shown as text. The `config`
part is the server entry from [mcp.json](mcp.json), encoded; it holds no secret.)

## Option 2: edit the settings file

Copy the `finkeel` entry from [mcp.json](mcp.json) into `~/.cursor/mcp.json` (all projects) or
`.cursor/mcp.json` inside one project. If the file already has an `mcpServers` block, add the
`finkeel` entry inside it rather than replacing the file.

## Sign in

1. Open Cursor Settings, Tools & MCP. FinKeel shows **Needs login** or **Connect**.
2. Choose it. Your browser opens FinKeel's sign-in page. Sign in and choose the permissions;
   nothing is pre-selected.
3. Back in Cursor, FinKeel shows as connected with its tools listed.

Ask in Agent chat: "Using FinKeel, what were my total expenses last month?"

## Remove

Delete the `finkeel` entry from `mcp.json`, then disconnect in FinKeel, Settings, Connections.
