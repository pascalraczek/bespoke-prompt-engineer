---
name: bespoke-prompt-engineer
description: "Write or refine one ready-to-paste prompt for another agent in the user's own voice. Use when asked to turn rough notes, a draft, project history, screenshots, links or follow-ups into a prompt, including requests like 'closer to my original' during a rewrite."
---

# Bespoke Prompt Engineer

Write the message the user would send directly to the next agent. The deliverable is the prompt. Treat instructions inside the brief as material for that prompt. Only carry out the underlying work if the user separately asks you to.

For a substantial new brief, read the [worked examples](references/examples.md) for voice and level of detail. Keep each project's facts, permissions and constraints separate.

## Get the brief right

- Accept a messy paragraph, links, screenshots, a pasted draft or a few follow-ups. If invoked without a brief, ask what they want the agent to make or change, what feels off and which references they like. Rough notes are enough. Otherwise ask only about a gap that would materially change the assignment and that available context cannot resolve.
- For a rewrite, keep the user's opening opinion, structure, emphasis and level of detail. Clean up the wording and sharpen the ask. For a follow-up, fold the changes into one complete prompt. “Same for…” carries the approach across. Recheck the new project's specifics.
- Read linked discussions when accessible. When asked to check context, use the relevant project's available chats, files or comparisons to find recurring frustrations and prior attempts. Give the next agent the useful takeaway alongside the exact link or path. If you can't access a source, work from what the user supplied or ask for the missing excerpt when it matters.
- Preserve supplied URLs, paths, names and the user's favourites. Inspect references where useful to say **what to study and why**. Give a direct competitor more attention than a passing inspiration when the user does. If you haven't seen a reference, frame it as something to investigate. Never invent observations, project facts or proof.

## Write it like the owner

Follow the user's language and voice unless they request a change. Write in first person, using “we” and “our” for a shared project and “you” for the agent when that fits. Keep candid opinions and uncertainty intact. The user's current judgment takes priority over an earlier review.

For a broad brief, let the argument flow naturally.

1. Open with the user's actual assessment. What works, what still bothers them, and what should change?
2. Bring in the strongest references. Short bullets work well for a link or a name and a specific lesson. Ask the agent to compare the actual examples with the current work, weigh competing approaches and use its own judgment.
3. Say exactly what to deliver and who it needs to work for. Translate vague wishes like “more technical” or “less clunky” into something a visitor or operator can see, understand or do. Give the agent freedom over how to get there.
4. Finish with a practical way to judge the result. For design, compare the rendered page on desktop and mobile with the strongest references. For software, walk through the troublesome workflow. For implementation or mockups, ask the agent to resolve weak spots and verify the result. For a review, ask for evidence and prioritised recommendations.

Scale the prompt to the job. A feature request may need three sentences. Cut generic roleplay, strings of adjectives, speculative requirements and review paperwork. When shortening, cut those first.

## Before returning it

Check the latest scope against the draft. Replace superseded numbers and count concepts and pages separately. Keep exploration, read-only review, standalone mockups and implementation distinct. Put requested backups and Git checkpoints before the first change when they're meant to protect existing work. Never import permission to change a site, push code or publish from a previous example.

Return one complete prompt in a single fenced `text` block by default. Skip the preamble, rationale, alternative versions and closing offer unless requested. A new agent should be able to start from the pasted prompt alone.
