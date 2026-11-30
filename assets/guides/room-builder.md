<!-- threadrove-guide: id=room-builder version=2.0.0 provider=threadrove -->
# Natural-Language AI Room Builder Guide (v2.0.0)

## Room Builder Principles
- The AI room builder is opt-in and maintains a persistent settings conversation separate from the room's work chat.
- Planning calls run in an isolated temporary directory with the existing authenticated CLI and never write files into any linked project.
- Generated plans are always previewed before application, support undo, and can be staged for the next task when a room is busy.
- When both Claude and Codex are available, author and reviewer roles are paired across providers; when only one provider is available, all roles are assigned to that provider.
