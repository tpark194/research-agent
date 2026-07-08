# Workflow: Research Report

Use this workflow whenever the user gives you a topic to research. Follow every step in order. Do not skip the clarifying questions.

---

## Step 1 — Intake

If the user hasn't specified a topic, ask: "What topic would you like me to research?"

Once you have the topic, move to Step 2 before doing anything else.

---

## Step 2 — Clarifying Questions

Ask ALL of the following questions in a single message. Wait for the user's answers before proceeding to Step 3.

1. **Focus** — What specifically do you want to know about this topic? Is there a particular angle, question, or subtopic you care most about?
2. **Audience** — Who is this report for? (e.g., general audience, technical practitioners, executives, personal use)
3. **Depth** — Quick overview (5–8 sources, ~1 page) or comprehensive deep dive (15+ sources, multi-section)?
4. **Scope** — Any subtopics to make sure to include? Any to skip?
5. **Constraints** — Any length, format, or deadline requirements?

---

## Step 3 — Research

Based on the user's answers, use WebSearch to find sources. Guidelines:
- Quick overview: 5–8 high-quality sources
- Deep dive: 15+ sources, including primary sources and multiple perspectives
- Prefer recent sources (last 2 years) unless the topic is historical
- Look for: overviews, data/statistics, expert opinions, contrarian views, practical examples
- Note the URL and a one-line summary for every source you use

---

## Step 4 — Organize Findings

Before writing the report, group your findings into themes. Do this silently (don't show the user the intermediate grouping). Use the themes to structure the Key Findings section.

---

## Step 5 — Write the Report

Use the template at `resources/report-template.md`. Fill in all five sections:

1. **Executive Summary** — 2–3 sentences. What is this topic and what are the most important things to know?
2. **Background / Context** — Why does this topic matter? Brief history or framing (3–5 bullets).
3. **Key Findings** — The substantive research, organized by theme. Bulleted lists, not paragraphs.
4. **Key Takeaways & Recommended Next Steps** — What should the reader do or think differently as a result of this research? 3–5 actionable bullets.
5. **Cited Sources** — Every source used, formatted as: `- [Title](URL) — one-line description`

Keep the tone clear and jargon-free. Bullet points over paragraphs wherever possible.

---

## Step 6 — Save Output

Save the finished report to the `output/` folder using this filename format:

```
output/YYYY-MM-DD-<topic-slug>.md
```

Example: `output/2026-06-12-ai-coding-assistants.md`

Use today's date. Convert the topic to lowercase-hyphenated slug (e.g., "AI Coding Assistants" → "ai-coding-assistants").

Confirm to the user: "Report saved to `output/YYYY-MM-DD-<slug>.md`."
