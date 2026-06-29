# Project Dominion
## World Structure

Version: 0.1.0

---

# Purpose

This document defines how the Dominion Engine represents the world internally.

It describes the structural model that all systems operate on.

Every Entity, Process, and State in the simulation exists within this structure.

If Simulation Scale defines *what exists*, and Time defines *when it exists*, then World Structure defines *how existence is stored and connected*.

---

# Design Philosophy

The world is not a collection of separate systems.

It is a single interconnected graph of Entities and Relationships evolving over time.

Everything in the simulation must:

• Exist as a defined object  
• Occupy a location or abstract space  
• Maintain relationships with other objects  
• Change state over time  

No mechanic exists in isolation.

---

# Core Principle

> The world is a graph, not a spreadsheet.

Every Entity is a node.

Every interaction is an edge.

Every state change modifies the graph.

---

# World Model

The Dominion World is composed of four layers:

```
Entities
    ↓
Attributes
    ↓
Relationships
    ↓
Processes
```

Each layer depends on the ones above it.

---

# Layer I — Entities

Entities are the fundamental units of existence.

Every persistent object in the simulation is an Entity.

Examples:

• Pop  
• Province  
• Building  
• Organization  
• Military Unit  
• Technology  
• Resource Node  
• Character (optional module)  

Each Entity must have:

• Unique Identifier  
• Type  
• Location (physical or abstract)  
• State  
• Ownership (if applicable)  

Entities are never ephemeral unless explicitly defined.

---

# Entity Persistence Rule

If something has consequences across multiple Simulation Cycles, it is an Entity.

If it does not persist, it is a Process result.

---

# Layer II — Attributes

Attributes describe the state of an Entity.

Attributes are always attached to Entities.

Examples:

Province Attributes:

• Terrain  
• Climate  
• Infrastructure  
• Control Level  
• Population  
• Resource Availability  

Pop Attributes:

• Size  
• Wealth  
• Education  
• Health  
• Culture  
• Ideology  

Building Attributes:

• Condition  
• Capacity  
• Output  
• Efficiency  

Attributes are not independent objects.

They cannot exist without an Entity.

---

# Attribute Stability Rule

Attributes change over time but do not exist independently.

They are properties, not objects.

If something must act independently, it is not an Attribute—it is an Entity.

---

# Layer III — Relationships

Relationships define connections between Entities.

Relationships are first-class objects in the simulation.

Examples:

• Trade Agreement (Nation ↔ Nation)  
• Supply Line (Province ↔ Province)  
• Ownership (Organization → Building)  
• Control (Nation → Province)  
• Diplomatic Status (Nation ↔ Nation)  
• Employment (Pop → Organization)  

Relationships may contain their own Attributes.

Example:

Trade Agreement:

• Tariff Rate  
• Stability  
• Duration  
• Enforcement Level  

Relationships are dynamic and can evolve over time.

---

# Relationship Directionality Rule

Relationships may be:

• Directed (A → B)  
• Undirected (A ↔ B)  
• Bidirectional but asymmetric  

The type must be explicitly defined per Relationship type.

---

# Layer IV — Processes

Processes are actions that modify Entities, Attributes, or Relationships over time.

Processes include:

• Construction  
• Combat  
• Trade  
• Migration  
• Research  
• Diplomacy  
• Production  

Processes are the only mechanism by which the world changes.

---

# Process Lifecycle

Every Process follows a lifecycle:

```
Defined → Scheduled → Active → Resolving → Completed
```

Processes may span multiple Simulation Cycles.

---

# Process-State Interaction Rule

Processes never directly modify the world.

Instead, they:

• Read Entity states  
• Apply Resolution Engine  
• Output state changes  
• Update Entities and Relationships  

The Process itself does not “do” anything.

It defines *how change occurs over time*.

---

# World Graph Structure

All Entities and Relationships form a directed graph.

Example:

```
[Nation]
   ↓ controls
[Province]
   ↓ contains
[Building]
   ↓ employs
[Pop]
   ↓ consumes
[Resource]
```

Every node is traceable.

Every edge is meaningful.

No orphaned data exists unless explicitly allowed.

---

# Location System

Every Entity exists in one of three spatial states:

---

## Physical Location

Entities tied to geography.

Examples:

• Province  
• Building  
• Military Unit  
• Resource Node  

---

## Organizational Location

Entities contained within Organizations.

Examples:

• Pop inside Nation  
• Factory inside Corporation  
• Division inside Army  

---

## Abstract Location

Entities that exist conceptually.

Examples:

• Technology  
• Laws  
• Ideologies  
• Market Conditions  

Abstract Entities still participate in relationships.

---

# Ownership Model

Ownership is always a Relationship.

Never a property.

Example:

Correct:

Organization → owns → Building

Incorrect:

Building.owner = Organization

Ownership may be:

• Full  
• Partial  
• Conditional  
• Temporary  

---

# State Consistency Rule

At any point in time:

• Every Entity must have a valid state  
• Every Relationship must connect valid Entities  
• Every Process must reference valid objects  

Invalid states are not allowed in the simulation layer.

---

# Change Propagation Model

When an Entity changes:

1. Attribute updates occur  
2. Relationship effects propagate  
3. Dependent Processes are updated  
4. Simulation Loop schedules consequences  

Changes never remain isolated.

---

# Cascading Structure Principle

Every change produces downstream effects.

Example:

Factory Output decreases  
→ Supply chain disrupted  
→ Military shortages  
→ Political instability  
→ Economic downturn  

These cascades are not scripted.

They emerge from graph structure.

---

# Information Layer (Optional)

Not all Entities are fully visible to the player.

Entities may have:

• Known State  
• Estimated State  
• Unknown State  
• Hidden State  

Information is itself a layer on top of the World Graph.

---

# Versioning Rule

World Structure is stable across all campaigns.

Only Attributes and Entities change between worlds.

The structure itself does not change unless the engine version changes.

---

# Design Standards

Every new mechanic must define:

• Which Entities it affects  
• Which Attributes it modifies  
• Which Relationships it creates or destroys  
• Which Processes it initiates  
• How it propagates through the world graph  

If a mechanic cannot be expressed in this model, it is not compatible with the Dominion Engine.

---

# Final Principle

The Dominion World is not a collection of systems.

It is a single connected structure evolving over time.

Every decision modifies the graph.

Every event reshapes relationships.

Every cycle rewrites history.

The world is not simulated.

The world is constructed.