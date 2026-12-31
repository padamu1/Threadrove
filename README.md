# Threadrove

**English** · [한국어](README.ko.md)

Threadrove connects Claude Code, Codex CLI, and agents that support Agent Client Protocol (ACP) v1 to one project room on Windows and macOS. Ask an author to fix a problem and a reviewer to check that existing behavior still works. Their findings appear in the same conversation. Both roles can use the same AI service.

**[Windows x64 installer](https://github.com/padamu1/Threadrove/releases/download/v3.10.1/Threadrove-3.10.1-win-x64-setup.exe)** · [Portable ZIP](https://github.com/padamu1/Threadrove/releases/download/v3.10.1/Threadrove-3.10.1-win-x64.zip) · [CLI skill ZIP](https://github.com/padamu1/Threadrove/releases/download/v3.10.1/threadrove-cli-skill-3.10.1.zip) · [What’s new in 3.10.1](https://github.com/padamu1/Threadrove/releases/tag/v3.10.1) · [SHA-256](releases/v3.10.1/SHA256SUMS) · [All releases](https://github.com/padamu1/Threadrove/releases)

**macOS 3.10.1** · [Mac Apple Silicon DMG](https://github.com/padamu1/Threadrove/releases/download/v3.10.1/Threadrove-3.10.1-mac-arm64.dmg) · [Mac Apple Silicon ZIP](https://github.com/padamu1/Threadrove/releases/download/v3.10.1/Threadrove-3.10.1-mac-arm64.zip) · [Mac Intel DMG](https://github.com/padamu1/Threadrove/releases/download/v3.10.1/Threadrove-3.10.1-mac-x64.dmg) · [Mac Intel ZIP](https://github.com/padamu1/Threadrove/releases/download/v3.10.1/Threadrove-3.10.1-mac-x64.zip)

Choose the installer or portable ZIP for Windows, or the DMG or ZIP for your Mac chip. Mac builds are ad-hoc signed and not notarized. Install and sign in to each AI service’s CLI. [Claude Code setup](https://code.claude.com/docs/en/overview) · [Codex CLI setup](https://developers.openai.com/codex/cli/)

## What’s new in 3.10.1

**Each reviewer counts findings separately for each participant’s task.** Suppose a reviewer flags a misplaced button and clipped text on an order screen. Fixing the button preserves the count for clipped text. On the third occurrence, the review stops and the issue stays open. Another participant can keep working on notifications.

- **When the room runs out of turns**, Claude and Codex participants can still explain what they tried and what to check next. This takes one extra call without tools and may increase usage.
- **When participants split code and design work**, reviews follow the assignments and the files each participant changed. As the goal and review status change, chat keeps the latest messages in view or holds your place if you scrolled back.
- **Turn on Request report** in room settings and choose **On · Use room manager model**. The report includes the participant’s explanation with the relevant finding. When a workflow changes, switch between scenarios to compare the steps and outcomes.

In this test order, the label printer failed after the customer received an alert. Retrying the whole order sent a duplicate. Retrying just the print job kept the alert count at one.

![When printing fails, retrying the entire order sends two alerts. Retrying only the print job sends one.](docs/media/report-en-3100.png)

If you haven’t customized your report instructions, the new default guide applies automatically after the update. Custom instructions saved in 3.9.1 or later carry over. To switch back to the default guide, open **Settings → Request report skill**, select **Restore default skill** and save. If you upgrade directly from 3.9.0 or earlier, copy any instructions you need before the one-time reset.

## Share a participant session

- Share an AI session across roles in one room or across rooms. Select the shared badge in the room list or open a participant card to see the session ID and linked roles. Existing participants keep their own sessions until you connect them.
- Choose Change session → Enter ID to resume a local Claude Code or Codex CLI session from the same project folder. ACP links require a session returned by an agent that supports resuming or loading it.
- Threadrove runs requests for the same session in order. Roles and chat logs stay separate, but the AI can carry context between linked rooms. Link only trusted rooms and avoid running the same session in another app at the same time.

![Three roles sharing one AI session across two rooms](docs/media/session-en-390.png)

## Guide work in progress

- During Goal mode, send a message such as “Check a save from the previous version too.” The original goal stays in place and the current turn continues. Participants receive your guidance on their next turn. Use an `@mention` to address a specific participant.
- If guidance arrives during a completion check, the manager reassesses the goal with the new instructions. The room’s turn limit still applies.
- With reports enabled, the room generates one final report once the goal is met. Automatic stops generate a progress report. Intermediate steps and manual pauses produce no reports. Ordinary chat keeps its existing report settings.

## Change a room’s working directory

- Open **Room Settings → General → Change working directory** to choose a folder or enter its full path. In the local web view, enter a path on the computer running Threadrove.
- In **Room setup**, ask “Change the working directory to `~/Projects/SaveDemo-v2`”. Review both paths and choose **Apply Now** or **Apply from next task**.
- Chat history and participant settings stay in the room. Each participant starts a fresh AI session in the new folder. Files stay in place. You can schedule a change while work is running. Close the room terminal before switching folders.

![Changing the working directory in Room Settings](docs/media/path-en-383.png)

## Goal mode

- Select **Goal mode** above the message box and describe what counts as done. The bar shows **Planning** while the manager prepares the checklist. Participants start automatically when the plan is ready. When the queue empties, the room manager checks results and verification records and assigns unfinished work. Ordinary messages keep their existing behavior.
- Expand the goal bar above the conversation to track **Remaining** and **Completed** items. Send additional requirements while work is running, or pause, edit and resume the goal. You can resume a saved goal after reopening the app.
- Work pauses when required work needs your approval or the same items remain after three consecutive checks. If planning fails, check your connection and manager model settings, then resume the goal. Room turn and review limits still apply. Additional calls may increase usage and costs.

## Open a terminal in the room

Select **Terminal** at the top of a desktop room to run commands or sign back into a CLI in the project folder. Threadrove opens PowerShell on Windows and your default login shell on macOS.

Expand the terminal to inspect output or collapse it to keep chatting while a command runs. Leaving the room or closing the app ends the session. Terminal input and output stay out of the chat.

![Example of a test run in the room terminal with the Participants tab open](docs/media/terminal-en-382.png)

## Room sidebar and role-specific reviews

**Keep the conversation open while you manage the room.** Switch between participants, room settings and storage in the sidebar. Change a model or effort level on a participant’s card. In **Storage**, search for a name or path such as `memory/save-format.md`. Drag the divider to resize the sidebar or double-click it to reset the width.

**Enable the reviewers you need in Room Settings → Review.** The art validator can suggest concepts before work starts and compare a finished image with the brief. The design reviewer checks layout and readability. The code validator checks the participant’s file excerpts and test results. Reviewers use the supplied evidence. For a compatibility check, ask the participant to open an older save and provide the result for review.

**Reuse a team.** In **Manual setup**, choose profiles from the **Participant Store** or restore a backup into a new room. Profiles can include a default role, standing instructions and assignment keywords.

On macOS, pasting images from websites and other apps is more reliable. On Windows, Threadrove asks for confirmation before running supported `.cmd` links inside the project.

### Set limits for work and review

- **Maximum requests per participant task** counts the first check. The default for new rooms is two requests per validator. A saved setting of two retries appears as three requests. One participant’s checks leave everyone else’s allowance intact.
- To allow a third check, choose **at least three requests** or select **Until all pass** for code. The third occurrence of a finding stops that review even if other findings change. Unchanged evidence, economy mode or the room’s turn limit can stop reviews earlier.
- A fix and a recheck need two turns. If fewer remain, the participant can report what is unresolved. A **Review follow-up** from Claude or Codex uses one extra call outside the room’s turn limit. It cannot use tools, start new work or trigger another review. ACP shows the status on the original reply.
- **Room Settings → General → Unlimited turns** lets participants continue until the work finishes or you stop it. Review limits still apply. Usage and costs may increase.

### Route external requests to a project

Register a project room, Git repository, local base branch and scope in Settings. When an integration signals activity through the CLI, Threadrove queues follow-ups by thread. If the project is unclear, choose one or skip the request. Automatic jobs commit locally in a separate Git worktree. Review the changes before pushing or merging.

## Working with documents, browsers and reports

Select **Browser → Install Chromium and start** in a desktop room. One room can use up to two tabs at a time. Hiding the panel or leaving the room keeps the session active. Select **Stop** to end it. Closing the app or 10 minutes of inactivity also ends it. Each room has its own sign-in profile, excluded from backups.

**Select Start privately before launch or Pause access before signing in.** Participants can send visible page content, screenshots and console errors to their AI providers while access is on. Detected password and verification code fields also pause access, but sites can use custom controls. Once it is safe to share the page, select **Allow participants** to restore access from the next turn.

One participant at a time can use the browser. Read-only roles can only observe. Approval requests expire after 45 seconds. Approved files go to `Downloads/Threadrove` in your home directory. Pausing cannot reverse actions already taken.

![A reviewer’s click request and a test page next to the conversation](docs/media/browser-en-392.png)

Threadrove limits oversized session events and saves a recovery copy alongside each room. On startup it can restore a missing or damaged file from a valid copy with the same room ID.

Attach documents to a conversation and refer to them in follow-ups. Threadrove indexes room notes, checks the files behind earlier findings, and flags missing build or test evidence in chat and reports. A passing test from before the last edit no longer counts as verification of that edit.

Independent reviewers can check changed files without seeing the author's conclusion in their review summary. Repeated identical build or test failures now trigger a warning and can stop automatic rechecks.

### Reading a report

Reports can include up to three screenshots, videos or files shared for the request. In a comparison, use the buttons above the paths to switch scenarios. The downloaded HTML includes all scenarios.

Click an image or illustration to enlarge it. In the desktop app, you can also play a demo from the report. **Download report** saves an HTML copy with illustrations and loaded image previews. Save original files and videos separately from the room.

In the sample below, the manager calls out two overbooked classes and lists the extra seats to request. Select **Issues and checks** to focus on the affected rows. Select it again to restore the full table.

![An example class list with two capacity issues and the next steps](docs/media/report-sheet-en-393.png)

The manager chooses a visual based on the conversation. A workflow can branch and rejoin, and a schedule can highlight overlapping time slots. Expand supporting evidence when you need it. Threadrove draws the visuals from validated data and skips remote images in report text.

*Screenshots may vary by app version. The room, conversation, and documents are examples.*

## Work in a Slack thread

Slack is off by default. If you previously used a standalone listener, stop it before configuring the built-in listener. Turning Slack off blocks new requests and hides video sharing without deleting saved settings.

Threadrove stores connection settings in macOS Keychain on Mac and protects them with DPAPI on Windows. Neither platform requires a separate Python installation.

1. Enable Socket Mode and subscribe your Slack app to mentions and channel messages. Install it in the workspace and invite it to the channel.
2. In Threadrove, turn on **Settings → Enable Slack** and enter your app and bot tokens under **Slack access and tokens**. Choose allowed channels, who can mention the bot, and who can request follow-up work separately. **Anyone allowed to request work can also select a working folder on this PC.** Save and restart Threadrove after changing permissions or tokens.
3. Mention the bot in a channel, for example `@Threadrove Summarize this discussion and list open questions.` You can set a working folder and permissions per channel. Each thread gets its own room under **Background rooms**. Results and attachments appear in the same thread, visible to anyone who can read the channel.

When Slack is enabled, the bot starts with Threadrove. Keep the desktop app open to receive requests. Authorized members can follow up in the thread without mentioning the bot. AI distinguishes requests from conversation. Mention the bot directly if a request goes unanswered.

- **Room recovery** — Deleting a room preserves folders you selected. It also removes new temporary folders created automatically for unregistered channels. The next request recreates the room from the thread history. Only the names of earlier attachments are restored.
- **Video sharing** — Attach a video to a Slack mention or reply in a connected thread. In Threadrove, select **Share to Slack** on a video card to send the original file to an allowed channel.

## Open a room in your browser

In the desktop app, choose **Settings → Start local web**. A browser opens on the same computer, where you can continue in an existing room with the same participants and ongoing work. Keep the desktop app running. To reopen the tab, choose **Open in browser**. To end browser access, choose **Stop local web**.

Each room opens in the browser at its latest 60 messages. Use **Previous** and **Next** to move through the conversation, or **Latest** to return to the newest messages.

![The local web room showing messages 5–64 of 64 and the Previous, Next, and Latest controls](docs/media/local-web-en-382.png)

## Follow long-running work

Starting with version 2.7.3, when Claude starts a background Bash command and needs its result, the room shows a progress message and marks the participant as waiting. For example, during a Git LFS pull you can see that files are downloading. The same participant receives the completion notification, checks the outcome, and reports back. Asking Claude only to start a service can finish as soon as it is ready.

Claude and Codex can also schedule a follow-up when an external tool such as Unity is still starting. Stopping the room cancels the scheduled check.

If you add a requirement while a participant is working, Threadrove can queue it for their next turn and include both the request and the follow-up in one report. Within a request, Threadrove can reuse a completed review when the reviewer, scope, and Git workspace are unchanged. Direct requests for another review and final integration checks still run.

## Give the room its first task

1. From the home screen, choose **Manual setup → Room setup → Official v1 · Implementation and review**. Select your project folder and choose **Create**. The author implements the change and the reviewer checks it in read-only mode.
2. Describe the problem and what would count as a fix. For example, “Find and fix the freeze during autosave, then check that a save from the previous version still opens.” Use `@name` to address a participant directly.
3. For a different team, choose **Create room by chat**, describe the roles, and review the preview. In an existing room, open **Room setup** to review and apply changes. You can follow progress while the setup is being generated and retry a failed setup request with the same text.

![Manual setup with the implementation and review preset selected](docs/media/create-en-382.png)

## Add an agent to the room

1. Install and sign in to the agent you want to use. In Threadrove, choose **Settings → Open profile folder**. The built-in profiles are `claude.json`, `codex.json`, and `antigravity.json`. The Antigravity profile runs `agy acp`.
2. For another ACP v1 agent, copy `antigravity.json` to a new file. Match the filename to the new profile ID and set the display name, executable, and arguments for the agent’s ACP command. The app includes a profile-writing guide in `threadrove-agent-profile/SKILL.md` and three JSON examples.
3. Choose **Reload profiles**, then **Check Connection** for the ACP agent. Select the participant when configuring the room. If the agent supports loading sessions, Threadrove resumes its session. Otherwise, the next request starts a new session with context from the room.

## Share notes with participants and subagents

Open **Storage** in the room sidebar to create or edit Markdown documents. For example, an author can record the reproduction steps in `memory/save-format.md`. The reviewer can open that file to see which save to test.

| Folder | What to keep there |
| --- | --- |
| `skill/` | Procedures the team uses repeatedly |
| `memory/` | Decisions, verified findings, and preferences |
| `plan/` | Implementation steps and verification plans |
| `todo/` | Outstanding work and open questions |

Participants are instructed to pass the **absolute paths to room memory and relevant documents** when delegating to a subagent. If a subagent has findings to record, its parent assigns a separate output file. Another participant’s subagent can read that file directly. Each agent keeps its own conversation history. Read-only tasks return findings to the parent participant.

![The Storage tab showing regression.md under Skill and a search field for room documents](docs/media/memory-en-382.png)

## Configure the room manager

In **Room Settings → Manager**, select Claude or Codex to choose a model or enter a model ID for this room. Leave the model blank to use Haiku for Claude or the app’s Codex manager default. **Automatic** selects the provider based on the participants. Request reports use the same model and Codex profile.

Use **Room manager instructions** to describe how this room assigns work and when the manager should ask a question. For example, in a data export room, enter “If the request leaves the file format open, ask which format to use before assigning the export.”

When the manager asks, the assignment waits. A suggested reply appears in the empty chat input. If you already have a draft, choose **Use suggested reply** to append the suggestion. Edit it as needed and press **Send** to answer. Each room has its own instructions.

## Assign work and review results

| What you want to do | Where to find it |
| --- | --- |
| Distribute work | Under **Room Settings → Manager**, choose Automatic, Claude, or Codex. Independent assignments can run in parallel up to the room’s concurrency limit. |
| Schedule a message | Choose a recipient and a local time in the room. Send daily, weekly on a chosen weekday, or once on a specific date. Keep the app running at the scheduled time. |
| Share files and open links | Participants can attach files from outside the project folder. Web links in chats and reports open in your default browser. |
| Finish a handoff | The participant who receives a one-to-one handoff can report the result directly. Configured cross-reviews, integration checks, and final checks you request still run. |
| Read a report for one request | Set **Request report** to **On · Use room manager model**. Read the result and any next steps below the final reply. Reports are off by default. |
| Connect external tools | Configure MCP servers in the global settings of Claude Code or Codex CLI. ACP participants use their agent’s tool settings. Participants can use available CLIs and Computer Use directly and carry findings from the room forward when switching models. |
| Invite a participant to another room | Save their profile in the **Participant Store** on the home screen. Linked rooms share personality updates and keep their own roles. |
| Manage a long conversation | Use the automatic compaction setting for each AI or choose a token threshold in room settings. Manual compaction is available for active Claude sessions. |
| Back up a room | Make a backup in room settings and choose **Restore Backup** in **Manual setup**. Threadrove restores the conversation, attachments, participants, and room documents in a separate room with fresh AI sessions. |

## Use the same room from a terminal

Keep the desktop app open and run the bundled CLI. Replace `ROOM_ID` with the ID from the room list, and `REQUEST_ID` with the ID returned when you send your request.

```sh
threadrove-cli rooms list
threadrove-cli send --room ROOM_ID --text "Check compatibility with an older save file" --wait
threadrove-cli result REQUEST_ID
threadrove-cli attachments REQUEST_ID --output-dir ./results
```

If the wait times out while the task is still running, use `threadrove-cli wait REQUEST_ID` to keep waiting on the same request.
