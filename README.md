# Vinit

I have been building software for more than 16 years, most of it in Java on systems where latency and correctness are the requirement rather than a goal. My current work is AI systems a business can audit: answers that cite their sources, strict separation of each customer's data, and models that can be replaced without rewriting the application around them.

## Current work

**[ai-solution-accelerator](https://github.com/vinit-dev-repo/ai-solution-accelerator)**: a Python framework of reusable, tested modules for building governed AI assistants. Every external dependency (model, vector store, identity) sits behind a port with a conformance suite, so a provider is a configuration choice. It runs three ways from the same code: fully offline, live against Claude or OpenAI, and on PostgreSQL with pgvector. The public repository is a showcase; the full source is private.

**[codemap](https://github.com/vinit-dev-repo/codemap-showcase)**: a prototype that reads a program and draws it as a map, lets a person ask for a change on that map, and then checks what an AI coding agent really changed: it rebuilds, runs the tests, starts the application and reports who can reach each address. Nothing is accepted without a person's decision.

**[CareerForge](https://github.com/vinit-dev-repo/careerforge)**: a resume workspace on Spring Boot 4, Spring AI and React. Every AI suggestion is checked against the user's own profile before it is shown, so the tool cannot invent experience, and nothing changes until the user accepts it.

**[JobNomi](https://github.com/vinit-dev-repo/jobnomi)**: a job portal on Spring Boot where every listing carries its source. Roles from an employer's own board publish automatically, relayed listings wait for a reviewer, and nothing is shown once it is 90 days old.

**[OopsToAha](https://github.com/vinit-dev-repo/oopstoaha)**: a gamified learning portal on Spring Boot and Next.js, built so that progress cannot be inflated: reading time is measured on the server, and each lesson and flashcard answer pays once.

**[TradeSage](https://github.com/vinit-dev-repo/tradesage)**: a local research and labelling tool for Indian equities on FastAPI and PostgreSQL: a chart, a screener that combines conditions across groups, and a bar-by-bar replay with the later bars hidden. It runs on one machine and places no orders.

Each of these is a public showcase of a private codebase: diagrams drawn from the code, sample modules with their tests, and a plain account of what is built and what is not.

**[AI in One Picture](https://github.com/vinit-dev-repo/ai-in-one-picture)**: nine visual, runnable cheat sheets that go from Python to AI agents, by way of maths, statistics, machine learning, deep learning, computer vision, NLP and generative AI. Each sheet is taught as a story in which every request needs exactly one new idea, worked by hand with small numbers before it becomes code. Open source under the MIT licence, and every notebook opens in Colab.

**LearnAIConcepts**: a tutorial programme with one rule, that every command is run before it is published. Three books so far, kept in a private repository while they are being written:

- AWS, 117 chapters, each service built in the Console, with the CLI and as a CloudFormation template.
- Kubernetes, 48 chapters, run in order on kind on both Windows and Ubuntu.
- Python, from the language itself through diagnostics, databases and web applications to practice projects.

## How I work

- Contracts first. An interface and its conformance tests exist before the second implementation does.
- A design is not finished until its failure modes are written down: what stops the flow, what is refused, what is logged.
- Nothing is called done until it has been run. Tests, type checks and the documented commands all execute in CI.
- Diagrams are generated from source and checked in CI, so they cannot drift from the code.

## Stack

| Area | Tools |
|---|---|
| Languages | Java, Python, TypeScript, SQL |
| Back end | Spring Boot, Spring Security, Spring Modulith, FastAPI, Flyway, PostgreSQL, Redis |
| Front end | React, Next.js, Vite |
| AI | RAG with citations, evidence checks on model output, guardrails and policy hooks, evals, Spring AI, Claude and OpenAI APIs, pgvector |
| Cloud and platform | AWS, Kubernetes, Docker, GitHub Actions |
