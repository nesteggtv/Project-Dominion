# Project Dominion
## Simulation Loop

Version: 0.1.0

---

# Purpose

The Simulation Loop defines the order in which every system within the Dominion Engine is evaluated.

Every Process, Entity, Organization, and Simulation Module operates within this sequence.

The Simulation Loop represents the heartbeat of the world.

The player does not take turns.

The world advances through Simulation Cycles.

Every Cycle represents the passage of one Time Step.

---

# Design Philosophy

The Simulation Loop exists to ensure consistency.

Every subsystem updates in a predictable order.

No mechanic should resolve "whenever it feels appropriate."

Instead, every Process has a defined place within the Simulation Cycle.

This allows interactions between systems to remain deterministic and understandable.

---

# Core Principle

Every Simulation Cycle follows the same order.

No subsystem may permanently alter the order of the Core Simulation Loop.

Optional Modules may insert additional phases.

They may not remove Core phases.

---

# The Simulation Cycle

```
Begin Cycle
      ↓
Environment
      ↓
Population
      ↓
Economy
      ↓
Infrastructure
      ↓
Construction
      ↓
Research
      ↓
Organizations
      ↓
Politics
      ↓
Diplomacy
      ↓
Logistics
      ↓
Movement
      ↓
Military
      ↓
Events
      ↓
Maintenance
      ↓
End Cycle
```

Every Simulation Cycle executes every Core Phase exactly once.

---

# Phase I
## Begin Cycle

The engine prepares the next Time Step.

Tasks include:

• Advance calendar

• Reset temporary values

• Initialize module updates

• Schedule delayed actions

No player decisions occur during this phase.

---

# Phase II
## Environment

The physical world updates.

Examples include:

• Weather

• Climate

• Seasonal changes

• Natural disasters

• Resource regeneration

• Pollution

• Environmental degradation

Environmental changes influence every later phase.

---

# Phase III
## Population

The Population updates.

Processes include:

• Births

• Deaths

• Aging

• Migration

• Employment

• Education

• Health

• Happiness

• Radicalization

• Consumption

Population changes create new economic demand.

---

# Phase IV
## Economy

Economic activity occurs.

Examples include:

• Resource extraction

• Manufacturing

• Service production

• Trade

• Consumption

• Banking

• Taxation

• Market adjustments

Resources move through production chains.

---

# Phase V
## Infrastructure

Infrastructure operates.

Examples include:

• Power generation

• Water distribution

• Transportation

• Communications

• Maintenance

Infrastructure failures immediately affect dependent systems.

---

# Phase VI
## Construction

Construction Projects advance.

Examples include:

• Buildings

• Roads

• Railways

• Ports

• Space Stations

Projects consume:

Resources

Labor

Time

Funding

Completed Projects immediately become active.

---

# Phase VII
## Research

Research progresses.

Universities

Corporations

Military Laboratories

Government Agencies

contribute toward technological advancement.

Completed Technologies become available during the following Cycle.

---

# Phase VIII
## Organizations

Organizations update.

Examples include:

Governments

Corporations

Political Parties

Churches

Trade Unions

Universities

Crime Syndicates

Organizations make strategic decisions according to their objectives.

---

# Phase IX
## Politics

Political systems update.

Examples include:

Legislation

Elections

Public Approval

Interest Groups

Policy Changes

Civil Unrest

Political outcomes influence diplomacy and military actions.

---

# Phase X
## Diplomacy

Nations interact.

Examples include:

Treaties

Trade Agreements

Sanctions

Alliances

Negotiations

Declarations

Diplomatic actions occur before military operations.

War should always be the failure of diplomacy.

---

# Phase XI
## Logistics

Resources move.

Examples include:

Food

Fuel

Steel

Weapons

Medical Supplies

Construction Materials

Supply Networks update.

Shortages appear here.

---

# Phase XII
## Movement

Entities relocate.

Examples include:

Military Units

Trade Convoys

Civilian Migration

Exploration Fleets

Construction Equipment

Movement occurs before combat.

---

# Phase XIII
## Military

Military actions resolve.

Examples include:

Combat

Occupation

Reinforcement

Training

Attrition

Strategic Bombing

Naval Operations

Combat always occurs after logistics and movement.

---

# Phase XIV
## Events

The simulation resolves Events.

Examples include:

Random Events

Emergent Crises

Disasters

Discoveries

Political Incidents

Module-specific Events

Events never interrupt earlier phases.

Instead, they influence future Simulation Cycles.

---

# Phase XV
## Maintenance

The engine finalizes the Cycle.

Tasks include:

Condition Loss

Wear

Financial Audits

Cleanup

Save State

Statistics

Historical Logging

The world becomes the starting point for the next Cycle.

---

# Optional Phases

Modules may insert additional phases.

Examples include:

Religion

Espionage

Corporate Management

Space Exploration

Character Actions

Ecology

Healthcare

Modules must declare where they integrate.

Example

```
Research

↓

Espionage Module

↓

Organizations
```

---

# Dependency Rule

Earlier phases influence later phases.

Later phases never retroactively change earlier phases within the same Cycle.

Example

Weather

↓

Agriculture

↓

Economy

↓

Food Supply

↓

Politics

↓

Military

Not

Military

↓

Weather

This prevents paradoxes.

---

# Delayed Effects

Not every consequence occurs immediately.

Some outcomes create Future Actions.

Examples

Construction

Research

Population Growth

Legislation

Infrastructure Expansion

These Actions are scheduled for future Simulation Cycles.

---

# Historical Continuity

Nothing resets between Cycles.

Every Entity retains its state.

Every Building continues to age.

Every Organization remembers previous decisions.

Every Population accumulates history.

The Simulation Loop advances history.

It never recreates it.

---

# Performance Philosophy

The engine should update only what has changed.

Dormant systems should remain dormant until affected.

This minimizes unnecessary bookkeeping.

Optional Modules may introduce additional updates where appropriate.

---

# Design Standards

Every new mechanic must define:

• Which Phase it belongs to.

• Which earlier Phases influence it.

• Which later Phases it influences.

• Whether it executes every Cycle.

• Whether it schedules future actions.

Mechanics that cannot be placed within the Simulation Loop require redesign.

---

# Final Principle

The Simulation Loop is the heartbeat of Project Dominion.

Every Entity lives within it.

Every Process depends upon it.

Every story emerges from it.

History advances one Simulation Cycle at a time.

# Simulation Layers

Each Simulation Cycle consists of three layers.

## Layer I — World State

Updates the physical world.

Examples:

Environment

Population

Economy

Infrastructure

Construction

Research

---

## Layer II — Decision Making

Entities evaluate and make choices.

Examples:

Organizations

Politics

Diplomacy

AI Nations

Character Actions

---

## Layer III — Consequences

The results of decisions are applied.

Examples:

Logistics

Movement

Military

Events

Maintenance

---

Every Simulation Cycle therefore follows the same rhythm:

The world changes.

↓

Actors decide.

↓

Consequences occur.

↓

The world changes again.