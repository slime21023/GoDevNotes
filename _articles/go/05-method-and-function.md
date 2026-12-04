---
layout: post
title: "Go 方法與函數"
topic: Go
date: 2026-12-04 14:00:00 +0800
tags: ['syntax']
summary: "Go Method and Function"
---

## 函數 `func`

### 基本定義

```go
func add(a int, b int) int {
    return a + b
}

result := add(1, 2) // 3
```

- 相鄰參數型別相同時，可合併書寫：`func add(a, b int) int`
- 沒有回傳值時，省略回傳型別
- 函數名稱首字母大寫才能被其他套件呼叫

```go
func greet(name string) {
    fmt.Println("Hello,", name)
}
```

### 多個回傳值

Go 的函數可以回傳多個值，最常見的用途是同時回傳結果與錯誤。

```go
func divide(a, b float64) (float64, error) {
    if b == 0 {
        return 0, errors.New("除數不能為 0")
    }
    return a / b, nil
}

result, err := divide(10, 2)
if err != nil {
    fmt.Println("錯誤:", err)
    return
}
fmt.Println(result) // 5
```

- 不需要的回傳值用 `_` 忽略：`result, _ := divide(10, 2)`
- 慣例：`error` 放在最後一個回傳值
- 呼叫端要先檢查 `err`，再使用結果

### 具名回傳值

回傳值可以先命名，函數內視為已宣告的變數，`return` 可省略內容。

```go
func rectangle(w, h int) (area, perimeter int) {
    area = w * h
    perimeter = 2 * (w + h)
    return // 自動回傳 area 與 perimeter
}
```

- 適合用來說明回傳值的意義
- 函數較長時，建議明確寫出 `return 值`，避免難以閱讀

### 可變參數

使用 `...` 接收不定數量的參數，函數內會視為切片。

```go
func sum(nums ...int) int {
    total := 0
    for _, n := range nums {
        total += n
    }
    return total
}

sum(1, 2, 3)       // 6
sum()              // 0

list := []int{4, 5, 6}
sum(list...)       // 15，用 ... 展開切片
```

- 可變參數必須是最後一個參數

### 函數是值

函數可以賦值給變數，也能當作參數傳遞。

```go
func apply(n int, f func(int) int) int {
    return f(n)
}

func double(x int) int {
    return x * 2
}

fmt.Println(apply(5, double)) // 10
```

### 匿名函數與閉包

沒有名稱的函數稱為匿名函數，可以直接定義並使用。

```go
// 定義後立即呼叫
func() {
    fmt.Println("Hello")
}()

// 賦值給變數
square := func(x int) int {
    return x * x
}
fmt.Println(square(4)) // 16
```

匿名函數能使用外層的變數，這種特性稱為閉包（closure）。

```go
func counter() func() int {
    count := 0
    return func() int {
        count++ // 使用外層的 count
        return count
    }
}

next := counter()
fmt.Println(next()) // 1
fmt.Println(next()) // 2
fmt.Println(next()) // 3
```

### 參數傳遞是「複製」

Go 的參數一律是傳值（複製一份）。要修改外面的變數，需要傳入指標。

```go
func addOne(n int) {
    n++ // 只修改複本
}

func addOnePtr(n *int) {
    *n++ // 修改原本的變數
}

x := 1
addOne(x)
fmt.Println(x) // 1

addOnePtr(&x)
fmt.Println(x) // 2
```

- 切片、map、channel 傳入後，函數內修改其內容會影響原本的資料，因為它們內部帶有指向資料的參考
- 初學時先記住「基本型別與結構是複製」即可

### `init` 與 `main`

- `main()`：程式的進入點，只能在 `package main` 中定義
- `init()`：套件載入時自動執行，不能被呼叫（詳見〈Package 與 Module〉）

## 方法 `method`

方法是「綁定到某個型別」的函數，寫法是在函數名稱前加上**接收者（receiver）**。

### 基本定義

```go
type Rectangle struct {
    Width  float64
    Height float64
}

// (r Rectangle) 是接收者
func (r Rectangle) Area() float64 {
    return r.Width * r.Height
}

rect := Rectangle{Width: 3, Height: 4}
fmt.Println(rect.Area()) // 12，用 . 呼叫方法
```

### 函數與方法的差異

```go
// 函數：把資料當參數傳入
func area(r Rectangle) float64 {
    return r.Width * r.Height
}

area(rect)

// 方法：資料是接收者，用 . 呼叫
rect.Area()
```

| 項目 | 函數 | 方法 |
| --- | --- | --- |
| 宣告 | `func name(...)` | `func (r Type) name(...)` |
| 呼叫 | `name(x)` | `x.name()` |
| 綁定型別 | 否 | 是 |
| 命名衝突 | 同套件內不能重複 | 不同型別可有同名方法 |

### 值接收者與指標接收者

```go
// 值接收者：操作的是複本，不會修改原本的結構
func (r Rectangle) Area() float64 {
    return r.Width * r.Height
}

// 指標接收者：可以修改原本的結構
func (r *Rectangle) Scale(n float64) {
    r.Width *= n
    r.Height *= n
}

rect := Rectangle{Width: 3, Height: 4}
rect.Scale(2)
fmt.Println(rect.Width, rect.Height) // 6 8
```

| 接收者 | 寫法 | 適用情況 |
| --- | --- | --- |
| 值接收者 | `(r Rectangle)` | 只讀取資料、型別很小 |
| 指標接收者 | `(r *Rectangle)` | 需要修改資料、結構較大 |

- 即使 `rect` 不是指標，也可以直接呼叫指標接收者的方法，Go 會自動轉換（`rect.Scale(2)` 等同 `(&rect).Scale(2)`）
- 同一個型別的接收者種類盡量統一，不要混用

### 為自訂型別定義方法

不只結構，任何自己定義的型別都可以有方法。

```go
type Celsius float64

func (c Celsius) ToFahrenheit() float64 {
    return float64(c)*9/5 + 32
}

temp := Celsius(100)
fmt.Println(temp.ToFahrenheit()) // 212
```

- 只能為「同一個套件內」定義的型別加方法
- 不能直接為 `int`、`string` 等內建型別加方法，需先用 `type` 定義新型別

### 方法的 `String()`

為型別實作 `String() string`，`fmt` 在輸出時會自動使用它。

```go
type User struct {
    Name string
    Age  int
}

func (u User) String() string {
    return fmt.Sprintf("%s (%d 歲)", u.Name, u.Age)
}

u := User{Name: "Alice", Age: 20}
fmt.Println(u) // Alice (20 歲)
```

## 建構函數慣例

Go 沒有建構子，慣例是寫一個名為 `NewXxx` 的函數來建立並回傳結構。

```go
type Server struct {
    Host string
    Port int
}

func NewServer(host string, port int) *Server {
    return &Server{Host: host, Port: port}
}

s := NewServer("localhost", 8080)
```

- 可以在建立時設定預設值或驗證參數
- 若可能失敗，回傳 `(*Server, error)`

## 函數與方法的使用時機

| 情況 | 建議 |
| --- | --- |
| 邏輯屬於某個型別、需要使用其內部資料 | 方法 |
| 獨立的工具功能、不依賴特定型別 | 函數 |
| 需要修改型別本身的資料 | 指標接收者的方法 |
| 建立型別的實例 | `NewXxx` 函數 |

## 最佳實踐

- **函數保持簡短，只做一件事**
  - 過長時拆成多個小函數
- **函數名稱使用動詞或動詞片語**
  - 如 `parseConfig`、`sendEmail`
  - 回傳布林的函數可用 `is`、`has` 開頭：`isValid`
- **錯誤放在最後一個回傳值，並且一定要檢查**
  - 不要用 `_` 輕易忽略 `error`
- **參數不要過多**
  - 超過 4 到 5 個時，考慮用結構整合
- **具名回傳值僅用於短函數**
  - 長函數明確寫出 `return` 內容，較易閱讀
- **接收者名稱簡短且一致**
  - 使用型別名稱的第一個字母，如 `r` 代表 `Rectangle`
  - 不要使用 `this` 或 `self`
- **同一型別統一接收者種類**
  - 只要有一個方法需要指標接收者，通常全部都用指標接收者
- **用 `NewXxx` 建立結構**
  - 讓初始化邏輯集中在一處
- **用 `defer` 釋放資源**
  - 開啟檔案、鎖定後立刻 `defer` 關閉或解鎖
