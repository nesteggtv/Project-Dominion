# Project Dominion
## Terminology

Version: 0.1.0

---

# Purpose

This document defines the canonical meaning of every major term used throughout Project Dominion.

Unless otherwise stated, these definitions are authoritative.

Other documents should reference these terms rather than redefine them.

---

# Naming Convention

Project Dominion follows these naming conventions.

• Singular names define concepts.

✓ Province

✓ Building

✓ Resource

✓ Technology

✗ Provinces

✗ Buildings

Plural forms may be used in normal writing but never as document titles.

---

# Data Object Structure

Every major object in Dominion belongs to one of the following categories:

Entity

Location

Resource

Organization

Process

Statistic

Event

Relationship

These categories are referenced throughout the engine.

---

# A

## Administration

The collection of institutions responsible for governing a political entity.

Administration includes taxation, bureaucracy, law enforcement, public services, census management, and regulatory agencies.

Type:
Process

---

# B

## Building

A permanent constructed object that occupies physical space within a Province or District.

Buildings consume maintenance and may provide one or more services.

Examples

Steel Mill

Hospital

School

Warehouse

Power Plant

Every Building has:

• Owner

• Location

• Construction Cost

• Maintenance Cost

• Workforce

• Capacity

• Condition

Type:
Entity

---

# C

## Capacity

The maximum amount of work, production, storage, transportation, or service that an Entity can provide during a Time Step.

Examples

Factory Capacity

Hospital Capacity

Rail Capacity

Port Capacity

Power Capacity

Type:
Statistic

---

## Citizen

An individual person belonging to a Population.

Citizens are normally aggregated into Pops for simulation purposes.

Optional modules may simulate Citizens individually.

Type:
Entity

---

## Civilization

A long-lived political and cultural society composed of one or more Nations.

Civilizations may survive governmental collapse.

Type:
Organization

---

# D

## District

A subdivision of a Province.

Districts contain Buildings.

Districts are optional in lower-complexity games.

Type:
Location

---

# E

## Economy

The network of production, transportation, trade, finance, and consumption connecting all Organizations and Populations.

Type:
Process

---

## Entity

Any persistent object represented by the simulation.

Examples

Citizen

Building

Military Unit

Corporation

Ship

Government

Province

Technology

Every Entity possesses an identity.

---

# G

## Government

The governing authority of a Nation.

Governments enact laws, collect taxes, negotiate diplomacy, and command military forces.

Governments may change without destroying the Nation.

Type:
Organization

---

# I

## Infrastructure

Permanent physical systems supporting civilization.

Examples

Roads

Railroads

Power Grid

Water System

Ports

Airports

Telecommunications

Infrastructure requires maintenance.

Type:
Entity

---

# L

## Law

A rule established by a Government.

Laws alter simulation behavior by changing how systems interact.

Laws do not directly modify statistics without explanation.

Example

Minimum Wage

↓

Higher Labor Costs

↓

Higher Consumer Income

↓

Greater Consumer Spending

↓

Higher Demand

Type:
Relationship

---

# M

## Module

A collection of mechanics that expands the Core Engine.

Modules may be enabled or disabled independently.

Examples

Advanced Economy

Religion

Space Exploration

Detailed Characters

Corporate Simulation

Type:
Organization

---

# N

## Nation

The primary playable political entity.

A Nation occupies territory and possesses:

Government

Population

Economy

Military

Laws

Diplomatic Relations

Treasury

Technology

Type:
Organization

---

# O

## Organization

Any structured group pursuing common goals.

Examples

Government

Corporation

University

Political Party

Church

Military

Crime Syndicate

Labor Union

Organizations possess assets and decision-making ability.

Type:
Entity

---

# P

## Pop

A Population Group.

The fundamental demographic unit of simulation.

A Pop represents people sharing common characteristics.

Every Pop possesses:

Population Size

Occupation

Education

Culture

Religion

Age Distribution

Wealth

Political Alignment

Health

Employment

Needs

Type:
Entity

---

## Population

All living Citizens within a defined geographic area.

Population consists of one or more Pops.

Type:
Statistic

---

## Process

A system that transforms one state into another.

Examples

Construction

Research

Production

Migration

Combat

Education

Trade

Processes consume time.

---

## Province

The fundamental geographic unit of the simulation.

Every Province contains:

Terrain

Climate

Resources

Population

Infrastructure

Districts

Buildings

Supply

Ownership

Control

Type:
Location

---

# R

## Resource

A physical or abstract commodity consumed, produced, transported, stored, or exchanged.

Examples

Iron

Coal

Steel

Money

Electricity

Research Points

Food

Fuel

Resources obey conservation rules unless specifically exempted.

Type:
Entity

---

# S

## Service

An intangible output produced by Organizations or Buildings.

Examples

Education

Healthcare

Law Enforcement

Entertainment

Public Administration

Unlike Resources, Services cannot normally be stockpiled.

Type:
Process

---

## Supply

The movement of Resources through logistical networks.

Supply includes transportation, storage, and distribution.

Military Supply is a specialized form of Supply.

Type:
Process

---

# T

## Technology

Persistent knowledge that permanently expands the capabilities of Civilization.

Technology unlocks new Processes rather than simply increasing numbers.

Type:
Entity

---

## Time Step

The smallest unit of simulation progression selected for the current campaign.

Examples

1 Day

1 Week

1 Month

1 Quarter

1 Year

Every Process references the current Time Step.

Type:
Statistic

---

# W

## Workforce

The portion of a Population currently employed by Organizations.

Workforce availability limits economic production.

Type:
Statistic

---

# Canonical Rule

If two documents define a term differently, this document is correct.

Other documents should be updated to match this terminology.

Terminology changes require a new version of the Dominion Bible.

