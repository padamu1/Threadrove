# Threadrove

**English** · [한국어](README.ko.md)

Threadrove connects Claude Code, Codex CLI, and agents that support Agent Client Protocol (ACP) v1 to one project room on Windows and macOS. Ask an author to fix a problem and a reviewer to check that existing behavior still works. Their findings appear in the same conversation. Both roles can use the same AI service.

**[Windows x64 installer](https://github.com/padamu1/Threadrove/releases/download/v3.4.1/Threadrove-3.4.1-win-x64-setup.exe)** · [Portable ZIP](https://github.com/padamu1/Threadrove/releases/download/v3.4.1/Threadrove-3.4.1-win-x64.zip) · [CLI skill ZIP](https://github.com/padamu1/Threadrove/releases/download/v3.4.1/threadrove-cli-skill-3.4.1.zip) · [What’s new in 3.4.1](https://github.com/padamu1/Threadrove/releases/tag/v3.4.1) · [All releases](https://github.com/padamu1/Threadrove/releases)

**macOS 3.4.1** · [Mac Apple Silicon DMG](https://github.com/padamu1/Threadrove/releases/download/v3.4.1/Threadrove-3.4.1-mac-arm64.dmg) · [Mac Apple Silicon ZIP](https://github.com/padamu1/Threadrove/releases/download/v3.4.1/Threadrove-3.4.1-mac-arm64.zip) · [Mac Intel DMG](https://github.com/padamu1/Threadrove/releases/download/v3.4.1/Threadrove-3.4.1-mac-x64.dmg) · [Mac Intel ZIP](https://github.com/padamu1/Threadrove/releases/download/v3.4.1/Threadrove-3.4.1-mac-x64.zip)

Choose the installer or portable ZIP for Windows, or the DMG or ZIP for your Mac chip. Mac builds are ad-hoc signed and not notarized. Install and sign in to each AI service’s CLI. [Claude Code setup](https://code.claude.com/docs/en/overview) · [Codex CLI setup](https://developers.openai.com/codex/cli/)

### Changes in 3.4.1

Long conversations now use locally selected excerpts for reports. If the manager cannot generate a report after a shorter retry, Threadrove shows participant replies and verification results so the outcome remains visible.

### Changes in 3.4.0

Assign a folder and permission mode to each Slack channel while keeping threads separate. Deleting a room removes its new temporary workspace. Folders you select are preserved.

Open Art director in room settings to manage design guidance and compare two proposals. Rooms using the same project folder on this computer can share selected images and feedback.

### What’s new in 3.3.1

Rooms load the latest 60 messages first and fetch older messages as you scroll. Threadrove shares room data between participants, releases idle caches and queues new work when memory runs low. Existing conversations and sessions are preserved.

Windows builds include a read-only diagnostic tool. Run `windows-crash-summary.cmd` manually to see recent system events and available stop codes.

### Earlier improvements

Sign in once in the desktop room’s dedicated Chromium browser. Share the tab with one participant at a time, watch the live preview, and approve each action. The browser starts on demand and keeps a separate profile per room. First-time setup requires Node.js 20+ and npm. Stop sharing before entering passwords or verification codes.

Threadrove limits oversized session events and saves a recovery copy alongside each room. On startup it can restore a missing or damaged file from a valid copy with the same room ID.

Attach documents to a conversation and refer to them in follow-ups. Threadrove indexes room notes, checks the files behind earlier findings, and flags missing build or test evidence in chat and reports. A passing test from before the last edit no longer counts as verification of that edit.

Independent reviewers can check changed files without seeing the author's conclusion in their review summary. Repeated identical build or test failures now trigger a warning and can stop automatic rechecks.

Reports now read like scrolling documents. Short answers stay as text. Longer reports can include several diagrams next to the sections they explain. Customize the writing guide under **Settings → Request report skill**.

![An author investigates an autosave freeze and a reviewer checks an older save file in the same room](docs/media/room-en-280.png)

*Screenshots show Threadrove 2.8.0 on Windows and in the local browser interface. The room, conversation, and documents are examples.*

## Work in a Slack thread

Slack is off by default. If you previously used a standalone listener, stop it before configuring the built-in listener. Turning Slack off blocks new requests and hides video sharing without deleting saved settings.

Threadrove stores connection settings in macOS Keychain on Mac and protects them with DPAPI on Windows. Neither platform requires a separate Python installation.

1. Enable Socket Mode and subscribe your Slack app to mentions and channel messages. Install it in the workspace and invite it to the channel.
2. In Threadrove, turn on **Settings → Enable Slack** and enter your app and bot tokens under **Slack access and tokens**. Choose allowed channels, who can mention the bot, and who can request follow-up work separately. **Anyone allowed to request work can also select a working folder on this PC.** Save and restart Threadrove after changing permissions or tokens.
3. Mention the bot in a channel, for example `@Threadrove Summarize this discussion and list open questions.` Each thread gets a dedicated folder and a room under **Background rooms**. Results and attachments appear in the same thread, visible to anyone who can read the channel.

When Slack is enabled, the bot starts with Threadrove. Keep the desktop app open to receive requests. Authorized members can follow up in the thread without mentioning the bot. AI distinguishes requests from conversation. Mention the bot directly if a request goes unanswered.

- **Room recovery** — Deleting a background room keeps its working folder and files. The next request recreates the room from the thread history. Only the names of earlier attachments are restored.
- **Video sharing** — Attach a video to a Slack mention or reply in a connected thread. In Threadrove, select **Share to Slack** on a video card to send the original file to an allowed channel.

## Open a room in your browser

In the desktop app, choose **Settings → Start local web**. A browser opens on the same computer, where you can continue in an existing room with the same participants and ongoing work. Keep the desktop app running. To reopen the tab, choose **Open in browser**. To end browser access, choose **Stop local web**.

Each room opens in the browser at its latest 60 messages. Use **Previous** and **Next** to move through the conversation, or **Latest** to return to the newest messages.

![The local web room showing messages 5–64 of 64 and the Previous, Next, and Latest controls](docs/media/local-web-en-280.png)

## Follow long-running work

Starting with version 2.7.3, when Claude starts a background Bash command and needs its result, the room shows a progress message and marks the participant as waiting. For example, during a Git LFS pull you can see that files are downloading. The same participant receives the completion notification, checks the outcome, and reports back. Asking Claude only to start a service can finish as soon as it is ready.

Claude and Codex can also schedule a follow-up when an external tool such as Unity is still starting. Stopping the room cancels the scheduled check.

If you add a requirement while a participant is working, Threadrove can queue it for their next turn and include both the request and the follow-up in one report. Within a request, Threadrove can reuse a completed review when the reviewer, scope, and Git workspace are unchanged. Direct requests for another review and final integration checks still run.

## Give the room its first task

1. From the home screen, choose **Manual setup → Room setup → Official v1 · Implementation and review**. Select your project folder and choose **Create**. The author implements the change and the reviewer checks it in read-only mode.
2. Describe the problem and what would count as a fix. For example, “Find and fix the freeze during autosave, then check that a save from the previous version still opens.” Use `@name` to address a participant directly.
3. For a different team, choose **Create room by chat**, describe the roles, and review the preview. In an existing room, open **Room setup** to review and apply changes. You can follow progress while the setup is being generated and retry a failed setup request with the same text.

![Manual setup with the implementation and review preset selected](docs/media/create-en-280.png)

## Add an agent to the room

1. Install and sign in to the agent you want to use. In Threadrove, choose **Settings → Open profile folder**. The built-in profiles are `claude.json`, `codex.json`, and `antigravity.json`. The Antigravity profile runs `agy acp`.
2. For another ACP v1 agent, copy `antigravity.json` to a new file. Match the filename to the new profile ID and set the display name, executable, and arguments for the agent’s ACP command. The app includes a profile-writing guide in `threadrove-agent-profile/SKILL.md` and three JSON examples.
3. Choose **Reload profiles**, then **Check Connection** for the ACP agent. Select the participant when configuring the room. If the agent supports loading sessions, Threadrove resumes its session. Otherwise, the next request starts a new session with context from the room.

## Share notes with participants and subagents

Open **Room Store** in the room sidebar to create or edit Markdown documents. For example, an author can record the reproduction steps in `memory/save-format.md`. The reviewer can open that file to see which save to test.

| Folder | What to keep there |
| --- | --- |
| `skill/` | Procedures the team uses repeatedly |
| `memory/` | Decisions, verified findings, and preferences |
| `plan/` | Implementation steps and verification plans |
| `todo/` | Outstanding work and open questions |

Participants are instructed to pass the **absolute paths to room memory and relevant documents** when delegating to a subagent. If a subagent has findings to record, its parent assigns a separate output file. Another participant’s subagent can read that file directly. Each agent keeps its own conversation history. Read-only tasks return findings to the parent participant.

![The Room Store with a regression procedure, save-format note, autosave plan, and compatibility checklist](docs/media/memory-en-280.png)

## Configure the room manager

In **Room Settings → Room manager (assignment, summaries, reports)**, select Claude or Codex to choose a model or enter a model ID for this room. Leave the model blank to use Haiku for Claude or the app’s Codex manager default. **Automatic** selects the provider based on the participants. Request reports use the same model and Codex profile.

Use **Room manager instructions** to describe how this room assigns work and when the manager should ask a question. For example, in a data export room, enter “If the request leaves the file format open, ask which format to use before assigning the export.”

When the manager asks, the assignment waits. A suggested reply appears in the empty chat input. If you already have a draft, choose **Use suggested reply** to append the suggestion. Edit it as needed and press **Send** to answer. Each room has its own instructions.

## Assign work and review results

| What you want to do | Where to find it |
| --- | --- |
| Distribute work | Under **Room Settings → Room manager (assignment, summaries, reports)**, choose Automatic, Claude, or Codex. Independent assignments can run in parallel up to the room’s concurrency limit. |
| Schedule a message | Choose a recipient and a local time in the room. Send daily, weekly on a chosen weekday, or once on a specific date. Keep the app running at the scheduled time. |
| Share files and open links | Participants can attach files from outside the project folder. Web links in chats and reports open in your default browser. |
| Finish a handoff | The participant who receives a one-to-one handoff can report the result directly. Configured cross-reviews, integration checks, and final checks you request still run. |
| Read a report for one request | Set **Request report** to **On · Use room manager model**. A scrollable document appears below the final answer, with diagrams where useful. Reports are off by default. |
| Connect external tools | Configure MCP servers in the global settings of Claude Code or Codex CLI. ACP participants use their agent’s tool settings. Participants can use available CLIs and Computer Use directly and carry findings from the room forward when switching models. |
| Invite a participant to another room | Save their profile in the **Participant Store** on the home screen. Linked rooms share personality updates and keep their own roles. |
| Manage a long conversation | Use the automatic compaction setting for each AI or choose a token threshold in room settings. Manual compaction is available for active Claude sessions. |
| Back up a room | Make a backup in room settings and choose **Restore Backup** on the home screen. Threadrove restores the conversation, attachments, participants, and room documents in a separate room with fresh AI sessions. |

## Use the same room from a terminal

Keep the desktop app open and run the bundled CLI. Replace `ROOM_ID` with the ID from the room list, and `REQUEST_ID` with the ID returned when you send your request.

```sh
threadrove-cli rooms list
threadrove-cli send --room ROOM_ID --text "Check compatibility with an older save file" --wait
threadrove-cli result REQUEST_ID
threadrove-cli attachments REQUEST_ID --output-dir ./results
```

If the wait times out while the task is still running, use `threadrove-cli wait REQUEST_ID` to keep waiting on the same request.
