# ROKA

**ROKA** is an intent-transplanted command framework for controlling LLM agents and autonomous teams.

It starts from a simple premise:

> Observation belongs at the center.  
> Judgment belongs at the edge.  
> Intent must be replicated on both sides.

Modern agent systems often fail in one of two ways. If the central controller keeps deciding every step, the system becomes slow, brittle, and micromanaged. If each agent is given autonomy without enough context, the system drifts into local optimization. ROKA is designed to bridge that gap by turning high-level intent into structured, executable command packages.

## What ROKA Is

ROKA is a runtime and protocol layer for agent orchestration. It defines how a commander, supervisor, or central planner should delegate work to LLM agents without losing strategic alignment.

Each command carries three required layers:

- **Task**: what must be done
- **Purpose**: why it matters, including higher-level intent
- **Constraints**: what must not be violated

The default is not to prescribe the method. Agents are expected to choose methods locally, report deviations when assumptions change, and continue operating under a clear disconnect policy when the central controller is unavailable.

## Core Idea

ROKA treats delegation as intent transfer, not permission transfer.

Autonomy is only useful when the agent understands the objective, context, constraints, and acceptable boundaries of deviation. A well-controlled agent is not one that asks for approval at every step. It is one that can make the same judgment the commander would have made, given the local facts available at that moment.

## Design Principles

ROKA is built around five design rules:

1. Every command must include task, purpose, and constraints.
2. Central observation is allowed, but intervention is limited to constraint risk, assumption failure, or objective conflict.
3. Disconnection is the default condition; continuous communication is treated as a bonus.
4. After-action review evaluates the agent's judgment process, not only the final result.
5. Friction must be classified before treatment: information asymmetry and objective misalignment require different fixes.

## Why This Exists

LLM agent orchestration today often resembles either direct remote control or vague "do your best" autonomy. Both are weak command models.

ROKA proposes a third model:

- The center maintains broad observation and strategic intent.
- The edge maintains local judgment and execution.
- The command layer replicates intent, assumptions, constraints, and success criteria across both.

This makes the system more robust when tools fail, context changes, subtasks diverge, or agents must act without asking the user every time.

## Intended Use Cases

- LLM agent orchestration
- Multi-agent coding systems
- Research and analysis agents
- Human-in-the-loop automation
- Mission-style project execution
- Organizational command and delegation design

## Project Status

ROKA is currently an early-stage framework concept and runtime prototype.

The first implementation goal is to define:

- intent package schemas
- agent capability profiles
- deviation reports
- disconnect policies
- after-action review records
- supervisor intervention rules

## License

ROKA code is intended to be licensed under **AGPL-3.0-or-later**.

Framework documents, essays, and methodology materials are intended to be licensed under **CC BY-NC-SA 4.0**.

Commercial or proprietary licensing may be offered separately.
