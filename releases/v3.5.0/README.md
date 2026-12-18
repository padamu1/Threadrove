## 외부 요청을 프로젝트에 배정하기

- 외부 연동 도구가 CLI로 새 활동을 알리면 Threadrove가 스레드별로 요청과 후속 작업을 관리합니다.
- 설정에서 프로젝트 방, Git 저장소, 로컬 기준 브랜치와 담당 범위를 등록하세요. 배정이 모호하면 검토 목록에서 프로젝트를 직접 선택하거나 요청을 건너뛸 수 있습니다.
- 자동 작업은 별도 Git 작업 트리에서 진행하고 결과를 로컬에 커밋합니다. 푸시와 병합은 직접 검토한 뒤 진행하세요. 신뢰하는 저장소만 등록하고 외부 서비스 조회 권한은 읽기 전용으로 제한하세요.
- macOS에서는 지원되는 APFS 볼륨에서 파일 복제를 활용해 작업 트리 생성 시 디스크 사용량을 줄입니다.

## Route external requests to projects

- Integrations can signal new activity through the CLI. Threadrove tracks each thread and queues follow-up work.
- Register a project room, Git repository, local base branch and scope in Settings. If the match is unclear, choose a project or skip the request in the review list.
- Automatic jobs use a separate Git worktree and commit locally. Review changes before pushing or merging. Use trusted repositories and restrict external readers to read-only access.
- On supported macOS APFS volumes, file cloning reduces disk use when creating worktrees.

## Downloads

Windows x64 · Setup EXE or portable ZIP

macOS · Apple Silicon (arm64) or Intel (x64), DMG or ZIP. Mac builds are ad-hoc signed and not notarized.

CLI · Skill ZIP

[SHA-256 checksums](https://github.com/padamu1/Threadrove/blob/v3.5.0/releases/v3.5.0/SHA256SUMS)
