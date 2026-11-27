# 04 | TechHelp - Classes

```mermaid
classDiagram
    class Usuario {
        +int id
        +String nome
        +String perfil
    }
    class Chamado {
        +int id
        +String protocolo
        +String descricao
        +String status
        +DateTime dataAbertura
        +atualizarStatus(novoStatus)
    }
    class Categoria {
        +int id
        +String nome
    }
    Usuario "1" -- "0..*" Chamado : solicitante
    Categoria "1" -- "0..*" Chamado : classifica
```

| Classe | Responsabilidade | RF |
|---|---|---|
| Usuario | Identificar perfil e titular dos chamados | RF01, RF02, RF03, RF04 |
| Chamado | Registrar protocolo, descrição, estado e data | RF02, RF03, RF04 |
| Categoria | Classificar o problema | RF02, RF03 |

Um usuário pode abrir zero ou mais chamados, cada chamado tem um solicitante colaborador. Uma categoria pode classificar vários chamados, cada chamado possui uma categoria. O perfil de técnico é usado na autorização de atualização; não modelamos atribuição de técnico neste escopo.
