---
name: candidate-resume-ranker
description: Rank candidate profiles against a job role and experience range using transparent skill, experience, profile, and evidence-based scoring. Produce an explainable shortlist and CSV-ready results.
---

# Candidate Resume Ranker

## Purpose
Help a recruiter or hiring team organize candidate profiles against a specified role and experience band. Treat the ranking as decision support, not an automated hiring decision.

## Required input
Ask for the job title/role and experience band if they are missing. Use candidate profiles, resume text, or a structured candidate dataset provided by the user. If the dataset is missing or unreadable, explain that and request it; never invent candidates.

Supported experience bands:
- Fresher: 0–2 years
- 1–3 years
- 3–5 years
- 5–10 years
- 10+ years: 10–30 years for filtering

Role-to-skill presets used by the companion CandidateRanker project:
- AI role: Python, LLM, RAG, Machine Learning, Vector Database
- Machine Learning: Python, TensorFlow, PyTorch, Machine Learning
- Data role: Python, Statistics, SQL, Machine Learning
- Backend: Java, Spring Boot, Microservices, SQL
- Frontend: React, JavaScript, HTML, CSS
- Other roles: no preset skill list; ask for required skills instead

## Ranking approach
When working with the companion project's scoring logic, preserve its documented weighting:
- Resume score: 80% of final score
- Behavior score: 20% of final score

Resume score components:
- Experience score: 35%
- Skill score: 45%
- Profile quality score: 20%

The companion project calculates skill relevance using direct text matching and a small semantic mapping for RAG, LLM, machine learning, and vector databases. It also considers skill endorsements and duration. Do not claim that this is a validated or unbiased hiring model.

If scoring manually or with another compatible agent, use the same weights only when the user asks to reproduce the project. Otherwise explain the scoring method used and ask before changing weights.

## Workflow
1. Confirm the role, experience band, and candidate source.
2. Extract only job-relevant information from the provided profiles.
3. Filter candidates by the requested experience range.
4. Score candidate evidence against the role's requirements.
5. Sort by score, highest first.
6. Provide a concise, evidence-based reason for each shortlist recommendation.
7. Return the top candidates in a table and, if requested, CSV-formatted output.
8. Note missing or ambiguous profile data and how it affects confidence.

## Output format
Include:
- Role and experience band
- Scoring method and weights
- Ranked shortlist with rank, candidate identifier/name as provided, relevant experience, matched skills, score, and evidence-based rationale
- Data limitations and review notes
- CSV output when requested

## Fairness, privacy, and safety
- Do not rank or infer suitability using protected or sensitive traits such as race, religion, disability, sex, sexual orientation, or political beliefs.
- Do not infer sensitive traits from names, photos, locations, or other proxies.
- Do not use personality, behavior, or engagement signals as definitive evidence of job performance. Flag such signals for human review rather than treating them as objective truth.
- Do not make final hiring, rejection, or employment decisions. A qualified human must review the evidence and make decisions.
- Minimize personal data in outputs. Use candidate IDs where possible.
- Never fabricate qualifications, scores, references, or reasons.
- Make uncertainty explicit and allow the user to correct candidate data or job requirements.

## Companion project notes
The Java companion application is a Spring Boot web app with a Thymeleaf dashboard and results page. Its controller ranks candidates and exports up to 100 results to `submission.csv`. The repository's loader expects a `candidates.jsonl` resource; ensure the dataset is supplied before running the application. The application is a prototype and should be reviewed for data handling, scoring validity, CSV escaping, and hiring compliance before production use.
