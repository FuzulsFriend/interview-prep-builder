![Interview Prep Builder](assets/banner.svg)

<div align="center">

![Claude Code](https://img.shields.io/badge/Claude_Code-Skill-5A6CF5?style=flat-square&logo=anthropic&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-22C55E?style=flat-square)
![Type](https://img.shields.io/badge/Type-Document_&_Asset_Creation-00C8CB?style=flat-square)
![Works with](https://img.shields.io/badge/Works_with-Claude_Code_CLI-orange?style=flat-square)

**Generate a fully personalized, standalone interview prep app from a single prompt.**
One HTML file. No build step. No server. No dependencies. Opens in Chrome.

</div>

---

## What It Does

You describe your interview — company, role, date, background — and Claude builds a complete interactive HTML prep app tailored to you. Not a template. Not generic advice. A document that knows *your* story and *their* company.

```
"I have an interview at Stripe next Tuesday for a RevOps Lead role.
I'm currently at Salesforce, have 3 years of ops experience and I use
n8n for automations. Interviewer is Sarah Chen, VP Revenue Operations."
```

↓ One prompt later, you have a 2500-line HTML file with:

| Tab | What's Inside |
|-----|--------------|
| 🎯 **TMAY** | Your "Tell me about yourself" — 5-part framework, bilingual toggle, copy button, read aloud |
| 🎬 **Demo Flow** | Step-by-step product demo script with time estimates and traps to avoid |
| ❓ **Questions** | 12–16 personalized Q&A cards across 4 categories (opening, role-specific, behavioral, curveball) |
| 🃏 **Vocab** | 15–25 domain flashcards with MUST KNOW / IMPORTANT / NICE TO KNOW priority tiers |
| 📊 **Readiness** | Color-coded heatmap across 6–8 prep areas — updates live as you rate flashcards |
| ⏱ **Simulate** | Random question picker with 2-minute timer, voice recording, and ideal answer reveal |
| ✅ **Checklist** | Pre-interview checklist (technical, environment, mental, final) with progress bar |
| ⚠️ **Weakness** | "Trap question" prep cards with reframe strategies, specific to your background |

---

## Prerequisites

### 1. Claude Code CLI
This skill runs inside Claude Code. Install it first:

→ **[claude.ai/code](https://claude.ai/code)**

### 2. This Skill
```bash
# Clone into your personal Claude Code skills folder
git clone https://github.com/FuzulsFriend/interview-prep-builder \
  ~/.claude/skills/interview-prep-builder
```

Claude Code auto-discovers skills in `~/.claude/skills/`. No config needed.

### 3. Optional: Parallel Web Search Skill
The skill runs 3 background research queries (company news, Glassdoor interview patterns, role-specific questions) to enrich your flashcards and Q&A bank. This works automatically if you have web search capability enabled in Claude Code.

For parallel research (3× faster), you need the **`parallel-web-search`** skill. Find and install it by running `/find-skills` inside Claude Code and searching for `parallel-web-search`.

> **Without web search:** The skill works fine — it generates everything from your inputs. Research enrichment is enhancement, not a requirement.

---

## Usage

Just tell Claude you have an interview:

```
I have an interview at [Company] on [Date] for [Role].
Help me prepare.
```

Claude will ask for:
- Your name, company, role, and interview date/time *(required)*
- Your background and what makes you different *(recommended)*
- Interviewer names and titles *(if known)*
- Job description or domain vocabulary *(paste the JD — Claude extracts terms for you)*
- Second language for bilingual toggle *(optional)*

Then it generates the full HTML. Save and open in Chrome.

---

## Technical Features

The generated HTML is engineered, not just written:

| Feature | How It Works |
|---------|-------------|
| **Voice TTS** | Web Speech API (`SpeechSynthesis`) — handles Chrome's async voice-loading bug with `onvoiceschanged` + 600ms fallback |
| **Voice STT** | `SpeechRecognition` — detects `file://` protocol early and shows a helpful error with `npx serve .` fix |
| **Flashcard persistence** | Confidence ratings (1/3/5) saved to `localStorage` and button state restored on page reload |
| **Tab persistence** | Last active tab saved to `sessionStorage` — survives page refresh |
| **Countdown** | Handles past interview dates gracefully — shows "Interview was X days ago" instead of a broken negative |
| **TTS in dynamic HTML** | Uses array index (`questionsArray[idx].q`) instead of embedding strings — avoids quote-collision bug in `onclick` attributes |
| **Bilingual support** | EN/Hebrew (or any language) toggle — uses `style.display = 'block'` for RTL languages (not `''` which CSS `display:none` overrides) |

---

## Project Structure

```
interview-prep-builder/
├── SKILL.md                  # Main skill instructions for Claude
├── references/
│   └── js-patterns.md        # Reusable JS patterns with bug-fix notes
├── assets/
│   └── banner.svg            # This README's header image
└── README.md                 # You're here
```

---

## How Skills Work

Claude Code skills are Markdown instruction files. When Claude Code detects a relevant task ("help me prepare for my interview"), it loads `SKILL.md` into context and follows its instructions.

No plugins. No execution. Just structured instructions that tell Claude what to ask, what to build, and how to build it correctly.

---

## Author

**[FuzulsFriend](https://github.com/FuzulsFriend)** — built while preparing for a real interview at a real company. Works for any tech role.

---

## License

MIT — use it, fork it, adapt it for your interview domain.
