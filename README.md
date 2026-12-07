# FF14 时间轴与热键栏高亮

基于 [Souma-Sumire/ff14-overlay-vue](https://github.com/Souma-Sumire/ff14-overlay-vue) 修改。

## 发布到 GitHub Pages

1. 将解压后的全部文件提交到 GitHub 仓库 `main` 分支根目录。请一起提交 `.nojekyll`、`index.html` 和 `assets` 文件夹。这个包已编译，可直接托管。
2. 在仓库的 **Settings → Pages** 中将 **Source** 设为 **Deploy from a branch**，选择 **main** 和 **/ (root)**，然后保存。
3. 在 Pages 设置页复制发布地址。下文以 `https://avrach.github.io/ff14-timeline-hotbar/` 代指该地址。

## 接入 ACT

| 用途 | 地址 |
| --- | --- |
| 时间轴悬浮窗 | `https://avrach.github.io/ff14-timeline-hotbar/#/timeline` |
| 热键栏高亮悬浮窗 | `https://avrach.github.io/ff14-timeline-hotbar/#/timelineHotbar` |
| 浏览器中的时间轴编辑页 | `https://avrach.github.io/ff14-timeline-hotbar/#/timelineSettings?OVERLAY_WS=ws://127.0.0.1:10501/ws` |

在 ACT OverlayPlugin 中分别添加时间轴和热键栏高亮，使用同一部署地址。两个悬浮窗在 ACT 内通过 OverlayPlugin 广播通信。浏览器编辑页通过本机 OverlayPlugin WSServer 同步，使用你原来的 `10501` 端口即可。也可以从 ACT 时间轴窗内打开设置。

更换网址前，在旧设置页导出时间轴数据。切换后导入时间轴，并在新高亮窗中重新标定技能位置。标定完成后锁定高亮窗，并开启鼠标穿透。

金色边框只显示下一项待按下的战技或魔法。紫色边框显示能力技。右下角倒计时按技能的计划按下时间计算，包括时间轴上的咏唱时间设置。

## 同一技能的多个宏

用 `<技能名@宏标签>~` 为游戏里的两个宏格分别标定。图标和边框颜色沿用基础技能，完整名称用于标定和快捷键绑定。

```text
00:15.000 "<以太契约@MT>~" tts "契约给主T"
00:45.000 "<以太契约@ST>~" tts "契约给副T"
```

在高亮窗的「选技能」中分别选择 `以太契约@MT` 和 `以太契约@ST`，标定对应宏格。带标签的技能沿用基础技能的 `casttime`，也可以通过完整名称单独设定。

要使用自动释放技能，请使用 Windows 本地版及其 `start-timeline.cmd` 启动器。
