# 06 | Fluxo de telas

Defina quatro ou cinco telas lógicas e ajuste as setas conforme a navegação real pretendida. Não basta criar telas isoladas.

| ID | Tela | Ator | Campos / ações | RF |
|---|---|---|---|---|
| T01 | [entrada] | [ator] | [ações] | RF01 |
| T02 | [painel] | [ator] | [ações] | RF03 |
| T03 | [formulário] | [ator] | [ações] | RF02 |
| T04 | [detalhes] | [ator] | [ações] | RF03 |
| T05 | [painel do segundo perfil] | [ator] | [ações] | RF04 |

```mermaid
flowchart TD
    T01[Entrada] -->|Perfil 1| T02[Painel]
    T01 -->|Perfil 2| T05[Painel de gestão]
    T02 --> T03[Formulário]
    T03 -->|Envio válido| T04[Detalhes]
    T03 -->|Dados inválidos| T03
    T02 --> T04
    T04 --> T02
    T05 --> T01
    T02 --> T01
```

- **Fluxo principal:** [sequência de IDs e ações]
- **Fluxo alternativo:** [situação de erro e retorno]
- **Controle de perfis:** [o que cada ator pode ou não fazer]

Próximo: [07 - Prompt](07-prompt-canva.md).
