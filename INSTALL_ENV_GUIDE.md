# 安裝環境記錄

這份文件不是固定版本的自動安裝腳本。
它的用途是記錄每個環境的安裝目標、偏好、驗證方式與相容性原則，讓之後執行安裝時，可以優先抓「最新、穩定、相容」的版本，而不是盲目照舊版腳本執行。

## 使用原則

1. 每次安裝前，先確認官方或主要發布來源的最新穩定版。
2. 若最新版本與現有環境不相容，改選目前仍受維護的相容穩定版。
3. 優先使用官方來源、官方安裝器、官方文件。
4. 安裝後一定要做版本驗證與基本可用性檢查。
5. 若需要管理員權限、重新登入、重開機、重啟 Explorer，必須記錄。
6. 之後新增任何環境，都追加到這份文件，不覆蓋既有記錄。

## 每次新增項目的記錄格式

### 項目名稱
- 類型：
- 目標：
- 作業系統：
- 安裝偏好：
- 官方來源：
- 版本策略：
- 相容性檢查：
- 安裝步驟摘要：
- 安裝後驗證：
- 常見風險：
- 備註：

---

## 已記錄項目

### Git for Windows
- 類型：版本控制工具
- 目標：提供系統層級 Git 指令與後續 GUI 工具依賴
- 作業系統：Windows x64
- 安裝偏好：優先安裝最新穩定版 Git for Windows x64
- 官方來源：https://git-scm.com/download/win
- 版本策略：先查官方最新穩定版，再安裝受維護的 Windows x64 正式版
- 相容性檢查：
  - 確認是 64 位元 Windows
  - 確認安裝後 `git --version` 可執行
- 安裝步驟摘要：
  - 下載官方 Windows x64 安裝程式
  - 使用靜默或半靜默方式安裝
  - 完成後驗證 `C:\Program Files\Git\cmd\git.exe`
- 安裝後驗證：
  - `git --version`
  - 確認路徑 [C:\Program Files\Git\cmd\git.exe](/C:/Program%20Files/Git/cmd/git.exe) 存在
- 常見風險：
  - 舊版 Git 路徑殘留
  - PATH 未即時刷新
- 備註：
  - 2026-03-26 已安裝 `git version 2.53.0.windows.2`

### TortoiseGit
- 類型：Windows 檔案總管 Git 圖形工具
- 目標：提供右鍵選單與圖形化 Git 操作
- 作業系統：Windows x64
- 安裝偏好：優先安裝最新穩定版 TortoiseGit x64，並搭配繁體中文語言包
- 官方來源：https://tortoisegit.org/download/
- 版本策略：
  - 先查 TortoiseGit 官網穩定版
  - 若下載頁與實際下載目錄版本號不一致，以官方下載伺服器可用檔案為準
  - 語言包需確認與主程式版本相容
- 相容性檢查：
  - 確認系統為 Windows x64
  - 確認 Git 已安裝
  - 確認是否需要 Visual C++ Runtime
  - 確認是否需要系統管理員權限
- 安裝步驟摘要：
  - 下載 TortoiseGit x64 MSI
  - 下載繁體中文語言包 MSI
  - 若一般安裝失敗，改用系統管理員權限執行 MSI
  - 安裝後檢查主程式與語言 DLL
- 安裝後驗證：
  - 確認 [C:\Program Files\TortoiseGit\bin\TortoiseGitProc.exe](/C:/Program%20Files/TortoiseGit/bin/TortoiseGitProc.exe) 存在
  - 確認 [C:\Program Files\TortoiseGit\Languages](/C:/Program%20Files/TortoiseGit/Languages) 內有繁中字典與 `1028` 語言 DLL
  - 確認右鍵選單可用，必要時重啟 Explorer 或重新登入
- 常見風險：
  - MSI 需要管理員權限，否則可能出現 `Error 1925` 或 `1603`
  - 官網頁面版本資訊與實際下載目錄命名可能不同
  - 安裝完成後右鍵選單不一定立刻刷新
- 備註：
  - 2026-03-26 已安裝 `TortoiseGit 2.18.0.1 (64 bit)`
  - 本次安裝需透過 UAC 系統管理員授權完成

### Visual Studio Code
- 類型：程式碼編輯器
- 目標：提供主要開發編輯環境，並預先裝好繁體中文、Python、C#、C/C++ 擴充
- 作業系統：Windows x64
- 安裝偏好：優先安裝官方最新穩定版 VS Code User Installer x64
- 官方來源：https://code.visualstudio.com/Download
- 版本策略：
  - 優先使用官方 stable 通道
  - 下載最新穩定版 x64 User Installer
  - 擴充套件使用 Marketplace 最新相容穩定版
- 相容性檢查：
  - 確認系統為 Windows x64
  - 確認安裝後 `Code.exe` 與 `code.cmd` 存在
  - 確認擴充套件能成功安裝
- 安裝步驟摘要：
  - 下載官方 stable User Installer x64
  - 安裝時加入右鍵選單與 PATH
  - 安裝繁體中文語言包
  - 安裝 Python、C#、C/C++ 擴充
  - 將介面語系設定為 `zh-tw`
- 安裝後驗證：
  - 確認 [C:\Users\bb929\AppData\Local\Programs\Microsoft VS Code\Code.exe](/C:/Users/bb929/AppData/Local/Programs/Microsoft%20VS%20Code/Code.exe) 存在
  - 執行 `code --version`
  - 執行 `code --list-extensions`
  - 確認 [C:\Users\bb929\AppData\Roaming\Code\User\locale.json](/C:/Users/bb929/AppData/Roaming/Code/User/locale.json) 設為繁體中文
- 常見風險：
  - `code` 指令可能需要重開終端才會刷新 PATH
  - 語言包只安裝但未設定 `locale.json` 時，介面不一定會自動切換
  - Python 與 C# 擴充安裝成功，不代表對應執行環境已完整安裝
- 備註：
  - 2026-03-26 已安裝 `VS Code 1.113.0 x64`
  - 已安裝擴充：
    - `MS-CEINTL.vscode-language-pack-zh-hant`
    - `ms-python.python`
    - `ms-dotnettools.csharp`
    - `ms-vscode.cpptools`

### Python
- 類型：程式語言執行環境
- 目標：提供 VS Code Python 開發、套件安裝與執行能力
- 作業系統：Windows x64
- 安裝偏好：優先安裝官方最新穩定版 Python x64，一般使用者安裝即可
- 官方來源：https://www.python.org/downloads/windows/
- 版本策略：
  - 優先使用官方正式版穩定釋出
  - 儘量使用最新穩定版 x64
  - 安裝時啟用 `py` 啟動器與 PATH
- 相容性檢查：
  - 確認 VS Code Python 擴充已安裝
  - 確認 `python.exe`、`py.exe` 存在
  - 確認 `Scripts` 目錄已加入 PATH
- 安裝步驟摘要：
  - 下載官方 Windows x64 安裝程式
  - 使用安靜模式安裝到目前使用者目錄
  - 啟用 `PrependPath`
  - 啟用 `py launcher`
- 安裝後驗證：
  - 執行 `python --version`
  - 執行 `py --version`
  - 確認 [C:\Users\bb929\AppData\Local\Programs\Python\Python314\python.exe](/C:/Users/bb929/AppData/Local/Programs/Python/Python314/python.exe) 存在
- 常見風險：
  - 新增 PATH 後，舊終端不一定立刻讀到
  - Windows App Execution Alias 或安全性策略可能干擾呼叫
  - 套件安裝時可能還需要另外安裝編譯工具
- 備註：
  - 2026-03-26 已安裝 `Python 3.14.3`
  - 安裝器執行後已成功回報版本
  - 若終端仍抓不到 `python`，優先重開終端或重新登入後再驗證
  - 已安裝 Python 套件：
    - `paho-mqtt 2.1.0`

### .NET SDK
- 類型：C# / .NET 開發環境
- 目標：提供 VS Code C# 開發、建置、執行與 SDK 指令
- 作業系統：Windows x64
- 安裝偏好：優先安裝官方最新 LTS SDK，使用者層級安裝即可
- 官方來源：https://dotnet.microsoft.com/download
- 版本策略：
  - 優先選用最新 LTS SDK
  - 避免優先選預覽版或僅 STS 版本，除非有明確需求
  - 需要兼容現有 C# 工具鏈與 VS Code 擴充
- 相容性檢查：
  - 確認 VS Code C# 擴充已安裝
  - 確認 `dotnet.exe` 存在
  - 確認 `dotnet --list-sdks` 可列出 SDK
- 安裝步驟摘要：
  - 下載官方 `dotnet-install.ps1`
  - 以 `LTS` channel 安裝到目前使用者目錄
  - 將安裝目錄加入使用者 PATH
- 安裝後驗證：
  - 執行 `dotnet --list-sdks`
  - 執行 `dotnet --info`
  - 確認 [C:\Users\bb929\AppData\Local\Microsoft\dotnet\dotnet.exe](/C:/Users/bb929/AppData/Local/Microsoft/dotnet/dotnet.exe) 存在
- 常見風險：
  - PATH 在新終端開啟前可能不會立即生效
  - 若日後有專案使用 `global.json`，可能需要指定較舊 SDK
  - 工作負載與 SDK 本體是分開安裝的
- 備註：
  - 2026-03-26 已安裝 `.NET SDK 10.0.201`
  - 安裝器已成功回報 SDK 與 Runtime 資訊
  - 若終端暫時抓不到 `dotnet`，優先重開終端或重新登入後再驗證

### Visual Studio Build Tools 2022 C++
- 類型：C/C++ 編譯工具鏈
- 目標：提供 MSVC、Windows SDK、VS Code C/C++ 編譯能力
- 作業系統：Windows x64
- 安裝偏好：優先安裝官方 Visual Studio Build Tools 2022，搭配 `Desktop development with C++` 對應工作負載
- 官方來源：https://visualstudio.microsoft.com/downloads/
- 版本策略：
  - 優先使用 Visual Studio 2022 最新穩定 Build Tools
  - 選用 `Microsoft.VisualStudio.Workload.VCTools`
  - 包含建議元件，以提高一般桌面 C++ 專案相容性
- 相容性檢查：
  - 確認系統為 Windows x64
  - 確認 `VC Tools` 目錄存在
  - 確認 `cl` 可在開發者命令列中執行
- 安裝步驟摘要：
  - 下載官方 `vs_BuildTools.exe`
  - 以系統管理員權限安裝
  - 指定 C++ 工作負載並包含建議元件
- 安裝後驗證：
  - 確認 [C:\BuildTools\VC\Tools\MSVC](/C:/BuildTools/VC/Tools/MSVC) 存在版本資料夾
  - 使用 `vcvars64.bat` 後執行 `cl`
- 常見風險：
  - 安裝量大、耗時長，且通常需要管理員權限
  - 不同專案可能還需要額外元件，如 CMake、ATL、MFC 或特定 SDK
  - 一般終端直接執行 `cl` 前，需要先載入 VS 開發者環境
- 備註：
  - 2026-03-26 已安裝 `MSVC 14.44.35207`
  - 已驗證 `cl` 可成功啟動，版本為 `19.44.35225 for x64`

### Android Studio
- 類型：Android 開發 IDE
- 目標：提供 Android 專案開發、搭配 Flutter Android toolchain 使用
- 作業系統：Windows x64
- 安裝偏好：優先安裝官方最新穩定版 Android Studio for Windows
- 官方來源：https://developer.android.com/studio
- 版本策略：
  - 優先選用穩定版 Android Studio
  - 搭配官方內建 JBR 與 Android SDK
  - 需要和目前 Flutter stable 相容
- 相容性檢查：
  - 確認 `studio64.exe` 存在
  - 確認 Android SDK 可被 `flutter doctor` 偵測
  - 確認 Java 路徑可供 Android toolchain 使用
- 安裝步驟摘要：
  - 下載官方 Windows 安裝程式
  - 以管理員權限安裝
  - 安裝後建立 Android SDK 根目錄
  - 讓 Flutter 指向正確 SDK 路徑
- 安裝後驗證：
  - 確認 [C:\Program Files\Android\Android Studio\bin\studio64.exe](/C:/Program%20Files/Android/Android%20Studio/bin/studio64.exe) 存在
  - 由 `flutter doctor -v` 確認 Android toolchain 正常
- 常見風險：
  - 安裝檔體積大，且通常需要管理員權限
  - 第一次啟動 Android Studio 可能還會初始化使用者設定
  - SDK cmdline-tools 若重複安裝，可能出現 `latest` / `latest-2` 目錄警告
- 備註：
  - 2026-03-26 已安裝 `Android Studio 2025.1.2.11`

### Flutter
- 類型：跨平台 App 開發 SDK
- 目標：提供 Flutter / Dart 開發環境，並能直接建置 Android 專案
- 作業系統：Windows x64
- 安裝偏好：優先安裝官方 stable channel Windows SDK
- 官方來源：https://docs.flutter.dev/get-started/install/windows
- 版本策略：
  - 優先使用最新 stable channel
  - 需和 Android Studio、Android SDK 相容
  - 安裝後一定跑 `flutter doctor -v`
- 相容性檢查：
  - 確認 Flutter SDK 解壓完成
  - 確認 `flutter.bat` 存在
  - 確認 Android SDK 路徑已設定
  - 確認 Android licenses 已接受
- 安裝步驟摘要：
  - 下載官方 stable Windows zip
  - 解壓到使用者目錄
  - 將 `flutter\\bin` 加入使用者 PATH
  - 設定 `ANDROID_HOME`、`ANDROID_SDK_ROOT`、`JAVA_HOME`
  - 執行 `flutter config --android-sdk`
  - 執行 `flutter doctor --android-licenses`
- 安裝後驗證：
  - 確認 [C:\Users\bb929\development\flutter\bin\flutter.bat](/C:/Users/bb929/development/flutter/bin/flutter.bat) 存在
  - 執行 `flutter doctor -v`
  - 確認結果為 `No issues found!`
- 常見風險：
  - PATH 與環境變數變更後，舊終端可能不會立刻生效
  - Android SDK cmdline-tools 目錄重複時可能出現警告，但不一定影響使用
  - Android Studio 的 Flutter / Dart 外掛有時需要首次啟動後再補裝或確認
- 備註：
  - 2026-03-26 已安裝 `Flutter 3.41.2 stable`
  - `flutter doctor -v` 已回報 `No issues found!`
  - Android SDK 根目錄：`C:\Users\bb929\AppData\Local\Android\Sdk`

### Arduino IDE 2
- 類型：嵌入式開發 IDE
- 目標：提供 Arduino 2.x 開發環境，並作為 ESP32 Arduino Core 的編輯與上傳介面
- 作業系統：Windows x64
- 安裝偏好：優先安裝官方最新穩定版 Arduino IDE 2
- 官方來源：https://www.arduino.cc/en/software
- 版本策略：
  - 優先選用 Arduino IDE 2 最新穩定版
  - 核心板卡與套件版本另行依需求固定
- 相容性檢查：
  - 確認 Arduino IDE 已安裝
  - 確認 `arduino-cli` 可用
  - 確認 Boards Manager 索引可更新
- 安裝步驟摘要：
  - 下載官方 Windows 64-bit 安裝程式
  - 以靜默方式安裝
  - 使用內建 `arduino-cli` 管理板卡核心
- 安裝後驗證：
  - 確認 Arduino IDE 安裝完成
  - 執行 `arduino-cli core list`
- 常見風險：
  - IDE 本體裝好不代表目標板卡核心已安裝
  - 若使用不同 Arduino data 目錄，核心實際位置可能不同
- 備註：
  - 2026-03-26 已安裝 `Arduino IDE 2.3.8`

### ESP32 Arduino Core
- 類型：Arduino 板卡核心
- 目標：提供 ESP32 在 Arduino IDE 2 的編譯、燒錄與板卡支援
- 作業系統：Windows x64
- 安裝偏好：固定使用 `1.x.x` 系列中的最新穩定版
- 官方來源：
  - Boards Manager URL: `https://espressif.github.io/arduino-esp32/package_esp32_index.json`
  - 專案頁：https://github.com/espressif/arduino-esp32
- 版本策略：
  - 使用 `1.x.x` 系列
  - 若使用者指定「v1 最新」，優先安裝 `1.x` 末期的最新穩定版，不升到 `2.x` 或 `3.x`
- 相容性檢查：
  - 確認 Arduino CLI 已可讀取 Espressif 索引
  - 確認 `esp32:esp32@1.x` 可安裝
  - 確認 `arduino-cli core list` 可列出已安裝版本
- 安裝步驟摘要：
  - 設定 Espressif Boards Manager 額外索引
  - 更新索引
  - 安裝指定版本 `esp32:esp32@1.0.6`
- 安裝後驗證：
  - 執行 `arduino-cli core list`
  - 確認輸出包含 `esp32:esp32 1.0.6`
- 常見風險：
  - Arduino IDE 顯示的最新版本通常是 `2.x` / `3.x`，容易誤裝
  - 舊版 `1.x` 工具鏈與新專案範例不一定完全相容
  - 套件安裝位置可能依 Arduino data 目錄而變動
- 備註：
  - 2026-03-26 已安裝 `esp32:esp32 1.0.6`
  - 目前索引顯示整體最新版本為 `3.3.7`，但依需求固定在 `1.x` 系列

### Android Emulator
- 類型：Android 模擬器
- 目標：提供本機 Android 虛擬裝置測試環境
- 作業系統：Windows x64
- 安裝偏好：使用 Android SDK 官方 `emulator` 套件與對應 system image
- 官方來源：
  - Android SDK `sdkmanager`
  - Android Emulator 文件：https://developer.android.com/studio/run/emulator-commandline
- 版本策略：
  - 優先安裝與目前 Android SDK platform 相容的 emulator 套件
  - system image 優先選擇目前已安裝 Android platform 對應版本
  - 預設建立一台通用 Pixel AVD 方便直接測試
- 相容性檢查：
  - 確認 `emulator.exe` 存在
  - 確認 system image 已下載
  - 確認 `avdmanager` 可列出 AVD
- 安裝步驟摘要：
  - 用 `sdkmanager` 安裝 `emulator`
  - 安裝 `system-images;android-36;google_apis;x86_64`
  - 用 `avdmanager` 建立 AVD
- 安裝後驗證：
  - 確認 [C:\Users\bb929\AppData\Local\Android\Sdk\emulator\emulator.exe](/C:/Users/bb929/AppData/Local/Android/Sdk/emulator/emulator.exe) 存在
  - 確認 AVD 名稱 `Pixel_8_API_36`
- 常見風險：
  - 模擬器執行可能受 Hyper-V / WHPX / BIOS 虛擬化設定影響
  - 某些終端或沙箱 session 直接呼叫 `emulator.exe` 可能被系統拒絕，但不代表安裝失敗
- 備註：
  - 2026-03-27 已安裝 Android Emulator
  - 已建立 AVD：`Pixel_8_API_36`

### USB Drivers
- 類型：Windows 裝置驅動
- 目標：提高 Android 手機、ESP32 開發板等 USB 裝置在 Windows 上的辨識成功率
- 作業系統：Windows x64
- 安裝偏好：優先使用官方驅動或官方驅動庫來源
- 官方來源：
  - Google USB Driver：Android SDK `extras;google;usb_driver`
  - Silicon Labs CP210x：Silicon Labs 官方驅動包
  - FTDI：FTDI 官方 VCP Drivers
  - WCH CH340/CH341：WCH 官方下載頁
- 版本策略：
  - Google USB Driver 走 Android SDK 官方套件
  - CP210x 走 Silicon Labs 官方 Universal Windows Driver
  - FTDI 若官網直接下載受阻，優先改走 FTDI 官方建議方式或 Windows Update
  - CH340/CH341 優先官方來源，不使用不明第三方包
- 相容性檢查：
  - 確認 INF 或官方安裝程式可下載
  - 確認可加入 Windows Driver Store
  - 之後插入裝置時再檢查 `Ports (COM & LPT)` 或 Android Device
- 安裝步驟摘要：
  - 先將驅動加入 Driver Store
  - 需要時再由 Windows 對實體裝置匹配
- 安裝後驗證：
  - 使用 `pnputil /enum-drivers` 確認驅動已登錄
  - 實體插入裝置後，用裝置管理員確認 COM Port 或 Android Device
- 常見風險：
  - 即使驅動已預裝，若裝置是不同 USB VID/PID，仍可能要手動指定
  - 某些 CH340 來源頁面為動態站，直接抓檔較不穩定
  - 驅動安裝通常需要管理員權限
- 備註：
  - 2026-03-27 已安裝到 Driver Store：
    - `Google USB Driver`（`android_winusb.inf`）
    - `Silicon Labs CP210x`（`silabser.inf`）
  - `FTDI` 與 `CH340/CH341` 已記錄為後續優先官方來源策略；若你插上對應裝置，我可以再依 VID/PID 精準補裝

---

## 後續新增規則

之後你每提一個要安裝的環境，我都會補進這份文件，至少包含：

- 你要裝的是什麼
- 適用平台
- 官方來源
- 最新穩定版的挑選原則
- 與既有環境的相容性檢查
- 安裝後怎麼驗證
- 之後重裝時要注意的坑
