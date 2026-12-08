---
title: 让外接屏熄屏、主机不睡：用 DDC/CI 绕开系统关屏 API
date: 2026-12-08 17:50:00 +0800
categories: [计算机]
tags: [windows, powershell, ddc-ci, 新式待机, 电源管理, 自动化]
description: 笔记本接一台外接屏当常驻终端，要它熄屏但不能睡。做法是绕开 Windows 关屏 API，直接用 DDC/CI 让显示器自己进入睡眠——系统的待机判定从头到尾不参与。
---

## 方案

要让外接屏熄灭而主机继续满速运行，**不要用 Windows 的关屏 API，改用 DDC/CI 直接命令显示器进入睡眠**。

一句话原理：`SC_MONITORPOWER` 是「告诉系统屏幕关了」，系统据此判断用户离开，于是在新式待机（S0）平台上顺理成章地进入睡眠；而 DDC/CI 是「告诉显示器自己关掉」，Windows 全程不知道屏幕灭了，也就没有理由睡。

写下去只有一行核心操作：

```powershell
// 通过 dxva2.dll 拿到物理显示器句柄后
SetVCPFeature(hPhysicalMonitor, 0xD6 /* 电源 */, 4 /* off */);
```

`0xD6` 是显示器的电源模式特性码：`1` = 开，`2` = 待机，`3` = 挂起，`4` = 关。写 `4`，屏幕黑掉；写 `1`，立刻亮回来。

这套东西现在在这台机器上的形态：

| 场景 | 行为 |
| --- | --- |
| `Ctrl+Alt+S` | 立即熄屏 |
| `Ctrl+Alt+W` | 立即亮屏 |
| 空闲 5 分钟 | 自动熄屏 |
| 熄屏后 | 累计晃动鼠标 1024px，或连按方向键 5 次，自动亮屏 |
| 想彻底关掉自动熄屏 | 点任务栏图标，或 `Ctrl+Alt+Q` 停掉守护 |
| 开机 | 登录即熄屏 + 开始监控，不用手动点 |

熄屏期间 CPU 满速、网络不断、任务继续跑，回来不用输密码。这是它和「按一下电源键关屏」最关键的区别。

## 为什么系统关屏会把机器一起搞睡

先看清敌人是谁。

`SC_MONITORPOWER` 这条命令的字面意思是「关闭显示器」，但在 S0 新式待机平台上，它同时是一个**用户在场状态的信号**。系统收到它，就等于收到「人走了」，接着启动自己的无人值守计时——这台机器上那个隐藏值 `UNATTENDSLEEP` 默认为 **120 秒**：

```powershell
# 注意是 /qh，带隐藏项；/q 看不到 UNATTENDSLEEP
powercfg /qh SCHEME_CURRENT SUB_SLEEP UNATTENDSLEEP
```

于是「关屏」两分钟后自动变成「整机待机」，网络断开、任务中断、唤醒要密码。

事件日志是最直接的证据：

- `Kernel-Power 506` = 进入新型待机，原因字段写着 `SC_MONITORPOWER`；
- `Kernel-Power 507` = 退出，原因是 `Input Keyboard`。

因果链干净得没有解释空间：**是我自己那条关屏命令触发的待机**。

再确认这台机器的睡眠能力，答案更明确——`powercfg /a` 里只有：

```text
待机 (S0 低电量待机) 连接的网络
```

`S1` / `S2` / `S3` 全部写着「系统固件不支持」。也就是说，这里没有传统意义上「内存供电、只停 CPU」的浅睡眠可用，关屏和深待机之间没有中间档。

![Windows 关屏 API 与 DDC/CI 两条路径的系统状态差异](/downloads/laptop-external-monitor-ddc-screen-off-paths.png)

左边这条路我走过，代价是每晚被踢下线二十几次。右边这条路是现在在用的。

## 思路一：把「关屏」和「系统判定」解耦

一旦意识到问题出在「谁来决定屏幕黑不黑」，解法就清楚了：**让显示器自己黑，别让系统替它决定**。

DDC/CI 是显示器的一条带外控制通道，走的是显示线里的 I²C 引脚，跟 Windows 的显示状态机没有关系。显示器收到 `0xD6=4` 之后自己进入低功耗，Windows 那边画面还在、渲染还在、鼠标位置还在——它凭什么认为你走了？

这条思路的代价也要说清楚：

- 显示器菜单里必须打开 DDC/CI（大多数默认开启，个别型号关着）；
- 走 HDMI/DP 直连没问题，经过某些 KVM、扩展坞、转接器可能被吞掉；
- 写失败不会有异常，只会返回 `false`——所以**必须重试 + 回读校验**，否则你以为是黑屏了，其实屏幕亮了一整晚。

拿到物理显示器句柄的过程比想象中绕：`EnumDisplayMonitors` 只能拿到逻辑屏，还要经 `GetPhysicalMonitorsFromHMONITOR` 才落到具体那台显示器。这台机器上还有个额外的坑——`dxva2.dll` 里**没有导出** `SetVCPFeatureAndVCPFeatureReply`（带回读的写），只有 `GetVCPFeatureAndVCPFeatureReply`（只读）。所以写操作退化成 3 参数的 `SetVCPFeature`，回读另外发一次请求。

## 思路二：熄屏之后，必须还有「回来」的路

这是整个方案里最容易被忽略的一半。

屏幕黑了，Windows 认为一切正常，所以**不会有任何唤醒事件**——鼠标动、键盘按，系统都当无事发生。想亮屏，只能自己盯着输入。

用 `GetLastInputInfo` 取系统级最后输入时间，鼠标键盘都覆盖：

```powershell
[DllImport("user32.dll")]
public static extern bool GetLastInputInfo(ref LASTINPUTINFO plii);
// idle = TickCount - lii.dwTime（注意 32 位计数器回绕）
```

但「有输入就亮屏」这个朴素规则，实际用起来是灾难性的：

**第一个问题：刚熄屏就被自己的按键余波唤醒。** 按下热键的手还没离开键盘，最后那个按键事件才发生，守护立刻判定「有输入」，屏幕瞬间又亮。

**第二个问题：动一下鼠标就亮，等于白熄。** 后台程序会自己挪光标，手碰桌子都能让鼠标动一像素。

所以规则要改成有状态、有门槛的：

![守护进程的两个状态与各自的唤醒条件](/downloads/laptop-external-monitor-ddc-screen-off-state.png)

- 熄屏后 **3 秒**内的任何输入只刷新基准，不累计（去抖）；
- 之后**累计**鼠标位移 ≥ 1024px（主屏宽度的一半），或方向键**连按** ≥ 5 次，才亮屏；
- 单次超过门槛值的光标跳变判为「程序瞬移」，直接忽略。

真实日志里这两条同时生效过：

```text
[2026-12-08 17:18:00] ignored cursor jump 1025px (teleport)
[2026-12-08 17:19:11] wake: travel=1378px arrows=0 -> screen ON (ddc ok=1)
```

第一行是程序把光标挪走被识破，第二行是人真的晃了 1378px 才亮。

## 思路三：状态只能有一份

熄屏、亮屏、自动、手动，四条路径都能改变屏幕状态。早期这一块是散的，于是出现了一个很难查的 bug：

> 手动按「亮屏」，屏幕亮了，但守护内部还记着「屏幕是黑的」，于是它再也不自动熄屏了。

原因是「屏幕亮没亮」这个事实存在两处：一处在真实世界，一处在守护的内存里。手动操作只改了前者。

修法是把所有改变状态的请求收进**一个命令通道**：守护每 100ms 轮询一个文本文件，读到什么做什么，读完即删。

```text
off / on / reoff / autopause / autoresume / autotoggle / status
```

请求方只管写一个字进文件，不需要知道守护在哪、PID 是多少、是不是活着。好处立刻显现：

- 手动亮屏也走这个通道，守护的状态自然同步；
- 重复启动守护不再静默退出——第二个实例发现互斥体 `Global\ScreenIdleWatchdog` 被占用，就转发一个 `reoff` 并弹通知，而不是让人对着图标点半天以为坏了；
- 后面加托盘开关时，只是多了一个命令字，主循环没动。

## 思路四：能一键关掉的自动化，才敢让它常驻

一个会自动把屏幕弄黑、还不太好关的后台程序，是负资产。笔记本偶尔要当普通笔记本用，这时候「5 分钟自动黑屏」就是纯骚扰。

所以最后加的是一层显式的可控性：

![任务栏托盘里的息屏守护图标](/downloads/laptop-external-monitor-ddc-screen-off-tray.png)

- 任务栏图标两态：绿色显示器 = 自动熄屏开启，灰屏加斜杠 = 关闭；左键单击切换；
- 开关持久化在 `watchdog.state`，重启、重新登录都保留选择；
- 守护每秒写一行心跳，托盘靠它判断守护是否还活着：

```text
auto=on;screen=off;idle=374;pid=8152;ts=2026-12-08 18:14:33
```

还有一个兜底，我觉得比前面所有功能都重要：守护的 `finally` 块里一定调一次亮屏。

```powershell
finally {
    Write-Log 'watchdog stopping'
    try { [void](Set-MonitorPowerRetry 1) } catch {}
    $mtx.ReleaseMutex()
}
```

任何异常退出、手动结束进程、注销，屏幕都会亮回来。**一个能让屏幕变黑的后台程序，必须有这条退路。**

## 至此，回头讲历程

上面的思路不是一次想出来的。真实的顺序是：先撞墙，再换材料。

### 第一版：用了系统 API，然后被系统教训

最初的需求听起来只是「加个关屏快捷键」。于是广播 `SC_MONITORPOWER`、配 VBS 无窗口启动器、用 `pylnk3` 生成桌面快捷方式并手工 patch `.lnk` 二进制偏移 `0x40` 写热键 `Ctrl+Alt+S`。

按下，屏幕黑了，然后机器睡了。一晚上触发二十几次待机，每次回来都要重新登录。这是那一版的全部成果。

### 第一版的补丁：改电源设置

查到 `UNATTENDSLEEP` 默认 120 秒后，把这几个超时全部按住：

```powershell
powercfg /setacvalueindex SCHEME_CURRENT SUB_SLEEP UNATTENDSLEEP 0
powercfg /setdcvalueindex SCHEME_CURRENT SUB_SLEEP UNATTENDSLEEP 0
powercfg /setacvalueindex SCHEME_CURRENT SUB_SLEEP STANDBYIDLE 0
powercfg /setdcvalueindex SCHEME_CURRENT SUB_SLEEP HIBERNATEIDLE 0
powercfg /setactive SCHEME_CURRENT
```

顺手把显示器自动关闭超时 `VIDEOIDLE` 也归零——因为在这台机器上，**Windows 自己关屏同样会触发待机**，这是后来才发现的一条隐藏地雷。

设置生效后能撑住了，但这是「大概率没事」，不是「一定没事」。系统更新、策略重置、某次正好赶上判定窗口，都可能让它重新睡过去。对一个要挂整晚的终端来说，这种方案不合格。

### 转向：不再和系统商量

真正的转折是接受一个事实：**S0 平台上「关屏 = 进待机」是固件级设计，靠改电源计划只能缓解，不能修复。**

于是放弃「让 Windows 关屏」，改成「让显示器自己关」。DDC/CI 方案一次成功：写 `0xD6=4` 后回读 `4`，熄屏整晚，待机事件 0 条。

### 第二版：从一次性命令到常驻守护

有了 DDC 之后，「熄屏」变成了一件可以随时做的事，但没人按热键它就不会发生。于是有了守护：空闲计时、熄屏、盯输入、亮屏。

上线当晚就暴露了前面说的两个体验问题（按键余波、动一下就亮），第二版补上 3 秒去抖、1024px 位移门槛、方向键计数、DDC 写失败重试 3 次与通知、日志加日期。手动亮屏后守护不同步的问题，就是这时候用命令通道解决的。

### 第三版：把开关交回用户手里

最后一版只加了一件事：任务栏图标。两态图标、右键菜单、`watchdog.state` 持久化、`watchdog.status` 心跳、守护离线时图标变灰。

顺便踩到一个 Windows 11 的小坑：新注册的托盘图标默认被折叠进 `^` 里看不见，得改注册表把它提上来。

```text
HKCU\Control Panel\NotifyIconSettings\<hash>  →  IsPromoted = 1
```

## 这一路踩的坑

和思路无关，但换台机器重做时一定会再遇到。

**P/Invoke 的 `wParam` 用 `IntPtr`，不要用 `UIntPtr`。** 第一版关屏脚本「按了没反应」，原因是签名写了 `UIntPtr`，`Int32` 转不过去，四条 `SendMessage` 全部抛异常且被宿主吞掉：

```text
无法将"System.Int32"类型的"61808"值转换为"System.UIntPtr"
```

**PS 5.1 读无 BOM 的 `.ps1` 会按本地 ANSI 解码。** 中文注释不只是乱码，乱码字节可能吃掉引号、破坏语法解析，报错位置还指东打西。要么纯 ASCII，要么存成 UTF-8 **带 BOM**。

**位运算字面量有符号陷阱。**

```powershell
0x80000000                  # Int32，是负数
[uint32]0x80000000          # 直接报错
[uint32]([long]0x80000000)  # 正确
```

**WMI 的显示器类不能控电源。** `root\wmi` 下只有读 EDID 的方法，想控屏只有 Windows 关屏 API（会待机）或 DDC/CI 两条路。

**受限会话里 LOLBin 全被拦。** `cscript` / `wscript` / `reg.exe` / `schtasks` / `Add-Type` 在工具会话里跑不通，长驻进程不能靠计划任务拉起，只能由登录启动项或用户双击启动。

**改脚本后必须重启守护。** 守护是长驻 PowerShell 进程，改文件不会自动生效，杀了重起才算数。

## 文件与热键

都在 `C:\Users\ligua\Tools\`：

| 文件 | 作用 |
| --- | --- |
| `IdleWatchdog.ps1` | 守护主体：空闲判定、唤醒判定、命令通道、状态心跳 |
| `MonitorDDC.ps1` | DDC/CI 一次性操作，`-Action Query/Off/On` |
| `ScreenTray.ps1` | 任务栏图标与右键菜单 |
| `RequestScreenOff.ps1` / `RequestScreenOn.ps1` | 手动请求入口，无守护时降级为直接 DDC |
| `StartWatchdog.vbs` / `StartWatchdogAuto.vbs` / `StartTray.vbs` | 无窗口启动器 |
| `watchdog.state` / `watchdog.status` / `watchdog.log` | 持久化开关 / 实时状态 / 日志 |

| 快捷键 | 作用 |
| --- | --- |
| `Ctrl+Alt+S` | 立即熄屏 |
| `Ctrl+Alt+W` | 立即亮屏 |
| `Ctrl+Alt+A` | 启动守护（立即熄屏 + 开始监控） |
| `Ctrl+Alt+Q` | 停止守护（退出时强制亮屏） |

## 几条能复用的判断

**系统 API 的副作用大过功能本身时，就绕开它。** `SC_MONITORPOWER` 的功能是关屏，副作用是让系统认定用户离开。副作用致命，那就别用。

**排查睡眠问题，先看有没有 S3。** `powercfg /a` 一句话定性；查隐藏项必须用 `qh`，`q` 会漏掉 `UNATTENDSLEEP` 这种决定性问题项。

**事件日志比设置面板有用。** `Kernel-Power 506/507` 的 reason 字段直接告诉你是谁触发的待机，不用猜。

**给自动化留退路，也给它一个开关。** 熄屏失败要能重试并提示，守护退出要能亮屏，自动行为要能一键关掉——否则它迟早会变成你需要对抗的东西。

---

*附：DDC/CI 能做的远不止电源。亮度、对比度、输入源切换（`0x60`）、色温，只要显示器菜单里能调的，基本都能从命令行调。*
