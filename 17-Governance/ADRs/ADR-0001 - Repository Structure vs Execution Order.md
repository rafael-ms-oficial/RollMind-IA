# ADR-0001 — Repository Structure vs Execution Order

## Status

Aceito.

## Contexto

A Startup Bible organiza seus documentos em pastas numeradas (`00-Executive` a `16-Roadmap`), onde cada número representa um domínio permanente da empresa (negócio, produto, IA, engenharia, etc.).

À medida que o projeto avança, a ordem em que os documentos são efetivamente escritos nem sempre segue a ordem numérica das pastas. Por exemplo: antes de aprofundar o Business Plan (`03-Business`), faz mais sentido definir primeiro o Product Vision (`04-Product`), pois o plano de negócio depende do produto — não o contrário.

Isso gera uma tentação recorrente: renumerar pastas para que a estrutura do repositório reflita a ordem de execução do momento.

## Decisão

A estrutura de diretórios representa os **domínios permanentes** da empresa (arquitetura da Startup Bible) e não é alterada em função da ordem de execução.

A **ordem de execução** da documentação é controlada exclusivamente pelo README (seção "Current Phase" / "Onde estamos") e pelo roadmap do projeto.

Ou seja:

* `03-Business/` e `04-Product/` mantêm seus números independentemente de qual seja escrito primeiro.
* Qualquer prioridade de execução ("agora vamos focar em Product Vision antes do Business Plan") é comunicada apenas no README, nunca via renomeação de pastas.

## Alternativas Consideradas

**Renumerar as pastas conforme a prioridade atual.**
Rejeitada: gera links quebrados entre documentos (referências cruzadas já existem entre `00-Executive`, `01-Company`, `02-Strategy`, `03-Business`, `04-Product`, `16-Roadmap`), exige atualização manual repetida a cada mudança de prioridade, e mistura dois conceitos diferentes (taxonomia vs. cronograma) em uma única representação.

**Não ter nenhuma indicação de ordem de execução.**
Rejeitada: sem uma seção explícita de fase atual, novos colaboradores não sabem o que priorizar, e decisões de sequenciamento ficam apenas na memória de quem as tomou.

## Consequências

* Referências cruzadas entre documentos permanecem estáveis ao longo do tempo.
* A prioridade de execução pode mudar livremente (semana a semana, se necessário) apenas editando o README, sem custo de manutenção nas pastas.
* Fica estabelecida a convenção: **estrutura = arquitetura da empresa; README = roadmap de execução.**
* Futuras discussões sobre "deveríamos reorganizar as pastas?" podem ser resolvidas apontando para este ADR.

> Ver também: [README.md](../../README.md)
