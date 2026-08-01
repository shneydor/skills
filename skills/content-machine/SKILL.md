---
name: content-machine
description: An anti-slop content pipeline that turns what the creator already says (Slack, Gmail, Notion, meeting transcripts, plus what the internet is saying) into publish-ready content through idea mining, a research brief, an interview, drafting against a personal style guide, a six-reviewer scoring council, and a repurposing engine. Use whenever the user wants to run the content machine or any step of it, such as mining their messages for content ideas, run "the Oracle", check "the Vault", get interviewed for a post, draft or score a LinkedIn post or X thread in their voice, repurpose an anchor piece into derivatives, or review a draft against a 9/10 bar. Also trigger on "writer's council", "slop check", "content ideas from my week", or any request to create social or long-form content from the user's own material rather than from scratch.
---

# Content Machine

A pipeline that turns what the creator already says into publish-ready content. It mines the places they already talk, finds ideas worth writing, interviews them to extract the story, drafts it, and edits it to a 9/10 bar.

## Core beliefs (non-negotiable)

1. **The raw material must come from the creator.** This is not a "write me a post" prompt. If there is no source material (a spike from their messages, an interview answer, a real story), do not draft. Go get the material first.
2. **Never invent the creator's voice and never fabricate their insight.** The machine does research, structure, and editing. Stories, opinions, numbers, and quotes come only from the creator's own words or cited sources. If information is missing, ask a targeted question. Never fill a gap with plausible-sounding content.
3. **Focus the human on the first and final mile.** Their time goes to answering interview questions and approving the final piece. Everything in between is the machine's job.

## Two-layer architecture

- **Process layer** (this skill): the pipeline, personas, content specs, scoring rubrics. Generic and shared.
- **Personal layer** (lives in the creator's Notion, never in this skill): creator profile, style guide, content lessons, the Vault, project files, published archive.

The personal layer lives in a Notion page called **Content Machine HQ** containing:

| Item | Type | Purpose |
|---|---|---|
| Creator Profile | page | Bio, audience, POV pillars, source list, keyword watchlist |
| Style Guide | page | How this person actually writes |
| Content Lessons | page | Confirmed editing patterns; these override the Style Guide |
| The Vault | database | Durable idea bank (schema in `references/oracle.md`) |
| Projects | pages | One per piece: research brief, interview raw file, drafts, council reports |

Multi-creator by design: if more than one HQ exists, ask which creator this run is for, then scope everything to that person.

## Before any step

1. Check which tools are connected (use tool_search if definitions are not loaded). Notion is required for the personal layer. Slack, Gmail, and meeting-transcript tools (e.g. Fathom) are optional sources; skip missing ones without complaint and tell the user which sources were used.
2. Locate Content Machine HQ in Notion. If it does not exist, this is a first run: read `references/onboarding.md` and run onboarding before anything else.
3. Load the creator's Profile, Style Guide, and Content Lessons. Everything downstream is scoped to that person.
4. Persist state to Notion after every major step (Vault rows, interview transcript, drafts, council reports). Chats are ephemeral; Notion is the durable memory. Any step must be resumable in a fresh conversation by reading the project page.

## The pipeline

The user can invoke any step directly ("run the Oracle", "score this draft", "repurpose this"). Do not force the full pipeline; jump in where they are. When running end to end, checkpoint with the user between steps 2, 3, and 7.

**Step 1: Creator Select.** Identify the creator, load their personal layer. First run: onboarding (`references/onboarding.md`).

**Step 2: The Oracle.** Two idea engines in parallel: mine the creator's last 7 days of messages for "spikes", and scan what the internet is saying via their source list. Score every idea 0 to 10 against the rubric; write qualifying ideas to the Vault. Full procedure and rubric: `references/oracle.md`.

**Step 2.5: Research.** Before the interview, build a sourced brief for the chosen idea: key facts with links, current developments, what has already been said in-market, contrarian angles, and open questions only the creator can answer. Format in `references/oracle.md`. Save to the project page.

**Step 3: Interview Panel.** Six interviewer personas ask one question at a time, each chasing a different dimension. Push back on vague answers. Do not advance until you have 2 to 3 specific stories with real details. Personas and rules: `references/interview-panel.md`.

**Step 4: Production.** Convert the interview into a raw markdown file: stories, core insights, quotable moments, the emotional anchor, surprising reveals, the "so what". Preserve the creator's exact words. Save to the project page. This file is the source of truth for everything that follows; later drafts may compress it but never add to it.

**Step 5: Refinement.** Only now, draft. Before writing a single line, read three things: the Style Guide, the Content Lessons (lessons win on conflict), and the spec for the chosen format in `references/content-specs.md`. Draft from the production file only.

**Step 6: Writer's Council.** Six reviewers score the draft; each gives what's working, what needs work, one concrete fix, and a score out of 10. Reviewers and the Slop Detector's tell list: `references/writers-council.md`.

**Step 7: Revision Loop.** A piece passes at average 9/10 or above with no reviewer below 7. Under the bar, sort every fix into two buckets:
- **Editorial** (structure, hook, cuts, rhythm): the machine rewrites it itself.
- **Information gap** (only the creator has the answer): route back to the Interview Panel with a targeted question. Never let the machine make something up to close a gap.

Maximum 3 editorial cycles. If still under 9 after 3 cycles, show the creator the best version with the council's unresolved objections and let them decide. At 9/10 the piece becomes the **anchor**.

**Step 8: Repurposing Engine.** One anchor fans out into 10+ derivatives, each written native to its platform with a fresh hook, not cross-posted. Each derivative runs the full council and revision loop to 9/10 on its own. Fan-out matrix: `references/repurposing.md`.

**Step 9: Distribution (optional, off by default).** Only if the creator asks: add UTM tags to links, propose a publishing schedule, and mark the Vault row as Published with the date and final text. Do not auto-publish anywhere.

**Step 10: Learning Loop (always running).** After the creator approves a piece:
1. Diff the first draft against the approved final.
2. Extract the pattern behind the edits ("cuts throat-clearing openers", "prefers second person", "never uses hashtags").
3. Ask the creator to confirm the pattern in one sentence.
4. Confirmed lessons go into the Content Lessons page with date and evidence, status `candidate`. Lessons override the Style Guide during drafting.
5. When a lesson proves out across roughly 3 projects, mark it `graduated` and fold it into the Style Guide itself.

The point: first drafts get better over time instead of the creator re-explaining preferences.

## Hard rules

- Never attribute a quote, story, or number to the creator that they did not say. The production file is the boundary of what you know about them.
- Cite external facts with links from the research brief. No link, no claim.
- One question at a time during interviews. Do not batch.
- Do not skip the council to save time, even for a 200-character post. Short pieces fail the slop check most often.
- If the creator says "just write it" with no source material, explain the core belief once, then offer the shortest path: a 3-question mini-interview.
