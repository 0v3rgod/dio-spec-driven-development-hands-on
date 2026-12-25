---
title: "Green Switch Palace"
type: "Referência"
openwiki_generated: true
verified:
  - by: openwiki/0.9.0
    at: 2026-12-25T00:00:00.000Z
sources:
  - id: openwiki-source-sonic-converted
    resource: repo://ARCHITECTURE.md
---
# Green Switch Palace

The Green Switch Palace activates special blocks marked with a "?" icon throughout the Sonic world. When triggered, these blocks change behavior, revealing hidden paths, extra rings, or shortcuts.

## Effects

- Breaks ? blocks into rings or power-ups.
- Opens secret passages previously blocked.
- Reveals alternate routes through zones.

```yaml
type: switch-palace
id: green-switch-palace
name: Green Switch Palace
unlocks: ["blue-switch-palace"]
sources:
  - id: openwiki-source-sonic-converted
    resource: repo://ARCHITECTURE.md
```