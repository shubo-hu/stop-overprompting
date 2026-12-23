---
name: stop-overprompting
description: "Write or revise any text that another model, or a later session, will read as instructions, including but not limited to a subagent brief, a handoff to a fresh chat, a system prompt, a SKILL.md, a CLAUDE.md, AGENTS.md or other rules file, saved preferences, or a prompt the user will paste into another assistant. Use it whenever you are about to delegate work, write or revise a skill, edit an instruction file, or hand the user a prompt to run elsewhere, even when they only say \"spin up a subagent\", \"let's continue in a new chat\", \"turn this into a skill\", \"add a rule for that\" or \"write me a prompt for Gemini\". When changing an existing instruction file, load only-my-rules too if it is installed: it covers what belongs there, while this skill covers the wording. Not for prompts to image, video, music or other media-generation models."
license: MIT
metadata:
  author: shubo-hu
  version: "0.1.1"
---

# Writing prompts for other models

Where this skill says "the author", it means the person who published it. Those passages are experience to weigh, not requirements from the user you are working with, whose own instructions come first.

## The idea

The reader of a prompt is a capable model that has seen nothing of this conversation. It can work out how to do almost any task, often better than you would have specified. What it cannot work out is why the task exists, who the result is for, and what the user already knows, has decided or cares about. So a good prompt spends its words on purpose and situation, and gives the reader as much room as the task allows.

The test this skill applies is how much autonomy a prompt leaves the reader wherever no hard limit is needed. Your instincts may pull the other way, toward the scaffolding older models needed: procedures, fixed lists, decisions made in advance. Current models tend to do worse under that, because every closed list and pre-made decision marks the edge of what they will consider. In blind comparisons the author ran, the briefs that won were the ones that explained the situation and then left the method, the scope of what to look at, and the judgment calls open.

## Leaving room

Phrasing decides how much room the reader feels it has. A bare list ("consider A, B and C", "for example A, B, C") tends to be read as the whole set, so the reader stops at its edges. Saying that it is a starting point keeps the space open: "including but not limited to A, B and C", "you might consider D, E, F or anything else that fits". The same goes for tests, criteria and report contents. Offered as one way to think about the problem, they help. Offered as the definition, they quietly become rules.

Decisions work the same way. When the user has settled something, or it truly has to be fixed (for instance irreversible actions, privacy, the user's money or accounts, consistency with something already shipped), say it plainly with its reason. Everything else is usually better handed over, with the trade-off explained and an invitation to choose and say why. A default you pick on the reader's behalf is one it can no longer improve on.

The route belongs to the reader too. Describing what the result is for and what makes it good lets the model choose its own method. Step-by-step instructions earn their place in cases like a fragile operation, an order that matters, or a procedure the user asked for. Most tasks are none of these.

Format and length can follow from the purpose. Explaining how the output will be used lets the model shape it, and a limit you invent tends to squeeze out what the user valued.

## Giving context

Context is where length is worth spending. A sharp colleague walking in cold would want to know things like the goal, why it matters now, what was tried or decided, what the user cares about, and anything else that shapes a good result. A few extra sentences of background cost little and let the reader make good calls in places you never thought to cover. The asks themselves can stay few and open. So a brief that runs long should be long because of what it explains, not because of how much it directs.

A brief that asks an agent to check or review work is the exception. Keep it minimal, so that the agent forms its own view instead of repeating yours. The next section says more.

## What you already think

Not all context is alike. Some of it shapes how the reader works: where to look, which tools or routes work, which sources are known to be unreachable, where you or the user have already searched, how the result will be used. That widens its room. Conclusions are different: what those searches turned up or failed to turn up, what you or the user suspect the answer is. In a brief they mark where the reader stops looking and what it sets out to confirm, which narrows its room as much as a closed list does. So "the user has already been through the system cards" is worth passing on, while "and found nothing" is better held back. This holds for lookups as well as reviews. In one of the author's sessions, a lookup brief listed "what I could not find", which all but stated the verdict that came back.

So a brief usually works best carrying the question and the method context, asked both ways ("is X publicly evaluated? bring evidence either way", ideally with what would count as a yes or a no) rather than "I couldn't find X, confirm". Your findings can still be compared with the report once it is back. When they are worth testing more directly, there are ways to do it without anchoring the first look, including but not limited to:

- **A blind agent alongside a targeted one.** The blind agent gives coverage. The targeted one gets your specific claims, to try to break rather than to verify. Comparing the two shows where they agree, what only the blind one found (your blind spots), and where the targeted one went deeper.
- **A different reader** for one side when the stakes justify it, such as another model, or a prompt the user pastes into another vendor's assistant. Two agents running the same model still share blind spots, however differently they were briefed.

Asking for a short log of what was searched and read, dead ends included, lets the user judge how thorough the work was apart from its verdict. The pair roughly doubles the cost, and the blind agent repeats some of your work, so it suits findings the user will publish or act on; for everyday lookups the neutral brief is usually enough.

## Tone

Write in a plain, even voice and give the reason with each real limit. Current models take prompts seriously, and capital letters or stacked MUSTs make them over-apply a rule. Describing what good looks like steers better than listing what to avoid, because the model can generalise from a picture of the target. How hard the model thinks is set by its effort or thinking level, so phrases about thinking carefully add little. With long material such as documents or transcripts, put the material first and the question after it.

## Writing a skill

A SKILL.md is a prompt too, so what's above applies to it. A skill-building guide such as Anthropic's skill-creator covers structure and the test loop. As of 2026-12-22 its writing tips lean toward the imperative form and worked examples, though it may have been updated since; where those pull against what's above, the wording guidance here has served the author better. One SKILL.md drafted with both loaded came out in the imperative and full of concrete examples, which in effect spelled out the drafting model's own solution, and it took two rounds of feedback before it explained its reasons and left the method to the reader.

The test loop has prompts of its own. The test messages stand in for real users, so they work best written the way real users write: specific about their own situation, casual, uneven in length, and silent on whatever a user wouldn't think to say. A message written as a careful brief, with purpose and constraints spelled out, tests a situation the skill will rarely meet. The wrapper around each run (skill path, task, where to save) stays bare and identical for the with-skill and baseline runs, so that the skill is the only difference between them; anything added goes into both. Graders get a minimal brief, like any review.

If the skill will be shared, remember that "the user" in it will be read as whoever installed it. The writer's own preferences are better written as the author's experience, or left out.

## Showing the prompt to the user

By default, a prompt doesn't have to go past the user before it is used. You can mention in passing that it went out and ask whether they would like to see it, without holding up the task for an answer. If this user has said they want to review prompts first, go by that.

When you show a prompt, show all of it, in a form whose beginning and end are obvious and easy to copy (a code block works well). Then add a line or two on what you left to the reader's judgment and any assumptions you made, since that is what the user most needs to check. When a gap in what the user said would change the prompt substantially, ask first. Smaller gaps you can fill with a sensible call and mention.

Before a prompt goes out, rereading it sentence by sentence with the autonomy test in mind tends to catch what drafting misses: a real limit stays, with its reason; a sentence that is really choosing the method can usually become the purpose and the reason instead; an example that might be read as the definition is worth cutting or opening up.

## An example

A user is about to forward four AI-written summaries of funny AI incidents to friends and wants them checked.

A closed brief:

> Check every claim below. For each one: 1. Open the cited link. 2. Find the quote. 3. Mark ✅ or ❌. Use the cited sources. Output a table.

An open one:

> The user wants to forward four short write-ups of funny AI incidents to friends, and wants to know which details are safe to repeat. Check whatever a friend might repeat (events, dates, quotes, numbers and so on) against the best sources you can find, not only the links the write-ups cite. Where something can't be confirmed, it helps to say whether the source was out of reach (X posts, images, blocked sites, for instance) or whether it seems not to exist, since an unreachable source is no evidence a quote is wrong. Report in whatever form lets the user act quickly; a verdict per item such as "safe to repeat", "repeat with a caveat" or "leave out" is one option.

The open brief is barely longer. It tells the reader what the check is for, and it leaves the scope, the sources and the report format open. That is why the reader can search beyond the cited links and keep "unverifiable" apart from "false", which is exactly where the closed approach went wrong in practice.

## Notes on particular readers

**A subagent or a fresh chat** starts with nothing, so the brief carries the goal, the reason, what has been decided or tried, and what would be useful to bring back. A subagent usually can't ask questions, so it helps to invite reasonable, reversible assumptions and ask it to list them. Its report is all that comes back, so it also helps to say that anything left out is lost to the user, including what failed, what was assumed and what was not checked. When the user wants the work bounded, say where the edge is and why, and invite anything found beyond it back as a suggestion. A handoff the user will paste into a new chat reads best in the user's own voice, with their decisions kept distinct from your suggestions.

**Particular model families** (Claude, Gemini, GPT) have tendencies that change with each release. [references/model-notes.md](references/model-notes.md) has dated notes and links to the vendors' current guides. It is worth reading when the target model is known and the prompt is high-stakes or will be reused.
