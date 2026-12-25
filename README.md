# Walkthrough to Game

🌐 **English**　·　[**简体中文**](README.zh-CN.md)

**Could you build a game knowing only how to beat it?**

Give your coding agent a game title or a text walkthrough. Get an original browser game you can beat with the same instructions.

The agent building the game sees only an anonymized guide and your creative brief. It has to invent the world, then play through it to check that the guide works.

<p align="center">
  <a href=".github/images/bomb-me-up-rescue.jpg"><img src=".github/images/bomb-me-up-rescue.jpg" width="49%" alt="A kitten reaches for a pink bird trapped inside a winged heart tangled in thorns."></a>
  <a href=".github/images/bomb-me-up-portal.jpg"><img src=".github/images/bomb-me-up-portal.jpg" width="49%" alt="The kitten rides a blast toward a glowing blue portal in a purple cavern."></a>
</p>

*From **Bomb Me Up**, the experiment behind this skill. The guide told you how to reach the portal with two bombs. The game gave you a friend to rescue.*

## Install

Run this in your project folder with [Node.js 22.20 or later](https://github.com/vercel-labs/skills#quick-start). Add `-g` to install across projects.

```sh
npx skills add LittleSound/walkthrough-to-game
```

<details>
<summary>Install for both Codex and Claude Code, or install without Node.js</summary>

This installs the skill globally for both tools without further prompts.

```sh
npx skills add LittleSound/walkthrough-to-game -g -a codex claude-code -y
```

For a manual install, save [SKILL.md](https://raw.githubusercontent.com/LittleSound/walkthrough-to-game/main/SKILL.md) at the path for your tool.

| Tool | Personal install path |
| --- | --- |
| [Codex](https://developers.openai.com/codex/skills/) | `~/.agents/skills/walkthrough-to-game/SKILL.md` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `~/.claude/skills/walkthrough-to-game/SKILL.md` |

</details>

Use a coding agent that can build and run games and start **two isolated sessions** with separate contexts and working directories.

## Start with a game title

In Codex, the entire prompt fits on one line.

```text
$walkthrough-to-game Super Metroid
```

In Claude Code, use `/walkthrough-to-game Super Metroid`.

The guide writer needs web access to research the game.

**Already have a walkthrough?** Attach it in place of the title.

## Inside the clean room

Your main agent asks about scope, creative direction, language, and platform. It keeps the guide writer and developer in separate sessions. The developer gets two files that stay unchanged throughout the build.

| File | Contents |
| --- | --- |
| `game-process.txt` | Rules, moves, timing, choices, and consequences. |
| `initial-requirements.txt` | Your creative brief, target platform, and delivery requirements. |

The original title, dialogue, assets, and exact maps stay out of the developer's session. You get progress updates, in-game images, and a playable link. The browser is the default target unless you choose another platform.

[Read the skill in Simplified Chinese](SKILL.md) · [CC BY 4.0](LICENSE) (excludes game screenshots) · [LittleSound](https://github.com/LittleSound)
