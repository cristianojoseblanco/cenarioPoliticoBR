# Rede de votação — Plenário

Parâmetros em `config/sources.yaml` → `redes`. Data dos dados: ver `data/metadata/camara`.

## Dados

- Votações nominais no Plenário: 1.140
  - sem voto com valor (secretas): 2
  - minoria abaixo de 2,5%: 87
  - incluídas: 1.051 de 1.140 (92,2%)
- Deputados na matriz: 644; no grafo: 619 de 644 (96,1%)
- Arestas (kNN = 15): 7.555

## Comunidades (variante principal)

- Modularidade: 0,600
- Estabilidade entre 20 sementes (ARI médio): 0,895
- Correspondência com partido: ARI 0,397, NMI 0,523

| Comunidade | Deputados | Partidos principais | Concordância interna média |
| --- | --- | --- | --- |
| C1 | 165 | PL 100, UNIÃO 21, PP 15, MDB 6, NOVO 4, REPUBLICANOS 4 | 80,2% |
| C2 | 148 | UNIÃO 45, PP 42, PODE 15, PSDB 9, PL 7, REPUBLICANOS 7 | 84,9% |
| C3 | 115 | PT 75, PSB 14, PCdoB 9, PV 4, UNIÃO 3, AVANTE 2 | 93,9% |
| C4 | 84 | PSD 43, MDB 36, CIDADANIA 1, SOLIDARIEDADE 1, REPUBLICANOS 1, UNIÃO 1 | 83,8% |
| C5 | 61 | REPUBLICANOS 45, PSD 5, MDB 4, PODE 2, PP 2, UNIÃO 1 | 86,7% |
| C6 | 27 | PDT 18, PSD 2, PP 1, SOLIDARIEDADE 1, UNIÃO 1, PSB 1 | 87,2% |
| C7 | 19 | PSOL 15, REDE 3, PDT 1 | 95,8% |

## Partidos divididos entre comunidades

| Partido | Deputados no grafo | Na comunidade principal do partido | Distribuição |
| --- | --- | --- | --- |
| AVANTE | 7 | 3 de 7 (42,9%) | C2 3, C3 2, C1 1, C5 1 |
| CIDADANIA | 5 | 2 de 5 (40,0%) | C1 2, C4 1, C2 1, C6 1 |
| MDB | 52 | 36 de 52 (69,2%) | C4 36, C1 6, C2 5, C5 4, C3 1 |
| PDT | 20 | 18 de 20 (90,0%) | C6 18, C7 1, C3 1 |
| PL | 108 | 100 de 108 (92,6%) | C1 100, C2 7, C5 1 |
| PODE | 23 | 15 de 23 (65,2%) | C2 15, C1 3, C5 2, C3 1, C6 1, C4 1 |
| PP | 61 | 42 de 61 (68,9%) | C2 42, C1 15, C5 2, C6 1, C3 1 |
| PRD | 7 | 4 de 7 (57,1%) | C2 4, C1 2, C6 1 |
| PSB | 17 | 14 de 17 (82,4%) | C3 14, C2 2, C6 1 |
| PSD | 57 | 43 de 57 (75,4%) | C4 43, C5 5, C2 4, C1 3, C6 2 |
| PSDB | 13 | 9 de 13 (69,2%) | C2 9, C1 3, C3 1 |
| PV | 5 | 4 de 5 (80,0%) | C3 4, C2 1 |
| REDE | 5 | 3 de 5 (60,0%) | C7 3, C3 2 |
| REPUBLICANOS | 57 | 45 de 57 (78,9%) | C5 45, C2 7, C1 4, C4 1 |
| SOLIDARIEDADE | 6 | 3 de 6 (50,0%) | C2 3, C6 1, C4 1, C3 1 |
| UNIÃO | 72 | 45 de 72 (62,5%) | C2 45, C1 21, C3 3, C6 1, C4 1, C5 1 |

## Pontes entre comunidades (maior coeficiente de participação)

Deputados cujas 15 ligações mais fortes se espalham por mais de uma comunidade.

| Deputado | Partido | UF | Comunidade | Participação |
| --- | --- | --- | --- | --- |
| Socorro Neri | PP | AC | C6 | 0,78 |
| Meire Serafim | UNIÃO | AC | C3 | 0,77 |
| Celso Sabino | UNIÃO | PA | C6 | 0,77 |
| Sérgio Brito | PSD | BA | C6 | 0,77 |
| Marreca Filho | PRD | MA | C2 | 0,75 |
| Fábio Teruel | MDB | SP | C4 | 0,74 |
| Renan Ferreirinha | PSD | RJ | C4 | 0,74 |
| Marcelo Nilo | REPUBLICANOS | BA | C5 | 0,73 |
| Amom Mandel | CIDADANIA | AM | C6 | 0,73 |
| Marussa Boldrin | MDB | GO | C5 | 0,73 |
| Leonardo Gadelha | PODE | PB | C3 | 0,73 |
| Carlos Sampaio | PSD | SP | C5 | 0,73 |
| Sargento Portugal | PODE | RJ | C5 | 0,73 |
| Ribeiro Neto | PRD | MA | C6 | 0,73 |
| Gilson Daniel | PODE | ES | C2 | 0,72 |

## Sensibilidade

ARI = 1 significa partição idêntica à principal; perto de 0, sem relação.

| Variante | Votações | Deputados | Comunidades | Modularidade | ARI vs principal |
| --- | --- | --- | --- | --- | --- |
| codificacao=B | 1.042 | 618 | 7 | 0,601 | 0,945 |
| codificacao=C | 1.051 | 620 | 7 | 0,600 | 0,916 |
| minoria=0.0 | 1.138 | 624 | 6 | 0,592 | 0,862 |
| minoria=0.1 | 905 | 606 | 7 | 0,621 | 0,935 |
| knn=10 | 1.051 | 619 | 7 | 0,613 | 0,913 |
| knn=25 | 1.051 | 619 | 4 | 0,582 | 0,747 |
