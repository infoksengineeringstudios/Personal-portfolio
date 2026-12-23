---
title: Anna Villa
discipline: Civil
role: Design Engineer
summary: "Preliminary design for a two-storey coastal villa in Mauritius — the full 32-sheet set, architectural and structural, generated from data with AI and Dynamo rather than drawn by hand, working to a senior engineer's member sizes and reinforcement."
period: December 2026
featured: true
order: 1
cover: A000 Anna Villa garden view.png
technologies:
  - Revit 2027
  - Dynamo (Python / Revit API)
  - Reinforced concrete
  - AI-assisted workflow (Claude)
  - BIM
learnings:
  - Generated a full 32-sheet preliminary issue (architectural and structural) from data with Dynamo and Python — without drawing a line by hand in Revit.
  - Worked to a senior engineer's initial member sizes and reinforcement.
  - Reviewed the AI output for the clashes and errors that still need a human eye.
---

## Overview

Anna Villa is a two-storey reinforced-concrete house on a coastal lot in Flic en Flac, Mauritius — open living, dining and kitchen with a double garage on the ground floor, and bedrooms and a master suite above, opening onto a pool, veranda and beach terrace. The structural design is the senior engineer's: he set the initial member sizes and the reinforcement. I set the brief and drawing standards and reviewed every sheet.

## Made with Dynamo and AI

The whole preliminary set — architectural and structural — was generated from data, not drawn by hand. The design lived in data files; a Dynamo graph running Python built the native Revit model and produced the 32 A1 sheets (13 of them structural), with an AI assistant (Claude) writing and running the scripts. A Revit MCP was connected read-only, for inspection. I haven't drawn a single line in Revit for this project.

## Looks right, still needs a human eye

At first glance the sheets read well, but minor errors are expected with an AI-generated model and need review before anything is finalised. On A-101, for example, a bedroom and an ensuite overlap their door swings — small architectural clashes to clean up. Catching these is exactly where the engineer's review comes in.

## Status

Preliminary. The initial sizes and reinforcement are the senior engineer's; full structural analysis in Autodesk Robot is still to come (a separate piece of work).
