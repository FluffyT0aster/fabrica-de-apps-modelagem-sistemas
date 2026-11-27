# 08 | TechHelp - Matriz de rastreabilidade planejada

| ID | Caso de uso / componente | Classe / camada | Tela | Teste | Resultado |
|---|---|---|---|---|---|
| RF01 | UC01 | Usuario | T01 | CT01 | Não testado |
| RF02 | UC02 | Usuario, Chamado, Categoria | T03, T04 | CT02 | Não testado |
| RF03 | UC03 | Usuario, Chamado, Categoria | T02, T04, T05 | CT03 | Não testado |
| RF04 | UC04 | Usuario, Chamado | T05 | CT04 | Não testado |
| RNF01 | Interface responsiva | Front-end | T01–T05 | CT05 | Não testado |
| RNF02 | HTTPS da API | Back-end / proxy | N/A | Verificação TLS futura | Futuro |
| RN01 | UC03, UC04 | Usuario, Chamado | T02, T05 | CT03, CT06 | Não testado |
| RN02 | UC02 | Chamado, Categoria | T03 | CT02, CT07 | Não testado |

## Revisão

- Todos os RF foram mapeados a casos de uso e classes.
- O RNF02 pertence à arquitetura de produção e não é verificável no protótipo.
- As permissões são previstas na modelagem e serão demonstradas apenas na interface.
- Após a geração, atualizar as situações com os testes efetivamente realizados em [09](09-validacao-entrega.md).
