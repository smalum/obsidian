# Changelog

## Unreleased

## 0.2.21 — 2026-12-04

- Preview SVG is scrubbed with DOMPurify before it is inserted into the note: no scripts, event handlers, `javascript:` links, `foreignObject`, `<style>` or external `<use>` (BUG-3027).
- Rebuild against current `@smalum/core` + `@smalum/render` (parity with VS Code 0.2.63):
  - BPMN store ports on Camunda contour, not AABB (BUG-3121).
  - BPMN chronology: handshake columns, shared sink, catch/end deconflict (ENH-3129).
  - Compact default PlantUML state lifecycle layout (BUG-3163).
  - Wrap long activity decision labels in host SVG (BUG-3165).
  - Wrap BPMN annotation text to shape width in host SVG (BUG-3173).
  - Ignore overlay `w`/`h` for fixed-size glyphs on load (BUG-3176).
  - BPMN label quotes / second-pass message parse (BUG-3181 / BUG-2972 / BUG-2970).

## 0.2.20 — 2026-11-26

- New plugin icon: brand tile with the «hare» mark (SM-2900 / ENH-2899).
- Rebuild against current `@smalum/core` + `@smalum/render` (parity with VS Code 0.2.61):
  - BPMN input synonym `nonstop` for start events (ENH-2873).
  - BPMN gateway sugar: `if` declarations (ENH-2877).
  - BPMN context editing and canvas modes; sequence-flow links preserved on edit (ENH-2882 / BUG-2885).
  - BPMN structural canvas patcher over the full dialect (ENH-2890).
