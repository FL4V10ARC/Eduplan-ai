# ADR-001 — Arquitetura Monólito Modular

## Status

**Aceita**

---

## Contexto

O EduPlan AI será desenvolvido inicialmente por um único desenvolvedor e evoluirá de forma incremental com o objetivo de se tornar uma plataforma SaaS para auxiliar professores brasileiros no planejamento pedagógico utilizando Inteligência Artificial.

Era necessário definir uma arquitetura que equilibrasse simplicidade de desenvolvimento, facilidade de manutenção, baixo custo operacional e possibilidade de evolução futura, sem introduzir complexidade desnecessária nas primeiras versões do produto.

---

## Decisão

Foi adotada uma arquitetura de **Monólito Modular**, organizada por domínio (_Feature-Based Architecture_).

Cada módulo será responsável por um contexto específico do negócio, encapsulando seus próprios componentes internos, como:

- Controllers
- Services
- Repositories
- Entities
- DTOs
- Mappers
- Exceptions

Exemplo da organização inicial:

```text
auth/
teacher-profile/
lesson-plan/
subject/
class-group/
ai/
export/
```

> **Observação:** Os nomes acima representam **módulos da aplicação**. As entidades Java seguirão a convenção **PascalCase**, por exemplo: `TeacherProfile`, `LessonPlan` e `ClassGroup`.

---

## Motivos

A decisão foi baseada nos seguintes fatores:

- Redução da complexidade inicial.
- Deploy simplificado.
- Desenvolvimento mais rápido.
- Facilidade para testes automatizados.
- Baixo custo operacional.
- Melhor organização por domínio de negócio.
- Possibilidade de evolução gradual conforme o crescimento do produto.
- Facilidade para extração futura de módulos para microsserviços, caso necessário.

---

## Trade-offs

A escolha por um **Monólito Modular** prioriza simplicidade operacional e velocidade de desenvolvimento em detrimento da escalabilidade independente de cada módulo.

Embora uma arquitetura baseada em microsserviços permita escalar componentes individualmente, ela também introduz maior complexidade relacionada a infraestrutura, comunicação entre serviços, observabilidade, monitoramento, deploy e consistência de dados.

Considerando o estágio atual do EduPlan AI, a validação do produto possui maior prioridade do que a distribuição da aplicação em múltiplos serviços.

---

## Consequências

### Positivas

- Arquitetura simples e organizada.
- Separação clara entre os domínios da aplicação.
- Baixo acoplamento entre módulos.
- Alta coesão dentro de cada domínio.
- Facilidade para testes unitários e de integração.
- Curva de aprendizado menor para novos colaboradores.
- Evolução incremental da plataforma.

### Negativas

- O crescimento excessivo da aplicação pode aumentar o acoplamento caso não haja disciplina arquitetural.
- Alguns módulos poderão competir pelos mesmos recursos computacionais.
- Caso o sistema cresça significativamente, poderá ser necessária a extração de módulos para microsserviços.

---

## Alternativas Consideradas

### Microsserviços

Esta alternativa foi descartada para o MVP devido aos seguintes fatores:

- Maior complexidade operacional.
- Necessidade de infraestrutura adicional.
- Comunicação distribuída entre serviços.
- Maior custo de desenvolvimento e manutenção.
- Sobrecarga desnecessária para uma equipe pequena e um produto ainda em fase de validação.

A adoção de microsserviços permanece como uma possibilidade futura, caso os requisitos do produto justifiquem essa mudança.

---

## Critérios para Revisão

Esta decisão deverá ser reavaliada caso ocorra uma ou mais das seguintes situações:

- A equipe de desenvolvimento ultrapasse cinco desenvolvedores trabalhando simultaneamente.
- O módulo de Inteligência Artificial evolua para um serviço independente com elevado volume de processamento.
- Haja necessidade de escalabilidade independente entre módulos específicos da aplicação.
- Os requisitos de disponibilidade, desempenho ou confiabilidade passem a justificar uma arquitetura distribuída.
- A complexidade do domínio torne o monólito significativamente mais difícil de evoluir e manter.

Até que um desses critérios seja atendido, a arquitetura de **Monólito Modular** continuará sendo considerada a solução mais adequada para o EduPlan AI.

---

## Referências

- Martin Fowler — _Monolith First_
- Sam Newman — _Building Microservices_
- Simon Brown — _Software Architecture for Developers_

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
