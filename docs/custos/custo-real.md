# Custo real observado

Fonte: AWS Budgets (`away-mensal`), uso bruto, **sem descontar os créditos** da conta. Consultas feitas durante o trabalho.

| Consulta | Período | Uso bruto |
|---|---|---|
| 30/11/2026 | Novembro/2026 | US$ 44,46 |
| 01/12/2026, antes do destroy | Dezembro/2026 | US$ 1,97 (o budget mede a conta inteira) |

## Comparação com o cenário B da Entrega 1

| | Cenário B (previsto) | Observado em novembro |
|---|---|---|
| Premissa | 30 horas ligado | Ligado continuamente de 22/11 a 30/11 (cerca de 9 dias) |
| Custo | US$ 6,24 | US$ 44,46 |

**Causa da diferença:** o ambiente não foi destruído entre as sessões de teste, ao contrário do plano de controle de custos. O NAT Gateway, o ALB, o RDS e as instâncias cobram por hora mesmo sem uso. O alerta de orçamento de US$ 30 foi ultrapassado.

> Os valores finais devem ser conferidos no painel de faturamento (Billing → Bills), que pode levar até um dia para consolidar.
