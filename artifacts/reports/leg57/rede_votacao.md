# Rede de votação — Plenário

Parâmetros em `config/sources.yaml` → `redes`. Data dos dados: ver `data/metadata/camara`.

## Dados

- Votações nominais no Plenário: 1.149
  - sem voto com valor (secretas): 2
  - minoria abaixo de 2,5%: 89
  - incluídas: 1.058 de 1.149 (92,1%)
- Deputados na matriz: 644; no grafo: 620 de 644 (96,3%)
- Arestas (kNN = 15): 7.569

## Comunidades (variante principal)

- Modularidade: 0,601
- Estabilidade entre 20 sementes (ARI médio): 0,943
- Correspondência com partido: ARI 0,385, NMI 0,516

| Comunidade | Deputados | Partidos principais | Concordância interna média |
| --- | --- | --- | --- |
| C1 | 165 | PL 100, UNIÃO 21, PP 15, MDB 6, NOVO 4, REPUBLICANOS 4 | 80,2% |
| C2 | 152 | UNIÃO 45, PP 42, PODE 15, PSDB 9, REPUBLICANOS 8, PSD 6 | 84,5% |
| C3 | 118 | PT 75, PSB 14, PCdoB 10, PV 4, PDT 3, UNIÃO 2 | 93,8% |
| C4 | 94 | PSD 44, MDB 38, UNIÃO 3, REPUBLICANOS 2, SOLIDARIEDADE 2, PODE 2 | 83,3% |
| C5 | 55 | REPUBLICANOS 43, PSD 3, MDB 2, PODE 2, PP 2, UNIÃO 1 | 87,7% |
| C6 | 19 | PSOL 15, REDE 3, PDT 1 | 95,7% |
| C7 | 17 | PDT 16, PSB 1 | 91,3% |

## Partidos divididos entre comunidades

| Partido | Deputados no grafo | Na comunidade principal do partido | Distribuição |
| --- | --- | --- | --- |
| AVANTE | 7 | 3 de 7 (42,9%) | C2 3, C3 2, C1 1, C5 1 |
| CIDADANIA | 5 | 2 de 5 (40,0%) | C1 2, C2 2, C4 1 |
| MDB | 52 | 38 de 52 (73,1%) | C4 38, C1 6, C2 5, C5 2, C3 1 |
| PDT | 20 | 16 de 20 (80,0%) | C7 16, C3 3, C6 1 |
| PL | 108 | 100 de 108 (92,6%) | C1 100, C2 6, C4 1, C5 1 |
| PODE | 23 | 15 de 23 (65,2%) | C2 15, C1 3, C5 2, C4 2, C3 1 |
| PP | 61 | 42 de 61 (68,9%) | C2 42, C1 15, C5 2, C4 1, C3 1 |
| PRD | 7 | 5 de 7 (71,4%) | C2 5, C1 2 |
| PSB | 17 | 14 de 17 (82,4%) | C3 14, C2 2, C7 1 |
| PSD | 57 | 44 de 57 (77,2%) | C4 44, C2 6, C1 3, C5 3, C3 1 |
| PSDB | 13 | 9 de 13 (69,2%) | C2 9, C1 3, C3 1 |
| PV | 5 | 4 de 5 (80,0%) | C3 4, C2 1 |
| REDE | 5 | 3 de 5 (60,0%) | C6 3, C3 2 |
| REPUBLICANOS | 57 | 43 de 57 (75,4%) | C5 43, C2 8, C1 4, C4 2 |
| SOLIDARIEDADE | 6 | 3 de 6 (50,0%) | C2 3, C4 2, C3 1 |
| UNIÃO | 72 | 45 de 72 (62,5%) | C2 45, C1 21, C4 3, C3 2, C5 1 |

## Pontes entre comunidades (maior coeficiente de participação)

Deputados cujas 15 ligações mais fortes se espalham por mais de uma comunidade.

| Deputado | Partido | UF | Comunidade | Participação |
| --- | --- | --- | --- | --- |
| Leandre | PSD | PR | C5 | 0,74 |
| Félix Mendonça Júnior | PDT | BA | C7 | 0,73 |
| Fábio Teruel | MDB | SP | C4 | 0,73 |
| Meire Serafim | UNIÃO | AC | C4 | 0,73 |
| Marussa Boldrin | MDB | GO | C4 | 0,73 |
| Marreca Filho | PRD | MA | C2 | 0,73 |
| Pompeo de Mattos | PDT | RS | C7 | 0,73 |
| Alceu Moreira | MDB | RS | C5 | 0,73 |
| Sargento Portugal | PODE | RJ | C5 | 0,73 |
| Leonardo Gadelha | PODE | PB | C3 | 0,73 |
| Márcio Honaiser | PDT | MA | C7 | 0,73 |
| Gilson Daniel | PODE | ES | C2 | 0,72 |
| Celso Sabino | UNIÃO | PA | C4 | 0,72 |
| Renan Ferreirinha | PSD | RJ | C4 | 0,72 |
| Carlos Sampaio | PSD | SP | C2 | 0,72 |

## Sensibilidade

ARI = 1 significa partição idêntica à principal; perto de 0, sem relação.

| Variante | Votações | Deputados | Comunidades | Modularidade | ARI vs principal |
| --- | --- | --- | --- | --- | --- |
| codificacao=B | 1.049 | 619 | 7 | 0,602 | 0,943 |
| codificacao=C | 1.058 | 620 | 7 | 0,601 | 0,957 |
| minoria=0.0 | 1.147 | 624 | 6 | 0,589 | 0,867 |
| minoria=0.1 | 910 | 606 | 7 | 0,623 | 0,919 |
| knn=10 | 1.058 | 620 | 7 | 0,613 | 0,869 |
| knn=25 | 1.058 | 620 | 4 | 0,583 | 0,788 |
