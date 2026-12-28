# Bespoke Prompt Engineer

Turn a messy conversation into one prompt you can paste into a fresh chat with Codex or Claude. Keep your opinions, the references that matter and the last thing you changed your mind about.

## Try it

**You write**

> i actually like our orders table. what drives me mad is i'm on page 4 of paid orders, open one, hit back and i'm at the top of page 1. fix it
>
> actually, just find out why for now. keep it short

**You get a prompt like this**

```text
I actually like our orders table. What drives me mad is losing my place every time I open an order.

Filter by Paid, go to page 4, open an order and hit Back. I end up at the top of page 1. Find out why and show me where we lose that state. Leave the code alone for now.
```

The skill writes the prompt and stops there. You decide when to give it to the next agent.

## Install

Run the command for your agent from the project where you want to use the skill.

**Codex**

```sh
npx skills add pascalraczek/bespoke-prompt-engineer -p -a codex
```

Start your message with `$bespoke-prompt-engineer`.

**Claude Code**

```sh
npx skills add pascalraczek/bespoke-prompt-engineer -p -a claude-code
```

Start your message with `/bespoke-prompt-engineer`.

**Manual install** · Copy the entire [bespoke-prompt-engineer](skills/bespoke-prompt-engineer) folder into `.agents/skills/` for Codex or `.claude/skills/` for Claude Code. To use it across projects, put the same folder under `~/.agents/skills/` or `~/.claude/skills/` respectively.

**Claude on the web** · Zip the [skill folder](skills/bespoke-prompt-engineer) with `bespoke-prompt-engineer/SKILL.md` inside the ZIP. [Upload it as a custom skill](https://support.claude.com/en/articles/12512198-how-to-create-custom-skills). From a clone of this repository, you can build that ZIP with Git.

```sh
git archive --format=zip -o bespoke-prompt-engineer.zip HEAD:skills bespoke-prompt-engineer
```

## Getting the wording right

- **“Keep it closer to my original.”** Paste your draft. The skill keeps your opening, emphasis and level of detail.
- **“Use these references.”** Point out what caught your eye. If the agent can't open a link, paste the part that matters or attach a screenshot.
- **“Actually, just the mockup.”** Change the scope mid-conversation. You get one updated prompt that stands on its own.

Read the [skill instructions](skills/bespoke-prompt-engineer/SKILL.md) or see [worked examples](skills/bespoke-prompt-engineer/references/examples.md) for a homepage, a batch editor and a short code review.

[Codex skills](https://developers.openai.com/codex/skills/) · [Claude Code skills](https://code.claude.com/docs/en/skills) · [Skills CLI](https://skills.sh/docs/cli)
