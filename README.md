# RollMind AI

Repositório da Startup Bible da RollMind AI — visão, estratégia, negócio, produto, IA e engenharia documentados desde o dia zero.

## Metodologia de Documentação

A partir do Documento 02-Strategy (Platform Strategy & Moat), adotamos uma abordagem inspirada em frameworks de Enterprise Architecture (como o TOGAF), adaptada para uma startup de IA. Cada decisão de negócio deve ter reflexo direto na arquitetura de produto, de dados, de IA e de engenharia.

Na prática, quatro grandes "bíblias" evoluem juntas:

* **Business Architecture** — mercado, estratégia, monetização e operações (`00-Executive`, `01-Company`, `02-Strategy`, `03-Business`, `11-Operations`, `12-Marketing`, `13-Sales`, `14-Legal`, `15-Investors`).
* **Product Architecture** — experiência do atleta, professor e academia (`04-Product`).
* **AI Architecture** — agentes, conhecimento, visão computacional e modelos (`05-AI`, `06-Knowledge`, `07-Computer-Vision`).
* **Engineering Architecture** — aplicativos, backend, infraestrutura e dados (`08-Engineering`, `09-Design`, `10-Data`).

Essa organização mantém a Startup Bible consistente à medida que a empresa cresce e facilita o alinhamento entre equipes técnicas e de negócio.

## Estrutura

```text
00-Executive/       — Executive Summary, One Pager, Elevator Pitch, Investor Summary, FAQ
01-Company/         — Vision, Mission & Principles · Strategic Vision 2035 · Company Overview/Culture/Values · Brand Positioning · OKRs
02-Strategy/        — Platform Strategy & Moat
03-Business/        — Business Plan, Market/Competitive Analysis, SWOT, Canvases, Revenue/Pricing, Financial Model, GTM, Expansion, Partnerships, Risk, KPI Framework
04-Product/         — Product Vision & Roadmap, PRD, apps de Atleta/Professor, Academy/Competition Portal, Marketplace, Gamification...
05-AI/              — AI Architecture, Multi-Agent System, agentes especializados, Memory, RAG, Prompt Engineering, Evaluation Framework
06-Knowledge/       — Knowledge Graph, taxonomia técnica, biomecânica, fundamentação científica, glossário
07-Computer-Vision/ — Pose/Skeleton/Grip/Movement/Technique Recognition, Video Segmentation, Dataset Strategy, Model Training
08-Engineering/     — System Architecture, Backend, APIs, infraestrutura, segurança, DevOps
09-Design/          — Design System, Brand Guidelines, UI Kit, UX, Acessibilidade
10-Data/            — Analytics, Data Lake, ML Pipeline, Warehouse, Privacy, LGPD, Governança
11-Operations/      — Estrutura da empresa, RH, OKRs, suporte, processos internos
12-Marketing/       — Brand Strategy, conteúdo, comunidade, redes sociais, eventos
13-Sales/           — Academias, Enterprise, CRM, onboarding, retenção
14-Legal/           — Termos, Privacidade, IA Responsável, Compliance, Propriedade Intelectual
15-Investors/        — Pitch Deck, Financial Model, KPIs, Cap Table, Fundraising
16-Roadmap/         — Linha do tempo 2027–2035, marcos e plano de releases
17-Governance/      — ADRs (decisões arquiteturais) e Templates (Vision, Roadmap, PRD, ADR)
```

## Governança da Documentação

A estrutura de pastas (`00` a `16`) representa os domínios permanentes da empresa e não é reordenada em função da prioridade do momento. A ordem de execução é controlada apenas pela seção "Current Phase" abaixo. Ver [ADR-0001](17-Governance/ADRs/ADR-0001%20-%20Repository%20Structure%20vs%20Execution%20Order.md).

Todo novo documento de Vision, Roadmap, PRD ou ADR deve partir dos templates em [17-Governance/Templates](17-Governance/Templates/).

## Current Phase

* ✅ Executive (`00-Executive`)
* ✅ Company (`01-Company`)
* ✅ Strategy (`02-Strategy`)
* 🟢 Product Vision (`04-Product`) — em andamento
* ⬜ Product Roadmap (`04-Product`)
* ⬜ PRD (`04-Product/PRD`)
* ⬜ Business Plan (`03-Business`)
