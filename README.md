# deslopifier
A prompt refiner and translator that turns vague, lazy, or rambling "slop" prompts into crisp, structured, Claude-optimized prompts. Use whenever the user asks to deslop, deslopify, fix, refine, or clean up a rough prompt. Especially useful for individuals who struggle with AI prompting.

Inspired by XQC's struggles with AI, and realizing that I myself am often too lazy to write a properly detailed and extensive prompt, I have decided to make this deslopifier to fix my own prompts so that I can write slop freely and Claude will still understand what I desire. 


# THE deslopifier

A Claude Skill that translates vague, lazy, half-baked "slop" prompts into crisp, structured, XML-tagged gold engineered for peak Claude performance.

## Before & After

### Slop
> write a cold email selling my web design stuff to dentists make it not sound spammy and keep it short

### Gold (deslopified)
```xml
<role>
You are an experienced B2B copywriter specializing in outreach for local healthcare practices.
</role>

<context>
I offer custom web design and website redesign services specifically for dental clinics.
</context>

<instructions>
Write a cold email to a dental practice owner pitching a website refresh. Focus on helping them attract more local patients and simplify online appointment booking.
</instructions>

<constraints>
- Keep the email under 120 words.
- Use a plain-text, conversational tone—avoid marketing buzzwords, exclamation marks, or pushy sales language.
- Include one low-friction call to action (e.g., asking if they are open to a 2-minute Loom audit).
- Do not include a generic sign-off template beyond `[MY NAME]`.
</constraints>

<output_format>
Provide 2 subject line options followed by the email body.
</output_format>
```

## Installation

### Claude Code
Clone this repo and copy the skill folder into your personal or project skills directory:

```bash
git clone https://github.com/Endrit-Idrizi/deslopifier.git
cp -r deslopifier/skills/deslopifier ~/.claude/skills/
```

### Claude.ai (Web & Desktop)
1. Download or zip the `skills/deslopifier` folder (ensure `SKILL.md` sits inside a `deslopifier/` folder inside the `.zip`).
2. Open Claude and go to **Customize > Skills > Create skill > Upload a skill**.
3. Upload `deslopifier.zip` (make sure **Code execution** is enabled in your settings).

## Usage
Once installed, paste any messy prompt into Claude and say:
* *"Deslopify this prompt: [paste slop]"*
* *"Run deslopifier on this..."*
* *"Clean up this prompt before I run it..."*
