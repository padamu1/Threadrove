# Threadrove

**English** · [한국어](README.ko.md)

Threadrove connects Claude Code and Codex CLI to one project room on Windows and macOS. Ask an author to fix a problem and a reviewer to check that existing behavior still works. Their findings appear in the same conversation. Both roles can use the same AI service.

**[Download the latest release](https://github.com/padamu1/Threadrove/releases/latest)** · [What changed in 2.2.0](https://github.com/padamu1/Threadrove/releases/tag/v2.2.0)

On Windows x64, choose the `setup.exe` installer or the portable ZIP. On macOS, check **About This Mac** and choose `mac-arm64.dmg` for Apple Silicon or `mac-x64.dmg` for Intel. Install and sign in to the CLI for each AI service you plan to use. [Claude Code setup](https://code.claude.com/docs/en/overview) · [Codex CLI setup](https://developers.openai.com/codex/cli/)

![An author investigates an autosave freeze and a reviewer checks an older save file in the same room](docs/media/room-en-220.png)

*All screenshots show the Threadrove 2.2.0 Windows app with example conversations and documents.*

## Give the room its first task

1. From the home screen, choose **Manual setup → Room setup → Official v1 · Implementation and review**. Select your project folder and choose **Create**. The author implements the change and the reviewer checks it in read-only mode.
2. Describe the problem and what would count as a fix. For example, “Find and fix the freeze during autosave, then check that a save from the previous version still opens.” Use `@name` to address a participant directly.
3. For a different team, choose **Create room by chat**, describe the roles, and review the preview. In an existing room, open **Room setup** to review and apply changes.

![Manual setup with the implementation and review preset selected](docs/media/create-en-220.png)

## Share notes with participants and subagents

Open **Room Store** in the room sidebar to create or edit Markdown documents. For example, an author can record the reproduction steps in `memory/save-format.md`. The reviewer can open that file to see which save to test.

| Folder | What to keep there |
| --- | --- |
| `skill/` | Procedures the team uses repeatedly |
| `memory/` | Decisions, verified findings, and preferences |
| `plan/` | Implementation steps and verification plans |
| `todo/` | Outstanding work and open questions |

In 2.2.0, participants are instructed to pass the **absolute paths to room memory and relevant documents** when delegating to a subagent. If a subagent has findings to record, its parent assigns a separate output file. Another participant’s subagent can read that file directly. Each agent keeps its own conversation history. Read-only tasks return findings to the parent participant.

![The Room Store with a regression procedure, save-format note, autosave plan, and compatibility checklist](docs/media/memory-en-220.png)

## Assign work and review results

| What you want to do | Where to find it |
| --- | --- |
| Distribute work | Under **Room Settings → Room manager (assignment and summaries)**, choose Automatic, Claude, or Codex. Independent assignments can run in parallel up to the room’s concurrency limit. |
| Get a report on a final answer | Under **One-page report**, choose Claude or Codex. The default is **Off**. You can select a separate report model. The generated SVG report and a copyable summary appear below the final answer. |
| Connect external tools | Depending on the providers in the room, you’ll see separate lists for **Claude MCP**, **Codex MCP**, and **Codex Apps**. Refresh each list and select the connections you need. |
| Invite a participant to another room | Save their profile in the **Participant Store** on the home screen. Linked rooms share personality updates and keep their own roles. |
| Manage a long conversation | Use the automatic compaction setting for each AI or choose a token threshold in room settings. Manual compaction is available for active Claude sessions. |
| Back up a room | Make a backup in room settings and choose **Restore Backup** on the home screen. Threadrove restores the conversation, attachments, participants, and room documents in a separate room with fresh AI sessions. |

![Room settings showing the verification workflow, assignment manager, one-page report, and report model](docs/media/settings-en-220.png)

## Use the same room from a terminal

Keep the desktop app open and run the bundled CLI. Replace `ROOM_ID` with the ID from the room list, and `REQUEST_ID` with the ID returned when you send your request.

```sh
threadrove-cli rooms list
threadrove-cli send --room ROOM_ID --text "Check compatibility with an older save file" --wait
threadrove-cli result REQUEST_ID
threadrove-cli attachments REQUEST_ID --output-dir ./results
```

If the wait times out while the task is still running, use `threadrove-cli wait REQUEST_ID` to keep waiting on the same request.
