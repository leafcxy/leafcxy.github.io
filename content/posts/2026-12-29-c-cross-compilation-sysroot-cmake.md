+++
title = 'C 交叉编译到底麻烦在哪：从 sysroot、运行时到 CMake/Makefile'
date = '2026-12-29T10:00:00+08:00'
slug = 'c-cross-compilation-sysroot-cmake'
draft = false
tags = ['c', '交叉编译', 'cmake', 'makefile', 'sysroot', '工具链']
+++

把 `gcc main.c -o app` 前面的 `gcc` 换成 `arm-linux-gnueabihf-gcc`，看起来只是多敲几个字符。可真正动手后，问题往往接踵而至：头文件找不到、链接到了宿主机的库、程序上了板子又报 `GLIBC_2.34 not found`，甚至某个结构体的大小都和预期不一样。

所以“交叉编译会让 sysroot、CMake、Makefile 变麻烦”说对了一半。麻烦不是 CMake 或 Makefile 本身造成的，而是交叉编译把原本由本机 `gcc` 隐式完成的事情——找头文件、找启动文件、选运行时、匹配 ABI——全部摊到了明面上。

麻烦程度取决于目标平台和工具链，但无论选哪种，核心都绕不开两件事：

1. **运行时依赖**：动态链接还是静态链接，目标机器上到底有什么库；
2. **工具链配置**：编译器、头文件、库路径和 ABI 是否指向同一个目标。

<!-- more -->

## 一、本机编译为什么“什么都不用配”

在本机执行 `gcc` 时，它默认知道系统头文件在 `/usr/include`，库在 `/usr/lib`，启动文件 `crt1.o`、动态链接器路径和 `libc.so` 也都由编译器和链接器配置好了。你写的是同样的 `<stdio.h>`，但“哪个 `stdio.h`、后面链接哪份 libc”已经被本机环境决定了。

交叉编译时，这些默认值不再成立。编译发生在宿主机，产物却要在另一个架构、另一个操作系统、甚至另一个 C 库上运行。编译器、头文件、库和运行时必须一起换到目标侧。

### 1. sysroot：把搜索根目录切到目标系统

sysroot 可以理解成目标系统根文件系统的一个子集，里面放着目标平台的头文件、库、启动文件和链接脚本。GCC 的 `--sysroot` 就是把头文件和库的搜索起点换到这个目录。

这带来两个直接要求：

- sysroot 必须和工具链、目标 C 库匹配。硬浮点编译器配软浮点库、glibc 工具链配 musl sysroot，链接阶段就可能出问题；
- 运行时版本也要对得上。用较新的 sysroot 编出的程序，放到较老的板子上，常见结果就是 glibc 符号版本不满足。**sysroot 应尽量对齐你要支持的最老目标系统**，而不是构建机上的版本。

很多厂商 SDK、Buildroot/Yocto 生成的工具链已经把 sysroot 内置在编译器 wrapper 或默认配置里。这种情况下不要看到教程就再加一个 `--sysroot`，先看工具链原本的 sysroot 是什么。

### 2. 运行时依赖：动态链接的账，最后都要还

动态链接不是“编过就能跑”。可执行文件里会记录自己需要哪些共享库和哪个动态加载器，目标机器上必须有兼容的版本和搜索路径。

比如程序在构建端正常链接，部署后却报：

```text
/lib/ld-linux-aarch64.so.1: No such file or directory
version `GLIBC_2.34' not found
```

前一类是架构或加载器不对，后一类是目标系统的 glibc 比构建时旧。把构建端的 `libc.so` 一起拷过去通常不是好办法，加载器、NSS 模块和其他基础库往往要成套匹配；更可靠的是用目标对应 SDK 的 sysroot 重新构建。

静态链接是另一条路：

```bash
gcc main.c -o app -static
```

在 CMake 里可以针对目标设置：

```cmake
target_link_options(app PRIVATE -static)
```

好处是可执行文件少依赖目标机上的动态库；代价是体积变大、无法共享安全更新，而且 glibc 下的“完全静态”并不总是像想象中那么彻底。`dlopen`、NSS 和名字解析等路径可能仍涉及运行期加载或额外模块，最好实际验证。需要真正自包含的静态程序时，musl 工具链通常更省心。

### 3. ABI：能链接不代表能正确运行

目标三元组（target triple）不只是一个名字：

- `arm-linux-gnueabihf`：32 位 ARM、Linux、硬浮点 ABI；
- `aarch64-linux-gnu`：64 位 ARM、Linux；
- `x86_64-w64-mingw32`：64 位 x86、Windows PE。

三元组后面还要匹配 CPU 特性和浮点参数，例如 ARM 的 `-march`、`-mfpu`、`-mfloat-abi`。位数、大小端、调用约定、结构体对齐、甚至 `long` 和指针的大小，都是二进制接口的一部分。

因此，不仅应用要用目标编译器，依赖库也必须用 ABI 兼容的工具链编译。混用宿主机的 `.a`/`.so`，或者把不同 C 库、不同浮点 ABI 编出来的目标文件拼在一起，可能链接失败，也可能更隐蔽地在运行时出错。

## 二、有些场景确实没那么可怕

“交叉编译很痛苦”不能一概而论，目标平台不同，工作量大不一样。

### 桌面 Linux → Windows：MinGW-w64

用 `x86_64-w64-mingw32-gcc` 在 Linux 上编 Windows 程序时，工具链自带 Windows 头文件、导入库和运行时，大多数情况下不需要自己拼一个 Windows sysroot。CMake 里也只需指定系统名和编译器：

```cmake
set(CMAKE_SYSTEM_NAME Windows)
set(CMAKE_C_COMPILER x86_64-w64-mingw32-gcc)
set(CMAKE_RC_COMPILER x86_64-w64-mingw32-windres)
```

常见的额外工作是处理编译器运行时 DLL。可以静态链入 MinGW 运行时（例如 `-static`，C++ 也可按需使用 `-static-libgcc -static-libstdc++`），少带几个随包 DLL；Windows 自带的 `kernel32.dll` 等系统 DLL 仍然会动态加载，这不属于编译器运行时。

真正跨到 DLL、C++ 或 MSVC 调用方时，才需要开始关心后面的导出与 CRT 问题。

### 裸机 / 单片机：没有运行时，反而简单了一层

没有操作系统，就没有动态链接器、glibc 版本和系统库路径这些问题。通常由 BSP 或 SDK 提供启动代码、链接脚本，再配 newlib、picolibc 或 freestanding 环境。

它的难点转移到了内存布局、启动流程、异常向量和外设初始化上。不是“更简单”，而是麻烦不在运行时依赖这一层。

### 嵌入式 Linux：让 SDK 把环境固定下来

Buildroot、Yocto 和厂商 SDK 通常会把交叉工具链、sysroot、目标库和配置脚本打包好。加载 SDK 提供的环境脚本或直接使用它的 CMake toolchain file，日常编译体验和本机差不了太多。

关键是要让整个构建都使用 SDK 指定的环境和路径，不要编译到一半又从 `/usr/lib` 找出宿主机库。至于 pkg-config 泄露宿主机路径的问题，见下文。

## 三、让交叉编译可控的几个办法

### 1. 先确认工具链真正指向哪里

在写构建脚本前，先看编译器的目标、sysroot 和配置：

```bash
arm-linux-gnueabihf-gcc -dumpmachine
arm-linux-gnueabihf-gcc --print-sysroot
arm-linux-gnueabihf-gcc -v 2>&1 | tail -n 1
```

如果这些信息都和 SDK 文档一致，再谈 CMake 和 Makefile。工具链本身选错或路径没加载，构建系统配置得再漂亮也没用。

### 2. CMake：把目标信息写进 toolchain file

CMake 的交叉编译配置应放在单独的 toolchain file 中，不要散落在每次的命令行参数里。一个面向 ARM Linux 的最小示例：

```cmake
# cmake/toolchains/arm-linux-gnueabihf.cmake
set(CMAKE_SYSTEM_NAME Linux)
set(CMAKE_SYSTEM_PROCESSOR arm)

set(CMAKE_C_COMPILER arm-linux-gnueabihf-gcc)
# 纯 C 项目不需要这行
set(CMAKE_CXX_COMPILER arm-linux-gnueabihf-g++)

set(CMAKE_SYSROOT /opt/sdk/sysroots/cortexa9hf-neon)
set(CMAKE_FIND_ROOT_PATH ${CMAKE_SYSROOT})

# 找构建期工具时查宿主机；找目标库、头文件和包时查 sysroot
set(CMAKE_FIND_ROOT_PATH_MODE_PROGRAM NEVER)
set(CMAKE_FIND_ROOT_PATH_MODE_LIBRARY ONLY)
set(CMAKE_FIND_ROOT_PATH_MODE_INCLUDE ONLY)
set(CMAKE_FIND_ROOT_PATH_MODE_PACKAGE ONLY)
```

配置和构建：

```bash
cmake -S . -B build-arm \
  -DCMAKE_TOOLCHAIN_FILE=cmake/toolchains/arm-linux-gnueabihf.cmake \
  -DCMAKE_BUILD_TYPE=Release

cmake --build build-arm
```

几个容易忽略的点：

- toolchain file 要在**第一次 configure** 时传入；中途换工具链，旧的 `CMakeCache.txt` 会保留答案，最稳妥的是换一个干净的 build 目录；
- 如果 SDK 已经提供 toolchain file，或编译器 wrapper 已经内置 sysroot，优先用 SDK 的那套，示例中的路径和 `CMAKE_SYSROOT` 不要照抄；
- 有些 SDK 的 CMake package 放在 sysroot 之外，这时需按 SDK 文档补 `CMAKE_PREFIX_PATH`；
- 项目里若用 `try_run` 探测目标程序，目标程序无法在宿主机上直接运行。需要配置模拟器（如 QEMU）或让项目改用编译期探测，否则 configure 阶段就会卡住。

CMake 能解决“去哪里找”，但不能验证目标 ABI 是否真的兼容。编译器、sysroot 和依赖库仍要由你保证属于同一套环境。

### 3. Makefile：手动把同样的约定写清楚

Makefile 没有自动查找包的机制，交叉编译只是多传几个变量，核心是不要漏掉：

```makefile
CROSS_COMPILE ?= arm-linux-gnueabihf-
CC      := $(CROSS_COMPILE)gcc
SYSROOT ?= /opt/sdk/sysroots/cortexa9hf-neon

CFLAGS  += --sysroot=$(SYSROOT) -O2 -Wall -Wextra
LDFLAGS += --sysroot=$(SYSROOT)

app: main.o
	$(CC) $(LDFLAGS) -o $@ $^

%.o: %.c
	$(CC) $(CFLAGS) -c -o $@ $<

clean:
	rm -f app main.o
```

Makefile 本身不会替你识别 ABI，也不会阻止宿主机的 `pkg-config` 返回错误的 `-I` 和 `-l`。它只是把参数传给编译器，是否一致仍然取决于这些变量。

### 4. 隔离宿主机路径，尤其是 pkg-config

交叉编译最隐蔽的失败不是“找不到库”，而是“找到了宿主机上同名的库”。尤其是引入了 pkg-config 或 CMake 的 `find_package` 后，构建可能悄悄指向 `/usr/lib/x86_64-linux-gnu` 之类的宿主机目录。

使用 pkg-config 时，应把它限制到目标 sysroot：

```bash
export PKG_CONFIG_SYSROOT_DIR="$SYSROOT"
export PKG_CONFIG_LIBDIR="$SYSROOT/usr/lib/pkgconfig:$SYSROOT/usr/share/pkgconfig"
unset PKG_CONFIG_PATH
pkg-config --cflags --libs libfoo
```

具体目录会随发行版、架构和 SDK 多架构路径变化，但原则不变：**pkg-config 只读目标侧的 `.pc` 文件**，不要把宿主机的 `/usr/lib/pkgconfig` 留给它。CMake 的 `CMAKE_FIND_ROOT_PATH_MODE_*` 和一份干净的环境也起同样作用。

另外要区分“构建期运行在宿主机上的工具”和“最终运行在目标机上的程序”。代码生成器、打包器应该查宿主机；目标库和目标可执行文件必须查 sysroot。两者混在一起，正是很多 CMake 工程在交叉编译时失败的原因。

### 5. 静态链接：适合小工具，但要接受代价

如果只是分发一个依赖简单的小工具，`-static` 很省事：不用追着目标机的 glibc 版本跑，也不用带一串编译器运行时 DLL。CMake 的 `target_link_options` 或 Makefile 的 `LDFLAGS` 都能加。

但它不是免费的午餐：

- 二进制更大，多个程序不能共享运行时；
- 更新 libc、OpenSSL 之类的依赖后必须重新构建；
- glibc 的 NSS、`dlopen` 等能力可能在静态程序里表现受限，必要时换 musl；
- Windows 下即使静态链接 CRT，系统 DLL 依然存在，只是不再依赖 MinGW 提供的那些可选运行时 DLL。

Linux 小工具、离线诊断程序很适合静态链接；需要插件、NSS 或复杂动态行为的程序，要更谨慎地评估。

### 6. 容器：固定的是构建环境，不是正确性

把工具链、sysroot 和依赖都装进 Docker 镜像，用固定 tag 或 digest 构建，能避免“同事机器上能编、CI 上不能编”。dockcross 之类的镜像把常见交叉工具链也封装好了。

但容器只解决宿主机环境一致性问题：镜像里的 sysroot 仍然要和目标系统匹配，挂载目录里的旧 build cache 仍然可能混入上次的本机产物，以 root 构建还可能在源码目录留下 root 所有的文件。镜像内运行、工作目录干净、缓存放在容器管理的位置，才算把隔离做完整。

## 四、写 Windows DLL 时要多操心的几件事

DLL 把问题从“能编译”推进到“谁能调用、用什么调用约定、运行时库怎么配”。这里单独列几条。

### 1. 导出符号和 ABI 边界

C++ 的符号名、异常和 STL 实现没有跨编译器稳定的 ABI。如果调用方可能是 MSVC，而库用 MinGW 编译，导出接口尽量收窄成 C ABI：

```c
#ifdef BUILDING_FOO
#define FOO_API __declspec(dllexport)
#else
#define FOO_API __declspec(dllimport)
#endif

FOO_API int foo_init(void);
FOO_API void foo_close(void);
```

也可以用 `.def` 文件列出导出符号。结构体对齐、调用约定、指针宽度同样要一致，别让 STL 容器或 `new`/`delete` 跨 DLL 边界。

### 2. 导入库要匹配调用方工具链

MinGW 生成 DLL 时，可以用 `--out-implib` 同时生成 GNU 格式的导入库：

```bash
x86_64-w64-mingw32-gcc -shared -o foo.dll foo.c foo.def \
  -Wl,--out-implib,libfoo.a
```

`.def` 示例：

```def
LIBRARY foo
EXPORTS
    foo_init
    foo_close
```

MinGW 调用方链接 `libfoo.a` 即可。但如果调用方是 MSVC，它需要的是 MSVC 格式的 `.lib` 导入库，不能把 MinGW 的 `.a` 改个名字就直接用。`dlltool` 生成的归档同样不是给 MSVC 用的那一套；最稳妥的做法是在 Windows 构建机上用 VS 自带的 `lib.exe`，从同一份 `.def` 生成：

```cmd
lib /def:foo.def /machine:x64 /out:foo.lib
```

然后拿一个真正的 MSVC 调用方做链接验证，不要只检查文件存在。

### 3. CRT 和调试/发布配置要统一

Windows 下的“运行时库”经常用 `/MD`、`/MT`、`/MDd`、`/MTd` 来区分：动态或静态 CRT，以及 Debug/Release 版本。**一个进程里的 EXE 和所有 DLL 应使用同一套 CRT 风格和一致的模式**，不要一边 `/MD` 一边 `/MT`，Debug 和 Release 也尽量别混。

即使都用动态 CRT，跨模块 `malloc`/`free`、`new`/`delete` 或传递需要析构的对象也容易出问题。更安全的接口设计是：谁分配谁释放，DLL 提供对应的释放函数；不要把裸内存和 STL 对象随意跨边界。

MinGW 侧也要让 EXE 和 DLL 采用一致的运行时和异常模型，特别是 32 位项目。发布前可以用 `objdump`、`dumpbin` 或 `Dependencies` 查看实际依赖，确认目标机器上需要哪些 DLL：

```bash
x86_64-w64-mingw32-objdump -p app.exe | grep 'DLL Name'
```

同样的检查在 Linux 上对应 `readelf -d` 和 `readelf -V`：一个看 `NEEDED`，一个看需要的符号版本。交叉编译交付前，**检查最终产物的依赖列表**，比盯着编译成功提示可靠得多。

## 五、总结

交叉编译 C 确实比本机编译麻烦，但这种麻烦不是 CMake 或 Makefile 造成的，而是因为运行时的边界被显式暴露出来了：

- 头文件和库来自目标 sysroot，而不是宿主机；
- 动态链接要确保加载器、libc 及符号版本兼容，静态链接则有体积和功能代价；
- 编译器、库和依赖要围绕同一目标三元组和 ABI 配置；
- Windows DLL 还要额外处理导出、导入库以及 CRT 一致性。

小工具可以把静态链接用好，减少分发成本；复杂工程则值得把工具链文件、SDK sysroot 和容器环境一次固定下来。配置一次之后，日常编译体验未必输给本地——前提是别偷偷混进宿主机环境，也别把“编译通过”当成“目标机上一定能跑”。
