# Game Copilot

Assistente de gameplay: **telemetria de gameplay → barramento de eventos → motor de regras determinístico → recomendações no console**. Desenvolvido em estágios, um por ticket, cada um passando pelo ciclo das Skills do Matt Pocock (`@grill-with-docs` → `@to-spec` → `@to-tickets` → `@implement`/`@tdd`/`@code-review` → `@retro`).

> Curso: [Spec-Driven Development (DIO)](https://github.com/thpoiani/dio-spec-driven-development) · Slides desta aula: [Spec-Driven Development: da spec ao produto](https://thpoiani.github.io/dio-spec-driven-development-hands-on/).

## Como executar

Requisitos: **Node 22+**, npm e **Podman com `podman compose`** (broker MQTT na porta 1883).

```bash
npm install
```

### Demo (o momento canônico)

O comando sobe o EMQX, espera o MQTTX CLI confirmar a subscrição em `game/#`, publica a fita no broker e imprime as recomendações no console enquanto os eventos aparecem no MQTTX — tudo sem comandos extras:

```bash
npm run demo
```

Uma fita específica, acelerada (o recomendado para ver o loop do casual na Forest of Illusion):

```bash
npm run demo -- fita=casual speed=2
```

O broker também pode ser controlado à parte:

```bash
npm run broker:up     # podman compose up -d
npm run broker:down   # podman compose down
```

### App Nest

Microserviço MQTT puro (sem HTTP); exige broker já rodando:

```bash
npm run broker:up
npm start
```

A URL do broker é configurável por `MQTT_URL` (padrão: `mqtt://127.0.0.1:1883`). O broker é stock, sem usuário/senha — somente a porta 1883 é publicada. Ver [ADR-0001](./docs/adr/0001-mqtt-emqx.md).

### Qualidade

```bash
npm test             # suíte (vitest)
npm run test:watch   # suíte em watch
npm run typecheck    # tsc --noEmit
npm run check:wiki   # valida o schema da wiki OpenWiki
```

### Wiki visual (grafo do conhecimento)

A base de conhecimento (`openwiki/`) pode ser explorada como grafo interativo com leitor Markdown lado a lado:

```bash
npm install -g openwiki   # CLI (uma vez; Node 22.22+)
openwiki visualize        # abre o navegador (loopback, padrão porta 4321)
```

O grafo é construído dos links Markdown entre as páginas (`## Conexões` em cada conceito) e atualiza ao vivo conforme a wiki é editada. Opções úteis:

```bash
openwiki visualize --port 4400 --no-open    # porta específica, sem abrir o browser
openwiki visualize openwiki --export site/graph   # export estático (hospedável)
```

## O que roda hoje (`v0.9` — multi-jogo)

| Componente | O que faz |
|---|---|
| **MqttEventBus** | contrato `EventBusService` sobre `@nestjs/microservices`: `ClientProxy.emit` com QoS 1, ponte `@EventPattern('game/#')`, `drain()` com ack antes de fechar |
| **EMQX + MQTTX CLI** | broker local sem credenciais (`compose.yaml`) e observador aberto automaticamente pela demo |
| **PlayerProfiler** | infere o perfil (`casual`, `completionist`, `speedrunner`) pela agregação dos eventos com timestamps — thresholds configuráveis por jogo |
| **ProgressionAdvisor** | regras de gating, power-up e objetivo genéricas — consomem o `KnowledgeIndex` independentemente do jogo |
| **knowledge-loader** | wiki OpenWiki (OKF) → `KnowledgeIndex`, fail fast por arquivo/campo — varre `openwiki/` automaticamente |
| **WorldAdvisor** | agente Python separado: assina `game/profile_changed`, lê a prosa da wiki via MCP e publica dica em pt-BR com `evidence.wikiPage` real — [como rodar](./agents/world-advisor/README.md) |
| **Console UI** | imprime perfis e recomendações com a origem e a evidência |

### Jogos suportados

| Jogo | Áreas | Levels | Fitas |
|---|---|---|---|
| **Super Mario World** (`super-mario-world`) | Yoshi's Island, Donut Plains, Forest of Illusion, Chocolate Island, Valley of Bowser, Star Road | 32+ níveis + castelos | casual, completionist, speedrunner |
| **Sonic the Hedgehog** (`sonic-the-hedgehog`) | Green Hill Zone, Marble Zone | 3+ zonas por act | sonic-casual, sonic-completionist, sonic-speedrunner |

O contrato de eventos (7 tópicos, payloads tipados) está em `src/domain/events/game-events.ts` e documentado no [ARCHITECTURE.md](./ARCHITECTURE.md).

## Estrutura

```text
src/
├── domain/          # puro, sem Nest: tipos de evento, regras do profiler, KnowledgeIndex
├── application/     # serviços Nest: EventBus, profiler, advisor
├── infrastructure/  # adapters: knowledge-loader + mqtt (config e lifecycle do broker)
├── presentation/    # console-ui
└── game/            # fitas de playthrough (JSON), runner e demo
```

O transporte in-memory (`@nestjs/event-emitter`) foi removido; os testes usam um double síncrono do contrato em `tests/helpers/`.

## Documentação

| Documento | Conteúdo |
|---|---|
| [SCOPE.md](./SCOPE.md) | Escopo, decisões, non-goals, estágios |
| [ARCHITECTURE.md](./ARCHITECTURE.md) | Arquitetura, componentes, contratos (eventos, perfis), fitas de demo |
| [GLOSSARY.md](./GLOSSARY.md) | Vocabulário canônico e lista de *Avoid* (naming) |
| [ADR-0001](./docs/adr/0001-mqtt-emqx.md) | Decisão do transporte MQTT/EMQX |
| ADR em desenvolvimento | Decisão de separação de jogos (conforme discussed) |
| [slides/outline.md](./slides/outline.md) | Esqueleto da apresentação (skill dio-slides) |
| [AGENTS.md](./AGENTS.md) | Guia para sessões de agente: estado, fluxo, decisões vinculantes |

## Separação do motor por jogo

O Game Copilot foi projetado para suportar múltiplos jogos sem duplicar o motor de regras. As principais decisões de arquitetura são:

1. **Camada de conhecimento única**: `openwiki/` no formato OKF v0.2, organizada por jogo (`openwiki/<game-slug>/`). O motor de regras consome o **frontmatter** (via knowledge-loader); o agente consome a **prosa**. Não existe `graph.ts` paralelo — não há drift entre camadas.

2. **ProgressionAdvisor é game-agnóstico**: As regras de progressão (`progression-rules.ts`) operam sobre o `KnowledgeIndex` interface — elas detectam loops, sugerem power-ups e apontam o próximo objetivo baseando-se na estrutura dos dados, não em vocabulário específico. Para Sonic, as mesmas regras funcionam com os níveis e zones do Sonic.

3. **PlayerProfiler com thresholds configuráveis**: A inferência de perfil usa thresholds de tempo e contagem de eventos, que podem variar por jogo. O `infer-profile.ts` usa constantes (`SPEED_MEDIAN_MS`, `COMPLETION_SECRETS`, `COMPLETION_COLLECTS`) que podem ser sobreescritas ou configuradas por jogo. Para Mario, a mediana rápida é < 60s; para Sonic, os thresholds seriam baseados em anéis e velocidade.

4. **Eventos extensíveis**: O tipo `AreaId` foi estendido para incluir zonas do Sonic (`green-hill-zone`, `marble-zone`) mantendo a compatibilidade com Mario. Os 7 tópicos de evento (`area_entered`, `level_started`, `level_completed`, `inventory_opened`, `boss_engaged`, `profile_changed`, `recommendations`) são compartilhados por todos os jogos.

5. **WorldAdvisor isola o LLM**: O agente Python em `agents/world-advisor/` não conhece os detalhes do jogo — ele apenas lê a prosa da wiki via MCP e publica dicas. Para Sonic, o agente dicas sobre zonas secretas, collection habits e estratégias de velocidade baseadas no conteúdo da wiki dele.

| O que é **comum** (motor compartilhado) | O que é **específico de cada jogo** |
|---|---|
| Event bus / MQTT transport | Nomes e IDs de áreas/zones |
| KnowledgeIndex schema (OKF v0.2) | Conteúdo da prosa e secrets do jogo |
| ProgressionAdvisor rules (loop, power-up, goal) | Thresholds de perfil e sinais de inferência |
| PlayerProfiler engine (agregação de eventos) | Vocabulário de eventos e payloads |
| WorldAdvisor Python agent (MCP + LLM) | Fontes da wiki e contexto cultural |
| Console UI format | Nomes de perfis e mensagens de recomendação |

## Como rodar a demo do Sonic

```bash
# Instalar dependências (já feito)
npm install

# Rodar a demo com a fita do Sonic (casual)
npm run demo -- fita=sonic-casual

# Ou acelerada para ver o loop na Green Hill Zone
npm run demo -- fita=sonic-casual speed=2
```

As recomendações aparecerão no console formatado, indicando a origem (progression-advisor ou world-advisor) e a evidência da wiki consultada.

### Print esperado do console (fita sonic-casual):

```
▶ Game Copilot — fita "sonic-casual" (speed 1x)

[0ms] [progression-advisor] (perfil: casual)
  Você está dando voltas na Green Hill Zone. O caminho é progredir para a Marble Zone.
  evidência: openwiki/sonic-the-hedgehog/areas/green-hill-zone.md

[300ms] [world-advisor] (perfil: casual)
  Para avançar rapidamente na Green Hill Zone, utilize o Spin Dash — permite acelerar rapidamente de posição parada.
  evidência: openwiki/sonic-the-hedgehog/power-ups/spindash.md
```

## Problemas conhecidos

- A demo requer Podman com EMQX 5 e mqttx-cli para o fluxo completo com broker real
- Os testes unitários usam double síncrono do EventBus e funcionam sem broker
- A check:wiki valida o schema de todas as páginas em `openwiki/`

## Documentação

| Documento | Conteúdo |
|---|---|
| [SCOPE.md](./SCOPE.md) | Escopo, decisões, non-goals, estágios |
| [ARCHITECTURE.md](./ARCHITECTURE.md) | Arquitetura completa, componentes, contratos |
| [AGENTS.md](./AGENTS.md) | Guia para sessões de agente |
| [GLOSSARY.md](./GLOSSARY.md) | Vocabulário canônico e *Avoid* list |
| [openwiki/sonic-the-hedgehog/schema.md] | Schema do conhecimento Sonic |
| [openwiki/quickstart.md] | Índice rápido de retrieval da wiki |

## Como acompanhar

- **Issues**: specs e tickets de cada estágio (issue-pai + sub-issues com dependências nativas) — labels `ready-for-agent` / `ready-for-human`.
- **Pull Requests**: um PR por ticket, merged em ordem — os PRs merged são a evolução do projeto (as branches são removidas após o merge).
- **Wiki**: `openwiki/` (OpenWiki, formato OKF) — base de conhecimento multi-jogo (Super Mario World + Sonic the Hedgehog).
