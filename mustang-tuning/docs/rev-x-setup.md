# Rev-X 安裝與設定

> 資料來源：2026-11-14 直接讀取 sctflash.com、SCT 客服知識庫，加上零售商頁面。
> Rev-X 專屬的官方說明書還沒找到，畫面上的文字以實際看到的為準。

## 軟體下載（只支援 Windows）
| 軟體 | 用途 | 位置 |
|---|---|---|
| **SCT Device Updater** | 更新韌體、看機器資訊、載入 tune | sctflash.com → **COMPANY** → **DEVICE UPDATER** |
| **ADVX Logger** | 記錄行車數據（取代舊的 LiveLink） | sctflash.com → **COMPANY** → **ADVX LOGGER** |

直接下載連結（sctflash.com 和 SCT 知識庫指向同一個檔案）：
- Device Updater：`https://cdn.sctbullydog.com/software/SCTUpdaterInstall.exe`
- ADVX Logger：`https://cdn.sctbullydog.com/advxlogger/ADVXLogger.msi`

⚠️ 舊捷徑 `sctflash.com/updater` 已經 404。
⚠️ 只從 sctflash.com 或 Bama 官網下載，不要用第三方網站的「SCT 驅動程式」。

## 安裝（SCT 官方說明）
1. **安裝時所有機器都先拔掉**
2. 執行 `SCTUpdaterInstall.exe`
3. 官方寫支援 Windows Vista/7/8/10；Windows 11 沒有列出，通常能裝
4. 不支援 Mac

## 接線
線材有三個頭：
| 頭 | 接哪裡 | 什麼時候用 |
|---|---|---|
| 機身接頭 | Rev-X | 一直接著 |
| USB-A | 電腦（直接插電腦，不要接 hub） | 更新、記錄數據 |
| OBD 梯形頭 | 車上 OBD 孔（駕駛座方向盤左下方） | 讀車、記錄數據、刷寫 |

在家更新時只接 USB。記錄數據時，OBD 頭和 USB 頭可能要同時接（待確認）。

## 二手機器：確認 Married 狀態
用 Device Updater 打開機器資訊，看：
- 有沒有 **Married / Locked** 字樣和一組 VIN
- **剩幾次解鎖**（SCT 舊機型限換 5 次車，Rev-X 規則未確認）

### 解鎖途徑
- **A. 請前車主刷回原廠**（他還有那台車的話）
- **B. SCT 遠端解鎖**：`sctflash.com/remote-device-unlock/`
  - 輸入機器序號查詢
  - 官方說明：「only for devices that are married to an inaccessible vehicle」
  - **不可退款**（Non-Refundable）
  - 加州居民不能買
  - 說明只列了 X4、BDX、Livewire TS+，**沒有 Rev-X**，付款前先問客服

## Tune 檔
- **不要刷前車主留在機器裡的 tune**，那是依照他的車寫的
- 用機器序號向 Bama 買你自己的客製 tune
- 提交資料：2008 Mustang V6 4.0L、5-speed manual、改裝清單、**91 號油**
- Bama 之後修改 tune 不收費（零售商頁面說明）

## 參考來源
- https://sctflash.com/（COMPANY 選單）
- https://sctflash.com/remote-device-unlock/
- https://derivepower.freshdesk.com/support/solutions/articles/72000599992-device-updater
- https://americanmuscle.com/bama-revx-tuner-sct-3customtunes-0510v6.html
