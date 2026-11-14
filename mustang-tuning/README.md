# 2008 Mustang V6 Tuning 研究

用 Claude Code 當分析助手，研究並安全地 tune 一台 2008 野馬 V6。
靈感來源：@zulali 用 Claude Code 讀懂 1994 Jeep 引擎電腦的 xj-scanner 專案。

## 車和工具
| 項目 | 內容 |
|---|---|
| 車 | 2008 Ford Mustang V6，4.0L SOHC，5 速手排 |
| 介面 | OBD2 + CAN bus（不用像 Jeep 那樣自己做 Arduino） |
| Tuner | Bama Performance Rev-X（SCT 製造），**二手** |
| 電腦 | Windows |
| 軟體 | SCT Device Updater（更新、看機器狀態）、ADVX Logger（記錄數據） |

## 分工
- **Claude：** 解釋原理、整理筆記、分析 datalog、刷寫前逐項檢查
- **你本人：** 所有寫入動作（刷 tune、刷回原廠、清故障碼、付款）

## 路線圖
- [x] 確認 Rev-X 支援 2005–2010 V6（零售商資料）
- [x] 找到 Device Updater 下載位置 → [docs/rev-x-setup.md](docs/rev-x-setup.md)
- [ ] **階段 1：** 在 Windows 裝 Device Updater，接上 Rev-X，更新韌體
- [ ] **階段 2：** 確認機器狀態：有沒有 Married 到前車主的 VIN？剩幾次解鎖？
- [ ] **階段 3：** 解鎖（如果需要）
- [ ] **階段 4：** 刷 tune 前先記錄原廠基準數據（baseline datalog），確認引擎健康
- [ ] **階段 5：** 向 Bama 買自己的客製 tune（寫明：2008 V6、5MT、91 號油）
- [ ] **階段 6：** 刷 tune（你本人操作，Claude 逐項檢查）
- [ ] **階段 7：** 刷完再記錄一次數據，交給 Claude 比較前後差異

## 文件
- [docs/how-tuning-works.md](docs/how-tuning-works.md)：Tuning 原理入門
- [docs/rev-x-setup.md](docs/rev-x-setup.md)：Rev-X 安裝、解鎖、下載資訊
- [docs/english-glossary.md](docs/english-glossary.md)：英文術語和修車廠用句

## 進度紀錄
### 2026-11-14
- 確認 2008 V6 有 OBD2 + CAN，不需要自製硬體。
- 手上的二手 Bama Rev-X 支援 2005–2010 V6。
- Device Updater 的捷徑 `sctflash.com/updater` 已失效（404）。現在放在 sctflash.com 的 **COMPANY** 選單裡。
- SCT 的線上解鎖頁只列了 X4、BDX、Livewire TS+，沒有列出 Rev-X，付款前要先確認。
- 下一步：在 Windows 裝 Device Updater，截圖機器狀態。
