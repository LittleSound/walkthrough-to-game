# Walkthrough to Game

🌐 [**English**](README.md)　·　**简体中文**

**如果只知道怎么通关，你能做出一款游戏吗？**

给 Agent 一个游戏名，或者一份文字攻略。你会得到一款能在浏览器里直接玩的原创游戏，还能用同一份攻略通关。

负责开发的 Agent 只能看到匿名攻略和你的创作要求。它要从零创造一个世界，再亲自照着攻略玩一遍，看看能不能走到终点。

<p align="center">
  <a href=".github/images/bomb-me-up-rescue.jpg"><img src=".github/images/bomb-me-up-rescue.jpg" width="49%" alt="小猫伸爪去救粉色小鸟。小鸟被困在一颗缠满荆棘的心形宝石里。"></a>
  <a href=".github/images/bomb-me-up-portal.jpg"><img src=".github/images/bomb-me-up-portal.jpg" width="49%" alt="紫色洞穴里，小猫借爆炸的推力飞向发着蓝光的传送门。"></a>
</p>

*这个 Skill 源于一次游戏创作实验《Bomb Me Up》。攻略告诉你如何用两颗炸弹抵达传送门。游戏给了你一个值得去救的朋友。*

## 安装

在项目目录下运行以下命令，需要 [Node.js 22.20 或更高版本](https://github.com/vercel-labs/skills#quick-start)。想在所有项目中使用，可以加上 `-g`。

```sh
npx skills add LittleSound/walkthrough-to-game
```

<details>
<summary>同时安装到 Codex 和 Claude Code，或在没有 Node.js 时手动安装</summary>

以下命令会为两个工具全局安装这个 Skill，自动确认所有选项。

```sh
npx skills add LittleSound/walkthrough-to-game -g -a codex claude-code -y
```

手动安装时，下载 [SKILL.md](https://raw.githubusercontent.com/LittleSound/walkthrough-to-game/main/SKILL.md)，保存到对应路径。

| 工具 | 个人安装路径 |
| --- | --- |
| [Codex](https://developers.openai.com/codex/skills/) | `~/.agents/skills/walkthrough-to-game/SKILL.md` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `~/.claude/skills/walkthrough-to-game/SKILL.md` |

</details>

你的编程 Agent 需要能构建和运行游戏，并能创建**两个相互隔离的会话**，各自拥有独立的上下文和工作目录。

## 先试试只有一个房间的游戏

新开一个会话，粘贴下面这段话。也可以在 Codex 中用 `$walkthrough-to-game`，或在 Claude Code 中用 `/walkthrough-to-game` 直接调用。

```text
用 walkthrough-to-game 做一款只有一个房间的浏览器游戏。
场景设在午夜的钟表匠工坊。

完整攻略只有三步。

1. 站在左边的压力板上，原地不动，录制五秒。
2. 播放刚才的录像。你的分身会留在左边，帮你踩住压力板。
3. 在回放结束前，走上右边的压力板。
   两块板同时被踩住，门就会打开并保持开启。走出去就通关了。
```

再试一次，只把场景换成**皮影戏台**。在钟表匠的工坊里，替你踩住压力板的可能是个发条人偶。到了戏台上，可能是从你脚下溜走的影子。同样的三步，应该能让你走出这两个房间。

**试试跳过录像。** 如果一个人先后踩过两块压力板就能开门，那还要分身做什么？

## 从游戏名或攻略文件开始

**只有游戏名？** 攻略 Agent 需要联网查阅公开资料。

```text
用 walkthrough-to-game 做一款适合在手机上玩的游戏。
参考汉诺塔的玩法，让玩家在几颗恒星之间搬运三颗行星。
```

**已经有攻略了？** 附上文件，告诉 Agent 你想创造一个怎样的世界。

```text
用 walkthrough-to-game 根据附件里的攻略做一款游戏，保留两个结局。
把场景设在一座被水淹没的灯塔里，用无言叙事讲完整个故事。
```

## 净室里发生了什么？

主控 Agent 会和你确认攻略范围、创作方向、语言和平台。攻略 Agent 和开发 Agent 在各自独立的会话里工作。开发 Agent 只收到两份文件，开发全程都不能修改。

| 文件 | 内容 |
| --- | --- |
| `game-process.txt` | 游戏规则、操作、时机、选择及其后果。 |
| `initial-requirements.txt` | 你的创作要求、目标平台和交付标准。 |

原作名称、对白、素材和精确地图都不会传给开发 Agent。主控会向你汇报进展，分享实机画面和试玩链接。默认在浏览器中游玩，你也可以指定其他平台。

[阅读 Skill 原文](SKILL.md) · [CC BY 4.0](LICENSE)（不含游戏截图） · [LittleSound](https://github.com/LittleSound)
