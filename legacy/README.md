# 西螺天云宮萬年曆 R5

[下載最新版](https://github.com/eric2100/TianYunGong-Calendar/releases/latest) · Windows x64，免安裝，無需 WinRust。請先將執行檔放到固定位置再開啟。

![月曆](calendar.png)

## 使用方式

- 完整日期與秒數預設為 `2026/12/22(二) 00:18:26`，第二行為 `丙午年冬月十四  · 冬至`。在「時鐘格式」可選 12 或 24 小時制、精簡、標準、完整或自訂兩行文字。單機版的頂列顯示時間，兩行格式提供給 WinRust 工作列。
- 點「神明聖誕與提醒」搜尋 175 筆農曆資料，雙擊可改期、加入收藏、選擇平月或閏月。新增後請按「儲存全部變更」。當月沒有指定的農曆日期就不提醒。
- 預設前一天 20 點、當天 8 點顯示無聲彈窗，延遲登入時在一小時內補發。同時段事件合併，支援延後 10 分鐘。初一十五、天赦日、節氣與神明聖誕可分別開關。節日仍會顯示。
- 兩版在同一 Windows 工作階段共用一個背景程式，關閉主視窗後仍會提醒。從系統匣選「結束提醒」可停止當次執行。單機版首次開啟會設定目前使用者登入啟動，請先移到固定位置。取消「登入後啟動並常駐」可停用。整合版由工作列啟動。
- 設定儲存在 `%APPDATA%\WinRust`，包含 almanac.txt、hide-seconds 和 r5- 開頭的檔案。私人備註只存在本機，會出現在提醒畫面上。分享請只用發行檔。
- 離線支援 1900 至 2200 年。2101 年以後為推算，朔日與節氣接近午夜時可能有一天差異。提醒使用電腦本地時間，農曆採東八區。附加時區偏移不會改變通知時刻。

## 資料來源

農曆與宜忌以 6tail lunar_python 1.5.0、OpenCC 產生。神明名稱和日期參考[臺灣神明生日一覽表](https://www.sim.org.tw/festival146.html)，沿用 R4 八位常用名稱，部分別名與多日期取常用或首筆。各地紀念日不同，請依宮廟公告自行調整。參考[天云宮萬年曆](https://www.tianyungong.org/calendar)欄位，非宮方或 WinRust 官方發行。第三方授權見 Licenses。

## 驗證

使用 Windows x64、.NET Framework 4.8 和 PowerShell。在專案根目錄執行 `powershell -NoProfile -File calendar/build.ps1`，再執行 `Start-Process .\target\release\almanac.exe -ArgumentList '--test' -Wait -PassThru`，結束代碼 0 表示通過，會在目前目錄產生測試截圖。可另執行 `python calendar/test.py` 和 `python calendar/test_r5.py` 驗證資料。編譯使用已附的資料，不需要連網重新產生。

![深色模式](dark.png)

![提醒](reminder.png)
