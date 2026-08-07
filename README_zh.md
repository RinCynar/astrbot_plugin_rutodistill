# astrbot_plugin_rutodistill

[English](README.md) | **简体中文**

一个基于 AstrBot v4.x 的角色蒸馏插件。通过多轮对话交互，蒸馏用户的语言风格、认知模式、价值观与行为习惯，并在后续对话中模拟该风格，包括标点、空格与括号表情。兼容 AstrBot API 4.11.4 及以上版本。

## 功能

- **蒸馏模式**：`/r-start` 进入蒸馏学习模式。首次进入时自动抛出一个随机话题以开始交互。
- **静态锚点模式**：`/r-lock` 进入静态锚点模拟模式，锁定当前角色以保持一致的模拟。
- **后台异步蒸馏**：蒸馏通过 `asyncio.create_task` 运行，不阻塞回复链路。
- **自然对话风格约束**：保持对话风格自然，避免机械重复。
- **Essentia 框架防御**：防止回音室式重复与黄脸表情输出。
- **角色导出**：`/r-export` 生成对齐 Essentia Persona Framework v1.0 的 Markdown 角色提示词。`/r-export json` 输出原始 Profile。
- **Profile 导入**：`/r-import` 恢复 Profile JSON 文件。
- **快照回滚**：`/r-rollback` 恢复上一次蒸馏快照。
- **蒸馏模型管理**：`/r-info` 列出、设置或清除蒸馏模型。
- **状态查看**：`/r-status` 显示交互轮数、收敛度与 Profile 卡片。
- **客观收敛度**：收敛度基于最近 N 轮的实际变化幅度计算。
- **降级保护**：在 LLM JSON 失败或网络波动时静默回退。
- **本地持久化**：数据存储于 `data/plugin_data/astrbot_plugin_rutodistill/`，采用原子写入与并发锁。
- **数据重置**：`/r-start reset` 清除个人数据。

## 下载

从仓库安装：

https://github.com/RinCynar/astrbot_plugin_rutodistill

## 构建

本插件基于 AstrBot v4.x 插件 API 构建，无需单独编译。

如需直接使用最新源码，克隆仓库并将插件目录放入 AstrBot 插件目录。AstrBot 在启动时加载该插件。

## 许可证

本项目基于 MIT 许可证发布。
