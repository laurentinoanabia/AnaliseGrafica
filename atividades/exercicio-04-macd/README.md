# Exercício 4 — MACD e MACDS em ALOS3 e TIMS3 (cálculo pregão a pregão)

**Janela:** 01/10/2025 a 30/10/2026 · **Gráfico:** Diário · **Indicadores:** MACD 12/26/9, Linha de sinal (MACDS), Histograma · **Data:** 10/12/2026

Versão calculada da atividade 4: a regra aplicada a todos os pregões. A ficha Trade004 registra só as 5 primeiras operações; ver [atividade-04-macd.md](../atividade-04-macd.md).

Arquivos: [folha preenchida](folha-macd-alos3-tims3.html) · [série diária com MACD](serie.csv) · [leituras](leituras.csv)

## Regras

- Gráfico diário, MACD 12/26/9 calculado desde jan/2025 (médias já estáveis em 01/10/2025).
- 1 ação por operação, só compra (sem venda a descoberto), execução no fechamento do dia do sinal.
- **MACD**: a linha MACD cruza o zero (para cima compra, para baixo vende).
- **MACDS**: a linha MACD cruza a linha de sinal.
- **B&H**: compra no 1º pregão da janela e vende no último.
- **Teórica**: menor preço comprado e maior preço vendido depois dele — o máximo possível, só como régua.
- Operações abertas em 30/10/2026 foram encerradas pelo fechamento desse dia, só para o cálculo.


## ALOS3 — Allos (Shopping centers (exploração de imóveis))

| Estratégia | Operações | Lucro R$ | Retorno |
|---|---|---|---|
| B&H | 1 | −2,11 | −8,24% |
| Teórica | 1 | +12,04 | +50,61% |
| MACD (zero) | 4 | −1,59 | −6,43% |
| MACDS (sinal) | 11 | +8,35 | +33,81% |

**MACD (zero)**

| Compra | Preço | Venda | Preço |
|---|---|---|---|
| 30/10/2025 | 24,73 | 12/03/2026 | 29,47 |
| 08/04/2026 | 31,73 | 04/05/2026 | 30,23 |
| 13/07/2026 | 28,11 | 20/07/2026 | 27,30 |
| 02/09/2026 | 28,53 | 28/10/2026 | 24,51 |

**MACDS (sinal)**

| Compra | Preço | Venda | Preço |
|---|---|---|---|
| 27/10/2025 | 24,70 | 05/12/2025 | 27,24 |
| 08/01/2026 | 28,91 | 16/01/2026 | 28,76 |
| 23/01/2026 | 29,77 | 12/02/2026 | 31,15 |
| 26/02/2026 | 32,88 | 03/03/2026 | 31,37 |
| 31/03/2026 | 30,34 | 24/04/2026 | 31,61 |
| 28/05/2026 | 28,63 | 01/06/2026 | 27,78 |
| 16/06/2026 | 26,76 | 17/06/2026 | 26,47 |
| 18/06/2026 | 26,64 | 20/07/2026 | 27,30 |
| 03/08/2026 | 27,39 | 11/08/2026 | 26,05 |
| 25/08/2026 | 26,56 | 28/09/2026 | 28,57 |
| 02/10/2026 | 30,51 | 23/10/2026 | 35,14 |

**Observações**

- Divergência de baixa: o preço fez topo mais alto (R$ 29,70 em 04/12/2025 → R$ 32,88 em 26/02/2026) e o MACD, topo mais baixo (0,95 → 0,69).
- Divergência de alta: o preço fez fundo mais baixo (R$ 26,47 em 17/06/2026 → R$ 25,37 em 18/08/2026) e o MACD, fundo mais alto (−0,81 → −0,48).
- Histograma encolhendo de 0,64 para 0,17 entre 09/10 e 20/10/2026, com o preço no mesmo nível (≈ R$ 35,8).
- Em 26/10/2026, 1º pregão após o 2º turno da eleição, a ação caiu de R$ 35,14 para R$ 26,19 (−25,5%); o TradingView mostra a mesma queda.

**Hipóteses**

- A divergência de baixa de fev/2026 indicava perda de força da alta; foi seguida pela venda do MACDS em 03/03 e pelo MACD abaixo de zero em 12/03/2026.
- A divergência de alta de ago/2026 sugeria exaustão da queda; antecedeu a compra de 25/08 e a alta até R$ 35,83 em outubro.
- A causa específica da queda de 26/10/2026 não foi confirmada; outras ações também caíram no dia (TIMS3 −5,2%).

**Conclusões**

- Na janela, o MACDS (+33,81%) superou o B&H (−8,24%) e o MACD pelo zero (−6,43%).
- O MACDS ganhou porque vendeu em 23/10/2026, antes da queda de 26/10. O MACD pelo zero, mais lento, só vendeu em 28/10 e devolveu o ganho de setembro.

## TIMS3 — TIM (Telecomunicações (telefonia móvel))

| Estratégia | Operações | Lucro R$ | Retorno |
|---|---|---|---|
| B&H | 1 | −4,18 | −17,90% |
| Teórica | 1 | +7,01 | +32,85% |
| MACD (zero) | 5 | −2,98 | −12,29% |
| MACDS (sinal) | 9 | +2,52 | +10,66% |

**MACD (zero)**

| Compra | Preço | Venda | Preço |
|---|---|---|---|
| 20/01/2026 | 24,25 | 22/04/2026 | 25,65 |
| 14/07/2026 | 23,09 | 23/07/2026 | 21,25 |
| 15/09/2026 | 19,64 | 24/09/2026 | 18,77 |
| 22/10/2026 | 19,50 | 26/10/2026 | 18,10 |
| 28/10/2026 | 19,44 | 30/10/2026* | 19,17 |

**MACDS (sinal)**

| Compra | Preço | Venda | Preço |
|---|---|---|---|
| 17/10/2025 | 23,64 | 07/11/2025 | 24,54 |
| 08/01/2026 | 21,95 | 02/03/2026 | 27,30 |
| 01/04/2026 | 27,58 | 06/04/2026 | 26,72 |
| 08/04/2026 | 27,57 | 15/04/2026 | 27,33 |
| 25/05/2026 | 22,69 | 19/06/2026 | 21,07 |
| 22/06/2026 | 22,14 | 23/07/2026 | 21,25 |
| 20/08/2026 | 18,23 | 24/09/2026 | 18,77 |
| 06/10/2026 | 19,00 | 09/10/2026 | 18,10 |
| 16/10/2026 | 18,93 | 30/10/2026* | 19,17 |

**Observações**

- Divergência de alta: o preço fez fundo bem mais baixo (R$ 22,21 em 19/05/2026 → R$ 17,94 em 18/08/2026) e o MACD, fundo mais alto (−1,18 → −1,00).
- Fundo duplo perto de R$ 18 (18/08 e 09/10/2026), com o MACD subindo de −1,00 para −0,14.
- Vários cruzamentos do zero no 2º semestre, próximos uns dos outros.

**Hipóteses**

- As duas divergências de alta sugerem vendedores perdendo força e possível exaustão da queda — leitura, não previsão.

**Conclusões**

- Na janela, o MACDS (+10,66%) superou o B&H (−17,90%) e o MACD pelo zero (−12,29%).
- O MACDS capturou a alta de jan–mar/2026 (+24,37% numa operação) e ficou fora de boa parte da queda de maio a agosto; o MACD pelo zero entrou tarde e sofreu com cruzamentos falsos perto do zero.

## Limitações

Uma única janela de 13 meses e dois ativos: o resultado não permite generalizar a regra. Não há
custos de corretagem, impostos nem deslizamento. "Teórica" é inatingível por construção.
Exercício acadêmico, sem recomendação de investimento.
