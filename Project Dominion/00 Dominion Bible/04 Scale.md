# Project Dominion
## Simulation Scale

Version: 0.1.0

---

# Purpose

This document defines the canonical scale of the Project Dominion simulation.

Every object, process, and mechanic exists at a defined level of abstraction.

Simulation Scale ensures that every subsystem measures the world using consistent assumptions.

Unless explicitly overridden by an optional module, these definitions apply throughout the Dominion Engine.

---

# Design Philosophy

Project Dominion does not attempt to simulate everything.

Instead, it simulates the largest meaningful unit capable of producing interesting strategic decisions.

The simulation should answer:

"What is the smallest object worth tracking?"

rather than

"What is the smallest object that exists?"

The purpose of abstraction is not to simplify reality.

The purpose of abstraction is to preserve meaningful gameplay.

---

# Scale Hierarchy

The Dominion Engine operates across multiple nested layers.

Each layer contains one or more layers beneath it.

```
Universe
    ↓
Galaxy
    ↓
Star Cluster (Optional)
    ↓
Star System
    ↓
Planet
    ↓
Continent
    ↓
Nation
    ↓
Region
    ↓
Province
    ↓
District (Optional)
    ↓
Building
```

Every persistent Entity exists within this hierarchy.

---

# Geographic Scale

## Universe

The highest level of simulation.

A campaign may contain one or more Galaxies.

Most campaigns operate within a single Universe.

---

## Galaxy

A collection of interconnected Star Systems.

Galaxies become relevant only when using the Space Expansion Module.

---

## Star System

A star and all orbiting celestial bodies.

Examples include:

• Planets

• Moons

• Asteroid Belts

• Artificial Habitats

---

## Planet

The primary world-level simulation.

Planets contain Nations, Regions, Provinces, and natural resources.

Each Planet possesses:

• Climate

• Terrain

• Atmosphere

• Biosphere

• Natural Resources

• Population

---

## Region

A large administrative subdivision.

Regions primarily exist to simplify management of very large Nations.

Not all campaigns require Regions.

---

## Province

The Province is the fundamental geographic unit of the Dominion Engine.

Almost every mechanic references Provinces.

A Province contains:

• Population

• Infrastructure

• Buildings

• Resources

• Supply

• Terrain

• Climate

• Ownership

• Control

• Statistics

The Province represents the smallest area that functions as an administrative and logistical unit.

---

## District

Districts are optional subdivisions of Provinces.

Districts are primarily used in:

• Large Cities

• Industrial Centers

• Megacities

• Space Colonies

Districts never exist independently.

Every District belongs to exactly one Province.

---

## Building

Buildings are the smallest permanent physical structures represented by the Core Engine.

Examples include:

• Factories

• Schools

• Hospitals

• Power Plants

• Warehouses

• Ports

Buildings may internally represent multiple real-world structures.

---

# Population Scale

The Dominion Engine supports multiple levels of demographic simulation.

---

## Population

Population represents every living Citizen within a defined Location.

Population is normally divided into Population Groups (Pops).

---

## Population Group (Pop)

The Pop is the default demographic unit of simulation.

A Pop represents a group of people sharing common characteristics.

Examples include:

• Farmers

• Engineers

• Laborers

• Soldiers

• Scientists

Every Pop possesses measurable characteristics such as:

• Size

• Occupation

• Wealth

• Education

• Health

• Culture

• Religion

• Political Alignment

• Employment

---

## Individual Citizens

Individual Citizens are simulated only when using Character-based modules.

The Core Engine assumes Population Groups rather than individual people.

---

# Organizational Scale

Organizations represent structured groups pursuing shared goals.

Organizations exist independently from individual leaders.

Examples include:

• Governments

• Corporations

• Universities

• Churches

• Political Parties

• Trade Unions

• Militaries

Organizations may contain subordinate Organizations.

---

# Economic Scale

The economy operates through interconnected layers.

```
Natural Resources
        ↓
Extraction
        ↓
Processing
        ↓
Manufacturing
        ↓
Distribution
        ↓
Consumption
```

Resources move through each stage.

The Core Engine does not permit resources to skip intermediate stages without explicit abstraction.

---

# Resource Scale

Resources represent standardized quantities suitable for gameplay.

The Core Engine intentionally avoids assigning fixed real-world measurements.

One Resource Unit should remain internally consistent throughout a campaign.

Optional modules may redefine Resource Units using:

• Tons

• Kilograms

• Barrels

• Cubic Meters

• Megawatt Hours

or other units of measure.

---

# Military Scale

Military forces are organized hierarchically.

```
Nation
    ↓
Army Group
    ↓
Army
    ↓
Corps
    ↓
Division
    ↓
Brigade
    ↓
Battalion
    ↓
Company
    ↓
Platoon
    ↓
Squad
```

The Core Engine normally resolves warfare at the Division, Brigade, or Battalion level.

Optional modules may simulate smaller formations.

---

# Technological Scale

Technology represents persistent knowledge.

Technology is not equipment.

Instead, Technology enables new Processes, Organizations, Buildings, and capabilities.

Technology spreads gradually throughout the simulation.

Knowledge is not instantly shared between Nations.

---

# Time Scale

Time is modular.

Supported Time Steps include:

• One Hour

• Six Hours

• One Day

• One Week

• One Month

• One Quarter

• One Year

The recommended default for the Core Engine is one Month.

All Processes reference the currently selected Time Step.

---

# Information Scale

Information is not always perfect.

Knowledge exists in multiple states.

• Known

• Estimated

• Rumored

• Unknown

• Hidden

Information quality influences strategic decision-making.

Obtaining better information is itself a strategic objective.

---

# Simulation Fidelity

Project Dominion supports multiple levels of simulation detail.

---

## Level I

Simple

Designed for introductory gameplay.

Minimal bookkeeping.

---

## Level II

Core

The recommended level of play.

Balances realism with playability.

---

## Level III

Advanced

Introduces deeper logistics, economics, and political simulation.

Additional bookkeeping is expected.

---

## Level IV

Simulation

Maximum fidelity.

Intended for players seeking the deepest possible simulation.

Every optional subsystem may be enabled.

---

# Scale Invariance

Whenever practical, the same mechanics should function at every scale.

Examples include:

A village consumes food.

A city consumes food.

A nation consumes food.

A space colony consumes food.

The underlying mechanic remains identical.

Only the quantity changes.

Likewise:

A truck supplies a Battalion.

A railroad supplies an Army.

An interstellar freighter supplies a Colony.

Each performs the same logistical function at a different scale.

New scales should extend existing mechanics rather than replace them.

---

# Canonical Core Scale

Unless otherwise specified, the Dominion Engine assumes:

• Province-level geography

• Population Group demographics

• Building-level infrastructure

• Organization-level governance

• Monthly Time Steps

• Standardized Resource Units

These assumptions define the Core Engine.

Optional modules may increase or decrease simulation fidelity without altering these foundational definitions.

---

# Design Standards

Every new mechanic should answer the following questions before implementation.

• At what scale does this mechanic operate?

• What Entity owns it?

• What Location contains it?

• Can it aggregate into larger systems?

• Can it decompose into smaller systems?

• Does it remain consistent with the Simulation Scale?

Mechanics that cannot answer these questions should be redesigned before implementation.

---

# Final Principle

Project Dominion becomes more believable not by tracking more information, but by tracking the right information at the appropriate scale.

Every layer of the simulation should support the layers above and below it.

Scale defines the language through which every other subsystem communicates.