# 07 | TechHelp - Prompt pronto para o Canva Code

Copie o bloco de texto abaixo e cole no Canva IA, na opção Canva Code. É o prompt para a demonstração do professor, não um resultado já gerado.

```text
Crie um protótipo web interativo responsivo chamado TechHelp, em português do Brasil. Ele simula um sistema interno de suporte de informática. Gere um aplicativo navegável com cinco telas lógicas, não apenas uma imagem, sem servidor real, sem login real, sem integração externa e somente com dados fictícios.

O problema é que os funcionários pedem suporte por mensagens dispersas. O objetivo é centralizar chamados e acompanhar a situação de atendimento.

Atores: Colaborador (abre chamados e consulta os próprios) e Técnico (consulta todos e atualiza situações).
RF01: escolher perfil de demonstração e abrir o painel correto. RF02: colaborador cria chamado com categoria e descrição, recebe protocolo único e situação inicial Aberto. RF03: colaborador consulta somente os próprios chamados; técnico consulta todos e seus detalhes. RF04: técnico altera status para Aberto, Em atendimento ou Resolvido e a alteração aparece imediatamente na lista e nos detalhes.
RN01: apenas técnico pode alterar status. Colaborador não pode ver chamados de outros usuários. RN02: categoria e descrição não vazia são obrigatórias; mostrar erro e não criar chamado se inválido. O status inicial é Aberto.
RNF01: layout adaptado a celular com largura de 360 px, sem rolagem horizontal. RNF02: HTTPS é requisito da arquitetura futura, não uma garantia deste protótipo.

Casos de uso: UC01 Acessar por perfil, UC02 Abrir chamado, UC03 Consultar chamados, UC04 Atualizar status. Modelo: Usuario (id, nome, perfil), Chamado (id, protocolo, descricao, status, dataAbertura, solicitante, categoria), Categoria (id, nome). Um usuário pode ter vários chamados; cada chamado tem um solicitante e uma categoria. Arquitetura futura: front-end HTML/CSS/JS, API Flask e PostgreSQL; NÃO implementar esses serviços reais agora.

Telas:
T01 - Acesso demonstrativo: dois botões, Entrar como colaborador e Entrar como técnico. Não peça credenciais.
T02 - Meus chamados: lista apenas do colaborador de demonstração, botão Novo chamado, acesso aos detalhes e botão Trocar perfil.
T03 - Novo chamado: seletor de categoria (Hardware, Software, Rede, Outros), descrição obrigatória, botões Enviar e Cancelar. Se válido, criar protocolo único, confirmar e abrir detalhes. Se inválido, manter formulário e mostrar erro.
T04 - Detalhes: protocolo, categoria, descrição, data, situação e botão Voltar ao painel do perfil atual. Não disponibilizar edição de status nesta tela.
T05 - Painel técnico: lista de todos os chamados, filtros opcionais por situação, seletor de status e botão Salvar por chamado, acesso aos detalhes e botão Trocar perfil.

Dados iniciais: colaborador de demonstração ID 1, Alex Demo; outro colaborador ID 2, Sam Demo; técnico ID 3, Taylor Demo. Chamado TH-001 de Alex, Hardware, Monitor não liga, Aberto. Chamado TH-002 de Sam, Rede, Sem conexão, Em atendimento. Alex não pode visualizar TH-002. Gere novos protocolos sem duplicação.

Mantenha o mesmo estado de chamados em memória durante toda a prévia, inclusive quando trocar perfil. Ao criar novo chamado, inclua na lista de Alex e na fila técnica; ao técnico salvar alteração, reflita nas consultas seguintes. Não simule envio real de dados pela rede. Mostre que se trata de demonstração, sem prometer persistência após recarregar. Todos os botões essenciais devem funcionar.

Visual: azul-marinho, branco e cinza-claro, textos legíveis, bom contraste, ícones discretos, rótulos em formulários, indicadores de status com texto e mensagens claras de sucesso e erro. Priorize os requisitos e a navegação em vez de elementos decorativos. Não adicione pagamentos, chat, cadastros externos ou funções fora do escopo.
```

## Refinamento (utilizar somente se houver inconsistência)

```text
Mantenha o TechHelp como está. Corrija a regra RN01: o colaborador Alex Demo deve ver somente seus próprios chamados e não pode alterar situações. O técnico deve ver todos e poder atualizar status. Preserve os registros em memória ao alternar entre os perfis. Não altere os outros fluxos nem adicione telas.
```

Se o defeito for outro, substitua o texto pelo erro observado. Após a correção, repita os testes relacionados e os fluxos principais.
