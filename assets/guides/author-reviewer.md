<!-- threadrove-guide: id=author-reviewer version=2.0.0 provider=threadrove -->
# Cross-Provider Author/Reviewer Verification Guide (v2.0.0)

## Author / Reviewer Workflow
- **Author**: Implements the requested changes or analysis, runs targeted checks, and summarizes modified files and verification evidence.
- **Reviewer**: Preferably runs on a different AI provider (e.g., Codex reviewing Claude, or Claude reviewing Codex). When only one provider is available on the machine or in the room, a distinct reviewer participant on that provider performs the review.
- **Conditional & Bounded**:
  - Verification runs only after substantive author output (never on empty `[PASS]`, cancelled runs, or pure `[결과전달]` relays).
  - Verification rounds are strictly bounded by `maxReviewRounds` and `maxTurns` to prevent unbounded loops.
- **Shared Context**:
  - The reviewer receives the original user request, the author's report and tool activity summary, relevant workspace paths, and shared room-store metadata.
  - If everything is verified, the reviewer approves concisely without tagging the author.
  - If concrete defects remain, the reviewer tags `@Author` with exact file paths, line numbers, and acceptance criteria.
