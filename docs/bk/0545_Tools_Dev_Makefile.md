-----

| Title     | Tools Dev Makefile                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:03:58Z`                               |
| Updated @ | `2026-12-06T03:03:58Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/545) |

-----

# Makefile 编写

`make` 根据 **Makefile** 中描述的"目标—依赖—命令"关系，只重新构建过期的目标。不仅用于
C/C++，也常用来封装项目任务（测试、部署）。编译器见 [gcc 与
make](0242_Tools_gcc.md)，更现代的构建系统见 [cmake](0245_Tools_cmake.md)。

## 基本规则

``` make
目标: 依赖1 依赖2
<Tab>命令
```

**命令行必须以 Tab 开头**。目标比任一依赖旧（或不存在）时才执行命令。

## 完整示例

``` make
CC      := gcc
CFLAGS  := -Wall -Wextra -O2 -MMD -MP
LDFLAGS :=
TARGET  := app
SRC     := $(wildcard src/*.c)
OBJ     := $(SRC:src/%.c=build/%.o)
DEP     := $(OBJ:.o=.d)

.PHONY: all clean run

all: $(TARGET)

$(TARGET): $(OBJ)
    $(CC) $^ -o $@ $(LDFLAGS)

build/%.o: src/%.c | build
    $(CC) $(CFLAGS) -c $< -o $@

build:
    mkdir -p $@

clean:
    rm -rf build $(TARGET)

run: $(TARGET)
    ./$(TARGET)

-include $(DEP)
```

## 自动变量

| 变量   | 含义       |
| ---- | -------- |
| `$@` | 目标名      |
| `$<` | 第一个依赖    |
| `$^` | 所有依赖（去重） |
| `$?` | 比目标新的依赖  |
| `$*` | 模式匹配的茎   |
| `%`  | 模式规则通配   |

## 变量与函数

| 写法                           | 含义          |
| ---------------------------- | ----------- |
| `=`                          | 递归展开（使用时求值） |
| `:=`                         | 立即展开        |
| `?=`                         | 未定义才赋值      |
| `+=`                         | 追加          |
| `$(wildcard *.c)`            | 通配展开        |
| `$(patsubst %.c,%.o,$(SRC))` | 模式替换        |
| `$(shell cmd)`               | 执行命令取输出     |
| `$(foreach v,list,text)`     | 循环          |

## 构建流程

``` mermaid
flowchart TD
    A["make all"] --> B["读取 Makefile 构建依赖图"]
    B --> C["检查 app 的依赖 build/*.o"]
    C --> D{"源文件比 .o 新"}
    D -->|是| E["重新编译该 .o"]
    D -->|否| F["跳过"]
    E --> G["链接生成 app"]
    F --> G
```

图中：make 比较时间戳决定重建范围；`-MMD -MP` 让编译器自动生成头文件依赖（`.d`），否则修改头文件不会触发重编译。

## 实用技巧

``` bash
make -j$(nproc)          # 并行
make -n                  # 只打印命令
make V=1                 # 常见约定显示完整命令
make -p                  # 打印内置规则与变量
make CC=clang            # 命令行覆盖变量
```

  - `.PHONY` 声明不对应文件的目标。
  - 命令前加 `@` 不回显，加 `-` 忽略错误。
  - 用 `.ONESHELL:` 让多行命令在同一个 shell 里运行。

## Reference

  - [GNU Make 手册](https://www.gnu.org/software/make/manual/)
