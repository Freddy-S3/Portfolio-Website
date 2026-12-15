# LinkedIn paste sheet

Generated from `resume/resume/*.tex`. Do not edit by hand - rerun `py tools/resume_export.py`.
Character counts against LinkedIn's limits are noted inline.

## Headline

```
Senior Full Stack Software Engineer | Applied AI & Agent Harness Engineering
```
  <!-- 76 / 220 chars - OK -->

## About

```
Software engineer with 7+ years building production systems. I taught myself software engineering, cloud architecture, and AI, and I keep learning by building. My latest project is a working AI software factory that takes queued tasks through automated checks to pull request handoff. I went from roughly 2 development tasks a week to 10 without a drop in code quality.
```
  <!-- 369 / 2600 chars - OK -->

## Experience

### Senior Full Stack Software Engineer | Applied AI & Agent Harness Engineering - Morningstar

Toronto, Canada | 2025-01 to Present

```
- Designated lead for a production AI software factory workflow that increased developer story point output 5× without increasing bug incidents. Coached five senior and two principal engineers to adopt it as their default workflow.
- Won a company-wide hackathon against 50 other participants with a text-to-speech prototype. Led it into production, owning the .NET services on Amazon Bedrock and Polly and the Vue interface for audio, transcripts, and smart summaries.
- Cut monthly AI token use by about 67% while maintaining code quality by tuning model selection and reasoning settings.
- Built an AI agent orchestrator that guides coding tasks, pauses for human review at planning and QA, and drafts wiki documentation at closeout.
- Built three automated Playwright test suites covering smoke, unit, and integration tests.
- Drove Model Context Protocol (MCP) server architecture from proposal to production as the technical subject matter expert.
```
  <!-- 953 / 2000 chars - OK -->

### Software Engineer - Santoku Corporation / Rimm.ai

Toronto, Canada | 2019-08 to 2025-01

```
- Led the rearchitecture of a monolithic on-premises application into AWS microservices on Docker and Kubernetes.
- Owned custom haptic VR training systems for enterprise clients end-to-end as primary technical decision-maker.
```
  <!-- 226 / 2000 chars - OK -->

### English Language Teacher - Japan Exchange Teaching (JET) Program

Tokyo, Japan | 2018-08 to 2019-08

```
- Taught 1,500+ elementary and middle school students in Japan and adapted lessons using self-taught Japanese (JLPT N2).
```
  <!-- 120 / 2000 chars - OK -->

## Skills

LinkedIn allows 50 skills. Add in this order - the first three show on your profile.

1. AI Software Factories
2. Agent Harness Engineering
3. LLM Orchestration
4. Amazon Bedrock
5. Model Context Protocol
6. Prompt Engineering
7. Python
8. Go
9. Java
10. C#
11. TypeScript
12. JavaScript
13. SQL
14. PowerShell
15. Bash
16. Gremlin
17. Microservices
18. Distributed Systems
19. REST
20. GraphQL
21. .NET
22. Spring Boot
23. Vue 3
24. Test Automation
25. Tableau
26. Graph Databases
27. AWS
28. GCP
29. Docker
30. Kubernetes
31. Terraform
32. CI/CD
33. IaC

## Licenses & certifications

- **AWS Certified Machine Learning Engineer - Associate** - AWS Training and Certification, issued 2026
- **Google Cloud Certified: Professional Cloud Architect** - Google Cloud Certification, issued 2024
- **AWS Certified Solutions Architect - Professional** - AWS Training and Certification, issued 2023

## Education

- **McMaster University** - Bachelor of Honors Science - Kinesiology
  - Hamilton, Canada | 2014-09 to 2018-04

## Projects

- **AI Software Factory & Agent Harness** (https://github.com/Freddy-S3/agent-agnostic-harness)
  - Built a working AI software factory on a provider-neutral harness for Claude Code, GitHub Copilot, and Codex.
  - Takes queued tasks through implementation and automated checks to pull request handoff, with isolated Git worktrees and checkpoints for recovery.
  - Built a replay evaluator that reruns representative tasks and records whether each run met its expected outcome and how long it took.
- **Portfolio Site & Resume Pipeline** (https://freddyshaikh.com)
  - Single-source-of-truth pipeline: Python generators cascade one LaTeX source into the site, the PDF, and ATS / JSON Resume / LinkedIn exports, CI-verified with Playwright.
