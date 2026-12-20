# Análise de dados de ensaios geotécnicos *in situ* e de laboratório

MVP — Análise de Dados e Boas Práticas · Pós-graduação em Ciência de Dados e Analytics (PUC)
**Autor:** Felipe Barreto Ribeiro Santos Macedo · **Matrícula:** 4052026000629 · **Entrega:** 20/12/2026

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
| **D3** — plausibilidade | Três cenários de faixas (restrito, aceitável, amplo); adotado o **aceitável** |
| **D4** — valores fora da faixa | Anular só o valor (`NaN`), mantendo a linha |

Resultado: `df_filtrado` com 1.008 linhas (SBT 1 a 4, cenário aceitável).

Análise baseada nas correlações de Spearman (ρ) como medida principal e Pearson (r) como comparação.

## Resultados

- **H1 — inconclusiva.** Dos 28 pares possíveis, 5 têm n ≥ 3 e nenhum chega a n = 20. Os métodos quase nunca foram aplicados na mesma amostra.
- **H2 — indícios, pouco consistentes.** Umidade × Su CU: ρ = −0,64 (n = 110). Peso específico × Su CU: 0,35; × Su DSS: 0,38. A relação com o índice de vazios (n = 10) é elevada, mas o n é baixo. As relações mudam com a faixa de plausibilidade adotada.
- **H3 — relação mais clara.** `qc` × Su CU: ρ = 0,79 (n = 256). `qc` × Su DSS: 0,71 (n = 159). `fs` × Su CU: 0,62. `u2` e `Rf` têm correlação fraca na maior parte dos casos.

## Limitações

- Dados desiguais entre propriedades físicas e de testes de laboratório, dificultando a conclusividade da análise.
- Faixas de plausibilidade provisórias.
- Análise descritiva, sem testes de significância nem previsão.

## Estrutura

```
.
├── DADOS/
│   └── coupled-cpt-laboratory-full.csv
├── MVP_Análise_de_Dados_e_Boas_Práticas.ipynb
└── README.md
```

## Referências

- Felić, H., Yaz, A., Tschuchnigg, F. (2026). A Dataset for data-driven soil characterization: cone penetration test soundings and CPT-coupled laboratory parameters (V1). *Data in Brief*, 69, 113428.
- Robertson, P. K. (2010). Soil behaviour type from the CPT: an update. *2nd International Symposium on Cone Penetration Testing*.

## Uso de IA

Claude (Anthropic) foi usado como auxílio em programação, revisão crítica, e verificação de coerência. As escolhas do trabalho e a conclusão são do autor.

