# 02 | Requisitos e regras de negócio

RF descreve o que o sistema faz. RNF indica uma qualidade ou restrição. RN é uma regra que o domínio exige. Use IDs estáveis em toda a documentação.

## Requisitos funcionais

| ID | O sistema deve... | Ator | Critério de aceitação |
|---|---|---|---|
| RF01 | Mudar atividades | Instrutor | Alterar atividade sendo feita no momento |
| RF02 | Checar atividades | Ambos | Observar atividades sendo feitas no momento |
| RF03 | Marcar atividade como concluída | Instrutor | [resultado esperado] |
| RF04 | [ação] | [ator] | [resultado esperado] |

## Requisitos não funcionais

| ID | Qualidade / restrição | Como verificar (protótipo ou produção) |
|---|---|---|
| RNF01 | [ex.: adaptar a tela a 360 px] | [critério observável] |
| RNF02 | [ex.: exigir HTTPS em produção] | [verificação futura] |

## Regras de negócio

| ID | Regra | Exemplo de violação / resultado esperado |
|---|---|---|
| RN01 | Apenas o instrutor pode mudar ou marcar atividade como concluída | Bloquear acesso se usuario for um aluno |
| RN02 | [condição ou permissão] | [o que deve ser bloqueado?] |

Próximo: [03 - Casos de uso](03-casos-de-uso.md).
