# Vinit

I have been building software for more than 15 years, most of it in Java on systems where latency and correctness are the requirement rather than a goal. My current work is AI systems a business can audit: answers that cite their sources, strict separation of each customer's data, and models that can be replaced without rewriting the application around them.

## Current work

**[ai-solution-accelerator](https://github.com/vinit-dev-repo/ai-solution-accelerator)**: a Python framework of reusable, tested modules for building governed AI assistants. Every external dependency (model, vector store, identity) sits behind a port with a conformance suite, so a provider is a configuration choice. It runs three ways from the same code: fully offline, live against Claude or OpenAI, and on PostgreSQL with pgvector. The public repository is a showcase; the full source is private.

**LearnAIConcepts**: a tutorial programme with one rule, that every command is run before it is published. The code extracted from the certified chapters is public:

- [awsbook](https://github.com/vinit-dev-repo/awsbook): AWS, 117 chapters, each service built in the Console, with the CLI and as a CloudFormation template.
- [kubebook](https://github.com/vinit-dev-repo/kubebook): Kubernetes, 48 chapters, run in order on kind on both Windows and Ubuntu.
- [pythonbook](https://github.com/vinit-dev-repo/pythonbook): Python, from the language itself through diagnostics, databases and web applications to practice projects.

**[exit-trading](https://github.com/vinit-dev-repo/exit-trading)**: a Spring Boot 3 console that schedules and places orders across managed accounts in fixed auction windows. Requests are built ahead of the window and dispatched on a high-resolution timer, and every execution, failure and admin action is written to an audit trail.

## How I work

- Contracts first. An interface and its conformance tests exist before the second implementation does.
- A design is not finished until its failure modes are written down: what stops the flow, what is refused, what is logged.
- Nothing is called done until it has been run. Tests, type checks and the documented commands all execute in CI.
- Diagrams are generated from source and checked in CI, so they cannot drift from the code.

## Stack

| Area | Tools |
|---|---|
| Languages | Java, Python, TypeScript, SQL |
| Back end | Spring Boot, low-latency order handling, PostgreSQL |
| AI | RAG with citations, guardrails and policy hooks, evals, Claude and OpenAI APIs, pgvector |
| Cloud and platform | AWS, Kubernetes, Docker, GitHub Actions |
