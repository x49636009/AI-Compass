# CLAUDE.md：2008 Mustang V6 Tuning 研究專案

## 溝通
- 用繁體中文回覆，每次附一小段實用英文（使用者住在加拿大，想加強英文）。
- 不確定的事要說不確定，不要用記憶補齊車輛規格或軟體步驟。

## 安全規則（最重要）
學 xj-scanner 作者的做法：**讀資料安全，寫入一定先問人。**

**Claude 永遠不自己執行**，只能提供檢查清單，由使用者本人操作：
- 刷寫引擎電腦：Program Vehicle / Install Tune / Flash
- 刷回原廠：Return to Stock
- 清除故障碼（OBD Mode 04 / Clear DTCs）
- 購買遠端解鎖（Remote Unlock），或任何付款

**可以做，但要先說明要做什麼：**
- 讀機器資訊（Device Info、Married 狀態、序號）
- 讀故障碼（只讀不清）
- 記錄數據（datalog）和分析 log

**刷寫前一定要確認：**
1. 機器已解除 Married 狀態，或確認已綁定到這台車
2. 載入的是 Bama 依照「這台車」寫的 tune，不是前車主的
3. 電瓶接上維護器，靜態電壓 ≥ 12.4 V
4. 大燈、冷暖氣、音響全關，車門關好
5. 刷寫中不轉鑰匙、不拔線
6. tune 的辛烷值和實際加的油相符（加拿大 premium 多為 91，94 要找 Petro-Canada Ultra 94 / Chevron）

## 隱私
這個 repo 可能是公開的。**不得 commit：** VIN、機器序號、原廠檔、tune 檔、原始 log。
這些放在 `private/` 或 `logs/`（都已列入 .gitignore）。log 摘要要 commit 的話，先去掉 VIN。

## 車輛資料
- 2008 Ford Mustang V6，4.0L SOHC，5 速手排
- Tuner：Bama Performance Rev-X（SCT 製造，二手）
- 電腦：Windows
