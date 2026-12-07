# Modelo de voto individual

12.587 votos (Sim × Não/Obstrução) em 191 votações. Validação cruzada por votação (5 grupos).

| Modelo | Acerto | AUC | Log-loss |
| --- | --- | --- | --- |
| M0 · segue o partido | 90,5% | 0,917 | 0,269 |
| M1 · partido, governo e colegas | 87,6% | 0,925 | 0,303 |
| M2 · + perfil do senador e tema | 92,9% | 0,968 | 0,190 |

Votos imprevisíveis (probabilidade do voto observado abaixo de 20%): 366 (2,9%); 40,2% deles contra a orientação do partido.

## O que mais pesa na previsão (M2)

- plenario_sim: 0,2007
- colegas_sim: 0,1319
- or_partido: 0,1227
- dep_apoio_gov: 0,0515
- or_governo: 0,0473
- dep_sim: 0,0226
- dep_disciplina: 0,0217
- colegas_n: 0,0128

## Mais imprevisíveis (100+ votos)

- Irajá (PSD): 7,8% de 103 votos (mediana do partido: 2,7%)
- Cleitinho (REPUBLICANOS): 6,5% de 186 votos (mediana do partido: 4,3%)
- Romário (PL): 6,4% de 141 votos (mediana do partido: 2,1%)
- Renan Calheiros (MDB): 6,0% de 117 votos (mediana do partido: 2,5%)
- Flávio Arns (PSB): 5,8% de 156 votos (mediana do partido: 4,1%)
- Lucas Barreto (PSD): 5,5% de 163 votos (mediana do partido: 2,7%)
- Mara Gabrilli (PSD): 5,3% de 132 votos (mediana do partido: 2,7%)
- Margareth Buzetti (PSD): 5,2% de 96 votos (mediana do partido: 2,7%)
- Angelo Coronel (PSD): 5,2% de 154 votos (mediana do partido: 2,7%)
- Cid Gomes (PSB): 5,1% de 98 votos (mediana do partido: 4,1%)

## Temas com mais votos imprevisíveis

