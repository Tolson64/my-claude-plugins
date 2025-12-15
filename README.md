# My Claude Plugins

我的个人 Claude Code 插件市场

## 安装

使用以下命令添加此插件市场：

```bash
/plugin marketplace add Tolson64/my-claude-plugins
```

## 可用插件

### markdown-formatter - Markdown 图文排版工具

专业的 Markdown 文档优化插件，提供：
- 📝 自动格式化 Markdown 文档
- 🖼️ 批量处理图片引用
- 📑 自动生成文档目录
- 🤖 智能文档分析代理

**安装：**
```bash
/plugin install markdown-formatter@my-claude-plugins
```

**快速开始：**
```bash
/format-markdown      # 格式化当前文档
/format-images        # 优化图片
/add-toc             # 生成目录
```

[查看详细文档](./plugins/markdown-formatter/README.md)

---

### example-plugin - 示例插件

示例插件 - 演示插件结构

## 添加新插件

1. 在 `plugins/` 目录下创建新的插件文件夹
2. 在插件文件夹中添加 `.claude-plugin/plugin.json` 配置文件
3. 在 `.claude-plugin/marketplace.json` 中添加插件条目
4. 提交并推送到 GitHub

## 开发

本地测试市场：

```bash
/plugin marketplace add ./path/to/my-claude-plugins
```

## 许可证

MIT
