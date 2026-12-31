## 3.10.0 작업을 맡은 참가자가 검증 결과를 보고합니다

- **담당자별 검증** · 참가자가 작업을 마치면 켜진 검증기 중 결과물에 맞는 검증기가 확인합니다. 코드, 화면, 완성 이미지에 대한 수정 의견은 각각 원래 담당자에게 돌아갑니다.
- **반복 지적 처리** · 같은 작업에서 같은 검증기가 동일한 문제를 세 번 지적하면 해당 재검증을 멈춥니다. 미해결 상태는 남기고 다른 작업은 계속합니다. 담당자는 시도한 내용과 남은 문제, 다음 확인 사항을 채팅에 보고합니다.
- **요청 횟수** · **방 설정 → 검증**에서 첫 요청을 포함한 최대 횟수를 정하세요. 새 방의 기본값은 참가자 작업별로 검증기당 2회이며 기존 방의 한도는 유지됩니다. 근거가 바뀌지 않거나 한도에 도달하면 세 번보다 일찍 멈출 수 있습니다.
- **상황별 보고서** · 요청별 보고서를 켜면 담당자의 설명이 관련 결과에 반영됩니다. 처리 순서에 따라 결과가 달라질 때는 상황을 선택해 두 경로를 비교할 수 있습니다. 내려받은 HTML에는 모든 상황이 담깁니다.

방의 발언 한도가 소진됐거나 도구 사용을 차단할 수 없는 ACP 연결에서는 추가 보고를 요청하지 않고 원래 답변에 검증 상태를 남깁니다.

## 3.10.0 Feedback goes back to the participant who did the work

- **Individual reviews** · As each participant finishes, enabled validators check the relevant code, interface or finished artwork. Feedback goes directly to the person responsible for that task.
- **Repeated findings** · When the same validator flags the same issue three times on a task, it stops rechecking that task. The issue stays open while independent work continues. The participant explains what they tried, what remains unresolved and what to check next.
- **Request limits** · Set the maximum in **Room Settings → Review**. New rooms default to two requests per validator per participant task, including the first check. Existing limits carry over. Unchanged evidence or a lower limit can stop retries sooner.
- **Visual reports** · Turn on **Request report** to include the participant’s account with the relevant finding. When a change in the workflow affects the outcome, switch between scenarios to compare both paths. Downloaded HTML includes every scenario.

When the room runs out of turns or an ACP connection cannot disable tools, the original reply shows the review status without an extra participant call.

## Downloads

Windows x64 · Setup EXE or portable ZIP

macOS · Apple Silicon (arm64) or Intel (x64), DMG or ZIP. The Mac builds use ad hoc signatures and have no Apple notarization.

CLI · Skill ZIP

[SHA-256](SHA256SUMS) · [Downloads / 다운로드](https://github.com/padamu1/Threadrove/releases/tag/v3.10.0)
