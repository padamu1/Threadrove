# Threadrove

**English** · [한국어](README.ko.md)

Threadrove brings Claude and ChatGPT (Codex) into one project room on Windows and macOS. Ask an author to fix a save bug, then ask a reviewer to check whether older saves still open. You can follow the implementation, evidence, and review in one conversation. If you only use ChatGPT, two Codex participants can take the two roles.

**Download 2.0.5** · [Windows installer](https://github.com/padamu1/Threadrove/releases/download/v2.0.5/Threadrove-2.0.5-win-x64-setup.exe) · [Windows portable ZIP](https://github.com/padamu1/Threadrove/releases/download/v2.0.5/Threadrove-2.0.5-win-x64.zip) · [Mac with Apple Silicon](https://github.com/padamu1/Threadrove/releases/download/v2.0.5/Threadrove-2.0.5-mac-arm64.dmg) · [Mac with Intel](https://github.com/padamu1/Threadrove/releases/download/v2.0.5/Threadrove-2.0.5-mac-x64.dmg)

Version 2.0.5 fixes a stalled handoff after Claude has delivered its report. Late background notifications also used to overwrite the first report or change the review verdict. [Latest release and notes](https://github.com/padamu1/Threadrove/releases/latest)

![A Claude author handing implementation results to a ChatGPT reviewer](docs/media/room-en.png)

## Give your room its first task

1. Install and sign in to the CLI for the service you use. [Claude Code setup](https://code.claude.com/docs/en/overview) · [Codex CLI setup](https://developers.openai.com/codex/cli/)
2. For a ChatGPT-only team, select **Settings → Default AI → ChatGPT** and leave **Automatic participants** on **Default AI only**. To build a team across services, select **All verified AIs**.
3. Choose **Create room by chat**, select your project folder, and describe the team. Try “Give me an author and a reviewer. Review every change to the save system.” Check the participants and roles in the preview, then create the room. You can also configure a room manually.
4. In the work chat, ask “The game freezes briefly when saving. Find the cause and fix it.” In a cross-review room, the reviewer checks the author's evidence in read-only mode.
5. Use the separate **Room setup** conversation to change how the team works. Try “Conserve quota this week and only review save-related changes.” Preview and apply the plan, schedule it for the next task, or restore the previous configuration.

![Room setup preview with a Codex author and a separate Codex reviewer](docs/media/setup-en.png)

The preview shows who will do the work before you create the room. Here both participants use ChatGPT, with separate responsibilities for implementation and compatibility checks.

## How Threadrove chooses an AI

**When building a room**, Threadrove uses the automatic participant setting. With **All verified AIs**, it checks candidate services in sequence and reuses recent results. An uncached check can take up to 45 seconds per service.

![Settings with ChatGPT selected as the default and Default AI only selected for automatic participants](docs/media/assignment-en.png)

**When running a task**, version 2.0.5 can switch services in one specific case. In a cross-review or mixed-provider room, if a participant's CLI cannot be found and exactly one other CLI is installed, Threadrove may try that CLI. This fallback checks for the executable. Selecting **Default AI only** sets the scope of automatic room setup.

**When choosing who works next**, you can address someone by `@name` or register a routing keyword on their participant card. An idle room with one author and one reviewer can send an ordinary request straight to the author. When the app needs a manager call, it uses the existing roster. A room containing a Claude participant tries a lightweight Claude model first, even if you have since changed the default AI. A Codex-only room uses Codex. If routing fails, times out after 20 seconds, or returns an invalid response, the app uses role keywords and recent speakers to select a participant.

## Follow the work

![An example request moving from assignment to implementation and review](docs/media/handoff-en.gif)

The animation uses a sample conversation in the 2.0.5 interface. Watch the status switch from author to reviewer, then read the reviewer's verdict. In 2.0.5, if a Claude background command keeps the CLI alive after the first valid report, Threadrove gives it four seconds to exit before cleaning up the process tree. The room retains the original report and usage data for the handoff.

Independent tasks can run in parallel up to the room's concurrency limit. Tasks with dependencies pass from one participant to the next. After an automatically distributed request finishes, the first assignee checks the combined result. You can add context while work is underway, use `/replace` to change the request, or stop the run. The turn limit also ends the workflow.

A room can learn recurring assignments. For example, if the manager twice assigns OAuth work to the same person and suggests the same keyword, a later matching request in an idle room can go directly to that person. Manually registered keywords take precedence. Economy mode limits automatic review to one round and narrows the review context to the current request.

## Keep long conversations manageable

New rooms use each AI's own automatic compaction settings. You can set a room threshold for Claude and for both new and resumed Codex sessions. The manual compaction button applies to Claude participants.

![Room compaction settings with a 150k-token threshold selected](docs/media/compaction-en.png)

For example, choose **150k tokens** to apply the room threshold to both new and resumed Codex sessions (2.0.4). For Claude, the room checks the threshold before a turn. If you send a request during manual compaction, it stays queued. Since 2.0.3, an unresponsive app-requested compaction times out after five minutes, and an automatic compaction timeout lets the original task continue.

The Codex manager runs separately from participant sessions in a temporary folder with an ephemeral, read-only invocation. You can set a manager-specific model and profile in Settings. Manager calls disable command execution, apps, web search, plugins, ordinary hooks, and configured MCP servers. Administrator-enforced policies still apply.

## Reuse participants, notes, and project rules

- **Participant store.** Save a participant's name, personality, provider, and model and invite them to another room. Linked rooms share personality updates. Each room keeps its own role and model settings.
- **Room store.** Keep procedures, memory, plans, and tasks under `skill/`, `memory/`, `plan/`, and `todo/`. Participants can read and update these Markdown files. Each directory has an automatically maintained index.
- **Guides and setup history.** Threadrove stores these in its app data. At startup it checks for reviewed guide updates at most once a day and falls back to local or bundled guides offline. Updating guides leaves the linked project's Markdown files alone.
- **Backups.** Back up a room's conversation, stored attachments, participant settings, and room store. Restoring creates a separate room pointing to the original project folder, with new AI sessions. Clearing the conversation preserves participants and the room store. A full reset also clears participant memory, learned keywords, and room documents.

### Personal instruction hooks

Threadrove recognizes supported personal `UserPromptSubmit` hooks that print fixed Markdown files. For Claude, a supported example is a Bash command such as `cat ~/.claude/work-protocol.md ~/.claude/coding-rules.md`. Threadrove reads the linked files on each request and supplies the instructions to the participant. Other hooks continue to run normally.

For Codex, Threadrove checks personal `$CODEX_HOME/hooks.json` and `$CODEX_HOME/config.toml`. Supported commands include `cat "$CODEX_HOME/rules.md"` on macOS and `type "%CODEX_HOME%\rules.md"` on Windows. Files must be directly under the personal configuration directory, with names containing letters, digits, dots, hyphens, or underscores. The configuration file size limit is 256 KiB.

Review and trust the changed hook once with `/hooks` in Codex. A resumed session can reuse instructions it has already received. Changes to the file, compaction, rollback, documents over 64 KiB, or missing session evidence can cause the text to be sent again.

## Use the same room from a terminal

Keep the desktop app open and use the bundled CLI to send a request, collect the result, or export attachments.

```sh
threadrove-cli rooms list
threadrove-cli send --room <ROOM_ID> --text "Check keyboard navigation on the search screen" --wait
threadrove-cli result <REQUEST_ID>
threadrove-cli attachments <REQUEST_ID> --output-dir ./results
```

Use `threadrove-cli --lang en --version` or `--lang ko` to select the CLI language.
