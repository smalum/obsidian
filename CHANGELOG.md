# Changelog

## Unreleased

## 0.2.23 — 2026-12-28

- Rebuilt against the shared parser, layout and renderer to match the current Smalum editor.
- Introduced the opt-in grid-based geometry profile for portable diagrams. Existing diagrams retain their original coordinate semantics; explicit positions, dimensions, ports and pinned routes remain authoritative.
- Unified automatic route and label geometry across rendering channels; improved orthogonal corridor placement, terminal turns and parallel edge handling.
- Improved measured text wrapping and caption placement, including long Unicode database, component and staff labels, activity and state containers, and class/model text.
- Refined BPMN gateway and lane geometry, C4 routing, infrastructure orthogonal defaults, use-case curves/layout, and contour-aligned UML database/cloud/queue glyphs.
- Preview remains an offline read-only renderer; no changes to vault storage or editor integration.

## 0.2.22 — 2026-12-21

- Plugin unfrozen and prepared for Community Plugins (SM-736).
- Rebuild against current `@smalum/core` + `@smalum/render` (parity with VS Code 0.2.64):
  - Class/ER/sequence header band in host SVG matches the canvas; textFit ignores the class-head AABB (BUG-3386).
  - Structural SVG scrub of the rendered output (ENH-3569 / BUG-3568).
  - Mandatory WARNING on the second line of the `SM:` overlay on reconcile (BUG-3559); islands lint for Mermaid C4, flowchart, struct and IDEF1X/IDEF3 (BUG-3558 / BUG-3560 / BUG-3561 / BUG-3562).
  - Struct auto-layout uses a tree for rooted forests (BUG-3189).
  - Keep alignment spaces in native flow labels; leading spaces after target/«:» do not wrap the label (BUG-3505).
  - Do not let MCP write a soft-pin seat into the `SM:` overlay (BUG-3406).
  - Double-click on a link edits only the clicked edge (BUG-3498).
  - C4: straighten links along an available axis (BUG-3590), more readable fresh flat/nested/star layouts with label room (ENH-3591), faster dense open — A* grid stamped by AABB, first hop split by frames (BUG-3672).
  - Orthogonal routes: keep a clean auto-route on small moves (ENH-3588), repair cut automatic routes locally, distinguish pinned seats from automatic locks (ENH-3589).
  - DFD: keep a straight link when rounding the overlay (BUG-3606); edit the selected flow and keep the canvas label current (BUG-3629).
  - Mermaid subgraph captions stay inside their frames; C4 boundary captions unchanged (BUG-3607).
  - Activity `while` guard evaluated on every iteration (BUG-3713).
  - BPMN: reject XOR branches with a single task target (BUG-3760).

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
