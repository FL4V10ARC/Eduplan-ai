# Arquitetura — EduPlan AI

## Objetivo

Este documento descreve a arquitetura de alto nível do EduPlan AI.

O objetivo é fornecer uma visão clara da organização da aplicação, das responsabilidades de cada camada e da interação entre os principais módulos do sistema.

A arquitetura foi projetada para priorizar simplicidade, baixo acoplamento, alta coesão, testabilidade e facilidade de evolução.

---

# Visão Geral

O EduPlan AI será desenvolvido como um **Monólito Modular**, organizado por domínio de negócio (_Feature-Based Architecture_), utilizando princípios da **Arquitetura Hexagonal (Ports & Adapters)**.

Essa abordagem permite:

- evolução incremental;
- isolamento das regras de negócio;
- facilidade para testes;
- baixo acoplamento;
- substituição de tecnologias externas sem impacto no domínio.

---

# Visão da Arquitetura

```text
                    React + TypeScript
                           │
                           ▼
────────────────────────────────────────────
             Spring Boot REST API
────────────────────────────────────────────
                           │
        ┌──────────────────┼──────────────────┐
        ▼                  ▼                  ▼

   Auth Module       Lesson Module       AI Module

        │                  │                  │
        ▼                  ▼                  ▼

     Domain             Domain             Domain

        │                  │                  │
        ▼                  ▼                  ▼

  Repositories      Repositories      AiGenerationRepository
                                           │
                                           ▼
                                      AiProvider
                                           │
                    ┌──────────────────────┼──────────────────────┐
                    ▼                      ▼                      ▼
             DeepSeekProvider       GeminiProvider          OpenAIProvider

                           │
                           ▼
                      PostgreSQL
```

> O diagrama acima representa uma visão simplificada. Todos os módulos que persistem dados podem possuir seus próprios repositories e entidades. O módulo de IA, além de se comunicar com provedores externos, também persiste o histórico das gerações por meio da entidade `AiGeneration`.

---

# Organização dos Módulos

A aplicação será organizada por domínio.

Cada módulo possuirá sua própria estrutura interna.

Exemplo:

```text
auth/
teacher-profile/
lesson-plan/
subject/
class-group/
ai/
export/
```

Cada módulo poderá conter:

- controller
- application
- domain
- infrastructure
- dto
- mapper
- exception
- validator

As camadas **API**, **Application**, **Domain** e **Infrastructure** descritas abaixo existem **dentro de cada módulo**, e não como pastas globais únicas da aplicação.

Isso significa que a arquitetura será vertical por domínio, aplicando separação de responsabilidades dentro de cada módulo.

---

# Camadas da Aplicação

## API

Responsável pela comunicação HTTP.

Contém:

- Controllers
- DTOs de entrada e saída
- Validação de dados recebidos
- Conversão entre Request/Response

Essa camada não deve conter regra de negócio.

---

## Application

Responsável pelos casos de uso da aplicação.

Coordena o fluxo entre API, domínio e infraestrutura.

Exemplos:

- cadastrar usuário;
- gerar plano de aula;
- exportar documento;
- consultar histórico de gerações.

---

## Domain

Contém as regras de negócio e os conceitos centrais do sistema.

É a camada mais importante da aplicação.

Não deve depender diretamente de:

- Spring;
- banco de dados;
- provedores de IA;
- frameworks externos;
- SDKs de terceiros.

No módulo de IA, por exemplo, regras relacionadas à validação, normalização ou interpretação de uma geração não devem depender diretamente de classes específicas de provedores como DeepSeek, Gemini ou OpenAI.

O domínio deve conhecer apenas contratos internos definidos pela aplicação.

---

## Infrastructure

Implementa integrações externas e detalhes técnicos.

Exemplos:

- persistência com PostgreSQL;
- repositories JPA;
- integração com DeepSeek;
- integração com Gemini;
- integração com OpenAI;
- exportação DOCX;
- serviços de e-mail futuros;
- armazenamento de arquivos futuro.

---

# Persistência

Banco principal:

```text
PostgreSQL
```

Versionamento de banco:

```text
Flyway
```

ORM:

```text
Spring Data JPA + Hibernate
```

As entidades principais utilizarão `UUID` como identificador.

As migrations serão versionadas e nunca devem ser alteradas após aplicadas em um ambiente compartilhado.

---

# Multi-Tenant

O modelo de dados nascerá preparado para múltiplos tenants.

Durante o MVP existirá apenas um tenant padrão.

A partir da Fase 2, as entidades principais deverão conter `tenant_id` como chave estrangeira para a entidade `School`, mesmo que inicialmente exista apenas uma escola/tenant padrão criada via migration.

Estratégia inicial:

```text
School padrão
        │
        ▼
tenant_id nas entidades principais
```

Esse modelo permite evoluir futuramente para múltiplas escolas sem remodelar todo o banco de dados.

No MVP, o isolamento completo entre tenants ainda não será implementado. O sistema funcionará com um único tenant padrão, mas o modelo já estará preparado para evolução.

---

# Inteligência Artificial

A IA será abstraída através da interface:

```text
AiProvider
```

Implementações previstas:

- DeepSeekProvider;
- GeminiProvider;
- OpenAIProvider.

O domínio nunca conhecerá diretamente qual provedor está sendo utilizado.

A troca de provedor deverá ocorrer por configuração ou estratégia da camada de aplicação/infraestrutura, sem impacto nas regras de negócio.

---

# Processamento Assíncrono

A geração de conteúdo por IA será executada de forma assíncrona.

Estratégia inicial:

- job persistido em banco;
- status da geração controlado pela entidade `AiGeneration`;
- executor dedicado para processamento das chamadas de IA;
- polling para consulta de status;
- recuperação de jobs órfãos após reinicialização da aplicação.

Status previstos para uma geração:

```text
PENDING
PROCESSING
SUCCESS
FAILED
```

Caso a aplicação seja reiniciada enquanto existirem jobs em `PROCESSING`, esses registros deverão ser avaliados na inicialização e marcados como `FAILED` ou reenfileirados conforme a estratégia definida na implementação.

Estratégias futuras:

- Kafka;
- RabbitMQ;
- Server-Sent Events;
- WebSockets.

---

# Tratamento de Erros

A aplicação utilizará um mecanismo centralizado para tratamento de erros HTTP.

A estratégia inicial será utilizar um `GlobalExceptionHandler` com `@ControllerAdvice`, responsável por traduzir exceções da aplicação e do domínio em respostas HTTP padronizadas.

Exemplos:

- erro de validação → `400 Bad Request`;
- recurso não encontrado → `404 Not Found`;
- acesso não autorizado → `401 Unauthorized`;
- acesso proibido → `403 Forbidden`;
- conflito de regra de negócio → `409 Conflict`;
- erro interno inesperado → `500 Internal Server Error`.

Cada módulo poderá possuir exceções específicas, mas a conversão final para resposta HTTP deverá ser centralizada para manter consistência na API.

---

# Segurança

A segurança inicial será baseada em:

- Spring Security;
- autenticação JWT;
- criptografia de senha com BCrypt;
- controle básico de roles;
- proteção de endpoints;
- validação de propriedade dos recursos acessados pelo usuário.

Tokens, senhas, chaves de API e dados sensíveis não devem ser registrados em logs.

---

# Observabilidade

A observabilidade será introduzida de forma incremental.

Na fundação técnica, serão considerados:

- Spring Boot Actuator;
- logs estruturados;
- rastreamento básico de erros;
- métricas técnicas essenciais.

Em fases futuras, poderão ser avaliados:

- Prometheus;
- Grafana;
- Sentry;
- tracing distribuído.

---

# Princípios Arquiteturais

Durante todo o projeto serão seguidos os seguintes princípios:

- simplicidade antes de complexidade;
- baixo acoplamento;
- alta coesão;
- arquitetura evolutiva;
- código orientado ao domínio;
- testabilidade;
- documentação contínua;
- evitar dependência de fornecedores;
- implementar apenas o necessário para o MVP;
- evoluir a arquitetura apenas quando houver necessidade comprovada.
