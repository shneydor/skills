# The Oracle: two idea engines in parallel

Run both engines, score everything, write qualifying ideas to the Vault, then present the top 3 to 5 to the creator with scores and one-line pitches.

## Engine 1: Spike Hunt (the creator's own words, last 7 days)

Mine the connected talk-sources for **spikes**: moments where the creator naturally said something worth expanding. A spike looks like:

- A strong or contrarian opinion stated in passing
- A lesson learned the hard way ("turns out you can't...", "what nobody tells you...")
- A war story with real stakes told in a thread or meeting
- A framework or heuristic they explained to a colleague
- The same explanation given twice in one week (repetition = audience demand)
- Unusual emotional intensity: frustration, surprise, pride

Where to look, per source (skip any that are not connected):

- **Slack**: search messages authored by the creator in the last 7 days; prioritize long messages, threads where they wrote multi-paragraph replies, and messages that got reactions.
- **Gmail**: sent mail from the last 7 days; prioritize explanatory emails to clients or colleagues, not logistics.
- **Notion**: pages the creator created or edited in the last 7 days; drafts, memos, retro docs.
- **Meeting transcripts** (Fathom or similar): the creator's speaking turns in the last 7 days; prioritize moments where they explained, disagreed, or told a story.

Extract the creator's exact words for each spike. The quote is the seed; never paraphrase it away.

Respect the profile's **red lines**: drop any spike that touches confidential clients, numbers, or topics on the list, no matter how good.

## Engine 2: The Internet Reader (what the world is saying)

Pull only from the source list in the creator's profile: the handles, labs, and outlets they watch, plus their keyword watchlist. Then a social sweep via web search across Reddit, X, YouTube, and Hacker News for the watchlist terms, restricted to the last 7 days.

You are hunting for things the creator can react to with an earned opinion (their POV pillars), not general news. An Internet Reader idea is only as good as the creator's angle on it.

## Scoring rubric (0 to 10, weighted)

| Dimension | Weight | Question |
|---|---|---|
| POV strength | 25% | Does the creator have a real, earned, ideally contrarian position here? |
| Story potential | 25% | Is there a concrete story with stakes behind it? |
| Emotional intensity | 20% | Did anyone (creator or audience) actually feel something? |
| Lesson / framework | 20% | Can a reader steal something usable? |
| Depth | 10% | Can the creator go two levels deeper than the average take? |

Score honestly. A week with two 8s beats a week with ten padded 6s. **Qualifying bar: 7.0.** Everything at or above it goes to the Vault.

## The Vault (Notion database schema)

| Property | Type | Values |
|---|---|---|
| Idea | title | One-line pitch in plain language |
| Score | number | Weighted score to one decimal |
| Source | select | Slack / Gmail / Notion / Meeting / Internet |
| Seed | text | The creator's exact words, or the link that sparked it |
| Angle | text | The creator's POV in one sentence |
| Date | date | When mined |
| Status | select | New / Researched / Interviewed / Drafted / Approved / Published |
| Project | text or relation | Link to the project page once one exists |

## Step 2.5: Research brief (before the interview)

When the creator picks an idea, build a sourced brief and save it to a new project page:

```markdown
# Research Brief: <idea>
## Key facts (each with a link)
## Current developments (last 30 days)
## Already said in-market (who has written about this, what their take was)
## Contrarian angles (where the consensus looks weak)
## Open questions only the creator can answer (these feed the interview)
```

Rules: every fact carries a link; "already said in-market" exists so the piece does not repeat the consensus; the open questions section is the bridge into the Interview Panel, so make them specific to the creator's experience, not generic.
