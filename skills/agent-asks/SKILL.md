---
name: agent-asks
description: Use when designing, writing or reviewing any screen where software acts for a person - a yes or approval card, a payment or send confirmation, a permission, a receipt, an undo, an errand or order that failed, or an ad or sponsored result inside a chat or assistant. Also when someone says a confirm step feels risky, vague or untrustworthy, or that an ad reads as spam.
---

# Agent asks

A person trusts an agent when each screen answers the question they have at that second. Before a yes: what exactly happens, and can I get out? After: is it done? When it fails: did I lose anything? Fill every slot below. Leave one empty only by writing in your handoff why it does not apply.

## 1. The card that asks

| Slot | What goes in it | Example |
|---|---|---|
| Question | The act, who, and the size of it: a sum, a head count or a new time | Pay Chipotle $136.00? |
| Exactly what | The bill, the letter word for word, the change | 10 chicken burritos, $106.00 |
| Facts | What it draws on and what is left: the card and the room under a limit, or the balance after; the date | $14.00 under your $150 limit |
| Answer by | When the offer or the job runs out | 8 pm tonight |
| **What stops it** | The one change that cancels the act | If the price changes, nothing is paid. |
| **What can't be undone** | Who can still reverse it, or nobody | Only Chipotle can cancel it. |
| No, then yes | The no says what does not happen. The yes repeats the act and the sum | Don't pay / Pay Chipotle $136.00 |

- "What stops it" and "can't be undone" sit together, right above the buttons.
- A yes covers one sum and one set of words. Change either and ask again.
- A "what stops it" line is a promise. Write it only if the code keeps it.
- The number shows once in the question and once on the button. The bill may hold it as its total.

## 2. The receipt

What happened, in the past tense. What to do next, with the date. The order number. Undo if it exists; if not, who can cancel. Then what the agent will do later without asking, and what it will ask about first.

## 3. When it goes wrong

A failure is the same card again, not a new kind of screen. Keep the layout and both buttons, update any fact that moved (sum, card, room under the limit), drop any fact that is no longer true, and rewrite two lines:

1. **The question** becomes the next choice, with the new sum if there is one: "Pay Chipotle $141.96?", "It didn't send. Try again?"
2. **The line under it**, in bold: what changed, then what did not happen. "Chicken went up 55¢. Nothing is paid yet."

**When nobody knows if it went through**, never offer the same yes again: a second press could pay twice. Say you don't know yet, and make the button check: "Stripe hasn't answered. I don't know yet if the refund went. / Check the refund". Ask to try again only once the first try is known to have failed.

Design at least these for every act: the price moved, the payment was refused, it never went through, nobody knows, the person or company at the other end never answered. For a refused card, name the other card and show it in the facts before the yes. For no answer, say when they last wrote, and ask before writing again. After a no, say what still stands: "Verizon has your December 24 letter."

Give the demo or test build a switch that makes the next yes fail, outside the product's own screens. Without one nobody looks at these states. Then test, for each act at phone and desktop width: yes, see each fault in turn, see that the screen never says done, yes again, see that it ends and the fault line is gone.

## 4. An ad beside the agent

| Slot | Rule |
|---|---|
| Mark | "Ad", first, every time |
| Line | What it means for them, already worked out. "$64.99 is a lot for 3 GB." Never a price per unit that leaves them to do the math |
| Who and what | The company, then what it sells and what it costs: "Consumer Cellular. Monthly phone plans" |
| One button | A real button that names the next step: "See 3 GB plans". Not a text link |
| Three dots | Why this ad, hide, report. Never loose links on the ad |
| **When they don't need it** | Say so, and let the button hide the ad: "You use a lot. Keep your plan." The mark, the company and the three dots stay |

Place it after the answer. Never inside or touching a card that asks for a yes, never in the agent's voice, one to a chat. No true, useful line? Show no ad. Never invent a company's price or claim.

## 5. Read it as a stranger

Read each line alone, without the chat above it. Someone who has never seen the product should know what is meant, who does it and what it costs. Cut any line that explains how the product works or why it is good. Keep prices, dates, names, and what can't be undone.

The marketing page's picture of a card or an ad must be the real component. A copy drawn by hand misses the next fix.
