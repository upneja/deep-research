# Deep Research

**Adversarial Multi-Agent Analysis Engine — A Claude Code Skill**

---

## The Problem

AI gives you one line of reasoning. It anchors early, hedges, and delivers a safe middle-ground answer. For hard questions — strategy, architecture, trade-offs — this is inadequate.

Reasoning models add inflection points to a single line. **Deep Research adds multiple lines.**

---

## What It Is

Deep Research is a Claude Code skill that parallelizes reasoning across genuinely distinct schools of thought, then stress-tests every conclusion through adversarial debate before delivering a layered executive brief.

It's the first implementation of a broader thesis: on a flat-rate AI subscription ($100–$200/mo), most subscribers don't come close to their token limits. The rational play is to trade compute for rigor. This skill does that deliberately — **luxury AI, not faster answers. Deeper ones.**

---

## The Two-Wave Engine

```
Question In
    │
    ▼
┌─────────────────────────────────┐
│  GATE: Score on 3 axes          │
│  Ambiguity / Consequence /      │
│  Breadth — need 2+ to fire      │
└──────────────┬──────────────────┘
               ▼
  "How hard? Light / Standard / Heavy"
               │
               ▼
  Propose N directions → User confirms
               │
      ═════════╪═════════
      WAVE 1  (parallel)
      ═════════╪═════════
               │
  [Advocate 1] [Advocate 2] ... [Advocate N]
   Go deep.    Go deep.         Go deep.
   No hedging. No hedging.      No hedging.
               │
      ═════════╪═════════
      WAVE 2  (parallel)
      ═════════╪═════════
               │
  [Critic 1]   [Critic 2]   ... [Critic N]
   Attack the  Attack the        Attack the
   advocate.   advocate.         advocate.
               │
               ▼
       ┌───────────────┐
       │  Orchestrator  │
       │  Synthesize    │
       │  what survived │
       └───────┬───────┘
               ▼
       ┌───────────────┐
       │ Meta-Steelman  │
       │ Attack the     │
       │ synthesis      │
       └───────┬───────┘
               ▼
       Layered Output
```

**Wave 1** launches N advocate agents simultaneously. Each receives the question and one assigned lens — a genuinely distinct school of thought (not a variation on the same idea). They build the strongest possible case from that perspective.

**Wave 2** launches N critic agents simultaneously. Each receives a Wave 1 advocate's full output and attacks it — structural flaws, weakest assumptions, hidden costs, failure modes. Critics engage with real arguments, not strawmen, because they run after Wave 1 completes.

**Orchestrator** reads all N advocate/critic pairs. It finds arguments that survived intact, arguments that got damaged, unexpected convergences, and synthesizes a position.

**Meta-Steelman** attacks the synthesis — what the orchestrator underweighted, biases introduced in synthesis, whether the conclusion is actually supported. The check on the check.

---

## The GATE Scoring System

Every incoming question is scored on three binary axes before Deep Research fires:

| Axis | Measures | Scores 1 if... |
|------|----------|----------------|
| **Ambiguity** | Multiple valid interpretations exist | "Should we use X?" not "How do I install X?" |
| **Consequence** | High cost to getting it wrong | Architecture, strategy, hiring, trade-offs |
| **Breadth** | Genuinely distinct schools of thought | Design philosophy, tooling choices, business |

**Activation threshold: 2 or more axes score 1.**

When gating fires, the skill asks: *"This looks like it'd benefit from deep research. How hard should I go?"* The user picks intensity — or declines, and the skill stands down immediately.

---

## Agent Scale by Intensity

| Intensity | Directions | Advocates | Critics | Orchestrator | Meta-Steelman | Total Agents |
|-----------|-----------|-----------|---------|-------------|---------------|-------------|
| **Light** | 3 | 3 | 3 | 1 | 1 | **8** |
| **Standard** | 5 | 5 | 5 | 1 | 1 | **12** |
| **Heavy** | 8+ | 8+ | 8+ | 1 | 1 | **18+** |

---

## Output Layers

You read as deep as you need. Stop whenever you've heard enough.

1. **Verdict** — 3 lines. The position. Act on this alone if it's clear.
2. **Surviving Arguments** — What held up under attack and why. One paragraph each.
3. **Killed Arguments** — What was considered and dismantled. One line each.
4. **Meta-Critique** — What might be wrong with the conclusion itself.
5. **Raw Debates** — Full advocate/critic exchanges, available on request.

---

## When to Use It

**Use Deep Research when:**
- The question involves meaningful trade-offs with no obvious right answer
- Getting it wrong has real downstream cost (architecture decisions, strategy, hiring)
- Multiple disciplines or schools of thought bear on the answer
- You want to stress-test a position you already hold

**Do not use it for:**
- Simple factual questions ("how do I install X")
- Tasks where speed matters more than depth
- Questions with a clear correct answer (gating will prevent it from firing)

---

## Design Principles

**Steelmanning is non-negotiable.** Every layer gets adversarial review. Remove it from any layer and the whole system degrades — you're back to theater, not analysis.

**Directions are lenses, not options.** Each advocate explores from a genuinely different school of thought. "Operational complexity" and "team autonomy" are lenses; "microservices vs. monolith" restated two ways are not.

**Critics must engage with the actual argument.** Wave 2 runs after Wave 1 completes. Critics read real advocate output — they can't attack strawmen. This is the structural choice that makes the adversarial design work.

**Output respects the reader.** A decision-maker who's heard enough in the TL;DR won't be swayed by more detail. The layered output lets them stop at their depth. The skill serves information; the user makes the call.

**Parallel execution = no time penalty.** N agents exploring simultaneously takes the same wall-clock time as 1 agent. You're buying depth, not waiting for it.

---

## Architecture

```
deep-research/
│
├── skill.md              # Claude Code skill definition
│   ├── Trigger logic     # GATE scoring + intensity prompt
│   ├── Direction proposal
│   ├── Wave 1 dispatch   # Parallel advocate agents
│   ├── Wave 2 dispatch   # Parallel critic agents
│   ├── Orchestrator      # Synthesis of surviving arguments
│   └── Meta-Steelman     # Final adversarial check
│
└── agents/
    ├── advocate.md       # Advocate agent system prompt
    ├── critic.md         # Critic agent system prompt
    ├── orchestrator.md   # Synthesis agent system prompt
    └── meta-steelman.md  # Final attack agent system prompt
```

The skill lives at `~/.claude/skills/deep-research/` for personal use within Claude Code.

---

## Stack

- **Runtime:** Claude Code (personal skills, `~/.claude/skills/`)
- **Execution model:** Multi-agent parallel dispatch via Claude Code agent framework
- **AI:** Anthropic Claude — Sonnet for advocates/critics, Opus for orchestrator/meta-steelman
- **Prompt engineering:** Adversarial steelmanning, parallel decomposition, layered output synthesis

---

## Status

Under active development. Design spec complete. Skill implementation in progress.

---

*Built with Claude Code.*
