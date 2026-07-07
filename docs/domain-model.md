# Modelo de Domínio — EduPlan AI

## Objetivo

Este documento descreve os principais conceitos do domínio do EduPlan AI.

O foco não é representar banco de dados, entidades JPA ou detalhes técnicos, mas definir a linguagem do negócio usada durante o desenvolvimento.

---

> **Observação**
>
> Este documento descreve o domínio do negócio e não a implementação técnica da aplicação.
>
> Os nomes apresentados aqui representam a linguagem utilizada pelos especialistas do domínio (professores, coordenadores e administradores) e servem como referência para todo o projeto.
>
> Durante a implementação, alguns conceitos poderão receber nomes técnicos diferentes para atender requisitos arquiteturais. Um exemplo é o conceito de domínio **Teacher**, que poderá ser implementado como **TeacherProfile**, preservando a separação entre autenticação (`User`) e informações pedagógicas.

# Visão do Domínio

O EduPlan AI é uma plataforma para auxiliar professores brasileiros na criação, organização e evolução de planejamentos pedagógicos utilizando Inteligência Artificial.

A IA atua como assistente de apoio, mas o professor permanece responsável por revisar, editar e aprovar todo conteúdo gerado.

---

# Atores do Sistema

## Professor (Teacher)

Principal usuário da plataforma.

Responsável por:

- criar planos de aula;
- organizar conteúdos pedagógicos;
- solicitar gerações com IA;
- revisar e editar conteúdos gerados;
- exportar documentos.

## Administrador

É um `User` com permissões administrativas.

Responsável por:

- administrar a plataforma;
- gerenciar usuários;
- acompanhar configurações gerais;
- futuramente gerenciar escolas e permissões.

## Coordenador (Futuro)

Ator futuro da plataforma.

Poderá revisar planejamentos, acompanhar professores e apoiar a organização pedagógica da escola.

Não faz parte do MVP.

---

# Conceitos do Domínio

## School

Representa uma instituição de ensino e também o tenant da plataforma.

No MVP existirá apenas uma escola padrão criada por migration.

No futuro, cada escola poderá possuir seus próprios usuários, professores, turmas, disciplinas e planos de aula.

---

## User

Representa uma conta de acesso ao sistema.

É responsável por:

- autenticação;
- autorização;
- controle de roles;
- acesso seguro à plataforma.

Um `User` pode representar diferentes papéis, como `TEACHER` ou `ADMIN`.

---

## Teacher

Representa o professor no domínio pedagógico.

Um professor está associado a:

- um `User`;
- uma `School`.

O professor cria planos de aula, solicita gerações de IA e exporta documentos.

---

## Subject

Representa uma disciplina.

Exemplos:

- Matemática
- Português
- História
- Ciências

Uma disciplina pertence a uma `School`.

---

## ClassGroup

Representa uma turma.

Exemplos:

- 5º Ano A
- 8º Ano B
- 2ª Série Ensino Médio

Uma turma pertence a uma `School`.

---

## TeachingAssignment

Representa a associação entre professor, turma e disciplina.

Exemplo:

> Professor João leciona Matemática para o 5º Ano A.

Esse conceito evita tratar `Subject` e `ClassGroup` como propriedades exclusivas de um professor.

Também evita que planos de aula sejam criados para combinações inválidas de professor, disciplina e turma.

---

## LessonPlan

Representa um plano de aula.

Um plano de aula está vinculado a um `TeachingAssignment`.

Isso significa que o plano pertence a uma combinação válida de:

- professor;
- disciplina;
- turma;
- escola.

Pode ser criado manualmente ou com apoio da IA.

O professor pode editar o plano antes de exportar ou utilizar.

---

## Assessment

Representa uma atividade avaliativa.

Pode estar vinculada a um `LessonPlan`.

Pode ser criada manualmente ou futuramente gerada com apoio da IA.

---

## Rubric

Representa critérios de avaliação.

No MVP, uma `Rubric` pertence a um `Assessment`.

Essa decisão simplifica o modelo inicial e evita ambiguidade sobre rubricas soltas ou reutilizáveis.

No futuro, o sistema poderá evoluir para permitir rubricas reutilizáveis por professor, disciplina ou escola.

---

## AiGeneration

Representa uma geração feita pela Inteligência Artificial.

No MVP, uma geração estará vinculada a um `LessonPlan`.

Seu objetivo é garantir rastreabilidade sobre como determinado conteúdo foi gerado.

Registra informações como:

- conteúdo gerado;
- provedor utilizado;
- versão do modelo;
- versão do prompt;
- status da geração;
- custo estimado;
- tempo de resposta;
- resposta bruta;
- resposta processada;
- feedback do professor.

No futuro, `AiGeneration` poderá ser associada a outros tipos de conteúdo, como `Assessment`, `Rubric` ou atividades específicas.

---

## ExportJob

Representa um processo de exportação de documento.

No MVP, um `ExportJob` estará vinculado a um `LessonPlan`.

Inicialmente suportará DOCX.

Futuramente poderá suportar PDF e outros formatos.

---

# Relacionamentos do Domínio

Visão conceitual simplificada:

```text
School
    ├── User
    │     └── Role
    │
    ├── Teacher
    │     └── User
    │
    ├── Subject
    │
    ├── ClassGroup
    │
    ├── TeachingAssignment
    │     ├── Teacher
    │     ├── Subject
    │     └── ClassGroup
    │
    └── LessonPlan
          ├── TeachingAssignment
          ├── Assessment
          │     └── Rubric
          ├── AiGeneration
          └── ExportJob
```
