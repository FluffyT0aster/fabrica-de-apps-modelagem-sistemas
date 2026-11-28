# 04 | Modelagem estrutural - Classes

Substitua as classes, tipos, atributos e multiplicidades pelo modelo do seu domínio. Não mantenha entidades que não possuem função no sistema.

```mermaid
classDiagram
    class Aluno {
        +int id
        +String nome
        +String perfil
    }
    class ClasseB {
        +int id
        +String nome
        +String descricao
        +String status
    }
    class Atividade {
        +int id
        +String nome
        +String descricao
        +DateTime dataAbertura
        +DateTime dataFechamento
    }
    Aluno "1" -- "0..*" ClasseB : registra
    Atividade "1" -- "0..*" ClasseB : classifica
```

| Classe | Responsabilidade | RF atendidos |
|---|---|---|
| [ClasseA] | [preencher] | [RFxx] |
| [ClasseB] | [preencher] | [RFxx] |
| [ClasseC] | [preencher] | [RFxx] |

**Explique as multiplicidades:** [ex.: um usuário pode registrar vários registros; cada registro pertence a um usuário].

Próximo: [05 - Arquitetura](05-arquitetura.md).
