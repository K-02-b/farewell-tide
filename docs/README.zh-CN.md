[![再见潮汐 · Farewell, Tide — 乔西站在花丛中，望向海湾对岸的灯塔](images/farewell-tide.webp)](https://k-02-b.itch.io/farewell-tide)

<p align="center">
  <strong><a href="https://k-02-b.itch.io/farewell-tide#download">下载游戏</a></strong>
  ·
  <a href="https://itch.io/jam/game-off-2026/rate/5443570">Game Off 2026</a>
  ·
  <a href="../README.md">English</a>
</p>

> “乔西，你还记得这些花？”——华娜

窗边的花、桌上的饭菜、壁炉上的合照，都让乔西想起同一句残缺的话。

**《再见潮汐》** 是为 GitHub Game Off 2026 创作的 2D 叙事平台解谜游戏。你既是乔西，也是系统管理员。切换身份，穿过 **6 幕剧情** 和 **10 道试炼**，找回乔西与华娜的约定。故事有 **两种结局**。

**Windows x64 · 简体中文**　从 [itch.io](https://k-02-b.itch.io/farewell-tide#download) 下载并完整解压，运行 `再见潮汐.exe`。

## 按下 Shift，切换身份

在试炼中，先让乔西拾起一颗黄球。按 <kbd>Shift</kbd> 切换到管理员视角，时间随之放慢。用鼠标从左侧拖出一块平台，再按 <kbd>Shift</kbd> 切回乔西，跳上你刚铺好的路。

![三种平台示意图。红台用于落脚，绿台可以高跳，紫台可以冲刺。](images/platforms.svg)

<p align="center">
  <strong>红台</strong>落脚 · <strong>绿台</strong>高跳 <kbd>空格</kbd> · <strong>紫台</strong>冲刺 <kbd>V</kbd>
</p>

每放置一块平台消耗一颗黄球。对准同色标记，平台会自动延长。你也可以另选落点，走自己的路线。

<details>
<summary><strong>操作速查</strong></summary>

| 操作 | 按键 |
| --- | --- |
| 左右移动 | <kbd>A</kbd> / <kbd>D</kbd> 或 <kbd>←</kbd> / <kbd>→</kbd> |
| 跳跃 | <kbd>空格</kbd>、<kbd>W</kbd> 或 <kbd>↑</kbd>，在绿台上跳得更高 |
| 快速下落 | 在玩家视角按住 <kbd>S</kbd> 或 <kbd>↓</kbd> |
| 冲刺 | 站在紫台上按 <kbd>V</kbd> |
| 交互 | 靠近物品、人物或备份终端后按 <kbd>E</kbd> 或 <kbd>Enter</kbd> |
| 推进对话 | 按 <kbd>空格</kbd> 继续，长按两秒快进 |
| 放置平台 | <kbd>Shift</kbd> 切换视角，鼠标左键拖放，右键取消 |
| 查看日志 | 拾取日志后按 <kbd>Tab</kbd> 打开，<kbd>空格</kbd> 翻页，<kbd>Esc</kbd> 关闭 |
| 重试 | <kbd>R</kbd> 从当前试炼的起点重新开始 |
| 暂停 | <kbd>Esc</kbd> 打开菜单，可选关、调整设置或退出 |

</details>

<details>
<summary><strong>路线提示、存档与重玩</strong></summary>

- **路线提示**　在同一关失败三次后，按 <kbd>H</kbd> 查看参考路线。已解锁的提示图也可以在暂停菜单的「关卡选择」中回看。
- **复活位置**　走到安全的固定砖台中央即可更新。跌落或碰到尖刺后，乔西会回到最近记录的落点。
- **平台与能量**　拾取黄球后，在固定砖面上站稳，系统就会保存拾球那一刻的平台、黄球和能量状态。复活时恢复最近一次确认的记录。
- **继续与重玩**　从标题画面进入会接续上一次的剧情场景或试炼存档。按 <kbd>Esc</kbd> 选择已解锁的幕或试炼，则会从该段开头重玩。

<details>
<summary>第 4 关的跳跃提示</summary>

从第一个绿台直接跳过前方带刺的砖台。在 2026 年 11 月 26 日的 Game Off 版本中，旧路线上的第三块平台可以跳过。

</details>
</details>

## Unity 源码

仓库包含 C# 脚本、场景、地图数据、配置、日志文本和 Noto Sans CJK SC 字体。原画、动画帧、图块、音乐及音效需另行取得。Windows 版已包含游玩所需的全部资源。

1. 按[资源清单](../ASSETS_REQUIRED.md)将团队授权的素材及原始 `.meta` 文件放回对应目录。
2. 用 **Unity 2022.3.62f3c1** 打开仓库根目录，载入标题场景 [`00_Title.unity`](../Assets/Scenes/Tide/00_Title.unity) 并运行。

[视角切换](../Assets/Tide/Scripts/TideShiftView.cs) · [试炼](../Assets/Tide/Scripts/TideTrial.cs) · [剧情进度](../Assets/Tide/Scripts/TideCampaignProgress.cs) · [场景顺序](../ProjectSettings/EditorBuildSettings.asset)

## 制作团队

<table>
  <tr><th scope="row" width="112">游戏策划</th><td width="192">石晨皓</td></tr>
  <tr><th scope="row">美术设计</th><td>华梦冉、薛卉宇</td></tr>
  <tr><th scope="row">动画制作</th><td>齐雅璇</td></tr>
  <tr><th scope="row">程序开发</th><td><a href="https://github.com/K-02-b">K-02-b</a></td></tr>
</table>

AI 工具辅助了代码实现与调试、美术迭代和测试。本页的封面插画由 AI 生成，平台示意图用于说明玩法。两者均非游戏截图。

各创作者保留各自作品的权利。[Noto 字体许可（SIL OFL）](../Assets/Tide/LICENSE-NotoSansSC-OFL.txt)和 [Kenney UI 素材许可（CC0）](../Assets/Tide/License-Kenney.txt)仅适用于各自的资源。
