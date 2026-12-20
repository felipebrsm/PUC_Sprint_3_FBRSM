# Análise de dados de ensaios geotécnicos *in situ* e de laboratório

MVP — Análise de Dados e Boas Práticas
Pós-graduação em Ciência de Dados e Analytics (PUC)
**Autor:** Felipe Barreto Ribeiro Santos Macedo 
**Matrícula:** 4052026000629 
**Entrega:** 20/12/2026

**Notebook no Colab:** https://colab.research.google.com/github/felipebrsm/PUC_Sprint_3_FBRSM/blob/main/MVP_Sprint_3_Felipe_BRSM.ipynb

## Objetivo

No contexto da engenharia geotécnica, investigar, de forma exploratória, a correlação entre resultados de CPT, propriedades físicas e resistência não drenada (Su) medida em laboratório.

| Hipótese | Pergunta |
|---|---|
| H1 | Os valores de Su obtidos por métodos de laboratório diferentes se correlacionam? |
| H2 | Propriedades físicas (umidade, peso específico, índice de vazios) se correlacionam com a Su? |
| H3 | Os parâmetros do CPT se correlacionam com a Su? |

## Dados

- **Dataset:** *CPT and laboratory — paired geotechnical properties* (Felić, Yaz & Tschuchnigg, TU Graz, 2026), V1.
- **Arquivo:** `DADOS/coupled-cpt-laboratory-full.csv`.

## Transformações nos Dados

| Decisão | Escolha |
|---|---|
| **D1** — tipo de solo | Manter solos finos (SBT de Robertson 2010, zonas 1 a 4) |
| **D2** — variáveis | Retirar 7 colunas sem relação direta com a Su (resistência drenada e rigidez) |
| **D3** — tolerância | Três cenários de faixas (restrito, aceitável, amplo); adotado o **aceitável** |
| **D4** — tratamento de espúrios | Anular só o valor (`NaN`), mantendo a linha |

Resultado: `df_filtrado` com 1.008 linhas (SBT 1 a 4, cenário aceitável).

Análise baseada nas correlações de Spearman (ρ) como medida principal e Pearson (r) como comparação.

## Resultados

- **H1 — inconclusiva.** Poucos pares possíveis dificulta a confirmação de correlação, nenhum par de variáveis avaliado chega a n = 20.
- **H2 — indícios, pouco consistentes.** Índicio de correlação entre resistência não drenada e umidade, peso específico e índice de vazios. As relações mudam com a faixa de plausibilidade adotada.
- **H3 — relação mais clara.** Correlação significativa entre resistência não drenada e resistência de ponta e atrito lateral. Correlação fraca para poropressão e razão de atrito.
  
## Limitações

- Dados desiguais entre propriedades físicas e de testes de laboratório, dificultando a conclusividade da análise.
- Faixas de plausibilidade estimadas.
- Análise descritiva, sem testes de significância nem previsão.

## Estrutura

```
.
├── DADOS/
│   └── coupled-cpt-laboratory-full.csv
├── MVP_Sprint_3_Felipe_BRSM.ipynb
└── README.md
```

## Referências

- Felić, H., Yaz, A., Tschuchnigg, F. (2026). A Dataset for data-driven soil characterization: cone penetration test soundings and CPT-coupled laboratory parameters (V1). *Data in Brief*, 69, 113428.

## Uso de IA

Claude (Anthropic) foi usado como auxílio em programação, revisão crítica, e verificação de coerência. As escolhas do trabalho e a conclusão são do autor.

