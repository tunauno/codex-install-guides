# 可勾選安裝目錄

這份文件是給之後安裝前快速勾選用的。
真正的安裝規則、版本策略、驗證方式，仍以 [INSTALL_ENV_GUIDE.md](D:/codex/INSTALL_ENV_GUIDE.md) 為準。

## 使用方式

之後若你要我安裝環境，我應先：

1. 讀這份可勾選安裝目錄
2. 列出你可選的項目
3. 讓你只挑這次真的要裝的內容
4. 再去讀 `INSTALL_ENV_GUIDE.md` 依照最新、穩定、相容原則執行安裝

## 勾選規則

- `[x]` 代表這次要安裝
- `[ ]` 代表這次不要安裝
- `default: true` 代表常見情況下可預設推薦
- `depends_on` 代表相依項，若選了該項，應提醒或連帶安裝
- `group` 代表分類，方便一次選整組

## 安裝項目清單

### Base

- [ ] `git`
  - label: Git for Windows
  - group: base
  - default: true
  - depends_on:
  - note: Git 基礎環境

- [ ] `tortoisegit`
  - label: TortoiseGit
  - group: base
  - default: false
  - depends_on: git
  - note: Windows 右鍵 Git 工具

### Editor

- [ ] `vscode`
  - label: Visual Studio Code
  - group: editor
  - default: true
  - depends_on:
  - note: 主要編輯器

- [ ] `vscode_zh_tw`
  - label: VS Code 繁體中文
  - group: editor
  - default: true
  - depends_on: vscode
  - note: VS Code 介面繁中

- [ ] `vscode_python_ext`
  - label: VS Code Python 擴充
  - group: editor
  - default: true
  - depends_on: vscode
  - note: Python 開發支援

- [ ] `vscode_csharp_ext`
  - label: VS Code C# 擴充
  - group: editor
  - default: true
  - depends_on: vscode
  - note: C# 開發支援

- [ ] `vscode_cpp_ext`
  - label: VS Code C/C++ 擴充
  - group: editor
  - default: true
  - depends_on: vscode
  - note: C/C++ 開發支援

### Python

- [ ] `python`
  - label: Python
  - group: python
  - default: true
  - depends_on:
  - note: Python 執行環境

- [ ] `python_paho_mqtt`
  - label: paho-mqtt
  - group: python
  - default: false
  - depends_on: python
  - note: MQTT Python 套件

### DotNet

- [ ] `dotnet_sdk`
  - label: .NET SDK
  - group: dotnet
  - default: false
  - depends_on:
  - note: C# / .NET 開發環境

### Cpp

- [ ] `msvc_build_tools`
  - label: Visual Studio Build Tools C++
  - group: cpp
  - default: false
  - depends_on:
  - note: MSVC、Windows SDK、C++ 編譯工具鏈

### Mobile

- [ ] `android_studio`
  - label: Android Studio
  - group: mobile
  - default: false
  - depends_on:
  - note: Android IDE 與 Android toolchain 基底

- [ ] `flutter`
  - label: Flutter
  - group: mobile
  - default: false
  - depends_on: android_studio
  - note: Flutter SDK

- [ ] `android_emulator`
  - label: Android Emulator
  - group: mobile
  - default: false
  - depends_on: android_studio
  - note: Android 模擬器與 AVD

### Embedded

- [ ] `arduino_ide`
  - label: Arduino IDE 2
  - group: embedded
  - default: false
  - depends_on:
  - note: Arduino 2.x 開發環境

- [ ] `esp32_core_v1`
  - label: ESP32 Core 1.x
  - group: embedded
  - default: false
  - depends_on: arduino_ide
  - note: 固定使用 ESP32 Arduino Core 1.x 最新穩定版

### Drivers

- [ ] `google_usb_driver`
  - label: Google USB Driver
  - group: drivers
  - default: false
  - depends_on: android_studio
  - note: Android 裝置 USB 驅動

- [ ] `cp210x_driver`
  - label: Silicon Labs CP210x Driver
  - group: drivers
  - default: false
  - depends_on:
  - note: 常見 ESP32 / UART 晶片驅動

- [ ] `ftdi_driver`
  - label: FTDI Driver
  - group: drivers
  - default: false
  - depends_on:
  - note: FTDI USB-UART 驅動

- [ ] `ch340_driver`
  - label: CH340 / CH341 Driver
  - group: drivers
  - default: false
  - depends_on:
  - note: 常見 Arduino / ESP 開發板 USB-UART 驅動

## 常用安裝組合

### Python 開發

- [ ] `profile_python_dev`
  - includes: vscode, vscode_zh_tw, vscode_python_ext, python

### C# 開發

- [ ] `profile_csharp_dev`
  - includes: vscode, vscode_zh_tw, vscode_csharp_ext, dotnet_sdk

### C/C++ 開發

- [ ] `profile_cpp_dev`
  - includes: vscode, vscode_zh_tw, vscode_cpp_ext, msvc_build_tools

### Flutter 開發

- [ ] `profile_flutter_dev`
  - includes: vscode, vscode_zh_tw, android_studio, flutter, android_emulator

### Arduino ESP32 開發

- [ ] `profile_arduino_esp32`
  - includes: arduino_ide, esp32_core_v1, cp210x_driver, ch340_driver

## 之後的使用指示

之後如果我要執行安裝，應優先這樣回應：

1. 先參考 [INSTALL_CATALOG.md](D:/codex/INSTALL_CATALOG.md)
2. 依照分類或安裝組合列出可勾選項目
3. 等使用者選好後，再參考 [INSTALL_ENV_GUIDE.md](D:/codex/INSTALL_ENV_GUIDE.md) 執行安裝
4. 若使用者只說一個大目標，例如「我要 Flutter 開發環境」，可優先推薦對應 profile
5. 若某項依賴未被勾選，需先提醒再安裝
