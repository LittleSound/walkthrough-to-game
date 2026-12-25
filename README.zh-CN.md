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

这次实验的原作是 **[《Öoo》](https://store.steampowered.com/app/2721890/)**，由 NamaTakahashi、tiny cactus studio 和 Tsuyomi 开发。《Bomb Me Up》的炸弹机制、通关路线和解谜思路都来自《Öoo》。开发 Agent 只通过一份匿名文字攻略了解这些设计。

我非常喜欢《Öoo》，真心推荐大家[去 Steam 玩玩原作](https://store.steampowered.com/app/2721890/)。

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

自动模式需要能构建和运行游戏、创建两个独立会话的 Agent。你也可以[手动分两步运行](#手动分两步运行)，自己交接文件。

## 更新

如果安装在项目中，请在项目目录下运行以下命令。

```sh
npx skills update walkthrough-to-game -p
```

如果是全局安装，在任意目录下运行以下命令。

```sh
npx skills update walkthrough-to-game -g
```

如果是手动安装，下载最新版 [SKILL.md](https://raw.githubusercontent.com/LittleSound/walkthrough-to-game/main/SKILL.md)，覆盖原文件即可。

## 给个游戏名就能开始

任选一条粘贴到 Codex，也可以换成你喜欢的游戏名。在 Claude Code 里，把开头的 `$` 换成 `/`。

**探索与折返** · 学会新能力，回到原先走不通的地方，找到新的出路。

```text
$walkthrough-to-game 超级银河战士
```

**大小变换** · 身体缩小后，墙上的一道裂缝也能变成通道。

```text
$walkthrough-to-game 塞尔达传说：缩小帽
```

**角色协作** · 在三个角色之间切换，组合各自的能力，让所有人都抵达出口。

```text
$walkthrough-to-game 失落的维京人
```

只给游戏名时，攻略 Agent 需要联网查阅公开资料。

**已经有攻略了？** 将攻略文件直接提供给攻略 Agent 即可，无需提供游戏名。

## 手动分两步运行

准备两个独立的项目目录，分别安装下面的 Skill。每一步都开一个全新会话，手动模式无需安装主控 Skill。

**1. 写攻略。** 在第一个目录安装 [write-walkthrough](skills/write-walkthrough/SKILL.md)，然后给出游戏名或已有攻略。

```sh
npx skills add LittleSound/walkthrough-to-game --skill write-walkthrough
```

```text
$write-walkthrough 超级银河战士
```

**2. 做游戏。** 只把生成的 `game-process.txt` 复制到第二个目录。在那里安装 [build-game](skills/build-game/SKILL.md)，再开新会话。不要带入游戏名、聊天记录或原始资料。

```sh
npx skills add LittleSound/walkthrough-to-game --skill build-game
```

```text
$build-game
```

两个 Skill 都禁止访问另外两个 Skill 及相关文件，也禁止阅读三者的 README。禁令会列出名称。若需强制隔离，请分别限制文件、会话和记忆访问权限。提示词无法保证 Agent 猜不到任务之间的关系。

## 净室里发生了什么？

主控 Agent 会和你确认攻略范围、创作方向、语言和平台，再为攻略 Agent 和开发 Agent 创建独立会话。主控只将 `game-process.txt` 原样移交到开发目录，不能查看或修改文件内容。

| 文件 | 内容 |
| --- | --- |
| `game-process.txt` | 游戏规则、操作、时机、选择及其后果。 |
| `initial-requirements.txt` | 开发 Agent 在开工前原样保存的首条任务消息。 |

原作名称、对白、素材和精确地图都不会传给开发 Agent。主控只转报完成状态，开发 Agent 直接向你提供试玩链接和实机画面。默认在浏览器中游玩，你也可以指定其他平台。

[阅读 Skill 原文](SKILL.md) · [CC BY 4.0](LICENSE)（不含游戏截图） · [LittleSound](https://github.com/LittleSound)
