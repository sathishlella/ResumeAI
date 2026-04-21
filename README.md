# ResumeAI — ATS Resume Scanner & Optimizer

**Day 13 of 100 Days, 100 AI Agents**

ResumeAI scans your resume like an Applicant Tracking System would — scoring it across 6 dimensions, detecting missing sections, grading every bullet point, matching keywords against a job description, and telling you exactly what to fix. Zero backend, zero API keys, runs entirely in your browser.

## How It Works

A single agentic engine (`ResumeAgent`) processes your resume through 5 analysis passes:

1. **Section Detection** — Identifies 8 standard resume sections (Contact, Summary, Experience, Education, Skills, Projects, Certifications, Awards) and flags missing required ones
2. **Contact Extraction** — Checks for email, phone, LinkedIn, GitHub, and location in your header
3. **Bullet Grading** — Scores every bullet point on action verb strength, quantifiable metrics, specificity, length, and tech mentions. Generates rewrite suggestions for weak bullets
4. **Keyword Analysis** — Matches your resume against job description keywords (or general tech keywords). Shows found vs. missing keywords with match percentage
5. **Format & Content Audit** — Checks word count, bullet density, personal pronouns, buzzwords, date presence, column layout, and cliche phrases

## Scoring (6 Dimensions)

| Dimension | Weight | What It Measures |
|-----------|--------|------------------|
| Bullet Quality | 30% | Action verbs, metrics, specificity, tech mentions |
| Keyword Match | 25% | Resume-to-JD keyword overlap |
| Content | 20% | Pronoun usage, buzzwords, metric density, summary quality |
| Formatting | 10% | Word count, bullet count, date formats, layout |
| Sections | 10% | Required section coverage |
| Contact Info | 5% | Email, phone, LinkedIn, location presence |

## Quick Start

1. Open `public/index.html` in any browser
2. Paste your resume (or click "Try Sample" to see it in action)
3. Optionally paste a job description for targeted keyword analysis
4. Click "Scan Resume"

No server, no API key, no install. Just open and use.

## Features

- 6-dimension ATS scoring with letter grade (A/B/C/D)
- Section detection across 8 standard categories
- Per-bullet grading with rewrite suggestions
- Job description keyword matching
- URL tracker detection and formatting analysis
- Sensitive content and buzzword detection
- Entirely client-side — your resume never leaves your browser

## Tech Stack

- Vanilla HTML/CSS/JS (single file)
- Zero dependencies
- Zero backend
