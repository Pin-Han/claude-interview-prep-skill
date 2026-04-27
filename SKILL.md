---
name: interview-prep
description: >
  Generates a targeted interview question bank with suggested answers based on a job description (JD).
  Use this skill whenever the user says things like "help me prepare for this interview", "I have an interview for this role",
  "analyze this JD", "what questions will they ask", or pastes any job posting link or text.
  If the user also provides a resume or personal background, personalized deep-dive questions are unlocked for even better preparation.
---

# Interview Prep Skill

Generate three categories of interview questions and suggested answers from a JD — and optionally a resume — to help candidates prepare systematically.

---

## Inputs

| Input | Required | Notes |
|-------|----------|-------|
| Job Description (JD) | ✅ Required | URL or plain text |
| Resume / background summary | 🔶 Optional (strongly recommended) | Unlocks personalized deep-dive questions and tailored answer suggestions |

If the user provides a JD URL, use the WebFetch tool to retrieve the page content before analyzing.
If the page cannot be fetched (many job boards block automated crawlers), respond with:

> ⚠️ I wasn't able to access that page directly — most job boards (LinkedIn, Indeed, Glassdoor, etc.) block automated requests.
>
> Two easy ways to get around this:
> 1. **Claude for Chrome** — If you have the Claude Chrome extension, open the JD page in your browser and ask Claude from there. It can read the page directly without any copy-pasting.
> 2. **Paste the text** — Copy the full JD from your browser and paste it here.

Once you share the JD content by either method, I'll generate your interview prep right away.

---

## Workflow

### Step 1: Parse the JD

Read the JD carefully and extract:
- **Role title and seniority level** (engineer / senior / lead / manager, etc.)
- **Core technical requirements** (languages, frameworks, tools, platforms)
- **Primary responsibilities and scope of work**
- **Soft skills and behavioral signals** (communication, collaboration, ownership, cross-functional work, etc.)
- **Industry / company context** (B2B / B2C, company size, business model)
- **Repeated or emphasized keywords** — these signal what the interviewer cares about most

### Step 2: Parse the Resume (if provided)

- Identify experience and skills that strongly align with the JD
- Identify gaps — things the JD requires that the resume doesn't clearly address (likely probe points)
- Identify standout highlights that may spark interviewer curiosity (worth bringing up proactively)

### Step 3: Generate Three Question Banks

Produce the following three sections in order. Each question should include:
1. **The question**
2. **Why it will be asked** (which JD requirement it maps to)
3. **Suggested answer approach** (key points, structure, things to watch out for)

### Step 4: Save the Analysis to File

After generating the full output, save it as a Markdown file in a `jd_analysis/` folder under the current working directory.

**File naming convention:**
```
jd_analysis/YYYY-MM-DD_[company-name]_[role-title].md
```

- Use today's date in `YYYY-MM-DD` format
- Slugify the company name and role title (lowercase, spaces replaced with hyphens)
- Example: `jd_analysis/2026-04-27_gofreight_junior-ai-agent-engineer.md`

Create the `jd_analysis/` folder if it doesn't exist. After saving, tell the user:
> ✅ Analysis saved to `jd_analysis/2026-04-27_[company]_[role].md`

---

## Output Format

Use the following structure:

---

# Interview Prep: [Role Title]

## 📋 JD Summary
(2–4 sentences highlighting the 2–3 things this role values most)

---

## Part 1: JD-Targeted Questions
> High-probability questions extracted directly from the job requirements and responsibilities.

Format for each question:

**Q1: [Question]**
- 📌 Why it's asked: [Which JD requirement this maps to]
- 💡 Suggested approach: [Key points and structure, 3–5 bullet points]

(Generate 6–10 questions covering both technical and situational angles)

---

## Part 2: Universal Behavioral Questions
> Questions that appear in almost every interview regardless of role — prepare your answers in advance.

Select the 6–8 most relevant questions from `references/general-questions.md` and format them the same way.
Adjust the suggested approach based on the role's seniority level and company culture signals from the JD.

---

## Part 3: Personal Experience Deep-Dives ⚡ (requires resume)

If the user provided a resume:
> Based on your resume, here are the questions the interviewer is most likely to probe.

For each highlight or potential gap, generate 2–3 follow-up questions in the same format.
Label each as:
- 🔥 **High-risk probe**: Something on the resume that isn't fully explained — the interviewer will likely dig in
- ⭐ **Highlight to expand**: An impressive piece of experience worth bringing up proactively

If the user did not provide a resume, include this note instead:
> 💡 Share your resume or a brief background summary and I can generate questions tailored to your actual experience — with answer suggestions that use your own projects as examples.

---

## Prep Tips
(3–5 specific, actionable tips for this particular role — e.g., what kind of portfolio to prepare, concepts to brush up on, research to do before the interview)

---

## Output Language and Style

- Match the language the user is communicating in (English, Chinese, etc.)
- Questions should be specific and direct — avoid vague prompts like "Tell me about your technical background"
- Suggested approaches should be practical and structured — give concrete keywords and frameworks, not empty phrases like "demonstrate your ability"
- For technical questions, tie them directly to the tech stack mentioned in the JD wherever possible
