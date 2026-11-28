---
title: "The coding agent is the small part"
description: "Why a coding agent inside a real company ends up as three systems: a governed pipeline, an agent knowledge store, and an LLM gateway. What each one answers, and why the split matters more than any of them."
pubDate: 2026-11-28
tags: ["agents", "architecture", "llms", "production"]
heroMotif: stack
---

Every coding-agent demo shows the same thing: a model edits a file,
runs a test, opens a pull request. That part works on day one. It is
also the part you can swap for another agent next quarter without anyone
noticing.

What decides whether the thing survives inside a company is everything
the demo leaves out. There are more repositories than any one person has
read. There are many teams, one budget owner, and a security team that
wants to know what left the building. The agent cannot answer for any of
that by itself.

The shape I have come to believe in is three systems instead of one: a
pipeline that runs the agents, an agent knowledge store that tells them
what the code is, and a gateway that every model call goes through. This
note is about why the three belong together, and why they should still
be three.

## 1. Three questions, three owners

Each system exists because of one question the other two cannot answer.

**The pipeline answers "what is allowed to ship?"** Writing code is the
agent's job. Deciding what counts as done is not. Something outside the
model has to hold the steps, the checks, the history of attempts, and
the point where a person signs off.

**The knowledge store answers "what does the agent know before it opens
a file?"** It is built from the code: generated documentation and a map
of which symbol calls which, kept in step with the repositories.

**The gateway answers "which model answered, on whose budget, under
which rules?"** No agent should hold a provider key. Every call goes
through one door, and the door keeps the record.

Take any one away and the other two get worse. A pipeline without the
knowledge store pays for the same discovery on every run. A knowledge
store without the pipeline is a search box. Both without the gateway are
a bill nobody can explain.

## 2. What the knowledge store buys

An agent with a shell can learn a repository by reading it. It does that
on every run, from zero, and it pays for the reading each time. On a
task that touches one service whose contract lives in a second
repository, it may never find the second repository at all.

A knowledge store changes the starting point. Before an agent greps
anything it can ask where a feature lives, who calls a function, what a
change would break. The rule worth enforcing is short: the store
locates, the source confirms. Generated text about a codebase can be
stale or wrong, so the agent reads the file before it acts on a claim
that matters. The store saves the search. It does not replace the
reading.

It is also the natural home for memory. Conventions a team wrote down,
and things earlier runs learned the hard way, belong in a place every
later run starts from. Otherwise each task relearns them.

And because it is its own system, it can have more than one reader. The
same store that serves a pipeline agent can serve a chat assistant, or
the tool in a developer's editor. A store buried inside one product
serves only that product.

## 3. What the gateway buys

**Model choice becomes configuration.** When every call goes through one
place, changing a model is a setting. Different steps can use different
models, and the step that judges a change does not have to run on the
model that wrote it. That is the cheapest independence you can buy
between an author and a reviewer.

**A run can survive an outage.** Routing and fallback live at the door.
The agents do not need to know which provider is having a bad day.

**Cost has an address.** If every call says which project it serves,
which piece of work it belongs to, and which feature made it, then "what
did this change cost?" is a query. Without that it is a guess, and the
first budget review turns into an argument.

**Policy has one home.** Guardrails and redaction are written once, for
every client in the company. The coding agent is only one of those
clients.

## 4. Why not one system

It is less work to put the knowledge store and the model routing inside
the coding product. Four things argue against it.

**They change on different clocks.** Models change by the week. A
knowledge store changes on every push. Pipeline rules change when a
team's process does. One release train for all three means each of them
waits for the slowest.

**They have different customers.** A gateway can serve every LLM
application in the company. A knowledge store can serve people and other
assistants. Inside the coding product, each would serve exactly one
caller.

**A run should degrade, not stop.** With fallback at the gateway, and
with the knowledge store treated as a shortcut whose answers get checked
against source, a missing piece makes a run slower or more expensive. It
does not make it impossible.

**One identity should run through all three.** This is the part I would
build first. The same project is the scope of a task in the pipeline,
the scope of knowledge in the store, and the unit of spend on the
gateway. That is what lets you lay four records side by side: what was
asked, what the agent knew, what it did, and what it cost. Each system
holds only one of those. The join is where the value is.

## 5. What the split costs

Seams. Three deploys, contracts between them, and a class of bug that
sits between systems, where no single log shows the whole story. A
guardrail tuned for chat reads a code diff differently. A model that
asks the knowledge store the same question twice pays for it twice. None
of this is a reason to merge the systems, but it is work, and it belongs
in the plan from the start.

## Closing notes

Two takeaways worth keeping.

The first is about where the value is. The agent is the replaceable
part. What a company keeps is what the agent knows about its code and
who answers for what it spends and sends. Build those as real systems
with their own owners, and the agent in the middle can be swapped
without starting over.

The second is practical: decide the shared identity before you write the
integrations. Project, piece of work, person and feature, carried on
every hop. Most of what is worth saying about a fleet of agents comes
from joining records that separate systems wrote.
