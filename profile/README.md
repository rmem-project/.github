# rmem-project

**rmem** is an open project-memory ecosystem for developers, teams, and AI agents.

It is designed to help software projects preserve context, decisions, rules, research, plans, and operational knowledge in a form that can be read, maintained, and reused by both humans and automated assistants.

The project is currently in active development, so public APIs, package names, repository boundaries, and implementation details may still change.

## What is rmem?

rmem is a project-oriented memory system.

Its core idea is simple: important project knowledge should not live only in chat history, issue comments, private notes, or someone's increasingly heroic memory. It should be stored close to the project, structured enough to be useful, and simple enough to remain maintainable.

rmem aims to provide a shared memory layer for:

* long-term project context;
* architectural and product decisions;
* rules and conventions for contributors;
* task history and implementation notes;
* research summaries and technical findings;
* agent-readable instructions and workflows;
* human-readable project documentation.

In other words, rmem tries to make project knowledge durable instead of letting it evaporate after every meeting, chat session, or late-night debugging ritual.

## Why this exists

Modern software development increasingly involves AI agents, coding assistants, and short-lived work sessions. These tools can be powerful, but they often lose context, repeat old analysis, ignore previous decisions, or rediscover the same problems again and again.

That is not intelligence. That is just expensive amnesia with syntax highlighting.

rmem exists to give projects a persistent memory layer that helps humans and agents work from the same context.

The goal is not to replace documentation, issue trackers, or source code. The goal is to connect the missing layer between them: the operational memory of the project.

## Project goals

rmem is being developed around several guiding goals:

* **Human-readable first**
  Project memory should be understandable without a special database, closed platform, or magical dashboard.

* **Agent-friendly by design**
  AI agents should be able to discover, read, update, and use project memory reliably during real work.

* **Project-local and portable**
  Memory should belong to the project and remain usable across tools, editors, agents, and environments.

* **Structured, but not over-engineered**
  The system should support organization and retrieval without turning every note into a bureaucratic artifact, because humanity has suffered enough.

* **Long-term maintainability**
  The memory should help projects survive weeks, months, and years of changes, not just the next prompt.

* **Open ecosystem**
  rmem is intended to grow as a set of compatible tools, conventions, integrations, and documentation.

## What may live in this organization

This GitHub organization may contain repositories related to the rmem ecosystem, such as:

* core project-memory specifications;
* command-line tools;
* documentation and methodology;
* parser and format-related libraries;
* agent integration templates;
* examples and reference projects;
* experimental tools and research.

The exact structure is intentionally not frozen yet. rmem is still evolving, and premature structure is how projects become archaeological sites before they even ship.

## Current status

rmem is in active development.

At this stage, the project should be treated as experimental and evolving. Concepts, names, formats, and workflows may change as the system is tested on real projects and refined through practical use.

Early feedback, experiments, and thoughtful discussion are welcome, but stability should not be assumed yet.

## Intended audience

rmem is aimed at:

* developers building long-lived software projects;
* small teams working with AI-assisted development;
* maintainers who need better project continuity;
* technical writers and architects documenting project decisions;
* AI agent workflows that need persistent project context;
* anyone tired of explaining the same project background for the seventeenth time.

## Philosophy

A software project is more than its source code.

It also contains decisions, trade-offs, mistakes, conventions, constraints, plans, and accumulated reasoning. Most of that knowledge is fragile. It gets scattered across chats, tickets, meetings, comments, and memory.

rmem treats that knowledge as a first-class part of the project.

The ambition is not to create a heavy knowledge-management platform. The ambition is to make project memory practical, portable, and useful during everyday development.

## License

Licensing may vary by repository. See the license file in each repository for details.

## About the name

**rmem** stands for project memory built around durable, reusable context.

The project is developed under the **rmem-project** organization as an open ecosystem for memory-aware development workflows.
