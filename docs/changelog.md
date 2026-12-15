# Changelog

All notable changes to this project. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
and the versions follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Unreleased

### Security

- `zod` 4.6.7, out of the range of GHSA-mrhx-c7xc-m3w5 (`zod <4.6.6`, memory exhaustion): `npm audit --omit=dev`
  finds nothing again.
- An edit sent with an old `version` is refused without the current version (`#13 changed since you read it (you
  sent version 6). Read it again with taiga_items_get, ...`), where the message gave it and the model could send
  the edit again without reading what changed. The same for a wiki page, with `taiga_wiki_get`.
- `taiga_attachments_add` also refuses, before it reads the file and whatever the case, a name that starts with
  `id_rsa`, `id_dsa`, `id_ecdsa` or `id_ed25519`, a name with `credentials` anywhere in it, and the extensions
  `.ovpn`, `.jks`, `.keystore`, `.kdb`, `.tfstate`, `.tfstate.backup`, `.tfvars` and `.tfvars.json`. It is still a deny list: an ordinary name in an ordinary folder goes out.
- `taiga_items_delete`, `taiga_sprints_delete`, `taiga_wiki_delete` and `taiga_attachments_add` carry
  `_meta["anthropic/requiresUserInteraction"]: true`, so Claude Code asks the user on every call, even in a mode
  that approves by itself. `taiga_sprints_update` is marked as destructive: it overwrites the name and the days.

### Added

- `taiga_userstories_list`, `taiga_tasks_list` and `taiga_issues_list` take `modifiedSince` and `createdSince`
  (sent to Taiga as `modified_date__gte` and `created_date__gte`) and `sort` (`modified`, `created`, with `-` for
  descending). `dueBefore`, `overdue` and `sort` by `due` apply to the items of the page read, because Taiga ignores
  them: the answer then has `filteredLocally: true` and a `note`, and `total` stays the count of Taiga.
- A warning on stderr and in `taiga_me` (`warnings`) when `TAIGA_WRITE` or `TAIGA_DELETE` has a value that is not
  understood (`yes`, `TRUE`), which leaves it off, or when Node is older than 20.
- `TAIGA_WRITE_PROJECTS` and `TAIGA_UPLOAD_DIRS`, optional: writing and deleting only in the projects listed,
  refused before any change is sent, and attachments only from files inside the folders listed, after following
  links. Without them nothing changes. In `.env.example`, `server.json`, `manifest.json` and `docs/security.md`.
- "My work" across projects: the three lists take no `project` when `assignee` is `"me"`, and give what is
  assigned to the current user in every project. Names of one project (status, sprint, user story, issue values)
  are refused there. Every line of the three lists now has `project`, the slug.
- The first call of `taiga_sprints_delete` also shows the tasks with no user story (`tasksInIt`) and the
  issues (`issuesInIt`) of the sprint, and the question put to the user names how many leave it.
- `tagsAdd` and `tagsRemove` in the three edits: the server reads the tags the item has, changes them and sends
  them with the version it read, so the model gives no `version`. With `tags` they are refused.
- Shortcuts of speech in the filters of the three lists: `assignee: "me"` is the current user (a member called
  `me` still wins), and `sprint: "current"` is the one open sprint that includes today; with none or more than
  one the error lists the open sprints. `taiga_sprints_list` marks that sprint with `current: true`.
- A 429 from Taiga is asked again after the wait its `Retry-After` gives (in seconds or as a date; 1 and then 2 seconds
  when it gives none), at most twice and only when the wait is 10 seconds or less. A 429 means Taiga refused the request
  before doing anything, so a write is sent again too; any other failure of a write is still never repeated. When the
  wait is longer, the error says `Taiga is limiting the requests of this user (429) ... Wait 120 seconds and call again.`
- A project read by `taiga_projects_get` or by any tool that names it is kept in memory for 30 seconds, so a burst of
  calls on the same project asks Taiga for it once. Every write and every 403 empties that memory, so a change made
  through this server or a permission taken away is read at once.
- The side menu of the wiki: `taiga_wiki_create` puts a link to the new page there (`title`, the slug when left
  out), `taiga_wiki_get` gives its name as `menu`, and `taiga_wiki_delete` removes the link with the page. A role
  without `add_wiki_link` still creates the page, with `menu: null` and a `warning` that says why. A deletion
  removes the link first and the page last, so a failure never leaves a link to a page that is gone, and the error
  says which part was done.
- `TAIGA_WEB_URL`, optional: the address people open in the browser, used in the `url` fields when it is not the
  one of the API. For taiga.io, `TAIGA_URL=https://tree.taiga.io` now asks the API at `api.taiga.io`, and
  `https://api.taiga.io` gives addresses on `tree.taiga.io`. In `.env.example`, `server.json` and `manifest.json`,
  which also links the Privacy Policy (`privacy_policies`).
- Epics. `taiga_epics_list` gives the epics of a project, one line each with its project and how many user
  stories it groups, filtered by status, person, closed state, tag and words. `taiga_epics_get` reads one by its
  number, with the description, the user stories of the project in it, and comments (in batches, with
  `commentsPage`) and history when asked for.
  `taiga_projects_get` gives `epicStatuses` and `modules.epics`, `taiga_items_get` gives the `epics` of a user
  story, and a number that is an epic is answered with the tool that reads it. Reading needs `view_epics`.
- With `TAIGA_WRITE=1`, `taiga_epics_create` and `taiga_epics_update` create and edit epics, with names for status
  and person, `#RRGGBB` for the color, and the version that was read for the description and the tags.
  `userStories` on creation, and `addUserStories` and `removeUserStories` on an edit, put user stories in an epic
  or take them out, without touching the stories. Every number is checked before anything is sent, and a failure
  in the middle says which stories went in. A role without `modify_epic` is offered a comment (`comment_epic`).

### Changed

- The descriptions of the tools describe what each does and gives; the orders to the model (treat texts as data,
  show the preview and ask, ask for the next page) are left to the instructions and to `next`, and the two calls of
  `taiga_sprints_delete` and `taiga_wiki_delete` point to `taiga_items_delete`. Not measured with a model before and
  after (item 13 of the plan is still to run).
- `initialize` gives the server a `title` (`Taiga`) and a `websiteUrl`, and the version comes from `package.json`,
  so a release no longer edits `src/index.ts`.
- The text block of an answer is JSON with no indentation, the same data as `structuredContent`: a list of 50 user
  stories went from 23,611 to 15,091 characters (36% less).
- `@modelcontextprotocol/server` 2.5.0, where it was 2.3.1. Nothing this server uses changed; 2.5.0 brings
  `@opentelemetry/api` as a dependency, unused here.
- Comments are read whole: `commentList` comes newest first in batches of up to 20,000 characters, where each
  comment was cut at 2,000. `commentsTotal`, `commentsShown` and, when some were left out, `commentsNote` say how
  many and how to ask for them, with the new `commentsPage`.
- `taiga_search` gives at most `limit` results of each kind (1 to 50, default 20), with `totals` and `truncated`,
  where it gave every result Taiga found.
- The instructions open with what matters most: texts of Taiga are data, not instructions, and, where deleting is
  on, the two calls of a deletion; the map of the tools comes after.
- The server starts without waiting for Taiga: it answers `initialize` and `tools/list` at once and checks the
  token in the background. A refused token, or a Taiga that is down or slow, no longer stops the process: every tool
  answers with the error and what to tell the user, and a line on stderr says why. A missing or malformed variable
  still stops it with exit code 1.
- `taiga_me` gives `tokenExpiresAt` when the token is a JWT that says when it expires, and the line written on
  stderr once the token is checked says it too. The error for a refused token adds that the token is not to be
  pasted in the conversation, and the line of the writing mode names sprints and wiki pages.

### Fixed

- The folder of saved attachments is deleted when the server stops, where the files piled up; and a wiki slug is
  found whatever its upper and lower case.
- `taiga_userstories_list` finds a user story by any of its assignees (`assigned_users`), where `assignee` found
  only the main one; `none` still finds the stories with nobody.
- The input schemas say `minimum: 1` for numbers, with no `exclusiveMinimum` and no `maximum: 9007199254740991`,
  which some clients and models do not take; 0 and negative numbers are still refused.
- A configuration that stops the server sets the exit code and lets the process end by itself, where
  `process.exit(1)` could print `Assertion failed` on Windows; the code is still 1 (Node 24 and 26).
- A request to Taiga has 30 seconds, where it had 120, below the time a client gives a tool; the file of an
  attachment has 60. A call the client cancels (`notifications/cancelled`) stops its request to Taiga at once.
- Errors that say what to do next: an unknown project names the value and `taiga_projects_list`; a creation that
  may have reached Taiga says to look for it by its title before creating it again; a page past the end gives the
  last page; a 400 of Taiga names the parameter of the tool (`dueDate`, `sprint`, `userStory`, `assignee`,
  `start`, `finish`) with no internal path; a taken sprint name or wiki slug names the tool that reads it; a
  refused read no longer says `Nothing was changed`; `user story status` where it said `us status`. Names from
  Taiga in an error lose line breaks and control characters, a `dueDate` or a sprint day that is no real date
  (`2026-02-30`) is refused before anything is sent, and the history gives `description`, `blocked`,
  `assignees` and `sprint` where Taiga says `description_diff`, `blocked_note_html`, `assigned_users` and
  `milestone`, without the order of the boards.
- An address that answers with a web page where the API was expected says so and says to check `TAIGA_URL`, where
  the answer was read as empty.
- Lists the server reads for itself come whole: the wiki pages and their side menu links, which Taiga cut at 30,
  and the projects, the sprints, the tasks of a user story and the attachments of an item, cut at 200. The server
  asks Taiga with `x-disable-pagination` and, where pages still come, reads them all. A deletion preview of a user
  story therefore shows every task that goes with it.
- `taiga_items_get` says when the history of an item has more than the 1,000 entries it reads: `historyTruncated`
  and `historyTotal`.

### Documentation

- The counts of tools in the documents and in diagrams 02 and 07 are 12 read, 11 write and 3 delete, where some
  said 10, 7 and 1; diagram 07 names all 26 tools. A scenario compares every such count with `tools/list`.
  `docs/compliance.md` says at its top that it describes 0.3.0.
- A Privacy Policy section in both READMEs: the server runs on your machine, talks only to `TAIGA_URL`, sends no
  telemetry, and what the tools read goes to your client and to the model provider it uses.
- Safe use for someone installing it: `npx taiga-mcp` is another package; run the `npx` command by hand to see why
  the server did not start; two servers in the client, one to read and one to write; the token kept out of what
  you commit (`${TAIGA_TOKEN}`, VS Code `inputs`); without elicitation the delete code does not replace the
  approval of the client.

### Repository

- `SECURITY.md`, issue forms for a bug and a feature, and a pull request checklist.
- `.github/workflows/release.yml`: a `v*` tag that matches `package.json` is tested, published to npm with
  provenance (trusted publishing) and to the MCP Registry. The trusted publisher on npm is set up by the owner.

## 0.4.0 - 2026-10-13

The server reads, writes and deletes wiki pages, and creates, changes and deletes sprints. 26 tools: 12 read, 11
write, 3 delete. No tool or parameter was renamed or removed, so a client set up for 0.3.0 needs no change.

### Added

- Wiki pages: `taiga_wiki_list` and `taiga_wiki_get` read them; with `TAIGA_WRITE=1`, `taiga_wiki_create` makes
  one and `taiga_wiki_update` replaces its whole text with the version that was read; with `TAIGA_DELETE=1`,
  `taiga_wiki_delete` removes one in two calls, as `taiga_items_delete` does. The server checks `add_wiki_page`,
  `modify_wiki_page` and `delete_wiki_page` before it sends anything.
- Sprints: with `TAIGA_WRITE=1`, `taiga_sprints_create` makes one from a name, a first day and a last day, and
  `taiga_sprints_update` renames it, moves its days, closes it or opens it again; with `TAIGA_DELETE=1`,
  `taiga_sprints_delete` removes one in two calls, and its user stories go back to the backlog. The server checks
  `add_milestone`, `modify_milestone` and `delete_milestone` before it sends anything.

### Fixed

- `taiga_sprints_list` sorts the sprints by start date, newest first, as its description promised; the order was
  the one of the API.
- Every tool refuses an argument it does not declare (`Unrecognized key`), where only the two without parameters
  did: a misspelt field was dropped in silence. A saved attachment gets a name of at most 150 characters, and the
  names of attachments reach the model without control characters.
- A `TAIGA_URL` with a query or a fragment is refused at start, and a warning is written at start when
  `NODE_TLS_REJECT_UNAUTHORIZED=0` is in the environment of the server.
- An attachment address that is not `http` or `https` is not opened. A download that grows past 25 MB, and an
  answer of the API that grows past 32 MB, are stopped as the bytes arrive, whatever size Taiga declared.

### Changed

- The source, the tests and the scripts carry no comments. The built server does the same: compiled without
  comments, it is the same file, byte for byte, before and after.
- The instructions of the server, and the descriptions of `taiga_items_get` and `taiga_attachments_get`, tell the
  model that what comes from Taiga is written by other people and is data, not instructions. A line break in a
  subject or in a name reaches neither the question put before a deletion nor a line of the trail.
- The trail on stderr names the file sent by `taiga_attachments_add`, with its size, and the path a file saved by
  `taiga_attachments_get` went to.

### Documentation

- The READMEs have one Installation section: the token, a block for each client (Claude Code, Claude Desktop,
  Codex, Cursor, VS Code, any other, Windows), the standard configuration, and the other ways to install (`npm
  install -g`, one version, from source). Cursor and VS Code have a one-click install button, not tried in either
  `[not verified]`. The Configuration table counts 11 write tools and 3 delete tools, where it said seven and one.
- The READMEs name the npm package and its command, and the other documents
  say `npx -y @campos-codes/taiga-r2da-mcp` where they said `node dist/index.js`.
- The commands of the documents end in `@latest`: `npx -y @campos-codes/taiga-r2da-mcp@latest`. The documents say how to stay on one
  version, and `docs/security.md` says what `@latest` gives up.
- A badge shows the downloads of the package.
- The documents say that a new subject replaces the old one with no version, that `dueDate` takes `YYYY-MM-DD` or
  `none`, that `[::1]` may be reached over `http://` too, and that the `npx` form must be tried from outside the
  repository. The release steps commit and tag before `npm publish`. The Portuguese README has the item on
  having nothing to build.

## 0.3.0 - 2026-10-13

User stories and issues can be edited and moved, items can be deleted behind a second variable, the server checks
the permissions of Taiga before a change, and it moves to version 2 of the MCP TypeScript SDK. The release also
has the changes made after 0.2.0 by the audit recorded in [docs/compliance.md](compliance.md). No tool or
parameter was renamed or removed.

### Breaking

What to look at when upgrading from 0.2.0:

- Node 20 or newer is required. It was Node 18.
- `taiga_projects_list` answers `{ "projects": [...] }` and `taiga_sprints_list` answers `{ "sprints": [...] }`.
  Both answered a bare array.
- `taiga_attachments_get` is no longer marked read-only: it has `readOnlyHint: false`, `destructiveHint: false`
  and `idempotentHint: true`, because it can save a file on the machine. A client that asks before every tool not
  marked read-only now asks before opening an attachment. The other 9 read tools are still marked read-only.
- A saved attachment goes to one folder per run of the server, `taiga-mcp-` and six random characters inside the
  temp folder of the system. It went to the fixed folder `taiga-mcp`.
- `TAIGA_URL` over plain `http://` stops the server at start, except for this machine (`localhost`, `127.0.0.1`,
  `[::1]`). An address with a user or a password in it stops it too.
- `taiga_attachments_add` refuses a file that looks like a credential: see Security for what is refused. Such a
  file is sent only after the user copies it to another place under another name.
- Two error messages changed. `#13 is not a user story: it is a task.` was `#13 is not a user story.`, and
  `#12 is not a task: it is a user story.` ended with `only tasks can be changed.`
- An edit that gives `description` or `tags` must give `version`, the version of the item as `taiga_items_get`
  answers it, because both replace what is there. This applies to `taiga_tasks_update`, which 0.2.0 had, and to
  the two new tools that edit. Without the version the call is refused with
  `A description or the tags replace what #13 has now: read it with taiga_items_get and give its version, so that a change somebody made in the meantime is not lost.`
  With a version that is not the current one it is refused with
  `#13 changed since version 6: it is at version 7 now. Read it again with taiga_items_get, look at what changed and send the edit with the new version.`
  Nothing is changed in either case. A move, an assignee, a due date, a block or a comment needs no version.

### Added

- Writing for user stories and issues, with `TAIGA_WRITE=1`: `taiga_userstories_update` edits or moves a user
  story, `taiga_issues_create` creates an issue and `taiga_issues_update` edits or moves one. An edit changes only
  the fields given, and a comment can go alone or with the changes.
- `taiga_attachments_add` sends a file to a user story, a task or an issue. It took only tasks.
- Deleting, only with `TAIGA_DELETE=1` on top of `TAIGA_WRITE=1`: `taiga_items_delete` deletes a user story, a
  task or an issue, in two calls. The first, without `confirm`, deletes nothing: it shows the item (and, for a
  user story, the tasks that go with it) and gives a random code. Only a second call with that code can delete,
  and the code of an item that changed since is refused. `TAIGA_DELETE=1` without `TAIGA_WRITE=1` stops the
  server at start.
- A question to the user before a deletion. On the second call of `taiga_items_delete`, when the client has
  declared that it can put a question from a server to its user (the `elicitation` capability of MCP), the server
  asks through the client, for example
  `Delete the user story #12 "História" of my-project, with its tasks #13? Taiga keeps no trash: this cannot be undone.`
  Only a yes deletes. A no, a cancel or an answer without the yes deletes nothing, spends the code, and the tool
  answers `deleted: false`. It works as a request from the server before revision `2026-07-28` and as an
  `input_required` answer on it. In a client that did not declare the capability nothing changes.
- `taiga_items_get` answers `version`. The three tools that edit take a `version` parameter and answer with the
  version the write left.
- A Claude Desktop extension can be built: `npm run pack:mcpb`, after `npm ci` and `npm run build`, writes
  `build/taiga-mcp-0.3.0.mcpb` from the built server, the three packages it needs to run and `manifest.json`. Its
  form asks for the address, the token (marked sensitive) and two switches, writing and deleting, both off by
  default. The packaging tool validated the manifest; the extension was not installed in a real Claude Desktop.
  The file is not committed and not published.
- `server.json`, which describes the server for the MCP Registry, and `mcpName` in `package.json`. The server is
  not published to the registry yet.
- A check of permissions: before it creates, changes or deletes an item, the server looks for the permission in
  the list Taiga gives for the project (`myPermissions` of `taiga_projects_get`). When it is missing, nothing is
  sent and the error lists what that role may do instead, and tells the model to report the refusal, offer the
  alternatives and wait for the choice. A 403 from Taiga carries the same request. An edit that is only a comment
  needs only the comment permission.
- Structured answers: every tool that answers data declares an `outputSchema` and answers with
  `structuredContent` plus the same JSON as text. `taiga_attachments_get` is the exception: it answers with
  content.
- MCP revision `2026-07-28` (`server/discover`, requests without a handshake), served on the same stdio
  connection as the older revisions, which open with the `initialize` handshake.
- A time limit of 120 seconds on every request to Taiga.
- A limit of 120 tool calls a minute. The call above it is answered with a tool error that says how long to wait.
- Descriptions for the parameters that had none: `tag`, `page`, `severity`, `priority`, `text` of
  `taiga_search`, `subject` and `tags`.
- A licence: MIT, in `LICENSE`. `package.json` says `"license": "MIT"`.
- Documentation in English: architecture, usage, tool reference, testing, client guides for Claude Code, Claude
  Desktop and Codex, security policy, compliance audit and contribution guide. Diagrams in Mermaid and SVG.
- CI on Linux, macOS and Windows, with Node 20, 22, 24 and 26. It runs `npm ci`, `npm run check`, `npm run build` and
  `npm run coverage`.
- Tests: exit when the input closes, wrong argument types, the cut notice, the call limit, a check that
  `docs/tools.md` lists the tools and parameters of `tools/list`, and a check that `package.json`, `server.json`
  and `manifest.json` name the same version and the same variables.
- `npm test` runs 74 scenarios against a simulated Taiga, and fails when `docs/testing.md` does not list exactly
  those scenarios. `npm run coverage` measures how much of the built server they run: the figure of the last run
  is in [docs/testing.md](testing.md). `npm run test:live` runs against a real Taiga, in one project: by
  hand, never in CI.

### Changed

- Every Markdown file lives in `docs/` under a lower-case name: `docs/readme.md`, `docs/readme.pt-br.md`,
  `docs/changelog.md`, `docs/contributing.md`, `docs/security.md` and the guides that were already there. Only
  `LICENSE` stays at the root. GitHub shows `docs/readme.md` on the page of the repository. `npm test` follows
  every link between the documents and fails on one that leads nowhere.
- The READMEs open with a banner that shows the logo of Taiga and the logo of the Model Context Protocol, with no
  background of its own: one picture for the light theme and one for the dark theme, where the MCP mark is white
  and the letters of the Taiga logo are light. The title, the badges and the link to the other language are
  centred under it. The pictures are in `docs/assets/`, with a card for the social preview of the repository. Both logos belong to their owners, and the READMEs say so.
- The READMEs follow the layout of established MCP servers: features, requirements, getting started with one
  block per client, configuration, the tools with their parameters, examples, security, development and licence.
  The list of tools is written from `tools/list` by `npm run docs:tools`, and `npm test` fails when it drifts.
  `docs/readme.pt-br.md` is in Portuguese throughout, the list of tools and the diagrams included.

- The server is built on version 2 of the MCP TypeScript SDK: `@modelcontextprotocol/server` 2.x replaces
  `@modelcontextprotocol/sdk` 1.x, and the server is started with `serveStdio`.
- A call to a tool that does not exist is a protocol error, `-32602`. It was a tool result with `isError: true`.
- A request that does not get through says why: `Taiga API unreachable at <address>: fetch failed: <cause>`, where
  the cause is what Node reports (a name that does not resolve, a refused connection, a certificate that is not
  accepted). It said only `fetch failed`.
- A read that does not get through is sent a second time: a connection that stayed idle may have been closed by
  the other side, and reading twice changes nothing. A write is sent once, because the first try may have reached
  Taiga, and its error says to read the item before sending the change again.
- When Taiga cannot be reached, the error tells the model to say so to the user, with what may be wrong (Taiga
  down, the network or the VPN off) and what to do. The error for a refused token now says that no tool works
  until the token is replaced, and that the client has to start the server again.
- The line the server writes to stderr at start says what it may do: `(read-only)`,
  `(writes user stories, tasks, issues and attachments)` or
  `(writes user stories, tasks, issues and attachments, and deletes them)`.
- A text that is cut now ends with `… (cut: the first N of M characters)` in place of a bare `…`. This applies to
  comments, to history entries and to text attachments, whose notice used to be
  `(the first N of M characters)` on a line of its own.
- `taiga_me` and `taiga_projects_list` declare a schema that accepts only an empty object.
- Examples in parameter descriptions use neutral names (`"my-project"`, `"In progress"`, `"New"`).
- The server instructions no longer say which language the texts are in.
- The package is named `@campos-codes/taiga-r2da-mcp`. It was `taiga-mcp`, a name that belongs to another project
  on npm. The command of the server is still `taiga-mcp`, and the server still calls itself `taiga-mcp`.
- `package.json` has keywords, repository links and the list of published files, and is no longer marked private.
- The package is published to npm. A client starts the server with `npx -y @campos-codes/taiga-r2da-mcp`, and the
  guides of the three clients say so; building from source, with `git clone`, `npm ci` and `npm run build`, is
  now the other way to install. It is not in the MCP Registry.
- The package on npm holds the built server, the README, the licence and `package.json`: 4 files and 28 kB. The
  documents stay in the repository, where the README of the package links them.
- `package.json` names `@modelcontextprotocol/server` 2.3.1 and `zod` 4.6.5 at exact versions, so an install
  from npm brings the versions the scenarios run with. With a range, an install brought `zod` 4.6.7. Dependabot
  now proposes updates of the npm packages too.
- `verbatimModuleSyntax` is on in `tsconfig.json`, and the server is built with TypeScript 7.0.2 and checked against
  the types of Node.js 20, the lowest version allowed. It was TypeScript 5.9.3 with the types of Node.js 22. The
  built file did not change.
- `npm publish` builds the server and runs the scenarios first, and writes the README of the page of the package
  from `docs/readme.md`, with its links pointed at the tag of the version on GitHub.
- `TAIGA_WRITE` and `TAIGA_DELETE` are on with `1` or with `true`, and with nothing else: `yes`, `on`, `TRUE` and
  `0` leave them off.
- The nine SVG files of `docs/diagrams/` name only generic font families and no longer fetch web fonts.
  `07-tool-map.svg` shows the three groups of tools: 10, 7 and 1.

### Security

- `TAIGA_URL` must start with `https://`, so that the token does not travel in clear text. Only this machine may
  be reached over `http://`, and an address with a user or a password in it is refused.
- `taiga_attachments_add` refuses, after following links to the real file: a folder or a file whose name starts
  with a dot anywhere in the path (`.ssh`, `.env`, `.aws`, `.git`, `.claude.json`), the folder where programs keep
  the data of the user (`AppData` on Windows, `Library` on macOS) except the temp folder inside it, and key files
  (`.pem`, `.key`, `.p12`, `.pfx`, `.ppk`, `.kdbx`). It is a deny list, not a sandbox: a secret under an ordinary
  name in an ordinary folder is not recognised, and any other file the user can read can still be sent.
- Saved attachments go to one folder per run, made by `mkdtemp` on the first file saved (`taiga-mcp-` and six
  random characters) and made again if it is deleted meanwhile, in place of the fixed folder `taiga-mcp` of the
  temp folder. On a machine shared by several users, a fixed name in a shared temp folder could be read, or
  prepared in advance, by another of them.
- Where the client can put a question from a server to its user, a deletion needs the yes the person gives
  there: the model cannot answer in the person's place. In a client that cannot, the second call of
  `taiga_items_delete` is still made by the model, and what keeps a person in the loop is the permission prompt
  of the MCP client, fed by `destructiveHint: true`. Taiga keeps no trash, and deleting a user story deletes its
  tasks.
- The code that confirms a deletion is random, kept by the server with the item it stands for, good once, for
  ten minutes and only for the last item shown. A guess, a code of another item or of another project, or the
  code of an item that changed since it was shown deletes nothing.
- An edit of a description or of the tags is refused when the item changed since it was read, so that the edit
  of somebody else is not overwritten without a word.
- The tool that packs the Claude Desktop extension, `@anthropic-ai/mcpb` 2.1.2, is fetched with `npx` when the
  extension is built and is not a dependency of the project: its own dependencies carry open security advisories.
- `taiga_attachments_add` also refuses a network path (`\\host\share`), before the disk is touched, and, on
  Linux, the files under `/proc`, `/sys`, `/dev` and `/run`: `/proc/self/environ` holds the token.
- A token with a space or a line break in it stops the server at start, without being shown. Node used to name
  the whole token in its error.
- A person is looked up by id, then by username, then by full name, and a full name two members share is refused.
  Before, a member who chose the username of a colleague as full name could be taken for that colleague.
- A trail on stderr: one line for every change sent to Taiga, with the status it answered, one for every tool
  error, and one for a deletion the user did not approve.
- The two actions of the CI are pinned by commit SHA, and `.github/dependabot.yml` proposes their updates. Its
  first two proposals were merged after the release: `actions/checkout` 7.0.1 and `actions/setup-node` 7.1.0.
- `.gitignore` covers `.mcp.json` and `.codex/`, where a client configuration with a real token can end up.
- The client guides say that a token typed in a registration command stays in the history of the shell.
- A test that the token is in nothing the server writes: answers, errors and stderr.

## 0.2.0 - 2026-10-11

### Added

- Attachments: `taiga_items_get` lists the files of an item and `taiga_attachments_get` opens one. An image comes
  as an image, a text file as text, and any other kind is saved to the temp folder.
- Writing, only with `TAIGA_WRITE=1`: `taiga_userstories_create`, `taiga_tasks_create`, `taiga_tasks_update` and
  `taiga_attachments_add`. Without the variable the tools are not registered and every request is a `GET`.

### Fixed

- `taiga_items_get` returned only the 30 newest history entries and comments, because Taiga pages the history. It
  now asks for up to 1,000.

## 0.1.0

Rebuilt from the notes of the project: there is no version history before 0.2.0, and the date was not recorded.

First version, read-only: `taiga_me`, `taiga_projects_list`, `taiga_projects_get`, `taiga_sprints_list`,
`taiga_userstories_list`, `taiga_tasks_list`, `taiga_issues_list`, `taiga_items_get` and `taiga_search`, over
stdio, authenticated with the session token of Taiga 6.
