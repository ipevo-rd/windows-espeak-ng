---
name: release
description: 發版改版說明助手；以 `/release <版號或 tag>` 叫用，替這一版寫給非工程人員看的白話改版說明（每個 tag 都是正式版，一份清單，範圍為上一個 release tag 之後到本版），內容依範圍內所有 commit 實際做的事歸納成白話句子（含 CI、文件、測試、AI 規則等開發流程的變動，不區分收不收錄；PR 與 issue 只當輔助資料），寫好後逐句判斷，屬 RD 的程式架構維護或開發流程的句子開頭加 `[RD] ` 並排在最後，最後才在句尾標上相關 issue。tag 不存在時，使用者確認說明後在 origin/develop 最新 commit 打附註 tag 並 push，CI 推送 NuGet 後會以 tag 說明當 Release 內文；tag 已存在時，使用者確認後以 `gh release edit`（草稿 Release 的 tag 名顯示為 `untagged-…` 時改以 release id 寫入）換掉 Release 上方的說明或提醒行，下方自動 PR 區依 CI 同一規則重產（GitHub 自動產生的舊格式內文也一併改成新格式）。要發版打 tag、要寫或重寫改版說明、Release 內文出現「改版說明尚未產生，請執行 `/release <tag>`」時使用。
---

# 發版改版說明

適用 repo：`ipevo-rd/windows-espeak-ng`（NuGet 套件 Ipevo.Windows.EspeakNg；tag 格式 `release-v<三碼版號>`，例 `release-v1.0.2`；CI 推送 NuGet 後建立的 Release 名稱為「Ipevo.Windows.EspeakNg v<版號>」，只放說明、不附檔案，一律不標 pre-release 並設為 Latest）。

目的：讓 GitHub Release 內文直接是業務、PM、測試、客服看得懂的改版說明，不必每次發版另外請人改寫 PR 清單。改版說明由叫用本 skill 的本機 Claude Code 撰寫，不需任何 AI 憑證；CI（`.github/workflows/publish.yml`「組合 Release 內文」）只把 tag 說明放進 Release，不呼叫 AI。

CI 產出的 Release 內文格式（本 skill 寫入與重刷都以此為準）：

- 上方：tag 有說明（去頭尾空白後非空）時為該說明；tag 沒有說明或是一般 tag 時，第一行為粗體提醒「改版說明尚未產生，請執行 `/release <tag>`」。
- 下方：自動 PR 區，以一行分界標記 `<!-- auto-pr-list -->` 開頭，標記之後到內文結尾都是 PR 區。PR 區由 GitHub generate-notes API（`POST repos/{owner}/{repo}/releases/generate-notes`，只產生不寫入）產生，範圍依步驟 3；清單只取 `## What's Changed` 段的 PR 行（`* ` 開頭），拿掉 `## What's Changed` 行、`## New Contributors` 段與 `**Full Changelog**: …` 行，並把每一行 PR 從 `* <標題> by @<作者> in <PR 網址>` 改成 `* <標題> [#<N>](<PR 網址>)`（例 `* 修正資料目錄敘述 [#3](https://github.com/<owner>/<repo>/pull/3)`；標題開頭一個「#數字」加空白（例 `#3 `）拿掉，標題中間或結尾的 #編號與其餘文字原樣保留；PR 網址照 generate-notes 給的）。格式不符的 `* ` 開頭行原樣保留，CI 在 log 記一行警告（只記筆數），本 skill 重刷時在「給 RD 的附註」列出。
  - 格式：一份由舊到新的清單，整份收進一個預設折起的 `<details>`，`<summary>` 為「PR 清單（v<本版版號>）」。
  - 有上一個 tag（步驟 3）：`tag_name`＝本版 tag、`previous_tag_name`＝上一個 tag。
  - 沒有上一個 tag（本版是第一個 release tag）：只帶 `tag_name`＝本版 tag（從專案開頭算）。
  - 範圍內沒有 PR 時清單為空，`<details>` 內只有空行。
- CI 重跑時，Release 已有內文就不動內文。
- 舊格式（GitHub 自動產生的內文，例如在 GitHub 網頁手動建立 Release 時按了自動產生）：沒有分界標記，有一行恰為 `## What's Changed`，或有 `**Full Changelog**: ` 開頭的行；由 `## What's Changed` 段、可能有的 `## New Contributors` 段（兩段都是標題加 `* ` 開頭的行）與 `**Full Changelog**: …` 行組成，其餘非空白行視為人手寫的說明行。重刷時辨識後整份改成新格式（步驟 7）。

## 規則

- 叫用本 skill 即視為同意本流程的 `git fetch`、`git tag -a`、`git push origin refs/tags/<tag>`、刪除同名草稿 Release（`gh api -X DELETE repos/{owner}/{repo}/releases/<id>`，只在步驟 2 判定全部是草稿、且使用者在步驟 6 同意刪除後）（建 tag 模式）與 `gh release edit` 或 `gh api -X PATCH repos/{owner}/{repo}/releases/<id>`（重刷模式，只改內文），不另外詢問；但寫入前一定先給使用者確認改版說明，確認後才寫。無人值守模式也一樣停下等確認。
- 其他 git 寫入（commit、checkout、switch、merge、reset、stash、刪 tag、force push）一律不做；不改 repo 內任何檔案；暫存檔放 session 的 scratchpad 或系統暫存資料夾。
- 任一步不符預期就停下回報，不猜、不改用其他來源或其他分支（不可靜默 fallback）。
- 含中文的指令輸出用 Git Bash；`gh issue view`、`gh pr list` 一律用 `--json` 取資料。
- 工具 shell 內 SSH 被拒（`Permission denied (publickey)`）時改走 HTTPS 加 gh 憑證：`git -c credential.helper= -c 'credential.helper=!gh auth git-credential' <fetch 或 push> https://github.com/<owner>/<repo>.git <refspec>`。
- 範圍內 commit 很多（超過 50 個）或相關 issue 很多（超過 10 張）時，可派 `[Sonnet] 讀取範圍內 commit`（例行工作；唯讀，不改任何檔、不做 git 寫入）依步驟 4 的分組分批讀，並行最多 4 個；每組回報實際改了什麼（以 commit 與 diff 為準）、是否屬 RD 的程式架構維護或開發流程（決定是否加 `[RD] ` 與排列位置）、帶來的效果或目的、是否在修範圍內其他變更造成的問題、相關 issue 編號與依據（讀 issue 時以最新留言的決定為準）。歸納、撰寫與取捨由主程序做。
- 回覆用繁體中文、不用表情符號。

## 1. 解析版號

- args 是 tag：去掉開頭的 `release-v` 或 `release-`（正則 `^release-v?`）取版號；args 是版號就直接用。
- 版號整個字串須符合 `\A[0-9]+\.[0-9]+\.[0-9]+\z`（三碼），否則停下回報格式不合法（不修剪、不猜、不補碼）。
- 每個 tag 都是正式版，沒有 beta。新 tag 名一律是 `release-v<版號>`。
- 發版以 `develop` 為主：新 tag 一律打在 `origin/develop` 最新 commit，不需要先合併到 `master`。`master` 現在只是備存分支，不參與發版。既有舊 tag 可能打在 `master` 上（`release-v1.0.0`、`release-v1.0.1` 指向的 commit 同時在 `origin/master` 與 `origin/develop` 上），判斷上一個 tag 與 ancestor 檢查時舊 tag 在其中之一上即可；新 tag 只能在 `develop` 上。
- tag 的三碼版號（例 `release-v1.0.1`）是本 repo NuGet 套件的版號；四碼（例 `1.52.0.x`）是 espeak-ng 上游來源的版號，不用來打 tag。`/release` 只接受三碼。
- 比較版號時逐碼比數值。比較既有 tag 時，tag 名解析規則同 `publish.yml`「組合 Release 內文」：去掉 `^release-v?` 後須為三碼或四碼（CI 的「從 tag 取出版號」也接受四碼），三碼補 `.0` 後以四碼比較；解析不了的 tag 略過並記入「給 RD 的附註」。

## 2. 取得最新狀態並判斷模式

1. `git fetch --no-tags origin '+refs/heads/develop:refs/remotes/origin/develop' '+refs/heads/master:refs/remotes/origin/master'`（不帶 tag，本機 tag 不變；`master` 只用來接受打在 master 上的舊 tag）。
2. `git ls-remote --tags origin 'refs/tags/release*'` 取得遠端所有 release tag 與其 commit（`^{}` 那一行是附註 tag 指向的 commit）。以下「tag 存在」一律指遠端存在。
3. 決定 tag 名：
   - args 是 tag：就用它。
   - args 是版號：遠端 tag 中依步驟 1 規則解析後版號相同的，只有一個就用它；沒有就用 `release-v<版號>`；超過一個就停下回報，請使用者指定 tag。
4. 列出全部 Release（含草稿）：`gh api 'repos/{owner}/{repo}/releases?per_page=100' --paginate`，取 `id`、`tag_name`、`name`、`draft`、`prerelease`、`created_at`、`published_at`、`body`。`releases/tags/<tag>` 看不到草稿，不要用它判斷 Release 是否存在。同一 tag 有多個 Release 時比照 CI：已發佈優先，其次 `id` 最小。
   - **找該 tag 的 Release**（以下「該 tag 的 Release」「該 tag 名的 Release」都依此找）：先找 `tag_name` 等於該 tag 的 Release。找不到時，再找草稿中 `name` 結尾的 `v<版號>`（CI 建立的名稱為 `Ipevo.Windows.EspeakNg v<版號>`）與本版相同者：GitHub 的草稿 Release 在 API 裡 `tag_name` 可能顯示成 `untagged-…`，用 tag 名比對不到。以名稱找到的草稿一律以 `id` 讀寫（`gh api repos/{owner}/{repo}/releases/<id>`、`gh api -X PATCH repos/{owner}/{repo}/releases/<id>`），不用 tag 名，並在「給 RD 的附註」註明是依名稱找到的。
5. 判斷模式：
   - **建 tag 模式**（tag 不存在）：
     - 本機已有同名 tag：停下回報，不產出。
     - 已有該 tag 名的 Release（tag 被刪但 Release 還在），且其中任何一個已發佈（`draft` 為 false）：停下回報，不產出、不刪除。
     - 已有該 tag 名的 Release，且全部是草稿：繼續建 tag 模式，記下這些草稿的 `id`（步驟 7 打 tag 前刪除）。
     - 終點為 `origin/develop` 最新 commit（`git rev-parse origin/develop`），不管本機目前分支。
   - **重刷模式**（tag 已存在）：
     - 終點為 tag 指向的 commit。`git merge-base --is-ancestor <終點> origin/develop` 與 `git merge-base --is-ancestor <終點> origin/master` 都不成立（含 commit 不在本機）：停下回報「tag 不在 develop 或 master 上」，不產出（打在 master 上的舊 tag 可接受）。
     - 找不到該 tag 的 Release：告知「Release 還沒建好（CI 可能還在跑），請稍後再叫用 `/release <tag>`」後結束，不等待、不產出。

## 3. 找上一個 tag

範圍從上一個 release tag 之後到本版，與 CI 的 PR 區同一規則。

- **上一個 tag**：步驟 2 列出的遠端 release tag 依步驟 1 規則解析，版號小於本版的最大者。tag 已刪除就不在列表中，自然取更早的 tag。
- **沒有上一個 tag**（本版是第一個 release tag）：從專案的第一個 commit 起算。改版說明不另加說明行。
- **上一個 tag 的 commit**：該 tag 指向的 commit（附註 tag 取 `^{}` 那一行）。該 commit 須在 `origin/develop` 或 `origin/master` 其中之一上（同步驟 2.5 的 ancestor 檢查；打在 master 上的舊 tag 可接受），都不在就停下回報。

## 4. 範圍內的 commit、PR 與 issue

改版說明以範圍內實際做的事為準：內容來源是範圍內的所有 commit；PR 標題、PR 內文與 issue 只當輔助資料（幫助理解與最後標 issue），不能只靠它們。RD 開 PR 時寫的資訊可能很少。

1. commit 範圍（`git log` 預設含 merge 進來的分支上的 commit）：`<上一個 tag 的 commit>..<終點>`；沒有上一個 tag 時為 `<終點>`（從專案一開始）。
2. 列出範圍內所有 commit：`git log --reverse --format='%H%x09%P%x09%s%n%b%x1e' <範圍>`。
3. 依 PR 分組（只為了理解與找 issue，不影響範圍）：
   - `gh pr list --state merged --limit 1000 --json number,title,mergeCommit,baseRefName,headRefName,closingIssuesReferences`；筆數等於上限時加大上限重抓。`mergeCommit` 在範圍內的 PR 為範圍內的 PR。
   - PR 的 commit：`mergeCommit` 有兩個 parent 時為 `git rev-list <mergeCommit>^1..<mergeCommit>^2`，只有一個 parent（squash 或 rebase 合併）時就是 `mergeCommit` 本身。
   - 發版合併 PR（`headRefName` 為 `develop`、`baseRefName` 為 `master`）與同步回 develop 的 PR（`headRefName` 為 `master`、`baseRefName` 為 `develop`）不當成一組，其中的 commit 已屬各別 PR。這類 PR 只在舊歷史中出現；`master` 現在只是備存分支，發版不再經過它。
   - 不屬任何 PR 的 commit（直接推上分支的）各自成一組，一樣要讀。
   - merge commit 只用來分組（其訊息含 PR 編號與分支名），內容看被合併進來的 commit。
4. 弄清楚每個 commit 實際改了什麼：先讀 commit 訊息；訊息不足以判斷（例如只寫「修正」「調整」「WIP」，或看不出影響套件行為還是只影響開發流程）時，看 `git show --stat <commit>`，必要時看該 commit 對應檔案的 diff 內容。PR 標題與內文（`gh pr view <編號> --json title,body`）可輔助理解，但與 commit 實際內容不符時以 commit 為準。
5. 讀相關 issue 時讀標題、內文與全部留言：`gh issue view <編號> --json number,title,state,labels,body,comments`。留言中的決定會推翻內文，一律以最新決定為準（例如文案以最後定稿為準、做法以「結論更新」為準）。

## 5. 撰寫改版說明

讀者是不熟這個專案的同事（業務、PM、測試、客服，以及使用這個套件的其他專案 RD），講這一版改了什麼功能、修了什麼問題，以及開發流程做了哪些調整。範圍內所有實際做的事都要寫成白話句子，不區分收不收錄。依下列順序寫：先把步驟 4 讀到的 commit 歸納成白話句子，再逐句判斷是否加 `[RD] `（見「[RD] 標記」）並排列，最後才替每一句標上相關 issue。

- **一件事一句話、不帶技術細節**：不寫程式、元件、檔名、log、測試數字；使用者相關的句子講使用這個套件的人看到或用到的變化，程式架構維護與開發流程的句子講它帶來的效果或目的（寫法見「使用者相關與問題修正」「程式架構維護與開發流程」）。示範句：「語音合成可指定語言與語速。」
- **一句只講一件事**：不在同一句用分號或「現在……」補充第二件事或新行為；真的是兩件事就拆成兩句，否則只留最主要的一件。
- **不加分類字樣**：句子開頭不加「新功能：」「改善：」「修正：」之類的字樣；唯一的例外是 `[RD] ` 標記（見「[RD] 標記」）。問題修正的句子要自己讀得出是修好了：寫成「X 的問題」的，改寫成「修正 X 的問題」（例「修正安裝套件後找不到語音資料的問題。」）；直接描述修好後行為的句子照寫。
- **使用者相關與問題修正**（不加 `[RD] `）：錯誤處理（修正問題），以及和套件使用者相關的變動：功能、用法、輸出結果，以及效能與穩定度的改善。內部改善寫成使用者感受得到的效果。
- **程式架構維護與開發流程**（加 `[RD] `）：RD 維護程式架構或開發流程的變動，例如重構與行為沒變的程式整理、元件或框架升級、CI 與發佈流程、建置、測試、文件、開發工具、AI／skill 規則，也一樣寫成白話句子。寫成不熟專案的人看得懂的效果或目的，不寫工具名、檔名或流程內部用語，例如「[RD] 發版時自動產生改版說明。」「[RD] 整理套件的程式，功能不變。」元件或框架升級可寫元件名與版號，例如「[RD] 內含的 eSpeak NG 更新到 <版號>。」；程式執行環境的大版本升級也寫。升級帶來使用者感受得到的效果（例如效能變好）時，效果另寫一句，不加 `[RD] `。
- **同一件事合併成一句**：多個 commit（以及它們所屬的多個 PR、多張 issue）處理同一個問題或功能時，只寫一句，一件事只出現一次。程式架構維護與開發流程的句子也一樣：同一套流程或工具為同一個目的做的多次調整合併成一句。合併了哪些 commit 記在「給 RD 的附註」。
- **範圍內才出現又修掉的問題不列**：commit、PR 或 issue 顯示問題是範圍內另一項變更造成的（例如 revert 掉範圍內的另一個 commit，或 issue 寫「#12 改版後發現的退步」），或該問題在上一版不存在，就不另列；它的修正若改變了使用者看到的結果，併入原本那一項描述最終行為（相關 issue 編號列在那一項句尾）。判斷不確定時照列，並在「給 RD 的附註」標出請 RD 確認。
- **[RD] 標記**：句子寫好後，再逐句判斷性質：屬「程式架構維護與開發流程」的，在句子最前面（清單符號 `- ` 之後）加上 `[RD] `（`[RD]` 加一個半形空格），例「- [RD] 發版時自動產生改版說明。」；屬「使用者相關與問題修正」的不加。判斷不了時不加，並在「給 RD 的附註」列出。「本版程式內容與 v… 相同」這類行不加；舊格式的人手寫說明行逐字保留，不判斷 [RD]。`[RD]` 後面固定接半形空格，GitHub 會顯示為字面上的 [RD]，不會當成連結。
- **最後才標 issue（句尾 issue 編號）**：句子寫好後，才找出和這句相關的 issue，在句尾空一格加上 Markdown 連結，顯示文字為短格式「#編號」：`[#編號](https://github.com/<owner>/<repo>/issues/<編號>)`，`<owner>/<repo>` 以 `gh repo view --json nameWithOwner --jq .nameWithOwner` 取得，不寫死。issue 的來源：這句歸納進來的 commit 所屬 PR 連到的 issue（`closingIssuesReferences`）、commit 訊息或分支名裡的 #編號（例 `#7 …`、`issue/7-…`）、明顯是同一件事的 issue（要讀該 issue 確認確實是同一件事才加）。例「- 語音合成可指定語言與語速。 [#7](https://github.com/<owner>/<repo>/issues/7)」。一句有多張 issue 時以空白分隔、依編號由小到大。合併進這一句的 issue（同一件事合併、範圍內出現又修掉而併入的）也列在這句後面。找不到相關 issue 的句子不加連結，在「給 RD 的附註」列出；一律不加 PR 連結。「本版程式內容與 v… 相同」這類行不加。
- **範圍內完全沒有 commit**（例如同一個 commit 重打 tag）：這是唯一沒有句子的情況。下方只寫一行「- 本版程式內容與 v<上一個 tag 的版號> 相同。」（重刷舊格式時，手寫說明行照放在這一行前面）。版號照上一個 tag 依步驟 1 取出的原樣。
- **排列**：一份條列清單，不用區標題。沒有 `[RD] ` 的句子在前，依新增的功能、既有功能的調整與效能、穩定度改善、問題修正的順序排列；有 `[RD] ` 的句子放在最後；舊格式的人手寫說明行不受此限，排在最前面。只排順序，除 `[RD] ` 外不寫出分類字樣，也不另外分區。

格式（Markdown）：

```
- …… [#12](https://github.com/<owner>/<repo>/issues/12)
- …… [#5](https://github.com/<owner>/<repo>/issues/5) [#8](https://github.com/<owner>/<repo>/issues/8)
- 修正……的問題。 [#10](https://github.com/<owner>/<repo>/issues/10)
- [RD] …… [#9](https://github.com/<owner>/<repo>/issues/9)
```

另外整理「給 RD 的附註」（只給使用者看，不寫入 tag 或 Release）：

- 範圍：本版 tag 與終點 commit、模式、上一個 tag（tag 名、版號、commit；沒有時寫「無，從專案一開始」）、commit 範圍與範圍內 commit 數、PR 數。
- 歸納時合併了哪些 commit：每句列出併入的 commit（或所屬 PR）；範圍內出現又修掉而併入的也註明。
- 沒找到 issue 的句子。
- 判斷不了是否加 `[RD] ` 而未加的句子。
- 判斷不確定、請 RD 確認的項目。
- 寫入預覽：建 tag 模式寫明 tag 名與 commit；重刷模式寫明現有內文是新格式或舊格式，舊格式有人手寫說明行時列出這些行放到哪裡、下方 PR 區會依哪種情況重產（generate-notes 參數），或步驟 7 會停下的原因（例如現有內文既沒有分界標記也不是舊格式）。

## 6. 給使用者確認

- 完整列出改版說明與「給 RD 的附註」，請使用者確認或指出要改的地方；有修改就改完再給一次，直到使用者明確確認。
- 建 tag 模式有步驟 2 記下的同名草稿時，確認訊息寫明「會先刪除既有的 <tag> 草稿 Release（共 X 個），再打 tag，CI 會重建 Release」；使用者同意才往下做。
- 使用者未確認前不寫入任何地方。使用者放棄就結束，不寫入。

## 7. 寫入

改版說明寫成暫存檔（UTF-8 無 BOM、LF 換行），內容與使用者確認的版本逐字相同。

### 建 tag 模式

1. 再 fetch 一次（同步驟 2.1）；`origin/develop` 最新 commit 與步驟 2 的終點不同時停下回報（範圍已變，請重新叫用），不打 tag。
2. 有步驟 2 記下的同名草稿時，逐一刪除：`gh api -X DELETE repos/{owner}/{repo}/releases/<id>`；再列一次全部 Release（同步驟 2.4），確認該 tag 名的 Release 已不存在。刪除失敗或仍存在就停下回報，不打 tag。
3. `git tag -a <tag> <終點 commit> --cleanup=verbatim -F <暫存檔>`。一律加 `--cleanup=verbatim`：預設的 strip 會刪掉 `#` 開頭的行（Markdown 標題、`#12` 開頭的行）。
4. 以 `git cat-file -p <tag>` 確認 tag 說明與暫存檔相同；不同就停下回報，不 push。
5. `git push origin refs/tags/<tag>`。失敗時停下回報，本機 tag 保留不刪。
6. 告知使用者：CI 會依 tag 建置並推送 NuGet，成功後建立 Release，內文上方是這份改版說明、下方是自動 PR 區（格式見開頭「CI 產出的 Release 內文格式」）。

### 重刷模式

1. 重新列出全部 Release（同步驟 2.4），依步驟 2.4「找該 tag 的 Release」取該 tag 的 Release 與其 `id`、目前內文。
2. 辨識目前內文的格式，依序判斷，符合一種就不再往下看：
   1. 有一行恰為 `<!-- auto-pr-list -->`：新格式。
   2. 有一行恰為 `## What's Changed`，或有 `**Full Changelog**: ` 開頭的行：舊格式（GitHub 自動產生的內文）。
   3. 都不是：停下回報，不寫入、不猜，請使用者決定如何處理。

   新格式、舊格式都整份換掉，不保留原文，例外只有舊格式中人手寫的說明行（`## What's Changed`、`## New Contributors` 兩段的標題與 `* ` 開頭行、`**Full Changelog**: …` 行與空白行以外的行）：當成一般句子放進改版說明的清單，逐字保留，不加 `[RD] `、不加 issue 連結，排在最前面，步驟 6 給使用者確認時標出這些句子。
3. 依開頭「CI 產出的 Release 內文格式」與步驟 3 的上一個 tag 重產 PR 區：以 `gh api -X POST 'repos/{owner}/{repo}/releases/generate-notes' -f tag_name=<tag> [-f previous_tag_name=<上一個 tag>] --jq .body` 取清單（只產生不寫入），只留 `## What's Changed` 段的 PR 行並依上述格式改寫，去頭尾空白後收進 `<details>`；`<summary>` 文字和 CI 逐字一致。
4. 新內文 = 改版說明 + 一個空行 + PR 區（以分界標記開頭）+ 結尾一個換行。
5. 以 `tag_name` 找到時：`gh release edit <tag> --notes-file <新內文檔>`，只帶 `--notes-file`；以名稱找到的草稿：`gh api -X PATCH repos/{owner}/{repo}/releases/<id> -F body=@<新內文檔>`，只帶 `body`。兩者都不改標題、草稿與 pre-release 狀態。tag 本身的說明不改。
6. 重新列出 Release（以名稱找到的草稿用 `gh api repos/{owner}/{repo}/releases/<id>` 讀），確認內文與新內文檔相同；不同就回報差異。

## 完成時回報使用者

- 版號、模式、tag 名與終點 commit。
- 上一個 tag（沒有時寫明從專案一開始）。
- 寫入結果：已打 tag 並 push（tag 名、commit），或已更新 Release 內文（Release 網址）；未寫入時寫明停在哪一步與原因。
- 待使用者處理的事項（例如沒找到 issue 的句子、需確認的項目）。
