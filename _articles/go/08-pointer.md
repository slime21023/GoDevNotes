---
layout: post
title: "Go 指標"
topic: Go
date: 2026-12-04 14:00:00 +0800
tags: ['syntax']
summary: "Go pointer"
---

指標是「存放另一個變數的記憶體位址」的變數。Go 的指標比 C 語言簡單且安全：**沒有指標運算**，也不需要手動釋放記憶體。

## 基本概念

| 符號 | 名稱 | 說明 |
| --- | --- | --- |
| `&x` | 取址運算子 | 取得變數 `x` 的記憶體位址 |
| `*p` | 解參考運算子 | 取得（或修改）指標 `p` 所指向的值 |
| `*T` | 指標型別 | 指向 `T` 型別的指標，如 `*int` |

```go
x := 10
p := &x // p 的型別是 *int，存放 x 的位址

fmt.Println(p)  // 0xc000012345（位址，每次執行不同）
fmt.Println(*p) // 10，讀取所指向的值

*p = 20         // 透過指標修改 x
fmt.Println(x)  // 20
```

- `p` 與 `x` 指向同一塊記憶體，改變其中一個會影響另一個
- 指標也是變數，本身也有型別與零值

## 宣告指標

```go
var p *int // 宣告指標，零值為 nil
fmt.Println(p == nil) // true

x := 5
p = &x
fmt.Println(*p) // 5
```

### `nil` 指標

沒有指向任何東西的指標是 `nil`。對 `nil` 指標解參考會造成 `panic`。

```go
var p *int
// fmt.Println(*p) // panic: nil pointer dereference

if p != nil {
    fmt.Println(*p) // 使用前先檢查
}
```

### `new` 函數

`new(T)` 會配置一個 `T` 型別的零值，並回傳指向它的指標。

```go
p := new(int)
fmt.Println(*p) // 0
*p = 42
fmt.Println(*p) // 42
```

一般更常見的寫法是直接用 `&` 取址，`new` 較少使用。

## 為什麼需要指標

### 1. 在函數中修改外部的變數

Go 的參數是傳值（複製一份），要修改原本的變數，需傳入指標。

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

### 2. 避免複製大型資料

結構很大時，傳值會複製整份資料。傳指標只需複製一個位址。

```go
type Big struct {
    Data [1000]int
}

func processValue(b Big)    { /* 複製整個 Big */ }
func processPtr(b *Big)     { /* 只複製位址 */ }
```

### 3. 表示「沒有值」

指標可以是 `nil`，用來表示某個值不存在或尚未設定。

```go
type User struct {
    Name string
    Age  *int // nil 代表未提供年齡
}

age := 20
u1 := User{Name: "Alice", Age: &age}
u2 := User{Name: "Bob"} // Age 為 nil
```

`Age int` 的零值是 `0`，無法區分「年齡為 0」與「沒填」，指標則可以。

## 指標與結構

### 建立結構指標

```go
type User struct {
    Name string
    Age  int
}

// 方式一：先建立再取址
u := User{Name: "Alice", Age: 20}
p := &u

// 方式二：直接建立指標
p2 := &User{Name: "Bob", Age: 25}
```

### 存取欄位

透過指標存取欄位時，Go 會自動解參考，不需要寫 `(*p).Name`。

```go
p := &User{Name: "Alice", Age: 20}

fmt.Println(p.Name) // Alice，等同 (*p).Name
p.Age = 21          // 直接修改欄位
```

### 修改結構

```go
func birthday(u *User) {
    u.Age++
}

u := User{Name: "Alice", Age: 20}
birthday(&u)
fmt.Println(u.Age) // 21
```

### 方法的接收者

```go
// 指標接收者：可修改原本的結構
func (u *User) Rename(name string) {
    u.Name = name
}

u := User{Name: "Alice"}
u.Rename("Alicia") // Go 會自動轉成 (&u).Rename(...)
fmt.Println(u.Name) // Alicia
```

詳見〈方法與函數〉一章。

## 值型別與參考行為

### 傳值會複製的型別

| 型別 | 傳入函數時 |
| --- | --- |
| 整數、浮點數、布林、字串 | 複製 |
| 陣列 | 整個複製 |
| 結構 | 整個複製 |

### 內部帶有參考的型別

| 型別 | 傳入函數時 |
| --- | --- |
| 切片（slice） | 複製切片本身，但底層資料共用 |
| 映射（map） | 共用同一份資料 |
| 通道（channel） | 共用同一個通道 |

```go
func modify(nums []int, m map[string]int) {
    nums[0] = 99   // 會影響原本的切片
    m["a"] = 100   // 會影響原本的 map
}

nums := []int{1, 2, 3}
m := map[string]int{"a": 1}
modify(nums, m)

fmt.Println(nums) // [99 2 3]
fmt.Println(m)    // map[a:100]
```

- 因此 slice 與 map 通常**不需要**傳指標
- 但若函數內要對切片 `append` 並讓外面看到新長度，仍需傳指標或回傳新切片

## 常見問題與陷阱

### 解參考 `nil` 指標

```go
var u *User
fmt.Println(u.Name) // panic: nil pointer dereference
```

使用指標前，確認它不是 `nil`，特別是來自函數回傳或可選欄位的指標。

### 迴圈變數的位址

```go
nums := []int{1, 2, 3}
var ptrs []*int

for _, n := range nums {
    ptrs = append(ptrs, &n)
}
```

在 Go 1.22 以前，所有指標都指向同一個 `n`，結果全部相同。Go 1.22 起每次迭代都是新變數，此問題已修正。保險的做法是取切片元素的位址：

```go
for i := range nums {
    ptrs = append(ptrs, &nums[i])
}
```

### 回傳區域變數的位址是安全的

在 C 語言中，回傳區域變數的位址會出錯。Go 編譯器會自動判斷，將變數配置到堆積（heap）上，因此完全安全。

```go
func newInt() *int {
    x := 10
    return &x // 安全
}
```

### 指標比較

```go
a, b := 1, 1
pa, pb := &a, &b

fmt.Println(pa == pb)   // false，位址不同
fmt.Println(*pa == *pb) // true，值相同
```

## 何時使用指標

| 情況 | 建議 |
| --- | --- |
| 函數需要修改傳入的資料 | 使用指標 |
| 結構很大，不想複製 | 使用指標 |
| 需要表示「沒有值」 | 使用指標 |
| 方法需要修改接收者 | 指標接收者 |
| 基本型別（`int`、`bool`、`string`）只是讀取 | 傳值 |
| 小型結構、只讀取 | 傳值 |
| 切片、map、channel | 一般傳值即可 |

## 最佳實踐

- **預設傳值，需要時才用指標**
  - 傳值較安全，不會被意外修改
  - 需要修改或資料很大時再改用指標
- **使用指標前先檢查 `nil`**
  - 特別是函數回傳或可選的指標
- **不要為了「效能」就濫用指標**
  - 小型資料複製的成本很低，指標反而可能增加垃圾回收的負擔
- **同一型別的接收者保持一致**
  - 只要有一個方法需要指標接收者，通常全部使用指標接收者
- **不要對 slice、map、channel 傳指標**
  - 它們本身已經帶有參考，除非需要改變變數本身
- **用指標表示可選欄位時，注意 `nil` 檢查**
  - 或改用其他方式表達，如額外的 `bool` 欄位
- **不需要手動釋放記憶體**
  - Go 有垃圾回收機制，沒有人使用的記憶體會自動回收

