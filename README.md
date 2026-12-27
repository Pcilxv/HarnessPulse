![HarnessPulse · Codex 与 Antigravity 的桌面用量仪表盘](assets/banner.png)

<p align="center">
  <a href="https://github.com/Pcilxv/HarnessPulse/releases/latest"><strong>下载 Windows 11 x64 安装包</strong></a> ·
  <a href="README_EN.md">English</a> · <a href="CHANGELOG.md">更新记录</a> ·
  <a href="PRIVACY.md">数据与隐私</a> · <a href="https://github.com/Pcilxv/HarnessPulse/issues">反馈</a>
</p>

# HarnessPulse

让 Agent 在后台工作时，瞥一眼任务栏就能看到输出速度。点开面板，看它正在生成还是调用工具、用的哪个模型、还剩多少额度。想知道哪次对话消耗最多，再展开「用量历史」。

**Windows 11 x64 · 免费使用 · 本地统计 · 中文界面**

<table>
<tr>
<td width="46%" align="center"><img src="assets/demo.gif" width="372" alt="从双端实时速率切换到 Codex 周额度，再悬停查看每天的 Token 用量"></td>
<td valign="top">

### 一眼看清两个端

**任务栏**　绿环代表 Codex，蓝紫环代表 Antigravity，双色环代表两端同时活跃。也可以打开桌面悬浮胶囊，按住任意位置就能拖动。松手时只有靠近屏幕边缘才会吸附，放在屏幕中间也能记住位置。

<img src="assets/capsule-live.png" width="148" alt="生成时显示每秒输出 Token 数"> <img src="assets/capsule-idle.png" width="148" alt="空闲时显示剩余额度">

**实时概览**　切换最近 1、2 或 5 分钟，查看输出速度、工具阶段和推理强度。带 `~` 的数值与虚线表示估算，实线表示已结算。选中「全部」后，在「今日数据」和「网络情况」之间移动鼠标，即可对比两端明细。

**本轮额度**　按 Codex 实际重置时间追踪。比如周四中午重置，选「Codex · 本轮」就能看到重置后用掉的 Token 和 API 等值费用。切到「Codex · 全天」或「全部端 · 全天」，就能与用量历史对照。

**长期统计**　查看累计用量、常用模型、推理强度和活动热力图。指向任意一天就能读到当天的数字。

</td>
</tr>
</table>

## 0.7.0 · 识别运行模式，合并多台电脑的 Codex 用量

<img src="assets/modes.png" width="490" alt="持续模式的五格信号灯与 Fast 模式金色闪电同时亮起">

**持续模式**亮起青蓝紫五格灯。开启 **Fast** 时，强度文字后会出现一枚带呼吸光效的金色闪电。两种标记可以同时显示。

<img src="assets/devices.png" width="442" alt="家里电脑和公司电脑已配对，可立即同步或生成配对码">

**多设备同步默认关闭。** 本版提供 Windows 客户端，需要自行准备兼容的 HTTPS 同步服务。安装包不含服务端，登录 ChatGPT 不会自动同步。

1. 打开「偏好设置 → 多设备同步 → 连接设备」，填写服务地址、设备别名和服务端签发的一次性配对码。
2. 首次同步完成后，点击「生成配对码」，在另一台电脑上填写同一地址和新码。每个码只能使用一次，10 分钟有效。
3. 选择「Codex」，用云朵菜单切换「全部设备」或单台电脑。两台电脑同时工作时，用量按请求去重合并。离线记录会在恢复连接后补传。

仅同步可识别的 Codex 已结算请求。首次配对前只剩每日汇总的旧记录无法合并。实时速率、项目与对话、每轮明细和 Antigravity 用量仍在本机查看。配对前请阅读[数据与隐私](PRIVACY.md#多设备同步)。

## 这一轮额度花在哪儿了？

| 实时概览 | Codex 每轮明细 | Token 活动 |
|:--:|:--:|:--:|
| ![实时速率与当前 Agent](assets/overview.png) | ![额度轮次与每日消耗](assets/weekly.png) | ![长期趋势和热力图](assets/activity.png) |

账户额度可以跨设备变化，「每轮明细」里的 Token 和费用只汇总本机有记录的请求。每日占比由额度快照差值推算，缺少快照时显示「—」。Antigravity 可查看本机使用量、缓存命中等指标，账户周额度明细仅适用于 Codex。

## 从一天的波峰，查到具体模型与对话

![用量历史，包含五项指标、吞吐曲线、网络流量、模型与推理强度分布](assets/history.png)

- **今天哪几个小时最忙？** 今天和昨天按小时看，长区间按天看。切换输出、费用、上传和下载，找出高峰。
- **换模型后快了多少？** 比较模型的吞吐、缓存命中、工具表现与用量占比，悬停推理强度查看模型构成。
- **哪个项目最耗 Token？** 按项目展开对话。可关联的子智能体和自动审查归入主对话。支持搜索、筛选与 CSV 导出。

图中使用演示数据。API 等值费用按模型单价估算，实际支付请以服务商账单为准。`≥` 表示部分请求缺少价格，可在偏好设置中补充自定义单价。

## 安装与更新

1. 在 [最新版本](https://github.com/Pcilxv/HarnessPulse/releases/latest) 的 **Assets** 中下载文件名以 `_x64-setup.exe` 结尾的安装包。
2. 运行安装包并确认 Windows 管理员提示。安装程序会配置用于进程网速统计的本地服务。
3. 启动 HarnessPulse。它会从当前 Windows 用户的本地记录开始导入。首次导入可在偏好设置查看进度。没有数据时，先在 Codex 或 Antigravity 中完成一次请求。
4. 在偏好设置中按需打开任务栏条、悬浮胶囊或 Antigravity 高精实时采集。默认的 Antigravity 采集只读取本机记录。

已有 0.5.x 的用户请手动安装一次 0.6.0 或更高版本。之后可在 **偏好设置 → 关于与更新** 中检查版本，阅读更新说明并选择是否下载。自动检查可关闭。应用会在启动安装前验证更新包签名和版本。

## 数据在你手里

默认仅在本机统计。启用多设备同步后，Codex 脱敏用量会同步到你指定的私人服务。分享截图前可使用演示模式，导出文件可能包含目录、项目名和会话标题，请先检查。价格表、额度同步和版本检查的联网范围见[隐私说明](PRIVACY.md)。

HarnessPulse 为独立桌面工具。此仓库用于发行安装包、展示功能和收集反馈。[使用许可](LICENSE) · [第三方组件声明](THIRD_PARTY_NOTICES.md)
