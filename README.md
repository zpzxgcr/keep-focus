<img src="./icon.png" width="64" height="64" alt="Keep Focus">

# Keep Focus · Mac 阅读尺与逐行高亮工具

**Keep Focus 是一款 macOS 专注阅读工具。** 读长文时，把鼠标移到正在读的那一行，周围内容会变暗。想保留上下文，可以换成一条贴着文字走的阅读尺。看表格或对照多个文档时，也可以只让当前窗口保持明亮。

[下载 Mac 版 DMG](https://github.com/zpzxgcr/keep-focus/releases/latest/download/KeepFocus_macOS_arm64.dmg) · [在线体验四种模式](https://zpzxgcr.github.io/keep-focus/#demo) · [安装指南](https://zpzxgcr.github.io/keep-focus/#install) · [版本记录](https://github.com/zpzxgcr/keep-focus/releases)

适用于 **Apple 芯片的 Mac（M 系列），macOS 12 或更高版本**。基础阅读和收藏功能无需配置 AI。

## 四种阅读模式怎么选？

| 想做什么 | 模式 | 操作和效果 |
| --- | --- | --- |
| 精读一句话或跨行摘录 | 手动聚焦 | 拖选文字，按实际选区逐行高亮。可以反向拖选，也可以缩小范围。 |
| 读网页长文，避免串行 | 智能段落 | 鼠标移到文字上，无需点击。跟随当前可见文字行，可选精准高亮、横向高亮或下划线。 |
| 一边看上下文，一边跟读 | 阅读尺 | 随鼠标移动显示引导线或高亮条，长度贴合可识别的文字行。 |
| 排除桌面和其他窗口的干扰 | 窗口专注 | 压暗当前阅读窗口之外的区域。单击可识别的正文或表格，还能缩小聚焦范围。 |

在[官网演示](https://zpzxgcr.github.io/keep-focus/)里切换正文和代码，试试遮罩深度、颜色和阅读尺样式。网页只对示例内容生效，刷新后演示收藏会清除。安装桌面版后，就可以在其他应用里阅读并保存收藏。

## 在 Mac 上安装和使用

1. 下载并打开 [KeepFocus_macOS_arm64.dmg](https://github.com/zpzxgcr/keep-focus/releases/latest/download/KeepFocus_macOS_arm64.dmg)，将 Keep Focus 拖入「应用程序」。
2. 从「应用程序」双击 Keep Focus，打开控制面板。首次使用时，点击「打开系统设置」。
3. 在「辅助功能」里打开 Keep Focus 右侧的开关。找不到应用时，用「＋」从「应用程序」添加。授权完成后，面板里的提示会自动关闭。
4. 选择模式，回到文档开始阅读。点击 Dock 图标或菜单栏里的「设置」可以再次打开控制面板。

| 默认快捷键 | 功能 |
| --- | --- |
| ⌥ H | 开启或暂停专注 |
| ⌥ S | 快速收藏选中的文字 |
| Esc | 收起当前阅读遮罩 |

快捷键可以在「常规与快捷键」里修改。控制面板支持深色、浅色和跟随系统，每种阅读模式分别保存设置。

## 哪些网页、PDF 和桌面应用能识别？

可以从 Chrome 网页正文、macOS 文本编辑里的文档，或「预览」中能选中文字的 PDF 开始尝试。Keep Focus 通过 macOS 辅助功能获取文字位置。即使在同一个应用里，正文、聊天气泡、工具栏和输入框提供的信息也可能不同。

如果一段文字没有高亮，先检查授权和专注开关。扫描件、图片、部分聊天区域及自绘界面可能没有可用的文字坐标。从 0.1.5 起，Keep Focus 会尝试聚焦正文、列表或表格所在的区域，仍无法定位时再尝试聚焦当前窗口。你也可以在控制面板或菜单栏选择「框选区域」，拖出想看清的范围。框选只改变显示效果，不会用 OCR 识别图片中的文字。

## 收藏、翻译和隐私

- **收藏**保存在这台 Mac 上。可以搜索原文、复制摘录或导出 Markdown。
- **AI 理解、总结和翻译**需要自行配置兼容 OpenAI 接口的服务。使用时，相应文字会发送到你选择的服务。API Key 存放在 macOS 钥匙串中。
- **窗口截图**可在窗口专注模式下通过右键菜单复制到剪贴板，或保存到「图片/Keep Focus」。首次截图可能需要屏幕录制权限。仅使用阅读聚焦时无需开启截图权限。

## 如何更新 Keep Focus？

从菜单栏或「关于」选择「检查更新」。从 0.1.4 开始，打开控制面板时也会检查更新，持续运行期间每 6 小时再检查一次。

- 使用 **0.1.6 或更高版本**时，如有新版，「关于」旁会出现红点。打开「关于」，选择「点击更新」即可查看下载进度，下载期间可点「取消」。校验通过后，Keep Focus 会自动安装并重启。如 macOS 提示需要授权，请按系统提示操作。
- 使用 **0.1.5 或更早版本**时，请先手动[下载最新版 DMG](https://github.com/zpzxgcr/keep-focus/releases/latest/download/KeepFocus_macOS_arm64.dmg)，退出 Keep Focus，再把新版本拖入「应用程序」并确认替换。以后就能在应用内更新。

这个仓库用于发布产品介绍、官网和 Mac 安装包。如需安装，请在 [GitHub Releases](https://github.com/zpzxgcr/keep-focus/releases/latest) 的 **Assets** 下选择 DMG。GitHub 自动生成的 Source code 压缩包只包含公开网页和文档。

## Keep Focus for macOS

Keep Focus is a **reading ruler and line highlighter for Apple silicon Macs** running macOS 12 or later. Highlight a text selection, follow the current line under your pointer, guide your eyes with an underline, or dim everything outside the active window. Text tracking depends on the accessibility information exposed by each app. When text positions are unavailable, Keep Focus can focus a content area or window, or you can draw a region manually. It does not perform OCR.

Version 0.1.6 and later support in-app updates from **About**. If you’re on 0.1.5 or earlier, download and install the latest DMG once to enable in-app updates.

[Try the interactive demo](https://zpzxgcr.github.io/keep-focus/#demo) · [Download the latest DMG](https://github.com/zpzxgcr/keep-focus/releases/latest/download/KeepFocus_macOS_arm64.dmg)
