# Modelo de voto individual

25.616 votos (Sim × Não/Obstrução) em 367 votações. Validação cruzada por votação (5 grupos).

| Modelo | Acerto | AUC | Log-loss |
| --- | --- | --- | --- |
| M0 · segue o partido | 90,6% | 0,915 | 0,261 |
| M1 · partido, governo e colegas | 88,3% | 0,936 | 0,260 |
| M2 · + perfil do senador e tema | 92,2% | 0,964 | 0,191 |

Votos imprevisíveis (probabilidade do voto observado abaixo de 20%): 721 (2,8%); 21,2% deles contra a orientação do partido.

## O que mais pesa na previsão (M2)

- colegas_sim: 0,1726
- plenario_sim: 0,1595
- or_partido: 0,1025
- dep_disciplina: 0,0238
- or_governo: 0,0225
- dep_apoio_gov: 0,0202
- dep_sim: 0,0126
- comunidade: 0,0074

## Mais imprevisíveis (100+ votos)

- José Aníbal (PSDB): 6,0% de 50 votos (mediana do partido: 3,8%)
- Luis Carlos Heinze (PP): 5,1% de 353 votos (mediana do partido: 3,1%)
- Renan Calheiros (MDB): 5,0% de 179 votos (mediana do partido: 2,9%)
- Esperidião Amin (PP): 4,8% de 354 votos (mediana do partido: 3,1%)
- Oriovisto Guimarães (PODE): 4,7% de 318 votos (mediana do partido: 3,4%)
- José Serra (PSDB): 4,6% de 280 votos (mediana do partido: 3,8%)
- Telmário Mota (PROS): 4,5% de 244 votos (mediana do partido: 4,0%)
- Otto Alencar (PSD): 4,5% de 314 votos (mediana do partido: 2,6%)
- Dário Berger (MDB): 4,4% de 338 votos (mediana do partido: 2,9%)
- Major Olimpio (PSL): 4,4% de 160 votos (mediana do partido: 3,5%)

## Temas com mais votos imprevisíveis

