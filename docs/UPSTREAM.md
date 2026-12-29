# 上游維護

## Remote

- Fork：`origin` → `https://github.com/SanHsien/public-apis.git`
- 原作者：`upstream` → `https://github.com/public-apis/public-apis.git`
- Fork 維護主線：`origin/main`
- 上游唯讀追蹤分支：`upstream/master`；fetch／PR／issue 查詢不代表回貢授權，禁止對上游 push／建立 PR／release。

## 檢查新提交

```powershell
git fetch upstream master
python tools\check_upstream_updates.py --strict
```

工具以 `tools/upstream_baseline.json` 的 `reviewed_through` 為起點，列出所有未審查提交。
有新提交或檢查失敗時，`--strict` 回傳非零；排程 workflow 也會因此明確失敗。

## 審查清冊

每次只做一次批次審查：

1. 讀 commit 主旨與變更檔案。
2. 判斷是否與 Windows gate、fork 文件或測試衝突。
3. 可直接同步的提交用 merge；只需要部分修正時 cherry-pick 或最小重做。
4. 在 `docs/DECISIONS.md` 記錄採用／延期／拒絕理由，並在本檔同步三軸審查水位。
5. 將候選 baseline 更新到已審查的完整 SHA 與 PR／issue 編號。
6. 所有產品、文件與 baseline 編輯完成後，跑 focused tests 與 `pwsh -NoProfile -File tools\dev_check.ps1` 完整 gate。
7. 跑真實 `python tools\check_upstream_updates.py --strict`，確認三軸均無未審項。
8. gate 與 strict 均成功，且完整工作樹輸入未再修改後，才發布到 `SanHsien/public-apis`。

Baseline 代表「已審查」，不代表「全部已合併」。

`README.md` 新條目直接同步，不必翻譯。同步時保留檔案最上方的「Maintained fork」說明（見 `FORK.md`）。若上游改了 `scripts/validate/` 或 GitHub Actions，才需要核對本 fork 的 Windows gate 是否仍能跑。

## 2026-12-26：審至 `3a41692`

- commit：`48c3fcf..3a41692`，只動 `README.md`（+31/-0，目錄新增）。三方套用；新增行掃過隱藏字元、腳本連結與提示詞注入字樣，無命中。
- PR：`#10928..#10947`，已合併的隨 commit 抵達；開啟的目錄投稿不收。#10935（91 個自動產生的研究檔）與 #10940 未合併，不收。
- issue：#10944 是垃圾內容。

水位已寫入 `tools/upstream_baseline.json`：commit `3a41692979ac7ae6ea283265f237d3e13df79bff`、PR #10947、issue #10944。

## 2026-11-09：審至 `8870667`

- commit：`2676ca4..8870667` 共 195 筆，只動 `README.md`（+97/-0，策展結果）；套用上游增量並保留「Maintained fork」說明，與 `upstream/master` 只差該 4 行。
- PR：`#8740..#8884` 共 137 筆；116 筆單行目錄投稿、13 筆其他 README 異動、#8748（整檔 CRLF）、2 筆關閉的 README 修改、4 筆關閉的純 docstring 均不收；每筆都取目前 head 並掃過隱藏內容。採用 #8859（`format.py` 最後一個類別未檢查最少條目數），逐字移植上游 diff（含其測試）。
- issue：`#8792..#8885` 共 4 筆（2 筆空內文、1 筆垃圾連結、1 筆詢問上游兩個重複 PR）不收。

水位已寫入 `tools/upstream_baseline.json`：commit `88706670ac0ffaad7bf3c6307747e2515f638bed`、PR #8884、issue #8885。

## 2026-11-04：PR 審至 `#8739`

- Upstream check 紅燈原因：PR 軸 58 筆未審項（`#8681..#8739`），不是 workflow 壞掉；commit 與 issue 軸無新增。
- 採用 #8736（`links.py` 超時分類，ReadTimeout／ConnectTimeout 改報 `ERR:TMO`），同設計重做並加測試；其餘 52 筆目錄投稿、1 筆已關閉、#8732 docstring、#8683（fork 已有 #7930）、#8735／#8737（上游 guard 下的 workflow／腳本）均不收，理由見 DECISIONS。

水位：commit 不變（`2676ca49d557ef14a0f478311506dae947639028`）、PR #8739、issue #8666。

## 2026-11-02：審至 `2676ca4`

- commit：`9fb5cd0..2676ca4` 共 163 筆，只動 `README.md`（+80/-14，策展結果）；README 整檔同步，與 `upstream/master` 零差異。
- PR：`#8509..#8680` 共 150 筆，134 筆 README 新增條目（OPEN）、6 筆已合併隨 commit 抵達、#8611 關閉未合併、#8563／#8679 條目修改、#8588 投稿（且會誤刪四筆既有條目）、#8671 要移除 publicapis.lol 導覽段（未合併）、5 筆純 docstring（`format.py`）均不另收；每筆都取目前 head 並掃過隱藏內容，無命中。
- issue：`#8561..#8666` 共 5 筆（2 筆要求上游改寫歷史、1 筆 publicapis.lol 連結 402（實測已恢復 200）、2 筆空內文）不收。

水位已寫入 `tools/upstream_baseline.json`：commit `2676ca49d557ef14a0f478311506dae947639028`、PR #8680、issue #8666。

## 2026-10-28：審至 `9fb5cd0`

- commit：`82e763e..9fb5cd0` 共 2 筆（`f088d146` 與 merge `9fb5cd0b`，上游 PR #8475），只動 `README.md` +13（publicapis.lol 網站導覽段）；README 整檔同步（見 DECISIONS 的保留意見）。
- PR：`#8438..#8508` 共 62 筆，57 筆 README 單行目錄投稿（OPEN）、#8475 已合併隨 commit 抵達、#8483 關閉未合併的重複投稿、#8492 README 錯字（上游職責）、#8456／#8507 純 docstring，均不另收；每筆都取目前 head 並掃過隱藏內容，無命中。
- issue：`#8473..#8498` 共 7 筆（6 筆相同內文的 L402 投稿重複、1 筆站點收錄自薦）不收。

水位已寫入 `tools/upstream_baseline.json`：commit `9fb5cd0bcdce23cf09de555c6c2dc143998c53d3`、PR #8508、issue #8498。

## 2026-10-26：PR 審至 #8436、issue 審至 #8433

- commit：`82e763ed` 之後無新提交，水位不變。
- PR：`#8395..#8436` 共 32 筆（全 OPEN），30 筆為 README 單行目錄投稿、#8398（410 錯誤標籤改名，非缺陷）與 #8428（純 docstring）均不收；每筆都取目前 head 並掃過隱藏內容，無命中（見 DECISIONS）。
- issue：`#8416`（要求新增 Git MCP 條目）與 `#8433`（第三方 API 連線詢問）不收。

水位已寫入 `tools/upstream_baseline.json`：commit `82e763edc4919e2cb13ce8c8c57a33bc73ff4caf`、PR #8436、issue #8433。

## 2026-10-25：審至 `82e763e`

- commit：`874e587..82e763e` 共 405 筆，只動 `README.md` 與 `scripts/requirements.txt`；README 整檔同步，requirements 放寬不採（見 DECISIONS）。
- PR：`#7897..#8394` 共 443 筆，採用 #7930（空描述不再讓 `format.py` 拋 `IndexError`），其餘為目錄投稿或無行為變更而不收。
- issue：`#7767..#8275` 共 13 筆，無涉驗證腳本。

水位已寫入 `tools/upstream_baseline.json`：commit `82e763edc4919e2cb13ce8c8c57a33bc73ff4caf`、PR #8394、issue #8275。

## 2026-10-10：審至 `874e587`，補正最終 baseline／文件驗證

- commit：`8939d468..874e587` 共 198 筆（192 catalog、5 merge、1 duplicate-links validator fix）。
  README 精確同步上游 tip；保留本 fork 的新版依賴、CI、Host-header 與 formatter 修正。
- PR：初輪 #7621 以上 253 筆，adopt 70／defer 170／reject 13，具體判定見 [`DECISIONS.md`](DECISIONS.md)。
  發布後新增 #7894 Allscreenshots／#7895 Pumperly，精準 metadata／完整 diff 均只有 README 新增 1 行且 OPEN；
  兩筆 defer 至上游接受，沒有在 fork 搶先收錄。
  最後 strict 又攔下新增的 #7896 MangaDex docs 連結修正（README 1 行替換、OPEN），亦 defer 至上游接受。
  PR 審查水位由 #7893 推至 #7896。
- issue：#7622 以上 4 筆，defer 1／reject 3；水位維持 #7766。

commit 水位為 `874e5879d20843f7c2a5822cef4c0752127b3775`。
`test_baseline_matches_decisions_record` 會檢查 baseline 與本檔的一致性；
baseline 改動會影響 gate，不能沿用更新水位前的 gate 成功證據。
本輪先重現已發布 HEAD `975364bf` 的 focused failure，再完成全部文件／baseline 編輯，
最後對同一候選完整跑 Windows gate 與 strict；遠端 CI 需發布後另驗。

## 2026-08-31：審至 `9dfcbca`

- commit：`988c57be..9dfcbca` 共 20 筆，全部只改 `README.md`，新增 10 個 API 條目；依 README 單一真相源政策逐行同步。
- PR：`#7136..#7172` 共 36 筆，逐筆 `files` 都只有 `README.md`；#7149／#7150 已隨上述提交同步，其餘不搶先收錄。
- issue：沒有高於既有 #7113 的項目。

水位已寫入 `tools/upstream_baseline.json`：commit `9dfcbcaab75aecf1f7081e98dd968800fb5bd912`、PR #7172、issue #7113。

## 2026-09-30：審至 `8939d468`

- commit：`9dfcbca..8939d468` 共 544 筆，只動 `README.md`（278 次）與 `CONTRIBUTING.md`（1 次，MCP Servers 條目格式）；兩邊歷史無共同祖先，依單一真相源政策整檔同步兩個檔案。
- PR：`#7173..#7621` 共 413 筆（216 merged／173 open／24 closed），依判準五視為投稿佇列，已合併者隨 commit 抵達，其餘不收；驗證腳本 PR 不適用。
- issue：`#7114..#7622`，死連結回報屬策展、為上游職責。逐項判定見 [`DECISIONS.md`](DECISIONS.md) 同日條目。

水位已寫入 `tools/upstream_baseline.json`：commit `8939d468fa4580039c4e22cc4998eb3fef8130d1`、PR #7621、issue #7622。

## 2026-08-22：fork 起點

本 fork 自上游 `master` `c045a2eb505f0f8b7992bb4af53cc020f25003fd`
（`Merge pull request #6962 from ddevetak/add-football-charts`）建立。此 SHA 設為第一個 `reviewed_through`。
之後的上游 commit 才需要進入審查清冊。

## 2026-08-22：上游 PR、issue、分支盤點（含實際引用）

上游當時 **100 個 open PR、31 個 open issue、3 個分支**。分流方式如下，之後只看編號更大的。

### PR：97/100 只動 README.md，不逐筆看

用 `gh pr list --json files` 分群的結果：**97 個 open PR 只動 `README.md`**，也就是新增／修正
API 目錄條目。那份目錄的內容屬上游，合併後會隨 commit 進本 fork，逐筆審等於幫上游做審稿。

**真正要看的是動到 `scripts/` 的那幾個**——本 fork 的 CI 會跑那些驗證腳本。本次只有兩個：

| 上游 PR | 結論 | 本 fork 的 commit |
| --- | --- | --- |
| [#6955](https://github.com/public-apis/public-apis/pull/6955) `scripts/validate/format.py` 改用 raw string，並把 anchor 包進 `re.escape` | **已引用。** | 見下方理由 |
| [#6914](https://github.com/public-apis/public-apis/pull/6914) 同樣的 raw string 修正，另含 `links.py` | 不引用（與 #6955 重複；#6955 多了 `re.escape` 更嚴）。本 fork 的 `links.py` 實測無無效跳脫序列。 |

**引用理由（本 fork 真的中招）**：本 fork 的 `scripts/validate/format.py` 有
`re.compile(anchor + '\s(.+)')` 這類寫法，`'\s'`、`'\['` 不是合法的 Python 跳脫序列。
用 `python -W error::SyntaxWarning` 編譯會直接失敗——Python 3.12 起每次執行都警告，未來版本
會變成 SyntaxError，而本 fork 的 CI 跑在 3.14。修正後行為逐字相同：對 `README.md` 執行
驗證器，修改前後輸出完全一致（都只剩既有的 L2143 表格分隔列三行）。

### Issue：不追

31 個 open issue 多為「Apis」「ioio」「program」這類無內容或提案性質的條目，屬上游的收件匣。
唯一與品質有關的 [#6918](https://github.com/public-apis/public-apis/issues/6918)（Health 分類
的 covid-19 條目多半已失效）是目錄內容問題，屬上游維護範圍——本 fork 不幫上游審稿。

### 水位

- PR：已看到 **#6986**；issue：已看到 **#6986**（GitHub 共用編號序）。
- 記在 `tools/upstream_baseline.json`。下次只看更大的編號，並且**只挑動到 `scripts/` 或
  `.github/` 的**——那是唯一會影響本 fork 閘門的範圍。

### 分支：2 個不是 PR head，都不引用

| 分支 | 狀態 | 結論 |
| --- | --- | --- |
| `dependabot/pip/scripts/certifi-2022.12.7`（ahead 1、behind 631） | 2022 年的安全更新分支 | 不引用。它動的是上游 `scripts/requirements.txt` 的 2021 年 pin。（2026-08-22 當時本 fork 不維護那份；**2026-10-10 起改由本 fork 維護**，Dependabot 與 Dependency freshness 都涵蓋它，見 `.github/dependabot.yml` 的註解與 `docs/DECISIONS.md` 2026-11-21 條。certifi 已在本 fork 升到現行版，這個分支仍不需要。） |
| `copilot/search-businesses-using-apis`（ahead 1、behind 621） | 比對結果沒有變更檔案 | 不引用，沒有內容。 |

## 2026-08-23：`--state all` 補查，並修好一支「對未改動的 README 報 557 個錯」的檢查器

### 查法先修

上一輪查 PR／issue 用 `--state open`。那看不到未合併就關閉的項目——而那正是「上游拒收、但可能
對本 fork 有價值」的一類。本輪起一律 `--state all`。重查水位（`#6986`）之後：**36 個 PR、
0 個 issue**。

36 筆裡 33 筆是 `Add <某某> API` 的目錄投稿（社群往上游加條目）。本 fork 的定位是「保留社群目錄，
以上游為準」，這些條目會隨上游合併後的 commit 進來，不需要逐筆處理。剩下三筆逐條看過：

| PR | 結果 |
| --- | --- |
| [#7002](https://github.com/public-apis/public-apis/pull/7002) `fix: 修審查可修項 R-06～R-10`（已關閉） | **不是上游的變更**：author 是 `SanHsien`，改的全是本 fork 自己的維護檔（`FORK.md`、`tools/dev_check.ps1`、`.github/workflows/upstream-check.yml`⋯）——本 fork 端誤開到上游後關閉的那一個。判準見 `AGENTS.md`。 |
| [#7011](https://github.com/public-apis/public-apis/pull/7011) `Fix README format violations and remove two duplicate entries` | **不引用（內容屬上游）**：它改的是 README 的 47 處條目內容。本 fork 的 README 逐週跟上游同步，在本地改條目等於每次同步都製造衝突，而且那些違規是上游目錄的內容問題。**觸發條件**：上游合併後隨 commit 進來。 |
| [#7010](https://github.com/public-apis/public-apis/pull/7010) `Fix false positives in format and link validators` | **引用**，見下。 |

### 已引用：PR #7010

**實查證據（本機實跑，不是照抄 PR 說法）**：

```
python scripts/validate/format.py README.md   →  557 行錯誤, exit 1
```

對一份**沒有任何人改過**的 README。兩個原因：

1. 略過分隔列的判斷寫的是 `line.startswith('|---')`，但 README 裡每一張表的分隔列都是
   `|:---|`。45 條分隔列因此全部被當成 API 條目驗，每條產出五個欄位錯誤。
2. 掃描範圍是整份檔案，所以贊助商三欄表與 `## Index` 之上的宣傳段落也被拿去對五欄條目規則驗。

一支對未改動檔案報 557 個錯的檢查器不能用來 gate 任何東西——唯一的用法是忽略它。而
`.github/workflows/test_of_push_and_pull.yml` 正是在 PR 上跑它。

**修法**（照上游）：`is_table_row()` 用 `^\|[\s:|-]+$` 認分隔列，`get_api_list_bounds()` 把掃描
限制在 `## Index`～`## License` 之間。另一半是 `links.py` 手動釘 `host` header——`requests` 每一跳
都會自己推導 Host，把原始 host 釘到跨網域轉址的目標上，對方會回 421 或一路轉到
`TooManyRedirects`，於是**正常的連結被報成壞掉**。

**結果**：557 → **47**，而這 47 條是**真的**（描述超長、大小寫、`|` 分段空白、非字母序），正是
上游 #7011 要修的那批內容。檢查器現在回報的是真的問題。

**驗證**：上游自己的 `scripts/tests` 31 passed / 88 subtests；本 fork 的 `tests/` 22 passed，
其中 `tests/test_validator_false_positives.py` 5 條把兩類誤報釘住（含對真實 README 斷言不再有
`:---` 類錯誤）。

### 分支

上游 2 條帶獨佔 commit 的分支：`copilot/search-businesses-using-apis`（behind 621，2025-11）與
`dependabot/pip/scripts/certifi-2022.12.7`（behind 631，2022-12）。兩條都是多年前的殘留線，
內容早已被 `master` 取代或無關（後者是 2022 年的 certifi 升版）。**不引用**。

### 水位

- commit：`c045a2e`（`c045a2e..upstream/master` 為 0）
- PR：**#7023**、issue：**#6986**（`--state all` 查過，沒有更大編號的 issue）


## 2026-08-30：README 同步，三個面向同時推進

- commit：`988c57be4616cc9507fd3e8c34adedba5387f079`（`upstream/master` tip；`c045a2e` 之後 24 筆，
  **全部只改 `README.md`**）
- PR：**#7135**、issue：**#7113**（皆 `--state all` 查過）

24 個 commit 沒有一筆碰到 `README.md` 以外的檔案，所以依 `FORK.md`「README 不改寫、以上游為
單一真相源」整檔取上游版本——同步前本 fork 與上游只差 11 行刪除、0 行新增，沒有 overlay 會被蓋掉。

96 個 PR 裡 93 筆是目錄投稿（OPEN 的還沒被上游接受、CLOSED 的是上游拒收，兩者都不該由 fork 自行
收），3 筆是上游的 `test block check` 噪音。6 個 issue 只有 `#7089`（89 條死連結）有內容，
但修它屬策展、依 `FORK.md` 是上游職責。

**同步引入一個上游自己的格式缺陷**：`format.py` findings 47 → 48，多的是
`Science & Math` 區段 `NASA InSight` 排在 `NASA ADS` 之前。本 fork 不自行修正（改了下次同步會
衝突，且本 fork 的 gate 不跑 `format.py`）。逐項理由見 [`DECISIONS.md`](DECISIONS.md) 同日條目。

## 2026-12-25：commit `8870667` → `48c3fcf`、PR #10927、issue #10838

只同步 `README.md` 的目錄內容。理由見 [`DECISIONS.md`](DECISIONS.md) 同日條目。

## 2026-12-30：審至 `549fabe`

- commit：`3a41692..549fabe`，94 筆只動 `README.md`（+47/-1），三方套用。
- PR：**#11210**、issue：**#11125**。理由見 [`DECISIONS.md`](DECISIONS.md) 同日段落。
