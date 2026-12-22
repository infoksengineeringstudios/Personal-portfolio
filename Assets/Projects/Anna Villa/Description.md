---
title: Anna Villa
discipline: Civil
role: Design Engineer
summary: "Preliminary reinforced-concrete design for a two-storey coastal villa in Flic en Flac, Mauritius — taken from brief to a 32-sheet issue through an AI-assisted Dynamo/Python and Robot workflow, under the direction of a senior structural engineer. Preliminary, not yet signed off."
period: December 2026
featured: true
order: 3
cover: S201 First floor framing plan.png
technologies:
  - Revit 2027
  - Dynamo (Python / Revit API)
  - Autodesk Robot
  - Reinforced concrete (Eurocode)
  - AI-assisted workflow (Claude)
  - BIM
learnings:
  - Took a two-storey RC villa from brief to a 32-sheet preliminary issue (13 structural sheets), working under a senior engineer.
  - Traced a change in terrace use through the slab, beams and foundations — a real coordination story.
  - Drove Revit and Robot from data files via Dynamo and Python, and learned to review AI output critically — it reported clean builds that my own checks found were not.
---

## Overview

Anna Villa is a two-storey reinforced-concrete house on a coastal lot in Flic en Flac, Mauritius (Revision J, issued for review). The ground floor holds an open living, dining and kitchen with a double garage and a guest suite; the first floor holds the bedrooms, master suite and dressing room, opening onto a pool, veranda and beach terrace.

I set the brief and the drawing standards, reviewed every output and directed the corrections. The structural design was carried out under the direction of a senior practising structural engineer, who gave the instructions, provided the reinforcement and supplied the typical detailing drawings. The modelling and drawing production were AI-assisted.

## Structural scheme

A C30/37 in-situ reinforced-concrete frame: 150 mm suspended slabs, columns from 250 × 250 up to 250 × 500 and 400 × 300, and beams 200–250 wide by 300–550 deep, on pad footings tied by 200 × 450 ground beams. Two 200 mm shear walls resist cyclone wind — W1 roughly 3.85 m long over two storeys and W2 roughly 3.5 m long at ground floor. The frame was analysed to Eurocodes with a Python 3D-frame model and cross-checked against an Autodesk Robot model. The reinforcement and standard details were provided by the supervising senior engineer. Design wind speed and soil bearing are assumed, pending a site wind study and a soil report.

## Following a change through the structure

The clearest engineering thread in Rev J came from one coordination change: an occupied upper terrace was moved off the garage roof and onto the living-room roof. That single move rippled through the structure — a 100 mm slab set-down at the terrace, a 4.0 kPa imposed load and a 7.5 kN/m planter line load, with the affected beams and pad footings reworked while the garage roof reverted to non-accessible use. Carrying one change in use cleanly through the slab, beams and foundations is the part of the set I'm most pleased with.

## Workflow — AI-assisted, engineer-directed

The design was held in data files. A Dynamo graph running Python built the native Revit 2027 model (the RC frame, slabs and footings, together with the walls, openings, stair, pool and site, plus the views, sheets, tags and schedules), and a separate Python script built the Autodesk Robot analysis model from the same sized members. A read-only Revit MCP was connected for inspecting the model, but the build itself ran through Dynamo and Python against the Revit API, not through the MCP — so "built with the Revit MCP" would not be accurate. An AI assistant (Claude) wrote and ran the scripts and generated the drawing set; I set the brief, reviewed the output and directed corrections throughout, with the senior engineer guiding the structural decisions. The engineering set was issued as 32 A1 sheets, 13 of them structural: foundation plans and details, framing plans, slab reinforcement, column / shear-wall and beam schedules, stair, pergola and pool-shell details.

## Honest status

This is a preliminary design. The structural scheme, loads and member sizing are at concept stage; wind speed and soil bearing are assumed and have still to be confirmed, the Revit-to-Robot analysis link is still being resolved, and the design has not been independently calculation-checked or signed off by a registered engineer.
