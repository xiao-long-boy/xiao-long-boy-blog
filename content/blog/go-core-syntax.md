---
title: "Go 语言核心语法"
date: 2026-12-16T00:20:00+08:00
draft: false
tags:
  - Go
  - 语言基础
authors:
  - name: xiaolong
    link: https://github.com/xiao-long-boy
---

> 本文档是 Go 语言核心语法的学习提纲。每章先讲知识点，再给出示例代码，建议边读边自己动手敲。
>
> 每个小节的 Go 代码块都是**完整可运行程序**，可以直接复制到 `.go` 文件，或保存后用 `go run` 运行。输出块展示关键结果，实际输出可能包含额外的辅助打印。
>
> `go_base/` 下保留了每章的知识点提纲，作为你的练习文件。
>
> 并发章节建议开启竞态检测：

```bash
go run -race "go_base/11_并发_goroutine与channel.go"
```

<!--more-->

## 目录
1. <!-- 这是一个链接，标题为：程序结构与基础语法 -->
[程序结构与基础语法](#第-1-章-程序结构与基础语法)
2. <!-- 这是一个链接，标题为：流程控制 -->
[流程控制](#第-2-章-流程控制)
3. <!-- 这是一个链接，标题为：函数 -->
[函数](#第-3-章-函数)
4. <!-- 这是一个链接，标题为：defer、panic、recover -->
[defer、panic、recover](#第-4-章-deferpanicrecover)
5. <!-- 这是一个链接，标题为：复合类型之数组与切片 -->
[复合类型之数组与切片](#第-5-章-复合类型之数组与切片)
6. <!-- 这是一个链接，标题为：复合类型之 Map 与 Struct -->
[复合类型之 Map 与 Struct](#第-6-章-复合类型之-map-与-struct)
7. <!-- 这是一个链接，标题为：指针 -->
[指针](#第-7-章-指针)
8. <!-- 这是一个链接，标题为：方法与接口 -->
[方法与接口](#第-8-章-方法与接口)
9. <!-- 这是一个链接，标题为：泛型 -->
[泛型](#第-9-章-泛型)
10. <!-- 这是一个链接，标题为：错误处理 -->
[错误处理](#第-10-章-错误处理)
11. <!-- 这是一个链接，标题为：并发之 goroutine 与 channel -->
[并发之 goroutine 与 channel](#第-11-章-并发之-goroutine-与-channel)
12. <!-- 这是一个链接，标题为：并发之 sync 与 context -->
[并发之 sync 与 context](#第-12-章-并发之-sync-与-context)
13. <!-- 这是一个链接，标题为：语言陷阱与惯用法 -->
[语言陷阱与惯用法](#第-13-章-语言陷阱与惯用法)

---

## 第 1 章 程序结构与基础语法
### 1.1 包声明、import、main 与 init
Go 程序以包（package）为组织单位。可执行程序的入口固定是 `package main` 中的 `func main()`：

```go
package main

import "fmt"

// import 的其他常见形式（仅作说明，当前程序不需要）：
//
//	import f "fmt"              // 别名：之后用 f.Println
//	import _ "net/http/pprof"   // 空白导入：只执行该包的 init
//	import . "math"             // 点导入：直接把导出名引入当前作用域（不推荐）
//
// 一个文件里可以同时导入多个包：
//
//	import (
//		"fmt"
//		"math"
//		"strconv"
//	)

var globalCounter int // 包级变量，零值 0

// 包级变量的初始化表达式最先执行
var initOrder = trace("1. 包级变量初始化")

// 只用于演示执行顺序：打印并原样返回
func trace(s string) string {
    fmt.Println(s)
    return s
}

func init() {
    fmt.Println("2. init 执行")
}

func main() {
    fmt.Println("3. main 开始执行")
    _ = globalCounter // 避免「声明未使用」
    _ = initOrder
}
```

`import` 还有别名、空白导入、点导入等形式，见上面代码开头的注释。

一个包的初始化顺序是：

1. 先初始化被导入的包（递归）
2. 再初始化当前包的包级变量
3. 再执行当前包的 `init()` 函数（可以有多个，按出现顺序）
4. 最后执行 `main()`

输出，正好对应上面的初始化顺序：

```latex
1. 包级变量初始化
2. init 执行
3. main 开始执行
```

> 实际项目里应尽量少用包级变量和 `init()`，因为它们让初始化顺序变得隐式。
>

### 1.2 变量声明、短变量声明与零值
Go 里声明变量有两种日常写法：

```go
package main

import "fmt"

func main() {
    // ---------- 1. 两种声明方式 ----------
    var a int
    b := "Go"
    age := 18
    height := 1.75
    fmt.Println("声明:", a, b, age, height)

    // ---------- 2. 零值 ----------
    var zi int
    var zs string
    var zb bool
    var zp *int
    fmt.Printf("零值: a=%d b=%q c=%v d=%v\n", zi, zs, zb, zp)

    // ---------- 3. 批量声明 ----------
    var (
        x, y int
        z    = 10
    )
    fmt.Println("批量声明:", x, y, z)

    // ---------- 4. := 重新赋值 ----------
    name := "Go"
    // name := "Golang" // 错误：no new variables on left side of :=
    name = "Golang"
    fmt.Println("重新赋值:", name)

    // ---------- 5. 局部变量必须被使用 ----------
    // 下面两行取消注释会编译报错：declared and not used: unused
    // unused := 1
    // unused = 2

    // 确实不用时，用空白标识符显式忽略
    ignored := 1
    _ = ignored
}
```

**零值机制**是 Go 的重要特点：变量声明后一定有一个确定的初始值，不存在「未初始化」状态。

输出：

```latex
零值: a=0 b="" c=false d=<nil>
```

常见类型的零值：

| 类型 | 零值 |
| --- | --- |
| 数值类型（int、float 等） | `0` |
| `bool` | `false` |
| `string` | `""` |
| 指针、接口、切片、map、channel、函数 | `nil` |
| struct | 每个字段各自取零值 |
| 数组 | 每个元素取零值 |


批量声明可以用 `var (...)` 写在一起，见上面程序。

使用 `:=` 时有两条规则：

1. 只能在函数内部使用
2. 左边至少要有一个**新变量**，否则编译报错

**另外，局部变量声明后必须被使用，否则编译报错。** 这条规则对 `var` 和 `:=` 都适用，是 Go 和 Java 很不一样的地方：

只有「读取」变量才算使用，例如打印、参与运算、传给函数、`x++` 等。确实需要保留但暂时不用时，可以用空白标识符显式忽略：

但不要用它来掩盖所有错误，多数情况下应该直接删掉不用的变量。

适用范围：

| 声明位置 | 未使用是否报错 |
| --- | --- |
| 函数内局部变量 | 报错 |
| 包级变量 | 不报错 |
| 函数参数 | 不报错 |
| 结构体字段 | 不报错 |
| import 的包 | 报错（除非用 `_` 导入） |


### 1.3 常量与 iota
常量在编译期确定，运行期不能修改：

```go
package main

import "fmt"

type Weekday int

const (
    Sunday  Weekday = iota // 0
    Monday                 // 1
    Tuesday                // 2
)

// 给常量类型实现 String()，打印时会输出可读的字符串
func (d Weekday) String() string {
    names := [...]string{"周日", "周一", "周二", "周三", "周四", "周五", "周六"}
    if d < 0 || int(d) >= len(names) {
        return "未知"
    }
    return names[d]
}

const (
    _  = iota             // 跳过 0
    KB = 1 << (10 * iota) // 1 << 10
    MB                    // 1 << 20
    GB                    // 1 << 30
)

const Pi = 3.14159
const maxCount = 100

func main() {
    fmt.Println("常量:", Pi, maxCount)
    fmt.Println(Sunday, Monday, Tuesday)
    fmt.Println("KB/MB/GB:", KB, MB, GB)
}
```

`iota` 是常量计数器，在**每个 const 块**中从 0 开始，每出现一行自动加 1，示例见上面程序。

如果希望常量有可读的字符串输出，可以给它实现 `String()` 方法（方法见第 8 章），见上面程序。

这样 `fmt.Println(Sunday, Monday, Tuesday)` 会输出：

```latex
周日 周一 周二
```

`iota` 还可以配合表达式使用，例如定义 KB/MB/GB，见上面程序中的第二个 const 块。

### 1.4 基本类型
Go 的基本类型可以分为几组：

| 类别 | 类型 | 说明 |
| --- | --- | --- |
| 布尔 | `bool` | `true` / `false` |
| 有符号整数 | `int`、`int8`、`int16`、`int32`、`int64` | `int` 宽度依赖平台（32/64 位） |
| 无符号整数 | `uint`、`uint8`、`uint16`、`uint32`、`uint64`、`uintptr` | `uintptr` 用于存放指针地址 |
| 浮点 | `float32`、`float64` | 默认用 `float64` |
| 复数 | `complex64`、`complex128` | 日常很少用 |
| 字节 | `byte` | `uint8` 的别名 |
| 字符 | `rune` | `int32` 的别名，表示一个 Unicode 码点 |
| 字符串 | `string` | 不可变的字节序列，通常存 UTF-8 |


```go
package main

import "fmt"

func main() {
    var (
        i8    int8    = 127 // -128 ~ 127
        u8    uint8   = 255 // 0 ~ 255，uint8 的别名就是 byte
        r     rune    = '中' // rune = int32，表示一个 Unicode 码点
        f     float64 = 3.14
        cmplx         = complex(1, 2) // 复数
    )
    fmt.Println("基本类型:", i8, u8, r, f, cmplx)
    fmt.Println("rune 的码点值:", int(r))

    s := "Go语言"
    fmt.Println("字节数:", len(s))         // 8
    fmt.Println("字符数:", len([]rune(s))) // 4
    for i, r := range s {               // i 是字节偏移，r 是 rune
        fmt.Printf("%d:%c ", i, r)
    }
    fmt.Println()
}
```

`byte`** 和 **`rune`** 的区别**是初学重点：

+ `byte` 看的是「字节」，字符串按字节存储
+ `rune` 看的是「字符」，一个中文通常占 3 个 UTF-8 字节，但只算 1 个 rune

### 1.5 类型转换与 strconv
Go 没有隐式类型转换，不同类型之间必须显式转换：

```go
package main

import (
    "fmt"
    "strconv"
)

func main() {
    // 1. Go 没有隐式类型转换
    var n1 int = 10
    var n2 int64 = 20
    // fmt.Println(n1 + n2) // 编译错误：mismatched types int and int64
    sum := int64(n1) + n2
    fmt.Println("显式转换:", sum)

    // 2. 浮点转整数是截断，不是四舍五入
    ff := 3.99
    fmt.Println("float64 -> int:", int(ff))

    // 常量转换有额外限制：int(3.99) 会编译失败
    // fmt.Println(int(3.99))

    // 3. 字符串与数字互转
    numStr := strconv.Itoa(42)
    parsed, err := strconv.Atoi("100")
    fmt.Println("strconv:", numStr, parsed, err)
}
```

浮点转整数会**直接截断小数部分**，不是四舍五入：

注意：常量转换有额外限制，`int(3.99)` 这种写法会编译失败，因为常量 3.99 不能表示为整数。先赋给变量再转换即可。

字符串和数字互转要用 `strconv`，见上面程序。

### 1.6 运算符与可见性
常见运算符：

```go
package main

import (
    "fmt"
    "math"
)

// 大写开头：包外可见；小写开头：仅包内可见
const Exported = "外部可见"
const hidden = "包内私有"

func main() {
    fmt.Println("运算符:", 7/2, 7%2, 1<<3, math.Max(1, 2))
    fmt.Println("可见性:", Exported, hidden)
}
```

Go 没有三元运算符，`i++` 是语句而不是表达式，也不能写在赋值右边。

**可见性**由首字母大小写决定，没有 `public` / `private` 关键字，示例见上面程序中的 `Exported` 和 `hidden`。

同样的规则适用于变量、常量、类型、函数、方法、结构体字段。

### 1.7 本章注意事项
1. `:=` 只能用于函数内，且左边至少有一个新变量
2. 变量永远有零值，切片/map 的 nil 零值有各自的行为（见第 5、6 章）
3. `int` 宽度与平台有关，需要固定宽度时用 `int32` / `int64`
4. 浮点数不要直接用 `==` 比较相等
5. `byte` 是 `uint8`，`rune` 是 `int32`
6. 包级变量和 `init()` 会让初始化顺序变隐式，能不用就不用
7. 函数内局部变量必须被使用（只有赋值不算），确实不用时用 `_ = x` 显式忽略

---

## 第 2 章 流程控制
### 2.1 if / else
`if` 的写法和 Java 类似，但条件不需要括号，且可以带一个初始化语句：

```go
package main

import "fmt"

func main() {
    score := 85
    if score >= 90 {
        fmt.Println("优秀")
    } else if score >= 60 {
        fmt.Println("及格")
    } else {
        fmt.Println("不及格")
    }

    // 初始化语句中的 v 只在 if/else 块内可见
    if v := score * 2; v > 100 {
        fmt.Println("两倍分数大于 100:", v)
    }

    // 「初始化语句 + 条件」在错误处理里非常常见
    m := map[string]int{"key": 1}
    key := "key"
    if v, ok := m[key]; ok {
        fmt.Println("找到:", v)
    }
}
```

这个「初始化语句 + 条件」的写法在错误处理里非常常见，见上面程序最后的 map 查找。

### 2.2 for 的三种形式
Go **只有 **`for`** 一种循环关键字**，没有 `while`、`do-while`。

```go
package main

import "fmt"

func main() {
    // 1. 三段式
    sum := 0
    for i := 1; i <= 5; i++ {
        sum += i
    }
    fmt.Println("三段式求和:", sum)

    // 2. 只有条件，相当于 while
    n := 3
    for n > 0 {
        n--
    }
    fmt.Println("while 风格结束:", n)

    // 3. 无限循环，靠 break 退出
    count := 0
    for {
        count++
        if count == 3 {
            break
        }
    }
    fmt.Println("无限循环 break:", count)

    // continue：只打印 0~4 中的奇数
    fmt.Print("奇数: ")
    for i := 0; i < 5; i++ {
        if i%2 == 0 {
            continue
        }
        fmt.Print(i, " ")
    }
    fmt.Println()
}
```

`continue` 用于跳过本次循环，`break` 用于结束当前循环，示例见上面程序最后一段。

### 2.3 for range
`range` 用来遍历切片、数组、map、字符串、channel，Go 1.22 起还可以遍历整数。

```go
package main

import "fmt"

func main() {
    nums := []int{10, 20, 30}

    // 同时拿下标和值
    for index, value := range nums {
        fmt.Printf("index=%d value=%d\n", index, value)
    }
    // 只要下标
    for i := range nums {
        fmt.Print(i, " ")
    }
    fmt.Println()
    // 只要值
    for _, v := range nums {
        fmt.Print(v, " ")
    }
    fmt.Println()

    // 字符串 range：下标是字节偏移，值是 rune
    text := "Go语言"
    for i, r := range text {
        fmt.Printf("%d:%c ", i, r)
    }
    fmt.Println()

    // Go 1.22+ 可以直接 range 整数
    for i := range 3 {
        fmt.Print(i, " ")
    }
    fmt.Println()

    // range 的 value 是副本：修改它不影响原切片
    nums2 := []int{10, 20, 30}
    for _, v := range nums2 {
        v = 100
        _ = v // 仅为避免「声明未使用」
    }
    fmt.Println("修改副本后:", nums2)

    // 修改元素必须用下标
    for i := range nums2 {
        nums2[i] = 100
    }
    fmt.Println("用下标修改后:", nums2)
}
```

遍历字符串时，下标是**字节偏移**，值是一个 `rune`，见上面程序。

注意 `语` 的下标是 2，`言` 的下标是 5，因为一个中文占 3 个字节。

Go 1.22+ 可以直接 range 整数，见上面程序。

**range 的关键语义：拿到的值是副本。** 修改 `value` 不会改变原切片，见上面程序。

> 注意：给变量赋值不算「使用」它，所以上面如果只写 `v = 100` 会报 `declared and not used: v`。这也是为什么代码里要加一行 `_ = v`。
>

如果要修改元素，必须用下标，见上面程序最后一段。

### 2.4 switch
Go 的 `switch` 默认**不穿透**，每个 case 执行完自动结束，不需要 `break`：

```go
package main

import "fmt"

func main() {
    // 默认不穿透：执行完一个 case 自动结束
    day := 3
    switch day {
    case 1, 2, 3, 4, 5:
        fmt.Println("工作日")
    case 6, 7:
        fmt.Println("周末")
    default:
        fmt.Println("未知")
    }

    // 无表达式 switch，相当于 if-else if 链
    grade := 77
    switch {
    case grade >= 90:
        fmt.Println("A")
    case grade >= 60:
        fmt.Println("B")
    default:
        fmt.Println("C")
    }

    // fallthrough：强制进入下一个 case
    switch 1 {
    case 1:
        fmt.Println("case 1")
        fallthrough
    case 2:
        fmt.Println("case 2（被 fallthrough 进来）")
    }

    // case 后面可以是任意表达式
    switch x := 5; x % 2 {
    case 1:
        fmt.Println("奇数")
    default:
        fmt.Println("偶数")
    }
}
```

`switch` 可以没有表达式，此时相当于 if-else if 链，见上面程序。

如果确实需要穿透到下一个 case，使用 `fallthrough`，见上面程序。

另外，case 后面可以是任意表达式，不要求是常量，见上面程序最后一段。

### 2.5 label 跳出多层循环
`break` 默认只跳出最内层循环。要跳出外层循环，可以给循环加标签：

```go
package main

import "fmt"

func main() {
outer:
    for i := 0; i < 3; i++ {
        for j := 0; j < 3; j++ {
            if i == 1 && j == 1 {
                break outer // 直接跳出最外层
            }
            fmt.Printf("(%d,%d) ", i, j)
        }
    }
    fmt.Println()
    // 输出：(0,0) (0,1) (0,2) (1,0)

    // continue 也可以配合标签：继续外层循环的下一轮
outer2:
    for i := 0; i < 3; i++ {
        for j := 0; j < 3; j++ {
            if j == 1 {
                continue outer2
            }
            fmt.Printf("(%d,%d) ", i, j)
        }
    }
    fmt.Println()
}
```

`continue` 也可以配合标签，表示「继续外层循环的下一轮」。

### 2.6 本章注意事项
1. `for range` 的 value 是副本，修改原集合要用下标
2. `switch` 默认不穿透，`fallthrough` 很少用
3. Go 没有 `while` / `do-while`，统一用 `for`
4. 标签只加在循环或 switch 上，且不要滥用
5. 字符串 range 的下标是字节偏移，不是字符序号
6. switch 的 case 可以是表达式，不要求是常量

---

## 第 3 章 函数
### 3.1 函数声明与多返回值
Go 的函数声明是 `func 名字(参数) 返回值 { ... }`。参数类型相同的可以合并写：

```go
package main

import "fmt"

func add(a, b int) int {
    return a + b
}

func divide(a, b float64) (float64, error) {
    if b == 0 {
        return 0, fmt.Errorf("除数不能为 0")
    }
    return a / b, nil
}

func main() {
    fmt.Println("add:", add(2, 3))

    q, err := divide(10, 4)
    fmt.Println("divide:", q, err)

    // 用 _ 忽略不关心的返回值
    if _, err := divide(1, 0); err != nil {
        fmt.Println("错误:", err)
    }
}
```

**多返回值**是 Go 的核心特色，最典型的用法是「结果 + 错误」，见上面程序中的 `divide`。

调用时同时接收两个值，用 `_` 忽略不关心的那个，见上面程序。

Go 约定：**error 永远作为最后一个返回值**。

### 3.2 命名返回值与裸 return
返回值可以在函数签名里命名，函数内直接给它们赋值，最后用裸 `return`：

```go
package main

import "fmt"

func minMax(nums ...int) (min, max int) {
    if len(nums) == 0 {
        return 0, 0
    }
    min, max = nums[0], nums[0]
    for _, n := range nums[1:] {
        if n < min {
            min = n
        }
        if n > max {
            max = n
        }
    }
    return // 裸 return，返回当前的 min、max
}

func main() {
    lo, hi := minMax(3, 1, 7, 2)
    fmt.Println("minMax:", lo, hi)
}
```

命名返回值的价值在于：**defer 可以在函数返回前修改它**（见第 4 章）。但命名返回值也会让函数变长，简单函数没必要用。

### 3.3 可变参数
参数写成 `...T` 表示可以接收任意个 `T`，函数内部它就是一个 `[]T`：

```go
package main

import "fmt"

func sumAll(xs ...int) int {
    total := 0
    for _, x := range xs {
        total += x
    }
    return total
}

func main() {
    fmt.Println("sumAll:", sumAll(1, 2, 3, 4))

    // 已有切片时用 ... 展开
    nums := []int{5, 6, 7}
    fmt.Println("展开切片:", sumAll(nums...))
}
```

如果已经有一个切片，可以用 `...` 展开后传入，见上面程序。

注意：可变参数必须是参数列表的最后一个。

### 3.4 函数是一等公民
Go 的函数可以赋值给变量、作为参数、作为返回值。匿名函数用 `func(...) {...}` 直接定义：

```go
package main

import "fmt"

func apply(x int, f func(int) int) int {
    return f(x)
}

func main() {
    double := func(x int) int { return x * 2 }
    fmt.Println("apply:", apply(10, double))
}
```

### 3.5 闭包
闭包是「引用了外部变量的函数」。外部函数返回后，这些变量仍然被闭包保存：

```go
package main

import "fmt"

func counter() func() int {
    count := 0
    return func() int {
        count++ // 捕获并修改外部变量
        return count
    }
}

func counterLocal() func() int {
    return func() int {
        count := 0 // 每次调用内层函数都会重新创建
        count++
        return count
    }
}

func main() {
    next := counter()
    fmt.Println("next:", next(), next(), next()) // 1 2 3

    another := counter()
    fmt.Println("another:", another()) // 1

    fmt.Println("每次重新创建:", counter()(), counter()(), counter()()) // 1 1 1

    fmt.Println("状态写在内层:", counterLocal()(), counterLocal()(), counterLocal()()) // 1 1 1

    a := counter()
    b := a                                  // 只是复制函数值，不是新建状态
    fmt.Println("a/b 共享环境:", a(), b(), a()) // 1 2 3

    c := counter()
    fmt.Println("c 独立状态:", c()) // 1
}
```

拆开看这两个动作，关键是 `counter()`** 只执行了一次**，见上面程序。

`next` 拿到的是 `counter()` 的返回值，也就是内层那个 `func() int`。后面每次 `next()` 执行的只是内层函数体，**不会重新执行 **`counter()`，所以三次读写的是同一个 `count`：

| 时刻 | `count` | 执行 | 返回 |
| --- | --- | --- | --- |
| `next := counter()` 后 | 0 | 只创建闭包，不执行内层函数 | — |
| 第 1 次 `next()` | 0 → 1 | `count++` 后 `return count` | 1 |
| 第 2 次 `next()` | 1 → 2 | 同上 | 2 |
| 第 3 次 `next()` | 2 → 3 | 同上 | 3 |


输出 `1 2 3` 而不是 `0 1 2`，是因为 `count++` 是**语句**不是表达式：先自增，再 `return count`，返回的是自增后的值。

另外，`next(), next(), next()` 按词法顺序**从左到右**依次求值，所以顺序是确定的。

#### 每次调用 counter() 都创建独立状态
`another` 是第二次调用 `counter()`，会重新执行 `count := 0`，得到一份全新的、互不干扰的状态，所以从 1 开始。

#### 反例一：每次都重新调用 counter()
每次 `counter()` 都新建一份状态，三个闭包各持一个独立的 `count`，因此都返回 1。

#### 反例二：把 count 写进内层函数
`count` 的**出生位置**决定它是不是「跨调用保留的状态」，见上面程序中的 `counter` 和 `counterLocal`。

对比：

| `count` 写在哪 | 每次 `next()` 发生什么 | 结果 |
| --- | --- | --- |
| 内层 `func` **外面**（`counter` 里） | 复用同一个变量，`count++` 累积 | 1 2 3 |
| 内层 `func` **里面** | 每次重新执行 `count := 0` | 1 1 1 |


写在内层时，函数不再引用任何外部变量，严格说已经不是闭包，就是一个普通函数。

#### 函数值赋值：共享同一份环境
Go 的函数值内部是「代码指针 + 闭包环境指针」。`:=` 复制的是这两个指针，**不会复制环境本身**，见上面程序中的 `a`、`b`。

如果 `b := a` 得到的是独立状态，应该输出 `1 1 2`；实际输出 `1 2 3`，说明 `a`、`b` 指向同一个 `count`。想要独立状态，必须重新调用外层函数，见上面程序中的 `c`。

这也解释了「多个闭包共享同一个变量时，会看到彼此的修改」：它们的环境是同一份。

### 3.6 本章注意事项
1. Go 的参数和返回值都是值传递，大结构体用指针避免拷贝（第 7 章）
2. Go **不支持函数重载**，同名函数只能有一个
3. 可变参数必须放在最后
4. 闭包捕获的是变量引用，循环里创建闭包要小心（Go 1.22 已修复循环变量问题）
5. 命名返回值 + defer 可以修改最终返回值，但也可能降低可读性
6. 闭包的环境是共享的：`b := a` 不会复制状态，只有重新调用外层函数才会创建新状态
7. 状态变量只有写在外层函数里才会跨调用保留，写在内层函数里每次调用都会重置

---

## 第 4 章 defer、panic、recover
### 4.1 defer 的执行时机与 LIFO 逆序
`defer` 用来把一个函数调用「推迟」到当前函数返回前执行。无论函数是正常返回，还是因为 panic 退出，defer 都会执行。

多个 defer 的执行顺序是**后进先出（LIFO）**，像叠盘子一样：最后注册的最先执行。

```go
package main

import (
    "fmt"
    "os"
)

func deferOrder() {
    fmt.Println("函数开始")
    defer fmt.Println("defer 1（最后执行）")
    defer fmt.Println("defer 2")
    defer fmt.Println("defer 3（最先执行）")
    fmt.Println("函数结束")
}

func main() {
    deferOrder()

    // 资源释放：创建临时文件，打开后立即 defer Close
    f, err := os.CreateTemp("", "defer-demo-*")
    if err != nil {
        fmt.Println("创建临时文件失败:", err)
        return
    }
    name := f.Name()
    defer os.Remove(name) // 先注册，后执行
    defer f.Close()       // 后注册，先执行
    fmt.Println("打开文件:", name)
}
```

运行结果：

```latex
函数开始
函数结束
defer 3（最先执行）
defer 2
defer 1（最后执行）
```

可以看到：

1. 函数体先按顺序执行，所以「函数开始」「函数结束」先打印
2. 函数返回前才开始执行 defer
3. defer 按注册顺序的**逆序**执行：3 → 2 → 1

这也是为什么资源释放通常写成 `defer f.Close()`，见上面程序最后的临时文件示例。

### 4.2 defer 的参数在声明时立即求值
这是最容易踩的坑。`defer` 后面的函数**参数**在 defer 语句执行的那一刻就求值了，真正被推迟的只是「调用动作」。

```go
package main

import "fmt"

func deferArgEval() {
    x := 10
    // 参数在 defer 这一行就求值了，所以打印的是 10 而不是 20
    defer fmt.Println("defer 中的 x:", x)
    x = 20
    fmt.Println("main 中的 x:", x)
}

func deferClosure() {
    x := 10
    // 闭包延迟读取 x，打印的是函数返回时的值 20
    defer func() {
        fmt.Println("defer 闭包中的 x:", x)
    }()
    x = 20
    fmt.Println("deferClosure 中的 x:", x)
}

func main() {
    deferArgEval()
    deferClosure()
}
```

输出：

```latex
main 中的 x: 20
defer 中的 x: 10
```

如果希望延迟到函数返回时才读取 `x`，要用闭包包一层，见上面程序中的 `deferClosure`。

### 4.3 defer 修改命名返回值
函数返回的过程可以理解为：

1. 计算返回值，赋给命名返回值变量
2. 执行 defer
3. 真正返回

所以 defer 可以修改命名返回值：

```go
package main

import "fmt"

func namedReturn() (result int) {
    defer func() {
        result *= 2
    }()
    return 5
}

func main() {
    fmt.Println("namedReturn:", namedReturn()) // 10
}
```

调用 `namedReturn()` 得到 **10**，而不是 5。

### 4.4 defer 用于资源释放
defer 最常见的用途是「打开后立刻安排关闭」，避免忘记释放：

```go
package main

import (
    "fmt"
    "os"
    "path/filepath"
)

func readFileDemo(path string) {
    f, err := os.Open(path)
    if err != nil {
        fmt.Println("打开文件失败:", err)
        return
    }
    defer f.Close() // 无论后面怎么 return，都会关闭

    fmt.Println("文件打开成功:", f.Name())
}

// 把循环体抽成函数，让 defer 在每次调用结束时执行
func processFile(path string) error {
    f, err := os.Open(path)
    if err != nil {
        return err
    }
    defer f.Close()
    return nil
}

func main() {
    dir, err := os.MkdirTemp("", "defer-demo-*")
    if err != nil {
        fmt.Println("创建临时目录失败:", err)
        return
    }
    defer os.RemoveAll(dir)

    path := filepath.Join(dir, "demo.txt")
    if err := os.WriteFile(path, []byte("hello"), 0o644); err != nil {
        fmt.Println("写文件失败:", err)
        return
    }

    readFileDemo(path)

    // 反面写法（不要这样）：循环里 defer 会堆积到函数结束才执行
    // for i := 0; i < 100; i++ {
    //     f, _ := os.Open(path)
    //     defer f.Close()
    // }

    for i := 0; i < 3; i++ {
        if err := processFile(path); err != nil {
            fmt.Println("处理失败:", err)
        }
    }
    fmt.Println("循环内每次调用结束都会关闭文件")
}
```

注意：**循环里不要滥用 defer**。如果每次循环都 `defer f.Close()`，100 个关闭操作会全部堆到函数结束才执行（反面写法见上面程序里的注释）。

正确做法是把循环体抽成函数，让 defer 在每次函数调用结束时执行。

### 4.5 panic 与 recover
`panic` 会中断正常流程，开始展开调用栈，并执行沿途已经注册的 defer。`recover` 只能在 defer 中调用，用来捕获 panic，让程序恢复执行。

```go
package main

import "fmt"

func safeDivide(a, b int) (result int, err error) {
    defer func() {
        if r := recover(); r != nil {
            err = fmt.Errorf("发生 panic: %v", r)
        }
    }()
    return a / b, nil // b == 0 时会触发 panic
}

func main() {
    if v, err := safeDivide(10, 0); err != nil {
        fmt.Println("捕获错误:", err, "结果:", v)
    }
}
```

调用示例见上面程序。

输出：

```latex
捕获错误: 发生 panic: runtime error: integer divide by zero 结果: 0
```

过程是这样的：

1. `a / b` 触发除零 panic
2. 函数开始展开，执行 defer
3. defer 中的 `recover()` 拿到 panic 值
4. 把错误写进命名返回值 `err`
5. 函数正常返回，调用方拿到 error

要点：

+ `recover()` **只有在 defer 函数中直接调用**才有效
+ 如果 defer 里只是调用另一个函数，而 recover 在那个函数里，是捕获不到的

### 4.6 panic / recover 的使用边界
| 场景 | 应该用 |
| --- | --- |
| 文件打不开、参数不合法、网络失败 | 返回 `error` |
| 数组越界、空指针、除零等程序 bug | 可以 `panic` |
| 库函数 | 尽量返回 error，不要随便 panic |
| 顶层服务 | 可以用 recover 做兜底，防止整个进程退出 |


一句话：**panic 用于「程序不应该继续跑」的情况，error 用于「预期内可能发生」的情况**。

### 4.7 本章注意事项
1. defer 在函数返回前执行，顺序是 LIFO
2. defer 的参数立即求值，需要延迟读取就用闭包
3. defer 可以修改命名返回值
4. 循环里避免大量 defer 堆积
5. recover 只在 defer 中直接调用才有效
6. 业务错误用 error，不要用 panic 控制流程

---

## 第 5 章 复合类型之数组与切片
### 5.1 数组：定长、值类型
数组的长度是类型的一部分，`[3]int` 和 `[4]int` 是两种不同的类型：

```go
package main

import "fmt"

func main() {
    var arr1 [3]int // [0 0 0]
    arr2 := [3]int{1, 2, 3}
    arr3 := [...]int{4, 5, 6} // 让编译器推断长度
    fmt.Println("数组:", arr1, arr2, arr3)

    // 数组是值类型：赋值是完整拷贝
    copyArr := arr2
    copyArr[0] = 100
    fmt.Println("拷贝后:", arr2, copyArr)
}
```

数组是**值类型**，赋值和传参都会完整拷贝，见上面程序。

因为拷贝成本高、长度固定，实际开发中更常用切片。

### 5.2 切片的创建与 len/cap
切片可以理解为「指向底层数组的一个窗口」，内部包含三部分：

+ 指向底层数组的指针
+ 长度 `len`：当前能访问的元素个数
+ 容量 `cap`：从起始位置到底层数组末尾的空间

创建方式：

```go
package main

import "fmt"

func main() {
    s1 := []int{1, 2, 3}    // 字面量，len=3 cap=3
    s2 := make([]int, 3, 5) // len=3 cap=5，前 3 个元素是零值

    fmt.Printf("s1=%v len=%d cap=%d\n", s1, len(s1), cap(s1))
    fmt.Printf("s2=%v len=%d cap=%d\n", s2, len(s2), cap(s2))
}
```

输出：

```latex
s1=[1 2 3] len=3 cap=3
s2=[0 0 0] len=3 cap=5
```

`len` 决定你能访问哪些下标（`0 ~ len-1`），`cap` 决定 append 时是否要扩容。

### 5.3 append 与扩容
`append` 会返回一个新的切片，必须用返回值重新赋值：

```go
package main

import "fmt"

func main() {
    s1 := []int{1, 2, 3}
    fmt.Printf("初始: %v len=%d cap=%d\n", s1, len(s1), cap(s1))

    s1 = append(s1, 4)
    fmt.Printf("append 4: %v len=%d cap=%d\n", s1, len(s1), cap(s1))

    s1 = append(s1, 5, 6)
    fmt.Printf("append 5,6: %v len=%d cap=%d\n", s1, len(s1), cap(s1))

    // 大量 append 前预分配容量，可以减少扩容
    s2 := make([]int, 0, 10)
    s2 = append(s2, 1, 2, 3)
    fmt.Printf("预分配: %v len=%d cap=%d\n", s2, len(s2), cap(s2))
}
```

如果容量足够，append 直接写到底层数组的下一个位置；如果容量不足，Go 会：

1. 分配一块更大的新数组
2. 把旧数据拷贝过去
3. 返回指向新数组的切片

所以 append 之后的切片可能和原切片**不再共享**底层数组。

### 5.4 切片共享底层数组
切片截取 `s[a:b]` **不会拷贝数据**，只是改变窗口，因此新旧切片共享同一个底层数组：

```go
package main

import "fmt"

func main() {
    base := []int{0, 1, 2, 3, 4, 5}
    sub := base[1:4] // [1 2 3]，与 base 共享底层数组
    sub[0] = 100
    fmt.Println("修改 sub 后 base:", base)

    // 三下标切片：cap 被限制为 3，append 一定扩容
    safe := base[1:4:4]
    fmt.Printf("safe=%v len=%d cap=%d\n", safe, len(safe), cap(safe))

    safe = append(safe, 999)
    fmt.Println("append safe 后 base:", base)
    fmt.Println("safe:", safe)
}
```

输出：

```latex
修改 sub 后 base: [0 100 2 3 4 5]
```

修改 `sub[0]` 实际改的是 `base[1]`。这是切片最容易埋 bug 的地方。

如果希望限制新切片的容量，防止后续 append 影响原数组，可以使用**三下标切片** `s[low:high:max]`，见上面程序。

这样 `safe` 的 cap 被限制为 3，append 时一定扩容，不会再写回 `base`。

### 5.5 copy 与 nil 切片 / 空切片
`copy(dst, src)` 把 src 的元素拷贝到 dst，返回实际拷贝的元素个数（取两者长度的较小值）：

```go
package main

import "fmt"

func main() {
    src := []int{1, 2, 3}
    dst := make([]int, len(src))
    n := copy(dst, src)
    fmt.Println("copy:", n, dst)

    var nilSlice []int    // nil
    emptySlice := []int{} // 非 nil，但长度为 0
    fmt.Println("nil 切片 == nil:", nilSlice == nil)
    fmt.Println("空切片 == nil:", emptySlice == nil)
    fmt.Println("len:", len(nilSlice), len(emptySlice))

    // nil 切片可以 append，但不能直接索引
    nilSlice = append(nilSlice, 1)
    fmt.Println("nil 切片 append 后:", nilSlice)
}
```

nil 切片和空切片看着都像「空」，但本质不同，见上面程序。

两者都可以 append，但**nil 切片不能直接访问元素**（会越界 panic）。

### 5.6 切片作为函数参数
切片作为参数时，传递的是「切片头」的拷贝（指针、len、cap 三个字段被拷贝），底层数组仍然是共享的：

```go
package main

import "fmt"

func modifySlice(s []int) {
    s[0] = 999       // 修改底层数组，函数外部可见
    s = append(s, 4) // 只是给局部变量重新赋值，外部看不到
}

// 想让 append 的结果对外可见，就把新切片返回去
func appendSlice(s []int) []int {
    return append(s, 4)
}

func main() {
    nums := []int{1, 2, 3}
    modifySlice(nums)
    fmt.Println(nums)

    nums2 := appendSlice(nums)
    fmt.Println("appendSlice 后:", nums2)
}
```

输出：

```latex
[999 2 3]
```

解释：

+ `s[0] = 999` 改的是共享的底层数组，所以外部能看到
+ `s = append(s, 4)` 修改的是函数内部的切片头，外部的 `nums` 的 len 不变，看不到新元素

如果希望函数内 append 的结果对外可见，要么返回新切片，要么传 `*[]int`。

### 5.7 本章注意事项
1. 数组是值类型，赋值即拷贝；切片是引用底层数组
2. `len` 是当前长度，`cap` 是容量，append 可能扩容
3. 切片截取共享底层数组，修改会互相影响
4. 三下标切片可以限制容量，避免意外写回原数组
5. nil 切片可以 append，但不能直接索引
6. 切片不能用 `==` 比较（只能和 nil 比较），逐元素比较用 `slices.Equal`（Go 1.21+）
7. 大量 append 前可以用 `make([]T, 0, n)` 预分配容量

---

## 第 6 章 复合类型之 Map 与 Struct
### 6.1 map 的增删改查
map 是键值对集合，用 `map[K]V` 声明：

```go
package main

import "fmt"

func main() {
    scores := map[string]int{
        "Alice": 90,
        "Bob":   85,
    }

    scores["Cindy"] = 95 // 增 / 改
    scores["Bob"] = 88
    delete(scores, "Alice")
    fmt.Println("map:", scores)

    // v, ok 模式：ok 表示 key 是否存在
    if v, ok := scores["Cindy"]; ok {
        fmt.Println("找到 Cindy:", v)
    }

    // 读取不存在的 key 返回零值，不会报错
    fmt.Println("不存在的 key:", scores["Nobody"])
    _, ok := scores["Nobody"]
    fmt.Println("是否存在:", ok)
}
```

读取时用 `v, ok := m[key]` 判断 key 是否存在，见上面程序。

如果直接读取不存在的 key，不会报错，而是返回**值类型的零值**，见上面程序。

所以不能靠「读到 0」判断 key 不存在，必须用 `ok`。

### 6.2 nil map 的坑
map 的零值是 nil。nil map 可以读、可以 range，但**不能写入**：

```go
package main

import "fmt"

func main() {
    var nilMap map[string]int
    fmt.Println("nil map == nil:", nilMap == nil)

    // nil map 可以读、可以 range
    fmt.Println("读取不存在的 key:", nilMap["x"])
    for k, v := range nilMap {
        fmt.Println(k, v)
    }

    // 但不能写入：下面这行会 panic
    // nilMap["x"] = 1 // panic: assignment to entry in nil map

    // 使用前必须初始化
    m := make(map[string]int)
    m["x"] = 1
    fmt.Println("make 后写入:", m)

    // 或者直接用字面量初始化
    m2 := map[string]int{"y": 2}
    fmt.Println("字面量:", m2)
}
```

使用前必须初始化，见上面程序中的 `make`。

或者直接用字面量初始化，见上面程序。

### 6.3 map 的三个重要特性
1. **无序**：遍历顺序不固定，每次运行可能不同。不要依赖遍历顺序。
2. **key 必须可比较**：不能是 slice、map、function。常用 string、int、struct（字段都可比较时）。
3. **非并发安全**：多个 goroutine 同时读写会触发竞态，需要加锁或用 `sync.Map`（见第 12 章）。

```go
package main

import "fmt"

func main() {
    scores := map[string]int{"Alice": 90, "Bob": 85, "Cindy": 95}

    // 遍历顺序不固定，每次运行可能不同
    for name, score := range scores {
        fmt.Printf("%s=%d ", name, score)
    }
    fmt.Println()

    // key 必须是可比较类型：slice、map、function 不能做 key
    // var bad map[[]int]int // 编译错误：invalid map key type
}
```

### 6.4 struct 的定义、初始化与值语义
struct 是一组字段的集合：

```go
package main

import "fmt"

type Person struct {
    Name string
    Age  int
    City string
}

func main() {
    // 三种初始化方式
    p1 := Person{Name: "张三", Age: 20, City: "北京"} // 具名，推荐
    p2 := Person{"李四", 25, "上海"}                  // 按位置，不推荐
    p3 := Person{Name: "王五"}                      // 其余字段取零值

    fmt.Println("struct:", p1, p2, p3)
    fmt.Println("访问字段:", p1.Name, p1.Age)
    fmt.Println("未初始化字段:", p3.Age, p3.City)

    // struct 是值类型：赋值是拷贝
    p4 := p1
    p4.Name = "赵六"
    fmt.Println("拷贝后:", p1.Name, p4.Name)

    // 用指针可以修改原对象，Go 会自动解引用
    p5 := &Person{Name: "钱七"}
    p5.Age = 30 // 等价于 (*p5).Age = 30
    fmt.Println("指针 struct:", p5.Name, p5.Age)
}
```

三种初始化方式见上面程序。

struct 是**值类型**，赋值是拷贝，见上面程序中的 `p4`。

用指针可以修改原对象，并且 Go 会自动解引用，见上面程序中的 `p5`。

### 6.5 struct tag 与反射
struct tag 是写在字段后面的字符串，常用 JSON、ORM 等库通过反射读取：

```go
package main

import (
    "encoding/json"
    "fmt"
    "reflect"
)

type User struct {
    ID    int    `json:"id"`
    Name  string `json:"name"`
    Email string `json:"email,omitempty"`
}

func main() {
    u := User{ID: 1, Name: "Tom"}

    // 通过反射读取 tag
    t := reflect.TypeOf(u)
    field, _ := t.FieldByName("Name")
    fmt.Println("json tag:", field.Tag.Get("json"))

    // tag 最常见的用途：JSON 序列化
    data, err := json.Marshal(u)
    if err != nil {
        fmt.Println("序列化失败:", err)
        return
    }
    fmt.Println("序列化:", string(data))
}
```

读取 tag 见上面程序。

`omitempty` 表示该字段为空值时序列化时省略。

### 6.6 匿名结构体与修改 map 中的 struct
匿名结构体适合临时配置：

```go
package main

import "fmt"

type Person struct {
    Name string
    Age  int
}

func main() {
    // 匿名结构体适合临时配置
    var config = struct {
        Host string
        Port int
    }{Host: "localhost", Port: 8080}
    fmt.Println("匿名结构体:", config.Host, config.Port)

    // map 中的 struct 字段不能直接修改，因为 map 元素不可寻址
    m := map[string]Person{"a": {Name: "A"}}
    // m["a"].Age = 18 // 编译错误：cannot assign to struct field

    // 正确做法：取出副本，修改后放回
    tmp := m["a"]
    tmp.Age = 18
    m["a"] = tmp
    fmt.Println("修改 map 中的 struct:", m["a"])
}
```

map 中的 struct 字段**不能直接修改**，因为 map 元素不可寻址，见上面程序。

### 6.7 本章注意事项
1. map 无序，遍历顺序不可依赖
2. nil map 可读不可写，写入前必须 make
3. map 的 key 必须可比较
4. map 非并发安全
5. struct 是值类型，赋值和传参都是拷贝
6. 修改 map 中的 struct 字段要先取出、再放回
7. 多行 struct 字面量最后一个字段也要有逗号
8. struct 只有在所有字段都可比较时才能用 `==` 比较

---

## 第 7 章 指针
### 7.1 取地址与解引用
Go 的指针只有两个基本操作：

+ `&x`：取变量 x 的地址，得到 `*T` 类型
+ `*p`：解引用，访问/修改 p 指向的值

```go
package main

import "fmt"

func main() {
    x := 10
    p := &x // p 的类型是 *int
    fmt.Println("x:", x, "p:", p, "*p:", *p)

    *p = 20 // 通过指针修改原值
    fmt.Println("修改后 x:", x)

    // Go 没有指针运算：p++、p + 1 都不允许
}
```

Go 有指针，但**没有指针运算**：不能 `p++`、`p + 1`，也不能在指针和整数之间随意转换。这比 C/C++ 安全很多。

### 7.2 值传递与指针传递
Go 默认是值传递。函数拿到的是参数的一份拷贝，修改拷贝不影响调用方：

```go
package main

import "fmt"

// 值传递：修改的是副本，不影响调用方
func changeValue(n int) {
    n = 100
}

// 指针传递：可以修改原值
func changeByPointer(n *int) {
    *n = 100
}

func main() {
    a := 1
    changeValue(a)
    fmt.Println("值传递后 a:", a)

    b := 1
    changeByPointer(&b)
    fmt.Println("指针传递后 b:", b)
}
```

传指针则可以修改原值，见上面程序中的 `changeByPointer`。

### 7.3 new 分配零值指针
`new(T)` 分配一块 T 类型的内存，内容为零值，返回 `*T`：

```go
package main

import "fmt"

type Person struct {
    Name string
}

func main() {
    // new(T) 分配零值并返回 *T
    ip := new(int)
    fmt.Println("new(int):", *ip)
    *ip = 42
    fmt.Println("修改后:", *ip)

    // 结构体更常用 &T{} 写法
    p := &Person{Name: "张三"}
    fmt.Println("结构体指针:", p.Name)
}
```

日常更常用的是 `&T{}`（结构体字面量取地址），见上面程序。

### 7.4 nil 指针
指针的零值是 nil。对 nil 指针解引用会 panic：

```go
package main

import "fmt"

func main() {
    var nilPtr *int
    fmt.Println("nilPtr == nil:", nilPtr == nil)

    // *nilPtr = 1 // panic: nil pointer dereference

    // 使用前判断 nil
    if nilPtr != nil {
        fmt.Println(*nilPtr)
    } else {
        fmt.Println("指针为 nil，不能解引用")
    }
}
```

使用指针前判断 nil 是基本习惯，特别是函数参数和结构体字段。

### 7.5 值接收者与指针接收者
方法可以定义在值上，也可以定义在指针上：

```go
package main

import "fmt"

type Counter struct {
    value int
}

// 值接收者：操作的是副本
func (c Counter) addValue() {
    c.value++
}

// 指针接收者：操作的是原对象
func (c *Counter) addPointer() {
    c.value++
}

func main() {
    c := Counter{}
    c.addValue()
    fmt.Println("值接收者后:", c.value)

    c.addPointer()
    fmt.Println("指针接收者后:", c.value)
}
```

调用效果见上面程序。

选择建议：

+ 需要修改接收者 → 指针接收者
+ 结构体较大 → 指针接收者，避免拷贝
+ 其他情况保持同一类型的方法风格一致即可
+ 一旦某个方法用了指针接收者，通常该类型的方法都用指针接收者

### 7.6 使用场景与限制
适合用指针的场景：

1. 需要修改调用方传入的值
2. 结构体较大，避免按值拷贝
3. 需要表达「可能不存在」（nil）
4. 方法需要修改接收者
5. 需要在多个地方共享同一份数据

Go 指针的限制与特点：

+ 没有指针运算
+ 有垃圾回收，不需要手动 free
+ 返回局部变量的地址是安全的，Go 会通过逃逸分析把它分配到堆上
+ `unsafe.Pointer` 可以绕过类型系统，但日常开发不应使用

### 7.7 本章注意事项
1. Go 默认值传递，指针是显式选择
2. nil 指针解引用会 panic
3. 指针接收者与值接收者影响方法集和接口实现（第 8 章）
4. 不要为了「显得高效」而滥用指针，小对象用值更清晰
5. 指针没有算术运算，不需要手动管理内存

---

## 第 8 章 方法与接口
### 8.1 方法定义与接收者
方法是带接收者的函数，接收者写在 `func` 和函数名之间：

```go
package main

import "fmt"

type Rect struct {
    Width, Height float64
}

// 值接收者
func (r Rect) Area() float64 {
    return r.Width * r.Height
}

// 指针接收者
func (r *Rect) Scale(f float64) {
    r.Width *= f
    r.Height *= f
}

func main() {
    r := Rect{Width: 3, Height: 4}
    fmt.Println("面积:", r.Area())
    r.Scale(2) // 等价于 (&r).Scale(2)
    fmt.Println("缩放后:", r)
}
```

调用时 Go 会自动取地址或解引用，见上面程序。

### 8.2 方法集与接口满足关系
方法集决定了一个类型能实现哪些接口：

| 类型 | 方法集包含 |
| --- | --- |
| `T` | 所有**值接收者**方法 |
| `*T` | 所有值接收者方法 + 所有指针接收者方法 |


推论：

+ 如果接口方法都是值接收者实现的，`T` 和 `*T` 都满足该接口
+ 如果接口方法中有指针接收者实现的，只有 `*T` 满足该接口

```go
package main

import "fmt"

type Rect struct {
    Width, Height float64
}

func (r Rect) Area() float64 { return r.Width * r.Height }
func (r Rect) String() string {
    return fmt.Sprintf("Rect(%.1fx%.1f)", r.Width, r.Height)
}

type Shape interface {
    Area() float64
    String() string
}

type Speaker interface{ Speak() string }

type Cat struct{ Name string }

// 值接收者：Cat 和 *Cat 的方法集里都有 Speak
func (c Cat) Speak() string { return c.Name + "：喵～" }

// 指针接收者：只有 *Cat 的方法集里有 Rename
func (c *Cat) Rename(name string) { c.Name = name }

func methodSetDemo() {
    // 值接收者方法：Cat 和 *Cat 都能赋给接口
    var s1 Speaker = Cat{Name: "咪咪"}
    var s2 Speaker = &Cat{Name: "花花"}
    fmt.Println("方法集:", s1.Speak(), "/", s2.Speak())

    // 如果 Speak 改成指针接收者，下面这行就无法编译：
    // var s3 Speaker = Cat{Name: "灰灰"}
    // Cat does not implement Speaker (method Speak has pointer receiver)

    cat := Cat{Name: "豆豆"}
    cat.Rename("新名字") // 变量可寻址，Go 自动取地址
    fmt.Println("重命名后:", cat.Name)
}

func main() {
    // Rect 的 Area 和 String 都是值接收者，所以 Rect 和 *Rect 都满足 Shape
    var s Shape = Rect{Width: 3, Height: 4}
    fmt.Println("Shape:", s.String(), s.Area())

    methodSetDemo()
}
```

再看一个更完整的例子，重点是指针接收者对接口实现的影响，见上面程序中的 `Cat`。

### 8.3 接口的隐式实现
Go 的接口是**隐式实现**的：不需要写 `implements`，只要方法集匹配，就自动满足接口。

```go
package main

import (
    "fmt"
    "math"
)

type Shape interface {
    Area() float64
    String() string
}

type Rect struct {
    Width, Height float64
}

func (r Rect) Area() float64  { return r.Width * r.Height }
func (r Rect) String() string { return "Rect" }

type Circle struct{ R float64 }

func (c Circle) Area() float64  { return math.Pi * c.R * c.R }
func (c Circle) String() string { return fmt.Sprintf("Circle(r=%.1f)", c.R) }

func main() {
    // Rect、Circle 都没有写 implements，但都满足 Shape
    var s Shape = Rect{Width: 3, Height: 4}
    fmt.Println(s.String(), s.Area())

    s = Circle{R: 2}
    fmt.Println(s.String(), s.Area())
}
```

这是 Go 和 Java 最大的差异之一。好处是：接口可以由使用方定义，不需要修改被使用的类型。

### 8.4 接口作为参数、类型断言与 type switch
接口作为参数，实现「面向接口编程」：

```go
package main

import (
    "fmt"
    "math"
)

type Shape interface {
    Area() float64
    String() string
}

type Rect struct {
    Width, Height float64
}

func (r Rect) Area() float64  { return r.Width * r.Height }
func (r Rect) String() string { return "Rect" }

type Circle struct{ R float64 }

func (c Circle) Area() float64  { return math.Pi * c.R * c.R }
func (c Circle) String() string { return fmt.Sprintf("Circle(r=%.1f)", c.R) }

// 接口作为参数：面向接口编程
func printShape(s Shape) {
    fmt.Printf("%s 面积=%.2f\n", s, s.Area())
}

// type switch：根据动态类型分支
func describe(i any) {
    switch v := i.(type) {
    case int:
        fmt.Println("int:", v)
    case string:
        fmt.Println("string:", v)
    case Shape:
        fmt.Println("Shape:", v.String(), v.Area())
    default:
        fmt.Printf("其他类型: %T\n", v)
    }
}

func main() {
    printShape(Rect{Width: 3, Height: 4})
    printShape(Circle{R: 2})

    // 类型断言：从接口取回具体类型
    var s Shape = Rect{Width: 3, Height: 4}
    if rect, ok := s.(Rect); ok {
        fmt.Println("断言成功:", rect.Width)
    }

    describe(42)
    describe("hello")
    describe(Circle{R: 1})
}
```

类型断言用于从接口取回具体类型，见上面程序。

`type switch` 可以根据动态类型分支，见上面程序的 `describe`。

### 8.5 嵌入（组合）替代继承
Go 没有继承，用**嵌入**实现组合：

```go
package main

import "fmt"

type Animal struct {
    Name string
}

func (a Animal) Speak() string {
    return a.Name + " 发出声音"
}

type Dog struct {
    Animal // 嵌入
    Breed  string
}

// Dog 自己定义同名方法，会遮蔽嵌入的 Animal.Speak
func (d Dog) Speak() string {
    return d.Name + " 汪汪叫"
}

func main() {
    d := Dog{Animal: Animal{Name: "旺财"}, Breed: "柴犬"}
    fmt.Println("提升的字段:", d.Name)
    fmt.Println("覆盖的方法:", d.Speak())
    fmt.Println("显式调用嵌入方法:", d.Animal.Speak())
}
```

嵌入后，`Dog` 自动获得 `Animal` 的字段和方法，见上面程序。

如果 `Dog` 自己定义了同名方法，会**遮蔽**嵌入的方法，见上面程序。

注意：这是组合，不是继承。`Dog` 不是 `Animal` 的子类，也不存在多态继承体系。需要多态时用接口。

### 8.6 空接口 any 与 typed nil 陷阱
`any` 是 `interface{}` 的别名，表示任意类型：

```go
package main

import "fmt"

type Rect struct {
    Width, Height float64
}

func (r Rect) Area() float64  { return r.Width * r.Height }
func (r Rect) String() string { return "Rect" }

type Shape interface {
    Area() float64
    String() string
}

func main() {
    // any 可以装任意类型
    var x any = 42
    x = "hello"
    x = Rect{Width: 3, Height: 4}
    fmt.Println("any:", x)

    // typed nil：接口内部是 (类型=*Rect, 值=nil)
    var p *Rect
    var sh Shape = p
    fmt.Println("接口 == nil ?", sh == nil) // false

    // 正确判断：先类型断言，再判断指针
    if rect, ok := sh.(*Rect); ok && rect == nil {
        fmt.Println("接口里的指针是 nil")
    }
}
```

**typed nil 陷阱**是最容易出错的地方。接口内部保存的是「类型 + 值」二元组。把一个 nil 指针赋给接口后，接口本身不是 nil，见上面程序。

正确判断方式是先做类型断言，见上面程序。

避免这个坑的根本方法是：**不要返回 nil 指针作为接口值**，需要返回 nil 时直接 `return nil`。

### 8.7 本章注意事项
1. 接口是隐式实现的，不需要 implements
2. 接口应尽量小，并由使用方定义
3. 指针接收者的方法只有 `*T` 能满足接口
4. 嵌入是组合，不是继承
5. 接口判空要小心 typed nil
6. 类型断言用 `v, ok := x.(T)`，不要用会 panic 的单返回值形式

---

## 第 9 章 泛型
### 9.1 泛型函数与类型参数
泛型让函数可以处理「任意类型」，类型参数写在函数名后的方括号里：

```go
package main

import "fmt"

func PrintSlice[T any](s []T) {
    for _, v := range s {
        fmt.Print(v, " ")
    }
    fmt.Println()
}

func Map[T, U any](s []T, f func(T) U) []U {
    result := make([]U, 0, len(s))
    for _, v := range s {
        result = append(result, f(v))
    }
    return result
}

func main() {
    PrintSlice([]int{1, 2, 3})
    PrintSlice([]string{"a", "b"})

    doubled := Map([]int{1, 2, 3}, func(x int) int { return x * 2 })
    fmt.Println("Map:", doubled)
}
```

`T` 是类型参数，`any` 是约束，表示「任意类型」。可以有多个类型参数，见上面程序中的 `Map`。

### 9.2 类型约束
约束规定类型参数必须满足的条件。常用的有：

+ `any`：任意类型
+ `comparable`：可以用 `==` / `!=` 比较的类型
+ 自定义接口约束

```go
package main

import "fmt"

// comparable：可以用 == / != 比较的类型
func Contains[T comparable](s []T, target T) bool {
    for _, v := range s {
        if v == target {
            return true
        }
    }
    return false
}

// 自定义约束：类型集
type Number interface {
    ~int | ~int64 | ~float64
}

func Sum[T Number](s []T) T {
    var total T
    for _, v := range s {
        total += v
    }
    return total
}

func main() {
    fmt.Println("Contains int:", Contains([]int{1, 2, 3}, 2))
    fmt.Println("Contains string:", Contains([]string{"a", "b"}, "c"))
    fmt.Println("Sum int:", Sum([]int{1, 2, 3}))
    fmt.Println("Sum float64:", Sum([]float64{1.5, 2.5}))
}
```

自定义约束见上面程序。

### 9.3 类型集与 ~T
约束里的 `|` 表示「或」，构成一个类型集。`~T` 表示「底层类型是 T 的所有类型」：

```go
package main

import "fmt"

type Number interface {
    ~int | ~int64 | ~float64
}

func Sum[T Number](s []T) T {
    var total T
    for _, v := range s {
        total += v
    }
    return total
}

type MyInt int

func main() {
    // MyInt 的底层类型是 int，所以满足 ~int
    fmt.Println("Sum MyInt:", Sum([]MyInt{1, 2, 3}))

    // 如果约束写成 int | int64，MyInt 不满足；
    // 加 ~ 才能覆盖底层类型相同的自定义类型。
}
```

如果约束写成 `int | int64`，那么 `MyInt` 就不满足，因为它是新定义的类型，不是 `int` 本身。加 `~` 才能覆盖底层类型相同的自定义类型。

### 9.4 泛型类型
类型也可以带类型参数，例如一个泛型栈：

```go
package main

import "fmt"

type Stack[T any] struct {
    items []T
}

func (s *Stack[T]) Push(v T) {
    s.items = append(s.items, v)
}

func (s *Stack[T]) Pop() (T, bool) {
    var zero T
    if len(s.items) == 0 {
        return zero, false // 返回类型参数的零值
    }
    v := s.items[len(s.items)-1]
    s.items = s.items[:len(s.items)-1]
    return v, true
}

func main() {
    var stack Stack[string]
    stack.Push("a")
    stack.Push("b")

    v, ok := stack.Pop()
    fmt.Println("Pop:", v, ok)

    v, ok = stack.Pop()
    fmt.Println("Pop:", v, ok)

    v, ok = stack.Pop()
    fmt.Println("空栈:", v, ok)
}
```

使用示例见上面程序。

注意 `Pop` 在空栈时要返回类型参数的**零值**，所以先声明 `var zero T`。

### 9.5 类型推导与显式实例化
大多数情况下编译器能根据参数推断类型参数：

```go
package main

import "fmt"

func Map[T, U any](s []T, f func(T) U) []U {
    result := make([]U, 0, len(s))
    for _, v := range s {
        result = append(result, f(v))
    }
    return result
}

// 无法从参数推断类型的泛型函数，只能显式实例化
func Zero[T any]() T {
    var zero T
    return zero
}

func main() {
    // 类型推导：编译器根据参数推断 T 和 U
    doubled := Map([]int{1, 2, 3}, func(x int) int { return x * 2 })
    fmt.Println("类型推导:", doubled)

    // 显式指定类型参数
    strs := Map[int, string]([]int{1, 2}, func(x int) string {
        return fmt.Sprint("v", x)
    })
    fmt.Println("显式指定:", strs)

    z := Zero[int]()
    fmt.Println("Zero[int]:", z)
}
```

也可以显式指定类型参数，见上面程序。

### 9.6 泛型的限制与适用场景
限制：

1. **不支持泛型方法**：只有泛型类型上的方法，不能给普通类型加类型参数方法
2. 不能对类型参数调用约束中未声明的方法
3. 泛型不是「模板元编程」，没有编译期分支等能力

与 Java 泛型的区别：

| Go | Java |
| --- | --- |
| 编译期实例化，每种类型生成具体代码 | 类型擦除 |
| 没有通配符、没有协变/逆变 | 有 `? extends` / `? super` |
| 约束用接口/类型集表达 | 约束用 `extends` / `super` |


适用场景：

+ 容器（栈、队列、缓存）
+ 通用算法（Map、Filter、Reduce）
+ 需要类型安全地处理多种类型时

不适合：普通业务代码。能用接口清晰表达时，优先用接口，避免为了泛型而泛型。

### 9.7 本章注意事项
1. 泛型是编译期实例化，不是类型擦除
2. 不支持泛型方法
3. 约束中的 `~T` 表示底层类型为 T
4. 泛型适合容器和算法，不要滥用
5. 简单场景优先用接口

---

## 第 10 章 错误处理
### 10.1 error 是接口
Go 的错误不是异常，而是一个普通返回值。`error` 是一个接口：

```go
package main

import (
    "errors"
    "fmt"
)

// error 接口的定义（标准库已预声明，这里仅作说明）：
// type error interface {
//	Error() string
// }

func findUser(id int) (string, error) {
    if id <= 0 {
        return "", errors.New("记录不存在")
    }
    return "user-1", nil
}

func main() {
    // 创建错误
    err1 := errors.New("记录不存在")
    err2 := fmt.Errorf("参数 %d 不合法", 3)
    fmt.Println(err1)
    fmt.Println(err2)

    // 标准处理写法：error 作为最后一个返回值，调用方必须检查
    user, err := findUser(1)
    if err != nil {
        fmt.Println("错误:", err)
    } else {
        fmt.Println("用户:", user)
    }
}
```

创建错误见上面程序。

处理错误的标准写法也见上面程序。

约定：**error 作为最后一个返回值**，调用方必须检查。

### 10.2 哨兵错误与 errors.Is
哨兵错误是包级变量，用来表示某类固定错误：

```go
package main

import (
    "errors"
    "fmt"
)

// 哨兵错误：包级变量，表示某类固定错误
var ErrNotFound = errors.New("记录不存在")

func findUser(id int) (string, error) {
    if id <= 0 {
        return "", ErrNotFound
    }
    return "user-1", nil
}

func main() {
    _, err := findUser(-1)
    if errors.Is(err, ErrNotFound) {
        fmt.Println("记录不存在")
    }

    // 包装后，errors.Is 仍会沿错误链找到原始错误
    wrapped := fmt.Errorf("查询用户失败: %w", ErrNotFound)
    fmt.Println("包装后:", wrapped)
    fmt.Println("errors.Is:", errors.Is(wrapped, ErrNotFound))
}
```

判断时用 `errors.Is`，而不是 `==` 或字符串比较，见上面程序。

`errors.Is` 会沿着错误链查找，因此即使错误被包装过也能判断出来。

### 10.3 自定义错误类型与 errors.As
需要携带更多信息时，定义自己的错误类型，只要实现 `Error() string` 即可：

```go
package main

import (
    "errors"
    "fmt"
)

type ValidationError struct {
    Field string
    Msg   string
}

// 只要实现 Error() string，就满足 error 接口
func (e *ValidationError) Error() string {
    return fmt.Sprintf("字段 %s 校验失败: %s", e.Field, e.Msg)
}

func validateAge(age int) error {
    if age < 0 {
        return &ValidationError{Field: "age", Msg: "不能为负数"}
    }
    return nil
}

func main() {
    err := validateAge(-1)

    // errors.As：把错误还原成具体类型
    var ve *ValidationError
    if errors.As(err, &ve) {
        fmt.Println("字段:", ve.Field, "信息:", ve.Msg)
    }
}
```

产生这个错误的函数见上面程序。

用 `errors.As` 把错误还原成具体类型，见上面程序。

### 10.4 错误包装与错误链
用 `%w` 包装错误，既保留上下文，又保留原始错误：

```go
package main

import (
    "errors"
    "fmt"
)

var ErrNotFound = errors.New("记录不存在")

func loadConfig() error {
    err := ErrNotFound
    // %w 包装错误，保留错误链
    return fmt.Errorf("加载配置失败: %w", err)
}

func main() {
    err := loadConfig()
    fmt.Println(err)
    fmt.Println("errors.Is:", errors.Is(err, ErrNotFound))

    // 多个错误可以用 errors.Join 合并
    e1 := errors.New("错误1")
    e2 := errors.New("错误2")
    joined := errors.Join(e1, e2)
    fmt.Println("Join:", joined)
    fmt.Println("包含错误1:", errors.Is(joined, e1))
}
```

包装后仍然可以用 `errors.Is` 判断原始错误，见上面程序。

`%v` 和 `%w` 的区别：

+ `%v`：只拼接错误文本，丢失错误链
+ `%w`：保留错误链，可以用 `errors.Is` / `errors.As`

多个错误可以用 `errors.Join` 合并，见上面程序。

### 10.5 panic / recover 与 error 的边界
+ **预期内的失败**：返回 error，例如参数不合法、文件不存在、网络超时
+ **程序 bug**：panic，例如数组越界、空指针、不可能出现的分支
+ **库代码**：不要随便 panic，应该把错误返回给调用方
+ **服务入口**：可以用 recover 做兜底，避免一个请求拖垮整个进程

```go
package main

import "fmt"

func mustPositive(n int) int {
    if n <= 0 {
        panic("参数必须为正数") // 表示调用方违反了约定，是 bug
    }
    return n
}

func main() {
    // 匿名函数 + defer recover，把 panic 收在当前调用内
    func() {
        defer func() {
            if r := recover(); r != nil {
                fmt.Println("recover 捕获:", r)
            }
        }()
        mustPositive(-5)
    }()

    fmt.Println("程序继续往下执行，没有退出")
}
```

如果这个 panic 出现在会被复用的入口（如 HTTP handler）里，就要用 recover 兜底，避免整个进程退出，见上面程序中的 recover 示例。

### 10.6 错误处理的常见约定
1. 不要忽略 error：`_` 只能用于确实不关心的场景
2. 不要用字符串比较错误，用 `errors.Is` / `errors.As`
3. 包装错误用 `%w`，保留错误链
4. 错误信息要包含上下文，但避免重复堆叠
5. 不要在底层既打日志又返回错误，通常交给上层统一处理
6. 自定义错误类型适合需要携带结构化信息的场景

### 10.7 本章注意事项
1. error 是接口，不是异常
2. 哨兵错误用 errors.Is 判断
3. 自定义错误用 errors.As 提取
4. `%w` 保留错误链，`%v` 不保留
5. panic 只用于不可恢复的错误
6. 库代码不要 panic

---

## 第 11 章 并发之 goroutine 与 channel
### 11.1 goroutine
在函数调用前加 `go` 关键字，就能让它在新的 goroutine 中并发执行：

```go
package main

import (
    "fmt"
    "time"
)

func main() {
    done := make(chan struct{})

    go func() {
        fmt.Println("goroutine 执行中")
        time.Sleep(100 * time.Millisecond)
        close(done) // 通知主 goroutine 完成
    }()

    <-done // 等待
    fmt.Println("主 goroutine 继续")
}
```

关键点：

+ goroutine 非常轻量，初始栈只有几 KB，可以同时运行成千上万个
+ **主 goroutine 退出后，程序立即结束**，其他 goroutine 会被强制终止
+ 所以主 goroutine 通常需要用 channel 或 WaitGroup 等待其他 goroutine

### 11.2 channel 的基本用法
channel 是 goroutine 之间通信的管道，用 `make(chan T)` 创建：

```go
package main

import "fmt"

func main() {
    // 无缓冲 channel：发送和接收同步交接
    ch := make(chan int)
    go func() {
        ch <- 42
    }()
    fmt.Println("无缓冲接收:", <-ch)

    // 有缓冲 channel：缓冲区未满时不阻塞
    buffered := make(chan string, 2)
    buffered <- "a"
    buffered <- "b"
    fmt.Println("有缓冲接收:", <-buffered, <-buffered)
}
```

无缓冲 channel 的发送和接收是**同步交接**：发送方会阻塞，直到有接收方准备好；接收方也会阻塞，直到有数据。

有缓冲 channel 可以先把数据放进缓冲区，见上面程序。

阻塞规则：

| 操作 | 无缓冲 | 有缓冲（容量 n） |
| --- | --- | --- |
| 发送 | 必须有人接收 | 缓冲区未满时不阻塞，满了阻塞 |
| 接收 | 必须有人发送 | 缓冲区非空时不阻塞，空了阻塞 |


### 11.3 close 与 range
关闭 channel 用 `close(ch)`。关闭后：

+ `range` 会先把缓冲区里剩余的数据读完，然后结束循环
+ 再接收会立即返回零值，用 `ok` 判断 channel 是否已关闭

```go
package main

import "fmt"

func main() {
    nums := make(chan int, 3)
    nums <- 1
    nums <- 2
    nums <- 3
    close(nums)

    // range 会读完缓冲区剩余数据，然后结束
    for v := range nums {
        fmt.Print(v, " ")
    }
    fmt.Println()

    // 关闭后再接收会立即返回零值，用 ok 判断
    v, ok := <-nums
    fmt.Println("关闭后读取:", v, ok)

    // 向已关闭的 channel 发送会 panic
    // nums <- 4 // panic: send on closed channel
}
```

规则：

1. **只有发送方应该关闭 channel**，接收方不要关闭
2. 不要重复关闭，也不要向已关闭的 channel 发送，否则 panic
3. 关闭 nil channel 也会 panic

### 11.4 select 多路复用
`select` 可以同时等待多个 channel 操作，哪个就绪就执行哪个：

```go
package main

import (
    "fmt"
    "time"
)

func main() {
    ch1 := make(chan string)
    ch2 := make(chan string)

    go func() {
        time.Sleep(50 * time.Millisecond)
        ch1 <- "来自 ch1"
    }()
    go func() {
        time.Sleep(100 * time.Millisecond)
        ch2 <- "来自 ch2"
    }()

    // 哪个分支就绪就执行哪个
    for i := 0; i < 2; i++ {
        select {
        case msg := <-ch1:
            fmt.Println(msg)
        case msg := <-ch2:
            fmt.Println(msg)
        }
    }

    // 超时控制
    slow := make(chan int)
    select {
    case v := <-slow:
        fmt.Println("收到:", v)
    case <-time.After(100 * time.Millisecond):
        fmt.Println("超时")
    }

    // 非阻塞接收
    select {
    case v := <-slow:
        fmt.Println("有数据:", v)
    default:
        fmt.Println("暂无数据")
    }
}
```

多个分支同时就绪时，`select` 会**随机**选择一个，避免饥饿。

超时控制见上面程序。

非阻塞接收也见上面程序。

### 11.5 单向 channel
函数参数可以限制 channel 的方向，提高可读性和安全性：

```go
package main

import "fmt"

// jobs 只读，results 只写
func worker(id int, jobs <-chan int, results chan<- int) {
    for job := range jobs {
        results <- job * 2
    }
}

func main() {
    jobs := make(chan int)
    results := make(chan int)

    go worker(1, jobs, results)

    jobs <- 21
    close(jobs)

    fmt.Println("结果:", <-results)
}
```

+ `<-chan T`：只读
+ `chan<- T`：只写
+ `chan T`：可读可写

注意方向是「相对当前函数」而言的。

### 11.6 worker pool
worker pool 是经典的并发模式：固定数量的 worker 从任务队列取任务，结果写入结果队列。

```go
package main

import "fmt"

func worker(id int, jobs <-chan int, results chan<- int) {
    for job := range jobs {
        results <- job * 2
    }
}

func main() {
    jobs := make(chan int, 5)
    results := make(chan int, 5)

    // 启动 3 个 worker
    for w := 1; w <= 3; w++ {
        go worker(w, jobs, results)
    }

    // 发送任务
    for j := 1; j <= 5; j++ {
        jobs <- j
    }
    close(jobs) // 关闭任务 channel，worker 的 range 会结束

    // 任务数量固定，按数量收集结果
    for r := 1; r <= 5; r++ {
        fmt.Print(<-results, " ")
    }
    fmt.Println()
}
```

要点：

1. worker 用 `for range jobs`，jobs 关闭后自动退出
2. 发送完任务后关闭 jobs
3. 结果数量和任务数量一致时，可以按数量接收

### 11.7 并发注意事项与常见陷阱
1. 主 goroutine 退出会导致其他 goroutine 被强制结束
2. 无缓冲 channel 是同步交接，容易死锁
3. 只有发送方关闭 channel，且不要重复关闭
4. nil channel 会永久阻塞，可用于 select 中临时禁用分支
5. 只读/只写 channel 用 `<-chan T` / `chan<- T`
6. goroutine 泄漏：启动后没有退出路径，会一直占用内存
7. 用 `go run -race` / `go test -race` 检测数据竞争

---

## 第 12 章 并发之 sync 与 context
### 12.1 WaitGroup：等待一组 goroutine
`sync.WaitGroup` 用来等待多个 goroutine 全部完成：

```go
package main

import (
    "fmt"
    "sync"
    "time"
)

func main() {
    var wg sync.WaitGroup

    for i := 1; i <= 3; i++ {
        wg.Add(1) // 必须在启动 goroutine 前调用
        go func(id int) {
            defer wg.Done()
            time.Sleep(50 * time.Millisecond)
            fmt.Println("goroutine", id, "完成")
        }(i)
    }

    wg.Wait() // 阻塞直到计数归零
}
```

三个方法：

+ `Add(n)`：计数加 n
+ `Done()`：计数减 1，通常 `defer wg.Done()`
+ `Wait()`：阻塞到计数为 0

常见错误是把 `Add` 写在 goroutine 内部，可能导致 `Wait` 提前返回。

### 12.2 Mutex：保护共享数据
多个 goroutine 同时读写同一个变量会产生数据竞争。用 `sync.Mutex` 加锁保护：

```go
package main

import (
    "fmt"
    "sync"
)

type SafeCounter struct {
    mu sync.Mutex
    n  int
}

func (c *SafeCounter) Inc() {
    c.mu.Lock()
    defer c.mu.Unlock() // 加锁后立即 defer 解锁
    c.n++
}

func (c *SafeCounter) Value() int {
    c.mu.Lock()
    defer c.mu.Unlock()
    return c.n
}

func main() {
    counter := &SafeCounter{}
    var wg sync.WaitGroup

    for i := 0; i < 100; i++ {
        wg.Add(1)
        go func() {
            defer wg.Done()
            counter.Inc()
        }()
    }

    wg.Wait()
    fmt.Println("计数器:", counter.Value())
}
```

要点：

1. `Lock` 后必须 `Unlock`，用 defer 最安全
2. Mutex **不可重入**：同一 goroutine 重复 Lock 会死锁
3. 不要复制包含 Mutex 的结构体（赋值、传参都会复制锁）
4. 读多写少可以用 `sync.RWMutex`

### 12.3 atomic：无锁原子操作
简单的计数可以用 `sync/atomic`，避免加锁开销：

```go
package main

import (
    "fmt"
    "sync"
    "sync/atomic"
)

func main() {
    var atomicCount atomic.Int64
    var wg sync.WaitGroup

    for i := 0; i < 100; i++ {
        wg.Add(1)
        go func() {
            defer wg.Done()
            atomicCount.Add(1)
        }()
    }

    wg.Wait()
    fmt.Println("atomic 计数:", atomicCount.Load())
}
```

常用方法：`Add`、`Load`、`Store`、`Swap`、`CompareAndSwap`。

atomic 适合单个变量的简单操作；复杂逻辑仍然要用 Mutex。

### 12.4 sync.Once：只执行一次
`sync.Once` 保证某个函数在并发环境下只执行一次，常用于初始化：

```go
package main

import (
    "fmt"
    "sync"
)

func main() {
    var once sync.Once

    for i := 0; i < 3; i++ {
        once.Do(func() {
            fmt.Println("这段代码只会执行一次")
        })
    }
}
```

即使多个 goroutine 同时调用 `Do`，也只有一个会执行。

### 12.5 context：超时与取消
`context.Context` 用于在多个 goroutine 之间传递取消信号、超时和请求范围的值。

超时控制。标准做法是把 `ctx` 作为函数的第一个参数传下去，而不是在函数里自己造：

```go
package main

import (
    "context"
    "fmt"
    "time"
)

// 任务需要 200ms；ctx 作为第一个参数传下去
func slowTask(ctx context.Context) error {
    select {
    case <-time.After(200 * time.Millisecond):
        return nil // 任务完成
    case <-ctx.Done():
        return ctx.Err() // 被取消或超时
    }
}

func main() {
    // 超时控制：任务 200ms，超时 100ms
    ctx, cancel := context.WithTimeout(context.Background(), 100*time.Millisecond)
    defer cancel()
    if err := slowTask(ctx); err != nil {
        fmt.Println("任务失败:", err)
    }

    // 手动取消
    ctx2, cancel2 := context.WithCancel(context.Background())
    go func() {
        time.Sleep(50 * time.Millisecond)
        cancel2()
    }()
    <-ctx2.Done()
    fmt.Println("收到取消信号:", ctx2.Err())
}
```

手动取消也见上面程序。

常见 API：

+ `context.Background()`：根 context
+ `WithCancel`：手动取消
+ `WithTimeout`：超时取消
+ `WithDeadline`：到某个时间点取消
+ `WithValue`：携带请求范围的值

使用规则：

1. context 作为函数的**第一个参数**，命名为 `ctx`
2. 不要把 context 存到结构体里
3. 不要传 nil，没有就用 `context.Background()`
4. `WithValue` 只放请求范围的数据，不要放业务参数
5. 即使提前返回，也要调用 `cancel()`（通常 `defer cancel()`）

### 12.6 本章注意事项
1. `WaitGroup.Add` 要在启动 goroutine 前调用
2. Mutex 不可重入，不要复制带锁的结构体
3. atomic 适合简单计数，复杂逻辑用 Mutex
4. `sync.Once` 适合并发安全的单次初始化
5. context 必须调用 cancel 释放资源
6. 共享数据优先考虑 channel 通信，其次才是加锁
7. 并发代码一定要用 `-race` 验证

---

## 第 13 章 语言陷阱与惯用法
这一章把前面散落的坑集中复盘一遍。每个坑都给出代码和结果，建议实际跑一遍加深印象。

### 13.1 切片共享底层数组
```go
package main

import "fmt"

func main() {
    a := []int{1, 2, 3, 4}
    b := a[1:3] // b 和 a 共享底层数组
    b[0] = 100
    fmt.Println("共享底层数组:", a)

    // 不想互相影响：用 copy 拷贝一份
    c := make([]int, 2)
    copy(c, a[1:3])
    c[0] = 200
    fmt.Println("拷贝后:", a, c)
}
```

修改 `b` 会影响 `a`。如果不想互相影响，用 `copy` 拷贝一份，见上面程序。

### 13.2 append 扩容后不再共享
```go
package main

import "fmt"

func main() {
    s := make([]int, 2, 2) // len=2 cap=2
    s2 := append(s, 3)     // 容量不足，分配新数组
    s2[0] = 999

    fmt.Println("s:", s, "s2:", s2)
    // append 触发扩容后，s2 指向新数组，和 s 彻底分离
}
```

append 触发扩容后，`s2` 指向新数组，和 `s` 彻底分离。这也说明：**append 的返回值一定要接住**。

### 13.3 range 拿到的是副本
```go
package main

import "fmt"

type Item struct{ N int }

func main() {
    items := []Item{{1}, {2}}

    // 修改的是 range 的副本，原切片不变
    for _, it := range items {
        it.N = 100
    }
    fmt.Println("range 副本:", items)

    // 要修改原元素必须用下标
    for i := range items {
        items[i].N = 100
    }
    fmt.Println("用下标修改:", items)
}
```

要修改原元素必须用下标，见上面程序。

### 13.4 defer 参数立即求值
```go
package main

import "fmt"

func argEval() {
    x := 1
    defer fmt.Println("defer 参数:", x) // 参数在此时求值，捕获 1
    x = 2
    fmt.Println("argEval 结束时 x:", x)
}

func closureEval() {
    x := 1
    // 闭包在函数返回时才读取 x，捕获最终值 2
    defer func() {
        fmt.Println("defer 闭包:", x)
    }()
    x = 2
    fmt.Println("closureEval 结束时 x:", x)
}

func main() {
    argEval()
    closureEval()
}
```

函数结束时输出的是 `x: 1`，不是 2。需要读取最终值就用闭包，见上面程序中的 `closureEval`。

### 13.5 nil map 写入会 panic
```go
package main

import "fmt"

func main() {
    var m map[string]int
    // m["a"] = 1 // panic: assignment to entry in nil map

    // nil map 可以读、可以 range
    fmt.Println("nil map 读取:", m["a"])
    for k, v := range m {
        fmt.Println(k, v)
    }

    // 写入前必须初始化
    m = make(map[string]int)
    m["a"] = 1
    fmt.Println("make 后写入:", m)
}
```

nil map 可以读、可以 range，但写入前必须初始化。

### 13.6 typed nil 接口不等于 nil
```go
package main

import "fmt"

type MyError struct{}

func (e *MyError) Error() string { return "my error" }

// 错误示范：返回 nil 指针，接口内部是 (*MyError, nil)
func getErr() error {
    var p *MyError
    return p
}

// 正确做法：直接返回 nil
func getErrCorrect() error {
    return nil
}

func main() {
    var p *MyError
    var err error = p

    fmt.Println("err == nil:", err == nil)                         // false
    fmt.Println("getErr() != nil:", getErr() != nil)               // true
    fmt.Println("getErrCorrect() == nil:", getErrCorrect() == nil) // true
}
```

原因：接口是「类型 + 值」二元组。只要类型字段不为 nil，接口整体就不等于 nil。

正确做法见上面程序中的 `getErrCorrect`。

### 13.7 循环中的闭包（Go 1.22 已修复）
Go 1.22 之前，循环变量在所有迭代间共享，闭包捕获的是同一个变量，常导致输出重复值。Go 1.22 起每次迭代都有独立变量：

```go
package main

import "fmt"

func main() {
    funcs := make([]func(), 0)
    for i := 0; i < 3; i++ {
        funcs = append(funcs, func() { fmt.Print(i, " ") })
    }
    for _, f := range funcs {
        f()
    }
    fmt.Println("<- Go 1.22+ 输出 0 1 2")

    // 读老代码时仍可能看到这种兼容写法
    funcs2 := make([]func(), 0)
    for i := 0; i < 3; i++ {
        i := i // 旧版本的经典修复
        funcs2 = append(funcs2, func() { fmt.Print(i, " ") })
    }
    for _, f := range funcs2 {
        f()
    }
    fmt.Println("<- 显式复制循环变量")
}
```

读老代码时仍可能看到这种兼容写法，见上面程序。

### 13.8 goroutine 泄漏
启动 goroutine 后如果没有退出路径，它会一直阻塞并占用内存：

```go
package main

import (
    "context"
    "fmt"
    "sync"
    "time"
)

func main() {
    // 修复方式一：关闭 channel，唤醒阻塞的接收方
    done := make(chan struct{})
    var wg sync.WaitGroup
    wg.Add(1)
    go func() {
        defer wg.Done()
        <-done
        fmt.Println("goroutine 收到退出信号，正常结束")
    }()
    close(done)
    wg.Wait()

    // 修复方式二：context.WithCancel
    ctx, cancel := context.WithCancel(context.Background())
    var wg2 sync.WaitGroup
    wg2.Add(1)
    go func() {
        defer wg2.Done()
        for {
            select {
            case <-ctx.Done():
                fmt.Println("context 取消，goroutine 退出")
                return
            default:
                time.Sleep(10 * time.Millisecond)
            }
        }
    }()
    cancel()
    wg2.Wait()
}
```

修复方式之一是关闭 channel，让所有阻塞的接收方立即返回零值，见上面程序。

约定：channel 由「发送方 / 创建方」关闭，接收方不要关闭。  
实际项目中更常见的做法是用 `context.WithCancel`：`cancel()` 会关闭 `Done()` channel，见上面程序。

### 13.9 浮点数不要直接比较相等
**注意**：Go 的常量运算在编译期是精确的，所以 `0.1 + 0.2 == 0.3`、甚至 `f1 := 0.1 + 0.2` 都会得到 `true`。必须让加法在**运行期**按 `float64` 计算，才能看到经典的精度误差：

```go
package main

import (
    "fmt"
    "math"
)

func main() {
    // 常量运算在编译期是精确的，先把 0.1、0.2 存进变量
    fa, fb := 0.1, 0.2
    f1 := fa + fb // 运行期做 float64 加法
    f2 := 0.3

    fmt.Println("f1 == f2:", f1 == f2) // false

    const eps = 1e-9
    fmt.Println("误差比较:", math.Abs(f1-f2) < eps) // true
}
```

浮点数存在精度误差，应使用误差范围比较，见上面程序。

### 13.10 本章注意事项
高频坑清单：

1. 切片共享底层数组，截取不是拷贝
2. append 可能扩容，返回值必须接住
3. range 的 value 是副本，修改要用下标
4. defer 参数立即求值
5. nil map 写入 panic
6. typed nil 接口不等于 nil
7. 循环闭包（Go 1.22 已修复，老代码需注意）
8. goroutine 泄漏
9. 浮点数相等比较（注意常量运算在编译期是精确的，要赋值给变量才会出现误差）

---

## 附录
### A. 如何运行本文档的代码
本文档每小节的 Go 代码块都是完整程序。复制到任意目录的 `main.go`，直接运行：

```bash
go run main.go
```

`go_base/` 下是练习模板（只有知识点和空 `main()`），实现后再运行：

```bash
go run "go_base/01_程序结构与基础语法.go"
```

并发相关章节自己实现后，建议加 `-race`：

```bash
go run -race "go_base/11_并发_goroutine与channel.go"
go run -race "go_base/12_并发_sync与context.go"
```

### B. 关于文件开头的 `//go:build ignore`
`go_base` 下所有章节文件都在同一目录，且都是 `package main`、各自有 `main()`。如果一起编译会报 `main redeclared`。

文件开头的 `//go:build ignore` 是一个构建约束，表示「默认构建时忽略这个文件」。一个完整的示例：

```go
//go:build ignore

package main

import "fmt"

func main() {
    fmt.Println("这个文件默认会被 go build 忽略，但可以显式 go run")
}
```

因此：

+ 单独运行 `go run "go_base/xx.go"` 不受影响（显式指定文件时会编译它）
+ `go build ./...` 会跳过这些文件，不会冲突
+ IDE 提示「由于自定义标志被构建工具忽略」属于正常现象

### C. 学习顺序建议
| 阶段 | 章节 | 重点 |
| --- | --- | --- |
| ① 语法过关 | 第 1～4 章 | 零值、range、多返回值、defer |
| ② 类型核心 | 第 5～7 章 | 切片、map、struct、指针 |
| ③ 抽象能力 | 第 8～9 章 | 接口、方法集、泛型 |
| ④ 错误与并发 | 第 10～12 章 | error 链、goroutine、channel、context |
| ⑤ 复盘 | 第 13 章 | 高频陷阱 |


### D. 一句话总结
Go 语言纯语法部分真正需要专门掌握的是六块：

1. **切片语义**（共享底层数组、len/cap、append）
2. **指针与值语义**（默认拷贝、何时用指针）
3. **方法与接口**（隐式实现、方法集、typed nil）
4. **泛型约束**（类型参数、类型集、`~T`）
5. **错误处理**（error 作为值、包装、Is/As）
6. **并发模型**（goroutine、channel、select、sync、context）

其余语法（流程控制、基本类型、运算符）有 Java 基础可以快速确认后跳过。

