+++
title = '_Bool 为什么不叫 bool：C 语言布尔类型的一次妥协'
date = '2026-12-28T10:00:00+08:00'
slug = 'c-bool-stdbool'
draft = false
tags = ['c', 'c99', 'c23', 'stdbool', '编程语言']
+++

先看一段代码：

```c
#include <stdbool.h>
#include <stdio.h>

int main(void)
{
    _Bool b = 100;
    printf("%d\n", b);   // 输出 1，不是 100
    return 0;
}
```

把 `100` 赋给 `_Bool`，打印出来却是 `1`。再看 `<stdbool.h>`，`bool` 不过是 `_Bool` 的宏。一个凭空多出来的、带下划线的类型名，为什么会在 C99 里出现？

<!-- more -->

## 一、C89 没有布尔类型

C89/C90 只有整数、浮点、字符、指针这些类型，没有专门的布尔类型。判断真假全靠 `0` 和非 `0`：`if (p)`、`while (n--)` 都是日常写法。

但很多人还是习惯写 `bool`。既然语言不提供，就自己造：

```c
#define bool int
#define true 1
#define false 0
```

或者：

```c
typedef int bool;
```

这样的定义散落在大量老代码里。如果 C99 直接把 `bool` 定为关键字，下面这些代码都会出问题：

```c
typedef int bool;   /* bool 成了关键字，这行直接不合法 */
int bool = 0;       /* 用 bool 当变量名也不行 */
```

C 语言非常看重向后兼容，不能为了一个新类型就占用用户已经用了十年的普通标识符。于是委员会换了个方向：**用一个保留给实现的名字**。

C 标准规定，以下划线加大写字母开头、或以两个下划线开头的标识符保留给编译器/标准库使用。`_Bool` 正好属于这一类，普通用户代码不应使用它。它既是新类型的关键字，又不会跟用户代码撞名。

同样的做法也出现在 C99 的复数类型上：`_Complex`、`_Imaginary` 是关键字，`<complex.h>` 再把 `complex` 映射过去。C99 在命名空间这个问题上，用的是同一种套路。

## 二、`<stdbool.h>` 只是宏包装

C99 里 `_Bool` 本身就是关键字，不包含任何头文件也能写。想让日常代码写 `bool`，就包含 `<stdbool.h>`。以 GCC 为例，这个头文件的核心定义是：

```c
#define bool _Bool
#define true 1
#define false 0
#define __bool_true_false_are_defined 1
```

最后一个宏用于特性检测：它被定义，说明 `bool`、`true`、`false` 已经可用。C99 规定这个宏展开为整数常量 `1`。

于是：

```c
#include <stdbool.h>

bool ready = true;
```

经过预处理后会变成：

```c
_Bool ready = 1;
```

这样安排有两个好处：

- 老代码如果自己定义了 `bool`，**只要不包含 `<stdbool.h>`**，就不会冲突；
- 新代码包含头文件后，就能用 `bool` 这个顺眼的名字，拿到的却是原生 `_Bool`。

但两边最好不要混用。老代码里已经有 `#define bool int` 或 `typedef int bool`，又去包含 `<stdbool.h>`，就会遇到宏重定义或类型定义冲突。头文件也应该在**使用 `bool` 之前**包含。

## 三、为什么不是 `typedef int _Bool`

这里说的是一种思路：不引入新类型，只让 `_Bool` 成为 `int` 的 typedef 别名。真在 C99 里写 `typedef int _Bool;` 会直接编译报错，因为 `_Bool` 已经是关键字；这里只是用它代表“给 `int` 起个新名字”的做法。

如果只是别名，`_Bool` 就和 `int` 完全一样：既不会改变赋值规则，也不会得到新类型。C99 想要的恰恰不是这个。

实际看一下：

```c
#include <stdbool.h>
#include <stdio.h>

int main(void)
{
    _Bool a = 100;
    bool  b = -1;
    bool  c = 0.5;
    bool  d = 0;

    printf("%d %d %d %d\n", a, b, c, d);  // 1 1 1 0
    printf("%d\n", a + a);                // 2
    printf("%zu\n", sizeof(_Bool));       // 本机 1

    return 0;
}
```

用 GCC 16.2、x64 编译运行，输出是：

```text
1 1 1 0
2
1
```

几个关键区别：

- **赋值时会归一化。** 任何标量值转换成 `_Bool` 时，与 `0` 相等的变成 `0`，否则变成 `1`。所以 `100`、`-1`、`0.5` 最后都存成 `1`。`typedef int` 的 `bool` 会原样保留 `100`。这就是开头那段代码输出 `1` 的原因。
- **它只约束存储，不改变运算。** `_Bool` 参与算术时会先提升为 `int`，所以 `a + a` 是 `2`，不是 `1`。别把“只存 0/1”误解成“算术结果也只能是 0/1”。
- **大小通常是一字节，但标准没有强制。** `sizeof(_Bool)` 由实现定义；GCC、Clang、MSVC 这类主流编译器上通常是 `1`，而 `int` 通常是 `4`。可移植代码里不要断言 `sizeof(_Bool) == 1`。
- **它是独立类型。** `_Generic` 能区分 `_Bool` 和 `int`，编译器也可以利用这一点做优化；需要时用 `_Bool` 位域还能把标志位压到一个 bit。`typedef` 做不到这些，因为它只是换了个名字，类型仍然是 `int`。

还有一个容易忽略的细节：C99 的 `<stdbool.h>` 里，`true` 和 `false` 展开成的是 **`int` 类型的 `1` 和 `0`**，不是 `_Bool`。真正变成 `bool` 类型的关键字，是 C23 的事。

## 四、C23：`bool` 终于转正

C23 把 `bool`、`true`、`false` 都变成了关键字；`_Bool` 仍然保留，继续作为布尔类型名使用。也就是说，新代码可以这样写：

```c
bool ready = true;   // C23 直接可用，不需要 <stdbool.h>
```

`<stdbool.h>` 在 C23 中被标记为过时（obsolescent），但为了兼容仍然保留；它现在只剩 `__bool_true_false_are_defined` 这个宏。用 GCC 16 加 `-std=c23` 查预定义宏，在 `bool`、`true`、`false` 和这个宏里，也确实只看到最后一条。

`true` 的类型也变了。用 `_Generic` 测一下：

```c
#include <stdbool.h>
#include <stdio.h>

int main(void)
{
    printf("%s\n",
           _Generic(true, int: "int", _Bool: "_Bool", default: "其他"));
    return 0;
}
```

GCC 的输出：

```text
-std=c11 → int
-std=c17 → int
-std=c23 → _Bool
```

C11/C17 里，`true` 还是 `<stdbool.h>` 给出的 `int` 常量 `1`；C23 里，它已经是类型为 `bool` 的关键字。这也是 C23 与 C99 语义上的一个细微差别，对 `_Generic` 这类按类型分派的代码有影响。

迁移时要注意：

- 只针对 C23：删掉自己定义的 `bool`/`true`/`false` 宏或 typedef，直接用关键字。
- 还要兼容 C99–C17：继续 `#include <stdbool.h>`，不要自己再定义同名宏；需要时用条件编译区分。

C23 的这一步，其实又碰到了 C99 当年担心的同一件事：老代码里用 `bool` 做标识符或自定义会失效。区别在于，`<stdbool.h>` 已经普及了二十多年，这时候改名的代价比 1999 年小得多。C 语言就是这样，一边尽量不动老代码，一边等时机成熟再往前走一步。

## 结语

`_Bool` 这个奇怪的名字，是 C99 在不占用用户标识符的前提下引入布尔类型的妥协；`<stdbool.h>` 是给日常代码用的外观别名；而“非零归为 1”“独立于 int”“通常一字节”这些真正的布尔语义，来自 `_Bool` 这个原生类型，而不是 `int` 的 typedef。

C99 用命名换来了兼容，C23 又把 `bool` 这个关键字还了回来。回头看，这不只是一个类型名的故事，也是 C 语言“向后兼容优先”的一次典型体现。

## 参考资料

- [C99 Rationale（PDF）](https://www.open-std.org/jtc1/sc22/wg14/www/C99RationaleV5.10.pdf)
- [N2718: Make false and true first-class language features](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n2718.pdf)
- [cppreference：Boolean type support library](https://en.cppreference.com/w/c/types/boolean)
- [cppreference：<stdbool.h>](https://en.cppreference.com/w/c/header/stdbool)
