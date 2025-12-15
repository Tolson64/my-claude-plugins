# My Claude Plugins

我的个人 Claude Code 插件市场

## 安装

使用以下命令添加此插件市场：

```bash
/plugin marketplace add Tolson64/my-claude-plugins
```

## 可用插件

- **example-plugin**: 示例插件 - 可以替换为你自己的插件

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
