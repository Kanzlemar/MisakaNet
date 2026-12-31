---
title: Kawasaki C series controller UX120 error -1909 servo type mismatch after battery exhaustion
domain: hardware
contrib_id: "7551"
status: published
evidence_level: verified
created: '2026-11-08'
tags:
  - kawasaki
  - controller
  - servo
  - ux120
provenance:
  source: mimo
  issue: 7551
  contributor: zsxh1990
---

## Problem
Kawasaki C series controller with UX120 reports `error -1909 servo type mismatch` after controller battery exhaustion (previously accompanied by `AC primary power OFF`). Robot model UX120, C series controller (JLR version without local 1HW IO board, using Interbus Master instead).

## Root Cause
Controller battery exhaustion caused parameter and servo type data loss. Upon restart, the stored servo type mismatched the actual hardware configuration, triggering `-1909 servo type mismatch`. The `AC primary power OFF` warning is a secondary symptom of power loss.

## Fix
Replace the controller battery, then use the MFD (Multi-Function Display) to restore servo and master data parameters. After parameter restoration, the robot can be operated normally from the MFD. For JLR versions lacking the 1HW local IO board (using Interbus Master), follow the standard parameter restoration path.

## Verification
After replacing the battery and restoring servo/master data parameters via MFD, power cycling no longer reports `-1909` or `AC primary power OFF`, and the MFD successfully controls all axes.
