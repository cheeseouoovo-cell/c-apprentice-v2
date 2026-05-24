# Handoff Bundle: C Apprentice Backend Implementation

## 專案現況
這是一個已經完成視覺設計的 Landing Page (`c-apprentice-landing.html`)。專案採用人文雜誌風格 (Editorial-Monocle)，具備完整的 CSS 樣式與前端互動邏輯。

## 任務目標
請作為後端工程師，為此專案添加最小化的後端功能，使報名表單能夠運作。

## 核心指令 (請嚴格遵守)
1. **先讀取完整資料夾結構**：理解現有的 HTML 檔案內容。
2. **「只」做後端**：
   - 使用 Node.js + Express 建立一個輕量級伺服器。
   - 使用本地 JSON 檔案 (`server/data.json`) 儲存表單資料，**不要**使用任何外部資料庫。
3. **前端修改限制**：
   - 在 `c-apprentice-landing.html` 的 form component 上，「只」允許添加 `onSubmit` handler、`state` 相關邏輯與 `fetch` API 呼叫以連接到後端。
   - **嚴禁修改**：任何 HTML markup、CSS 樣式、Layout 佈局、Class names 或視覺元素。
   - **必須保留**：所有現有的前端視覺設計與「成功畫面」顯示邏輯。
4. **功能驗證**：
   - 確保 landing page 可以在 localhost 執行。
   - 測試表單提交，確認資料正確寫入 `server/data.json`。

## 交付清單
- 完整的 `server/server.js`。
- 修改後的 `c-apprentice-landing.html` (僅包含連接後端的 Script 改動)。
- `package.json` (包含 express 與相關依賴)。
