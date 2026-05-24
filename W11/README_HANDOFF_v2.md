# Week 11 Handoff Instructions: C Apprentice v2.0 (開店版)

## 1. 專案升級摘要
- **Landing Page (index.html)**: 語彙調整為「正式營運」氣質。強調「守護專業品味」與「邏輯監護」的概念。
- **需求擷取工具**: 整合於 Landing Page 中，採互動式流程 (6 題)。
- **骨幹文件 (customer-spec-template.md)**: 依 `tool-design.md` 實作的 Markdown 模板。

## 2. 核心功能操作
### 需求擷取流程
1. 訪客進入頁面，點擊「需求診斷」。
2. 流程含 6 個引導問題：
   - Q1: 稱呼 (Placeholder: {{客戶名}})
   - Q2: 紅線 (Placeholder: {{策略紅線}})
   - Q3: 北極星目標 (Placeholder: {{北極星目標}})
   - Q4: 核心痛點 (Placeholder: {{核心痛點}})
   - Q5: 理想工具樣貌 (Placeholder: {{品味描述}})
   - Q6: I/O 需求 (Placeholder: {{感測器與執行器}})
3. **即時 Echo**: 在 Q6 階段會即時摘要前面的回答，體現 Partial Autonomy。
4. **跳題/退出**: 允許訪客隨時退出或跳過題目。留空處在規格書中會顯示「（訪客未提供）」。
5. **產出規格書**: 完成後 JS 會讀取 `customer-spec-template.md` 並進行字串替換，最終在頁面上呈現完整的個人化 Markdown 規格書。

## 3. 技術細節
- **前端實作**: 使用 Vanilla JS, CSS oklch 色彩系統, 以及 HTML5 Fetch API。
- **模板機制**: 前端 fetch 外部 md 文件，動手做 Regex 替換。
- **視覺規範**: 保留 Week 10 的「人文雜誌」風格 (Editorial Monocle)。

## 4. 交付文件清單
1. `index.html`: 升級後的 Landing Page + 工具 UI。
2. `customer-spec-template.md`: 規格書骨幹。
3. `tool-design.md`: 原始設計文件（供參考）。

---
*C Apprentice - Calibrating Taste, One Logic at a Time.*
