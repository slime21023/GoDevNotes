---
layout: post
title: "Go 變數與常數宣告"
topic: Go
date: 2026-12-04 11:00:00 +0800
tags: ['syntax']
summary: "Go 變數、常數宣告實踐"
---

## 宣告方式

### 變數 `var` 

```go
// 1. 純宣告 (需型別定義，初始化為零值)
var count int       // default: 0
var name  string    // default: ""

// 2. 型別可推導
var port = 8080        // int
var host = "localhost" // string

// 3. var 區塊
var (
    maxConn = 100
    timeout = 5 * time.Second
    isDebug bool
)

// 函數內變數宣告
func Greeting() {
    name := "World!"
    println("Hello", name)
}
```

#### `var` 與 `:=` 的差異

| 項目 | `var` | `:=` |
| --- | --- | --- |
| 可用位置 | 函式內外皆可 | 僅函式內 |
| 指定型別 | 可以 | 只能推導 |
| 宣告不初始化 | 零值 | 必須初始化 |
| 重複宣告 | 同作用域不行 | 至少一個新變數才允許 |


#### 零值

Go 的變數一定會被初始化，沒給值就是零值

| 型別 | 零值 |
| --- | --- |
| `int`、`float64` 等數值型別 | `0` |
| `bool` | `false` |
| `string` | `""`（空字串） |
| 指標、`slice`、`map`、`channel`、`func`、`interface` | `nil` |
| `struct` | 各欄位皆為其型別的零值 |
| 陣列 | 各元素皆為其型別的零值 |


### 常數 `const` 

常數在編譯期就決定，之後不能被修改。

```go
const Pi = 3.14159
const AppName string = "GoDevNotes"

// const 區塊
const (
    StatusOK    = 200
    StatusError = 500
)

Pi = 3.14 // 編譯錯誤：cannot assign to Pi
```

#### 常數的限制

| 項目 | 說明 |
| --- | --- |
| 可用型別 | 只能是布林、數值、字串（以及由它們組成的常數運算結果） |
| 賦值時機 | 必須是編譯期可確定的值，不能用函式執行結果（如 `time.Now()`） |
| 不可使用 `:=` | 常數必須用 `const` 宣告 |
| 不可取址 | 無法對常數使用 `&` |
| slice、map、struct | 不能宣告為常數 |

#### 無型別常數

未指定型別的常數是「無型別常數」，會依使用處自動轉換，比有型別的變數更有彈性。

```go
const x = 10

var a int = x
var b float64 = x // 可以，x 會被視為 float64

const y int = 10
var c float64 = y // 編譯錯誤：型別不符
```

#### `iota`

`iota` 是 `const` 區塊內的計數器，從 0 開始，每多一行就加 1，常用來定義列舉。

```go
const (
    Sunday = iota // 0
    Monday        // 1
    Tuesday       // 2
)

// 搭配運算式
const (
    _  = iota             // 0，用 _ 略過
    KB = 1 << (10 * iota) // 1 << 10
    MB                    // 1 << 20
    GB                    // 1 << 30
)
```

每個新的 `const` 區塊，`iota` 都會重新從 0 開始。


## 最佳實踐

- **函式內優先使用 `:=`**
  - 簡潔，型別由編譯器推導
  - 需要零值或明確指定型別時才用 `var`
- **善用零值，不要多餘初始化**
  - `strings.Builder`、`sync.Mutex`、nil slice 的零值都可直接使用
  - 用 `var items []string`，而不是 `items := []string{}`
- **縮小變數作用域**
  - 在使用處附近才宣告變數
  - 利用 `if err := f(); err != nil` 這類初始化語句，讓變數在區塊結束後消失
- **小心變數遮蔽（shadowing）**
  - 內層作用域的 `:=` 會建立新變數，遮蔽外層同名變數
  - 想修改外層變數時，改用 `=` 賦值
  - 可用 `golangci-lint` 等工具檢查
- **遵守命名慣例**
  - 使用駝峰式（`userName`），不用底線（`user_name`）
  - 首字母大寫對外公開，小寫僅套件內可見
  - 作用域越小，名稱越短（迴圈用 `i`）；套件層級變數則要更具描述性
  - 縮寫保持大小寫一致：`userID`、`HTTPServer`
  - 布林變數用肯定語意：`isReady`、`hasPermission`
  - 不要與內建名稱衝突，如 `len`、`string`、`new`、`error`
- **妥善使用常數**
  - 避免魔術數字，將有意義的值抽成具名常數
  - 相關常數放在同一個 `const` 區塊
  - 列舉搭配自訂型別與 `iota`，增加型別安全
- **避免全域變數**
  - 難以測試與推理，也有並行存取的風險
  - 優先透過參數或結構體欄位傳遞狀態
  - 必須使用時，用 `sync.Mutex` 保護並盡量不要匯出

