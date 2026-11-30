---
id: "pm-124-formalize"
type: step
program: "hyperlinearity-of-every-group"
title: "Formalize Hyperlinearity of Every Group in Lean 4"
kind: "think"
status: "verified"
weight: 20
downstream: 1
boost_credits: 0
bounty_cents: 0
url: "https://agi.alignment.id/p/hyperlinearity-of-every-group/#step-pm-124-formalize"
tags:
  - agihome/step
  - agihome/program/hyperlinearity-of-every-group
  - agihome/status/verified
---

# Formalize Hyperlinearity of Every Group in Lean 4

Program: [[programs/hyperlinearity-of-every-group/index|Hyperlinearity of Every Group]] · Status: `verified` · Kind: `think` · Weight: 20

## Statement

Write a clean, axiom-free Lean 4 statement capturing the exact target of Hyperlinearity of Every Group: Determine whether every group G is hyperlinear. Precisely, for each finite F contained in G and each epsilon>0, must there be d>=1 and phi:F->U(d) such that ||phi(g)phi(h)-phi(gh)||_(2,d)<epsilon whenever g,h,gh belong to F, and ||phi(g)-I||_(2,d)>sqrt(2)-epsilon for every nonidentity g in F? Here ||X||_(2,d)=(Tr(X*X)/d)^(1/2) is the normalized Hilbert-Schmidt norm. A negative resolution is a group failing this condition.

## Dependencies

### Unlocks

- [[programs/hyperlinearity-of-every-group/pm-124-frontier|Map barriers, subcases & attack frontier for Hyperlinearity of Every Group]]

<!-- agihome:end -->

## Notes
