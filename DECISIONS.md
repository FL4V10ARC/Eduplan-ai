# Architecture Decision Records (ADR)

Este documento funciona como índice das decisões arquiteturais do EduPlan AI.

Cada ADR registra uma decisão técnica importante, seu contexto, as alternativas consideradas e as consequências da escolha.

---

## Objetivo

Os ADRs existem para:

- Documentar decisões arquiteturais importantes.
- Registrar o contexto em que cada decisão foi tomada.
- Facilitar futuras revisões.
- Evitar perda de conhecimento durante a evolução do projeto.
- Servir como material de estudo e referência para arquitetura de software.

---

## Índice

| ADR                                                            | Título                       | Categoria   | Status    | Data     |
| -------------------------------------------------------------- | ---------------------------- | ----------- | --------- | -------- |
| [ADR-001](docs/adr/ADR-001-monolithic-modular-architecture.md) | Arquitetura Monólito Modular | Arquitetura | ✅ Aceita | Jul/2026 |
| [ADR-002](docs/adr/ADR-002-backend-stack.md)                   | Escolha da Stack Backend     | Tecnologia  | ✅ Aceita | Jul/2026 |

---

## Processo de Decisão

Cada ADR segue o seguinte ciclo:

```
Problema
      ↓
Discussão
      ↓
Alternativas
      ↓
Decisão
      ↓
Implementação
      ↓
Validação
      ↓
Registro do ADR
```

Os ADRs representam decisões efetivamente adotadas durante o desenvolvimento do projeto. Eles não documentam ideias futuras ou hipóteses, mas sim escolhas realizadas e justificadas.

---

## Convenções

- Os ADRs são numerados sequencialmente.
- Um ADR aceito nunca é editado para alterar sua decisão principal.
- Caso uma decisão seja substituída, um novo ADR será criado referenciando o anterior.
- Cada ADR deve conter:
  - Contexto
  - Decisão
  - Motivos
  - Alternativas consideradas
  - Consequências
  - Critérios para revisão
  - Data

---

## Estado Atual

| Status         | Significado                |
| -------------- | -------------------------- |
| 🟡 Proposto    | Ainda em discussão         |
| ✅ Aceita      | Decisão adotada            |
| 🔄 Substituída | Existe um ADR mais recente |
| ❌ Rejeitada   | Alternativa descartada     |

---

À medida que o EduPlan AI evoluir, novas decisões arquiteturais serão registradas neste diretório.
