# Modelo de voto individual

12.464 votos (Sim × Não/Obstrução) em 189 votações. Validação cruzada por votação (5 grupos).

| Modelo | Acerto | AUC | Log-loss |
| --- | --- | --- | --- |
| M0 · segue o partido | 90,5% | 0,917 | 0,271 |
| M1 · partido, governo e colegas | 86,1% | 0,919 | 0,327 |
| M2 · + perfil do senador e tema | 92,9% | 0,968 | 0,199 |

Votos imprevisíveis (probabilidade do voto observado abaixo de 20%): 438 (3,5%); 36,8% deles contra a orientação do partido.

## O que mais pesa na previsão (M2)

- plenario_sim: 0,3046
- or_partido: 0,2352
- or_governo: 0,1104
- colegas_sim: 0,1070
- dep_apoio_gov: 0,1006
- dep_sim: 0,0332
- dep_disciplina: 0,0206
- colegas_n: 0,0147

## Mais imprevisíveis (100+ votos)

- Irajá (PSD): 10,8% de 102 votos (mediana do partido: 3,3%)
- Sergio Moro (UNIÃO): 8,7% de 172 votos (mediana do partido: 3,0%)
- Lucas Barreto (PSD): 8,0% de 163 votos (mediana do partido: 3,3%)
- Romário (PL): 7,1% de 140 votos (mediana do partido: 1,8%)
- Alessandro Vieira (MDB): 7,1% de 156 votos (mediana do partido: 3,2%)
- Cleitinho (REPUBLICANOS): 6,5% de 184 votos (mediana do partido: 4,0%)
- Flávio Arns (PSB): 6,5% de 154 votos (mediana do partido: 4,9%)
- Luis Carlos Heinze (PP): 6,2% de 145 votos (mediana do partido: 4,7%)
- Cid Gomes (PSB): 6,1% de 98 votos (mediana do partido: 4,9%)
- Oriovisto Guimarães (PODE): 5,8% de 154 votos (mediana do partido: 5,6%)

## Temas com mais votos imprevisíveis

