# Docs style for the NATS docs

The `docs-style` skill sets the sentence rules. This file adds what only
this repository knows. CLAUDE.md covers code example tabs, `nats-example`
tags, NatsFlow and the build.

## What a page keeps

The sections differ by reader:

- `docs/concepts/` explains one idea to someone new to NATS.
- `tutorials/` walks a reader through one task they run as they read.
- `learn/` is the deep dives, one chapter per topic, for someone building
  or running a system.
- `docs-reference/` is hand-written reference.

Every page keeps the steps, config and commands a reader runs, and what
they should see. It links to Reference rather than listing every
parameter.

Don't hand-edit `reference_versioned_docs/`. It is generated from
`nats-server` and `jsm.go` source. Fix its prose in `tools/config-generator`
or `scripts/` and regenerate.

## Page shapes

| Kind | Shape |
|---|---|
| Concept | What it is, how it behaves, a "Try it yourself" block, next steps |
| Tutorial | "What you'll need", numbered `## Step N:` sections each with what the reader should see, "What you built", "Next" |
| Learn chapter index | Who this is for, a map of the chapter, prerequisites |
| Learn page | One heading per idea, "Pitfalls", "Next steps" |
| Learn where-next | The core model, where the details live, sibling deep dives, production checklist |

There is no fixed length. An edit that only restyles a page keeps its
length within about 10%.

## Headings

- Sentence case, no trailing period. Capitalize the first word and proper
  nouns (NATS, JetStream, Key-Value, Object Store). Code spans stay as
  written.
- A docs page's H1 uses an action verb.
- Learn and tutorial page titles keep their numbers ("1. Why a stream").

## Terms

| Use | For | Instead of |
|---|---|---|
| check | test that config or state is right | verify, validate, confirm. The TLS `verify` option keeps its name. |
| start | begin a process, connection or operation | begin, initiate, kick off |
| delete | a stream, consumer, bucket, key, object or message ceases to exist | erase, remove. `purge` is a different operation and keeps its name. |
| remove | take a server or peer out of a cluster, or a subscription off a connection | delete |
| server | a `nats-server` process | broker |
| subscriber | a core NATS client that receives on a subject | consumer. A consumer is a JetStream consumer. |
| leaf node | a server attached to another with a leafnode connection | leafnode, except as the `leafnodes` config key |

## Checks

- The linter flags `delete` and `remove` in one page as synonym rotation.
  The terms table keeps them apart, so that finding is expected where each
  names its own operation.
- `npm run typecheck` passes.
- `npm run build` passes. A broken link fails it.
- Code blocks, `nats-example` and `nats-flow` tags, imports, `Tabs`
  markup, admonitions and frontmatter `id`s are unchanged by a style edit.
