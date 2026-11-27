# 05 | Arquitetura proposta

Modele a arquitetura do sistema futuro. Não confunda com a implementação temporária do Canva Code, que será uma simulação de interface.

```mermaid
flowchart TD
    U[Usuário] --> F[Front-end / tecnologia]
    F <-->|HTTPS / JSON| A[Back-end / API / tecnologia]
    A <-->|Consultas| B[(Banco de dados / tecnologia)]
```

| Camada | Tecnologia proposta | Justificativa | RNF ou RF relacionados |
|---|---|---|---|
| Front-end | [preencher] | [preencher] | [ID] |
| Back-end e servidor | [preencher] | [preencher] | [ID] |
| Banco de dados | [preencher] | [preencher] | [ID] |

- **Segurança futura:** [autenticação, autorização, HTTPS etc.]
- **Limites do protótipo:** [dados fictícios, sessão simulada, sem integração real]

Próximo: [06 - Fluxo de telas](06-fluxo-de-telas.md).
