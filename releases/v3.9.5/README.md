## 3.9.5 채팅방에서 확인하는 검증 진행 상황

참가자가 답한 뒤에도 검증이 진행 중이면 입력창 위에 검증을 시작한 이유, 대조할 자료와 경과 시간이 표시됩니다.

- 방 매니저가 생략한 검증은 파일 형식만으로 다시 켜지지 않습니다.
- 코드·디자인 검증기는 이번 요청의 파일 발췌, 테스트·빌드 결과 또는 결과 이미지를 대조합니다. 셸을 실행하거나 Slack·Figma 같은 외부 서비스를 다시 조회하지 않습니다.
- 코드·디자인 검증은 회당 최대 45초입니다. 시간 초과와 근거 부족을 구분해 표시하고, 수정 후에도 근거가 그대로면 재검증을 멈춥니다.

이 변경은 별도 세션으로 실행하는 검증기에 적용됩니다. 참가자의 작업 권한과 기존 방 설정은 유지됩니다.

## 3.9.5 Follow verification in the chat room

When a check continues after a participant replies, a panel above the message box shows why it started, which evidence is being compared and how long it has been running.

- File types alone no longer trigger checks the room manager declined.
- Code and design validators compare source excerpts, test or build results, and output images from the current request. They do not run shell commands or revisit services such as Slack or Figma.
- Each code or design check has a 45-second limit. Timeouts and missing evidence are shown separately. Rechecks stop when the evidence is unchanged after a fix.

These changes apply to dedicated validators. Participant permissions and existing room settings stay in place.

## Downloads

Windows x64 · Setup EXE or portable ZIP

macOS · Apple Silicon (arm64) or Intel (x64), DMG or ZIP. The Mac builds use ad hoc signatures and have no Apple notarization.

CLI · Skill ZIP

[SHA-256](SHA256SUMS) · [Downloads / 다운로드](https://github.com/padamu1/Threadrove/releases/tag/v3.9.5)
