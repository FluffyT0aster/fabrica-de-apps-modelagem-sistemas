# Guia rápido | GitHub e Canva Code

## Professor: publicação inicial

Nome sugerido: `fabrica-de-apps-modelagem-sistemas`

Descrição: Laboratório prático de Modelagem de Sistemas do SENAI: requisitos, UML, arquitetura, prototipagem com Canva IA e validação de sistemas.

1. Acesse https://github.com/new e crie o repositório público com o nome acima. Para envio por Git, deixe sem README inicial.
2. Extraia o ZIP e abra a pasta `fabrica-de-apps-modelagem-sistemas`.
3. Pelo navegador, use o link de upload do repositório vazio e arraste os arquivos e pastas extraídos (não o ZIP). Confira que o README está na raiz.
4. Alternativa, com Git instalado e autenticado, execute no terminal dentro da pasta extraída (ajuste o proprietário se necessário):

```bash
git init -b main
git add .
git commit -m "Adiciona laboratorio de modelagem e Canva Code"
git remote add origin https://github.com/RodHeisenberg/fabrica-de-apps-modelagem-sistemas.git
git push -u origin main
```

5. Confirme a existência das pastas `docente`, `templates` e `exemplos/techhelp`. Compartilhe o link com a turma.

## Alunos: fazer fork e editar

1. Abra o repositório do professor e clique em **Fork** > **Create fork**. Um integrante cria o fork; os demais podem colaborar na documentação com ele.
2. Abra a pasta `templates/`. Clique no primeiro arquivo e no ícone de lápis para editar. Utilize a aba Preview para conferir diagramas Markdown/Mermaid.
3. Clique em Commit changes, informe uma descrição curta e confirme. Repita nos arquivos restantes. Evite editar a pasta do exemplo.
4. Se trabalharem localmente, usem `git clone` com a URL do fork, e depois `git add .`, `git commit -m "Modelagem do projeto"` e `git push`.

## Canva IA: gerar e compartilhar

1. Entre em https://www.canva.com/ai/ e procure Canva Code ou a opção de geração por código. Nomes de botões podem variar por conta e idioma.
2. Copie o texto final de `templates/07-prompt-canva.md`, após preenchê-lo, e cole no chat de geração.
3. Teste a prévia, sem usar informações reais. Peça correções específicas no mesmo chat, se houver cota disponível.
4. Se disponível, utilize a opção de publicar como site ou compartilhar o protótipo. Escolha endereço gratuito se oferecido. Não compre plano ou domínio para esta aula.
5. Teste o endereço em janela anônima antes de compartilhar; se não estiver público, registre a restrição e inclua evidências de prévia.
6. Salve no arquivo 09 a URL obtida, a matriz revisada, resultados de testes e limitações. Não afirme que testes foram aprovados sem executá-los.

A disponibilidade e a cota do Canva Code variam. Consulte [Central de ajuda do Canva Code](https://www.canva.com/pt_br/help/canva-code/) e [Publicação de sites Canva Code](https://www.canva.com/help/publish-canva-code/). Um protótipo não comprova autenticação real, HTTPS da arquitetura proposta, desempenho, autorização no servidor nem persistência em banco.
