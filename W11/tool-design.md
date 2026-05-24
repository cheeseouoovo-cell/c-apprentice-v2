# tool-design.md

# 需求擷取工具的引導機制設計

## 1. 引導問題清單（最終版，測試後修正過）
Q1：你是誰？

Q2：有沒有絕對不能踩的「紅線」？

Q3：你的北極星目標是什麼？

Q4：目前哪個環節讓你覺得最「卡」？

Q5：這個工具要能讀取什麼資訊？又要幫你產出什麼？

Q6：你理想中的工具長什麼樣子？
## 2. 骨幹文件 + 字串組合機制
- 骨幹文件：customer-spec-template.md（完整內容列在第 6 節）
- placeholder 對應表：
  - {{客戶名}} ← Q1
  - {{北極星目標}} ← Q2
  - {{核心痛點}} ← Q3
  - {{策略紅線}} ← Q4
  - {{品味描述}} ← Q5
  - {{感測器與執行器}} ← Q6
  - ...（其他 placeholder 的對應）
- 組合動作：訪客填完所有問題，前端 JS 讀 template，依對應表替換 placeholder，產出個人化 markdown
- 即時回饋（partial autonomy 體現）：填到 Q6 時，前端 echo 前面的答案，讓訪客感覺被理解

## 3. 訪客退出 / 跳題機制
- 可以隨時退出嗎：是
- 跳題會發生什麼：__跳過題目呈現灰色_
- 骨幹文件對 missing placeholder 的處理： 顯示「（訪客未提供）」

## 4. 客戶需求規格書 schema（骨幹章節結構）
{
  "clientName": "客戶名",
  "goal": "北極星目標",
  "bottleneck": "核心痛點",
  "redLines": "策略紅線",
  "tastePreferences": "品味描述",
  "ioRequirements": "感測器與執行器",
  "status": "draft",
  "createdAt": "timestamp"
}

## 5. 三次模擬訪談的關鍵 takeaway
- 客戶 A：【客戶 A】這類型的客戶在現實中通常是「帶著明確痛苦和解決方案預期」來找廠商的。
- 客戶 B：客戶 B 這種類型，在現實中通常是「滿身痛苦，但對科技與軟體實作完全沒有概念」。
- 客戶 C：這種客戶不求大而全，只求「一針見血」。

## 6. 骨幹文件全文（customer-spec-template.md）
# C Apprentice 專屬需求規格書 (v0.2)

##  意圖核心 (Intent Core)
*   **專案監理者**：{{客戶名}}
*   **北極星目標**：{{北極星目標}}
*   **核心認知障礙**：{{核心痛點}}

##  判斷力約束 (Judgment Constraints)
> *顧問註：此區塊為守護「理解」的紅線，防止 Agentic Engineering 翻車。*
*   **策略紅線 (Red Lines)**：{{策略紅線}}
*   **美學與品味指針 (Taste)**：{{品味描述}}

##  代理原生介面 (Agent-native Interfaces)
*   **輸入感測器 (Sensors)**：{{感測器與執行器}}
*   **輸出執行器 (Actuators)**：待開發部定義

## 預算與時程
- 預算範圍：{{預算}}
- 期望時程：{{時程}}

## 服務範圍建議
（這段用 mapping 規則由前端組合，或我手動補）

## 7. 跟 source 洞見的對映
- Aravind agents not chatbots → 體現在訪客填問題時前端即時 echo 前面的答案，不是空白 chat input
- Karpathy partial autonomy → 體現在 UI 允許跳題退出，骨幹接受部分 placeholder 留空
- Karpathy design taste → 體現在 5 至 7 題的選題、順序、骨幹文件的措辭（這是我下的設計判斷）
