# Desempenho e Estatísticas em Partidas de eSports: Modelagem Probabilística e Análise Competitiva de Valorant

![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?style=flat&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?style=flat&logo=pandas&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-Statistics-8CAAE6?style=flat&logo=scipy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib%20%26%20Seaborn-Visualization-11557C?style=flat)
![Colab](https://img.shields.io/badge/Google%20Colab-Ready-F9AB00?style=flat&logo=googlecolab&logoColor=white)

Projeto acadêmico desenvolvido para a disciplina de **Programação de Sistemas Especialistas em Python (AV2 e AV3) — Estatística Aplicada**, no **Centro Universitário Jorge Amado (UNIJORGE)**, sob orientação do professor **Igor Pimenta**.

---

## Sobre o Projeto

No cenário competitivo de *Valorant*, análises superficiais frequentemente atribuem a vitória de uma equipe apenas ao saldo individual de abates e mortes (*K/D*). Este notebook investiga, de forma empírica e probabilística, **quais fatores táticos, econômicos e coletivos antecipam a vitória em uma partida oficial**, organizando a análise em três eixos:

1. **Eixo 01 — Economia In-Game:** impacto da gestão de créditos e do diferencial de banco acumulado nas rodadas iniciais (R1 a R3) sobre a probabilidade de vitória final.
2. **Eixo 02 — Desempenho Coletivo vs. K/D:** comparação entre suporte coletivo (assistências por rodada, distribuição de abates e taxa *KAST*) e a dependência de um único jogador com alto volume de abates (*fragger*).
3. **Eixo 03 — Vantagem Inaugural (Marcos Críticos):** atualização condicional da probabilidade de vencer o mapa conforme a equipe conquista o *Pistol Round*, a rodada *Anti-Eco*, a rodada *Bônus* e a superioridade em *First Kills*.

---

## Arquitetura dos Dados

As bases foram obtidas no **Kaggle** (a partir de registros públicos de partidas oficiais do *VLR.gg* / circuito *VCT*) e totalizam 7 arquivos CSV:

| Arquivo | Linhas | Colunas | Descrição |
| :--- | :---: | :---: | :--- |
| `Games.csv` | 15.888 | 36 | Dados consolidados por mapa (vencedor, mapa, lados iniciais, placares por metade e tipos de compra). |
| `Game_Rounds.csv` | 15.531 | 4 | Histórico granular rodada a rodada (`RoundHistory`), placares parciais, bancos e método de vitória. |
| `Game_Scoreboard.csv` | 157.939 | 28 | Estatísticas individuais por jogo (`ACS`, `Kills`, `Deaths`, `Assists`, `ADR`, `FirstKills`, `FirstDeaths`). |
| `Matches.csv` | 7.818 | 12 | Metadados das séries (data, *patch*, torneio e etapa). |
| `data-since-april-2021.csv` | 249.710 | 47 | Base expandida de desempenho individual por mapa e lado (`kast`, `rating`, `acs`, `k`, `d`, `a`, `adr`, `hs`, `fk`, `fd`). |
| `Teams.csv` | 402 | 7 | Rankings históricos e premiações acumuladas das equipes. |
| `Players.csv` | 500 | 7 | Rankings históricos e premiações acumuladas dos jogadores. |

---

## Limpeza e Preparação dos Dados

Todo o pré-processamento foi encapsulado em funções modulares (`inspecionar_datasets`, `preparar_dados_economia_e_rondas` e `preparar_dados_coletivos`), com as seguintes decisões técnicas:

- **Codificação:** leitura de `data-since-april-2021.csv` com `encoding='latin1'` (`ISO-8859-1`) para evitar erros com caracteres especiais.
- **Valores ausentes (`NaN`):**
  - Remoção de registros sem `RoundHistory` (677 partidas) ou sem `GameID` (12 partidas) em `Game_Rounds.csv`.
  - Uso da coluna `kast` de `data-since-april-2021.csv` (**99,86%** preenchida) em vez de `KAST_Percent` de `Game_Scoreboard.csv` (**97,9%** ausente), evitando imputação artificial.
- **Integridade e tipos:** remoção de duplicidades de `GameID`, padronização de nomes de mapas, conversão numérica de placares e filtro exclusivo para equipes completas (`n_players == 5`).
- **Remoção de *outlier* de coleta:** exclusão do `GameID = 5532` (mapa *Haven*), que registrava valores inconsistentes de banco entre as rodadas 1 e 3 (`581.300` e `590.000` créditos), aplicando o limite `Bank_R1_R3 <= 60000`.
- **Correção de viés posicional (`Team1` vs. `Team2`):** na base original `Games.csv`, `Team1` concentrava **77,17%** das vitórias. Cada partida foi espelhada nas duas perspectivas, calibrando a linha de base exatamente em **50,00%**.

Após o tratamento, a análise consolidou **29.704 registros simétricos** de economia/rodadas e **49.722 registros** de desempenho coletivo (equipes-mapa).

---

## Principais Resultados

### Eixo 01 — Economia Inicial (Rodadas 1 a 3)
- **Correlação de Pearson:** $r = 0{,}2428$ ($p < 0{,}001$)
- **Correlação de Spearman:** $\rho = 0{,}2471$ ($p < 0{,}001$)
- O diferencial de créditos nas três primeiras rodadas apresenta associação positiva e estatisticamente significativa com a vitória final na partida.

### Eixo 02 — Desempenho Coletivo vs. Dependência Individual
- **Assistências por rodada (Vencedores vs. Perdedores):**
  - Teste *t* de Student: $t = 120{,}08$ ($p < 0{,}001$)
  - Teste de Mann-Whitney: $U = 4{,}81 \times 10^8$ ($p < 0{,}001$)
- **Taxa de vitória por terço de KAST médio da equipe:**
  - Terço Baixo: **5,3%**
  - Terço Central: **51,3%**
  - Terço Alto: **94,4%**

### Eixo 03 — Probabilidades Condicionais por Marco Crítico

| Marco Crítico | Probabilidade de Vitória (%) |
| :--- | :---: |
| Linha de Base (Início) | 50,00% |
| Vitória no *Pistol Round* (R1) | 63,17% |
| Vantagem Econômica R1–R3 (3º Terço) | 64,54% |
| *Pistol* + Rodada *Anti-Eco* (2–0) | 66,15% |
| Vitória nos 2 *Pistols* do Mapa | 75,89% |
| Maioria de *First Kills* (`FK > FD`) | 75,96% |
| *Pistol* + *Anti-Eco* + *Bônus* (3–0) | 78,07% |

---

## Tecnologias Utilizadas

- **Python 3**
- **Pandas** e **NumPy** — manipulação, agregação e limpeza dos datasets
- **SciPy (`scipy.stats`)** — testes de hipóteses (Pearson, Spearman, *t* de Student e Mann-Whitney)
- **Matplotlib** e **Seaborn** — visualização estatística dos três eixos
- **gdown** — download automático e reprodutível dos datasets a partir do Google Drive

---

## Como Executar

O notebook é totalmente reprodutível tanto no **Google Colab** quanto em ambiente local. Ao executar a primeira célula, o código verifica automaticamente se os 7 CSVs já estão no diretório atual, na subpasta `dados_valorant` ou no Google Drive montado; caso contrário, instala o `gdown` e baixa os arquivos automaticamente da pasta pública configurada.

### Opção 1: Google Colab
1. Faça upload do arquivo `.ipynb` no [Google Colab](https://colab.research.google.com/).
2. Execute todas as células em ordem (**Ambiente de execução > Executar tudo**).

### Opção 2: Ambiente Local
```bash
# 1. Clone o repositório
git clone [https://github.com/](https://github.com/)<seu-usuario>/<seu-repositorio>.git
cd <seu-repositorio>

# 2. Instale as dependências
pip install numpy pandas matplotlib seaborn scipy gdown jupyter

# 3. Abra o notebook
jupyter notebook
```

---

## Autores

- **Alan Felipe dos Santos Silva**
- **Arthur de Oliveira Silva**
- **Felipe Matheus dos Santos Maia da Silva**
- **Isaac Santos de Andrade**

**Orientação:** Prof. Nirton Filho — Centro Universitário Jorge Amado (UNIJORGE)

---

## Referências

GOWER, Evan. **Valorant Esports**. [S. l.]: Kaggle, [2021]. Disponível em: https://www.kaggle.com/datasets/evangower/valorant-esports-top-earnings. Acesso em: 27 nov. 2026.

QUALIDEA1217. **Valorant Pro Matches Statistics**. [S. l.]: Kaggle, 2023. Disponível em: https://www.kaggle.com/datasets/qualidea1217/valorant-pro-matches-since-april-2021. Acesso em: 27 nov. 2026.

VISUALIZE25. **Valorant Pro Matches - Full Data**. [S. l.]: Kaggle, 2022. Disponível em: https://www.kaggle.com/datasets/visualize25/valorant-pro-matches-full-data. Acesso em: 27 nov. 2026.
