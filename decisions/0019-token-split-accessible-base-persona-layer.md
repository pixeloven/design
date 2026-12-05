---
id: pxo:ddr/0019
title: Design tokens split into an accessible base and a light persona layer
status: accepted
date: 2026-11-22
sources:
  - "Operator decision, 2026-11-22, Bridge art call A9 (verbatim pick: 'Accept all (Recommended)'; answer to A9: 'Yes')"
affects:
  - pxo:a11y/settings
  - pxo:a11y/checklist
  - packages/tokens
---

# DDR-0019: Design tokens split into an accessible base and a light persona layer

**Status:** accepted · **Date:** 2026-11-22

## Context

One design system serves several products and the personas they are built
for, and each of them wants room to look like itself. The accessibility
guarantees, though, must hold everywhere: the floor that
[DDR-0016](0016-accessibility-standard-reach.md) applies to every product, and
status meaning that does not move with the accent
([DDR-0007](0007-status-meaning-independent-of-accent.md)). If every product or
persona could restyle any token, each restyle would have to re-prove those
guarantees on its own.

The call came up with the Bridge art calls, but it is a design-system call,
not an art call, and it is recorded here on its own.

## Decision

The operator decided on 2026-11-22, choosing "Accept all (Recommended)" on the
Bridge art calls and answering **Yes** to call A9:

> "Token split: an accessible base plus a light persona layer, with an ADR"

- Design tokens are split into two layers: an **accessible base**, and a
  **light persona layer** on top of it.
- The base carries the accessibility guarantees. A persona layer is light: it
  adjusts the base, it does not replace it.
- This record is the decision record the call asked for.

## Consequences

- **A persona layer may not override the base's accessibility-relevant
  values.** Whatever the base guarantees for accessibility holds under every
  persona layer.
- Implementation is follow-up work. This record changes no token, package,
  component or guidance (the a11y settings and checklist entries only gain a
  link back to it); `@pixeloven/tokens` is unchanged until that work lands.
- Open, and not decided here:
  - exactly where the boundary between the base and a persona layer falls,
    and which values count as accessibility-relevant;
  - what a persona is in token terms, and how one is named, selected and
    published;
  - how persona layers relate to the existing themes, accents and appearance
    ([DDR-0002](0002-themes-accents-appearance-independent.md));
  - how the rule that a persona layer may not override accessibility-relevant
    values is checked.

## Sources

- The operator's decision above, 2026-11-22, on the Bridge art calls (call A9).
