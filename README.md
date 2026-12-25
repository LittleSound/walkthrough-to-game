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

## Try a one-room game

Paste this into a new chat. To invoke the skill explicitly, use `$walkthrough-to-game` in Codex or `/walkthrough-to-game` in Claude Code.

```text
Use walkthrough-to-game to build a one-room browser game.
Set it in a clockmaker's workshop at midnight.

Here's the entire walkthrough.

1. Stand on the left pressure plate and record yourself for five seconds.
2. Play back the recording. Your echo holds the left plate.
3. Step on the right plate before the recording ends.
   When both plates are held, the door latches open. Walk through.
```

Now change just the setting to **a shadow theater**. In the workshop, a clockwork double might take your place. On stage, your shadow might peel away from your feet. The same three steps should get you out of both rooms.

**Try skipping the recording.** If you can open the door by stepping on each plate in turn, what did you need the echo for?

## Start with a title or a file

**Just a title?** The guide writer needs web access to research it.

```text
Use walkthrough-to-game with the Tower of Hanoi as a reference.
Make a game about moving three planets between stars. Design it for my phone.
```

**Already have a walkthrough?** Attach it and describe the world you want.

```text
Use walkthrough-to-game with the attached guide. Keep both endings.
Set the game in a flooded lighthouse and tell the story without dialogue.
```

## Inside the clean room

Your main agent asks about scope, creative direction, language, and platform. It keeps the guide writer and developer in separate sessions. The developer gets two files that stay unchanged throughout the build.

| File | Contents |
| --- | --- |
| `game-process.txt` | Rules, moves, timing, choices, and consequences. |
| `initial-requirements.txt` | Your creative brief, target platform, and delivery requirements. |

The original title, dialogue, assets, and exact maps stay out of the developer's session. You get progress updates, in-game images, and a playable link. The browser is the default target unless you choose another platform.

[Read the skill in Simplified Chinese](SKILL.md) · [CC BY 4.0](LICENSE) (excludes game screenshots) · [LittleSound](https://github.com/LittleSound)
