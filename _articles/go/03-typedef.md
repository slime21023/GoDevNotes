---
layout: post
title: "Go 型別定義"
topic: Go
date: 2026-12-04 11:00:00 +0800
tags: ['syntax']
summary: "Go type define"
---

## 基本型別

| 分類 | 型別 | 說明 |
| --- | --- | --- |
| 整數 | `int`、`int8`、`int16`、`int32`、`int64` | 有號整數，`int` 大小依平台（通常 64 位元） |
| 無號整數 | `uint`、`uint8`、`uint16`、`uint32`、`uint64` | 只能存非負整數 |
| 浮點數 | `float32`、`float64` | 小數，一般使用 `float64` |
| 布林 | `bool` | `true` 或 `false` |
| 字串 | `string` | 不可變的文字 |
| 位元組 | `byte` | `uint8` 的別名 |
| 字元 | `rune` | `int32` 的別名，代表一個 Unicode 字元 |

```go
var age int = 18
var price float64 = 9.99
var ok bool = true
var name string = "Go"
var ch rune = '中'
```

- 一般情況下，整數用 `int`、小數用 `float64` 即可

## 型別轉換

Go 不會自動轉換型別，必須明確寫出 `型別(值)`。

```go
var i int = 42
var f float64 = float64(i) // int → float64
var u uint = uint(f)       // float64 → uint

// 錯誤：int 與 float64 不能直接運算
// result := i + f

result := float64(i) + f // 正確
```

- 小數轉整數會直接捨去小數部分
- 轉成範圍較小的型別可能溢位，要自行留意

### 字串與數字互轉

不能用 `string(65)` 轉數字，那會得到字元 `"A"`。請使用 `strconv`。

```go
import "strconv"

n, err := strconv.Atoi("123") // 字串 → int
s := strconv.Itoa(456)        // int → 字串
```

## 自訂型別 `type`

使用 `type` 可以為既有型別取新的名字，建立自訂型別。

```go
type Age int
type Name string

var a Age = 18
var n Name = "Alice"
```

- `Age` 與 `int` 是不同的型別，彼此運算前需要轉換
- 好處是讓程式碼語意更清楚，並能為該型別加上方法

```go
var a Age = 18
var b int = 20

// sum := a + b     // 錯誤：型別不同
sum := int(a) + b   // 正確
```

### 型別別名

加上 `=` 是別名，兩者完全相同，不是新型別。

```go
type MyInt = int

var x MyInt = 10
var y int = x // 可以，因為 MyInt 就是 int
```

初學階段先熟悉一般的自訂型別即可，別名較少用到。

## 結構 `struct`

結構把多個欄位組成一個新的型別，用來描述一個「東西」。

### 定義與建立

```go
type User struct {
    Name  string
    Age   int
    Email string
}

// 方式一：指定欄位名稱（建議）
u1 := User{Name: "Alice", Age: 20, Email: "alice@example.com"}

// 方式二：依欄位順序給值（需全部填寫，不建議）
u2 := User{"Bob", 25, "bob@example.com"}

// 方式三：只宣告，欄位為零值
var u3 User
```

### 存取與修改欄位

使用 `.` 存取欄位。

```go
u := User{Name: "Alice", Age: 20}

fmt.Println(u.Name) // Alice
u.Age = 21          // 修改欄位
```

### 欄位的可見性

欄位名稱首字母大寫才能被其他套件存取，小寫則僅限同一套件內使用。

```go
type Account struct {
    Owner   string // 可被其他套件存取
    balance int    // 僅同一套件可存取
}
```

### 巢狀結構

結構的欄位可以是另一個結構。

```go
type Address struct {
    City   string
    Street string
}

type Person struct {
    Name    string
    Address Address
}

p := Person{
    Name:    "Alice",
    Address: Address{City: "Taipei", Street: "Main St."},
}

fmt.Println(p.Address.City) // Taipei
```

### 結構與指標

結構是「值型別」，賦值或傳入函式時會複製一份。若要修改原本的結構，要使用指標。

```go
func birthday(u User) {
    u.Age++ // 只修改複本，不影響原本的 u
}

func birthdayPtr(u *User) {
    u.Age++ // 修改原本的 u
}

u := User{Name: "Alice", Age: 20}
birthday(u)
fmt.Println(u.Age) // 20

birthdayPtr(&u)
fmt.Println(u.Age) // 21
```

- `&u` 取得變數的位址
- 透過指標存取欄位時，Go 會自動解參考，直接寫 `u.Age` 即可

## 結構的方法

可以替自訂型別定義「方法」，寫法是在函式名稱前加上接收者。

```go
type Rectangle struct {
    Width  float64
    Height float64
}

// 值接收者：不會修改原本的結構
func (r Rectangle) Area() float64 {
    return r.Width * r.Height
}

// 指標接收者：可以修改原本的結構
func (r *Rectangle) Scale(n float64) {
    r.Width *= n
    r.Height *= n
}

rect := Rectangle{Width: 3, Height: 4}
fmt.Println(rect.Area()) // 12
rect.Scale(2)
fmt.Println(rect.Area()) // 48
```

- 需要修改結構內容，或結構很大時，用指標接收者
- 只是讀取資料時，用值接收者
- 同一個型別的接收者種類盡量統一

## 常見的集合型別簡介

這裡只列出基本寫法，詳細用法留待後續章節。

```go
// 陣列：長度固定
var arr [3]int = [3]int{1, 2, 3}

// 切片：長度可變，最常用
nums := []int{1, 2, 3}
nums = append(nums, 4)

// 映射（map）：鍵值對
ages := map[string]int{"Alice": 20, "Bob": 25}
ages["Carol"] = 30
```

## 最佳實踐

- **選用合適的基本型別**
  - 整數用 `int`、小數用 `float64`、除非有特殊需求才使用其他大小
- **記得明確轉換型別**
  - Go 不會自動轉換，混用型別運算前要先轉換
- **用自訂型別增加可讀性**
  - 如 `type UserID int`，比單純的 `int` 更能表達意義
- **建立結構時指定欄位名稱**
  - 欄位順序改變或新增欄位時，程式碼不會出錯
- **型別名稱使用大駝峰式**
  - 如 `User`、`OrderItem`；是否匯出由首字母大小寫決定
- **需要修改結構時使用指標**
  - 傳入函式或使用方法時，視情況選擇值或指標
- **結構欄位保持簡單**
  - 一個結構只描述一件事，過大時考慮拆成多個結構


