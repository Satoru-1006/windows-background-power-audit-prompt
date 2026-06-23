# Windows 后台耗电/算力审计报告

> **审计时间**: 2026-06-23 22:52 ~ 22:54 (3 轮采样，每轮间隔 20 秒)
> **审计类型**: 只读检测，未修改任何系统设置
> **系统**: Windows 11 家庭中文版 (Build 22631)
> **硬件**: Intel Core i7-1260P (12核16线程) / 16 GB RAM / NVIDIA GeForce RTX 2050 (4GB) + Intel Iris Xe
> **电池**: 97% 电量 / 平衡模式

---

## 一、最耗电/最耗算力的后台软件 TOP 5

| 排名 | 软件名称 | 类别 | CPU 累计(s) | 内存(MB) | 磁盘I/O | 判断理由 |
|:---:|---------|------|:----------:|:--------:|:-------:|---------|
| 1 | **OpenAI Codex** | AI/开发工具 | ~1205 | ~1200 | 高 | 5 个进程累计 CPU 1200+秒，持续活跃，内存占用大，磁盘读写频繁 |
| 2 | **LibCyber Desktop** | 未知应用 | ~190 | ~196 | 高 | 4 个进程累计 CPU 190 秒，磁盘 I/O 突出 (最高 3.2 MB/s) |
| 3 | **微信 (Weixin)** | 通讯软件 | ~162 | ~338 | 低 | 主进程 CPU 142 秒 + 3 个 WeChatAppEx 子进程，内存 338 MB |
| 4 | **Google Chrome** | 浏览器 | ~59 | ~2500+ | 高 | 6+ 进程，总内存占用超过 2.5 GB，磁盘 I/O 活跃 |
| 5 | **MATLAB** | 开发工具 | ~25 | ~1100 | 低 | 内存占用 1.1 GB 为全场最高，第 3 轮 CPU 突然飙升（可能在执行计算） |

**荣誉提及**: Microsoft Word (CPU 225s)、TencentDocs (5 个进程)、Microsoft Edge (4 个进程 640MB)

---

## 二、进程资源占用详情

### 2.1 CPU 平均占用最高的进程 (3 轮采样平均 CPU 增量)

| 进程名 | PID | R1 CPU(s) | R3 CPU(s) | ΔCPU/40s | 内存(MB) | 磁盘活动 | 网络活动 | GPU | 判断理由 | 建议 |
|--------|-----|:---------:|:---------:|:--------:|:--------:|:--------:|:--------:|:---:|---------|------|
| Codex | 11132 | 428.05 | 429.62 | +1.57 | 403 | 高 | 有 | 无 | OpenAI Codex 主进程，持续消耗 CPU | 退出 Codex 或关闭后台运行 |
| Codex | 15864 | 282.44 | 283.78 | +1.34 | 230 | 高 | 有 | 无 | Codex 子进程 | 同上 |
| Codex | 13424 | 273.64 | 274.66 | +1.02 | 195 | 高 | 有 | 无 | Codex 子进程 | 同上 |
| MSPCManagerService | 6824 | 273.52 | 273.52 | 0 | 46 | 无 | 无 | 无 | 微软 PC 管理器服务，CPU 累计高但当前不活跃 | 不建议关闭（系统组件） |
| WINWORD | 6388 | 225.19 | 225.25 | +0.06 | 156 | 低 | 无 | 无 | Word 正在运行（用户当前使用中） | 正在使用，不建议关闭 |
| LibCyber Desktop | 22112 | 158.69 | 158.84 | +0.15 | 75 | 高 | 有 | 无 | LibCyber 桌面应用主进程 | 需用户确认此软件用途 |
| Weixin | 13172 | 142.20 | 142.56 | +0.36 | 232 | 低 | 有 | 无 | 微信主进程 | 不用时建议退出微信 |
| codex | 19636 | 132.02 | 132.23 | +0.21 | 148 | 中 | 有 | 无 | Codex CLI 子进程 | 退出 Codex |
| explorer | 14236 | 120.34 | 120.50 | +0.16 | 253 | 中 | 无 | 无 | Windows 资源管理器 | 不建议关闭（系统核心） |
| core-windows-amd64 | 4492 | 110.19 | 110.42 | +0.23 | 57 | 低 | 有 | 无 | LibCyber 核心服务 | 需用户确认 |
| Codex | 3420 | 83.81 | 84.09 | +0.28 | 196 | 中 | 有 | 无 | Codex 子进程 | 退出 Codex |
| Taskmgr | 37448 | 76.55 | 77.45 | +0.90 | 154 | 无 | 无 | 无 | 任务管理器（本次审计打开） | 正常，关闭即可 |
| ipf_helper | 9728 | 53.91 | 53.98 | +0.07 | 2 | 无 | 无 | 无 | Intel CPU 性能框架驱动 | 不建议关闭（驱动组件） |
| nvsphelper64 | 18900 | 47.45 | 47.55 | +0.10 | 1 | 无 | 无 | 无 | NVIDIA ShadowPlay 辅助 | 不用录屏可关闭 |
| TencentDocs | 23404 | 38.44 | 38.47 | +0.03 | 79 | 中 | 有 | 无 | 腾讯文档（隐藏模式启动） | 建议关闭开机自启 |
| MATLAB | 17620 | 4.67 | 25.48 | +20.81 | 1100 | 低 | 无 | 无 | MATLAB 第 3 轮 CPU 飙升，可能在执行计算 | 不用时退出 MATLAB |
| chrome | 21864 | 13.50 | 33.27 | +19.77 | 607~1056 | 高 | 有 | 无 | Chrome 主进程，内存波动大 | 减少标签页或退出 |
| nvcontainer | 15788 | 11.38 | 11.38 | 0 | 22 | 低 | 无 | 无 | NVIDIA 容器服务 | 不建议关闭（驱动组件） |
| eaio_agent | 9840 | 9.36 | 9.41 | +0.05 | 3 | 无 | 无 | 无 | 深信服 EAIO 安全代理 | 需用户确认（可能是企业安全软件） |
| MathWorksServiceHost | 6852 | 18.33 | 18.34 | +0.01 | 50 | 低 | 有 | 无 | MATLAB 服务宿主 | 关闭 MATLAB 后可退出 |

### 2.2 内存占用最高的进程 TOP 10

| 进程名 | PID | 内存(MB) | 说明 |
|--------|-----|:--------:|------|
| MATLAB | 17620 | 1100 | MATLAB 主程序，闲置时也占 1.1 GB |
| dwm | 3136 | 764~860 | 桌面窗口管理器（系统核心，不可关闭） |
| chrome | 21864 | 607~1056 | Chrome 浏览器，内存波动剧烈 |
| chrome | 34196 | 424~710 | Chrome 子进程 |
| MsMpEng | 11908 | 404~426 | Windows Defender（系统安全，不可关闭） |
| Codex | 11132 | 403 | OpenAI Codex |
| Weixin | 13172 | 232 | 微信 |
| Codex | 15864 | 219~230 | Codex 子进程 |
| explorer | 14236 | 253 | 资源管理器 |
| msedge | 37052 | 185~188 | Edge 浏览器 |

### 2.3 磁盘 I/O 活跃的进程

| 进程名 | I/O (KB/s) | 说明 |
|--------|:----------:|------|
| LibCyber Desktop | 最高 3,278 | 持续磁盘读写 |
| chrome | 最高 1,659 | 浏览器缓存/页面加载 |
| codex | 最高 1,096 | Codex 进程磁盘活动 |
| explorer | ~806 | 资源管理器 |
| system | ~32 | 系统内核 I/O |

### 2.4 GPU 使用情况

**NVIDIA GeForce RTX 2050**:
- 温度: 59°C
- 功耗: 10W / 35W (最大)
- 显存: 0 MiB / 4096 MiB (未使用)
- GPU 利用率: **0%**
- 无任何进程占用 GPU

> 结论：GPU 当前完全空闲，未发现 GPU 后台占用。

### 2.5 网络活跃进程

| 进程名 | 活跃连接数 | 说明 |
|--------|:---------:|------|
| powershell (审计脚本) | 64 | 本次审计产生，正常 |
| Weixin | 有连接 | 微信保持网络连接 |
| Codex | 有连接 | Codex AI 服务连接 |
| chrome | 有连接 | 浏览器网络活动 |
| TencentDocs | 有连接 | 腾讯文档同步 |

---

## 三、电源与睡眠阻止项

### 3.1 powercfg /requests

```
[显示] 无
[系统] 无
[离开模式] 无
```

> **结论**: 当前没有任何进程或驱动阻止系统睡眠。✅

### 3.2 powercfg /requestsoverride

```
无任何覆盖设置
```

### 3.3 电池状态

| 项目 | 值 |
|------|-----|
| 电池型号 | R15B07W |
| 当前电量 | 97% |
| 电池状态 | 2 (充电中/已连接电源) |
| 电源计划 | 平衡模式 |

### 3.4 powercfg /energy

> ⚠️ **需要管理员权限**，当前无法执行。如需完整能源报告，请以管理员身份运行：
> ```
> powercfg /energy /duration 60 /output energy_report.html
> ```

---

## 四、启动项分析

### 4.1 当前用户启动项 (HKCU)

| 名称 | 路径 | 发布者 | 建议禁用自启 | 理由 |
|------|------|--------|:----------:|------|
| OneDrive | C:\Program Files\Microsoft OneDrive\... | Microsoft | ⚠️ 需确认 | 如不使用 OneDrive 同步可禁用 |
| Steam | D:\Edge\Application\Steam\stea\steam.exe | Valve | ✅ 建议禁用 | 游戏平台无需开机自启 |
| quark | D:\Quark\quark.exe | 夸克 | ✅ 建议禁用 | 云盘无需开机自启 |
| BaiduYunDetect | D:\Edge\...\YunDetectService.exe | 百度 | ✅ 建议禁用 | 百度网盘检测服务，可手动启动 |
| Gaijin.Net Updater | ...\Gaijin\...\gjagent.exe | Gaijin | ✅ 建议禁用 | War Thunder 游戏更新器 |
| EADM (EA Desktop) | ...\EA Desktop\EALauncher.exe | Electronic Arts | ✅ 建议禁用 | EA 游戏平台无需常驻 |
| Mathworks Service Host | ...\MathWorks\ServiceHost\... | MathWorks | ✅ 建议禁用 | MATLAB 服务，不用 MATLAB 时无需运行 |
| electron.app.TencentDocs | D:\Edge\tx word\TencentDocs\... | 腾讯 | ✅ 建议禁用 | 腾讯文档隐藏启动，5 个进程占用资源 |
| MicrosoftEdgeAutoLaunch | ...\msedge.exe --no-startup-window | Microsoft | ⚠️ 需确认 | Edge 预启动，禁用可节省内存但影响启动速度 |
| 发送至 OneNote | OneNote.lnk | Microsoft | ⚠️ 需确认 | OneNote 快捷方式 |

### 4.2 系统级启动项 (HKLM)

| 名称 | 路径 | 发布者 | 建议禁用自启 | 理由 |
|------|------|--------|:----------:|------|
| SecurityHealth | SecurityHealthSystray.exe | Microsoft | ❌ 不建议 | Windows 安全中心托盘 |
| AdobeAAMUpdater-1.0 | ...\Adobe\...\UpdaterStartupUtility.exe | Adobe | ✅ 建议禁用 | Adobe 更新器，可手动检查更新 |
| SunloginClient | ...\SunloginClient\SunloginClient.exe | 向日葵 | ⚠️ 需确认 | 远程控制软件，如不常远程可禁用 |
| Autodesk Access | ...\AdskAccessCore.exe | Autodesk | ✅ 建议禁用 | Autodesk 更新器，可手动检查 |
| Autodesk Access Service | ...\AdskAccessService.exe | Autodesk | ✅ 建议禁用 | Autodesk 后台服务 |
| AweSun | ...\AweSun.exe | AweSun | ⚠️ 需确认 | 远程控制软件，如不常远程可禁用 |

### 4.3 WOW6432Node 启动项

| 名称 | 建议禁用自启 | 理由 |
|------|:----------:|------|
| WPSPhotoPreInstallSetApp | ✅ 建议禁用 | WPS 照片预加载 |
| Nikon Message Center 2 | ✅ 建议禁用 | 尼康消息中心 |
| LatestTIAAdminNotifier | ⚠️ 需确认 | 西门子 TIA Portal 通知 |
| Autodesk Genuine Service | ⚠️ 需确认 | Autodesk 正版验证 |

### 4.4 启动文件夹

| 名称 | 位置 | 建议禁用自启 | 理由 |
|------|------|:----------:|------|
| 发送至 OneNote | 用户启动文件夹 | ⚠️ 需确认 | OneNote 快捷发送 |
| SOLIDWORKS 2023 启动 | 公共启动文件夹 | ✅ 建议禁用 | SOLIDWORKS 自启，不常用可禁用 |
| UMTrayicon | 公共启动文件夹 | ⚠️ 需确认 | 西门子 TIA Portal 用户管理托盘 |

### 4.5 计划任务 (非 Microsoft)

| 任务名 | 执行程序 | 建议 | 理由 |
|--------|---------|:----:|------|
| Adobe Uninstaller | Creative Cloud.exe | ⚠️ 需确认 | Adobe 卸载工具 |
| Launch Adobe CCXProcess | CCXProcess.exe | ✅ 建议禁用 | Adobe CCXProcess 后台 |
| NVIDIA App SelfUpdate | NVIDIA App.exe | ⚠️ 需确认 | NVIDIA 自动更新 |
| NvProfileUpdaterDaily | NvProfileUpdater64.exe | ⚠️ 需确认 | NVIDIA 配置文件每日更新 |
| NvProfileUpdaterOnLogon | NvProfileUpdater64.exe | ⚠️ 需确认 | NVIDIA 登录时更新 |
| OneDrive 更新任务 (x3) | OneDriveStandaloneUpdater.exe | ⚠️ 需确认 | OneDrive 更新/报告/启动 |
| WPS 外部任务 | wpscloudsvr.exe | ✅ 建议禁用 | WPS 云服务 |
| WPS 更新任务 | wpsupdate.exe | ✅ 建议禁用 | WPS 自动更新 |
| Apple Software Update | SoftwareUpdate.exe | ✅ 建议禁用 | Apple 软件更新 |
| Chrome PlatformExperienceHelper (x3) | platform_experience_helper.exe | ⚠️ 需确认 | Chrome 平台体验 |
| Ubisoft Connect Background Update | upc.exe | ✅ 建议禁用 | 育碧后台更新 |

---

## 五、睡眠阻止项分析

### 5.1 当前睡眠阻止

**powercfg /requests 结果为空** — 当前没有任何进程、驱动或服务阻止系统进入睡眠。✅

### 5.2 潜在睡眠风险

虽然当前无阻止项，但以下软件在活跃时可能阻止睡眠：

| 软件/进程 | 风险 | 说明 |
|----------|:----:|------|
| 微信 (Weixin) | 中 | 保持网络连接，视频/语音通话时会阻止睡眠 |
| Chrome / Edge | 中 | 播放视频或音频时会阻止睡眠 |
| Codex | 低 | AI 推理任务可能短暂阻止 |
| Steam | 低 | 下载游戏时可能阻止睡眠 |
| 向日葵/AweSun | 中 | 远程连接会话期间阻止睡眠 |

---

## 六、分类建议

### 🟢 建议用户手动退出的软件（当前正在运行，可安全退出）

| 软件 | 当前占用 | 操作建议 |
|------|---------|---------|
| **OpenAI Codex** | CPU 1200+秒 / 内存 1.2 GB / 5 个进程 | 不使用时完全退出 Codex 应用 |
| **MATLAB** | 内存 1.1 GB / CPU 偶发飙高 | 不使用时退出 MATLAB |
| **微信** | CPU 142 秒 / 内存 338 MB | 不聊天时退出微信 |
| **TencentDocs (腾讯文档)** | 5 个进程 / 内存 170 MB | 隐藏模式启动，建议退出 |
| **LibCyber Desktop** | CPU 190 秒 / 磁盘 I/O 高 / 4 个进程 | 需确认软件用途后决定 |

### 🟡 可考虑手动关闭开机自启的软件

| 软件 | 自启项位置 | 理由 |
|------|-----------|------|
| Steam | HKCU Run | 游戏平台无需常驻，需要时手动打开 |
| EA Desktop (EADM) | HKCU Run | 同上 |
| 夸克 (quark) | HKCU Run | 云盘无需开机自启 |
| 百度网盘 (BaiduYunDetect) | HKCU Run | 检测服务可按需启动 |
| Gaijin.Net Updater | HKCU Run | 游戏更新器非常驻必需 |
| MathWorks Service Host | HKCU Run | MATLAB 服务，不用时无需运行 |
| Adobe AAMUpdater | HKLM Run | 可手动检查更新 |
| Autodesk Access (2项) | HKLM Run | 可手动检查更新 |
| WPS 相关 (3项) | 注册表+计划任务 | 云服务和更新可按需 |
| SOLIDWORKS 2023 启动 | 公共启动文件夹 | 不常用可禁用 |
| Apple Software Update | 计划任务 | 可手动更新 |
| Ubisoft Connect | 计划任务 | 游戏平台后台更新 |
| 向日葵 / AweSun | HKLM Run | 不常远程可禁用 |

### 🔴 不建议关闭的系统/驱动进程

| 进程 | 说明 |
|------|------|
| explorer | Windows 资源管理器 |
| dwm | 桌面窗口管理器 |
| svchost | 系统服务宿主 |
| MsMpEng | Windows Defender |
| sihost / ctfmon | 系统输入法/Shell 基础设施 |
| ipf_helper | Intel CPU 性能框架驱动 |
| nvcontainer / nvsphelper64 | NVIDIA 驱动组件 |
| RuntimeBroker | Windows 运行时代理 |
| SecurityHealth | Windows 安全中心 |
| taskhostw | Windows 任务宿主 |
| SenaryAudioApp | 声卡驱动（Senary 声科技） |
| TextInputHost | 输入法宿主 |
| SearchHost / StartMenuExperienceHost | 搜索和开始菜单 |
| Memory Compression | 内存压缩（系统优化） |

### ⚠️ 需要用户确认的软件

| 软件 | 当前状态 | 需要确认的问题 |
|------|---------|--------------|
| **LibCyber Desktop** | 4 个进程活跃，磁盘 I/O 高 | 这是什么软件？是否为工作必需？如果是，保持运行；如果不是，建议退出 |
| **OneDrive** | 开机自启 | 是否使用 OneDrive 同步文件？不用可禁用 |
| **向日葵远程 (SunloginClient)** | 开机自启 | 是否需要远程控制此电脑？不需要可禁用 |
| **AweSun** | 开机自启 | 同上 |
| **eaio_agent** | 运行中 (CPU 9s) | 深信服 EAIO 安全代理，是否为企业安全要求？ |
| **aTrustAgent** | 运行中 (内存 78MB) | 是否为企业/学校安全认证？ |
| **UMTrayicon** | 开机自启+运行中 | 西门子 TIA Portal 用户管理，是否常用？ |
| **LatestTIAAdminNotifier** | 开机自启 | 西门子 TIA Portal 通知，是否需要？ |
| **Autodesk Genuine Service** | 开机自启 | Autodesk 正版验证，禁用可能影响软件使用 |
| **Nikon Message Center 2** | 开机自启 | 尼康相机消息中心，是否需要？ |
| **node** (PID 27792) | 运行中 (内存 73MB) | Node.js 后台进程，是否为某个开发工具的依赖？ |
| **gjagent** | 开机自启+运行中 | Gaijin (War Thunder) 游戏更新器 |

---

## 七、总结

### 资源消耗概览

| 指标 | 当前状态 | 评估 |
|------|---------|------|
| CPU | i7-1260P 16 线程 | Codex 5 进程累计 1200+ 秒为最大消耗源 |
| 内存 | 16 GB 总量，仅剩 ~2.3 GB | ⚠️ 内存紧张！Chrome+MATLAB+Codex+微信 占用大量内存 |
| 磁盘 | SSD | LibCyber 和 Chrome 有持续 I/O |
| GPU | RTX 2050 完全空闲 | ✅ 无后台 GPU 占用 |
| 电池 | 97%，平衡模式 | ✅ 正常 |
| 睡眠阻止 | 无 | ✅ 无阻止项 |

### 核心建议

1. **最优先**: 退出 **OpenAI Codex**（5 个进程消耗 1200+ CPU 秒、1.2 GB 内存）
2. **高优先**: 退出不用的 **MATLAB**（1.1 GB 内存）和 **微信**（338 MB）
3. **中优先**: 禁用不必要的开机自启项（Steam、EA、夸克、百度网盘、Gaijin、MathWorks 等）
4. **低优先**: 清理 Chrome 标签页（当前内存占用 2.5 GB+）
5. **建议确认**: LibCyber Desktop 是什么软件？4 个进程持续活跃且磁盘 I/O 高

> ⚠️ **重要提醒**: 本报告仅为只读检测结果，所有建议需要用户自行判断和手动操作。报告中不确定的项目已标注"需用户确认"。

---

*报告生成时间: 2026-06-23 22:54*
*审计工具: PowerShell 原生命令 + nvidia-smi*
*采样方式: 3 轮采样，每轮间隔 20 秒，共 ~60 秒*
