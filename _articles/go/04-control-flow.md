---
layout: post
title: "Go 控制流程"
topic: Go
date: 2026-12-04 14:00:00 +0800
tags: ['syntax']
summary: "Go Control Flow"
---

Go 的控制流程比其他語言精簡：只有 `if`、`for`、`switch` 三種主要結構，沒有 `while` 與 `do-while`，條件也不需要加括號。

## `if` 條件判斷

### 基本寫法

```go
age := 20

if age >= 18 {
    fmt.Println("成年")
} else if age >= 12 {
    fmt.Println("青少年")
} else {
    fmt.Println("兒童")
}
```

- 條件不需要括號 `()`
- 大括號 `{}` 一定要有，且左大括號必須與 `if` 在同一行
- 條件必須是 `bool`，不能用數字或字串代替

```go
n := 1
// if n { }      // 錯誤：n 不是 bool
if n != 0 { }    // 正確
```

### 帶有初始化語句的 `if`

可以在條件前先執行一段簡短的敘述，用 `;` 分隔。該變數的作用域僅限於 `if` 區塊（含 `else`）。

```go
if n, err := strconv.Atoi("123"); err != nil {
    fmt.Println("轉換失敗:", err)
} else {
    fmt.Println("數字:", n)
}
// n 與 err 在這裡已不存在
```

這是 Go 處理錯誤時非常常見的寫法。

### 提早返回

Go 習慣先處理錯誤或例外情況並提早返回，避免過多的巢狀。

```go
// 不好：巢狀過深
func process(n int) {
    if n > 0 {
        // 主要邏輯
    } else {
        return
    }
}

// 好：先處理例外
func process(n int) {
    if n <= 0 {
        return
    }
    // 主要邏輯
}
```

## `for` 迴圈

Go 只有 `for` 一種迴圈關鍵字，但有多種寫法。

### 標準三段式

```go
for i := 0; i < 5; i++ {
    fmt.Println(i) // 0 1 2 3 4
}
```

三段分別是：初始化、條件、後置動作。

### 只有條件（相當於 `while`）

```go
n := 1
for n < 100 {
    n *= 2
}
```

### 無窮迴圈

```go
for {
    // 一直執行，直到 break 或 return
}
```

### `for range` 走訪

用來走訪陣列、切片、字串、map 與 channel。

```go
nums := []int{10, 20, 30}

// 取得索引與值
for i, v := range nums {
    fmt.Println(i, v)
}

// 只要值，用 _ 忽略索引
for _, v := range nums {
    fmt.Println(v)
}

// 只要索引
for i := range nums {
    fmt.Println(i)
}
```

走訪 map 與字串：

```go
ages := map[string]int{"Alice": 20, "Bob": 25}
for name, age := range ages {
    fmt.Println(name, age) // map 的走訪順序不固定
}

for i, r := range "Go語言" {
    fmt.Println(i, string(r)) // r 是 rune，一次一個字元
}
```

走訪整數（Go 1.22 起）：

```go
for i := range 3 {
    fmt.Println(i) // 0 1 2
}
```

### `break` 與 `continue`

- `break`：結束整個迴圈
- `continue`：跳過本次，進入下一次迴圈

```go
for i := 0; i < 10; i++ {
    if i%2 == 0 {
        continue // 跳過偶數
    }
    if i > 7 {
        break // 超過 7 就結束
    }
    fmt.Println(i) // 1 3 5 7
}
```

### 標籤（label）

在巢狀迴圈中，可用標籤指定要跳出或繼續哪一層迴圈。

```go
outer:
for i := 0; i < 3; i++ {
    for j := 0; j < 3; j++ {
        if j == 2 {
            continue outer // 回到外層迴圈的下一次
        }
        if i == 2 {
            break outer // 直接結束外層迴圈
        }
        fmt.Println(i, j)
    }
}
```

標籤比較少用，過於複雜時建議把迴圈拆成函式。

## `switch` 分支

### 基本寫法

```go
day := 3

switch day {
case 1:
    fmt.Println("星期一")
case 2:
    fmt.Println("星期二")
case 3:
    fmt.Println("星期三")
default:
    fmt.Println("其他")
}
```

- 每個 `case` 執行完會自動結束，**不需要寫 `break`**
- `default` 處理其他情況，可省略

### 多個值共用一個 `case`

```go
switch day {
case 6, 7:
    fmt.Println("週末")
default:
    fmt.Println("平日")
}
```

### 沒有表達式的 `switch`

`switch` 後面可以省略值，每個 `case` 寫成條件式，用來取代一長串的 `if-else if`。

```go
score := 85

switch {
case score >= 90:
    fmt.Println("A")
case score >= 80:
    fmt.Println("B")
case score >= 70:
    fmt.Println("C")
default:
    fmt.Println("不及格")
}
```

條件會由上往下判斷，符合第一個就結束。

### 帶有初始化語句的 `switch`

```go
switch os := runtime.GOOS; os {
case "windows":
    fmt.Println("Windows")
case "linux":
    fmt.Println("Linux")
default:
    fmt.Println(os)
}
```

## `defer`

`defer` 會把函式呼叫延後到「所在函式結束前」才執行，常用於釋放資源。

```go
func readFile() {
    f, err := os.Open("data.txt")
    if err != nil {
        return
    }
    defer f.Close() // 函式結束時自動關閉

    // 處理檔案...
}
```

- 多個 `defer` 依「後進先出」的順序執行

```go
func main() {
    defer fmt.Println("1")
    defer fmt.Println("2")
    defer fmt.Println("3")
    // 輸出：3 2 1
}
```

- `defer` 的參數在宣告當下就會計算

## 常見比較

| 需求 | 寫法 |
| --- | --- |
| 條件判斷 | `if`、`else if`、`else` |
| 固定次數迴圈 | `for i := 0; i < n; i++` |
| 條件迴圈（while） | `for 條件 { }` |
| 無窮迴圈 | `for { }` |
| 走訪集合 | `for i, v := range x` |
| 多重分支 | `switch` |
| 離開迴圈 | `break` |
| 跳過本次迴圈 | `continue` |
| 延後執行 | `defer` |

## 最佳實踐

- **先處理例外，提早返回**
  - 減少巢狀，讓主要邏輯保持在最外層
- **善用 `if` 的初始化語句**
  - 縮小變數作用域，特別適合搭配錯誤處理
- **分支較多時使用 `switch`**
  - 比一長串 `if-else if` 更清楚
  - 沒有表達式的 `switch` 可處理範圍判斷
- **不需要在 `case` 裡寫 `break`**
  - Go 預設不會穿透，不用像 C 語言那樣加 `break`
- **不用的索引或值用 `_` 忽略**
  - 如 `for _, v := range nums`
- **避免過深的巢狀迴圈與標籤**
  - 複雜時將內層邏輯抽成函式
- **用 `defer` 釋放資源**
  - 在取得資源後立刻 `defer`，避免遺漏
- **走訪 map 時不要依賴順序**
  - 需要固定順序時，先把鍵排序再走訪
