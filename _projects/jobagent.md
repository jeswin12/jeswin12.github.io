---
order: 4
title: "JobAgent"
headline: "An AI agent that reads thousands of job posts and shows me the few worth opening"
summary: "It pulls remote jobs from public sources, rejects the ones that break my rules, scores the rest with an LLM and messages my phone. It never applies for me. That stays a human decision."
color: "#dde8f2"
text: "#0f2033"
accent: "#1f5fa8"

role: "Design, rules, testing. Code written with Claude"
dates: "Dec 2026 to now"
status: "Running on my laptop since December 2026"
stack: ["Python", "Gemini API", "Ollama", "Telegram", "SQLite", "158 automated tests"]
links:
  - label: "Code on GitHub"
    url: "https://github.com/jeswin12/JobAgent"

visual: phones
images:
  - file: "job-funnel.jpg"
    alt: "JobAgent dashboard: 12,529 jobs rejected in 10 days, with a chart from 12,588 seen to 59 that passed every check"
  - file: "job-list.jpg"
    alt: "JobAgent dashboard: scored jobs with labels such as verified and open to India"
  - file: "job-insights.jpg"
    alt: "JobAgent dashboard: only 1 in 213 jobs scanned was really open to someone in India"
note: "Dashboard prototype with real scan data, 9 to 19 Dec 2026. Company names hidden."
# These bars appear at the top of the case study text.
bars:
  title: "One real scan, 14 December 2026"
  items:
    - label: "Job posts read"
      percent: 100
      show: "2,264"
    - label: "New since the last scan"
      percent: 19.3
      show: "437"
    - label: "Passed every rule"
      percent: 0.6
      show: "2"
      strong: true
  note: "Since then I've added sources, and a scan now reads 5,000+ posts."
---

## The problem

Remote jobs that are really open to someone in India are rare, and job boards label them badly. Checking by hand took me about two hours a day, mostly spent on posts I could never have been hired for.

## What it does

It reads public job feeds and company career boards, applies my hard rules in plain code, checks the employer's own page, then has Gemini score what's left against my real experience. Strong matches arrive on Telegram. My daily search now takes about 15 minutes.

## Decisions that mattered

**Rules before AI.** Simple checks such as location, level and age run in code first. The model only sees jobs worth judging, which keeps the whole thing on a free plan, and every rejection has a reason I can read.

**The employer's page beats the job board.** In the first week it sent me a "remote" job that turned out to be on-site and over 30 days old. The board's label was wrong and the agent had believed it. Now it checks the employer's own page where it can.

**No auto-apply.** The agent finds, scores and drafts. I decide and I send.

## What still isn't solved

Many jobs can't be confirmed on the employer's site automatically. The agent marks those "not verified" and doesn't guess. Closing that gap is the next job.

## How it was built

I designed what it does and how it decides. Claude wrote the code, milestone by milestone. I set it up, ran it on real job sources, read the output and decided what to fix.
