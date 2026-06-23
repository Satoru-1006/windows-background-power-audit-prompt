# Windows Background Power Audit Prompt

> A read-only prompt for auditing Windows background power and compute usage.

[中文版](README.zh-CN.md) | English

This repository contains a bilingual prompt designed for AI coding agents or desktop assistants that need to inspect Windows background activity without changing system state.

The core rule is simple:

**Only inspect. Only read. Only analyze. Only generate a report.**

The prompt asks the assistant to collect and reason about processes, startup items, scheduled tasks, power requests, CPU, memory, disk, network, GPU, battery, and sleep-prevention signals, while explicitly forbidding actions such as killing processes, changing services, editing registry keys, modifying power plans, deleting files, installing tools, or performing any "cleanup" or "optimization".

## Prompt Files

- [Chinese version](prompts/windows-background-power-audit.zh.md)
- [English version](prompts/windows-background-power-audit.en.md)

## Example AI Feedback

The prompt was tested against a Windows background audit workflow. The generated feedback report and screenshots are included here:

- [AI feedback report](feedback/background_power_audit.md)
- Screenshot 1: summary table and audit completion
- Screenshot 2: confirmation area and generated report file

![AI feedback summary](assets/ai-feedback-summary.png)

![AI feedback report file](assets/ai-feedback-report-file.png)

## What This Prompt Is For

- Finding background processes that may be consuming CPU, memory, disk, network, GPU, or battery.
- Checking whether apps or services may prevent sleep.
- Separating normal system components from user-installed apps that deserve manual review.
- Producing a Markdown audit report with evidence and recommendations.

## What This Prompt Must Not Do

This prompt is intentionally defensive. It tells the AI assistant not to:

- close, kill, suspend, resume, or restart processes
- start or stop services
- disable startup items
- modify scheduled tasks
- edit the registry
- change power plans or power modes
- delete, move, clean, compress, or alter files
- install or download third-party tools
- change firewall, network, driver, GPU, or system settings

The output should remain advisory. The user decides what to do next.

## Repository Structure

```text
.
├── assets/
│   ├── ai-feedback-report-file.png
│   └── ai-feedback-summary.png
├── feedback/
│   └── background_power_audit.md
└── prompts/
    ├── windows-background-power-audit.en.md
    └── windows-background-power-audit.zh.md
```

## License

MIT
