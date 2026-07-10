# ADR-002 — Escolha da Stack Backend

## Status

**Aceita**

---

## Contexto

O EduPlan AI precisa de um backend robusto, seguro, testável e preparado para evolução gradual.

O projeto tem como objetivo servir como uma plataforma de apoio ao planejamento pedagógico com Inteligência Artificial, inicialmente como projeto de portfólio e estudo, mas com possibilidade futura de evolução para um produto SaaS.

Era necessário escolher uma stack backend que equilibrasse:

- maturidade;
- produtividade;
- segurança;
- facilidade de testes;
- boa documentação;
- aderência ao mercado;
- capacidade de evolução para um sistema real.

---

## Decisão

Foi adotada a seguinte stack backend inicial:

- Java 24
- Spring Boot 3.5.16
- Maven
- Spring Web
- Spring Security
- Spring Data JPA
- PostgreSQL
- Flyway
- Bean Validation
- Spring Boot Actuator
- SpringDoc OpenAPI
- JUnit 5
- Mockito
- Lombok

---

## Motivos

### Java 24

Java 24 foi escolhido por ser uma versão moderna, madura e amplamente utilizada no ecossistema corporativo.

Permite utilizar recursos atuais da linguagem mantendo compatibilidade com o mercado Java enterprise.

---

### Spring Boot 3.5.16

Spring Boot foi escolhido por sua maturidade, produtividade e forte adoção no mercado.

A versão 3.5.16 foi escolhida por pertencer à linha 3.x, que possui ampla compatibilidade com bibliotecas, documentação consolidada e grande adoção em empresas.

A linha 4.x poderá ser avaliada futuramente, quando estiver mais consolidada no mercado.

---

### Maven

Maven foi escolhido por sua simplicidade, previsibilidade e ampla adoção em projetos Java corporativos.

O Maven Wrapper será utilizado para garantir que o projeto possa ser executado sem exigir uma instalação manual específica do Maven.

---

### PostgreSQL

PostgreSQL foi escolhido como banco relacional principal por ser robusto, open source, maduro e adequado para aplicações SaaS.

Também oferece recursos avançados como JSONB, índices eficientes e boa compatibilidade com ferramentas modernas.

---

### Flyway

Flyway foi escolhido para versionamento de banco de dados.

A decisão permite controlar a evolução do schema de forma previsível, rastreável e compatível com ambientes de desenvolvimento, teste e produção.

---

### Spring Security

Spring Security foi escolhido para fornecer a base de autenticação e autorização.

No MVP, será utilizado com JWT e controle de roles.

---

### SpringDoc OpenAPI

SpringDoc foi escolhido para documentar a API de forma automática e facilitar testes manuais durante o desenvolvimento.

---

### Actuator

Spring Boot Actuator foi escolhido para expor endpoints técnicos de saúde e observabilidade básica da aplicação.

---

## Alternativas Consideradas

### Gradle

Gradle foi considerado, mas descartado para o MVP por adicionar flexibilidade desnecessária neste momento.

Maven foi considerado suficiente, previsível e mais simples para o objetivo atual.

---

### Quarkus

Quarkus foi considerado por sua performance e menor consumo de recursos.

Foi descartado inicialmente porque o Spring Boot possui maior adoção no mercado, mais material de estudo e melhor alinhamento com o objetivo de portfólio backend Java.

---

### Micronaut

Micronaut foi considerado por sua arquitetura moderna e foco em baixo consumo de memória.

Foi descartado pelo mesmo motivo do Quarkus: menor adoção no mercado em comparação ao Spring Boot para o contexto atual do projeto.

---

### Oracle Database

Oracle Database foi considerado por sua relevância no mercado corporativo.

Foi descartado para o MVP por exigir maior configuração, maior custo potencial e menor praticidade para desenvolvimento local.

PostgreSQL atende melhor ao objetivo inicial do projeto.

---

### Liquibase

Liquibase foi considerado como alternativa ao Flyway.

Foi descartado porque Flyway é mais simples, direto e suficiente para a estratégia inicial de migrations do EduPlan AI.

---

## Trade-offs

A escolha por Spring Boot e Maven prioriza maturidade, previsibilidade e aderência ao mercado em detrimento de menor consumo de recursos ou tempos de inicialização mais rápidos oferecidos por alternativas como Quarkus ou Micronaut.

A escolha por PostgreSQL prioriza praticidade, recursos avançados e facilidade de uso em ambiente local e cloud, em detrimento de bancos comerciais como Oracle Database.

---

## Consequências

### Positivas

- Alta aderência ao mercado Java.
- Facilidade para encontrar documentação e boas práticas.
- Integração natural entre Spring Boot, Spring Security, JPA e Flyway.
- Ambiente adequado para testes automatizados.
- Boa base para um futuro SaaS.
- Stack reconhecida por recrutadores e empresas.

### Negativas

- Maior consumo de recursos em comparação com frameworks mais leves.
- Menor velocidade de startup em comparação com alternativas como Quarkus.
- Dependência forte do ecossistema Spring.
- Necessidade de disciplina para evitar acoplamento excessivo ao framework.

---

## Critérios para Revisão

Esta decisão deverá ser reavaliada caso ocorra uma ou mais das situações abaixo:

- A aplicação exija tempos de inicialização muito menores.
- O custo de infraestrutura se torne um problema relevante.
- A equipe passe a adotar outro padrão tecnológico.
- O projeto evolua para arquitetura distribuída com requisitos específicos de performance.
- A linha Spring Boot 4.x se torne amplamente consolidada no mercado e traga benefícios relevantes para o projeto.

Até que esses critérios sejam atingidos, Java 24 com Spring Boot 3.5.x continuará sendo considerado adequado para o backend do EduPlan AI.

---

## Referências

- README.md
- Architecture.md
- Roadmap.md
- Domain-Model.md
- DECISIONS.md

---

## Data

**Julho de 2026**
