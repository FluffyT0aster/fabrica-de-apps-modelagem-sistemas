# 02 | TechHelp - Requisitos

## RF

| ID | Descrição | Ator | Aceitação |
|---|---|---|---|
| RF01 | Acessar o sistema de acordo com o perfil | Ambos | Selecionar perfil de demonstração abre painel correspondente |
| RF02 | Abrir chamado técnico | Colaborador | Categoria e descrição válidas geram protocolo e status Aberto |
| RF03 | Consultar chamados e detalhes | Ambos | Colaborador vê somente os próprios; técnico vê todos |
| RF04 | Atualizar situação do chamado | Técnico | Alterar de Aberto para Em atendimento ou Resolvido e refletir na consulta |

## RNF

| ID | Descrição | Verificação |
|---|---|---|
| RNF01 | Interface responsiva, com conteúdo utilizável a 360 px de largura | Verificar prévia mobile, sem rolagem horizontal |
| RNF02 | Em produção, proteger comunicação cliente/API por HTTPS | Futuro: testar configuração TLS no ambiente implantado |

## RN

| ID | Regra | Violação esperada |
|---|---|---|
| RN01 | Apenas técnico pode alterar status; colaborador só consulta seus chamados | Ocultar ou bloquear atualização para colaborador e excluir chamados de outros |
| RN02 | Categoria e descrição não vazia são obrigatórias para abrir chamado; status inicial Aberto | Impedir envio inválido com mensagem; gerar protocolo apenas no envio válido |

A autenticação e autorização deste exercício são simuladas na interface. Produção exige autenticação real e autorização no servidor.
