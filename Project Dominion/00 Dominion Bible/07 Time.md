# Project Dominion
## Time

Version: 0.1.0

---

# Purpose

This document defines how time is represented, measured, and processed within the Dominion Engine.

All systems operate within a unified temporal framework.

Time is not a UI convenience.

Time is a core simulation constraint.

---

# Design Philosophy

Time in Project Dominion is not a series of turns.

Time is a continuous flow divided into discrete Simulation Cycles.

Each Cycle represents the passage of a fixed Time Step.

The world does not wait for the player.

The player observes and influences a world that is always moving forward.

---

# Core Principle

> Everything takes time. Nothing is instantaneous unless explicitly defined as such.

If a Process occurs, it must occupy one or more Simulation Cycles.

No action exists outside time.

---

# Time Structure

Time is divided into three layers:

```
Epoch
  ↓
Time Unit
  ↓
Simulation Cycle
```

---

## Epoch

An Epoch is a long historical era.

Epochs are not mechanically necessary but are used for:

• Scenario framing

• Technology grouping

• Historical flavor

Examples:

• Ancient Era  
• Medieval Era  
• Industrial Era  
• Modern Era  
• Space Era  

Epochs influence defaults but do not constrain mechanics.

---

## Time Unit

A Time Unit defines the length of one Simulation Cycle.

Supported Time Units:

• 1 Hour  
• 6 Hours  
• 1 Day  
• 1 Week  
• 2 Weeks  
• 1 Month *(default)*  
• 1 Quarter  
• 1 Year  

All Processes operate relative to the selected Time Unit.

Changing Time Unit does not change mechanics—only resolution granularity.

---

## Simulation Cycle

A Simulation Cycle is the atomic unit of simulation.

Every Cycle:

• Advances Time  
• Executes Simulation Loop  
• Updates all systems  
• Resolves all scheduled Processes  

A Cycle is not a "turn."

It is a snapshot of continuous world evolution.

---

# Time Granularity Rule

All Processes must declare:

• Minimum duration  
• Expected duration  
• Maximum duration (if variable)

Examples:

Construction of a Building:

• Minimum: 3 Cycles  
• Expected: 6 Cycles  
• Maximum: 12 Cycles  

Research Project:

• Minimum: 4 Cycles  
• Expected: 10 Cycles  
• Maximum: Variable  

Movement:

• Typically 1 Cycle per region traversal (adjusted by infrastructure)

No Process may complete instantly unless explicitly defined as “Instant Resolution.”

---

# Simultaneous Time

All systems advance simultaneously within each Cycle.

There is no sequential "waiting."

Instead:

• Economy progresses  
• Populations evolve  
• Diplomacy shifts  
• Logistics update  
• Military movements occur  

All within the same Cycle boundary.

Order is defined by the Simulation Loop, not by narrative sequence.

---

# Time Compression

Time may be accelerated or slowed for player convenience.

Common speeds:

• Pause (0x)  
• Slow (0.5x)  
• Normal (1x)  
• Fast (2x–5x)  
• Ultra (10x+)  

Time speed does not change simulation accuracy.

It only changes how many Cycles are processed per real-world second.

---

# Time Dependency Principle

Every system must declare its relationship to time:

• Immediate (same Cycle)  
• Short-term (1–5 Cycles)  
• Medium-term (6–20 Cycles)  
• Long-term (20+ Cycles)  

Nothing should exist outside this framework.

---

# Persistent Time Effects

Some effects persist across multiple Cycles.

Examples:

• War exhaustion  
• Infrastructure degradation  
• Economic inflation  
• Cultural change  
• Disease spread  
• Political instability  

These are not re-applied each Cycle.

They are continuously evolving states.

---

# Scheduled Actions

Many Processes do not resolve immediately.

Instead, they are scheduled.

Examples:

• Construction start → completion in future Cycle  
• Diplomatic treaty → activates after delay  
• Military deployment → arrives after travel time  
• Research breakthrough → completes after accumulation  

Scheduled Actions are stored in a global timeline queue.

---

# Time Locking Rule

Certain processes may "lock" entities for a duration.

Examples:

• Army engaged in battle  
• Factory under construction  
• Population migrating  
• Ship in transit  

While locked:

• They cannot perform conflicting actions  
• Their state continues to evolve  
• External systems may still affect them  

---

# Temporal Consistency

No system may bypass time.

Examples of forbidden behavior:

✗ Instant nationwide industrial change  
✗ Instant population migration  
✗ Instant construction completion  
✗ Retroactive event resolution  

If something changes state, it must pass through time.

---

# Causality Rule

All outcomes must respect temporal order.

Cause → Effect must follow Cycle progression.

Example:

Crop failure  
→ Food shortage  
→ Price increase  
→ Unrest  
→ Political response  

No effect may precede its cause within the same Cycle.

---

# Historical Accumulation

Each Cycle is recorded in the simulation history.

The world is not overwritten.

It is appended.

History includes:

• Economic state  
• Political state  
• Military state  
• Population state  
• Environmental state  

The Dominion Engine is therefore a **historical recorder**, not just a state machine.

---

# Time and Resolution Interaction

Time determines when resolution occurs.

The Resolution Engine determines how outcomes occur.

Example:

• Time defines when a battle happens  
• Resolution defines who wins it  

Both systems are required.

---

# Time Scale Elasticity Principle

While Time Units may change between campaigns:

The internal structure of Simulation Cycles must remain consistent.

Changing from:

• Monthly → Daily cycles  

does not alter mechanics.

It only increases resolution detail.

---

# Design Standards

Every system must define:

• How often it triggers per Cycle  
• How long it persists  
• What delays it introduces  
• What time dependencies it has  
• Whether it is interruptible  

If a system cannot be placed within the Time framework, it must be redesigned.

---

# Final Principle

Time is the constraint that gives meaning to all decisions.

Without time:

• Production is infinite  
• War is instant  
• Consequences are meaningless  

With time:

• Planning matters  
• Logistics matter  
• Strategy matters  
• History emerges  

Project Dominion does not simulate events.

It simulates what happens **between events**.