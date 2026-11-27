# 03 | Modelagem funcional - Casos de uso

Mermaid não possui uma notação UML nativa de casos de uso; o flowchart abaixo representa atores, associações e limite do sistema em formato didático. Edite os rótulos e associações conforme os RF. Não confunda associação ator/caso de uso com sequência de telas.

```mermaid
flowchart LR
    A[Ator 1]
    B[Ator 2]
    subgraph S[Nome do sistema]
        UC01([UC01 - Ação 1])
        UC02([UC02 - Ação 2])
        UC03([UC03 - Ação 3])
        UC04([UC04 - Ação 4])
    end
    A --- UC01
    B --- UC01
    A --- UC02
    A --- UC03
    B --- UC03
    B --- UC04
```

| Caso de uso | Ator(es) | RF | Resultado |
|---|---|---|---|
| UC01 | [preencher] | RF01 | [preencher] |
| UC02 | [preencher] | RF02 | [preencher] |
| UC03 | [preencher] | RF03 | [preencher] |
| UC04 | [preencher] | RF04 | [preencher] |

## Detalhamento do caso principal

- **Caso de uso:** UC[XX]
- **Pré-condição:** [preencher]
- **Fluxo principal:** 1. [ação] 2. [ação] 3. [resultado]
- **Fluxo alternativo:** [erro ou regra não atendida e comportamento esperado]
- **Pós-condição:** [preencher]

Próximo: [04 - Classes](04-classes.md).
