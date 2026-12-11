# Yearly review, as a conversation

A free kit for running your team's yearly review with Claude. Instead of staring at a blank form, each person gets interviewed one question at a time, by typing or out loud, and Claude writes the answers up in their own words. Ratings always stay with the people doing the review.

It covers the whole loop: the owner sets up values and dates, each person writes a self-assessment, each manager writes the review (plus three questions only the owner sees), both sides prepare for the talk and sign off, and each team answers a short anonymous survey about their manager.

## Two ways to use it

**The skill (best in Claude).** Download `yearly-review.zip`, then in Claude go to Settings, Capabilities, Skills, and upload it. Start a chat and say "help me write my self-assessment" or "I need to write Sam's review". In the Claude mobile or desktop app, turn on voice mode and just talk.

In Claude Code, copy the `yearly-review` folder to `~/.claude/skills/`.

**The prompt (works anywhere).** Open `prompt.md`, copy everything below the line into a new chat with Claude or another assistant, and answer the first question.

## Rolling it out to your team

1. The owner runs setup once and gets a `review-kit.md` with your values, questions and dates.
2. Send each person the kit plus the skill or the prompt.
3. Team members write their self-assessment and send it to their manager.
4. Managers write the review. They keep the owner notes file private and send the owner a copy.
5. Share the review a day before you meet, talk for 30 minutes, and the person signs off.
6. Alongside the reviews, run the anonymous manager survey. Managers see results only when three or more people answered, after it closes.

## Good to know

- The kit saves nothing itself. Your chat is stored by the AI app you use, under its own settings, so check those before pasting reviews.
- Keep personal details (health, family) out of reviews, and store owner notes where only the owner can open them. Write them as if the person may one day read them: facts and examples only.
- Where the ideas come from: `yearly-review/references/why.md`.

MIT licence (see LICENSE). Change anything you like.
