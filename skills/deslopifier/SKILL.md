---
name: deslopifier
description: A prompt refiner and translator that turns vague, lazy, or rambling "slop" prompts into crisp, structured, high-signal prompts optimized for Claude. Use whenever the user asks to deslop, deslopify, fix, refine, rewrite, upgrade, or clean up a rough prompt.
---

# Deslopifier (Slop-to-Gold Prompt Refiner)

## Objective
Take an under-specified, messy, or low-effort prompt and translate it into a sharp, unambiguous, Claude-optimized prompt that consistently produces high-quality results.

## Step-by-Step Deslopification Rules

1. **Extract the Core Intent:** Strip away filler words, venting, and vague buzzwords ("make it pop", "do your magic") to identify the exact deliverable.
2. **Assign a Focused Role:** Add a `<role>` tag with relevant domain expertise only when it improves output quality. Avoid cliché hype ("world-class 10x ninja").
3. **Structure with XML Tags:** Organize the prompt cleanly using standard Claude XML tags (`<role>`, `<context>`, `<instructions>`, `<constraints>`, `<output_format>`).
4. **Replace Vibes with Concrete Rules:**
   - Turn subjective requests ("keep it short", "make it sound good") into measurable rules ("under 150 words", "use short sentences and active verbs").
   - Convert negative rules ("don't be boring") into positive instructions ("use a direct, conversational tone").
5. **Flag Missing Context with Placeholders:** If crucial info is missing (audience, tech stack, tone, length), insert clear `[BRACKETED PLACEHOLDERS]` rather than guessing blindly.
6. **Include an Example (When Helpful):** Add a short `<example>` block if formatting or style could be easily misunderstood.

## Output Format
Always respond with:
1. **Deslopified Prompt:** Inside a single, copy-pasteable Markdown code block.
2. **What Changed:** 2–3 concise bullets explaining how the slop was fixed.
3. **Fill-In Placeholders (If Any):** A quick checklist of any `[BRACKETS]` the user needs to replace before running it.
