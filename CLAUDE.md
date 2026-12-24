# Informatica-Administrator — Claude 協作入口

**每次接單先讀**　[共用分工、技能前查與本案對照](MODULAR_WORKFLOW.md#skill-check) · [最新交接](HANDOFF.md)。進入部門先查技能並記錄選用決定，再製作或複核。小修和返工同樣適用。

**開新任務第一步：先讀共用技能庫（2026-12-24 使用者指示）**　技能與學習筆記集中在 [skill-library](https://github.com/littlebow11549/skill-library)。每個新任務動手前，先讀它的[守則](https://github.com/littlebow11549/skill-library/blob/main/README.md)與[本專案查表](https://github.com/littlebow11549/skill-library/blob/main/projects/informatica-administrator.md)，選出這次要調用的技能。新設計（頁面、元件、活動、換主題、改版、動效、美術）填「設計調用紀錄」，寫明採用、不用的原因與驗證方式，沒有紀錄不得開始製作，總監與 ⑥收件時退回；其他任務寫一行查詢結果。新學到的方法、筆記與技能，同一輪歸檔到技能庫，不留在本 repo。本機沒有時執行 `git clone --depth 1 https://github.com/littlebow11549/skill-library ../skill-library`，已有就先 `git -C ../skill-library pull --ff-only`；讀不到就在紀錄寫明。技能庫不改變本 repo 的規則、鎖定規格與發布授權。

**派工鐵則（2026-12-14）**　中央核心 → 總監 → 既有主責部門 → 部門內工作分支 → 承辦代理。新增需求與臨時代理一律歸入既有部門。依 [共同工單](MODULAR_WORKFLOW.md#skill-check) 記錄總監指派、部門、工作分支及承辦，缺項退回。交件須經部門自檢、總監審核、獨立 QA、中央驗收。每次向使用者回報，逐項列出任務名稱、十格進度條、百分比、已完成數／總數與目前工作或卡點。未通過全項驗收不得報 100%。舊文件派工順序與此牴觸時，以本條為準。

開工前依序閱讀：

1. [AGENTS.md](AGENTS.md)：本 repo 協作規則。
2. [HANDOFF.md](HANDOFF.md)：用途、現況、分支／發布、驗證及下一步。
3. [README.md](README.md)：執行方式與專案功能。
4. [素材標準](docs/ASSET_STANDARD.md)、[用途清單](docs/ASSETS.md)：涉及素材時必讀。

使用者最新指示優先。先核對實際 Git 狀態，不以舊對話或另一個 repo 的設定猜測本 repo。多人同時作業使用獨立 worktree／分支或串行提交；不得強推或清空他人改動。未經使用者明確要求，不另派 subagent。

每次工作結束更新 HANDOFF.md 的工作紀錄、程式提交、驗證結果、部署狀態、阻塞與下一步。只有文件改動時檢查連結與差異，不跑無關全站測試；不能把素材 CI 通過當成業務或視覺驗收。

## 部門分工（必守）

所有案件一律依 [部門分工制度](docs/DEPARTMENTS.md) 進行：中央核心拆模組、開工單、整合與回報，①設計系統 ②版面頁面 ③互動動效 ④美術（含交 GPT 生圖）⑤內容多語 ⑥品質驗收依工單分工；⑥ 獨立重驗前不得回報完成。四個 repo（cms_system、mootech_website、bo_system、Informatica-Administrator）規則相同。
