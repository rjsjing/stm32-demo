# CLAUDE.md — STM32F103C8T6 示例工程

## 技术栈

- **MCU**: STM32F103C8T6（Cortex-M3, 64KB Flash, 20KB SRAM, 72MHz）
- **库**: ST 标准外设库 v3.5.0（非 HAL/CubeMX）
- **构建工具**: Keil MDK uVision5（ARMCC v5 / AC5）+ EIDE (VSCode 插件 `cl.eide`)
- **调试器**: ST-Link (SWD)

## 目录结构

```
├── Start/           CMSIS 启动 + system_stm32f10x
├── Library/         ST 标准外设库 v3.5.0
├── User/            main.c, stm32f10x_conf.h, stm32f10x_it.c/h
├── build/           EIDE 构建输出
├── Objects/         Keil 编译产物
└── Listings/        编译清单 (.map)
```

## 硬件引脚映射

| 引脚 | 功能 | 连接目标 |
|------|------|----------|
| PC13 (2) | GPIO Out PP | 板载 LED |

## 功能说明

最简示例工程：初始化 GPIOC Pin13 推挽输出并置高（点亮板载 LED）。用于验证开发环境、编译链和下载调试链路是否正常。

## 编码规范

- GPIO 引脚、外设地址 使用 `#define` 宏或标准库定义
- 编码: UTF-8，注释用中文

## Git 规范

### 分支命名
```
main              ← 稳定分支
feature/<name>    ← 新功能
fix/<name>        ← 修复
```

### 提交信息格式
```
feat: 描述
fix: 描述
docs: 描述
```

### 不提交的文件
build/  .eide/cache/  *.o  *.d  *.elf  *.bin  *.hex  .vscode/  Objects/  Listings/  *.pdf

## 构建命令

```
Keil:  打开 0001.uvprojx → F7 编译 → F8 烧录
EIDE:  Ctrl+Shift+P → "EIDE: Build"
清理:  keilkill.bat
```

## 注意事项

- `USE_STDPERIPH_DRIVER` 和 `STM32F10X_MD` 宏必须在编译选项中定义
- 启动文件用 `startup_stm32f10x_md.s`
