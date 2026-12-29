# agent-asks

A Claude skill for the screens where software acts for a person: the card that asks for a yes, the receipt after it, what to say when it fails, and an ad that sits beside an assistant.

**For** designers, writers and developers building an agent, an assistant or a checkout. Not for a general UI polish pass.

**Install** (Claude Code):

```
/plugin marketplace add Takramer/agent-asks
/plugin install agent-asks@agent-asks
```

**Use** it in plain words:

> Write the card that asks before our agent sends a refund, and every way it can fail.

MIT licence. Other ways to install are [below](#install).

## Why it exists

An agent can pay, send, book and delete. People let it when the screen answers the question they have at that second. Before a yes: what exactly happens, and can I get out? After: is it done? When it fails: did I lose anything?

Most confirm screens say "Are you sure?" and answer none of those.

## What it covers

```mermaid
flowchart LR
  A["The card that asks"] -->|yes| B{"Did it go through?"}
  A -->|no| C["Say what still stands"]
  B -->|yes| D["Receipt"]
  B -->|no| E["Same card, new question,<br/>what did not happen"]
  B -->|nobody knows| F["Offer a check,<br/>never the same yes"]
  E --> A
```

1. **The card that asks.** Seven slots to fill: the question with who and how much, exactly what happens, what it draws on, when the offer ends, what would stop it, what can't be undone, and a no and a yes that say what they do.
2. **The receipt.** What happened, what to do next and when, and who can still cancel.
3. **When it goes wrong.** A failure is the same card again with a new question. Five to design for every act: the price moved, the payment was refused, it never went through, nobody knows, the other side never answered.
4. **An ad beside the agent.** Marked "Ad", useful before it's pressed, one real button, never in the agent's voice, and never touching a card that asks for a yes.
5. **Read it as a stranger.** Each line has to make sense alone, without the chat above it.

## An example

The question and buttons for a lunch order, before:

```
Confirm order?
Are you sure you want to continue?
[Cancel]  [Confirm]
```

After:

```
Pay Chipotle $136.00?
10 chicken burritos    $106.00
2 veggie burritos       $19.60
Tax                     $10.40
Your Visa. $14.00 under your $150 limit.
Answer by 8 pm tonight.

If the price changes, nothing is paid.
Only Chipotle can cancel it.
[Don't pay]  [Pay Chipotle $136.00]
```

And when the price moves after the yes:

```
Pay Chipotle $141.96?
Chicken went up 55¢. Nothing is paid yet.
[Don't pay]  [Pay Chipotle $141.96]
```

The companies and prices are examples. None of them made or approved this.

## More prompts

> Review this approval card. What would a person need to know before they say yes?

> The payment timed out and we don't know if it went through. What should the screen say?

> Rewrite this sponsored result so it helps before anyone presses it.

## What to expect

- It asks for facts. When the brief doesn't say who can cancel, or what would stop the act, the agent tells you what is missing and doesn't make it up.
- "If the price changes, nothing is paid" is a promise. The skill says to write a line like that only when the code keeps it.
- It has been tried by AI agents on a handful of tasks: payments, refunds, a calendar change and ads. It has not been tested with real people. Watch five of them use your screen.
- It is not legal advice. Payment, consent and advertising rules differ by country and app store.

## Install

### Claude Code, as a plugin

```
/plugin marketplace add Takramer/agent-asks
/plugin install agent-asks@agent-asks
```

### Claude Code, by hand

```bash
git clone https://github.com/Takramer/agent-asks.git
cp -R agent-asks/skills/agent-asks ~/.claude/skills/
```

For one project only, copy it into that project's `.claude/skills/` folder.

### Claude apps

Zip the `skills/agent-asks` folder and upload it under Settings, Capabilities, Skills.

### Other agents

It is one markdown file with a short front matter and no scripts. Agents that read skill folders can point at `skills/agent-asks`.

## Related

- [deep-redesign](https://github.com/Takramer/deep-redesign): a research-led website redesign, from audit to live-site proof.
- [studio](https://github.com/Takramer/studio): a team of agents that takes a new project from idea to verified preview.

## Credits

Thomas Kramer, made with Claude. MIT, see [LICENSE](LICENSE).
