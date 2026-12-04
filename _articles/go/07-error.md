---
layout: post
title: "Go 錯誤處理"
topic: Go
date: 2026-12-04 14:00:00 +0800
tags: ['syntax']
summary: "Go error"
---

Go 沒有 `try-catch` 例外機制。錯誤就是一個普通的回傳值，由呼叫端明確檢查並處理。

## `error` 型別

`error` 是內建的介面，只有一個方法：

```go
type error interface {
    Error() string
}
```

- 沒有錯誤時，值為 `nil`
- 有錯誤時，非 `nil`，可用 `err.Error()` 取得錯誤訊息

## 基本錯誤處理

函數把 `error` 放在最後一個回傳值，呼叫端立刻檢查。

```go
n, err := strconv.Atoi("abc")
if err != nil {
    fmt.Println("轉換失敗:", err)
    return
}
fmt.Println(n)
```

輸出：`轉換失敗: strconv.Atoi: parsing "abc": invalid syntax`

- 先檢查 `err`，再使用其他回傳值
- 發生錯誤時，其他回傳值通常不可信，不要使用

### 與 `if` 初始化語句搭配

```go
if err := doSomething(); err != nil {
    return err
}
```

## 建立錯誤

### `errors.New`

建立固定訊息的錯誤。

```go
import "errors"

func divide(a, b float64) (float64, error) {
    if b == 0 {
        return 0, errors.New("除數不能為 0")
    }
    return a / b, nil
}
```

### `fmt.Errorf`

建立帶有格式化訊息的錯誤。

```go
func findUser(id int) error {
    return fmt.Errorf("找不到使用者，id=%d", id)
}
```

## 向上回傳與包裝錯誤

### 直接回傳

當前函數不知道如何處理時，直接把錯誤交給呼叫端。

```go
func loadConfig() error {
    data, err := os.ReadFile("config.json")
    if err != nil {
        return err
    }
    // 使用 data...
    return nil
}
```

### 用 `%w` 包裝，加入上下文

只回傳原始錯誤，容易看不出問題出在哪裡。使用 `fmt.Errorf` 搭配 `%w` 加上說明，同時保留原始錯誤。

```go
func loadConfig() error {
    data, err := os.ReadFile("config.json")
    if err != nil {
        return fmt.Errorf("讀取設定檔失敗: %w", err)
    }
    _ = data
    return nil
}
```

錯誤訊息會一層一層累積：

```
啟動伺服器失敗: 讀取設定檔失敗: open config.json: no such file or directory
```

- `%w` 會保留原始錯誤，之後可用 `errors.Is`、`errors.As` 判斷
- `%v` 只會把訊息串進去，無法再取回原始錯誤

## 判斷特定錯誤

### 哨兵錯誤與 `errors.Is`

先定義一個固定的錯誤變數，呼叫端用 `errors.Is` 判斷是否為該錯誤。

```go
var ErrNotFound = errors.New("not found")

func findUser(id int) error {
    return fmt.Errorf("查詢使用者 %d: %w", id, ErrNotFound)
}

err := findUser(1)
if errors.Is(err, ErrNotFound) {
    fmt.Println("使用者不存在")
}
```

- `errors.Is` 會沿著包裝的鏈一路檢查
- 不要用 `err == ErrNotFound`，被包裝後會比對失敗
- 標準函式庫也有現成的，如 `os.ErrNotExist`、`io.EOF`

```go
_, err := os.Open("missing.txt")
if errors.Is(err, os.ErrNotExist) {
    fmt.Println("檔案不存在")
}
```

### 自訂錯誤型別與 `errors.As`

需要攜帶額外資訊時，自己定義型別並實作 `Error()` 方法。

```go
type ValidationError struct {
    Field   string
    Message string
}

func (e *ValidationError) Error() string {
    return fmt.Sprintf("%s: %s", e.Field, e.Message)
}

func validate(age int) error {
    if age < 0 {
        return &ValidationError{Field: "age", Message: "不能為負數"}
    }
    return nil
}
```

用 `errors.As` 取出特定型別的錯誤。

```go
err := validate(-1)

var ve *ValidationError
if errors.As(err, &ve) {
    fmt.Println("欄位:", ve.Field)     // age
    fmt.Println("原因:", ve.Message)   // 不能為負數
}
```

### 兩者的差異

| 函式 | 用途 |
| --- | --- |
| `errors.Is(err, target)` | 判斷錯誤是否「等於」某個特定錯誤值 |
| `errors.As(err, &target)` | 判斷錯誤是否「屬於」某個型別，並取出內容 |

## `defer`、`panic` 與 `recover`

### `panic`

`panic` 會讓程式立即中斷，並開始往上展開呼叫堆疊。

```go
func main() {
    panic("發生嚴重錯誤")
}
```

也會由執行時期錯誤觸發，例如：

```go
arr := []int{1, 2, 3}
_ = arr[5] // panic: index out of range

var m map[string]int
m["a"] = 1 // panic: assignment to entry in nil map
```

### `recover`

在 `defer` 中呼叫 `recover`，可以攔截 `panic`，避免程式整個結束。

```go
func safeRun() {
    defer func() {
        if r := recover(); r != nil {
            fmt.Println("已攔截:", r)
        }
    }()

    panic("出事了")
}

safeRun()
fmt.Println("程式繼續執行")
```

### `error` 與 `panic` 的使用時機

| 情況 | 做法 |
| --- | --- |
| 預期內可能發生的失敗（檔案不存在、輸入錯誤、網路失敗） | 回傳 `error` |
| 程式本身的錯誤（不應該發生的情況） | `panic` |
| 程式啟動時初始化失敗，無法繼續 | `panic` 或結束程式 |

- 一般業務邏輯**不要**用 `panic` 代替 `error`
- 函式庫不要讓 `panic` 洩漏到呼叫端
- `recover` 初學階段知道概念即可，常用於伺服器攔截單一請求的 `panic`

## 常見寫法與問題

### 錯誤只處理一次

不要同時「記錄」又「回傳」同一個錯誤，會造成重複的日誌。

```go
// 不好
if err != nil {
    log.Println(err)
    return err
}

// 好：在底層加上下文後回傳，由最上層統一記錄
if err != nil {
    return fmt.Errorf("讀取失敗: %w", err)
}
```

### 不要忽略錯誤

```go
// 不好
data, _ := os.ReadFile("a.txt")

// 好
data, err := os.ReadFile("a.txt")
if err != nil {
    return err
}
```

只有在確定不需要、或失敗也無妨時，才用 `_` 忽略，並在旁邊註明原因。

### 小心 `nil` 的陷阱

函數回傳 `error` 介面時，要直接回傳 `nil`，不要回傳型別為指標的 `nil` 變數。

```go
// 不好：回傳的 error 不是 nil
func run() error {
    var e *ValidationError // nil 指標
    return e               // 介面不等於 nil！
}

// 好
func run() error {
    return nil
}
```

## 最佳實踐

- **每個會失敗的函數都回傳 `error`，並放在最後**
- **呼叫後立刻檢查 `err`**
  - 先處理錯誤並提早返回，減少巢狀
- **不要忽略錯誤**
  - 必須忽略時用 `_` 並加上註解
- **用 `fmt.Errorf` 與 `%w` 加上上下文**
  - 說明「做什麼時」失敗，方便追查
- **用 `errors.Is` 與 `errors.As` 判斷錯誤**
  - 不要用 `==` 或比對錯誤訊息字串
- **錯誤訊息使用小寫開頭、不加句點**
  - 因為會被串在其他訊息之後，如 `讀取設定檔失敗: ...`
- **錯誤只處理一次**
  - 要嘛回傳，要嘛記錄，不要兩者都做
- **預期內的失敗用 `error`，`panic` 留給不應發生的情況**
- **對外提供的錯誤用公開變數或型別**
  - 如 `ErrNotFound`，讓呼叫端能判斷
