---
layout: post
title: "Go 介面"
topic: Go
date: 2026-12-04 14:00:00 +0800
tags: ['syntax']
summary: "Go interface"
---

介面（interface）定義「一組行為」，也就是一組方法的集合。任何型別只要實作了這些方法，就自動符合該介面，**不需要明確宣告**。

## 基本概念

### 定義介面

```go
type Shape interface {
    Area() float64
    Perimeter() float64
}
```

- 介面只描述「能做什麼」，不描述「資料長什麼樣子」
- 介面裡只有方法簽名，沒有實作

### 實作介面

Go 的介面是**隱式實作**：型別只要擁有介面要求的所有方法，就算實作了該介面，不需要 `implements` 之類的關鍵字。

```go
type Rectangle struct {
    Width, Height float64
}

func (r Rectangle) Area() float64 {
    return r.Width * r.Height
}

func (r Rectangle) Perimeter() float64 {
    return 2 * (r.Width + r.Height)
}

type Circle struct {
    Radius float64
}

func (c Circle) Area() float64 {
    return math.Pi * c.Radius * c.Radius
}

func (c Circle) Perimeter() float64 {
    return 2 * math.Pi * c.Radius
}
```

`Rectangle` 與 `Circle` 都擁有 `Area` 與 `Perimeter`，所以都符合 `Shape`。

### 使用介面

```go
func printInfo(s Shape) {
    fmt.Println("面積:", s.Area())
    fmt.Println("周長:", s.Perimeter())
}

printInfo(Rectangle{Width: 3, Height: 4})
printInfo(Circle{Radius: 5})
```

函數只依賴 `Shape`，不需要知道實際是哪種圖形，這就是**多型**。

### 介面型別的變數

```go
var s Shape

s = Rectangle{Width: 3, Height: 4}
fmt.Println(s.Area()) // 12

s = Circle{Radius: 1}
fmt.Println(s.Area()) // 3.14159...
```

同一個變數可以在不同時間存放不同的實作。

## 指標接收者與介面

方法使用指標接收者時，只有「指標」才算實作介面。

```go
type Dog struct{ Name string }

func (d *Dog) Speak() string {
    return d.Name + " 汪汪"
}

type Speaker interface {
    Speak() string
}

var s Speaker

// s = Dog{Name: "Lucky"}  // 編譯錯誤：Dog 沒有實作 Speaker
s = &Dog{Name: "Lucky"}    // 正確：*Dog 才有 Speak 方法
```

| 接收者 | 值 `T` 是否實作 | 指標 `*T` 是否實作 |
| --- | --- | --- |
| `func (t T) Method()` | 是 | 是 |
| `func (t *T) Method()` | 否 | 是 |

## 常見的標準函式庫介面

### `fmt.Stringer`

```go
type Stringer interface {
    String() string
}
```

實作 `String()` 後，`fmt.Println` 會自動使用。

```go
type User struct {
    Name string
    Age  int
}

func (u User) String() string {
    return fmt.Sprintf("%s (%d 歲)", u.Name, u.Age)
}

fmt.Println(User{"Alice", 20}) // Alice (20 歲)
```

### `error`

```go
type error interface {
    Error() string
}
```

任何有 `Error() string` 方法的型別都是 `error`，詳見〈錯誤處理〉一章。

### `io.Reader` 與 `io.Writer`

```go
type Reader interface {
    Read(p []byte) (n int, err error)
}

type Writer interface {
    Write(p []byte) (n int, err error)
}
```

檔案、網路連線、字串緩衝區都實作了它們，所以同一份程式碼可以處理不同來源。

```go
func save(w io.Writer, text string) {
    fmt.Fprintln(w, text)
}

save(os.Stdout, "輸出到螢幕")

f, _ := os.Create("out.txt")
defer f.Close()
save(f, "寫入檔案")
```

## 空介面與 `any`

沒有任何方法的介面稱為空介面，**所有型別**都符合它。`any` 是 `interface{}` 的別名。

```go
var v any

v = 42
v = "hello"
v = []int{1, 2, 3}
```

常見於需要接收任意型別的地方，如 `fmt.Println(a ...any)`。

- 空介面失去了型別資訊，使用時需要轉回具體型別
- 能用具體型別或自訂介面時，盡量避免使用 `any`

## 型別斷言與型別判斷

### 型別斷言

從介面取回具體型別。

```go
var v any = "hello"

s := v.(string) // 斷言為 string
fmt.Println(s)

// n := v.(int) // panic：v 不是 int
```

建議使用「逗號 ok」寫法，避免 `panic`。

```go
n, ok := v.(int)
if !ok {
    fmt.Println("不是 int")
} else {
    fmt.Println(n)
}
```

### 型別 `switch`

依實際型別執行不同的處理。

```go
func describe(v any) {
    switch x := v.(type) {
    case int:
        fmt.Println("整數:", x)
    case string:
        fmt.Println("字串:", x)
    case bool:
        fmt.Println("布林:", x)
    case []int:
        fmt.Println("整數切片，長度", len(x))
    default:
        fmt.Printf("其他型別: %T\n", x)
    }
}

describe(42)
describe("Go")
describe(3.14)
```

### 判斷是否實作了某介面

```go
func tryString(v any) {
    if s, ok := v.(fmt.Stringer); ok {
        fmt.Println("Stringer:", s.String())
    }
}
```

## 介面的組合

介面可以內嵌其他介面，組成更大的介面。

```go
type Reader interface {
    Read() string
}

type Writer interface {
    Write(s string)
}

type ReadWriter interface {
    Reader
    Writer
}
```

標準函式庫的 `io.ReadWriter` 就是這樣定義的。

## 介面的 `nil`

介面變數內部包含「型別」與「值」兩部分，只有兩者都是 `nil` 時，介面才等於 `nil`。

```go
var s Shape
fmt.Println(s == nil) // true，沒有存放任何東西

// 呼叫方法會 panic
// s.Area() // panic: nil pointer dereference
```

小心下列陷阱：

```go
type MyErr struct{}

func (e *MyErr) Error() string { return "my error" }

func run() error {
    var e *MyErr // nil 指標
    return e     // 介面有型別（*MyErr），所以不等於 nil
}

fmt.Println(run() == nil) // false！
```

- 函數要回傳「沒有錯誤」時，直接寫 `return nil`
- 不要把值為 `nil` 的具體指標賦值給介面後回傳

## 實際範例：依賴介面，方便替換與測試

```go
// 定義需要的行為
type Notifier interface {
    Send(msg string) error
}

// 實作一：Email
type EmailNotifier struct{}

func (EmailNotifier) Send(msg string) error {
    fmt.Println("寄送 Email:", msg)
    return nil
}

// 實作二：用於測試的假物件
type FakeNotifier struct {
    Sent []string
}

func (f *FakeNotifier) Send(msg string) error {
    f.Sent = append(f.Sent, msg)
    return nil
}

// 業務邏輯只依賴介面
func registerUser(n Notifier, name string) error {
    return n.Send("歡迎 " + name)
}

registerUser(EmailNotifier{}, "Alice")

fake := &FakeNotifier{}
registerUser(fake, "Bob")
fmt.Println(fake.Sent) // [歡迎 Bob]
```

要更換實作或撰寫測試時，不需要修改 `registerUser`。

## 常見問題

| 問題 | 原因與解法 |
| --- | --- |
| 型別沒有實作介面（編譯錯誤） | 檢查方法名稱、參數、回傳值是否完全一致，以及是否該用指標 |
| 值型別無法賦值給介面 | 方法使用了指標接收者，改傳指標 |
| 型別斷言 `panic` | 改用 `v, ok := x.(T)` |
| 介面回傳值不等於 `nil` | 回傳了值為 `nil` 的具體指標，改為直接 `return nil` |
| 用了 `any` 後型別資訊遺失 | 改用具體型別或自訂介面 |

## 最佳實踐

- **介面越小越好**
  - 一到三個方法最理想，如 `io.Reader` 只有一個方法
  - 小介面容易被實作，也容易組合
- **在「使用端」定義介面**
  - 由呼叫者根據自己的需求定義，而不是由實作者預先定義
- **接受介面，回傳具體型別**
  - 參數用介面增加彈性，回傳值用具體型別讓呼叫端取得完整功能
- **不要事先設計介面**
  - 出現第二個實作或需要替換、測試時，再抽出介面
- **介面名稱常以 `-er` 結尾**
  - 如 `Reader`、`Writer`、`Stringer`
  - 單一方法的介面，用方法名稱加 `-er`
- **避免濫用 `any`**
  - 會失去編譯期的型別檢查
- **型別斷言用逗號 ok 寫法**
  - 避免不必要的 `panic`
- **回傳錯誤時，沒有錯誤就直接 `return nil`**
  - 避免介面中的 `nil` 陷阱
