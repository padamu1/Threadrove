## 긴 대화의 보고서 생성 개선

- 긴 대화는 Rust가 구간별로 핵심 문장을 발췌합니다. 사용자 정정, 마지막 답변과 검증 결과를 우선 반영하며 원본 대화와 세션은 유지합니다.
- 유효한 근거 메시지가 20개를 넘어도 인용을 정리합니다. 긴 제목은 본문에 보존하고, 그림을 표시할 수 없는 경우에도 설명을 남깁니다.
- 시간 초과나 형식 오류가 발생하면 더 짧은 입력으로 텍스트 보고서를 한 번 더 요청합니다. 끝내 생성하지 못하면 요청, 참가자 답변과 검증 결과를 발췌해 표시합니다.
- 진단 로그에 시도별 입력·출력 크기, 소요 시간과 실패 사유를 기록합니다.

## More reliable reports for long conversations

- Threadrove now selects key passages from long conversations locally, prioritizing user corrections, the final reply and verification results. Original messages and sessions stay intact.
- Reports can recover from more than 20 valid citations. Long headings are preserved in the body, and explanations remain readable when a diagram cannot be displayed.
- After a timeout or invalid response, the manager retries once with a smaller, text-only request. If generation still fails, Threadrove displays clearly labeled excerpts from the request and participant replies alongside verification results.
- Local diagnostics record input and output sizes, elapsed time and failure reasons for each attempt.

## Downloads

Windows x64 · Setup EXE or portable ZIP

macOS · Apple Silicon (arm64) or Intel (x64), DMG or ZIP. Mac builds are ad-hoc signed and not notarized.

CLI · Skill ZIP

[SHA-256 checksums](https://github.com/padamu1/Threadrove/blob/v3.4.1/releases/v3.4.1/SHA256SUMS)
