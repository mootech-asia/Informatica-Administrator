# Informatica-Administrator — Codex／Claude 交接

**2026-12-24｜開新任務先讀共用技能庫**　使用者指示所有 repo 改讀獨立的 [skill-library](https://github.com/littlebow11549/skill-library)，新筆記與技能也歸檔到那裡。已改 `CLAUDE.md`、`AGENTS.md`、`MODULAR_WORKFLOW.md`（技能前查與第 7 節）、`docs/DEPARTMENTS.md`。總監指派 ①設計系統，本對話代辦，工作分支 `claude/brave-hamilton-4bqlpj`。只改文件，已核對連結，未跑畫面測試。待辦：併入預設分支後新對話才會讀到；獨立 QA 與使用者認可。

**2026-12-14｜派工鐵則**　先讀[固定派工順序與工單](MODULAR_WORKFLOW.md)。總監依第 7 節分派，新增工作歸既有部門，逐項回報百分比與證據。僅更新流程文件，未改產品程式或素材。

## 2026-12-14｜跨 repo 模組分工開工規則

- 下一個接手對話先讀 [AGENTS.md 的跨 repo 鐵則](AGENTS.md#跨-repo-開發鐵則中央模組分工與交接2026-12-14)。中央拆單並認領路徑；代表樣先驗，新設計先在原對話預覽，再量產、獨立複核和交接。
- 規則提交：`26a19b26901d`。已從預設分支回讀確認同版規則；只更新開工與交接文件，不改程式、玩法、素材或發布設定。下一件工作先寫模組工單。

更新日期：2026-11-20（Asia/Taipei）。適用本 repo 與同組專案協作；專案規則以 CLAUDE.md、AGENTS.md 與使用者最新指示為準。

## 開始前必讀

1. 先讀根目錄 `AGENTS.md`、`CLAUDE.md`，再讀本文件；素材工作另讀 [統一素材標準](docs/ASSET_STANDARD.md)、[用途清單](docs/ASSETS.md) 與根目錄 `ASSET_MANIFEST.json`。
2. 執行 `git status --short`、`git branch --show-current`、`git log -5 --oneline` 並核對遠端。先檢視未提交差異，不能把其他人的修改當成廢檔。
3. 依任務閱讀實際程式和相關子目錄規則；此交接是狀態快照，不取代 Git、設定或使用者的新指示。

## 跨 repo 導覽

| Repo | 用途 | 目前預設工作分支（2026-11-20 快照） | 交接文件 |
|---|---|---|---|
| cms_system | 多版本 CMS 預覽與四款活動 | `main` | [接手說明](https://github.com/mootech-asia/cms_system/blob/main/HANDOFF.md) |
| mootech_website | MOOTECH 官網 A～E、中英文及品牌來源 | `claude/inspiring-hypatia-rpjq0j` | [接手說明](https://github.com/mootech-asia/mootech_website/blob/claude/inspiring-hypatia-rpjq0j/HANDOFF.md) |
| bo_system | 第三方支付後台介面原型 | `claude/web-deployment-url-yvya4o` | [接手說明](https://github.com/mootech-asia/bo_system/blob/claude/web-deployment-url-yvya4o/HANDOFF.md) |
| Informatica-Administrator | Node 監控入口與設計交付頁 | `main` | [接手說明](https://github.com/mootech-asia/Informatica-Administrator/blob/main/HANDOFF.md) |

接手時重新查 `gh repo view mootech-asia/<repo> --json defaultBranchRef`；不可假設四個 repo 都以 main 作為預設分支或有相同部署設定。

## Codex／Claude 協作規則

- 使用者的新指示優先；依 repo 的現有授權工作，不把另一個 repo 的發布授權或技術選型直接套過來。
- 同一 repo 同時作業時，各用獨立 worktree／工作分支並約定負責檔案；若共用 main，必須串行提交。不得同時改同一份 manifest、共用引擎或 lockfile。
- 開工先說明本次範圍；提交前重新查看遠端與本機差異，只提交本次工作。遠端前進時先整合並重驗相關項目，不強制推送、不改寫別人的已發布提交。
- 不使用 reset／clean 或刪檔清空他人的工作；遇到不明修改先保留，透過 Git 差異判斷來源。未經使用者明確要求，不另派 subagent。
- 不修改 GitHub 環境保護、部署允許分支或審核條件來繞過發布失敗；記錄阻塞與原始錯誤。
- 不提交密碼、token、實際使用者資料或產生的資料庫。技術註解只記必要限制，工作歷程寫交接紀錄或 commit。

## 共用素材維護

- 正式素材按 images／music／sounds／effects／3d 分類；有實檔時才加 videos、fonts。新檔採專案或活動前綴＋分類編號，原稿與正式檔分離。
- `pathPolicy: contract` 是已登錄的公開／動態／品牌相容路徑，並不表示那些檔案已改成新檔名；先追引用再決定是否搬移，不複製一份圖只為了湊命名。
- manifest 是登錄來源，`docs/ASSETS.md` 是產生的清單。改素材時先驗尺寸、透明、動畫、UV／音量，再更新指紋及規格；`catalog` 不會替你自動驗收新圖或補算交付指紋。
- 同玩法換圖必須維持畫布、錨點、比例、UV、動畫時間；色票另調 CSS。更改骨架、輪廓或玩法需要工程配合。
- 四個 repo 的 `docs/ASSET_STANDARD.md`、`tools/assets.py`、`.github/workflows/asset-standard.yml` 目前內容一致。若改共用標準或 checker，需同步四份並在各 repo 驗證；單一專案細節留在自己的交接文件。

```bash
python3 tools/assets.py check
# 只有登錄資料變更時才重新產生清單：
python3 tools/assets.py catalog
# 新功能需要製作清單時：
python3 tools/assets.py brief --name feature_name
```

## 每次工作結束的交接要求

每次工作結束都更新本 repo `HANDOFF.md` 的「工作紀錄／下一步」，並同步必要的 README／入口連結；跨 repo 修改則更新各受影響 repo。記錄能由 Git、CI 或實際操作證實的事，不以聊天記憶當證據。

- 寫明做了什麼、改動檔案／功能、程式基準提交、目前分支、測試指令與結果、部署 run／失敗原因。
- 區分已完成、進行中、阻塞、未驗證與下一個可執行步驟；CI 素材檢查通過不等於業務、視覺或實機已驗收。
- 文件不放容器專屬暫存路徑或秘密。只有文件／規則變更時檢查差異與連結，不因此跑全站建置或瀏覽器；runtime 素材改動才按影響範圍做畫面及功能回歸。

交接紀錄格式：

```text
日期／負責者：
任務與狀態：已完成／進行中／阻塞
工作分支／程式提交：
修改範圍：
驗證指令與結果／CI 證據：
發布狀態／阻塞原因：
未驗證與下一步：
```

## 本 repo 結構與修改範圍

- `server.js`：Node 18+ 監控入口，無其他 npm 相依套件；包含登入、Session、帳號／項目管理及後端授權過濾。
- `public/`：實際應用前端；`public/login-bg.js` 是 Canvas 登入背景，不存在遺漏的背景圖片／模型。
- `docs/design/index.html`、`prototype.html`：設計規格與可操作原型，不等於正式 API。`docs/design/assets/images/` 是 13 張已編號設計截圖。
- `data/` 為執行時資料，屬 gitignore；保留資料與角色權限，不把真實帳密、Session 或 db.json 加進交接文件。

## 本機與相關驗證

```bash
# 先以環境變數設定管理員密碼，資料目錄使用可保留的位置：
npm start
# 另開 terminal；只看設計交付包時可啟動靜態 server：
python3 -m http.server 8000
python3 tools/assets.py check
```

ADMIN_PASSWORD／DATA_DIR／PORT 等設定見 README；不要把實際密碼寫進指令範例或提交紀錄。改 server.js／public 時測登入、未登入、管理員、一般使用者與未授權項目；只改設計截圖時測設計頁路徑，不因此操作正式資料庫。

## 發布阻塞與下一步

- 預設分支是 main，素材 CI 已通過；Pages 只發布 docs/design，不會部署 Node 伺服器。
- 2026-11-20 的 run 44700784544 被 GitHub github-pages 環境保護拒絕：`Branch "main" is not allowed to deploy to github-pages due to environment protection rules.`
- 當時環境只允許 claude/new-session-j8bred；整理提交已在 main，但那次新的設計截圖路徑未經 Pages 發布。不要把這件事當成缺圖程式錯誤，也不要擅自放寬環境保護或強推允許分支。
- 接手時先重新讀 GitHub 設定及 run 狀態，再與使用者確認要採用的正式部署分支／審核流程；在這個決定前可以繼續做已授權的程式與文件工作。
- PHIDC、PH Office、PH Studio、SL Office 的實際監控子項目／網址仍以 README 待補事項與管理介面資料為準，不在文件編造已串接內容。

## 工作紀錄／下一步

**2026-12-14｜部門技能前查**　先讀[共同工單與技能檢查](MODULAR_WORKFLOW.md#skill-check)，再按第 7 節選用本案指引。中央統籌、文件維護與品質複核依序處理。此次只整理開工入口和分工文件，依現有規格核對差異、連結、技能對應及工單欄位，未變更程式、素材或發布設定，未做產品實機驗收。下一張工單從技能前查開始。基準 `main@26c624dc4f`，本次文件提交見本檔 Git 紀錄。

- 2026-12-14／Claude：新增 `docs/DEPARTMENTS.md` 部門分工制度（中央核心＋①設計系統②版面頁面③互動動效④美術⑤內容多語⑥品質驗收），CLAUDE.md、AGENTS.md 加入必守說明；四個 repo 同步。純規則文件，未改 runtime。

- 2026-11-20：素材整理基準 [commit 41fcb55](https://github.com/mootech-asia/Informatica-Administrator/commit/41fcb55ebc80151beb4e6f8116aa89345d0e906d)；分支 `main`。這是程式／素材基準，不是本文件未來的最新版本號。
- 本 repo 層級登錄 13 項素材；[素材 CI](https://github.com/mootech-asia/Informatica-Administrator/actions/runs/44700784436) 已通過。
- 已完成：跨 repo 標準、用途清單、缺檔／編號／指紋檢查與協作入口。現有 contract 路徑仍保留，沒有宣稱所有舊檔都已改名。
- 本次交接補齊：本文件、Claude 閱讀入口及每次完工更新交接的規則；本次僅修改文件，不改 runtime 或部署保護設定。
- 阻塞：Pages 部署分支保護；未驗證正式 Node 環境與實際監控服務連線。下一步先確認發布分支／授權與待補的監控項目。
