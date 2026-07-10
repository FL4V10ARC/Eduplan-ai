# Roadmap — EduPlan AI

Este documento descreve a evolução planejada do EduPlan AI, organizando o desenvolvimento em fases incrementais.

A estratégia do projeto segue o princípio:

> **Pequeno → útil → validado → escalável.**

---

# Fase 0 — Fundação do Projeto

**Objetivo:** definir a base conceitual, arquitetural e documental do projeto antes do início da implementação.

## Entregas

- README inicial do projeto.
- Índice de decisões arquiteturais (`DECISIONS.md`).
- Estrutura de ADRs em `docs/adr/`.
- ADR-001 — Arquitetura Monólito Modular.
- ADR-002 — Stack Tecnológica do Backend.
- Documento de arquitetura inicial.
- Documento de modelagem de domínio inicial.
- Estrutura base do repositório.

## Status

✅ Concluída 08/07/2026

---

# Fase 1 — Fundação Técnica do Backend

**Objetivo:** criar a base técnica do backend utilizando Spring Boot e estabelecer a estrutura modular da aplicação.

## Entregas

- Projeto Spring Boot configurado.
- Java 21.
- Maven Wrapper.
- Estrutura modular inicial.
- PostgreSQL via Docker Compose.
- Spring Data JPA configurado.
- Flyway configurado.
- Primeira migration aplicada via Flyway.
- Integração validada entre Spring Boot e PostgreSQL.
- Spring Boot Actuator configurado.
- Health Check validado (`/actuator/health`).
- Swagger / OpenAPI configurado.
- Ambiente local totalmente funcional.
- Primeiro commit técnico funcional.

## Status

✅ Concluída 09/07/2026

> Infraestrutura validada localmente utilizando Docker, PostgreSQL, Flyway, Hibernate, Actuator e Swagger.

---

# Fase 2 — Módulo de Identidade (Identity)

**Objetivo:** implementar o módulo responsável pela identidade e autenticação da plataforma.

## Entregas

- Cadastro de usuários.
- Login com e-mail e senha.
- Criptografia de senha utilizando BCrypt.
- Autenticação baseada em JWT.
- Controle inicial de Roles.
- Entidade `School` (tenant padrão).
- Entidade `User`.
- Entidade `TeacherProfile`.
- Inclusão do campo `tenant_id` como chave estrangeira nas entidades principais.
- Estrutura preparada para evolução futura para multi-tenant.
- Migrations utilizando Flyway.
- Testes unitários e de integração do fluxo de autenticação.

## Status

⏳ Não iniciado

---

# Fase 3 — Domínio Pedagógico Inicial

**Objetivo:** implementar as funcionalidades centrais para organização pedagógica.

## Entregas

- Cadastro de Turmas (`ClassGroup`).
- Cadastro de Disciplinas (`Subject`).
- Criação manual de Planos de Aula (`LessonPlan`).
- Relacionamento entre professor, turma, disciplina e plano de aula.
- Listagem e busca de planos.
- Testes do domínio pedagógico.

## Status

⏳ Não iniciado

---

# Fase 4 — Integração Inicial com Inteligência Artificial

**Objetivo:** integrar o primeiro provedor de IA utilizando uma arquitetura desacoplada.

## Entregas

- Interface `AiProvider`.
- Primeiro provedor de IA (DeepSeek ou Mock Provider).
- Geração assíncrona baseada em Jobs persistidos.
- Executor dedicado para processamento das gerações de IA.
- Polling para consulta do status da geração.
- Prompt estruturado para geração de planos de aula.
- Parser defensivo para respostas do LLM.
- Registro da entidade `AiGeneration`.
- Histórico de gerações.
- Recuperação de Jobs interrompidos após reinicialização da aplicação.
- Feedback simples do usuário sobre a qualidade das gerações.

## Status

⏳ Não iniciado

---

# Fase 5 — Exportação de Documentos

**Objetivo:** permitir que o professor exporte os planos de aula em formato editável.

## Entregas

- Exportação em DOCX.
- Template inicial de Plano de Aula.
- Geração do documento a partir do conteúdo estruturado.
- Download do documento pelo usuário.

## Status

⏳ Não iniciado

---

# Fase 6 — Frontend Web Responsivo

**Objetivo:** construir a primeira interface funcional da plataforma.

## Entregas

- Projeto React com TypeScript.
- Tailwind CSS.
- Layout inicial.
- Tela de Login.
- Tela de Cadastro.
- Dashboard inicial.
- Formulário de geração de Plano de Aula.
- Visualização do Plano gerado.
- Download do DOCX.

## Status

⏳ Não iniciado

---

# Fase 7 — Validação com Usuários Reais

**Objetivo:** validar o produto antes da expansão de funcionalidades.

## Entregas

- Deploy inicial.
- Testes com um grupo piloto de professores.
- Coleta de feedback.
- Refinamento dos prompts baseado em feedback real.
- Ajustes na experiência de uso.
- Identificação das funcionalidades de maior valor para o usuário.

## Status

⏳ Não iniciado

---

# Fora do Escopo do MVP

As funcionalidades abaixo **não fazem parte do MVP** e somente serão avaliadas após a validação do produto.

- Aplicativo Mobile Nativo.
- Pagamentos e Assinaturas.
- Multi-Tenant completo para escolas.
- Integração com Google Classroom.
- Marketplace de Planos de Aula.
- Dashboard avançado de Analytics.
- Kafka ou Mensageria Distribuída _(poderá ser incorporado futuramente caso o volume de processamento ou integração entre módulos justifique processamento assíncrono distribuído)._
- RAG (Retrieval-Augmented Generation).
- Fine-tuning de modelos.
- Sistema escolar completo (ERP/Moodle).
- WebSockets ou Server-Sent Events (SSE).
- Sistema avançado de notificações.

---

# Diretriz Principal

O foco inicial do EduPlan AI é entregar uma funcionalidade realmente útil:

> **Permitir que professores brasileiros gerem, editem e exportem planos de aula estruturados com apoio de Inteligência Artificial.**

O projeto deve evitar crescimento desnecessário antes da validação com usuários reais.

---

# Princípios do Desenvolvimento

Durante todo o desenvolvimento do EduPlan AI serão seguidos os seguintes princípios:

- Implementar apenas o necessário para validar o produto.
- Priorizar simplicidade antes de escalabilidade.
- Registrar decisões arquiteturais por meio de ADRs.
- Evitar sobre-engenharia.
- A documentação acompanha a evolução do código.
- Código de produção sempre acompanhado por testes.
- Evoluir a arquitetura apenas quando houver necessidade comprovada.
