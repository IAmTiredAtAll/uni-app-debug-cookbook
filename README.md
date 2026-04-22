# Uni-app Debug Cookbook 🐛🔧

Crystal 项目的 Uni-app 调试经验与最佳实践集合。

本文档集合了 Crystal 项目开发过程中积累的 Uni-app 调试经验、问题解决方案和最佳实践。

## 📋 快速导航

- [✨ 简介](#简介)
- [📚 文档索引](#文档索引)
  - [🧠 核心概念](#核心概念)
  - [⚙️ 编译与环境问题](#编译与环境问题)
  - [🎨 样式与布局调试](#样式与布局调试)
  - [📋 项目规范与流程](#项目规范与流程)
  - [🔧 具体问题解决方案](#具体问题解决方案)
- [🚀 使用说明](#使用说明)
- [📁 文档结构](#文档结构)
- [📅 更新记录](#更新记录)
- [🔗 相关链接](#相关链接)

## ✨ 简介

《Uni-app Debug Cookbook》是从 Crystal 项目实际开发中提炼出的调试经验宝典，涵盖了 Uni-app 开发中常见的陷阱、解决方案和最佳实践。

## 📚 文档索引

### 🧠 核心概念
- [00-project-overview.md](docs/00-project-overview.md) - 项目技术栈概览、项目结构、核心开发原则
- [learning-resources.md](docs/learning-resources.md) - 学习资源推荐

[⬆️ 返回顶部](#快速导航)

### ⚙️ 编译与环境问题
- [01-hbuilderx-vs-local.md](docs/01-hbuilderx-vs-local.md) - HBuilderX 内置编译器架构与本地编译对比
- [02-dcloudio-version-trap.md](docs/02-dcloudio-version-trap.md) - @latest 标签的致命陷阱
- [09-environment-dev-rules.md](docs/09-environment-dev-rules.md) - 环境开发铁律
- [10-cache-cleanup-rules.md](docs/10-cache-cleanup-rules.md) - 缓存清理规范
- [11-webpack-missing-rollback.md](docs/11-webpack-missing-rollback.md) - webpack缺失错误与单文件回滚经验

[⬆️ 返回顶部](#快速导航)

### 🎨 样式与布局调试
- [03-scroll-view-deep.md](docs/03-scroll-view-deep.md) - Scroll-view 深度选择器穿透 (:deep())
- [04-grid-center-failure.md](docs/04-grid-center-failure.md) - Notes页面网格居中问题解决方案
- [05-button-vs-view.md](docs/05-button-vs-view.md) - Uni-app按钮样式覆盖问题与最佳实践
- [07-7color-debug.md](docs/07-7color-debug.md) - 多色边框调试法
- [08-preserve-3d.md](docs/08-preserve-3d.md) - Timer页3D立方体（CSS透视与缩放规范）

[⬆️ 返回顶部](#快速导航)

### 📋 项目规范与流程
- [06-layout-rollback-rule.md](docs/06-layout-rollback-rule.md) - 线上回滚事故复盘与布局改动规范
- [12-git-push-vpn.md](docs/12-git-push-vpn.md) - Git推送失败处理流程（VPN检查与重试机制）

[⬆️ 返回顶部](#快速导航)

### 🔧 具体问题解决方案
- [13-experience-lessons.md](docs/13-experience-lessons.md) - Vite构建错误等经验教训
- [13-notes-data-not-showing.md](docs/13-notes-data-not-showing.md) - Notes页面数据不显示问题复盘
- [14-newbie-guide-double-click.md](docs/14-newbie-guide-double-click.md) - 新手引导点击两次问题修复
- [15-notes-crash-fix.md](docs/15-notes-crash-fix.md) - Notes页面崩溃问题排查（日期处理与编辑器初始化）

[⬆️ 返回顶部](#快速导航)

## 🚀 使用说明

1. **🔍 按问题查找**：根据遇到的问题类型，查找对应的文档
2. **📖 预防性阅读**：在进行相关修改前，阅读相关规范文档
3. **🔄 贡献更新**：遇到新的问题并解决后，请更新或新增对应文档

[⬆️ 返回顶部](#快速导航)

## 📁 文档结构

```
uni-app-debug-cookbook/
├── README.md              # 本文档，目录清单
├── docs/                  # 所有详细文档
│   ├── 00-project-overview.md
│   ├── 01-hbuilderx-vs-local.md
│   ├── 02-dcloudio-version-trap.md
│   ├── 03-scroll-view-deep.md
│   ├── 04-grid-center-failure.md
│   ├── 05-button-vs-view.md
│   ├── 06-layout-rollback-rule.md
│   ├── 07-7color-debug.md
│   ├── 08-preserve-3d.md
│   ├── 09-environment-dev-rules.md
│   ├── 10-cache-cleanup-rules.md
│   ├── 11-webpack-missing-rollback.md
│   ├── 12-git-push-vpn.md
│   ├── 13-experience-lessons.md
│   ├── 13-notes-data-not-showing.md
│   ├── 14-newbie-guide-double-click.md
│   ├── 15-notes-crash-fix.md
│   └── learning-resources.md
└── LICENSE                # MIT许可证
```

## 更新记录

- 2026-04-22: 从 DEVELOPMENT.md 拆分建立本文档集
- 2026-04-22: 包含截至2026年4月22日的所有调试经验

## 相关链接

- [DEVELOPMENT.md](../DEVELOPMENT.md) - 原始开发文档（已拆分）
- [项目主 README](../README.md) - Crystal 项目主文档