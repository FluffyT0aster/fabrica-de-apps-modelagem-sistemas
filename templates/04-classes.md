# 04 | Modelagem estrutural - Classes

Substitua as classes, tipos, atributos e multiplicidades pelo modelo do seu domínio. Não mantenha entidades que não possuem função no sistema.

```mermaid
classDiagram
    class Aluno {
        +int id
        +String nome
        +String perfil
    }
    class Atividade {
        +int id
        +String nome
        +String descricao
        +String status
        +DateTime tempo
    }
    class Instrutor {
        +int id
        +String nome
        +String perfil
    }
    Aluno "1" -- "0..*" Atividade : registra
    Instrutor "1" -- "0..*" Atividade : classifica
```

| Classe | Responsabilidade | RF atendidos |
|---|---|---|
| Aluno | Escolher atividades | [RFxx] |
| Atividade | Registrar aluno, tempo e status do exercisio | RF02, RF01 |
| [ClasseC] | [preencher] | [RFxx] |

**Explique as multiplicidades:** [ex.: um usuário pode registrar vários registros; cada registro pertence a um usuário].

Próximo: [05 - Arquitetura](05-arquitetura.md).
