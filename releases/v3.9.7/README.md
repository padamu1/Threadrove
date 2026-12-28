## 3.9.7 방을 옮기면 해당 방의 대화만 표시합니다

이미지 미리보기를 불러오는 중에 방을 옮겼다가 돌아오면, 방 제목과 참여자는 바뀌어도 이전 방의 대화가 화면에 남을 수 있었습니다. 이때 메시지를 보내면 상단에 표시된 방에 저장됐습니다.

- 방을 나갈 때 이전 대화를 화면에서 지우고, 돌아오면 불러오지 못한 미리보기를 다시 요청합니다.
- 방 설정 저장이 늦게 끝나도 현재 보고 있는 다른 방의 대화를 덮어쓰지 않습니다.
- 대화를 표시할 수 없으면 안내와 함께 방 목록으로 돌아가 잘못된 방에 메시지를 보내는 일을 막습니다.

기존 대화와 AI 세션은 그대로 유지됩니다. 방을 초기화할 필요가 없습니다.

## 3.9.7 Keep each conversation in its own room

Switching rooms while image previews were loading could leave the previous conversation on screen when you returned. The title and participants had already changed. Messages sent in that state went to the room shown in the header.

- Leaving a room clears its messages from the screen. Returning retries skipped previews.
- A delayed settings update can no longer replace another room’s conversation.
- If a conversation cannot be displayed, Threadrove shows a notice and returns to the room list to prevent sending to the wrong room.

Existing conversations and AI sessions are preserved. No room reset is needed.

## Downloads

Windows x64 · Setup EXE or portable ZIP

macOS · Apple Silicon (arm64) or Intel (x64), DMG or ZIP. The Mac builds use ad hoc signatures and have no Apple notarization.

CLI · Skill ZIP

[SHA-256](SHA256SUMS) · [Downloads / 다운로드](https://github.com/padamu1/Threadrove/releases/tag/v3.9.7)
