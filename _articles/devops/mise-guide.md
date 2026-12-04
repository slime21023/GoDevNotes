---
layout: post
title: "mise（mise-en-place）使用指南"
topic: DevOps
date: 2026-12-04 11:41:00 +0800
tags: [mise, devops, cli, workflow]
summary: "介紹 mise 的核心特性、基本使用方式與常見實務應用場景，統一管理語言版本、環境變數與專案任務。"
---

在日常開發中，我們經常需要在不同專案間切換 Python、Go、Node.js 或 Rust 的版本，同時還要管理 `.env` 環境變數與專案建置腳本。過去這往往需要混用 `pyenv` / `nvm` / `asdf`、`direnv` 與 `Makefile` 等多套工具。

**mise**（全名 `mise-en-place`，法文意為「各就各位」）是一套以 Rust 編寫的現代化開發環境管理工具，將「**工具版本管理 + 環境變數管理 + 任務執行器**」整合進單一執行檔與設定檔 `mise.toml` 中。


## 核心特性

### 1. 三合一整合：工具鏈、環境變數與任務

| 功能面向 | 傳統工具 | mise 對應機制 |
| :--- | :--- | :--- |
| **語言與 CLI 版本管理** | `asdf`、`nvm`、`pyenv`、`rustup` | `[tools]` 區塊 |
| **專案級環境變數** | `direnv`、手動 `source .env` | `[env]` 區塊 |
| **專案腳本與任務** | `Makefile`、`just`、`package.json scripts` | `[tasks]` 區塊 |

### 2. 極快效能與無痛 PATH 切換

不同於傳統依賴大量 wrapper shims 的版本管理工具，mise 使用 Rust 原生編譯，並透過 `mise activate` 直接動態調整 shell 的 `PATH` 與環境變數，執行指令幾乎沒有額外延遲。

### 3. 豐富的多生態系 Backend 支援

除了常見的 `python`、`go`、`node`、`rust` 等核心語言外，mise 還支援多種套件來源後端（Backends），可直接把各種開發工具納入專案版本控管：

- `cargo:`（從 crates.io 安裝 Rust CLI，例如 `cargo:rustyll`）
- `npm:` / `pypi:`（直接安裝隔離的 Node / Python CLI 工具）
- `github:` / `aqua:`（直接下載 GitHub Releases 的 prebuilt binary）

### 4. 跨平台一致性

支援 macOS、Linux 與 Windows（包含 PowerShell `pwsh`、CMD 與 Git Bash），讓跨作業系統的團隊能共用同一份 `mise.toml`。


## 基本使用方式

### 1. 常用指令速查

```bash
# 在當前目錄綁定工具版本（會自動寫入 mise.toml 並安裝）
mise use python@3.12 uv@latest

# 查詢遠端可用版本
mise ls-remote go

# 依據目前目錄的 mise.toml 安裝所有缺少的工具
mise install

# 查看目前已安裝與啟用的工具版本
mise ls

# 執行定義在 mise.toml 中的任務
mise run build

# 診斷環境與 PATH 設定是否正常
mise doctor
```

### 2. `mise.toml` 設定檔結構

一份完整的專案 `mise.toml` 通常包含 `[tools]`、`[env]` 與 `[tasks]` 三個區段：

```toml
[tools]
go = "1.23"
python = "3.12"
"cargo:rustyll" = "latest"

[env]
APP_ENV = "development"
_.file = ".env"  # 自動載入專案根目錄的 .env 檔案

[tasks.dev]
description = "啟動本機技術筆記預覽伺服器"
run = "rustyll serve"

[tasks.build]
description = "清理並建置靜態網站"
run = "rustyll clean && rustyll build"
```

設定完成後，團隊成員進專案目錄，執行 `mise install` 就能取得完全一致的工具版本，並用 `mise run dev` 啟動開發環境。

## 常見應用場景

### 多專案多版本共存

當你同時維護兩個專案：A 專案需要 Python 3.10、B 專案需要 Python 3.12，只要在各自目錄透過 `mise use` 指定版本，切換資料夾時 shell 會自動切換對應的執行檔，不再有全域版本衝突。

### 統一管理非語言類的開發工具

除了程式語言本身，專案常會依賴特定 CLI 工具（例如本技術部落格使用的 `cargo:rustyll`，或 `jq`、`ripgrep`、`golangci-lint`）。透過 mise 的 `cargo:`、`aqua:` 或 `github:` 後端，可以一併鎖定這些工具版本，避免「我本機指令跑得過、你那邊卻沒有這個參數」的問題。

### 取代零散腳本與對齊 CI/CD

將常用的測試、Lint、建置指令寫進 `[tasks]` 後，無論是新人上手或 CI/CD pipeline（如 GitHub Actions 官方提供的 `jdx/mise-action`），都能直接執行同一套 `mise run build` 與 `mise run test`，減少本機與 CI 環境的落差。


## 總結

`mise` 以極低的學習成本與統一的 `mise.toml` 介面，解決了跨語言版本切換、環境變數管理與專案指令標準化三大痛點。無論是個人技術筆記庫，還是多人協作的微服務專案，都非常適合作為開發環境的單一入口。
