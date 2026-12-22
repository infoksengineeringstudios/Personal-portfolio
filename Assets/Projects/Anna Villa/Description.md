---
title: Anna Villa
discipline: Civil
role: Design Engineer
summary: "Preliminary reinforced-concrete design for a two-storey coastal villa in Mauritius — taken from brief to a full 32-sheet issue through an AI-assisted Dynamo/Python workflow, under the direction of a senior structural engineer."
period: December 2026
featured: true
order: 3
cover: A000 Anna Villa garden view.png
technologies:
  - Revit 2027
  - Dynamo (Python / Revit API)
  - Autodesk Robot
  - Reinforced concrete (Eurocode)
  - AI-assisted workflow (Claude)
  - BIM
learnings:
  - Took a two-storey RC villa from brief to a full 32-sheet issue (architectural and structural), under a senior engineer.
  - Traced a change in terrace use through the slab, beams and foundations.
  - Drove Revit and Robot from data files via Dynamo and Python, reviewing the AI output critically.
---

## Overview

Anna Villa is a two-storey reinforced-concrete house on a coastal lot in Flic en Flac, Mauritius. The ground floor holds open living, dining and kitchen with a double garage and a guest suite; the first floor holds the bedrooms and master suite, opening onto a pool, veranda and beach terrace. I set the brief and drawing standards, reviewed every output and directed the corrections, with a senior structural engineer providing the reinforcement and typical details.

## Structural scheme

A C30/37 in-situ RC frame — suspended slabs, columns and beams on pad footings tied by ground beams, with two shear walls for lateral stability. The frame was analysed to Eurocodes and cross-checked in Autodesk Robot.

## Following a change through the structure

The clearest engineering thread was one coordination change: an occupied terrace moved off the garage roof onto the living-room roof. That single move rippled through the structure — a slab set-down, added terrace and planter loads, and reworked beams and footings — while the garage roof reverted to non-accessible use.

## Workflow

The design lived in data files. A Dynamo graph running Python built the native Revit model, and a separate script built the Robot analysis model; an AI assistant (Claude) wrote and ran the scripts and generated the drawings, which I reviewed and corrected throughout. A Revit MCP was connected read-only, for inspection — the build ran through Dynamo and Python. The set was issued as 32 A1 sheets, 13 of them structural.

## Status

Preliminary — issued for review, not yet signed off by a registered engineer.
