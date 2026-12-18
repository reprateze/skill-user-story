# Skill "Documento para User Story": v2 de teste

- `original/SKILL.md`: a skill do colega, como ele passou (não mexer).
- `v2/SKILL.md`: a mesma skill com regras a mais, para testar. Estrutura, molde e parte do Azure DevOps iguais.

## O que a v2 muda e por quê (validação de 18/12/2026, reunião de indicadores assistenciais)

| Problema que a validação achou | Regra nova na v2 |
|---|---|
| US-04 juntava três assuntos sem relação; US-02 misturava rotina manual do cliente com entrega | "Uma história, uma capacidade"; rotina manual vira dependência |
| Histórias fora da ordem de priorização combinada | "Ordem combinada" |
| Qualidade/Governança presos só na US-05 | "Válido para toda a demanda" em cada história afetada |
| Aba única (RN08) aplicada aos 5 indicadores; PS 48h no fluxo de planilhas | "A quem a regra vale" e o "Quero" só com o que a história entrega |
| Status do levantamento e das US diferentes; Anexo E aplicado como se fosse certo (3 dos 7 apontamentos eram falso alarme) | Status → [A confirmar]; "⚠ ver Anexo E" não é aplicado, vai para as dúvidas com as duas versões |
| Pendência de disponibilizar planilhas sumiu | "Dependências e pendências" em cada história |
| CA11 perdeu a referência provisória (ficou intestável) | "Hipótese e referência provisória" |
| Datas de exemplo inventadas (CA02 "-22 dias", CA04) | "Exemplo do documento": só valores do documento |
| "Sem distorções por valores extremos" acrescentado | "Não acrescente justificativa" no Quero |
| Filtro de adultos lido como regra a implementar | "Premissa não é regra a implementar" |
| Fórmula "subtrair A de B" ambígua | "Cálculo" como expressão explícita |

## Como testar

1. Crie uma habilidade nova no Gemini com o `v2/SKILL.md` (sem apagar a original).
2. Rode as duas com o **mesmo** `levantamento-requisitos.md` e compare usando a mesma validação de antes.
3. Se a v2 for melhor, mostre a tabela acima ao colega: a skill é dele, a decisão também.
