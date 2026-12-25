---
title: "Green Hill Zone 2"
type: "Referência"
openwiki_generated: true
verified:
  - by: openwiki/0.9.0
    at: 2026-12-25T00:00:00.000Z
sources:
  - id: openwiki-source-sonic-converted
    resource: repo://ARCHITECTURE.md
---
# Green Hill Zone 2

Green Hill Zone 2 is the second act of Green Hill Zone. This act introduces more complex loop-de-loop arrangements and moving platforms. Players must time their jumps carefully to maintain momentum and avoid falling.

## Gameplay Tips

- The midpoint checker is located after the second loop. Passing it ensures you restart from here on failure.
- Spring mechanics are more precise here; timing is key.
- More enemy types appear, including jumping robots and flying enemies.

```yaml
type: level
id: green-hill-zone-2
name: Green Hill Zone 2
area: green-hill-zone
kind: main
exits:
  - kind: normal
    goes-to: green-hill-zone-3
prerequisites: []
rewards: [rings]
boss: false
```