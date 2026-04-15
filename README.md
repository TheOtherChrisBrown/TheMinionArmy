# The Minion Army 🍌

A collection of free, ready-to-use Claude Code agents built by [Christi Brown](https://adaptoit.com) — CIO, MSP operator, and firm believer that AI should work *for* you, not the other way around.

These are the generic, shareable versions of the agents I use in my own day-to-day work. Each one has a name, a personality, and a job. You drop them into your Claude Code setup, customize them for your voice and your stack, and let them handle the first draft every time.

---

## What Is a Claude Code Agent?

Claude Code agents (also called subagents) are persistent instruction files that tell Claude who it is and how it should behave for a specific job. Instead of re-explaining your preferences every single time, you define them once in a `.md` file and invoke the agent by name.

Think of them as specialized coworkers. They know their lane. They know your tone. They get to work without a lot of hand-holding.

---

## How to Use These

1. Download the `.md` file for the agent you want.
2. Place it in your Claude Code agents folder. On most systems that is `~/.claude/agents/`.
3. Open the file and customize the placeholder sections for your name, your company, your tone, and any tools or platforms you use.
4. Invoke the agent in Claude Code by typing `@agentname` followed by your request.

That's it.

---

## Available Agents

| Agent | File | What She Does |
|---|---|---|
| A.G.N.E.S. | `agnes.md` | Writes warm, human client-facing emails that talk *to* people, not *at* them |

More agents added regularly. Follow along at [adaptoit.com](https://adaptoit.com).

---

## Customization Tips

These files are starting points, not finished products. The more you put into them, the more you get out.

A few things worth customizing in every agent:

- Your name and company name
- Your tone preferences (formal, casual, somewhere in between)
- Any recurring phrases or sign-off styles you use
- Tools, platforms, or product names specific to your environment
- Examples of writing you want the agent to emulate

The agents in this repo have been scrubbed of any client-specific information, internal system references, and proprietary configurations. They are intentionally generic so they work out of the box for anyone.

---

## About This Project

I built my first agent because I was tired of writing the same kind of client email over and over. One file, one hour of setup, and Agnes has been handling first drafts ever since.

The full minion army runs to 49 agents across writing, automation, security, development, and more. The ones in this repo are the ones anyone can pick up and use without needing my exact setup. I'll keep releasing them as I build clean generic versions.

If you want the full story on how this works and why I built it, head over to [adaptoit.com](https://adaptoit.com).

---

## License

MIT. Take it, use it, make it yours.
