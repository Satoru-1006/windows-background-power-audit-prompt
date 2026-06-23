# Windows 后台耗电 / 算力审计 Prompt

> 一个用于审计 Windows 后台耗电与算力占用的只读安全 Prompt。

English: [README.md](README.md)

这个仓库收录了一份中英文双语 Prompt，适合给 AI 编程助手、桌面助手或本地自动化代理使用，用来检查 Windows 电脑中可能消耗 CPU、内存、磁盘、网络、GPU、电量，或阻止系统睡眠的后台活动。

核心原则是：

**只检测、只读取、只分析、只生成报告。**

该 Prompt 明确要求助手只输出发现、证据、判断依据和建议，不允许执行任何会改变电脑状态的操作。

## Prompt 文件

- [中文版 Prompt](prompts/windows-background-power-audit.zh.md)
- [英文版 Prompt](prompts/windows-background-power-audit.en.md)

## AI 反馈示例

仓库中包含一次 Windows 后台审计流程的 AI 反馈示例：

- [AI 反馈 Markdown 报告](feedback/background_power_audit.md)
- 截图 1：审计完成与核心发现摘要
- 截图 2：生成的报告文件与确认区域

![AI 反馈摘要](assets/ai-feedback-summary.png)

![AI 反馈报告文件](assets/ai-feedback-report-file.png)

## 适用场景

- 找出可能在后台消耗 CPU、内存、磁盘、网络、GPU 或电量的软件。
- 检查是否存在阻止电脑睡眠的请求。
- 区分系统组件、驱动组件和需要用户自行确认的第三方软件。
- 生成带有证据和建议的 Markdown 审计报告。

## 明确禁止

这个 Prompt 的重点是安全和只读。它要求 AI 助手不得：

- 关闭、结束、kill、挂起、恢复或重启任何进程
- 启动或停止服务
- 禁用或启用启动项
- 修改计划任务
- 修改注册表
- 修改电源计划或电源模式
- 删除、移动、清理、压缩或改动文件
- 安装或下载第三方工具
- 修改防火墙、网络、驱动、GPU 或系统设置
- 执行任何“优化”“修复”“清理”“加速”“关闭后台”等实际操作

最终输出应当只是建议。是否操作，由用户自己判断。

## 仓库结构

```text
.
├── assets/
│   ├── ai-feedback-report-file.png
│   └── ai-feedback-summary.png
├── feedback/
│   └── background_power_audit.md
├── prompts/
│   ├── windows-background-power-audit.en.md
│   └── windows-background-power-audit.zh.md
├── README.md
└── README.zh-CN.md
```

## 许可

MIT
