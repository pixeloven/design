---
id: pxo:ddr/0020
title: Lattice is the one product; Warden's marks are retired
status: accepted
date: 2026-12-05
sources:
  - "Operator decision, 2026-12-05, retiring the Warden name"
  - "Operator decision, 2026-11-28, naming the product brand Lattice"
supersedes: [pxo:ddr/0001, pxo:ddr/0004]
affects:
  - packages/brand
  - pxo:study/warden-identity
---

# DDR-0020: Lattice is the one product; Warden's marks are retired

**Status:** accepted · **Date:** 2026-12-05

## Context

[DDR-0001](0001-pixeloven-parent-family.md) made PixelOven the parent with
Lattice and Warden as products. [DDR-0004](0004-warden-waymark.md) gave Warden
the Waymark figure, which `@pixeloven/brand` 0.3.0 published with a full set of
lockups, favicons, app icons and maskable exports. On 2026-11-28 the operator
named the product brand Lattice, and on 2026-12-05 retired the Warden name.

## Decision

PixelOven remains the parent, and Lattice is its one product. Warden's marks
leave the design system. The operator, on 2026-12-05:

> One product, one brand ... the design system drops Warden's marks; the frozen
> repo keeps its name as history.

This supersedes DDR-0001's "Lattice and Warden are products" and DDR-0004's
Waymark identity. The parent relationship DDR-0001 set is unchanged.

## Consequences

- `@pixeloven/brand` 0.4.0 removes the `warden` registry entry, its Solid and
  Inset sources, `marks/warden.svg` and every generated Warden asset. This is a
  breaking change: a consumer still resolving a Warden path stays on 0.3.0
  until it moves to Lattice.
- Docs and Storybook stop listing Warden as a current product.
- History stays as written: [`pxo:study/warden-identity`](../catalog/studies/warden-identity/README.md)
  keeps its sources and outcome, the archived Threshold and Branch entries stay
  retired, and the frozen Warden repository keeps its name.
- Not decided here: renaming or retiring the Warden workspace and review
  prototype stories in `apps/docs`. They no longer read Warden's marks from the
  brand package and remain a study until a follow-up decides their future.

## Sources

- Operator decision retiring the Warden name, 2026-12-05.
- Operator decision naming the product brand Lattice, 2026-11-28.
- [DDR-0001](0001-pixeloven-parent-family.md), [DDR-0004](0004-warden-waymark.md).
