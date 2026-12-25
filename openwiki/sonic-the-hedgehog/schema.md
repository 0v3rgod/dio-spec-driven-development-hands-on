---
title: "Sonic the Hedgehog — schema do conhecimento"
type: "Referência"
openwiki_generated: true
verified:
  - by: openwiki/0.9.0
    at: 2026-12-25T00:00:00.000Z
sources:
  - id: openwiki-source-sonic-converted
    resource: repo://ARCHITECTURE.md
generated: { by: "opencode", at: "2026-12-25T00:00:00.000Z" ---
}

# Sonic the Hedgehog — schema do conhecimento

O conhecimento de Sonic the Hedgehog nesta wiki é organizado em cinco tipos de página. Cada página é markdown com frontmatter YAML estruturado (os campos obrigatórios abaixo) + prosa em inglês com a evidência da fonte. Identificadores em inglês kebab-case (`green-hill-zone-1`, `spindash`).

## Tipos de página

| `type` | Campos obrigatórios | Papel |
|---|---|---|
| `area` | `id`, `name`, `order`, `unlocks` | Mundo do mapa (Green Hill Zone, Marble Zone,...) |
| `level` | `id`, `name`, `area`, `kind` (`main`/`side`), `exits`, `prerequisites`, `rewards`, `boss` | Fase/zone — o nó do progresso |
| `boss` | `id`, `name`, `castle`, `defeated-unlocks` | Chefe de zona/act |
| `power-up` | `id`, `name`, `effect`, `recommended-for` | Item que os jogadores coletam |
| `switch-palace` | `id`, `name`, `unlocks` | Ativa blocos especiais |

## Shape canônico de um `level`

```yaml
---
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
---
```