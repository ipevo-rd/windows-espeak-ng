# CLAUDE.md

## 發版規則

- 本 repo 是對內發 NuGet 的套件 repo。
- 發版以 `develop` 為主：release tag 打在 `origin/develop` 的 commit 上，不需要先合併到 `master`。
- `master` 只是類似備存的分支，不參與發版；不要為了發版開 develop → master 的 PR，發版前也不必檢查 master 是否同步。
- 同意 AI 依 `/release` skill 的確認流程在 develop 上發版（打 tag、推 tag）。
- 沒有 beta／pre-release；版號一律三碼 `X.Y.Z` 正式版，一直往上發。
- 發版請用 `/release` skill（`.claude/skills/release/SKILL.md`）。
- 本規則優先於全域 CLAUDE.md 的「master／main 只作發行」。
