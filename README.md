# 統測英文重點複習講義｜EduPaper 大屏 × 手機雙棲好讀版

- **線上正式網址（`main` 自動發布）**：https://t508-ksvs.github.io/tve-english-review-edupaper/
- **公開網頁 Repo（僅放 HTML 網頁，不公開 Word 檔案）**：https://github.com/t508-ksvs/tve-english-review-edupaper
- **私人真本與腳本 Repo（Private 歸檔歷代 5 份去識別化 Word＋產生器腳本）**：https://github.com/t508-ksvs/tve-english-review-docs-private （本機：`D:\acer張老師website\tve-english-review-docs-private`）
- **Word 內容真本**：`D:\教材編寫\統測複習講義\自編_統測重點20250423_重新排版_大綱索引版_v4.docx`
- **產生器腳本**：`D:\教材編寫\統測複習講義\work\build_edupaper_html.py`
- **既有舊版網址（凍結存查，完整保留未動）**：https://t508-ksvs.github.io/aimix-screen-handout-html/exam-review/

> 本專案採「**雙 Repo 分工**」（不依賴教育版付費功能）：公開 Repo 僅供發布學生端網頁；所有歷代 Word 真本與腳本均私密存放於 `tve-english-review-docs-private`。請以 Word 真本更新內容後重新由腳本產出 HTML，勿直接手改 `index.html`。

---

## 本 Repo 版本管理規範（統一版本歷程）

日後凡屬「統測重點複習講義」之線上版本更新，一律收斂至本 Repo，並採以下原則保留完整歷程：

1. **小幅日常修訂（錯字修正、補幾條例句／筆記）**：直接更新 `index.html` 並 commit 到 `main`，GitHub Pages 即時生效。
2. **大型改版／學年度更新（結構重整、新版型、跨年題庫大補強）**：先另開分支（例如 `feat/116-update`）開發與驗收，確認無誤後再併入（merge）`main`，確保學生使用的正式網址不中斷。
3. **版本里程碑紀錄**：
   - 重要正式版於 `main` 加上 Git Tag（例如 `v1.0-20261215`）。
   - 若需在網頁上保留歷史版本直連網址，可將該版快照另存於 `versions/<YYYY-MM-DD>/index.html`。

## 版本歷程

| Tag / Commit | 日期 | 說明 |
|---|---|---|
| `v1.0-20261215` (`f25cca9`) | 2026-12-15 | 初版上線：由 `_v4.docx` 生成，四大篇 27 章・145 重點、114–115 補強、EduPaper 四模式、遮字、發音與 2 支內嵌微動畫。 |
