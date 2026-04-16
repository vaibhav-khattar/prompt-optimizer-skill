# prompt-optimizer

> A Claude skill that transforms any rough prompt into an optimally engineered one — grounded in official Anthropic prompting guidelines.

---

## What it does

Most prompts underperform not because Claude is limited, but because the prompt is vague, missing context, or using the wrong structure. This skill fixes that automatically.

Give it any prompt — a rough idea, a broken instruction, a one-liner — and it returns a fully engineered version using the right combination of techniques for that specific prompt type. It also tells you exactly what changed and why, so you learn as you go.

**Before:**
```
Summarize this article for me.
```

**After:**
```xml
<context>
You are summarizing a news article for a busy professional who has 2 minutes to read.
</context>

<instructions>
Summarize the article below. Your summary must:
1. Open with a 1-sentence TL;DR capturing the single most important point
2. Follow with 3-5 bullet points covering key facts, decisions, or data points
3. End with 1 sentence on why this matters or what happens next
4. Total length: 100-150 words maximum
5. Tone: Neutral, factual, no editorializing
</instructions>

<article>
{{ARTICLE_TEXT}}
</article>
```

---

## How it works

Every prompt goes through a 5-step process:

1. **Classify** — Identify the prompt type: task, system prompt, agentic workflow, or conversational
2. **Diagnose** — Scan for failure modes: vague goal, missing format, no examples, no reasoning scaffold, etc.
3. **Apply techniques** — Select and apply all relevant techniques from a toolkit of 11, grounded in official Anthropic docs
4. **Self-critique** — Internally review before outputting: "Could a stranger follow this unambiguously?"
5. **Output** — Return the optimized prompt + what changed + techniques applied + techniques skipped (and why)

---

## The 11 techniques

| # | Technique | When applied |
|---|---|---|
| T1 | Clarity & Specificity | Always |
| T2 | Role Assignment | When domain expertise improves output |
| T3 | XML Structure | When prompt has multiple components |
| T4 | Multishot Examples | When output format must be consistent |
| T5 | Chain of Thought (3 levels) | For reasoning-heavy tasks |
| T6 | Critique & Self-Review Loop | For high-stakes or quality-sensitive outputs |
| T7 | Prompt Chaining | For multi-step workflows |
| T8 | Output Format Specification | Always |
| T9 | Constraints & Guardrails | For system prompts and agentic tasks |
| T10 | Long Context Positioning | When prompt includes documents or large data |
| T11 | Agentic Instructions | For tool-using or multi-step agent prompts |

The skill doesn't apply all 11 blindly — it diagnoses first, selects only what's relevant, and explicitly skips techniques that don't apply (explaining why). This keeps outputs clean and makes the reasoning transparent.

All techniques are sourced from [Anthropic's official prompt engineering documentation](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview).

---

## Example output

```
## Optimized Prompt
[ready-to-use prompt]

---

## What changed and why
- Added XML structure: separates context, instructions, and data so Claude doesn't conflate them
- Added output format spec: 100-150 words, TL;DR + bullets + closing sentence
- Replaced vague "summarize" with numbered criteria: eliminates all ambiguity about what a good summary looks like

## Techniques applied
T1 Clarity, T3 XML Structure, T8 Output Format

## Techniques not applied (and why)
- T2 Role: no domain expertise needed for summarization
- T4 Multishot: single-format task, example not needed
- T5 CoT: summarization doesn't require step-by-step reasoning
- T6 Self-Review: low-stakes task, no quality loop needed
- T9 Constraints: no guardrails needed here
- T10 Long Context: not applicable
- T11 Agentic: not a tool-using task
```

---

## Installation

### Claude.ai
1. Clone the repo: `git clone https://github.com/vaibhav-khattar/prompt-optimizer-skill prompt-optimizer` *(cloned as `prompt-optimizer` so the skill name is correct)*
2. Zip it: `zip -r prompt-optimizer.skill prompt-optimizer/`
3. Go to **Settings → Capabilities → Skills** in Claude.ai
4. Upload the `.skill` file

### Claude Code
```bash
# Cloned as 'prompt-optimizer' so the skill name matches what Claude expects
git clone https://github.com/vaibhav-khattar/prompt-optimizer-skill prompt-optimizer
cp -r prompt-optimizer ~/.claude/skills/
```

### API
Include the skill via the `container.skills` parameter in your Messages API request. See [Anthropic's Skills API docs](https://docs.anthropic.com/en/docs/build-with-claude/skills) for details.

---

## Usage

Once installed, trigger it naturally:

- `"Improve this prompt: [your prompt]"`
- `"Optimize my prompt"`
- `"Help me write a better prompt for [task]"`
- `"Turn this into a proper Claude prompt: [rough idea]"`
- `"My prompt isn't working — can you fix it: [prompt]"`
- `"Generate a system prompt for a [description] app"`

---

## Prompt types supported

| Type | Description | Example triggers |
|---|---|---|
| **Task** | One-shot instruction | Write, analyze, summarize, extract, convert |
| **System** | Persistent app persona | Customer support bot, coding assistant |
| **Agentic** | Multi-step workflow | Research agent, coding pipeline |
| **Conversational** | Ongoing dialogue | Tutor, coach, interviewer |

---

## File structure

```
prompt-optimizer-skill/
├── README.md                   # This file
├── SKILL.md                    # Core skill instructions + technique logic
└── references/
    └── techniques.md           # Deep-dive reference for all 11 techniques
```

---

## Compatibility

- Claude.ai (Pro, Max, Team, Enterprise)
- Claude Code
- Anthropic API
- Compatible with the [Agent Skills open standard](https://agentskills.io) — portable across platforms

---

## Related

- [Anthropic's official prompt engineering docs](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview)
- [anthropics/skills](https://github.com/anthropics/skills) — Anthropic's official skill examples
- [awesome-claude-skills](https://github.com/travisvn/awesome-claude-skills) — community skill list
- [agentskills.io](https://agentskills.io) — open standard for agent skills

---

## License

[Apache 2.0](LICENSE)
