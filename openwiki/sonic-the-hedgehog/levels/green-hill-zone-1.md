---
title: "Green Hill Zone 1"
type: "Referência"
openwiki_generated: true
verified:
  - by: openwiki/0.9.0
    at: 2026-12-25T00:00:00.000Z
sources:
  - id: openwiki-source-sonic-converted
    resource: repo://ARCHITECTURE.md
---
# Green Hill Zone 1

Green Hill Zone 1 is the first act of the first zone. Players start with 10 rings and must navigate through loops, springs, and enemies. The goal is to reach the end of the act while collecting as many rings as possible and defeating enemies by jumping on them.

## Gameplay Tips

- Use the spring to gain height and avoid bottomless pits.
- Watch out for spikes and enemy robots.
- Collect rings to protect against one-hit deaths.

```yaml
type: level
id: green-hill-zone-1
name: Green Hill Zone 1
area: green-hill-zone
kind: main
exits:
  - kind: normal
    goes-to: green-hill-zone-2
prerequisites: []
rewards: [rings]
boss: false
```