# 09 | TechHelp - Validação e entrega

Este arquivo está preparado para a demonstração. Nenhum teste foi executado no Canva neste pacote.

| ID | ID relacionado | Ação | Esperado | Observado |
|---|---|---|---|---|
| CT01 | RF01 | Selecionar cada perfil e voltar | Painel correto | Não testado |
| CT02 | RF02, RN02 | Alex cria chamado Hardware com descrição Teclado não funciona | Protocolo único, status Aberto, registro nas duas listas pertinentes | Não testado |
| CT03 | RF03, RN01 | Consultar listas e detalhes como Alex e como técnico | Alex não vê TH-002; técnico vê todos | Não testado |
| CT04 | RF04 | Técnico altera novo chamado para Resolvido, troca para Alex e consulta | Status Resolvido permanece na sessão | Não testado |
| CT05 | RNF01 | Verificar as cinco telas a 360 px de largura | Sem rolagem horizontal; ações acessíveis | Não testado |
| CT06 | RN01 | Tentar alterar situação como Alex | Nenhum controle de atualização disponível | Não testado |
| CT07 | RN02 | Enviar formulário sem categoria ou com descrição em branco | Mensagem de erro, sem novo chamado | Não testado |

## PDCA

- **Plan:** modelar o problema, requisitos, casos de uso, classes, arquitetura e telas.
- **Do:** gerar o TechHelp a partir do prompt durante a demonstração.
- **Check:** executar os sete testes e registrar inconsistências realmente observadas.
- **Act:** corrigir o defeito observado por prompt específico, repetir testes e atualizar matriz. Pendência: realizar durante a aula.

## Entrega

- **Projeto:** TechHelp (exemplo do docente).
- **Link do protótipo:** a preencher após geração e compartilhamento.
- **Evidências:** a preencher após testes.
- **Limitações:** simulação por perfil e dados em memória; sem segurança real, banco de dados ou API. O Canva Code pode estar indisponível conforme conta/cota.
- **Próximas etapas para produção:** autenticação, autorização no servidor, TLS, persistência, testes de segurança e desempenho.
