![HarnessPulse](assets/banner.png)

# HarnessPulse

A Windows 11 x64 desktop dashboard for Codex and Antigravity. Free to use, with a Chinese interface. [Download the latest installer](https://github.com/Pcilxv/HarnessPulse/releases/latest) · [中文](README.md)

<p align="center"><img src="assets/demo.gif" width="360" alt="Live throughput, weekly allowance and activity heatmap using sample data"></p>

- **Keep working.** Glance at the taskbar or a floating capsule for token throughput. Drag the capsule anywhere. It snaps only when released near a screen edge and remembers its position after restart. Open the panel to see which agents are generating or using tools.
- **Follow a Codex allowance cycle.** Compare token counts and estimated API costs for the current cycle with full-day totals for Codex or both apps. The summary and daily percentages always refer to the selected Codex cycle. Account usage may span devices, while token counts and cost estimates cover local records only.
- **Investigate a spike.** Compare hourly or daily totals, throughput, cache hits, models and reasoning effort. Drill down by project and conversation. Linked child agents roll up into their parent conversation.

![Usage history with example metrics](assets/history.png)

## Getting started

Download the `_x64-setup.exe` asset and accept the Windows administrator prompt to install the desktop app and its local process traffic service. Open HarnessPulse after using Codex or Antigravity on this PC. The first local import can take time. Antigravity hooks are optional.

The `~` marker indicates a live estimate. API-equivalent costs use model rates. Check the provider for actual charges. A `≥` prefix indicates missing prices.

Install 0.6.0 manually if you have an older build. For subsequent versions go to **偏好设置 → 关于与更新 → 检查更新**. You can turn off automatic checks. Downloads require confirmation and the app verifies the signed package and its version before launching setup.

Usage records stay on this PC. Price sync and update checks contact GitHub. Quota refresh uses the local Codex client. CSV exports can reveal local paths and conversation titles. Review them before sharing.

[Privacy](PRIVACY.md) · [License](LICENSE) · [Third-party notices](THIRD_PARTY_NOTICES.md) · [Report an issue](https://github.com/Pcilxv/HarnessPulse/issues)
