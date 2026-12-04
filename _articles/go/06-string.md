---
layout: post
title: "Go 字串"
topic: Go
date: 2026-12-04 14:00:00 +0800
tags: ['syntax']
summary: "Go string"
---

## 字串基礎

### 宣告

```go
// 雙引號：一般字串，支援跳脫字元
s1 := "Hello, 世界"

// 反引號：原始字串，內容照原樣保留，可跨行
s2 := `第一行
第二行 \n 不會被跳脫`

// 空字串（零值）
var s3 string // ""
```

常見的跳脫字元：

| 寫法 | 說明 |
| --- | --- |
| `\n` | 換行 |
| `\t` | Tab |
| `\` | 反斜線 |
| `\"` | 雙引號 |

- 反引號適合用來寫正規表達式、檔案路徑、多行文字（如 SQL、JSON）

### 字串不可變

字串建立後不能修改其中的某個位元組。

```go
s := "hello"
// s[0] = 'H' // 編譯錯誤：cannot assign to s[0]

s = "Hello" // 可以整個重新賦值
```

### 字串長度與索引

```go
s := "Go"
fmt.Println(len(s)) // 2
fmt.Println(s[0])   // 71，取得的是位元組（byte），不是字元
fmt.Println(string(s[0])) // "G"
```

- `len(s)` 回傳的是**位元組數**，不是字元數
- `s[i]` 取得的是第 i 個位元組

## 字串與 Unicode

Go 的字串以 UTF-8 編碼儲存。英文字母佔 1 個位元組，中文通常佔 3 個位元組。

```go
s := "Go語言"
fmt.Println(len(s))                    // 8（2 + 3 + 3）
fmt.Println(utf8.RuneCountInString(s)) // 4（字元數）
```

### `byte` 與 `rune`

| 型別 | 說明 | 用途 |
| --- | --- | --- |
| `byte` | `uint8` 的別名，一個位元組 | 處理原始資料、ASCII |
| `rune` | `int32` 的別名，一個 Unicode 字元 | 處理中文等多位元組字元 |

### 走訪字串

用 `for range` 走訪時，會自動以 `rune`（字元）為單位。

```go
s := "Go語言"

// for range：以字元為單位（建議）
for i, r := range s {
    fmt.Println(i, string(r))
}
// 0 G
// 1 o
// 2 語   （索引跳到 2）
// 5 言   （索引跳到 5）

// 一般 for：以位元組為單位，中文會被拆開
for i := 0; i < len(s); i++ {
    fmt.Println(s[i]) // 不是完整字元
}
```

### 轉換為 `[]rune`

需要以「字元」為單位處理（如取第幾個字、反轉）時，先轉成 `[]rune`。

```go
s := "Go語言"
runes := []rune(s)

fmt.Println(len(runes))        // 4
fmt.Println(string(runes[2]))  // 語

// 反轉字串
for i, j := 0, len(runes)-1; i < j; i, j = i+1, j-1 {
    runes[i], runes[j] = runes[j], runes[i]
}
fmt.Println(string(runes)) // 言語oG
```

### 字串與位元組切片

```go
b := []byte("hello") // string → []byte（會複製）
b[0] = 'H'
s := string(b)       // []byte → string
fmt.Println(s)       // Hello
```

## 字串運算

### 串接

```go
a := "Hello"
b := "World"

s := a + ", " + b // Hello, World
s += "!"          // Hello, World!
```

### 比較

可直接使用 `==`、`!=`、`<`、`>` 比較，依位元組字典順序。

```go
fmt.Println("abc" == "abc") // true
fmt.Println("a" < "b")      // true
```

### 取子字串（切片）

```go
s := "Hello, World"

fmt.Println(s[0:5])  // Hello
fmt.Println(s[7:])   // World
fmt.Println(s[:5])   // Hello
```

- 範圍是 `[起始, 結束)`，包含起始、不含結束
- 索引是位元組位置，對中文切片時可能切在字元中間造成亂碼

## 常用函式庫

### `strings` 套件

```go
import "strings"

s := "  Hello, Go!  "

strings.Contains(s, "Go")           // true，是否包含
strings.HasPrefix(s, "  He")        // true，開頭是否為
strings.HasSuffix(s, "!  ")         // true，結尾是否為
strings.Index(s, "Go")              // 9，第一次出現的位置，找不到為 -1
strings.ToUpper(s)                  // "  HELLO, GO!  "
strings.ToLower(s)                  // "  hello, go!  "
strings.TrimSpace(s)                // "Hello, Go!"，去除前後空白
strings.Trim("--abc--", "-")        // "abc"，去除指定字元
strings.Replace("aaa", "a", "b", 2) // "bba"，取代前 2 個
strings.ReplaceAll("aaa", "a", "b") // "bbb"，全部取代
strings.Repeat("ab", 3)             // "ababab"
```

### 分割與合併

```go
parts := strings.Split("a,b,c", ",")
fmt.Println(parts) // [a b c]

joined := strings.Join(parts, "-")
fmt.Println(joined) // a-b-c

// 依空白分割，並忽略多餘空白
words := strings.Fields("  Go   is   fun  ")
fmt.Println(words) // [Go is fun]
```

### 數字轉換 `strconv`

```go
import "strconv"

n, err := strconv.Atoi("123")        // 字串 → int
s := strconv.Itoa(456)               // int → 字串
f, err := strconv.ParseFloat("3.14", 64) // 字串 → float64
b, err := strconv.ParseBool("true")  // 字串 → bool
```

- 轉換可能失敗，記得檢查 `err`
- 不要用 `string(65)`，那會得到 `"A"`，不是 `"65"`

## 格式化

### `fmt.Sprintf`

`Sprintf` 依格式組成字串並回傳，`Printf` 則直接輸出。

```go
name := "Alice"
age := 20

s := fmt.Sprintf("%s 今年 %d 歲", name, age)
fmt.Println(s) // Alice 今年 20 歲
```

常用格式符號：

| 符號 | 說明 | 範例 |
| --- | --- | --- |
| `%s` | 字串 | `"Go"` |
| `%d` | 整數 | `42` |
| `%f` | 浮點數 | `3.140000` |
| `%.2f` | 保留兩位小數 | `3.14` |
| `%t` | 布林 | `true` |
| `%c` | 字元 | `G` |
| `%q` | 加上雙引號的字串 | `"Go"` |
| `%v` | 預設格式（通用） | 依型別 |
| `%+v` | 結構，顯示欄位名稱 | `{Name:Alice Age:20}` |
| `%T` | 型別 | `string` |
| `%5d` | 寬度 5，靠右對齊 | `   42` |
| `%-5d` | 寬度 5，靠左對齊 | `42   ` |

```go
type User struct {
    Name string
    Age  int
}
u := User{"Alice", 20}

fmt.Printf("%v\n", u)  // {Alice 20}
fmt.Printf("%+v\n", u) // {Name:Alice Age:20}
fmt.Printf("%T\n", u)  // main.User
```

## 效能：大量串接字串

字串不可變，每次 `+` 都會產生新的字串。在迴圈中大量串接時，改用 `strings.Builder`。

```go
// 不好：每次迴圈都配置新字串
s := ""
for i := 0; i < 1000; i++ {
    s += "x"
}

// 好：使用 strings.Builder
var sb strings.Builder
for i := 0; i < 1000; i++ {
    sb.WriteString("x")
}
s = sb.String()
```

- 少量串接直接用 `+` 即可，可讀性較好

## 常見問題

| 問題 | 原因與解法 |
| --- | --- |
| 中文長度不對 | `len` 回傳位元組數，改用 `utf8.RuneCountInString` 或 `len([]rune(s))` |
| 取中文第 n 個字亂碼 | 索引是位元組位置，先轉成 `[]rune` 再取 |
| 無法修改字串中的字元 | 字串不可變，轉成 `[]rune` 或 `[]byte` 修改後再轉回 |
| `string(65)` 結果是 `"A"` | 這是轉成字元，數字轉字串用 `strconv.Itoa` |
| 迴圈串接很慢 | 改用 `strings.Builder` |

## 最佳實踐

- **以字元處理文字時使用 `rune`**
  - 含中文等多位元組字元時，用 `for range` 或 `[]rune`
- **用 `strings` 套件，不要自己重寫**
  - 包含、分割、取代、去除空白都有現成函式
- **數字與字串互轉用 `strconv`**
  - 並檢查回傳的 `err`
- **大量串接用 `strings.Builder`**
  - 少量串接用 `+` 即可
- **多行文字、正規表達式、路徑使用反引號**
  - 避免大量跳脫字元
- **格式化輸出用 `fmt.Sprintf`**
  - 比用 `+` 串接多個值更易讀
- **注意切片的範圍**
  - 對含中文的字串切片前，先確認是以位元組還是字元計算
