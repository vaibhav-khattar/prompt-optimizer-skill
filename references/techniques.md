# Prompt Engineering Techniques — Deep Reference

Source: Official Anthropic documentation (docs.anthropic.com), verified April 2026.
Load this file when you need deeper guidance on a specific technique.

---

## T1: Clarity & Specificity

**The golden rule:** Show your prompt to someone with zero context and ask if they could follow it exactly. If not, Claude can't either.

**Checklist:**
- [ ] Is the task stated as an imperative, not a question? ("Analyze X" not "Can you analyze X?")
- [ ] Is the audience specified?
- [ ] Is the purpose/use case specified?
- [ ] Is the format (length, structure, style) specified?
- [ ] Are multi-step tasks numbered so nothing gets skipped?
- [ ] Is success defined? What does a great output look like?

**Common vague words to replace:**

| Vague | Specific replacement |
|---|---|
| "Good" | Define the criteria |
| "Detailed" | "Include X, Y, Z sections" |
| "Brief" | "Under 100 words" |
| "Professional" | "Formal tone, no contractions, third person" |
| "Analyze" | "Identify the 3 main causes and rate each by impact" |
| "Summarize" | "1-sentence TL;DR + 5 key bullet points" |
| "Help me with" | State the exact output needed |

---

## T2: Role Assignment

**When it dramatically helps:**
- Legal/financial/medical analysis (domain expertise changes quality significantly)
- Technical reviews (code, architecture, security)
- Creative writing with a specific voice
- Coaching or tutoring tasks

**How to write a powerful role:**
```
You are a [seniority] [specific role] at [type of company/context] 
with [N] years of [specific expertise].
```

Examples:
- "You are a Staff Software Engineer at a FAANG company with 10 years of distributed systems experience."
- "You are a senior M&A attorney specializing in tech company acquisitions."
- "You are a YC partner reviewing early-stage startup pitches."
- "You are a professional copy editor who has worked at The New York Times for 15 years."

**Important:** Role goes in the system prompt position (or first in the user prompt if no system prompt). It sets the entire frame for the response.

---

## T3: XML Tags

**Why Claude responds especially well to XML:** Claude was specifically trained on data with XML structure. It reliably separates tagged components without confusion.

**Standard tag vocabulary:**

| Tag | Use for |
|---|---|
| `<instructions>` | The task steps |
| `<context>` | Background info Claude needs |
| `<data>` | The actual input to process |
| `<examples>` | Wrapper for all examples |
| `<example>` | Individual example pair |
| `<thinking>` | Claude's reasoning (CoT) |
| `<answer>` | Claude's final response |
| `<constraints>` | What Claude must/must not do |
| `<output_format>` | Exact format specification |
| `<document index="N">` | Numbered documents in long context |

**Key layout rule — for long context prompts:**
```
[Documents / context first]
[Instructions second]  
[Query / question LAST]
```
Queries at the end improve response quality by up to 30%.

**Tag names are flexible** — use names that make semantic sense. `<rules>`, `<format>`, `<background>` all work fine.

---

## T4: Multishot Prompting (Few-Shot Examples)

**How many examples:**
- 1 example: Shows basic format
- 2-3 examples: Establishes pattern
- 4-5 examples: Handles edge cases and consistency
- 5+ examples: Diminishing returns unless highly variable task

**What makes a great example set:**
1. Covers the range of inputs you'll actually see
2. Shows exactly the output format (not a description of it)
3. Includes at least one "tricky" or edge case
4. Uses realistic, domain-relevant content (not toy examples)

**Structure:**
```xml
<examples>
  <example>
    <input>{{realistic input 1}}</input>
    <output>{{ideal output 1}}</output>
  </example>
  <example>
    <input>{{realistic input 2 — different case}}</input>
    <output>{{ideal output 2}}</output>
  </example>
</examples>
```

**Don't have examples yet?** Ask Claude to generate them first:
"Generate 3 realistic examples of [task] with ideal outputs. I'll edit them and use them as few-shot examples."

---

## T5: Chain of Thought (CoT)

**When CoT improves output:**
- Multi-factor decisions (more than 2-3 variables)
- Mathematical or quantitative reasoning
- Complex debugging or root cause analysis
- Strategic recommendations
- Any task a thoughtful human would need to "think through"

**When NOT to use CoT:**
- Simple factual lookups
- Straightforward formatting tasks
- Tasks where speed matters more than depth

**Three levels:**

**Basic CoT** (add 1 sentence):
```
Think step-by-step before giving your answer.
```

**Guided CoT** (prescribe the reasoning steps):
```
Before answering:
1. First identify all relevant constraints
2. Then evaluate each option against those constraints
3. Then identify potential risks
4. Then give your recommendation
```

**Structured CoT** (separate reasoning from output):
```
Work through this carefully in <thinking> tags.
Then provide your final answer in <answer> tags.
```
Best option: lets you see Claude's reasoning for debugging while keeping the output clean.

**Extended thinking (API only):**
For the hardest problems, enable `extended_thinking` in the API. 
- Start with minimum budget (1,024 tokens)
- Increase only if answers are still weak
- Best for: heavily constrained problems, complex STEM, strategic analysis

---

## T6: Critique & Self-Review Loop

**Two patterns:**

**Inline review** (single prompt):
```
[Task instructions]

After completing your response, review it against these criteria:
- [criterion 1]
- [criterion 2]
- [criterion 3]
If any criterion is not met, revise before presenting your final answer.
```

**Chained review** (multi-prompt):
```
Prompt 1: [Generate the output]
Prompt 2: "Review the output above on a scale of A-F across these dimensions: [list]. 
            Identify the 3 most important improvements."
Prompt 3: "Revise the original output based on the critique above. 
            Show only the final improved version."
```

**Most effective criteria to include:**
- Accuracy / correctness
- Completeness (does it address all parts of the question?)
- Clarity (would the target audience understand it?)
- Format compliance
- Tone appropriateness
- Missing edge cases or counterarguments

---

## T7: Prompt Chaining

**The rule:** Each prompt should have exactly ONE objective. When you need multiple objectives, chain them.

**Common chain patterns:**

Research → Synthesize → Format:
```
[P1] "Research and list all relevant information about X"
[P2] "From the list above, identify the 3 most important insights and explain why"
[P3] "Format the insights from above into an executive summary"
```

Generate → Review → Improve:
```
[P1] "Write a first draft of X"
[P2] "Review the draft above. Rate it on Y criteria. List top 3 improvements."
[P3] "Rewrite the draft incorporating the feedback above."
```

**Parallel vs sequential:**
- Sequential: when output of step N is input to step N+1
- Parallel: when steps are independent (run simultaneously, combine results)

**Handoff format — be explicit:**
```
[Step 2 of 3]
Input from Step 1:
{{PASTE_STEP_1_OUTPUT}}

Your task for Step 2: ...
```

---

## T8: Output Format Specification

**The 5 things to always specify:**

1. **Format type:** prose / bullet list / numbered list / table / JSON / code / markdown
2. **Length:** word count / number of items / number of sections
3. **Structure:** required section headers, required fields, order
4. **Style:** tone, reading level, person (first/third), formality
5. **Exclusions:** what NOT to include ("no preamble", "no caveats", "don't explain your reasoning")

**For JSON outputs — always specify the schema:**
```
Output your answer as a JSON object with exactly this schema:
{
  "summary": string,           // 1-2 sentences
  "key_points": string[],      // 3-5 items
  "confidence": "high" | "medium" | "low",
  "sources": string[]          // list of sources referenced
}
Output only the JSON. No explanation.
```

**Useful format control phrases:**
- "Output only X, nothing else"
- "Do not include any preamble or explanation"
- "Start your response with..."
- "End your response with..."
- "Use exactly this template: ..."

---

## T9: Constraints & Guardrails

**Essential for:** System prompts, customer-facing apps, agentic systems, anything with safety or scope requirements.

**Structure:**
```
ALWAYS:
- [positive behavior 1]
- [positive behavior 2]

NEVER:
- [prohibited behavior 1]
- [prohibited behavior 2]

WHEN UNCERTAIN:
- [fallback behavior]
```

**Uncertainty handling (critical for agents):**
Define explicitly what Claude should do when it doesn't know or the situation is ambiguous:
- "Ask one clarifying question before proceeding"
- "State your assumption and proceed"
- "Flag as uncertain and stop"

**Scope boundaries:**
```
You can help with: [explicit list]
You cannot help with: [explicit list] — for these, say "I'm not able to help with that in this context, but you can [alternative]"
```

---

## T10: Long Context Positioning

**Document ordering rule:**
Place long documents BEFORE instructions. Place the query LAST.
This improves response quality by up to 30% according to Anthropic's testing.

**Structure for multi-document prompts:**
```xml
<document index="1">
  <title>Q3 Earnings Report</title>
  <content>{{DOCUMENT_1}}</content>
</document>

<document index="2">
  <title>Analyst Notes</title>
  <content>{{DOCUMENT_2}}</content>
</document>

<instructions>
Based on the documents above...
</instructions>

<query>
{{THE ACTUAL QUESTION}}
</query>
```

**Quote-before-answer technique (reduces hallucination):**
```
Before answering, quote the specific section(s) of the document 
that are most relevant to my question. Then provide your answer 
based only on those quotes.
```

---

## T11: Agentic Instructions

**Critical additions for any agentic/tool-using prompt:**

**Tool definitions** (be explicit, not implicit):
```
You have access to these tools:
- web_search(query): Search the web. Use when you need current information.
- calculator(expression): Evaluate math. Use for all numerical calculations.
- write_file(path, content): Write output to a file.

Only use a tool when necessary. Do not use web_search for facts you already know.
```

**Decision loop definition:**
```
For each step:
1. State what you're about to do and why
2. Do it
3. Evaluate whether the result is sufficient
4. If sufficient, proceed. If not, try an alternative approach.
5. After [N] failed attempts, stop and explain what you tried.
```

**Stopping conditions:**
```
Stop and ask the user when:
- You need information only the user can provide
- A step would take an irreversible action (e.g., sending emails, deleting files)
- You've tried 3 approaches and none worked

Stop and report when:
- The task is complete
- The task is impossible given your constraints
```

**Verification instruction:**
```
Before declaring the task complete, verify your work against the original requirements. 
Check each requirement explicitly.
```

---

## Technique Priority Order

When time is short, apply in this order (Anthropic's recommended sequence):

1. **T1 Clarity** — biggest ROI, always first
2. **T8 Output Format** — eliminates most formatting frustration
3. **T4 Multishot** — biggest jump for consistency tasks
4. **T5 CoT** — biggest jump for reasoning tasks
5. **T2 Role** — meaningful lift for domain-expert tasks
6. **T3 XML** — essential once prompt gets complex
7. **T6 Self-Review** — for quality-critical outputs
8. **T7 Chaining** — for multi-step workflows
9. **T9 Constraints** — for system/agentic prompts
10. **T10 Long Context** — only relevant with large inputs
11. **T11 Agentic** — only for tool-using agents
