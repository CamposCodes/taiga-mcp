<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
    <img src="assets/banner-light.svg" alt="The logos of Taiga and of the Model Context Protocol" width="325">
  </picture>
</p>

<h1 align="center">Taiga MCP Server</h1>

<p align="center">
  <a href="https://github.com/CamposCodes/taiga-r2da-mcp/actions/workflows/ci.yml"><img src="https://github.com/CamposCodes/taiga-r2da-mcp/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="https://www.npmjs.com/package/@campos-codes/taiga-r2da-mcp"><img src="https://img.shields.io/npm/v/%40campos-codes%2Ftaiga-r2da-mcp.svg" alt="npm"></a>
  <a href="https://www.npmjs.com/package/@campos-codes/taiga-r2da-mcp"><img src="https://img.shields.io/npm/dm/%40campos-codes%2Ftaiga-r2da-mcp.svg" alt="npm downloads"></a>
  <a href="../LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="License: MIT"></a>
  <a href="../package.json"><img src="https://img.shields.io/badge/node-%3E%3D20-brightgreen.svg" alt="Node 20+"></a>
</p>

<p align="center"><a href="readme.pt-br.md">Português (Brasil)</a></p>

A [Model Context Protocol](https://modelcontextprotocol.io) server that connects AI tools to a
[Taiga](https://taiga.io) 6 installation. With it, Claude Code, Claude Desktop, Codex or any MCP client reads
projects, sprints, user stories, tasks, issues, epics and their attachments in the name of the person who logged
in, and answers questions such as "what is open in the current sprint?" or "which tasks have nobody assigned?".

By default the server **only reads**: every request to Taiga is a `GET`. Started with `TAIGA_WRITE=1` it also
creates, edits and moves user stories, tasks and issues, attaches files to them, creates and edits epics and puts
user stories in them, creates and changes sprints and writes wiki pages. It deletes only when `TAIGA_DELETE=1` is
set as well, and then in two calls: the first only shows what would be deleted.

## Features

- **32 tools**: 16 to read, 13 to write, 3 to delete.
- **Read-only by default**: writing and deleting are two separate switches, both off.
- **Names, not ids**: the model says `"In progress"` or a username, and the server looks the id up.
- **Short answers**: one summary line per item, with paging, so a board of hundreds of items fits in context.
- **Works behind single sign-on**: it uses the session token of the browser, so no Taiga password is needed.
- **Follows the permissions of Taiga**: when the role of the user may not create, change or delete an item,
  nothing is sent and the model is told what that role may do instead.
- **Asks before it deletes**: the item is shown first, and where the client can put a question to you, the
  server asks you itself.
- **Small**: one source file and two dependencies, `@modelcontextprotocol/server` and `zod`.
- **Nothing to build**: it comes from npm, and `npx` fetches it when the client starts it.

## Requirements

- Node.js 20 or newer. Prefer 22 or 24: Node 20 reached its end of life on 2026-04-30
  ([release schedule](https://github.com/nodejs/Release/blob/main/schedule.json)), and its documentation still marks `fetch`, which carries every call to
  Taiga, as experimental.
- A Taiga 6 installation you can log in to, reached over `https://`.
- An MCP client: Claude Code, Claude Desktop, Codex, VS Code, Cursor, or any other that starts a server over stdio.

## Installation

The server is the npm package [`@campos-codes/taiga-r2da-mcp`](https://www.npmjs.com/package/@campos-codes/taiga-r2da-mcp). There is nothing to
clone or to build: your MCP client starts it with `npx`, which downloads the package the first time, and you give
it the address of your Taiga and your token. Three steps.

### 1. Get a token

Log in to your Taiga in the browser, open the developer tools (F12), go to **Application**, **Local Storage**, the
address of your Taiga, and copy the value of the key `token`. The token is your session: keep it in the
configuration of your client and nowhere else.

### 2. Add the server to your client

Pick your client below. Every block is the same server with the same two variables, `TAIGA_URL` and
`TAIGA_TOKEN`; the server is read-only until you add the switches of [Configuration](#configuration).

<details>
<summary><b>Claude Code</b></summary>

```bash
claude mcp add --env TAIGA_URL=https://taiga.example.com --env "TAIGA_TOKEN=<YOUR_TOKEN>" --transport stdio --scope local taiga -- npx -y @campos-codes/taiga-r2da-mcp@latest
```

Scopes, how to change an expired token and how to turn writing on: [docs/clients/claude-code.md](clients/claude-code.md).

</details>

<details>
<summary><b>Claude Desktop</b></summary>

Put the [standard config](#standard-config) in `claude_desktop_config.json` and start Claude Desktop again. Where
the file is and how to check that the server came up: [docs/clients/claude-desktop.md](clients/claude-desktop.md).

Claude Desktop can also take the server as an extension, a `.mcpb` file that you build from this repository with
`npm run pack:mcpb`. It was not installed in a real Claude Desktop yet: see
[Install as an extension](clients/claude-desktop.md#install-as-an-extension).

</details>

<details>
<summary><b>Codex</b> (CLI, IDE extension, desktop app)</summary>

```bash
codex mcp add taiga --env TAIGA_URL=https://taiga.example.com --env "TAIGA_TOKEN=<YOUR_TOKEN>" -- npx -y @campos-codes/taiga-r2da-mcp@latest
```

Or, in `~/.codex/config.toml`:

```toml
[mcp_servers.taiga]
command = "npx"
args = ["-y", "@campos-codes/taiga-r2da-mcp@latest"]
env = { TAIGA_URL = "https://taiga.example.com", TAIGA_TOKEN = "<YOUR_TOKEN>" }
```

Approval modes and time limits that matter for this server: [docs/clients/codex.md](clients/codex.md).

</details>

<details>
<summary><b>Cursor</b></summary>

[![Install in Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](https://cursor.com/en/install-mcp?name=taiga&config=eyJjb21tYW5kIjoibnB4IiwiYXJncyI6WyIteSIsIkBjYW1wb3MtY29kZXMvdGFpZ2EtcjJkYS1tY3BAbGF0ZXN0Il0sImVudiI6eyJUQUlHQV9VUkwiOiJodHRwczovL3RhaWdhLmV4YW1wbGUuY29tIiwiVEFJR0FfVE9LRU4iOiI8WU9VUl9UT0tFTj4ifX0%3D)

The button adds the server with the two variables as placeholders: open the configuration Cursor shows and put
your address and your token in their place. To do it by hand, put the [standard config](#standard-config) in
`~/.cursor/mcp.json`, the file the Cursor documentation gives "for tools available everywhere", and not in the
`.cursor/mcp.json` of a project, which goes into the repository. Cursor fills `${env:NAME}` from the environment it
starts in, so `"TAIGA_TOKEN": "${env:TAIGA_TOKEN}"` keeps the token out of the file.

The documentation also says: "Cursor asks for approval before using MCP tools by default." Source:
[Model Context Protocol in Cursor](https://cursor.com/docs/context/mcp), read on 2026-10-13. This project did not
try the server, nor the button, in Cursor `[not verified]`.

</details>

<details>
<summary><b>VS Code</b> (GitHub Copilot)</summary>

[![Install in VS Code](https://img.shields.io/badge/VS_Code-Install_Server-0098FF?style=flat-square&logo=visualstudiocode&logoColor=white)](https://vscode.dev/redirect/mcp/install?name=taiga&inputs=%5B%7B%22type%22%3A%22promptString%22%2C%22id%22%3A%22taiga-token%22%2C%22description%22%3A%22Taiga%20token%22%2C%22password%22%3Atrue%7D%5D&config=%7B%22type%22%3A%22stdio%22%2C%22command%22%3A%22npx%22%2C%22args%22%3A%5B%22-y%22%2C%22%40campos-codes%2Ftaiga-r2da-mcp%40latest%22%5D%2C%22env%22%3A%7B%22TAIGA_URL%22%3A%22https%3A%2F%2Ftaiga.example.com%22%2C%22TAIGA_TOKEN%22%3A%22%24%7Binput%3Ataiga-token%7D%22%7D%7D)

The button opens VS Code with the configuration below, which asks for the token when the server first starts.
Change `TAIGA_URL` to the address of your Taiga. To do it by hand, run the **MCP: Open User Configuration**
command and add this: VS Code keeps its servers under a `servers` key, not `mcpServers`.

```json
{
  "inputs": [
    { "type": "promptString", "id": "taiga-token", "description": "Taiga token", "password": true }
  ],
  "servers": {
    "taiga": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@campos-codes/taiga-r2da-mcp@latest"],
      "env": {
        "TAIGA_URL": "https://taiga.example.com",
        "TAIGA_TOKEN": "${input:taiga-token}"
      }
    }
  }
}
```

The `inputs` entry makes VS Code ask for the token and keep it out of the file: its documentation says of such a
value that it "is then securely stored for subsequent use". Use the configuration of your user profile, not the
`.vscode/mcp.json` of a project, which goes into the repository. Source:
[MCP configuration reference](https://code.visualstudio.com/docs/agents/reference/mcp-configuration), read on
2026-10-13. This project did not try the server, nor the button, in VS Code `[not verified]`.

</details>

<details>
<summary><b>Any other client</b></summary>

A client that starts an MCP server over stdio needs three things: the command, `npx`; its arguments, `-y` and
`@campos-codes/taiga-r2da-mcp@latest`; and the variables of [Configuration](#configuration) in the environment of
the server. Most clients read the [standard config](#standard-config) as it is.

</details>

<details>
<summary><b>Windows</b></summary>

What this project tried on Windows 11, with Node 24 and npm 11:

- Claude Code 2.1.296 starts the server with the command above as it is, and also by the name `taiga-mcp` after
  `npm install -g`.
- A program that starts `npx` with no shell does not find it there (`spawn npx ENOENT`), because on Windows
  `npx` is a `.cmd` file. If your client says so, give `cmd` as the command and `/c`, `npx`, `-y` and
  `@campos-codes/taiga-r2da-mcp@latest` as its arguments: started that way the server answered.
- Claude Desktop and Codex were not tried on Windows `[not verified]`. The page of the MCP documentation that
  [the Claude Desktop guide](clients/claude-desktop.md) follows gives `"command": "npx"` for Windows too.

</details>

#### Standard config

Most clients read an `mcpServers` object and take this as it is:

```json
{
  "mcpServers": {
    "taiga": {
      "command": "npx",
      "args": ["-y", "@campos-codes/taiga-r2da-mcp@latest"],
      "env": {
        "TAIGA_URL": "https://taiga.example.com",
        "TAIGA_TOKEN": "<YOUR_TOKEN>"
      }
    }
  }
}
```

#### Before you start

- Never run `npx taiga-mcp`: that is another package on npm, by someone else. The name of this package is
  `@campos-codes/taiga-r2da-mcp`; `taiga-mcp` is only the command it installs.
- When the client says the server did not start, run the `npx` command of your configuration by hand in a
  terminal, with the same variables (`TAIGA_URL` and `TAIGA_TOKEN`, and the others you set). The server prints the
  reason it stopped there. The token then sits in your shell for that terminal: do not paste that line into a chat
  or an issue.
- Do not commit the token in the configuration of the client. In the `.mcp.json` of Claude Code, write
  `"TAIGA_TOKEN": "${TAIGA_TOKEN}"` ([how](clients/claude-code.md#scope)); in VS Code, use an `inputs` entry with
  `"password": true`, as in the VS Code block above.

### 3. Ask

"Which projects do I have in Taiga?" You never have to name a tool. More requests in [Examples](#examples).

### Other ways to install

- **Installed once, with npm.** `npm install -g @campos-codes/taiga-r2da-mcp` puts the command `taiga-mcp` on the
  machine, and the client runs that name in place of `npx -y @campos-codes/taiga-r2da-mcp@latest`: in the standard
  config, `"command": "taiga-mcp"` and no `args`; in Claude Code, end the command with `-- taiga-mcp`. Update with
  `npm install -g @campos-codes/taiga-r2da-mcp@latest` and remove with `npm uninstall -g @campos-codes/taiga-r2da-mcp`.
  With `npx` there is nothing to update or to remove: `@latest` is the newest version published, and the server
  goes when you take it out of the client.
- **One version, until you choose another.** The commands of this page end in `@latest`, as the READMEs of other
  MCP servers do. To decide yourself when to move, write the version in its place,
  `@campos-codes/taiga-r2da-mcp@0.4.0`, wherever the name of the package goes.
- **Two servers, one to read and one to write.** Register the server twice in your client, under two names: one
  as it is, which only reads, and one with `TAIGA_WRITE=1` (and `TAIGA_DELETE=1` too, if you want it). Keep the
  second one switched off in the client, and turn it on only when you need to write. An example for Claude Code is
  in [Turn writing on](clients/claude-code.md#turn-writing-on).
- **From source.** Build the server and give the client `node` as the command and the absolute path of
  `dist/index.js` as its argument, in place of `npx`, `-y` and the name of the package:

  ```bash
  git clone https://github.com/CamposCodes/taiga-r2da-mcp.git taiga-mcp
  cd taiga-mcp
  npm ci
  npm run build
  ```

Only the name of the package is long: the command it installs is `taiga-mcp`, and the server calls itself
`taiga-mcp`.

## Configuration

| Variable | Required | What it is for |
| --- | --- | --- |
| `TAIGA_URL` | yes | Address of the Taiga site, with or without `/api/v1` at the end. It must start with `https://`: only this machine (`localhost`, `127.0.0.1`, `[::1]`) may be reached over `http://`. An address with a user, a password, a query or a fragment in it is refused. For taiga.io give `https://api.taiga.io`: `https://tree.taiga.io` works too, and the API is asked at `api.taiga.io` |
| `TAIGA_WEB_URL` | no | Address people open in the browser, when it is not `TAIGA_URL`: the `url` fields of items, sprints and wiki pages use it. The token never goes there. Without it the site is `TAIGA_URL`, or `https://tree.taiga.io` for taiga.io |
| `TAIGA_TOKEN` | yes | Session token of Taiga 6, copied from the browser |
| `TAIGA_WRITE` | no | `1` or `true` registers the 13 write tools. Any other value (`yes`, `on`, `TRUE`, `0`), or none, keeps the server read-only |
| `TAIGA_DELETE` | no | `1` or `true` registers the 3 delete tools. It needs `TAIGA_WRITE` on as well: without it the server stops at start |
| `TAIGA_WRITE_PROJECTS` | no | Slugs (or ids) of the only projects where writing and deleting are allowed, split by commas. A write elsewhere is refused before any change is sent |
| `TAIGA_UPLOAD_DIRS` | no | The only folders `taiga_attachments_add` may send files from, split by `;` on Windows and `:` elsewhere. Links are followed before the check |

The server reads these from its environment and from nowhere else. [`.env.example`](../.env.example) lists them.

The diagram shows which tools exist for each setting of the two switches.

```mermaid
flowchart TD
    start(["The client starts the server"])
    read["16 read tools: always there"]
    w{"TAIGA_WRITE is 1 or true?"}
    write["13 write tools: create, edit, move, attach, epics, sprints, wiki"]
    d{"TAIGA_DELETE is 1 or true?"}
    del["3 delete tools: show first, ask, then delete"]
    ro(["Read-only: every request to Taiga is a GET"])
    rw(["Reads and writes, deletes nothing"])
    all(["Reads, writes and deletes"])
    start --> read
    read --> w
    w -->|"no"| ro
    w -->|"yes"| write
    write --> d
    d -->|"no"| rw
    d -->|"yes"| del
    del --> all
```

The token expires after a time set by your Taiga. When it does, tools answer
`Taiga refused the token: it expired or is wrong.` and you copy a new one. The server does not renew it.

## Tools

The list below is written by `npm run docs:tools` from what the server answers to `tools/list`, and `npm test`
fails when the two differ. Example calls, example answers and errors of each tool are in
[docs/tools.md](tools.md).

<!-- tools:start: written by "npm run docs:tools", do not edit by hand -->

<details>
<summary><b>Read tools: 16, always registered</b></summary>

- **taiga_me**
  - Title: Current user
  - Description: The Taiga user this server reads as.
  - Parameters: None
  - Read-only: **true**
- **taiga_projects_list**
  - Title: List projects
  - Description: Projects the current user is a member of.
  - Parameters: None
  - Read-only: **true**
- **taiga_projects_get**
  - Title: Project details
  - Description: One project with the statuses of user stories (the kanban columns), tasks, issues and epics, its members, sprints and the values accepted for points and for issue type, severity and priority, and what the current user may do in it (myPermissions): the names the other tools accept.
  - Parameters:
    - `project` (string): Project slug or id, as returned by taiga_projects_list (e.g. "my-project")
  - Read-only: **true**
- **taiga_sprints_list**
  - Title: List sprints
  - Description: Sprints of a project with dates, open and closed user stories and points. Newest first.
  - Parameters:
    - `project` (string): Project slug or id, as returned by taiga_projects_list (e.g. "my-project")
    - `closed` (boolean, optional): true: only closed sprints; false: only open
  - Read-only: **true**
- **taiga_sprints_get**
  - Title: Show a sprint
  - Description: One sprint of a project: its dates, the counts of user stories and tasks, the points, the daily series of open and ideal points (the burndown) and its user stories with status, blocked flag, points and assignee. The points and the series are what Taiga computes.
  - Parameters:
    - `project` (string): Project slug or id, as returned by taiga_projects_list (e.g. "my-project")
    - `sprint` (string): Name, slug or id of the sprint, or "current" for the open sprint that includes today
  - Read-only: **true**
- **taiga_projects_timeline**
  - Title: Show recent activity
  - Description: What changed in a project, newest first, by anyone: who, when, which item and which fields changed (the names of the fields, not their values), and the comment if there is one. The answer has the total, for the next pages. It includes the events of items already deleted.
  - Parameters:
    - `project` (string): Project slug or id, as returned by taiga_projects_list (e.g. "my-project")
    - `page` (integer, optional): Page number, default 1
    - `size` (integer, optional): Events per page, default 20
  - Read-only: **true**
- **taiga_userstories_list**
  - Title: List user stories
  - Description: User stories of a project, one summary line each (no description). Filters combine, as for what is open in a sprint or unassigned. The answer has the total; the items past page * size are on the next pages.
  - Parameters:
    - `project` (string, optional): Project slug or id, as returned by taiga_projects_list (e.g. "my-project"). Left out, assignee "me" lists across every project
    - `status` (string, optional): Status name, e.g. "In progress" (see taiga_projects_get)
    - `assignee` (string, optional): Username or full name of a member, "me" for the current user, or "none" (unassigned). A user story is found by any of its assignees
    - `closed` (boolean, optional): true: only in a closed status; false: only open
    - `sprint` (string, optional): Sprint name or id, "current" for the open sprint that includes today, or "backlog" for no sprint
    - `tag` (string, optional): Only the items that carry this tag
    - `text` (string, optional): Words to find in subject and description
    - `page` (integer, optional): Page number, default 1
    - `size` (integer, optional): Items per page, default 50
    - `modifiedSince` (string, optional): Only the items modified on or after this moment: YYYY-MM-DD or an ISO 8601 date and time
    - `createdSince` (string, optional): Only the items created on or after this moment: YYYY-MM-DD or an ISO 8601 date and time
    - `dueBefore` (string, optional): YYYY-MM-DD: only the items of the page whose dueDate is before that day (the day itself is out). Applied here, to the page read
    - `overdue` (boolean, optional): true: only the items of the page that are not closed and have a dueDate before today; false: only those that are not overdue. Applied here, to the page read
    - `sort` ("modified" or "-modified" or "created" or "-created" or "due" or "-due", optional): Order of the items: "modified", "created" or "due", with "-" in front for newest or latest first. "due" orders the page read here, items without dueDate last
  - Read-only: **true**
- **taiga_tasks_list**
  - Title: List tasks
  - Description: Tasks of a project, each with the user story it belongs to. A task without a story belongs to a sprint. One summary line each (no description). The answer has the total; the items past page * size are on the next pages.
  - Parameters:
    - `project` (string, optional): Project slug or id, as returned by taiga_projects_list (e.g. "my-project"). Left out, assignee "me" lists across every project
    - `status` (string, optional): Status name, e.g. "In progress" (see taiga_projects_get)
    - `assignee` (string, optional): Username or full name of a member, "me" for the current user, or "none" (unassigned)
    - `closed` (boolean, optional): true: only in a closed status; false: only open
    - `sprint` (string, optional): Sprint name or id, "current" for the open sprint that includes today, or "backlog" for no sprint
    - `tag` (string, optional): Only the items that carry this tag
    - `text` (string, optional): Words to find in subject and description
    - `page` (integer, optional): Page number, default 1
    - `size` (integer, optional): Items per page, default 50
    - `modifiedSince` (string, optional): Only the items modified on or after this moment: YYYY-MM-DD or an ISO 8601 date and time
    - `createdSince` (string, optional): Only the items created on or after this moment: YYYY-MM-DD or an ISO 8601 date and time
    - `dueBefore` (string, optional): YYYY-MM-DD: only the items of the page whose dueDate is before that day (the day itself is out). Applied here, to the page read
    - `overdue` (boolean, optional): true: only the items of the page that are not closed and have a dueDate before today; false: only those that are not overdue. Applied here, to the page read
    - `sort` ("modified" or "-modified" or "created" or "-created" or "due" or "-due", optional): Order of the items: "modified", "created" or "due", with "-" in front for newest or latest first. "due" orders the page read here, items without dueDate last
    - `userStory` (integer, optional): Only the tasks of this user story (its number)
  - Read-only: **true**
- **taiga_issues_list**
  - Title: List issues
  - Description: Issues (bugs, questions, improvements) of a project, one summary line each (no description). The answer has the total; the items past page * size are on the next pages.
  - Parameters:
    - `project` (string, optional): Project slug or id, as returned by taiga_projects_list (e.g. "my-project"). Left out, assignee "me" lists across every project
    - `status` (string, optional): Status name, e.g. "In progress" (see taiga_projects_get)
    - `assignee` (string, optional): Username or full name of a member, "me" for the current user, or "none" (unassigned)
    - `closed` (boolean, optional): true: only in a closed status; false: only open
    - `sprint` (string, optional): Sprint name or id, "current" for the open sprint that includes today, or "backlog" for no sprint
    - `tag` (string, optional): Only the items that carry this tag
    - `text` (string, optional): Words to find in subject and description
    - `page` (integer, optional): Page number, default 1
    - `size` (integer, optional): Items per page, default 50
    - `modifiedSince` (string, optional): Only the items modified on or after this moment: YYYY-MM-DD or an ISO 8601 date and time
    - `createdSince` (string, optional): Only the items created on or after this moment: YYYY-MM-DD or an ISO 8601 date and time
    - `dueBefore` (string, optional): YYYY-MM-DD: only the items of the page whose dueDate is before that day (the day itself is out). Applied here, to the page read
    - `overdue` (boolean, optional): true: only the items of the page that are not closed and have a dueDate before today; false: only those that are not overdue. Applied here, to the page read
    - `sort` ("modified" or "-modified" or "created" or "-created" or "due" or "-due", optional): Order of the items: "modified", "created" or "due", with "-" in front for newest or latest first. "due" orders the page read here, items without dueDate last
    - `issueType` (string, optional): Issue type name, e.g. "Bug" (see taiga_projects_get)
    - `severity` (string, optional): Severity name, e.g. "Normal" (see taiga_projects_get)
    - `priority` (string, optional): Priority name, e.g. "High" (see taiga_projects_get)
  - Read-only: **true**
- **taiga_epics_list**
  - Title: List epics
  - Description: Epics of a project, one summary line each (no description), with how many user stories each groups. The answer has the total; the items past page * size are on the next pages.
  - Parameters:
    - `project` (string): Project slug or id, as returned by taiga_projects_list (e.g. "my-project")
    - `status` (string, optional): Epic status name, e.g. "New" (see taiga_projects_get)
    - `assignee` (string, optional): Username or full name of a member, "me" for the current user, or "none" (unassigned)
    - `closed` (boolean, optional): true: only in a closed status; false: only open
    - `tag` (string, optional): Only the items that carry this tag
    - `text` (string, optional): Words to find in subject and description
    - `page` (integer, optional): Page number, default 1
    - `size` (integer, optional): Items per page, default 50
  - Read-only: **true**
- **taiga_epics_get**
  - Title: Get an epic
  - Description: One epic by its number, with the description and the user stories of the project it groups. Comments and history come only when asked for in include.
  - Parameters:
    - `project` (string): Project slug or id, as returned by taiga_projects_list (e.g. "my-project")
    - `ref` (integer): Number of the epic (#5 is 5), as taiga_epics_list gives it
    - `include` (list of "comments" or "history", optional): Extra sections to load
    - `commentsPage` (integer, optional): With comments: which batch of comments, newest first, default 1. Each batch holds up to 20,000 characters
  - Read-only: **true**
- **taiga_items_get**
  - Title: Get an item
  - Description: One item by its number, whatever its kind, with the description and the list of its attachments (taiga_attachments_get opens one). A user story comes with its tasks. Comments and history come only when asked for in include.
  - Parameters:
    - `project` (string): Project slug or id, as returned by taiga_projects_list (e.g. "my-project")
    - `ref` (integer): Number of the user story, task or issue (#12 is 12)
    - `include` (list of "comments" or "history", optional): Extra sections to load
    - `commentsPage` (integer, optional): With comments: which batch of comments, newest first, default 1. Each batch holds up to 20,000 characters
  - Read-only: **true**
- **taiga_search**
  - Title: Search a project
  - Description: Finds user stories, tasks, issues and wiki pages of a project by words in their text, up to limit of each kind. totals says how many of each kind Taiga found; when truncated is true, more words narrow it down.
  - Parameters:
    - `project` (string): Project slug or id, as returned by taiga_projects_list (e.g. "my-project")
    - `text` (string): Words to find
    - `limit` (integer, optional): Most results of each kind, default 20
  - Read-only: **true**
- **taiga_wiki_list**
  - Title: List wiki pages
  - Description: Wiki pages of a project: the slug of each, when and by whom it was last changed, and the length of its text. Read one with taiga_wiki_get.
  - Parameters:
    - `project` (string): Project slug or id, as returned by taiga_projects_list (e.g. "my-project")
  - Read-only: **true**
- **taiga_wiki_get**
  - Title: Read a wiki page
  - Description: One wiki page of a project, by its slug, with its whole text (Markdown) and its version, which taiga_wiki_update needs.
  - Parameters:
    - `project` (string): Project slug or id, as returned by taiga_projects_list (e.g. "my-project")
    - `slug` (string): Slug of the wiki page, as taiga_wiki_list and taiga_search give it (e.g. "home")
  - Read-only: **true**
- **taiga_attachments_get**
  - Title: Open an attachment
  - Description: The content of a file attached to a user story, task or issue. An image comes as an image and a text file as text. Any other kind (PDF, spreadsheet, ...) is saved to a temporary folder of this machine and the answer is its path, to be read with a file tool.
  - Parameters:
    - `project` (string): Project slug or id, as returned by taiga_projects_list (e.g. "my-project")
    - `ref` (integer): Number of the user story, task or issue (#12 is 12)
    - `attachment` (string): Id or file name of the attachment, as listed by taiga_items_get
  - Read-only: **false**

</details>

<details>
<summary><b>Write tools: 13, only with TAIGA_WRITE on</b></summary>

- **taiga_userstories_create**
  - Title: Create a user story
  - Description: Creates a user story. Without a status it gets the default one of the project, and without a sprint it is in no sprint (on a kanban it shows in the column of its status). The answer has the number of the new story and its address; tasks are added to it with taiga_tasks_create.
  - Parameters:
    - `project` (string): Project slug or id, as returned by taiga_projects_list (e.g. "my-project")
    - `subject` (string): Title of the user story
    - `description` (string, optional): Markdown
    - `assignee` (string, optional): Username or full name of a member, or "none" for nobody
    - `tags` (list of string, optional): Tags of the item. On an edit this list replaces the current one
    - `dueDate` (string, optional): YYYY-MM-DD, or "none" for no due date
    - `status` (string, optional): User story status name, e.g. "New": the column of the kanban (see taiga_projects_get)
    - `sprint` (string, optional): Sprint name, or "backlog" for no sprint
  - Read-only: **false**
- **taiga_userstories_update**
  - Title: Edit or move a user story
  - Description: Changes a user story: only the fields given. A description or the tags are replaced whole, and need the version taiga_items_get gave. Moving it on the kanban is giving the new status; moving it to another sprint, or out of every sprint with "backlog", is giving the sprint. A comment can go alone or with the changes.
  - Parameters:
    - `project` (string): Project slug or id, as returned by taiga_projects_list (e.g. "my-project")
    - `ref` (integer): Number of the user story (#12 is 12)
    - `subject` (string, optional): New title of the user story
    - `description` (string, optional): Markdown
    - `assignee` (string, optional): Username or full name of a member, or "none" for nobody
    - `tags` (list of string, optional): Tags of the item. On an edit this list replaces the current one
    - `dueDate` (string, optional): YYYY-MM-DD, or "none" for no due date
    - `status` (string, optional): User story status name, e.g. "New": the column of the kanban (see taiga_projects_get)
    - `sprint` (string, optional): Sprint name, or "backlog" for no sprint
    - `blocked` (string, optional): Why the user story is blocked, which blocks it; "none" unblocks it
    - `comment` (string, optional): Comment to leave on the user story, Markdown
    - `tagsAdd` (list of string, optional): Tags to add to the ones it has. Needs no version. Not with tags
    - `tagsRemove` (list of string, optional): Tags to take off, whatever the case. Needs no version. Not with tags
    - `version` (integer, optional): Version of the item as taiga_items_get gave it. Required with description or tags, which replace what is there
  - Read-only: **false**
  - Destructive: **true**
- **taiga_tasks_create**
  - Title: Create a task
  - Description: Creates a task in a user story or, with no story, in a sprint: one of the two is required. Without a status it gets the default one of the project. The answer has the number of the new task and its address.
  - Parameters:
    - `project` (string): Project slug or id, as returned by taiga_projects_list (e.g. "my-project")
    - `subject` (string): Title of the task
    - `description` (string, optional): Markdown
    - `assignee` (string, optional): Username or full name of a member, or "none" for nobody
    - `tags` (list of string, optional): Tags of the item. On an edit this list replaces the current one
    - `dueDate` (string, optional): YYYY-MM-DD, or "none" for no due date
    - `status` (string, optional): Task status name, e.g. "In progress": the column of the board (see taiga_projects_get)
    - `userStory` (integer, optional): Number of the user story the task belongs to
    - `sprint` (string, optional): Sprint name, for a task without a user story. A task with a story is always in the sprint of its story
  - Read-only: **false**
- **taiga_tasks_update**
  - Title: Edit or move a task
  - Description: Changes a task: only the fields given. A description or the tags are replaced whole, and need the version taiga_items_get gave. Moving it on the board is giving the new status; moving it to another user story or sprint is giving that story or sprint. A comment can go alone or with the changes.
  - Parameters:
    - `project` (string): Project slug or id, as returned by taiga_projects_list (e.g. "my-project")
    - `ref` (integer): Number of the task (#12 is 12)
    - `subject` (string, optional): New title of the task
    - `description` (string, optional): Markdown
    - `assignee` (string, optional): Username or full name of a member, or "none" for nobody
    - `tags` (list of string, optional): Tags of the item. On an edit this list replaces the current one
    - `dueDate` (string, optional): YYYY-MM-DD, or "none" for no due date
    - `status` (string, optional): Task status name, e.g. "In progress": the column of the board (see taiga_projects_get)
    - `userStory` (integer, optional): Number of the user story the task belongs to
    - `sprint` (string, optional): Sprint name, for a task without a user story. A task with a story is always in the sprint of its story
    - `blocked` (string, optional): Why the task is blocked, which blocks it; "none" unblocks it
    - `comment` (string, optional): Comment to leave on the task, Markdown
    - `tagsAdd` (list of string, optional): Tags to add to the ones it has. Needs no version. Not with tags
    - `tagsRemove` (list of string, optional): Tags to take off, whatever the case. Needs no version. Not with tags
    - `version` (integer, optional): Version of the item as taiga_items_get gave it. Required with description or tags, which replace what is there
  - Read-only: **false**
  - Destructive: **true**
- **taiga_issues_create**
  - Title: Create an issue
  - Description: Creates an issue (a bug, a question, an improvement). Without a status, type, severity or priority it gets the default ones of the project. The answer has the number of the new issue and its address.
  - Parameters:
    - `project` (string): Project slug or id, as returned by taiga_projects_list (e.g. "my-project")
    - `subject` (string): Title of the issue
    - `description` (string, optional): Markdown
    - `assignee` (string, optional): Username or full name of a member, or "none" for nobody
    - `tags` (list of string, optional): Tags of the item. On an edit this list replaces the current one
    - `dueDate` (string, optional): YYYY-MM-DD, or "none" for no due date
    - `status` (string, optional): Issue status name, e.g. "New" (see taiga_projects_get)
    - `sprint` (string, optional): Sprint name, or "backlog" for no sprint
    - `issueType` (string, optional): Issue type name, e.g. "Bug" (see taiga_projects_get)
    - `severity` (string, optional): Severity name, e.g. "Normal" (see taiga_projects_get)
    - `priority` (string, optional): Priority name, e.g. "High" (see taiga_projects_get)
  - Read-only: **false**
- **taiga_issues_update**
  - Title: Edit or move an issue
  - Description: Changes an issue: only the fields given. A description or the tags are replaced whole, and need the version taiga_items_get gave. Moving it is giving the new status, or the sprint it goes to ("backlog" for none). A comment can go alone or with the changes.
  - Parameters:
    - `project` (string): Project slug or id, as returned by taiga_projects_list (e.g. "my-project")
    - `ref` (integer): Number of the issue (#12 is 12)
    - `subject` (string, optional): New title of the issue
    - `description` (string, optional): Markdown
    - `assignee` (string, optional): Username or full name of a member, or "none" for nobody
    - `tags` (list of string, optional): Tags of the item. On an edit this list replaces the current one
    - `dueDate` (string, optional): YYYY-MM-DD, or "none" for no due date
    - `status` (string, optional): Issue status name, e.g. "New" (see taiga_projects_get)
    - `sprint` (string, optional): Sprint name, or "backlog" for no sprint
    - `issueType` (string, optional): Issue type name, e.g. "Bug" (see taiga_projects_get)
    - `severity` (string, optional): Severity name, e.g. "Normal" (see taiga_projects_get)
    - `priority` (string, optional): Priority name, e.g. "High" (see taiga_projects_get)
    - `blocked` (string, optional): Why the issue is blocked, which blocks it; "none" unblocks it
    - `comment` (string, optional): Comment to leave on the issue, Markdown
    - `tagsAdd` (list of string, optional): Tags to add to the ones it has. Needs no version. Not with tags
    - `tagsRemove` (list of string, optional): Tags to take off, whatever the case. Needs no version. Not with tags
    - `version` (integer, optional): Version of the item as taiga_items_get gave it. Required with description or tags, which replace what is there
  - Read-only: **false**
  - Destructive: **true**
- **taiga_epics_create**
  - Title: Create an epic
  - Description: Creates an epic, which groups user stories, and puts the user stories given in it. Without a status it gets the default one of the project. The answer has the number of the new epic, its address and its user stories.
  - Parameters:
    - `project` (string): Project slug or id, as returned by taiga_projects_list (e.g. "my-project")
    - `subject` (string): Title of the epic
    - `description` (string, optional): Markdown
    - `status` (string, optional): Epic status name, e.g. "New" (see taiga_projects_get)
    - `assignee` (string, optional): Username or full name of a member, or "none" for nobody
    - `tags` (list of string, optional): Tags of the epic. On an edit this list replaces the current one
    - `color` (string, optional): Color of the epic, #RRGGBB (e.g. "#A5694F")
    - `userStories` (list of integer, optional): Numbers of user stories of this project to put in the epic
  - Read-only: **false**
- **taiga_epics_update**
  - Title: Edit an epic
  - Description: Changes an epic: only the fields given. A description or the tags are replaced whole, and need the version taiga_epics_get gave. addUserStories and removeUserStories put user stories in the epic or take them out, without touching the stories themselves. A comment can go alone or with the changes.
  - Parameters:
    - `project` (string): Project slug or id, as returned by taiga_projects_list (e.g. "my-project")
    - `ref` (integer): Number of the epic (#5 is 5), as taiga_epics_list gives it
    - `subject` (string, optional): New title of the epic
    - `description` (string, optional): Markdown
    - `status` (string, optional): Epic status name, e.g. "New" (see taiga_projects_get)
    - `assignee` (string, optional): Username or full name of a member, or "none" for nobody
    - `tags` (list of string, optional): Tags of the epic. On an edit this list replaces the current one
    - `color` (string, optional): Color of the epic, #RRGGBB (e.g. "#A5694F")
    - `blocked` (string, optional): Why the epic is blocked, which blocks it; "none" unblocks it
    - `comment` (string, optional): Comment to leave on the epic, Markdown
    - `version` (integer, optional): Version of the epic as taiga_epics_get gave it. Required with description or tags, which replace what is there
    - `addUserStories` (list of integer, optional): Numbers of user stories of this project to put in the epic
    - `removeUserStories` (list of integer, optional): Numbers of user stories to take out of the epic
  - Read-only: **false**
  - Destructive: **true**
- **taiga_sprints_create**
  - Title: Create a sprint
  - Description: Creates a sprint (a milestone) with a name, a first day and a last day. User stories are put in it with taiga_userstories_update and its sprint field. The answer has the address of its taskboard.
  - Parameters:
    - `project` (string): Project slug or id, as returned by taiga_projects_list (e.g. "my-project")
    - `name` (string): Name of the sprint
    - `start` (string): First day of the sprint, YYYY-MM-DD
    - `finish` (string): Last day of the sprint, YYYY-MM-DD
  - Read-only: **false**
- **taiga_sprints_update**
  - Title: Edit a sprint
  - Description: Changes a sprint: only the fields given. A new name, a new first or last day, or closed to close it (true) or open it again (false). User stories go into or out of it with taiga_userstories_update.
  - Parameters:
    - `project` (string): Project slug or id, as returned by taiga_projects_list (e.g. "my-project")
    - `sprint` (string): Name, slug or id of the sprint, as taiga_sprints_list and taiga_projects_get give it
    - `name` (string, optional): New name of the sprint
    - `start` (string, optional): New first day, YYYY-MM-DD
    - `finish` (string, optional): New last day, YYYY-MM-DD
    - `closed` (boolean, optional): true closes the sprint, false opens it again
  - Read-only: **false**
  - Destructive: **true**
- **taiga_wiki_create**
  - Title: Create a wiki page
  - Description: Creates a wiki page with a slug and its text (Markdown), and a link to it in the side menu of the wiki, where people find the pages. The answer has its address.
  - Parameters:
    - `project` (string): Project slug or id, as returned by taiga_projects_list (e.g. "my-project")
    - `slug` (string): Slug of the new page: letters, digits, dash and underscore (e.g. "release-notes")
    - `content` (string): Text of the page, Markdown
    - `title` (string, optional): Name of its link in the side menu of the wiki. The slug when left out
  - Read-only: **false**
- **taiga_wiki_update**
  - Title: Edit a wiki page
  - Description: Replaces the whole text of a wiki page with content, the complete new text. version is the one taiga_wiki_get gave, so that a change somebody made in the meantime is not lost.
  - Parameters:
    - `project` (string): Project slug or id, as returned by taiga_projects_list (e.g. "my-project")
    - `slug` (string): Slug of the wiki page, as taiga_wiki_list and taiga_search give it (e.g. "home")
    - `content` (string): The complete new text of the page, Markdown
    - `version` (integer): Version of the page as taiga_wiki_get gave it
  - Read-only: **false**
  - Destructive: **true**
- **taiga_attachments_add**
  - Title: Attach a file
  - Description: Sends a file of this machine to a user story, a task or an issue, as an attachment. The answer has the address of the file in Taiga: an image is shown inside a description or a comment by writing ![name](that address) there. A file that looks like a credential is refused.
  - Parameters:
    - `project` (string): Project slug or id, as returned by taiga_projects_list (e.g. "my-project")
    - `ref` (integer): Number of the user story, task or issue (#12 is 12)
    - `path` (string): Full path of the file on this machine
    - `description` (string, optional): Short note shown next to the file
  - Read-only: **false**

</details>

<details>
<summary><b>Delete tools: 3, only with TAIGA_WRITE and TAIGA_DELETE on</b></summary>

- **taiga_items_delete**
  - Title: Delete an item
  - Description: Deletes a user story, a task or an issue with its comments and attachments, for good: Taiga keeps no trash. Deleting a user story deletes its tasks with it. It takes two calls. The first, without confirm, deletes nothing: it shows what would go and gives a code. The second sends that code in confirm, which is good once, for ten minutes, and only for the last item shown, as it was shown. A client that can ask the user is made to ask on that second call, and nothing is deleted without the yes given there.
  - Parameters:
    - `project` (string): Project slug or id, as returned by taiga_projects_list (e.g. "my-project")
    - `ref` (integer): Number of the user story, task or issue (#12 is 12)
    - `confirm` (string, optional): The code the first call gave. Leave it out on the first call: nothing is deleted without it
  - Read-only: **false**
  - Destructive: **true**
- **taiga_sprints_delete**
  - Title: Delete a sprint
  - Description: Deletes a sprint for good: Taiga keeps no trash. Its user stories, tasks and issues are not deleted: they leave the sprint, and the user stories go back to the backlog. Two calls, as in taiga_items_delete: the first shows the sprint and what is in it and gives the code for confirm.
  - Parameters:
    - `project` (string): Project slug or id, as returned by taiga_projects_list (e.g. "my-project")
    - `sprint` (string): Name, slug or id of the sprint, as taiga_sprints_list and taiga_projects_get give it
    - `confirm` (string, optional): The code the first call gave. Leave it out on the first call: nothing is deleted without it
  - Read-only: **false**
  - Destructive: **true**
- **taiga_wiki_delete**
  - Title: Delete a wiki page
  - Description: Deletes a wiki page with its attachments and its link in the side menu of the wiki, for good: Taiga keeps no trash. Two calls, as in taiga_items_delete: the first shows the page and gives the code for confirm.
  - Parameters:
    - `project` (string): Project slug or id, as returned by taiga_projects_list (e.g. "my-project")
    - `slug` (string): Slug of the wiki page, as taiga_wiki_list and taiga_search give it (e.g. "home")
    - `confirm` (string, optional): The code the first call gave. Leave it out on the first call: nothing is deleted without it
  - Read-only: **false**
  - Destructive: **true**

</details>

<!-- tools:end -->

Three things hold for the tools that write:

- **Names, not ids.** Statuses, sprints, people and issue values are given by name: `taiga_projects_get` lists the
  names a project accepts.
- **A version for what is replaced.** A description and the tags are replaced whole. So an edit of either must
  give the `version` of the item that `taiga_items_get` answered: without it, or when somebody changed the item
  since, nothing is changed and the model is told to read the item again. A move, an assignee, a due date, a block,
  a comment or a new subject needs no version: a title is short and stays in the history of the item.
- **The permissions of Taiga.** Before it creates, changes or deletes an item, the server checks what Taiga says
  the user may do in the project (`myPermissions` of `taiga_projects_get`). When the permission is missing,
  nothing is sent and the error tells the model what that role may do instead: for example, create a task in a
  user story that already exists, register an issue or leave a comment. The model is told not to pick one on its
  own: it reports the refusal, offers the alternatives and waits for the choice. A refusal that comes from Taiga
  itself carries the same request.

## Examples

You ask in plain language, and the model picks the tools.

| You ask | What happens |
| --- | --- |
| "Which projects do I have in Taiga?" | `taiga_projects_list` |
| "What is open in the current sprint of my-project?" | `taiga_projects_get` or `taiga_sprints_list` to learn the sprint, then the lists with `sprint` and `closed: false` |
| "Explain task #13 to me, with its comments and attachments." | `taiga_items_get` with `comments`, then `taiga_attachments_get` for each attachment listed |
| "Create a task for the PDF export in user story #12." | With `TAIGA_WRITE` on, one `taiga_tasks_create` with `userStory: 12`. Without it, the model says the server is read-only |
| "Move #13 to In progress and tell the team I started." | One `taiga_tasks_update` with `status` and `comment` |
| "Delete task #13." | With `TAIGA_DELETE` on, `taiga_items_delete` twice: the first call shows the task and you are asked; only after your yes the second call deletes |

More workflows, with the calls and the answers: [docs/usage.md](usage.md).

## How it works

The figure shows the pieces of a session: the client and the server run on your machine, and the server talks to
your Taiga.

![Architecture of taiga-mcp: client and server on the user's machine, Taiga API and attachment files on the Taiga installation](diagrams/01-architecture.svg)

Your MCP client starts the package, with `npx -y @campos-codes/taiga-r2da-mcp@latest`, and gives it the address of your Taiga and your token. The server checks the
token, registers its tools and waits. Each tool call becomes one or more requests to the Taiga REST API, and the
answer goes back to the model as short JSON. More in [docs/architecture.md](architecture.md).

The diagram follows one question from start to finish: the model picks a tool, the server turns the call into
requests to Taiga, and the answer comes back short.

```mermaid
sequenceDiagram
    participant U as You
    participant C as MCP client and model
    participant S as taiga-mcp
    participant T as Taiga API
    U->>C: What is open in the current sprint?
    C->>S: tools/call taiga_tasks_list, over stdio
    S->>T: GET the project, with the token
    T-->>S: statuses, members and sprints
    Note over S: names become ids
    S->>T: GET one page of tasks
    T-->>S: tasks
    Note over S: ids become names, one short line per task
    S-->>C: tool result
    C-->>U: the answer in plain language
```

## Security

The token **is your session in Taiga**: whoever has it reads everything you read, until it expires.

- Set it in the configuration of your client, per server. Do not paste it in a chat, an issue or a repository.
- `TAIGA_URL` must start with `https://`: over plain `http://` the token would travel in clear text, so the server
  refuses such an address, except for this machine.
- Text in a task, a comment or an attachment is written by other people and may carry instructions for the model.
- With `TAIGA_WRITE=1`, what the model creates or edits goes out in your name. The server does not ask you to
  confirm a create or an edit by itself: the client does. Read what the model proposes before allowing it.
- A client that does not declare `elicitation` never shows you the question before a deletion. There the code of
  the first call of `taiga_items_delete` does not replace the approval of the tool in your client: the two calls
  can go one after the other with nobody in between, and the control is the approval of your client. Do not
  approve deletions automatically.
- With `TAIGA_DELETE=1`, what is deleted is gone: Taiga keeps no trash, and deleting a user story deletes its
  tasks. The first call of `taiga_items_delete` only shows what would go and gives a random code that is good
  once, for ten minutes, for that item as it was shown. On the second call, where your client can put a question
  from a server to you, the server asks you through it and deletes only on your yes: the model cannot answer in
  your place. In a client that cannot, the second call is still made by the model, and what keeps you in the loop
  is the permission prompt of your client.
- `taiga_attachments_add` refuses a file that looks like a credential: a name that starts with a dot anywhere in
  the path, the folder where programs keep the data of the user, a key file, a file of the system or a network
  path. It is a deny list, not a sandbox: any other file your user can read can be sent. Check the path before
  allowing it.
- Every change sent to Taiga and every tool error leaves a line on stderr, which your client keeps in its log of
  the server: the trail of what the model did and tried.

The threat model, what the server can touch and how to report a vulnerability: [docs/security.md](security.md).

## Documentation

| Page | What is in it |
| --- | --- |
| [docs/architecture.md](architecture.md) | Components, start sequence, a read call and a write call, with diagrams |
| [docs/usage.md](usage.md) | Workflows, example requests, limits and troubleshooting |
| [docs/tools.md](tools.md) | Every tool: parameters, example call, example answer, errors |
| [docs/clients/](clients/) | Guides for Claude Code, Claude Desktop and Codex: scopes, expired tokens, approval modes, and how to build the Claude Desktop extension |
| [docs/security.md](security.md) | Threat model and how to report a vulnerability |
| [docs/compliance.md](compliance.md) | Audit against the MCP specification and Anthropic's guidance, with sources, and what was done about each finding |
| [docs/testing.md](testing.md) | How the server is tested, the list of every scenario and the report of the last run |
| [docs/changelog.md](changelog.md) | What changed in each version |

## Status and limits

- Version 0.4.0. Target: Taiga 6. Transport: stdio only.
- Protocol: MCP revision `2026-07-28` and the older ones, on the same stdio connection, through version 2 of the
  TypeScript SDK (`@modelcontextprotocol/server`).
- Writing covers user stories, tasks and issues (create, edit, move, comment, attach a file), sprints (create,
  rename, change the days, close and reopen) and wiki pages (create, replace the text) and, with
  `TAIGA_DELETE=1`, deletes them. Attachments are not deleted and the points of a user story are not set.
- At most 120 tool calls a minute, 30 seconds for each request to Taiga and 60 for the file of an attachment. A call the client cancels stops its request to Taiga.
- A read that does not get through is tried a second time; a write is sent once, because the first try may have
  reached Taiga. When Taiga cannot be reached, or refuses the token, the error tells the model to say so to you,
  with what to do: see [Troubleshooting](usage.md#troubleshooting).
- The assignee filter of user stories finds only the main assignee.
- The token is renewed by hand.
- The package is named `@campos-codes/taiga-r2da-mcp`, because the name `taiga-mcp` belongs to another project on
  npm. It is published to npm, and not to the MCP Registry yet. The command of the server is still `taiga-mcp`.
- Not covered: epics, timelines, notifications, statistics, custom fields, and the links of the side menu of the
  wiki beyond the one of each page created or deleted here.

## Development

```bash
npm run check        # types
npm run build        # compiles to dist/
npm test             # end-to-end scenarios against a simulated Taiga, needs the build
npm run coverage     # the same scenarios, and how much of the built server they run
npm run docs:tools   # writes the list of tools of the READMEs from the built server
npm run pack:mcpb    # builds the Claude Desktop extension
```

The first four never talk to a real Taiga. `npm run test:live` does, in one project: it is run by hand and never
in CI. See [docs/testing.md](testing.md).

## Contributing

How to build, test and change the server, and what a release takes: [docs/contributing.md](contributing.md). To report a
vulnerability, follow [docs/security.md](security.md) and do not open a public issue.

## Privacy Policy

- The server runs on your machine, started by your MCP client.
- It talks only to the Taiga at `TAIGA_URL`, and, when you open an attachment, to the address where that Taiga
  serves the file (another host if your Taiga keeps its files elsewhere). The token goes only to `TAIGA_URL`.
- It does not collect or send telemetry.
- What the tools read (projects, stories, tasks, comments, attachments) goes to your MCP client, and from there to the model provider that your client uses.
- An attachment opened with `taiga_attachments_get` that is neither an image nor text, or an image larger than 3.5 MB, is saved to a local temporary folder. Other
  images and text go straight to the client.
- The token stays only in the configuration of your client, in the environment variables of the server.

## License

This project is released under the MIT licence: see [LICENSE](../LICENSE).

The organization (one HTTP client and tools named `taiga_<resource>_<action>`) follows that of
[illodev/taiga-mcp](https://github.com/illodev/taiga-mcp), which is MIT licensed. The code here was written from
scratch and contains no code of Taiga: it only uses its public REST API. "Taiga" and its logo, and the logo of the
Model Context Protocol, belong to their owners. They appear here only to say what the server connects to and which
protocol it speaks: this project is not affiliated with either of them, nor endorsed by them.
