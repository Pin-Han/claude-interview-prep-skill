# 🎯 Interview Prep Skill for Claude

A Claude Skill that analyzes a job description (JD) and generates targeted interview questions with suggested answers — so you can walk into any interview prepared.

## What It Does

Give Claude a JD and it will produce:

1. **JD-Targeted Questions** — High-probability questions extracted from the job requirements, each with a suggested answer framework
2. **Universal Behavioral Questions** — Classic questions like "Why are you leaving?", career goals, conflict resolution, etc., with answer structure guidance
3. **Personal Experience Deep-Dives** ⚡ — If you provide your resume, Claude cross-references it with the JD to surface questions the interviewer is most likely to probe, with personalized answer suggestions

## Installation

### Option 1: Manual install

1. Clone or download this repo
2. Place the `interview-prep/` folder in your Claude skills directory
3. Restart Claude

## Usage

After installing, tell Claude:

```
Help me prepare for this interview: [paste JD link or text]
```

To unlock personalized deep-dive questions, also include your resume:

```
Help me prepare for this interview.

JD: [paste JD here]

My background: [paste your resume or a short summary of your experience, tech stack, and key projects]
```

## Inputs

| Input | Required |
|-------|----------|
| JD link or text | ✅ Required |
| Resume / background summary | 🔶 Optional — but strongly recommended for personalized questions |

## Sample Output

```
# Interview Prep: Senior Backend Engineer @ Acme Corp

## 📋 JD Summary
This role prioritizes distributed systems design, hands-on Go experience,
and strong cross-functional collaboration...

## Part 1: JD-Targeted Questions
Q1: Walk me through the most complex distributed system you've designed.
What were the biggest challenges?
- 📌 Why it's asked: JD explicitly requires distributed systems experience
- 💡 Suggested approach: Cover system scale, your decision rationale, trade-offs made...

## Part 2: Universal Behavioral Questions
...

## Part 3: Personal Experience Deep-Dives ⚡
🔥 High-risk probe: Your resume mentions leading a system migration —
the interviewer will likely dig into...
⭐ Highlight to expand: Your SDK work is unusual — consider bringing this up proactively...
```

## Repository Structure

```
interview-prep/
├── SKILL.md                      # Skill instructions for Claude
└── references/
    └── general-questions.md      # Curated library of universal interview questions
```

## License

MIT
