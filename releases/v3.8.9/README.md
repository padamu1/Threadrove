## 목표 모드의 테스트 판정과 보고서

- Unity CLI의 컴파일 및 테스트 결과를 확인합니다. 필터에 일치한 테스트가 0건이면 통과로 처리하지 않으며, 전체 이름으로 다시 실행한 결과를 반영합니다.
- 보고서를 켠 방에서는 별도의 결과 요약 단계 없이 최종 보고서를 생성합니다. 새로운 검증 성공 기록이 생기면 같은 목표 목록에서도 작업을 이어갑니다.
- 자동 중단 보고서에는 참여자별 답변과 판정 사유가 남습니다. 새 대화를 시작하면 일시정지된 이전 목표는 접히며 다시 펼쳐 재개할 수 있습니다.

## Goal verification and reports

- Threadrove recognizes Unity CLI compilation and test results. A filter matching zero tests does not count as a pass. A subsequent run with a fully qualified name can provide the missing evidence.
- With reports enabled, Threadrove handles the final summary automatically. A newly verified command counts as progress even when the checklist stays the same.
- Automatic pause reports include replies from each participant and the reason for the decision. Starting a new conversation collapses a paused goal. Expand it to resume.

## Downloads

Windows x64 · Setup EXE or portable ZIP

macOS · Apple Silicon (arm64) or Intel (x64), DMG or ZIP. Mac builds are ad-hoc signed and not notarized.

CLI · Skill ZIP

[SHA-256](SHA256SUMS) · [Downloads / 다운로드](https://github.com/padamu1/Threadrove/releases/tag/v3.8.9)
