# Project Dominion
## Resolution Engine

Version: 0.1.0

---

# Purpose

The Resolution Engine defines how uncertainty is resolved throughout Project Dominion.

Rather than creating separate mechanics for combat, diplomacy, economics, research, construction, espionage, and politics, the Dominion Engine uses one universal framework.

Every subsystem speaks the same mechanical language.

Whenever uncertainty exists, the Resolution Engine determines the outcome.

---

# Design Philosophy

Project Dominion favors consistency over variety.

The player should learn one resolution system and apply it throughout the game.

Different mechanics should emerge from different inputs rather than different dice systems.

Combat is not a different game from diplomacy.

Politics is not a different game from economics.

All systems operate using the same fundamental principles.

---

# Resolution Hierarchy

Whenever an outcome must be determined, the engine follows this order.

```
Can the outcome be determined logically?
        ↓
YES ─────────────► Apply the result.
        │
        NO
        ↓
Can the outcome be calculated deterministically?
        ↓
YES ─────────────► Calculate the result.
        │
        NO
        ↓
Does uncertainty remain?
        ↓
YES ─────────────► Resolve using the Resolution Engine.
```

Randomness should never replace information that already exists.

The engine only introduces uncertainty when multiple believable outcomes remain possible.

---

# The Principle of Determinism

Whenever possible, outcomes should be deterministic.

Examples

A Factory with enough Workers, Resources, and Electricity will produce goods.

A Population without Food will eventually experience starvation.

A completed Research Project unlocks new capabilities.

These outcomes require no dice.

The simulation itself determines the result.

---

# The Principle of Uncertainty

Randomness exists only when knowledge is incomplete or events are inherently unpredictable.

Examples include:

• Battlefield outcomes

• Weather

• Disease spread

• Political crises

• Scientific breakthroughs

• Intelligence gathering

• Natural disasters

• Human error

Randomness represents uncertainty.

It does not represent arbitrary game balance.

---

# Universal Resolution Model

Every uncertain outcome is resolved using the same sequence.

```
Objective

↓

Base Probability

↓

Modifiers

↓

Resolution

↓

Outcome

↓

Consequences
```

Every subsystem should follow this structure.

---

# Objectives

Every resolution begins with an Objective.

Examples

Construct a Bridge

Negotiate a Treaty

Assassinate a Leader

Research Electricity

Defend a Province

Suppress a Rebellion

Discover a Planet

An Objective defines what success means.

---

# Base Probability

Every Objective possesses an initial probability of success.

The Base Probability should represent average conditions.

Modifiers alter this probability.

The exact mathematical implementation is defined by the Core Rulebook rather than the Dominion Bible.

---

# Modifiers

Modifiers represent measurable factors affecting the Objective.

Examples include:

• Skill

• Experience

• Technology

• Infrastructure

• Morale

• Leadership

• Weather

• Supply

• Terrain

• Intelligence

Modifiers should always represent observable conditions.

Invisible or arbitrary bonuses should be avoided.

---

# Resolution Methods

The Dominion Engine recognizes three methods of resolution.

---

## Deterministic

The outcome is fully determined by the simulation.

No randomness exists.

Example

A completed Building is added to the Province.

---

## Probabilistic

The outcome contains uncertainty.

The Resolution Engine determines success.

Examples

Combat

Diplomacy

Espionage

Scientific Discovery

---

## Emergent

The outcome results from multiple interacting systems.

No single roll determines success.

Examples

Economic recessions

Population growth

Political instability

Climate change

Emergent systems may contain many individual probabilistic events while remaining deterministic at the macro scale.

---

# Degrees of Success

Outcomes should rarely be binary.

Whenever practical, Objectives produce multiple levels of success.

Examples

Critical Success

Major Success

Success

Partial Success

Partial Failure

Failure

Critical Failure

This encourages interesting consequences rather than simple pass/fail results.

---

# Consequences

Every Resolution produces consequences.

Success creates consequences.

Failure creates consequences.

Partial success creates different consequences.

No Resolution should simply "do nothing."

Every action changes the state of the simulation.

---

# Cascading Effects

Resolved outcomes immediately become inputs for other systems.

Example

```
Harvest Failure

↓

Food Shortage

↓

Food Prices Rise

↓

Public Unrest

↓

Political Instability

↓

Government Crisis
```

The Resolution Engine never exists in isolation.

Every outcome should influence the wider simulation.

---

# Hidden Information

The Resolution Engine may operate using incomplete information.

Players are not always entitled to know:

Enemy Strength

Foreign Resources

Political Support

Spy Networks

Scientific Progress

The simulation may resolve events using information unavailable to the player.

---

# Opposed Resolution

When two Entities pursue conflicting Objectives, both sides participate in the Resolution.

Examples

Army versus Army

Spy versus Counterintelligence

Political Party versus Political Party

Corporation versus Corporation

Neither side automatically succeeds.

The outcome depends upon the interaction of both participants.

---

# Passive Resolution

Not every Entity actively resists an Objective.

Examples

Building Construction

Agricultural Production

Mining

Manufacturing

Passive systems rely primarily on deterministic simulation.

---

# Resolution Priority

When multiple Objectives conflict, they are resolved in the following order.

1. Physical Constraints

2. Survival Requirements

3. Existing Commitments

4. Active Objectives

5. Secondary Objectives

This ensures that impossible actions are rejected before probability is considered.

---

# Resolution Frequency

Not every Process requires evaluation every Time Step.

Processes should resolve only when:

• An Objective exists

• New information becomes available

• The simulation state changes

• Scheduled evaluation occurs

Avoid unnecessary Resolution.

---

# Transparency

The player should understand why outcomes occur.

Whenever practical, the game should identify:

• Base Probability

• Major Modifiers

• Final Resolution

• Immediate Consequences

Players should rarely wonder why an event occurred.

---

# Randomness

Randomness exists to create uncertainty.

It does not exist to create excitement.

It should never:

• Artificially balance gameplay

• Protect the player

• Punish success

• Force dramatic moments

Instead, randomness represents the limits of prediction.

---

# Resolution Integrity

The Resolution Engine applies equally to:

• Player Nations

• AI Nations

• Independent Organizations

• Neutral Parties

• Rebel Groups

• Space Colonies

• Alien Civilizations

The simulation should never secretly favor one participant.

---

# Extensibility

Future modules should integrate with the Resolution Engine rather than replace it.

New mechanics should define:

• Objective

• Inputs

• Modifiers

• Resolution Method

• Consequences

The underlying engine remains unchanged.

---

# Final Principle

The Resolution Engine exists to answer only one question:

"What happens next?"

Every answer should be believable.

Every outcome should become part of the world's ongoing history.

Resolution is not the end of an event.

It is the beginning of every consequence.

# Resolution Pipeline

Every question asked of the simulation passes through the following pipeline.

1. Is the action possible?
2. Is the action legal?
3. Are sufficient resources available?
4. Is the outcome already determined?
5. Does uncertainty remain?
6. If yes, resolve uncertainty.
7. Apply the outcome.
8. Update the simulation.
9. Generate cascading consequences.