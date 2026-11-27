# Roteiro do docente | Aula 04

## Objetivo

Integrar requisitos funcionais, não funcionais, regras de negócio, casos de uso, classes e arquitetura. Usar o protótipo para identificar inconsistências e praticar a rastreabilidade e o PDCA.

## Antes da aula

- [ ] Criar e publicar o repositório público com este conteúdo.
- [ ] Entrar no Canva com a conta que será utilizada na demonstração e verificar se o Canva Code está habilitado e possui saldo de IA.
- [ ] Abrir o README, o exemplo TechHelp e o Canva IA em abas separadas.
- [ ] Se possível, gerar uma prévia de reserva antes da aula. Não apresentar a geração como garantida.

## Cronograma (90 minutos)

| Minutos | Atividade |
|---|---|
| 00–10 | Revisão das três primeiras aulas e explicação da integração |
| 10–35 | Demonstração TechHelp: 10 min documentação, 10 min Canva, 5 min validação |
| 35–40 | Explicar o desafio, escolher projetos, realizar fork e distribuir funções |
| 40–60 | Grupos modelam o sistema usando os templates |
| 60–80 | Gerar e ajustar o protótipo com Canva Code |
| 80–90 | Testes, matriz, evidências e compartilhamento dos links |

## Falas e demonstração

### Abertura (10 min)

Pessoal, hoje a gente vai juntar tudo que trabalhou ao longo dessa unidade. Primeiro, a gente identificou os requisitos, depois modelou o comportamento e, na sequência, a estrutura e a arquitetura. Hoje vamos ver se essas partes realmente conversam entre si. A IA vai nos ajudar a materializar a ideia, mas não vai tomar as decisões no nosso lugar.

### Projeto piloto (25 min)

1. Abra [01-contexto](../exemplos/techhelp/01-contexto.md). Explique o problema de suporte por mensagens dispersas e os dois perfis.
2. Abra [02-requisitos](../exemplos/techhelp/02-requisitos.md). Diferencie RF, RNF e RN. Pergunte: quem pode alterar um chamado? O que acontece se faltar a descrição?
3. Abra [03-casos-de-uso](../exemplos/techhelp/03-casos-de-uso.md) e [04-classes](../exemplos/techhelp/04-classes.md). Mostre a ligação de RF02 com o colaborador e com Chamado e Categoria.
4. Abra [05-arquitetura](../exemplos/techhelp/05-arquitetura.md). Explique que a arquitetura é uma proposta futura, não o que o Canva implementará.
5. Abra [06-fluxo](../exemplos/techhelp/06-fluxo-de-telas.md). Mostre a navegação dos dois perfis.
6. Abra [08-rastreabilidade](../exemplos/techhelp/08-rastreabilidade.md) e explique que ela já pode ser planejada antes da geração.
7. Entre no [Canva IA](https://www.canva.com/ai/), escolha a opção de criar por código (Canva Code, conforme a interface) e cole o prompt de [07-prompt-canva](../exemplos/techhelp/07-prompt-canva.md). Não cole senhas nem dados reais.
8. Abra a prévia e teste: criar chamado sem descrição, criar chamado válido, consultar como colaborador, alterar situação como técnico e verificar se o colaborador não possui essa ação.
9. Registre resultados reais no [09-validacao-entrega](../exemplos/techhelp/09-validacao-entrega.md) e atualize a matriz. Se houver erro, use o prompt de correção do arquivo 07 com uma inconsistência de cada vez.
10. Se a publicação estiver disponível, publique como site no Canva, escolha um endereço gratuito quando oferecido e verifique o link. Não é preciso domínio pago.

Fala de fechamento: Observem que a gente não pediu simplesmente um aplicativo bonito. A gente definiu quem usa, o que precisa fazer, quais são as regras, os dados envolvidos e como a solução deveria funcionar. Agora temos como verificar se o resultado realmente corresponde ao que foi solicitado.

## Desafio (55 min)

Apresente o [desafio](02-desafio.md). Um integrante organiza a documentação e os commits, outro trabalha os diagramas, outro consolida o prompt e gera o app e outro testa e registra evidências. Em grupos menores, acumulem funções. Todos participam das decisões.

Circule entre os grupos e faça perguntas sobre consistência, não sobre estética. Não haverá apresentações formais; os grupos compartilham os links ao final.

## Plano B

Se uma conta não tiver acesso ao Canva Code ou a geração demorar, use a demonstração de reserva para explicar a validação. O grupo continua a documentação, desenha as cinco telas em Markdown ou Canva convencional e registra o prompt, a matriz planejada e a limitação. Não marcar testes não executados como aprovados. A alternativa não equivale a um protótipo interativo executado.
