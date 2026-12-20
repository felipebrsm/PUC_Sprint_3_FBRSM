# Análise de dados de ensaios geotécnicos *in situ* e de laboratório

MVP — Análise de Dados e Boas Práticas · Pós-graduação em Ciência de Dados e Analytics (PUC)
**Autor:** Felipe Barreto Ribeiro Santos Macedo · **Matrícula:** 4052026000629 · **Entrega:** 20/12/2026

**Notebook no Colab:** [[PREENCHER: link]]

## Objetivo

Investigar, de forma exploratória, a correlação entre resultados de CPT (`qc`, `fs`, `Rf`, `u2`), propriedades físicas e resistência não drenada (Su) medida em laboratório.

| Hipótese | Pergunta |
|---|---|
| H1 | Os valores de Su obtidos por métodos de laboratório diferentes se correlacionam? |
| H2 | Propriedades físicas (umidade, peso específico, índice de vazios) se correlacionam com a Su? |
| H3 | Os parâmetros do CPT se correlacionam com a Su? |

## Dados

- **Dataset:** *CPT and laboratory — paired geotechnical properties* (Felić, Yaz & Tschuchnigg, TU Graz, 2026), V1.
- **Tamanho:** 1.544 linhas × 34 colunas; 16 locais (Áustria, Austrália, Holanda, Noruega); 148 CPTs e 368 amostras.
- **Licença:** CC BY 4.0. Artigo: *Data in Brief* 69, 113428 (DOI 10.1016/j.dib.2026.113428). Repositório: Zenodo 10.5281/zenodo.24394288.
- **Arquivo:** `DADOS/coupled-cpt-laboratory-full.csv` (lido diretamente deste repositório pelo notebook).

## Método

| Decisão | Escolha |
|---|---|
| **D1** — tipo de solo | Manter solos finos (SBT de Robertson 2010, zonas 1 a 4) |
| **D2** — variáveis | Retirar 7 colunas sem relação direta com a Su (resistência drenada e rigidez) |
| **D3** — plausibilidade | Três cenários de faixas (restrito, aceitável, amplo); adotado o **aceitável** |
| **D4** — valores fora da faixa | Anular só o valor (`NaN`), mantendo a linha |

Resultado: `df_filtrado` com 1.008 linhas (SBT 1 a 4, cenário aceitável).

**Correlação:** Spearman (ρ) como medida principal e Pearson (r) como comparação. Leitura: |ρ| < 0,3 fraca; 0,3–0,6 moderada; > 0,6 elevada. Pares com n ≥ 20 são a base para conclusão.

## Resultados

- **H1 — inconclusiva.** Dos 28 pares possíveis, 5 têm n ≥ 3 e nenhum chega a n = 20. Os métodos quase nunca foram aplicados na mesma amostra.
- **H2 — indícios, pouco consistentes.** Umidade × Su CU: ρ = −0,64 (n = 110). Peso específico × Su CU: 0,35; × Su DSS: 0,38. A relação com o índice de vazios (n = 10) é elevada, mas o n é baixo. As relações mudam com a faixa de plausibilidade adotada.
- **H3 — relação mais clara.** `qc` × Su CU: ρ = 0,79 (n = 256). `qc` × Su DSS: 0,71 (n = 159). `fs` × Su CU: 0,62. `u2` e `Rf` têm correlação fraca na maior parte dos casos.

## Limitações

- Dados desiguais entre métodos de Su e poucos pares em comum.
- Registros não independentes (várias linhas por CPT e por amostra), então o n efetivo é menor que o n contado.
- A Holanda concentra 55% das linhas, e alguns parâmetros existem só em alguns países.
- Os códigos do SBT 1 a 4 são analisados juntos, e o SBT vem do próprio CPT.
- Faixas de plausibilidade provisórias. Análise descritiva, sem testes de significância nem previsão.

## Como executar

1. Abra o notebook no Google Colab (link acima) ou localmente com Python 3 (`pandas`, `numpy`, `matplotlib`, `seaborn`, `scipy`).
2. Execute **Ambiente → Reiniciar e executar tudo**. O CSV é lido da URL do repositório, sem upload manual.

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

Claude (Anthropic) foi usado como auxílio em programação, revisão crítica, redação de textos e verificação de coerência. As escolhas do trabalho e a conclusão são do autor.
