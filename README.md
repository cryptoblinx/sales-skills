# sales-skills

Thirteen [Claude Code](https://claude.com/claude-code) skills for sales conversations held in
text: cold DMs, email threads, LinkedIn, WhatsApp. Each skill is one short page that tells
Claude what to do at one moment of a deal, from the first message to a stranger to walking
away from a bad one.

They are written for small sellers in low-trust markets: one person or a small team, selling
a service to buyers who have been burned before. The core rule across all of them is to
prove things before asking for money, and never to win with a move you couldn't explain out
loud.

## The skills

Start with **deal-router**. It reads the last message in the thread and picks the skill that
fits, so you rarely need to call the others by name.

| Skill | Use it when |
|---|---|
| [deal-router](skills/deal-router/SKILL.md) | Any sales thread. Picks the right skill for the last message |
| [cold-outreach](skills/cold-outreach/SKILL.md) | Writing the first message to a stranger, and the follow-ups |
| [client-archetypes](skills/client-archetypes/SKILL.md) | They replied. Matching your tone to six buyer types |
| [discovery-power](skills/discovery-power/SKILL.md) | Finding out what they want or fear without interrogating them |
| [trust-from-zero](skills/trust-from-zero/SKILL.md) | A stranger has no reason to believe you |
| [objection-slayer](skills/objection-slayer/SKILL.md) | Pushback on price, trust, timing, rivals, or silence |
| [price-anchor](skills/price-anchor/SKILL.md) | Price comes up. Setting and holding the number |
| [risk-reversal](skills/risk-reversal/SKILL.md) | Closing a buyer who is afraid of paying for nothing |
| [reading-people](skills/reading-people/SKILL.md) | Reading intent from rhythm and timing, and spotting tricks |
| [frame-control](skills/frame-control/SKILL.md) | You feel needy, or they are testing you |
| [walk-away-power](skills/walk-away-power/SKILL.md) | Terms are impossible, the buyer turns rude, or the thread is dead |
| [dark-tactics-defense](skills/dark-tactics-defense/SKILL.md) | Manipulation aimed at you, and keeping your own moves honest |
| [operator-mindset](skills/operator-mindset/SKILL.md) | Before an important send, and after a rejection |

## Install

Copy the skills into your Claude Code skills folder.

macOS / Linux:

```sh
./bin/install.sh            # all skills, for every project (~/.claude/skills)
./bin/install.sh ./my-app   # only for one project (my-app/.claude/skills)
```

Windows (PowerShell):

```powershell
.\bin\install.ps1
.\bin\install.ps1 -Project .\my-app
```

Or copy the folders under `skills/` by hand. Restart Claude Code, then ask it something like
"they said it's too expensive, what do I answer?" with the thread pasted in.

## What these skills won't do

They don't write fake urgency, fake reviews or invented results, and they push back when
asked to. `dark-tactics-defense` lists the tricks so you can spot them, not so you can use
them. Laws on unsolicited messages (CAN-SPAM, GDPR, and others) still apply to whatever you
send.

## Background

The ideas behind several skills, such as labeling, mirroring, anchoring and loss framing,
are common ground in negotiation and persuasion writing. If you want the long version, Chris
Voss's *Never Split the Difference* and Robert Cialdini's *Influence* are good places to
start. The wording and the way the skills fit together are this project's own.

## License

[GNU Affero General Public License v3.0](LICENSE). Use them, change them and share them; if
you share a changed version, it stays under the same license.
