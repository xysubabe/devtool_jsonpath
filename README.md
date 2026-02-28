# JSONPath 提取工具

一个纯前端的 JSONPath 测试和调试工具，帮助开发者快速验证 JSONPath 表达式的提取结果。

## 功能特性

- **JSON 编辑器** - 语法高亮，支持格式化和复制
- **JSONPath 提取** - 支持完整的 JSONPath 语法
- **智能建议** - 自动分析 JSON 结构，生成常用 JSONPath 表达式
- **实时校验** - 输入时实时检查 JSON 格式错误

## 支持的 JSONPath 语法

| 语法 | 说明 | 示例 |
|------|------|------|
| 属性访问 | 获取对象属性 | `$.store.book` |
| 数组索引 | 索引访问 | `[0]`, `[-1]`, `[0,2]` |
| 数组切片 | 范围访问 | `[0:3]`, `[:2]`, `[2:]` |
| 通配符 | 匹配所有 | `*`, `[*]` |
| 过滤表达式 | 条件筛选 | `[?(@.price < 10)]` |
| 递归搜索 | 深度查找 | `$..author` |
| 逻辑运算 | &&, \|\|, ! | `[?(@.price >= 10 && @.price < 20)]` |

## 使用方式

### 本地运行

直接在浏览器中打开 `index.html` 文件即可使用，无需构建步骤或服务器。

### 操作步骤

1. 在编辑器中输入或粘贴 JSON 数据
2. 点击「格式化 JSON」按钮格式化并生成智能建议
3. 在「猜你想查」面板点击建议，或手动输入 JSONPath 表达式
4. 点击「提取」按钮查看结果

## 文件结构

```
devtool_jsonpath/
├── index.html              # 主页面
├── jsonpath-help.html      # JSONPath 语法完整参考
├── jsonpath-intro.html     # JSONPath 简介页面
├── README.md               # 说明文档
└── CLAUDE.md               # Claude Code 使用指南
```

## 技术栈

- **CodeMirror** - 代码编辑器，支持 JSON 语法高亮
- **原生 JavaScript** - 内置 JSONPath 实现，无外部依赖
- **CSS3** - Flexbox 布局，渐变按钮，动画效果

## 浏览器支持

支持所有现代浏览器（Chrome, Firefox, Safari, Edge）

## License

MIT
