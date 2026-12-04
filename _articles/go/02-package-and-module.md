---
layout: post
title: "Go Package 與 Module"
topic: Go
date: 2026-12-04 11:00:00 +0800
tags: ['syntax']
summary: "Go 包與模組"
---

## Package 與 Module 的關係

| 概念 | 說明 |
| --- | --- |
| Package（套件） | 同一個目錄下的 `.go` 檔案組成一個 package，是程式碼組織與編譯的基本單位 |
| Module（模組） | 一組 package 的集合，以 `go.mod` 定義，是版本管理與發佈的單位 |

- 一個 module 可包含多個 package
- 一個目錄只能有一個 package（測試檔的 `_test` 套件除外）
- module 根目錄一定有 `go.mod`

## Package

### 宣告與匯入

每個 `.go` 檔案開頭都要以 `package` 宣告所屬套件。

```go
// 檔案：mathutil/add.go
package mathutil

func Add(a, b int) int {
    return a + b
}
```

```go
// 匯入單一套件
import "fmt"

// 匯入多個套件
import (
    "fmt"
    "os"

    "example.com/myapp/mathutil"
)
```

### 可見性

Go 沒有 `public`、`private` 關鍵字，由識別字的**首字母大小寫**決定：

- 大寫開頭（如 `Add`）：匯出，其他套件可使用
- 小寫開頭（如 `helper`）：未匯出，僅同一個套件內可使用

### `main` 套件

- `package main` 代表可執行程式，必須包含 `func main()`
- 其他名稱的 package 是函式庫，不能直接執行

### 匯入的變化寫法

```go
import (
    str "strings"              // 別名
    . "fmt"                    // 省略前綴（不建議）
    _ "github.com/lib/pq"      // 只執行 init()，不使用其內容
)
```

### `init` 函式

- 每個檔案可定義多個 `func init()`，沒有參數與回傳值
- 在套件被匯入、變數初始化之後，`main` 之前自動執行
- 不能被手動呼叫
- 執行順序：依賴的套件 → 套件層級變數 → `init()` → `main()`

## Module

### 建立 module

```bash
go mod init example.com/myapp
```

產生的 `go.mod`：

```
module example.com/myapp

go 1.23

require github.com/google/uuid v1.6.0
```

- module 路徑通常是程式碼倉庫位址，例如 `github.com/user/repo`
- 該路徑同時是 module 內所有 package 的匯入路徑前綴

### 常用指令

| 指令 | 說明 |
| --- | --- |
| `go mod init <path>` | 初始化 module |
| `go get <pkg>@<version>` | 新增或升級依賴 |
| `go mod tidy` | 補上缺少的依賴、移除未使用的依賴 |
| `go mod download` | 下載依賴到本機快取 |
| `go mod vendor` | 將依賴複製到 `vendor/` 目錄 |
| `go mod why <pkg>` | 說明為什麼需要某個依賴 |
| `go list -m all` | 列出所有依賴 |

### go.mod 與 go.sum

- `go.mod`：記錄 module 路徑、Go 版本與依賴
- `go.sum`：記錄依賴的雜湊值，用來驗證完整性
- 兩者都應提交到版本控制

### 版本管理

- 版本遵循語意化版本（Semantic Versioning）：`v主版本.次版本.修訂版本`
- 主版本 v2 以上，module 路徑要加上 `/v2` 後綴：`github.com/user/repo/v2`
- `replace` 可替換依賴來源，方便本機開發或使用 fork：

```
replace example.com/lib => ../lib
```

## 專案結構組織

### 小型專案

```
myapp/
├── go.mod
├── main.go
└── util.go
```

### 一般應用程式

```
myapp/
├── go.mod
├── cmd/
│   ├── server/
│   │   └── main.go
│   └── cli/
│       └── main.go
├── internal/
│   ├── config/
│   └── service/
├── pkg/
│   └── mathutil/
└── README.md
```

| 目錄 | 說明 |
| --- | --- |
| `cmd/` | 各個可執行程式的入口，每個子目錄一個 `main` 套件 |
| `internal/` | 私有程式碼，只有同一 module（父目錄樹）內可匯入，由編譯器強制限制 |
| `pkg/` | 可供外部專案使用的公開套件（社群慣例，非強制，也有人不採用） |

### `internal` 目錄

- 路徑中含有 `internal` 的 package，只能被其父目錄之下的程式碼匯入
- 例如 `myapp/internal/config` 只能被 `myapp/...` 內的 package 匯入
- 適合放不想對外承諾相容性的實作細節

## 最佳實踐

- **套件名稱簡短、小寫、單一單字**
  - 如 `config`、`mathutil`，不用底線或駝峰式
  - 避免 `util`、`common`、`base` 這類沒有意義的名稱
- **套件名稱不要重複前綴**
  - 用 `http.Server`，不用 `http.HTTPServer`
  - 呼叫處會顯示成 `套件名.識別字`，要讀起來通順
- **一個套件只負責一件事**
  - 職責清楚，對外 API 越小越好
  - 預設不匯出，確定需要才改為大寫
- **目錄名稱與套件名稱保持一致**
  - 例外是 `main` 套件與 `v2` 之類的版本後綴目錄
- **避免循環依賴**
  - Go 編譯器禁止 package 互相匯入
  - 發生時，把共用部分抽到第三個套件，或用 interface 解耦
- **善用 `internal/` 保護實作細節**
  - 不確定是否對外公開時，先放進 `internal/`，之後再開放
- **從簡單的結構開始**
  - 不要一開始就套用複雜的目錄結構
  - 隨著專案成長再拆分套件
- **定期執行 `go mod tidy`**
  - 保持 `go.mod`、`go.sum` 乾淨
- **提交 `go.mod` 與 `go.sum`**
  - 確保團隊與 CI 使用相同版本的依賴
- **依賴固定版本，升級要有意識**
  - 用 `go get pkg@version` 明確指定
  - 升級後執行測試再提交


