# ai-extensions

[English](README.md) · [中文](README.zh-CN.md)

> A one-page map of the DeepSeek Harness skills, plugins and CLIs I build and run every day.

Every project below was written for my own workflow and is still installed on this machine. The point of this repository is recall: when I need "the plugin that plays a sound when a run finishes" or "the board CLI", the answer is one screen away instead of buried in fifteen checkouts. Most extensions are indexed here and keep their code in separate repositories; `converge` is the exception, with its complete skill source in [`skills/converge/`](skills/converge/SKILL.md) so it can be maintained and distributed together.

## Index

| Project | Kind | What it does | Package | Status |
|---|---|---|---|---|
| [using-memory](#using-memory) | skill + DSH bundle | Cross-session memory: rules in `SPEC.md`, facts in `MEMORY.md`, operations in `log/`, documents retrieved on demand | `@wayblink/using-memory-dsh` 0.1.0 | In use |
| [KanbanPlus](#kanbanplus) | skill + DSH bundle + CLI | Shared board plus the `/kb-loop` continuous multi-model delivery loop — CLI, MCP, HTTP, Web UI and harness adapters over one event-sourced board | `@wayblink/kanbanplus-dsh` 0.3.0 | In use |
| [converge](#converge) | skill (embedded source) | Three-chair review: a writer and independent reviewers revise and re-review a plan until it converges or hits the round limit | No npm package · 1.0.0 | In use |
| [dsh-phrase](#dsh-phrase) | DSH plugin | Save the lines you type often, then drop one into the composer | `dsh-phrase` 0.3.0 | In use |
| [dsh-notification-sound](#dsh-notification-sound) | DSH plugin | Completion and failure sounds, so a long run doesn't end in silence | `dsh-notification-sound` 0.1.0 | In use |
| [dsh-scripts](#dsh-scripts) | DSH plugin | One-shot tasks and long-lived services, managed from the right sidebar | `dsh-scripts` 0.1.0 | In use |
| [dsh-markdown-review](#dsh-markdown-review) | DSH plugin | Markdown preview inside the native round-diff review panel | `@wayblink/dsh-markdown-review` 0.1.0 | In use |
| [dsh-flashcards](#dsh-flashcards) | DSH plugin | Turn a conversation or a document into cards you flip in the sidebar | `dsh-flashcards` 0.1.0 | In use |
| [dsh-pdf-toc](#dsh-pdf-toc) | DSH plugin | PDF outline (contents) navigation and clickable link annotations for the built-in PDF preview | `dsh-pdf-toc` 0.1.0 | In use |
| [dsh-feishu-sync](#dsh-feishu-sync) | DSH plugin | Sync Feishu group chats into local SQLite and browse/search them in the right sidebar | `dsh-feishu-sync` 1.2.1 | In use |
| [dsh-workbench](#dsh-workbench) | DSH plugin | Save the current plugins and config as a workbench template and switch the whole setup in one click (coding / video), with export/import | `dsh-workbench` 0.2.0 | In use |
| [dsh-cua-idle-foreground](#dsh-cua-idle-foreground) | DSH plugin | Computer Use uses the foreground only while the user is idle; background operations always pass | `dsh-cua-idle-foreground` 1.0.0 | In use |
| [dsh-humanizer-arena](#dsh-humanizer-arena) | DSH plugin | Style arena: run one document through several installed humanizer skills, blind-vote, and keep per-genre win records | `dsh-humanizer-arena` 0.2.0 | In use |
| [dsh-weird-name](#dsh-weird-name) | DSH plugin | Right-sidebar weird-name generator: place + adjective + noun + version, no repeats per browser, 1% lucky no-version draw | `dsh-weird-name` 1.1.0 | In use |

Versions are what each `package.json` declares today, not what a registry serves: as of 2026-12-30 only the two KanbanPlus packages, `kanbanplus` and `@wayblink/kanbanplus-dsh` (both 0.3.0), are published to public npm. Install the rest from a checkout — `dsh plugin --profile desktop add link:$PWD`, or **Plugins → Add plugin** with the absolute path. The index names the package so you can find it in a profile's `node_modules` rather than to suggest `npm install` will work. Note the local `dsh-workbench` is a private package (0.2.0); the npm package of the same name, `dsh-workbench` 0.16.1, is a different project ([lee259/dsh-workbench](https://github.com/lee259/dsh-workbench), a right-sidebar file workspace).

## Projects

### using-memory

<img src="assets/screenshots/using-memory.png" width="720">

Memory split by how it has to take effect, not by topic. Rules go to `SPEC.md` when they apply everywhere and to `spec/<repo>.md` when they apply to one repository; stable facts and confirmed decisions go to `MEMORY.md`; operations, builds, deploys and debugging traces go to `log/YYYY-MM-DD.jsonl`. Rules are delivered in full because a rule that is truncated or indexed away fails silently, while `MEMORY.md` is retrieved on demand and documents wait for a search to match them.

The DSH bundle carries the `umem` tool, the `/umem` command and the session hooks; the CLI behind both surfaces is `scripts/memory_tool.py`, so a shell session and the model use the same program. There is also a Pi package, `@wayblink/using-memory-pi` 2.7.1, in the same tree — like the DSH bundle it is not published; the DSH bundle requires `>=0.2.2-rc.1`.

**Repository** [wayblink/using-memory](https://github.com/wayblink/using-memory) · **Local** `~/yard/personal-skills/using-memory` · **Package** `@wayblink/using-memory-dsh` 0.1.0 · **DSH** `>=0.2.2-rc.1`

### KanbanPlus

<img src="assets/screenshots/kanbanplus.png" width="720">

One event-sourced board with many front doors: the `kb` CLI (also installed as `kanbanplus`, with `ukb` kept as an alias), the `/kb` command (alias `/ukb`), the sidebar panel, MCP, HTTP/SSE and the Web UI, plus adapters for Claude Code, Codex, Pi and opencode. Cards move through `someday → todo → doing → review → done`, and an umbrella card can own children without blocking them. With the `/kb-loop` skill, a single project's board becomes a slot-driven multi-model delivery pipeline: an orchestrator owns dependencies and worktree isolation, dev/fix subagents ship in parallel, and an independent read-only review model gates every `done`.

**Repository** [wayblink/kanbanplus](https://github.com/wayblink/kanbanplus) · **Local** `~/yard/personal-skills/using-kanban` (directory keeps the old name) · **Package** `@wayblink/kanbanplus-dsh` 0.3.0 · **CLI** `kanbanplus` 0.3.0 (npm) · **DSH** `>=0.2.2-rc.1` · **Shared board** accounts live in `<board-dir>/.ukb/accounts.json` (the store directory is still `.ukb`), hashed with scrypt and per-account parameters; the machine token is stored only as a hash.

### converge

Converge is a multi-model plan iteration skill. A writer produces the plan, one or more different models review it independently, the writer responds to each point and revises, and the original reviewers re-review. It stops only when every reviewer passes for the required consecutive rounds or the review limit is reached. Hitting the limit is not a pass, same-model review is rejected by default, and every draft, review and author response is kept on disk.

The source lives in [`skills/converge/`](skills/converge/SKILL.md) in this repository, including the default configuration, prompt templates and 12 behavioral eval scenarios. To install, copy the whole `converge` directory into a profile skill root such as `~/.dsh/skills/`; it is a plain filesystem skill and needs neither an npm package nor a DSH bundle. Configure models and rounds in [`skill.config.json`](skills/converge/skill.config.json), or override them in natural language for one run.

**Local** `~/.dsh/skills/converge` · **Version** 1.0.0 · **Verification** SkillForge static checks pass, plus one real two-round run with Step 5 as writer and DeepSeek V4.1 Flash as reviewer.

### dsh-phrase

<img src="assets/screenshots/dsh-phrase.png" width="720">

Long prompts and phrases you retype constantly, stored once and inserted at the caret from a composer chip. Editing and deleting happen in the sidebar panel; the list itself is plain JSON at `<DSH_HOME>/dsh-phrase.json`.

`package.json` does not mark the package private, but it is not on public npm (404 on 2026-12-08), so `dsh plugin add dsh-phrase` only works once it is published — the copy on this machine is linked from the checkout instead.

**Repository** [wayblink/dsh-phrase](https://github.com/wayblink/dsh-phrase) · **Local** `~/yard/personal-skills/dsh-phrase` · **Package** `dsh-phrase` 0.3.0 · **DSH** `>=0.2.2-rc.1`

### dsh-notification-sound

<img src="assets/screenshots/dsh-notification-sound.png" width="720">

Long runs finish quietly by default. This plugin plays a different sound when a turn completes and when it fails or is cancelled, including sessions you left running in the background — while subagent work, tool steps and replayed history stay silent. Nine sounds ship with the plugin and you pick between them, with a preview button, under **Settings → General → Notification sounds**.

The source lives at `~/Documents/deepseek-harness/default-workspace/dsh-notification-sound` rather than under `~/yard` — that workspace gets cleaned, so this is the one project in the list whose checkout is not safe where it is.

**Repository** [wayblink/dsh-notification-sound](https://github.com/wayblink/dsh-notification-sound) · **Package** `dsh-notification-sound` 0.1.0 · **DSH** `>=0.2.2-rc.5` · **Node** `>=20`

### dsh-scripts

<img src="assets/screenshots/dsh-scripts.png" width="720">

A script manager in the right sidebar with two kinds of entries. A `service` is long-lived: status light, start/stop/restart, uptime, live log, and the whole process group killed on stop. A `task` runs once and keeps its exit code, duration and full log. Groups can be created, reordered and used as drop targets, and the host registers a `script_manager` tool so the model can do the same things from chat.

**Repository** [wayblink/dsh-scripts](https://github.com/wayblink/dsh-scripts) · **Local** `~/yard/dsh-scripts` · **Package** `dsh-scripts` 0.1.0 · **DSH** `>=0.2.2-rc.2`

### dsh-markdown-review

<img src="assets/screenshots/dsh-markdown-review.png" width="720">

Inside DSH's native round-diff review tab, a Markdown file shows as source. This plugin adds a preview button that renders the change instead, with a "before / after" toggle and `Esc` back to the diff. It renders the round's diff snapshot, not the file on disk, so a partial edit shows its hunks and says so rather than pretending to know the full document.

It depends on DSH internals through `client.inject` (`dsh-client-ui-deliverables`, `dsh-client-locale`, `dsh-client-ui-slots`), so every DSH upgrade needs it re-verified — this is the most fragile plugin here.

**Repository** [wayblink/dsh-markdown-review](https://github.com/wayblink/dsh-markdown-review) · **Local** `~/yard/dsh-markdown-review` · **Package** `@wayblink/dsh-markdown-review` 0.1.0 · **DSH** pinned to `0.2.2-rc.5`

### dsh-flashcards

<img src="assets/screenshots/dsh-flashcards.png" width="720">

A conversation, or a file on disk, becomes a deck of cards that opens in the right sidebar: flip, mark as known or again, shuffle, and redo only the misses. Generation happens in the model, through the `flashcards` tool; the plugin validates, stores and plays, and never calls a model behind your back. Decks belong to the profile, not to one session, and live in `~/.dsh/dsh-flashcards.json`.

The tool list is assembled when a session starts, so a session opened before the install cannot see `flashcards` — start a new one.

**Repository** [wayblink/dsh-flashcards](https://github.com/wayblink/dsh-flashcards) · **Local** `~/yard/dsh-flashcards` · **Package** `dsh-flashcards` 0.1.0 · **DSH** `>=0.2.2-rc.5`

### dsh-pdf-toc

<img src="assets/screenshots/dsh-pdf-toc.png" width="720">

The built-in PDF preview renders pages, but it has no document outline and treats link annotations as pixels. This plugin adds a **Contents** button to the preview toolbar: it lists the PDF bookmark outline and jumps to the chosen page (the panel closes afterwards), and overlays transparent hit areas on page links, so a printed table of contents and cross references jump and external URLs open in a new window.

Parsing lives in the plugin's Host half (`POST /api/dsh-pdf-toc/parse`, pdfjs-dist) and stays on this machine. It relies on the built-in preview's internal DOM markers, so a DSH upgrade may need re-verification; it also only covers the built-in PDF renderer, not Office previews converted to PDF.

**Repository** [wayblink/dsh-pdf-toc](https://github.com/wayblink/dsh-pdf-toc) · **Local** `~/Documents/deepseek-harness/default-workspace/dsh-pdf-toc` · **Package** `dsh-pdf-toc` 0.1.0 · **DSH** `0.3.0-rc.3`

### dsh-feishu-sync

<img src="assets/screenshots/dsh-feishu-sync.png" width="720">

Sync Feishu group messages into local SQLite and read, search and scroll back through them in a chat-style DSH right-sidebar panel. It checks every 30 seconds and only syncs groups whose own interval has elapsed; per-group intervals run from 1 minute to 1 hour, with incremental sync, full backfill, click-to-zoom images, recall notices and multi-keyword search. Everything stays in local `~/.feishu-sync/`. Adding a group never asks for an `oc_` group ID: add the lark-cli bot to the group and pick it from the candidate list in **Add group**. A **How to use** page inside the panel covers the rest, and the UI follows DSH's language (Chinese / English).

**Repository** [wayblink/dsh-feishu-sync](https://github.com/wayblink/dsh-feishu-sync) · **Local** `~/Documents/deepseek-harness/default-workspace/feishu-sync/dsh-plugin` · **Package** `dsh-feishu-sync` 1.2.1 · **DSH** `>=0.2.2-rc.1`

### dsh-workbench

<img src="assets/screenshots/dsh-workbench.png" width="720">

Adds a **Workbenches** panel to the left sidebar: save the current profile's enabled bundle list and the full `cordis.patch.yml` text as a template, then switch the whole setup in one click — for example a Coding workbench and a Video workbench. Templates can be exported and imported; the share version strips likely-secret fields and lists what it removed, while a full backup keeps plaintext keys. Switching writes the profile and lets HMR re-compose it; if composition fails it restores the original files and running config. It does not store `node_modules` or dependency versions, credentials, sessions, attachments, or plugin-owned data under `~/.dsh/`, and workbenches share one profile's `node_modules`. Note the npm package of the same name, `dsh-workbench` 0.16.1 (lee259/dsh-workbench), is a different project; this local one is private 0.2.0.

**Local** `~/Documents/deepseek-harness/default-workspace/dsh-workbench` · **Package** `dsh-workbench` 0.2.0 (private, local only)

### dsh-cua-idle-foreground

Installs a `ctx.tools.guard()` for Computer Use: `activate`, `show` and `useSystemInput: true` pass only when the user has had no keyboard/mouse input for the last `idleSeconds` seconds (default 60, 0 disables the guard); otherwise the call is rejected before dispatch with `CUA_USER_ACTIVE`. Accessibility reads, screenshots, background app launch, and window/element-directed input without `useSystemInput` always pass. Idle time is read from macOS CoreGraphics by a bundled native helper (no extra permission), checked again on every foreground call with no sticky grant, and a rejection tells the model not to retry in a loop or bypass the guard. The source lives only in the local workspace, with no separate remote.

**Local** `~/Documents/deepseek-harness/default-workspace/dsh-cua-idle-foreground` · **Package** `dsh-cua-idle-foreground` 1.0.0 (private, local only) · **DSH** `>=0.4.0-rc.1 <0.5.0`

### dsh-humanizer-arena

The **Style arena** takes one source document (paste, upload `.txt/.md/.html/.docx/.pdf`, or paste an article link to fetch the text; capped at 20,000 characters) and sends it to 2–6 installed writing / anti-AI-slop skills on the same current default model at once. Results are blind-voted by default, and wins are tallied per target genre. Each result card adds a numeric-preservation reminder plus length ratio and truncation flags; there is no automatic score. Limits: at most 6 skills and 4 minutes per run, no mid-run cancel, model fixed to the current default. Records stay on this machine under `~/.dsh/humanizer-arena/runs/`.

**Local** `~/Documents/deepseek-harness/default-workspace/dsh-humanizer-arena` · **Package** `dsh-humanizer-arena` 0.2.0 (private, local only) · **DSH** `>=0.4.0-rc.1 <0.5.0` · **Node** `>=20`

### dsh-weird-name

A small right-sidebar **Weird names** tool: it assembles a place, an adjective, a noun and a version into a random name; a name drawn in the same browser never repeats, and each draw has a 1% chance of a lucky no-version name. You can draw 10 at once, copy the current name or rows, keep the latest 60 rows newest-first and clear history. No network requests and no Host tools; the right-sidebar card is the only entry point.

**Local** `~/Documents/deepseek-harness/default-workspace/dsh-weird-name` · **Package** `dsh-weird-name` 1.1.0 (private, local only) · **DSH** `>=0.4.0-rc.1 <0.5.0` · **Node** `>=20`
