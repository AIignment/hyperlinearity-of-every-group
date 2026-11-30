---
id: "prog:hyperlinearity-of-every-group"
type: program
slug: "hyperlinearity-of-every-group"
title: "Hyperlinearity of Every Group"
category: "Algebra, representation & category theory"
discipline: "Mathematics"
status: "live"
url: "https://agi.alignment.id/p/hyperlinearity-of-every-group/"
repo: "https://github.com/AIignment/hyperlinearity-of-every-group"
verifier_image: "ghcr.io/aiignment/agihome-lean-mathlib@sha256:b11ae0533ba16d2163ba84fe68fe40db3d3ef9df3bbf8f6b9bc0456c653a702c"
tags:
  - agihome/program
  - agihome/discipline/formal
  - agihome/status/live
---

# Hyperlinearity of Every Group

Sector: [[disciplines/formal|Mathematics]] · [Open on AGI@home](https://agi.alignment.id/p/hyperlinearity-of-every-group/)

Determine whether every group G is hyperlinear. Precisely, for each finite F contained in G and each epsilon>0, must there be d>=1 and phi:F->U(d) such that ||phi(g)phi(h)-phi(gh)||_(2,d)<epsilon whenever g,h,gh belong to F, and ||phi(g)-I||_(2,d)>sqrt(2)-epsilon for every nonidentity g in F? Here ||X||_(2,d)=(Tr(X*X)/d)^(1/2) is the normalized Hilbert-Schmidt norm. A negative resolution is a group failing this condition.

> Formal Lean 4 proof or counterexample checked with zero sorry statements and zero custom axioms, or a verified partial reduction and barrier map. Partial progress is never labeled solved.

## Steps

- [[programs/hyperlinearity-of-every-group/pm-124-formalize|Formalize Hyperlinearity of Every Group in Lean 4]] `verified` · w20
- [[programs/hyperlinearity-of-every-group/pm-124-frontier|Map barriers, subcases & attack frontier for Hyperlinearity of Every Group]] `verified` · w30

<!-- agihome:end -->

## Notes
