# 快捷键与链接

## 全局快捷键

这些快捷键在所有 app 里都有效。在 **设置 > 通用 > 键盘快捷键** 里改：点按快捷键后按下新的组合键。请选其他 app 没用到的组合；如果某个组合已经被别的 app 占用，LingTing 会告诉你。

| 动作 | 默认 |
|---|---|
| 开始或停止录音 | ⌥⌘R |
| 打开菜单栏面板 | ⌥⌘L |
| 显示或隐藏悬浮条 | ⌥⌘F |
| 麦克风静音或取消静音 | 无 |
| 标记当前时刻 | 无 |
| 暂停或继续录音 | 无 |

在录音页面上，**空格** 播放或暂停。

## lingting:// 链接

打开下面这些链接就能控制 LingTing，比如在“快捷指令”、脚本（`open lingting://start`）或日历提醒里用：

| 链接 | 作用 |
|---|---|
| `lingting://start` | 开始录音 |
| `lingting://stop` | 停止录音 |
| `lingting://toggle` | 开始录音；正在录时则停止 |
| `lingting://pause` | 暂停录音 |
| `lingting://resume` | 继续暂停中的录音 |
| `lingting://toggle-pause` | 暂停或继续 |
| `lingting://mute` | 麦克风静音或取消静音 |
| `lingting://mark` | 标记当前时刻 |
| `lingting://float` | 显示或隐藏悬浮条 |
| `lingting://open` | 打开主窗口 |

这些链接只控制录音和打开窗口，没有一个会读取、修改或删除录音。macOS 不会告诉 LingTing 是谁打开了链接：任何 app 或网页都可以试着打开它，LingTing 分不出这和你自己打开的有什么不同。
