# INEEDBUG · AI Agent 与系统工程作品集

**从备份里找回对话、从分片里还原录像、从一次麦克风失声里找线索。** 这里收录了六个工程案例，每篇都说明遇到了什么问题、改动了什么，以及怎样判断结果是否可靠。

![三个工程案例示意图，分别是记忆恢复、录像归档和麦克风诊断。](docs/images/overview.svg)

[Agent 与长期记忆](projects/ai-agent-memory-platform/README.md) · [桌面应用](projects/maxgamestudio/README.md) · [存储与恢复](projects/cw701-video-safety/README.md)

## 按问题找项目

| 案例 | 要解决的问题 | 代码与版本 |
| --- | --- | --- |
| [**Agent 长期记忆**](projects/ai-agent-memory-platform/README.md) | 换机器后，怎样知道会话和记忆都恢复了？ | [源码](https://github.com/INEEDBUG/agent-memory-recovery-toolkit) · [v1.0.0](https://github.com/INEEDBUG/agent-memory-recovery-toolkit/releases/tag/v1.0.0) |
| [**MaxGameStudio**](projects/maxgamestudio/README.md) | 怎样避免把旧的 CS2 录像当成刚结束的比赛？ | [源码](https://github.com/INEEDBUG/MaxGameStudio) · [最新正式版](https://github.com/INEEDBUG/MaxGameStudio/releases/latest) |
| [**CW701 录像合并**](projects/cw701-video-safety/README.md) | 摄像头还在写入，怎样合并已经录完的片段？ | [源码](https://github.com/INEEDBUG/cw701-video-merge-public) · [v2.0.0](https://github.com/INEEDBUG/cw701-video-merge-public/releases/tag/v2.0.0) |
| [**HyperX Cloud II**](projects/hyperx-mic-monitor/README.md) | 游戏中麦克风突然没声音，先查哪一层？ | [源码](https://github.com/INEEDBUG/hyperx-cloud-ii-mic-monitor) · [v1.0.0](https://github.com/INEEDBUG/hyperx-cloud-ii-mic-monitor/releases/tag/v1.0.0) |
| [**旧版 Excel**](projects/legacy-xls-tool/README.md) | 怎样处理获授权的旧工作簿并保留原件？ | [源码](https://github.com/INEEDBUG/legacy-xls-worksheet-tool) · [v1.2.0](https://github.com/INEEDBUG/legacy-xls-worksheet-tool/releases/tag/v1.2.0) |
| [**Linux 与 NAS 运维**](projects/linux-fnos-infrastructure/README.md) | 怎样排查存储和 DNS 故障，减少对现有服务的影响？ | [源码](https://github.com/INEEDBUG/linux-fnos-ops-toolkit) · [v1.0.0](https://github.com/INEEDBUG/linux-fnos-ops-toolkit/releases/tag/v1.0.0) |

## 三个值得细看的结果

- **[记忆恢复](projects/ai-agent-memory-platform/README.md)**　从 15 份历史备份恢复并校验了 124 个会话、6,617 条消息和 163 条长期事实。案例还记录了哪些脚本、技能和定时任务需要一起恢复。
- **[录像合并](projects/cw701-video-safety/README.md)**　通过样本合并、哈希比对和重复运行，检查工具能否保留原片、跳过写入中的目录，并避免重复处理。
- **[麦克风诊断](projects/hyperx-mic-monitor/README.md)**　故障窗口里没有发现设备重新枚举或音频服务重启。案例解释了为什么仍然无法断定是固件故障。

## 如何阅读这些案例

每个案例分别记录已验证的结果、推测和遗留问题。涉及数据的操作优先保留原件和回退点，资源有限的设备优先采用轻量采样。验收会检查用户实际看到的结果。

公开版本省略凭据、网络地址与拓扑、设备身份、个人目录、原始对话、录像、未脱敏日志、第三方个人信息和私有产品源码。案例中的历史测量只描述当时的环境。

*Six engineering case studies covering AI agents, desktop tools and systems reliability. Product names belong to their respective owners. No affiliation or endorsement is implied.*
