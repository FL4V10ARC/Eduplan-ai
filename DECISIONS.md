# Decisões Arquiteturais — EduPlan AI

Este documento funciona como índice das decisões arquiteturais do projeto EduPlan AI.

As decisões são registradas utilizando o formato ADR (_Architecture Decision Record_), com o objetivo de documentar o contexto, a decisão tomada, os motivos, os trade-offs e os critérios de revisão de cada escolha técnica relevante.

---

## Status possíveis

| Status         | Significado                                                         |
| -------------- | ------------------------------------------------------------------- |
| ✅ Aceita      | Decisão adotada oficialmente pelo projeto.                          |
| 🔄 Em revisão  | A decisão está sendo reavaliada.                                    |
| ❌ Rejeitada   | A decisão foi descartada após análise.                              |
| 📦 Substituída | A decisão foi válida, mas foi substituída por uma ADR mais recente. |

---

## ADRs

| ADR                                                 | Categoria   | Decisão                      | Status    | Data     | Autor          |
| --------------------------------------------------- | ----------- | ---------------------------- | --------- | -------- | -------------- |
| [ADR-001](./docs/adr/ADR-001-monolithic-modular.md) | Arquitetura | Arquitetura Monólito Modular | ✅ Aceita | Jul/2026 | Flávio Holanda |

---

## Objetivo

Registrar não apenas **o que** foi decidido, mas principalmente **por que** cada decisão foi tomada.

Este documento servirá como base para:

- manutenção futura do projeto;
- revisão técnica;
- entrevistas técnicas;
- artigos científicos e técnicos;
- documentação acadêmica;
- evolução arquitetural do EduPlan AI.

---

## Processo de tomada de decisão

Toda decisão arquitetural seguirá o seguinte fluxo:

1. Identificação do problema.
2. Discussão das alternativas.
3. Avaliação dos trade-offs.
4. Definição da solução.
5. Registro em um ADR.
6. Implementação da decisão.
7. Revisão futura, quando necessário.
