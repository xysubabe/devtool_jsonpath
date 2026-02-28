# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 项目概述

这是一个纯前端的 JSONPath 提取工具，用于测试和调试 JSONPath 表达式。

## 文件结构

- `index.html` - 主页面，包含 JSON 输入编辑器、JSONPath 输入框和结果展示区
- `jsonpath-help.html` - JSONPath 语法参考页面，包含完整的语法说明和示例

## 最近修改记录

### 2026-02-27 - 智能建议功能

实现智能 JSONPath 建议功能，帮助用户快速生成常用 JSONPath 表达式。

**修改内容：**
- 布局从两列改为三列（建议列 + 中间面板 + 右侧面板）
- 新增左侧建议列（固定宽度 200px），显示智能生成的 JSONPath 建议
- 点击建议链接自动填充并执行提取

**新增 CSS 样式：**
- `.suggestion-panel` - 建议列容器
- `.suggestion-list` - 建议列表容器
- `.suggestion-item` - 建议项样式，带 hover 动画

**新增 JavaScript 功能：**
- 全局变量 `suggestionList`
- `generateSuggestions(jsonObj)` - 分析 JSON 结构生成建议
- `renderSuggestions(suggestions)` - 渲染建议列表

## 架构说明

### index.html 核心组件

1. **CodeMirror 编辑器** - 用于 JSON 输入的语法高亮
   - 从 CDN 加载：`codemirror.compressed@5.65.16`
   - 主题：dracula
   - 模式：javascript/json

2. **内置 JSONPath 实现** (`JSONPathLib`)
   - 不依赖使用外部库或 API 调用
   - 支持的语法特性：
     - 属性访问：`$.store.book`
     - 数组索引：`[0]`, `[-1]`, `[0,2]`
     - 数组切片：`[0:3]`, `[:2]`, `[2:]`
     - 通配符：`*`, `[*]`
     - 过滤表达式：`[?(@.price < 10)]`
     - 递归搜索：`$..author`
   - 核心函数：`evaluate(obj, path)` - 执行 JSONPath 查询

3. **布局**
   - 使用 Flexbox 实现三列布局
   - 左侧：智能建议列（固定 200px）
   - 中间：JSON 输入区 + JSONPath 输入框
   - 右侧：结果展示区

4. **Toast 通知系统**
   - 位置：top: 15%, left: 50%（水平居中）
   - 持续时间：1 秒（0.3s fadeIn + 0.7s 等待 + 0.3s fadeOut）
   - 透明度：默认 0.55，成功/错误 0.7
   - 动画仅使用 opacity 变化，避免 transform 冲突

### 重要的代码约定

- Toast 动画关键帧不应使用 transform，因为 toast 元素本身使用 `transform: translateX(-50%)` 进行居中定位
- JSONPath 实现的 `createFilter` 函数处理字符串值时会添加引号，使 eval() 能正确比较
- 所有 alert() 已替换为自定义 toast 通知

## 测试方式

直接在浏览器中打开 `index.html` 文件即可使用。无需构建步骤或服务器。
