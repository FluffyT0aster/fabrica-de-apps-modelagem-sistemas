# 08 | Matriz de rastreabilidade

Preencha o mapeamento planejado antes de gerar o app. Depois da geração, revise o resultado observado. Use **Não testado**, **Aprovado**, **Falhou**, **Parcial** ou **Futuro**. RNF de produção não pode ser aprovado apenas pela aparência do protótipo.

| ID | Caso de uso ou componente | Classe(s) / camada | Tela | Teste | Resultado |
|---|---|---|---|---|---|
| RF01 | UC01 | [classe] | T01 | CT01 | Não testado |
| RF02 | UC02 | [classe] | [Txx] | CT02 | Não testado |
| RF03 | UC03 | [classe] | [Txx] | CT03 | Não testado |
| RF04 | UC04 | [classe] | [Txx] | CT04 | Não testado |
| RNF01 | [componente] | [camada] | [Txx] | CT05 | Não testado |
| RNF02 | [componente] | [camada] | [Txx ou N/A] | [CTxx ou futuro] | Não testado |
| RN01 | [UCxx] | [classe] | [Txx] | CT06 | Não testado |
| RN02 | [UCxx] | [classe] | [Txx] | CT07 | Não testado |

## Revisão de consistência

- [ ] Nenhum RF sem caso de uso.
- [ ] Nenhuma função sem requisito correspondente.
- [ ] Classes têm finalidade e relações coerentes.
- [ ] RNF possuem uma camada responsável e forma de verificação.
- [ ] Regras aparecem nos casos de uso e na interface, quando aplicáveis.
- [ ] Todos os resultados refletem testes realmente realizados.

Próximo: [09 - Validação e entrega](09-validacao-entrega.md).
