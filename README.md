# 西螺天云宮萬年曆 R5.2.1

這是 Windows x64 單機版，免安裝 WinRust。日期、節氣與提醒都使用內附資料，程式不連網。若要使用 WinRust 搜尋指令，請查看 [LunarClock 商店版](https://github.com/eric2100/WinRust-LunarClock/tree/main/winrust-mod)。

## 從原始碼編譯
請先安裝 Windows x64 Rust stable MSVC、Visual Studio C++ 建置工具及 Windows SDK。首次編譯時 Cargo 會下載套件。

```powershell
cargo test --manifest-path calendar/Cargo.toml --locked --release -- --test-threads=1
./calendar/build.ps1
```

執行檔為 `target/release/almanac.exe`。測試包含 1900 至 2200 年、閏月、提醒去重、無效日期與版本檢查。若要實測背景通知，請在有互動桌面的 Windows 執行 `cargo test --manifest-path calendar/Cargo.toml --release real_tray_alert -- --ignored`，會短暫顯示一個測試提醒。

[曆法與提醒](calendar/src/model.rs) · [主畫面](calendar/src/ui.rs) · [設定面板](calendar/src/panels.rs) · [自動測試](.github/workflows/calendar-rust.yml)

ChatGPT AI 協助將舊版 C# 桌面程式移植到 Rust、整理測試與文件。舊程式和舊版說明保留在 [legacy](legacy/)，不參與目前編譯。部分桌面截圖沿用舊版。

## 使用方式

- 完整日期與秒數預設為 `2026/12/22(二) 00:18:26`，第二行為 `丙午年冬月十四  · 冬至`。在「時鐘格式」可選 12 或 24 小時制、精簡、標準、完整或自訂兩行文字。單機版的頂列顯示時間，兩行格式提供給 WinRust 工作列。
- 點「神明聖誕與提醒」搜尋 175 筆農曆資料，雙擊可改期、加入收藏、選擇平月或閏月。新增後請按「儲存全部變更」。當月沒有指定的農曆日期就不提醒。
- 預設前一天 20 點、當天 8 點顯示無聲彈窗，延遲登入時在一小時內補發。同時段事件合併，支援延後 10 分鐘。初一十五、天赦日、節氣與神明聖誕可分別開關。節日仍會顯示。
- 兩版在同一 Windows 工作階段共用一個背景程式，關閉主視窗後仍會提醒。從系統匣選「結束提醒」可停止當次執行。單機版首次開啟會設定目前使用者登入啟動，請先移到固定位置。取消「登入後啟動並常駐」可停用。整合版由工作列啟動。
- 設定儲存在 `%APPDATA%\WinRust`，包含 almanac.txt、hide-seconds 和 r5- 開頭的檔案。私人備註只存在本機，會出現在提醒畫面上。分享請只用發行檔。
- 離線支援 1900 至 2200 年。2101 年以後為推算，朔日與節氣接近午夜時可能有一天差異。提醒使用電腦本地時間，農曆採東八區。附加時區偏移不會改變通知時刻。

## 資料來源

農曆與宜忌以 6tail lunar_python 1.5.0、OpenCC 產生。神明名稱和日期參考[臺灣神明生日一覽表](https://www.sim.org.tw/festival146.html)，沿用 R4 八位常用名稱，部分別名與多日期取常用或首筆。各地紀念日不同，請依宮廟公告自行調整。參考[天云宮萬年曆](https://www.tianyungong.org/calendar)欄位，非宮方或 WinRust 官方發行。第三方授權見 Licenses。
