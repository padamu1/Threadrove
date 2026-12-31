## 3.10.1 같은 지적이 세 번 나오면 담당자가 남은 문제를 보고합니다

- **반복 지적** · 같은 검증기가 같은 담당 작업에서 글자 잘림을 세 번 발견하면 다른 지적이 바뀌어도 해당 재검증을 멈춥니다. 글자 잘림은 미해결로 남고 독립적인 작업은 계속할 수 있습니다.
- **담당자 보고** · 수정과 재검증에 필요한 발언이 두 번 남지 않아도 Claude와 Codex 담당자는 시도한 내용과 다음 확인 사항을 보고합니다. 이때 방 발언 한도와 별도로 도구 없이 한 번 호출하므로 사용량이 늘 수 있습니다. ACP는 원래 답변에 검증 상태를 표시합니다.
- **참가자별 검증** · 코드와 화면을 나눠 작업할 때 담당 범위와 실제 변경 파일에 맞춰 검증합니다. 한 참가자가 통과해도 다른 참가자의 미해결 항목은 그대로 남습니다.
- **채팅 위치** · 목표와 검증 상태가 바뀌어도 최신 대화를 따라갑니다. 이전 메시지를 읽는 중에는 읽던 위치를 유지합니다.

**방 설정 → 검증**에서 첫 요청을 포함한 한도를 정하세요. 새 방의 기본값은 작업별로 검증기당 2회입니다. 세 번째 검증까지 허용하려면 3회 이상 또는 코드 검증기의 **전체 통과까지**를 선택하세요. 근거가 그대로이거나 남은 발언이 부족하면 더 일찍 멈춥니다.

## 3.10.1 Participants report unresolved issues when a finding comes up three times

- **Repeated findings** · If a reviewer flags clipped text three times on the same participant’s task, that review stops even when other findings change. The issue stays open and independent work can continue.
- **Participant follow-up** · Even when fewer than two turns remain for a fix and a recheck, Claude and Codex can explain what they tried and what to check next. This takes one extra call without tools outside the room’s turn limit and may increase usage. ACP shows the status on the original reply.
- **Separate reviews** · When participants split code and design work, reviews follow their assignments and the files they changed. One participant’s pass leaves the other’s open issues intact.
- **Chat position** · Goal and review updates keep the latest messages in view and preserve your place when you scroll back.

In **Room Settings → Review**, the limit includes the first check. New rooms default to two requests per validator per task. To allow a third check, choose at least three requests or **Until all pass** for code. Unchanged evidence or too few remaining turns can stop retries earlier.

## Downloads

Windows x64 · Setup EXE or portable ZIP

macOS · Apple Silicon (arm64) or Intel (x64), DMG or ZIP. The Mac builds use ad hoc signatures and have no Apple notarization.

CLI · Skill ZIP

[SHA-256](SHA256SUMS) · [Downloads / 다운로드](https://github.com/padamu1/Threadrove/releases/tag/v3.10.1)
