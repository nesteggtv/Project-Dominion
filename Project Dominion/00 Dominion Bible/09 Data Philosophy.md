# Project Dominion
## Data Philosophy

Version: 0.1.0

---

# Purpose

This document defines how information is represented, stored, referenced, and evolved within the Dominion Engine.

All Entities, Attributes, Relationships, and Processes ultimately exist as data.

If World Structure defines what exists in the simulation, Data Philosophy defines how that existence is encoded.

---

# Design Philosophy

The Dominion Engine is not a script-driven system.

It is a **state-driven simulation system**.

All gameplay emerges from changes in structured data over time.

The engine does not “run events.”

It **updates state graphs**.

---

# Core Principle

> The simulation is data. The data is the simulation.

There is no separation between “game logic” and “game world.”

Logic is applied through structured transformation of data.

---

# Data as State, Not Script

The Dominion Engine does NOT store:

• Event chains  
• Hard-coded narratives  
• Scripted outcomes  
• Fixed storylines  

Instead, it stores:

• Entities  
• Attributes  
• Relationships  
• Processes  
• History Snapshots  

Everything is derived from state transitions.

---

# Immutable History Principle

All past states are immutable.

Once a Simulation Cycle is completed:

• Its state is locked  
• It cannot be edited  
• It becomes part of historical record  

This ensures:

• Auditability  
• Replayability  
• Debugging  
• Narrative reconstruction  

The past cannot change.

Only the present evolves.

---

# State Model

The Dominion World exists as a series of snapshots:

```
State(t0) → State(t1) → State(t2) → State(t3)
```

Each State contains:

• Entity definitions  
• Attribute values  
• Relationship graphs  
• Active Processes  
• Historical metadata  

Each Simulation Cycle produces exactly one new State.

---

# Delta Over Full State Principle

The engine should store changes, not full duplication.

Two representations exist:

---

## Full State Snapshot

A complete representation of the world at a given Cycle.

Used for:

• Save files  
• Debugging  
• Major version transitions  

---

## Delta State (Preferred)

Only changes from previous Cycle are stored.

Examples:

• Population +2%  
• Factory Output -10%  
• New Trade Agreement created  
• War declared  

Deltas are applied to reconstruct state.

---

# Entity Identity System

Every Entity has a permanent unique identifier.

Format:

```
TYPE-REGION-SEQUENTIAL-ID
```

Examples:

• PROV-NA-00124  
• POP-URB-00981  
• BLD-IND-00033  
• NAT-FR-00001  

IDs are never reused.

Even if an Entity is destroyed, its ID remains historically valid.

---

# Entity Persistence Rule

Entities exist independently of gameplay sessions.

An Entity may:

• Persist across Cycles  
• Be modified over time  
• Be destroyed  
• Be archived  

But it is never “deleted” from history.

---

# Attribute Storage Model

Attributes are stored as typed values attached to Entities.

Supported types:

• Integer  
• Float  
• Boolean  
• String  
• Enum  
• Vector (for multi-dimensional values)  
• Reference (Entity pointer)  
• List (of any type above)  

No untyped data is allowed.

---

# Relationship Storage Model

Relationships are stored as first-class records.

Each Relationship contains:

• Source Entity  
• Target Entity  
• Relationship Type  
• Attributes (optional)  
• Start Time  
• End Time (nullable)  

Relationships are time-bound unless explicitly permanent.

---

# Temporal Data Binding

All data must be time-aware.

Every record must define:

• Created At Cycle  
• Last Modified Cycle  
• Active Duration (if applicable)  

This enables:

• Historical reconstruction  
• Timeline playback  
• Causal tracing  

---

# Data Immutability Rule

Within a completed Simulation Cycle:

• Data is read-only  
• No retroactive modification is allowed  
• Changes must be applied in the next Cycle  

This ensures causal integrity.

---

# Causality Integrity Principle

Every data change must follow:

```
Cause → Data Change → Effect
```

Never:

```
Effect → Retroactive Data Change → Cause
```

The engine must never rewrite history to justify outcomes.

---

# Derived Data Rule

Some values are not stored directly.

They are computed from base data.

Examples:

• GDP  
• Military Strength  
• Political Stability  
• Supply Efficiency  
• Economic Growth Rate  

Derived data is recalculated each Cycle.

It is never manually edited.

---

# Data Layer Separation

All data exists in three layers:

---

## Raw Data

Directly stored values.

Examples:

• Population size  
• Building condition  
• Resource quantity  

---

## Processed Data

Results of applied systems.

Examples:

• Market prices  
• Combat outcomes  
• Migration flows  

---

## Derived Data

Computed summaries.

Examples:

• GDP  
• War exhaustion  
• Approval rating  

---

# Data Consistency Rule

At the end of every Simulation Cycle:

• All Entities must be valid  
• All Relationships must be consistent  
• All Processes must resolve or persist correctly  
• All Derived Data must be recalculated  

Invalid states are not allowed.

---

# Data Conflict Resolution

If conflicting updates occur:

1. Temporal priority (earlier vs later in Cycle)  
2. System priority (Simulation Loop order)  
3. Deterministic resolution rules  
4. Resolution Engine (if uncertainty remains)  

No manual override is allowed outside defined rules.

---

# Save System Philosophy

A save file is not a “game state.”

It is a **complete world snapshot or delta chain**.

A save contains:

• Entity Graph  
• Relationship Graph  
• Process Queue  
• Historical Log  
• Metadata  

Save files are fully deterministic.

Any save can be replayed identically.

---

# Modularity Through Data

Modules do not change core data structure.

They extend it.

Example:

Base Entity:
• Population

Advanced Module adds:
• Literacy Rate
• Cultural Drift
• Ideological Alignment

No module may break existing data contracts.

---

# Versioning Principle

Data structure changes must be versioned.

Rules:

• Old saves must remain readable  
• New fields must be optional or migrated  
• Structural changes require explicit conversion rules  

No silent breaking changes are allowed.

---

# Information Visibility Layer

Not all data is visible to the player.

Each data point may have:

• Visible  
• Partially Visible  
• Hidden  
• Unknown  

Visibility is separate from existence.

The world may know more than the player.

Or less.

---

# Auditability Principle

Every state change must be traceable.

The engine must be able to answer:

• What changed?  
• When did it change?  
• Why did it change?  
• What caused it?  

If a change cannot be explained, it is invalid.

---

# Determinism Rule

Given identical inputs:

• Same initial state  
• Same random seed  
• Same decisions  

The simulation must always produce identical outcomes.

No hidden randomness is allowed.

---

# Data Compression Philosophy

The engine should prefer:

• Structured representation  
over  
• Narrative encoding  

Example:

Preferred:

Population = 120,000

Avoid:

“Large urban population experiencing moderate growth”

Data must remain machine-readable first.

---

# Final Principle

Project Dominion does not simulate stories.

It simulates data transitions that produce stories.

Every historical narrative is a projection of stored state changes.

If the data is correct, the story will emerge naturally.

If the data is inconsistent, the world will collapse.