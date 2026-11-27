# 03 | TechHelp - Casos de uso

Representação didática de casos de uso UML por Mermaid (atores, associações e limite do sistema).

```mermaid
flowchart LR
    C[Colaborador]
    T[Técnico]
    subgraph S[TechHelp]
        UC01([UC01 - Acessar por perfil])
        UC02([UC02 - Abrir chamado])
        UC03([UC03 - Consultar chamados])
        UC04([UC04 - Atualizar status])
    end
    C --- UC01
    T --- UC01
    C --- UC02
    C --- UC03
    T --- UC03
    T --- UC04
```

| Caso | Atores | RF | Resultado |
|---|---|---|---|
| UC01 | Colaborador, Técnico | RF01 | Painel correto para o perfil |
| UC02 | Colaborador | RF02 | Chamado Aberto criado |
| UC03 | Colaborador, Técnico | RF03 | Lista e detalhes conforme perfil |
| UC04 | Técnico | RF04 | Situação atualizada |

## UC02 - Abrir chamado

**Pré-condição:** perfil de colaborador selecionado.

**Fluxo principal:** abrir formulário, selecionar categoria, informar descrição, enviar, gerar protocolo e exibir detalhes com status Aberto.

**Fluxo alternativo:** categoria ausente ou descrição vazia; apresentar erro sem criar chamado (RN02).

**Pós-condição:** chamado consta na lista do colaborador e na fila do técnico durante a sessão.
