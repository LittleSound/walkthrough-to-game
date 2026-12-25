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

I based this experiment on **[Öoo](https://store.steampowered.com/app/2721890/)**, a puzzle game by NamaTakahashi, tiny cactus studio, and Tsuyomi. **Bomb Me Up** draws its bomb mechanics, progression, and puzzle solutions from Öoo. The developer agent learned all three from an anonymized walkthrough.

I loved Öoo and highly recommend [playing the original on Steam](https://store.steampowered.com/app/2721890/).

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

Automatic mode needs an agent that can build and run games and start two isolated sessions. You can also [run the two steps manually](#run-the-two-steps-manually) and transfer the file yourself.

## Update

For a project install, run this from the project directory.

```sh
npx skills update walkthrough-to-game -p
```

For a global install, run this from any directory.

```sh
npx skills update walkthrough-to-game -g
```

If you installed manually, replace your existing file with the latest [SKILL.md](https://raw.githubusercontent.com/LittleSound/walkthrough-to-game/main/SKILL.md).

## Start with a game title

Copy one of these prompts into Codex, or substitute a game of your own. In Claude Code, replace the leading `$` with `/`.

**Exploration** · Return with a new ability and find a way past an old obstacle.

```text
$walkthrough-to-game Super Metroid
```

**Scale puzzles** · Shrink down and a crack in the wall becomes a passage.

```text
$walkthrough-to-game The Legend of Zelda: The Minish Cap
```

**Teamwork** · Switch between three characters and combine their abilities to get everyone to the exit.

```text
$walkthrough-to-game The Lost Vikings
```

The guide writer needs web access to research the game.

**Already have a walkthrough?** Give it directly to the guide writer in place of the title.

## Run the two steps manually

Use two separate project folders and start a fresh session for each step. You can skip installing the coordinator.

**1. Write the walkthrough.** Install [write-walkthrough](skills/write-walkthrough/SKILL.md) in the first folder, then supply a game title or an existing guide.

```sh
npx skills add LittleSound/walkthrough-to-game --skill write-walkthrough
```

```text
$write-walkthrough Super Metroid
```

**2. Build the game.** Copy only the resulting `game-process.txt` into the second folder. Install [build-game](skills/build-game/SKILL.md) there and open a new session. Leave the title, chat history, and source material behind.

```sh
npx skills add LittleSound/walkthrough-to-game --skill build-game
```

```text
$build-game
```

Each skill names the other two and forbids accessing them, their files, or any of the three READMEs. For enforced isolation, restrict file, session, and memory access separately. An agent may still infer how the tasks relate.

## Inside the clean room

Your main agent confirms the scope, creative direction, language, and platform, then starts the guide writer and developer in separate sessions. It transfers only `game-process.txt` to the developer’s workspace without reading or editing it.

| File | Contents |
| --- | --- |
| `game-process.txt` | Rules, moves, timing, choices, and consequences. |
| `initial-requirements.txt` | The first task message, saved verbatim by the developer before work begins. |

The original title, dialogue, assets, and exact maps stay out of the developer's session. The main agent only reports completion status. The developer shares the playable link and in-game images directly with you. The browser is the default target unless you choose another platform.

[Read the skill in Simplified Chinese](SKILL.md) · [CC BY 4.0](LICENSE) (excludes game screenshots) · [LittleSound](https://github.com/LittleSound)
