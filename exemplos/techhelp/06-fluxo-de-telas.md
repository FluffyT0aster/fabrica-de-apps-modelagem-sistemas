# 06 | TechHelp - Telas e navegação

| ID | Tela | Ator | Ações | RF |
|---|---|---|---|---|
| T01 | Acesso de demonstração | Ambos | Escolher Colaborador ou Técnico | RF01 |
| T02 | Meus chamados | Colaborador | Listar próprios chamados, abrir novo, consultar detalhes, trocar perfil | RF02, RF03 |
| T03 | Novo chamado | Colaborador | Selecionar categoria, descrever, enviar ou cancelar | RF02 |
| T04 | Detalhes do chamado | Ambos | Consultar protocolo, categoria, descrição, situação; voltar ao painel do perfil | RF03 |
| T05 | Painel técnico | Técnico | Listar todos os chamados, atualizar status, consultar detalhes, trocar perfil | RF03, RF04 |

```mermaid
flowchart TD
    T01[Acesso simulado] -->|Colaborador| T02[Meus chamados]
    T01 -->|Técnico| T05[Painel técnico]
    T02 -->|Novo| T03[Novo chamado]
    T03 -->|Dados válidos| T04[Detalhes]
    T03 -->|Dados inválidos| T03
    T03 -->|Cancelar| T02
    T02 --> T04
    T05 -->|Consultar| T04
    T05 -->|Atualizar status| T05
    T04 -->|Voltar colaborador| T02
    T04 -->|Voltar técnico| T05
    T02 -->|Trocar perfil| T01
    T05 -->|Trocar perfil| T01
```

Fluxo principal: colaborador cria chamado, troca para técnico, atualiza status, retorna como colaborador e verifica a alteração. O estado permanece durante a sessão; recarregar pode reiniciar os dados. A atualização só aparece no painel técnico.
