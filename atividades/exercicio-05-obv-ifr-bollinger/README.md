# Exercício 5 — OBV, IFR e Bandas de Bollinger em ALOS3 e TIMS3 (14/12/2026)

Estudo dos três indicadores e aplicação na janela da atividade de MACD, comparando com o que o MACD mostrou. A ficha Trade005 corrigida está em [atividade-05-ifr-obv-bollinger.md](../atividade-05-ifr-obv-bollinger.md).

- [Resumo frente e verso (PDF)](Resumo_M05_OBV_IFR_Bollinger_frente_verso.pdf) · [HTML](Resumo_M05_OBV_IFR_Bollinger.html): cálculo passo a passo, leitura, armadilhas e 5 exercícios com gabarito.
- [Painel](painel_pagina.html): gráficos e os cinco episódios por ação.
- Dados: [precos_volume.csv](precos_volume.csv) (Yahoo Finance) → [calcula.py](calcula.py) → [indicadores.csv](indicadores.csv) (OBV, IFR 14, Bollinger 20/2) · [episodios.csv](episodios.csv). Rode `python calcula.py` dentro desta pasta.

## Observações e conclusões
- **IFR repete o MACD:** nas divergências das duas ações, IFR e MACD apontaram juntos, porque os dois medem momentum. Serve para conferir, não como confirmação independente.
- **OBV acrescentou mais:** avisou o topo de out/2026 em ALOS3 e o de fev/2026 em TIMS3, e mostrou a acumulação de TIMS3 desde agosto/2026. Falhou no topo de fev/2026 de ALOS3.
- **Bollinger mede o contexto:** os apertos das bandas avisaram movimentos fortes, mas não a direção: o de ALOS3 (set/2026) saiu para cima e o de TIMS3 (nov/2025), para baixo.
- **Fim da janela:** ALOS3 com IFR 23,9 e os três em modo de queda; TIMS3 neutra (IFR 52,4), com o OBV subindo e o preço sem rompimento.
- **Limite:** os episódios foram escolhidos olhando o gráfico inteiro; em tempo real os sinais são mais ambíguos.
