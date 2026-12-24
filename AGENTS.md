# Repository instructions

**每次接單先讀**　[共用分工、技能前查與本案對照](MODULAR_WORKFLOW.md#skill-check) · [最新交接](HANDOFF.md)。進入部門先查技能並記錄選用決定，再製作或複核。小修和返工同樣適用。

**開新任務第一步：先讀共用技能庫（2026-12-24 使用者指示）**　技能與學習筆記集中在 [skill-library](https://github.com/littlebow11549/skill-library)。每個新任務動手前，先讀它的[守則](https://github.com/littlebow11549/skill-library/blob/main/README.md)與[本專案查表](https://github.com/littlebow11549/skill-library/blob/main/projects/informatica-administrator.md)，選出這次要調用的技能。新設計（頁面、元件、活動、換主題、改版、動效、美術）填「設計調用紀錄」，寫明採用、不用的原因與驗證方式，沒有紀錄不得開始製作，總監與 ⑥收件時退回；其他任務寫一行查詢結果。新學到的方法、筆記與技能，同一輪歸檔到技能庫，不留在本 repo。本機沒有時執行 `git clone --depth 1 https://github.com/littlebow11549/skill-library ../skill-library`，已有就先 `git -C ../skill-library pull --ff-only`；讀不到就在紀錄寫明。技能庫不改變本 repo 的規則、鎖定規格與發布授權。

**派工鐵則（2026-12-14）**　中央核心 → 總監 → 既有主責部門 → 部門內工作分支 → 承辦代理。新增需求與臨時代理一律歸入既有部門。依 [共同工單](MODULAR_WORKFLOW.md#skill-check) 記錄總監指派、部門、工作分支及承辦，缺項退回。交件須經部門自檢、總監審核、獨立 QA、中央驗收。每次向使用者回報，逐項列出任務名稱、十格進度條、百分比、已完成數／總數與目前工作或卡點。未通過全項驗收不得報 100%。舊文件派工順序與此牴觸時，以本條為準。

Read and follow `docs/ASSET_STANDARD.md` before adding, moving, replacing, or removing any art/media. Use `ASSET_MANIFEST.json` and `docs/ASSETS.md` for IDs, purposes and specifications; run `python3 tools/assets.py check`. Respect recorded public/runtime path contracts and existing deployment roots; do not create fake assets or empty media directories.

Before starting work, read `HANDOFF.md` for project status, branch/deployment contracts, and Codex/Claude collaboration. Update its work log, validation evidence, blockers, and next steps at the end of each task.

## 跨 repo 開發鐵則：中央、模組分工與交接（2026-12-14）

本規則適用開發、改版、修正、轉盤／活動與所有美術。每次由中央製作人讀本 repo 的最新交接、需求、現行畫面與鎖定規格，核對 Git 範圍、既有負責人及共用檔，依使用者原話拆成可獨立驗收的模組。每張工單至少寫明：需求與基準、輸入、負責部門／負責人、允許修改的路徑、依賴、交付物、驗收條件及狀態。已定案不重問、不重工，也不跨線覆蓋。

- **分工：** 沿用本 repo 已有的部門；未定義時，預設中央統籌六個責任部門：①設計系統（規格、token、共用元件）②版面與工程（結構、響應式與整合）③互動動效（流程、狀態、動態、效能）④美術（收件、視覺、3D、角色／特效及可編輯原稿）⑤內容多語（文案、字標、語系）⑥品質驗收（獨立重驗與證據）。中央處理跨部門依賴、總驗收、依授權發布和交接；總監負責分派、協調與審核，不替代使用者驗收。部門是責任角色，不自動另開對話、派代理或支出。小修可縮成一張工單並只啟用相關部門，但保留驗收。
- **製作順序：** 讀鐵則／交接並鎖基準 → 中央拆單交總監 → 總監派既有部門認領 → 先做一段可看、可操作的代表樣 → 總監審方向，在原對話直接附預覽 → 再依需求分批製作 → 部門自檢 → 總監審核 → QA 獨立複核 → 中央整合、使用者驗收及依授權發布。沒有視覺變更的修正可跳過美術定調，但要重驗實際受影響的流程。未驗收的新設計不設為正式預設。
- **換主題：** 先取出現有美術對照文件，附原版和候選，同尺寸、同語系及同狀態比較；動態用原速短片。不把舊活動尺寸套進新活動；不順手改玩法、機率、扣次、發獎或既定配置。開工前、輸出後、套回入口後分別核對用途、格式、尺寸、透明、錨點及時長（如適用）。
- **交接：** 一個功能維護一份既有交接或需求單，從本 repo 的 `HANDOFF.md` 或 `docs/HANDOFF.md` 找得到；記錄實際改動、提交、驗收證據、未驗證項、發布狀態與下一步。測試、模擬、真機與使用者驗收分開記錄。新 repo 在第一張工單前，將此流程和專案分工寫入根目錄 `AGENTS.md`，並從 Claude 的開工文件連到該規則；維持各 repo 的安全、權限和部署邊界。

本 repo 的部門定義、工單格式與四個 repo 共用的分工規則見 [docs/DEPARTMENTS.md](docs/DEPARTMENTS.md)。
