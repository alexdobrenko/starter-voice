# voice (starter)

A self-updating Claude Code skill that learns your writing voice — first from a short interview, then from how you edit what it writes.

Built for [Code for Creatives](https://codeforcreatives.com). Open source.

## What this is

Most "write in my voice" skills are generic. This one doesn't pretend. The starter asks you for three things you've actually written, what's "you" about them, what you never want to see, and when you'd reach for it. Then it rewrites its own SKILL.md into a real voice skill, traceable line-by-line to your samples.

It also keeps learning. When you edit something it wrote for you, it notices the pattern. If the same kind of edit shows up twice, it updates itself to stop making that mistake.

## Install

1. Create a folder at `~/.claude/skills/voice/`
2. Save `SKILL.md` from this repo into that folder
3. Start a new Claude Code chat in any directory and type `/voice`
4. Answer the five interview questions
5. The starter rewrites itself. Done.

Or paste this into Claude Code and it'll install the file for you:

```
Create a folder at ~/.claude/skills/voice/ and save the SKILL.md from https://github.com/alexdobrenko/starter-voice into that folder. Then tell me to start a new Claude Code chat and type /voice to run the interview.
```

## How it self-updates

After you use the skill and edit the output, the self-update block watches for edit patterns. When you've made the same kind of change twice (you keep shortening the sentences, you keep cutting a specific word), it offers to update its own "How I sound" or "Banned" sections. Shows you the diff, asks for confirmation, then rewrites itself.

You can set the frequency during the interview — every edit, only when you tell it to, or never.

## License

MIT. Fork it, break it, make it yours.
