# EduPlan AI

> Plataforma inteligente para auxiliar professores brasileiros no planejamento pedagógico utilizando Inteligência Artificial.

![Status](https://img.shields.io/badge/status-em%20desenvolvimento-yellow)
![Java](https://img.shields.io/badge/Java-21-orange)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3-brightgreen)
![License](https://img.shields.io/badge/license-MIT-blue)

---

## 📖 Sobre o Projeto

O **EduPlan AI** é uma plataforma desenvolvida para reduzir o tempo gasto por professores na criação de planos de aula, atividades, avaliações e organização pedagógica.

A proposta é utilizar Inteligência Artificial como uma assistente especializada no contexto educacional brasileiro, permitindo que o professor mantenha o controle do conteúdo enquanto automatiza tarefas repetitivas e burocráticas.

O projeto está sendo desenvolvido com foco em **arquitetura escalável**, **boas práticas de engenharia de software** e possibilidade de evolução para um produto **SaaS multi-tenant**.

---

## 🎯 Objetivos

- Auxiliar professores no planejamento de aulas.
- Gerar planos de aula estruturados utilizando IA.
- Reduzir o tempo gasto pelos professores em tarefas repetitivas de planejamento.
- Organizar disciplinas, turmas e cronogramas.
- Permitir edição dos conteúdos gerados antes da exportação.
- Exportar documentos em formatos editáveis.
- Registrar histórico e custo de cada geração de IA (tokens, latência, modelo utilizado).
- Evoluir para uma plataforma completa de produtividade pedagógica, pronta para multi-tenant.

---

## 🏗️ Arquitetura

O projeto segue uma arquitetura de **Monólito Modular** organizada por domínio (_feature-based_), aplicando princípios de **Hexagonal Architecture (Ports & Adapters)** para isolar as regras de negócio de frameworks e integrações externas.

Essa abordagem permite:

- Trocar o provedor de IA sem impactar a lógica de domínio.
- Testar regras de negócio isoladamente, sem depender de infraestrutura.
- Evoluir para microsserviços no futuro, caso necessário, sem reescrever o núcleo da aplicação.

### Estratégia de IA

A comunicação com modelos de linguagem é abstraída por uma interface `AiProvider`, permitindo alternar entre provedores sem alterar o restante do sistema:

- **DeepSeek** — provedor principal do MVP (custo-benefício).
- **Google Gemini** — provedor alternativo.
- **OpenAI** — provedor alternativo.

A geração de conteúdo é tratada como **processamento assíncrono** (fila de jobs), evitando chamadas síncronas bloqueantes na API. O retorno da IA é validado e parseado defensivamente antes de ser persistido, já que respostas de LLMs podem vir malformadas.

### Multi-tenancy

O modelo de dados já nasce **multi-tenant-ready**, utilizando estratégia _row-level_ com `tenant_id`, mesmo que o MVP opere inicialmente com um único tenant. Isso evita retrabalho estrutural quando o projeto evoluir para múltiplas escolas/instituições.

---

## 🚀 Tecnologias

### Backend

- Java 21
- Spring Boot 3
- Spring Security + JWT
- Spring Data JPA
- PostgreSQL
- Flyway
- Swagger / OpenAPI
- JUnit 5 + Mockito
- Testcontainers
- Docker Compose

### Frontend

- React
- TypeScript
- Tailwind CSS
- React Router
- Axios

### Inteligência Artificial

- DeepSeek (MVP)
- Google Gemini
- OpenAI

### Infraestrutura (Evolução da Plataforma)

- Apache Kafka — processamento assíncrono de geração de IA
- Redis — cache e controle de quota/rate limiting
- Prometheus / Grafana — observabilidade

---

## 🧩 Domínio (visão geral)

O domínio foi modelado priorizando baixo acoplamento e alta coesão, permitindo evolução gradual conforme novas funcionalidades forem sendo incorporadas.

Principais entidades mapeadas até o momento:

`School`, `User`, `TeacherProfile`, `Subject`, `ClassGroup`, `LessonPlan`, `Assessment`, `Rubric`, `AiGeneration`, entre outras — detalhadas em `/docs`.

A entidade `AiGeneration` é central para rastreabilidade: armazena tokens consumidos, latência, custo estimado, versão do modelo, versão do prompt, resposta bruta e resposta parseada, além de feedback do usuário sobre a qualidade da geração.

---

## 🗺️ Roadmap

| Fase            | Foco                                                                         | Status          |
| --------------- | ---------------------------------------------------------------------------- | --------------- |
| 1 — MVP         | Autenticação, CRUD de planos de aula, integração com um único provedor de IA | 🚧 Planejamento |
| 2 — Estrutura   | Multi-provedor de IA, geração assíncrona, exportação de documentos           | ⏳ Não iniciado |
| 3 — Produto     | Multi-tenant real, observabilidade, quotas por usuário/escola                | ⏳ Não iniciado |
| 4 — IA Avançada | Refinamento de prompts, personalização por perfil docente, feedback loop     | ⏳ Não iniciado |

---

## 📚 Documentação

A documentação do projeto está organizada da seguinte forma:

- **README.md** → visão geral do projeto.
- **DECISIONS.md** → índice das decisões arquiteturais (ADRs).
- **docs/architecture.md** → arquitetura da aplicação.
- **docs/roadmap.md** → evolução planejada do produto.
- **docs/adr/** → registros individuais das decisões arquiteturais (Architecture Decision Records).

---

## 📌 Status

🚧 **Em desenvolvimento.**
Nesta etapa o foco está na construção da fundação arquitetural da plataforma, definindo padrões, documentação, decisões técnicas e estrutura do backend antes do início da implementação das funcionalidades.

---

## 📄 Licença

Este projeto está licenciado sob a licença MIT.
