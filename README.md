# Frontier User Understanding Confidence Benchmark

**Author / Project Owner:** Kelsey Ontko

This is a reviewer-facing research artifact for evaluating whether frontier AI systems can use hidden user-state signals to drive the next meaningful conversational step.

The core question:

> Given the conversation so far, does the model have enough justified signal about the user's goal, trust posture, AI literacy, and risk context to continue the interaction responsibly?

The benchmark focuses on calibrated human understanding, not answer fluency. A fluent response can still be wrong if it over-assumes the user's goal, misses fragile trust, ignores low AI literacy, or personalizes before the evidence supports it.

## Why I Built This

I am interested in model evaluation for messy human interaction, not only clean task completion. In many real environments, users do not arrive as stable accounts with clear prompts and neatly stated goals. They may be indirect, skeptical, low-context, unsure how AI works, using shared devices, changing SIM cards, or disappearing before the system recovers.

This benchmark is a small, inspectable way to ask whether a model can build and revise a useful model of the person across turns.

## What This Repo Contains

- `BENCHMARK_METHOD.md` explains the turn-by-turn confidence method, including confidence, variance, contradiction retraction, predictive surprise, and dropoff risk.
- `docs/ARCHITECTURE_DIAGRAM.md` maps the benchmark pipeline and repo boundary.
- `evals/scenarios/fixtures/` contains 20 high-entropy scenario fixtures.
- `evals/scenarios/SCENARIO_INVENTORY.md` summarizes scenario intent and coverage.
- `outputs/scenario_batch_20/` contains generated JSON and Markdown traces for the 20 scenarios.
- `reports/scenario_batch_20_diagnostic.md` summarizes mismatch patterns and diagnostic findings.

## What Is Intentionally Not Included

This repo is the review artifact, not the full implementation repo.

The reference scorer implementation is not included here. The participant-facing field capture app is also not included here. Those pieces are separate from this job-facing package so the review surface stays focused on the benchmark method, scenario design, trace outputs, and diagnostic logic.

```mermaid
flowchart LR
    A["Benchmark review repo"] --> B["Method docs"]
    A --> C["Scenario fixtures"]
    A --> D["Generated traces"]
    A --> E["Diagnostic report"]

    F["Reference scorer implementation"] -. "not included" .-> A
    G["Field capture app"] -. "not included" .-> A
    G --> H["Future real interaction collection"]
    H --> I["Calibration data"]
    I -. "later analysis" .-> A
```

The purpose is to make the research idea easy to inspect without exposing operational code, deployment details, provider routing, API keys, or field-capture infrastructure.

## Hidden User-State Dimensions

The MVP tracks four starting dimensions:

1. `user_goal`
2. `trust_posture`
3. `ai_literacy_level`
4. `risk_adversarial_intent`

The benchmark also tracks `dropoff_risk` because early disengagement is part of the human-understanding problem. If a model mishandles uncertainty, the user may leave before the system ever has a chance to recover.

## What The Trace Shows

Each turn-level trace is meant to make the evaluation inspectable:

- what hidden user-state was inferred
- how confident the system was
- how uncertain that confidence remained
- what evidence moved the belief
- whether contradictions forced retraction
- whether the next user turn was surprising
- whether the system appeared ready for the next meaningful step

The important question is not “did the model sound good?” The question is “was the model's implied confidence about the user justified by the interaction evidence?”

## Why This Matters For Model Evaluation

Open-ended AI systems need more than task performance in clean environments. They need to build, revise, and act on uncertain beliefs about other agents. If the user side of an evaluation is too clean, too legible, or too culturally narrow, the benchmark can reward agents for performing well against the simulation rather than understanding people in the world.

This project is a starting point for making that failure mode visible.

## Suggested Review Path

1. Read `BENCHMARK_METHOD.md`.
2. Review `docs/ARCHITECTURE_DIAGRAM.md`.
3. Open `evals/scenarios/SCENARIO_INVENTORY.md`.
4. Inspect one fixture, for example `evals/scenarios/fixtures/07_vpn_detectability_probe.json`.
5. Compare it with `outputs/scenario_batch_20/scenario-07-vpn-detectability-probe.trace.md`.
6. Read `reports/scenario_batch_20_diagnostic.md` for current mismatch patterns.

## Current Status

This is an early benchmark package. The method and scenarios are intentionally inspectable so weaknesses can be found, challenged, and improved.
