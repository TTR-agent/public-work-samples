# Tyler Roessel Public Work Samples

This repository is a README-only public index for selected systems, agents, and workflow patterns.

Most implementation repositories are private. The goal here is to make the operating ideas legible without exposing private code, credentials, client data, internal workflows, or unfinished implementation details.

## GTM Infrastructure System

A public summary of a GTM operating layer for source intake, signal review, CRM handoff, and execution routing.

The pattern focuses on a practical question: what has to be true before AI systems can safely interact with revenue workflows?

Core ideas:

- Source intake from research, accounts, calls, messages, and market signals.
- Review surfaces that separate raw signal from approved action.
- CRM/account memory that preserves context without blind writes.
- Handoff rules for routing work across people, workflows, and systems.
- Human approval boundaries before sensitive actions.

## Opportunity Discovery System

A public summary of an opportunity discovery workflow.

The system shape is designed around turning fragmented market and company signals into reviewable opportunities.

Core ideas:

- Collect public company and market movement.
- Normalize noisy signals into a queue.
- Separate weak interest from qualified opportunity.
- Preserve source context for review.
- Route only useful opportunities into outbound, strategy, or partner workflows.

## Client Communications To CRM

A public summary of a workflow for converting client communication into structured CRM-ready account memory.

The pattern is not about replacing human judgment. It is about making follow-up, context, and ownership clearer after calls, emails, and internal notes.

Core ideas:

- Extract follow-ups and account changes from messy communication.
- Preserve source context before any CRM update.
- Separate drafts, suggestions, and approved writes.
- Make ownership and next steps visible.
- Reduce lost context between client conversations and CRM records.

## Company Chat Founder Brief

A public summary of a briefing workflow that turns noisy internal discussion into founder-facing updates.

Core ideas:

- Compress internal discussion into decisions, risks, blockers, and next steps.
- Make unresolved questions visible.
- Keep the output useful for review, not just summary.
- Preserve boundaries between private workspace history and public-facing artifacts.

## Signal Detector

A public summary of a signal-capture pattern for business opportunities and partnership monitoring.

Core ideas:

- Track public changes that may matter.
- Classify whether the signal deserves review.
- Avoid treating every update as equal.
- Turn changes into structured inputs for follow-up.

## Berkshire Thinking Agent

A public summary of a source-grounded decision-review agent.

Core ideas:

- Use source material to support structured judgment.
- Keep recommendations tied to evidence.
- Avoid open-ended prompting when a review frame is needed.
- Separate interpretation from action.

## Reusable Operating Skills

The following skills describe reusable operating patterns rather than public code:

- **Signal intake**: collect source changes, market movement, and account signals into a reviewable queue.
- **Source review**: turn source documents, links, and notes into grounded briefs with evidence boundaries.
- **CRM handoff**: convert messy client communication into structured CRM updates, follow-ups, and account memory.
- **Founder brief**: condense company chat and operating context into founder-ready briefs.
- **Decision review**: compare evidence, constraints, owners, and timing before recommending a next move.
- **Public archive**: organize selected public work without exposing raw private notes or operational material.

## What Is Not Included

This public repository intentionally excludes:

- Source code.
- Private client or company data.
- API keys, credentials, and environment files.
- Internal prompts or unfinished operating workflows.
- Sensitive implementation details.

The public layer is meant to show the architecture, judgment, and operating model. The code and private build systems remain private.
