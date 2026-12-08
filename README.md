# ai-extensions

[English](README.md) · [中文](README.zh-CN.md)

> A one-page map of the DeepSeek Harness skills, plugins and CLIs I build and run every day.

Every project below was written for my own workflow and is still installed on this machine. The point of this repository is recall: when I need "the plugin that plays a sound when a run finishes" or "the board CLI", the answer is one screen away instead of buried in fifteen checkouts. No code lives here — each extension has its own repository, and this page records what it does, the package and version it declares today, where the working copy sits, and the one detail that usually trips people up during install.

## Preview

| Project | What you see |
|---|---|
| **using-memory**<br>Rules, memory index and recent operations in the DSH right sidebar | <img src="assets/screenshots/using-memory.png" width="360"> |
| **using-kanban**<br>The shared board: five columns, cards, umbrella relationships | <img src="assets/screenshots/using-kanban.png" width="360"> |
| **dsh-phrase**<br>Canned phrases stored once, inserted into the composer in one click | <img src="assets/screenshots/dsh-phrase.png" width="360"> |
| **dsh-notification-sound**<br>The sound row in Settings → General, with per-outcome selectors and preview buttons | <img src="assets/screenshots/dsh-notification-sound.png" width="360"> |
| **dsh-scripts**<br>Right-sidebar script manager: services with status lights, tasks with exit codes | <img src="assets/screenshots/dsh-scripts.png" width="360"> |
| **dsh-markdown-review**<br>Markdown rendered as a preview inside the native round-diff review tab | <img src="assets/screenshots/dsh-markdown-review.png" width="360"> |
| **dsh-flashcards**<br>Conversations turned into flip-through cards in the sidebar | <img src="assets/screenshots/dsh-flashcards.png" width="360"> |
| **dsh-synapse**<br>The session tree drawn as cards with branches | <img src="assets/screenshots/dsh-synapse.png" width="360"> |

## Index

| Project | Kind | What it does | Code | Package | Status |
|---|---|---|---|---|---|
| using-memory | skill + DSH bundle | Cross-session memory: rules in `SPEC.md`, facts in `MEMORY.md`, operations in `log/`, documents retrieved on demand | [wayblink/using-memory](https://github.com/wayblink/using-memory) | `@wayblink/using-memory-dsh` 0.1.0 | In use |
| using-kanban | skill + DSH bundle + CLI | Shared board for agents and humans — CLI, MCP, HTTP and Web UI over one event-sourced board | [wayblink/using-kanban](https://github.com/wayblink/using-kanban) | `@wayblink/using-kanban-dsh` 0.1.0 | In use |
| dsh-phrase | DSH plugin | Save the lines you type often, then drop one into the composer | [wayblink/dsh-phrase](https://github.com/wayblink/dsh-phrase) | `dsh-phrase` 0.3.0 | In use |
| dsh-notification-sound | DSH plugin | Completion and failure sounds, so a long run doesn't end in silence | [wayblink/dsh-notification-sound](https://github.com/wayblink/dsh-notification-sound) | `dsh-notification-sound` 0.1.0 | In use |
| dsh-scripts | DSH plugin | One-shot tasks and long-lived services, managed from the right sidebar | [wayblink/dsh-scripts](https://github.com/wayblink/dsh-scripts) | `dsh-scripts` 0.1.0 | In use |
| dsh-markdown-review | DSH plugin | Markdown preview inside the native round-diff review panel | [wayblink/dsh-markdown-review](https://github.com/wayblink/dsh-markdown-review) | `@wayblink/dsh-markdown-review` 0.1.0 | In use |
| dsh-flashcards | DSH plugin | Turn a conversation or a document into cards you flip in the sidebar | [wayblink/dsh-flashcards](https://github.com/wayblink/dsh-flashcards) | `dsh-flashcards` 0.1.0 | In use |
| dsh-synapse | DSH plugin | Session map: the session tree as cards with branches | [wayblink/dsh-synapse](https://github.com/wayblink/dsh-synapse) | `dsh-synapse` 0.6.0 | In use |

Versions are what each `package.json` declares today, not what a registry serves: as of 2026-12-08 only `dsh-synapse` is published to public npm. The rest are installed from a checkout, and the index above names the package so you can find it in a profile's `node_modules` rather than to suggest `npm install` will work.

## Projects

### using-memory

Memory split by how it has to take effect, not by topic. Rules go to `SPEC.md` when they apply everywhere and to `spec/<repo>.md` when they apply to one repository; stable facts and confirmed decisions go to `MEMORY.md`; operations, builds, deploys and debugging traces go to `log/YYYY-MM-DD.jsonl`. Rules are delivered in full because a rule that is truncated or indexed away fails silently, while `MEMORY.md` is retrieved on demand and documents wait for a search to match them.

The DSH bundle carries the `umem` tool, the `/umem` command and the session hooks; the CLI behind both surfaces is `scripts/memory_tool.py`, so a shell session and the model use the same program. There is also a Pi package, `@wayblink/using-memory-pi` 2.7.1, in the same tree — like the DSH bundle it is not published; the DSH bundle requires `>=0.2.2-rc.1`.

Repository [wayblink/using-memory](https://github.com/wayblink/using-memory), local checkout `~/yard/personal-skills/using-memory`.

### using-kanban

One event-sourced board with four front doors: the `ukb` CLI, the `/ukb` command, a sidebar panel and an HTTP server. Cards move through `someday → todo → doing → review → done`, and an umbrella card can own children without blocking them. It is meant for work that someone other than the current session has to see — a human steering, or another agent picking up a card.

Repository [wayblink/using-kanban](https://github.com/wayblink/using-kanban), local checkout `~/yard/personal-skills/using-kanban`. A shared board keeps its accounts in `<board-dir>/.ukb/accounts.json`, hashed with scrypt and per-account parameters; the machine token is stored only as a hash.

### dsh-phrase

Long prompts and phrases you retype constantly, stored once and inserted at the caret from a composer chip. Editing and deleting happen in the sidebar panel; the list itself is plain JSON at `<DSH_HOME>/dsh-phrase.json`.

Repository [wayblink/dsh-phrase](https://github.com/wayblink/dsh-phrase), local checkout `~/yard/personal-skills/dsh-phrase`. `package.json` does not mark the package private, but it is not on public npm (404 on 2026-12-08), so `dsh plugin add dsh-phrase` only works once it is published — the copy on this machine is linked from the checkout instead.

### dsh-notification-sound

Long runs finish quietly by default. This plugin plays a different sound when a turn completes and when it fails or is cancelled, including sessions you left running in the background — while subagent work, tool steps and replayed history stay silent. Nine sounds ship with the plugin and you pick between them, with a preview button, under **Settings → General → Notification sounds**.

Repository [wayblink/dsh-notification-sound](https://github.com/wayblink/dsh-notification-sound), package `dsh-notification-sound` 0.1.0, requires DSH `>=0.2.2-rc.5` and Node `>=20`. The source lives at `~/Documents/deepseek-harness/default-workspace/dsh-notification-sound` rather than under `~/yard` — that workspace gets cleaned, so this is the one project in the list whose checkout is not safe where it is.

### dsh-scripts

A script manager in the right sidebar with two kinds of entries. A `service` is long-lived: status light, start/stop/restart, uptime, live log, and the whole process group killed on stop. A `task` runs once and keeps its exit code, duration and full log. Groups can be created, reordered and used as drop targets, and the host registers a `script_manager` tool so the model can do the same things from chat.

Repository [wayblink/dsh-scripts](https://github.com/wayblink/dsh-scripts), local checkout `~/yard/dsh-scripts`. Package `dsh-scripts` 0.1.0, requires DSH `>=0.2.2-rc.2`.

### dsh-markdown-review

Inside DSH's native round-diff review tab, a Markdown file shows as source. This plugin adds a preview button that renders the change instead, with a "before / after" toggle and `Esc` back to the diff. It renders the round's diff snapshot, not the file on disk, so a partial edit shows its hunks and says so rather than pretending to know the full document.

Repository [wayblink/dsh-markdown-review](https://github.com/wayblink/dsh-markdown-review), local checkout `~/yard/dsh-markdown-review`. Package `@wayblink/dsh-markdown-review` 0.1.0, `engines.dsh` pinned to `0.2.2-rc.5`. It depends on DSH internals through `client.inject` (`dsh-client-ui-deliverables`, `dsh-client-locale`, `dsh-client-ui-slots`), so every DSH upgrade needs it re-verified — this is the most fragile plugin here.

### dsh-flashcards

A conversation, or a file on disk, becomes a deck of cards that opens in the right sidebar: flip, mark as known or again, shuffle, and redo only the misses. Generation happens in the model, through the `flashcards` tool; the plugin validates, stores and plays, and never calls a model behind your back. Decks belong to the profile, not to one session, and live in `~/.dsh/dsh-flashcards.json`.

Repository [wayblink/dsh-flashcards](https://github.com/wayblink/dsh-flashcards), local checkout `~/yard/dsh-flashcards`. Package `dsh-flashcards` 0.1.0, requires DSH `>=0.2.2-rc.5`. The tool list is assembled when a session starts, so a session opened before the install cannot see `flashcards` — start a new one.

### dsh-synapse

A session map: the longest root-to-leaf path is the trunk and stays on the centre line, side branches alternate left and right, and a minimap tracks where the viewport sits. It makes the shape of a long, forked conversation visible instead of hiding it in a scroll position.

Upstream is [liangmianya/dsh-synapse](https://github.com/liangmianya/dsh-synapse); I added trunk layout, the minimap, an opt-in toggle and a few fixes on that line, and forked it to [wayblink/dsh-synapse](https://github.com/wayblink/dsh-synapse). The local checkout at `~/yard/dsh-synapse` has `origin` on the fork and `upstream` on the original. Package `dsh-synapse` 0.6.0, requires Node `>=22.19.0`.

## Install

DSH plugins install from a directory, so a checkout is enough:

```bash
dsh plugin --profile desktop add link:$PWD
```

Or open **Plugins** → **Add plugin** and give it the absolute path of the checkout. The linked form is live: after `git pull`, a page reload picks up the change. The one exception is `dsh-synapse`, which is on public npm and can be installed by name.

Each project states its own floor for `engines.dsh`: `0.2.2-rc.1` for using-memory and dsh-phrase, `rc.2` for dsh-scripts, `rc.5` for dsh-notification-sound, dsh-flashcards and dsh-markdown-review (pinned exactly to `rc.5`).

## Not in this index

These run on this machine but are other people's projects, listed here so I stop confusing them with my own: `dsh-file-review-tab` (upstream `whybebabo`, forked with a Markdown preview added), `DSH-better-sidebar` (omdsh-dev), `dsh-inline-diff` (Him666233), `superpowers` (obra), and `ai-berkshire` (xbtlin, whose `codex-skills` I have edited locally with no home for the changes). Use the upstreams directly; none of them belongs in this index.

## Maintaining the index

Adding a project means a row in **Index** and a section under **Projects**, together with its repository, package name, local path and one gotcha worth knowing. When a project changes state — a remote is created, a fork finishes, a plugin is retired — both places change in the same commit, so the table never says "in use" while the section below says otherwise. Renames and migrations update the link and leave the history intact.

## License

The index itself carries no license file. Every linked project is MIT: some ship a `LICENSE`, and using-memory, dsh-markdown-review and dsh-flashcards currently have none at their root, though all three declare MIT in `package.json`.
