# Modelo de voto individual

25.616 votos (Sim × Não/Obstrução) em 367 votações. Validação cruzada por votação (5 grupos).

| Modelo | Acerto | AUC | Log-loss |
| --- | --- | --- | --- |
| M0 · segue o partido | 90,6% | 0,915 | 0,261 |
| M1 · partido, governo e colegas | 88,7% | 0,936 | 0,260 |
| M2 · + perfil do senador e tema | 92,1% | 0,963 | 0,191 |

Votos imprevisíveis (probabilidade do voto observado abaixo de 20%): 760 (3,0%); 20,8% deles contra a orientação do partido.

## O que mais pesa na previsão (M2)

- colegas_sim: 0,1799
- plenario_sim: 0,1582
- or_partido: 0,1047
- or_governo: 0,0258
- dep_apoio_gov: 0,0218
- dep_disciplina: 0,0199
- dep_sim: 0,0131
- comunidade: 0,0068

## Mais imprevisíveis (100+ votos)

- José Aníbal (PSDB): 6,0% de 50 votos (mediana do partido: 4,0%)
- Elmano Férrer (PP): 5,8% de 312 votos (mediana do partido: 4,3%)
- José Serra (PSDB): 5,7% de 280 votos (mediana do partido: 4,0%)
- Veneziano Vital do Rêgo (MDB): 5,6% de 306 votos (mediana do partido: 3,1%)
- Luis Carlos Heinze (PP): 5,4% de 353 votos (mediana do partido: 4,3%)
- Otto Alencar (PSD): 5,1% de 314 votos (mediana do partido: 2,3%)
- Esperidião Amin (PP): 5,1% de 354 votos (mediana do partido: 4,3%)
- Irajá (PSD): 4,9% de 244 votos (mediana do partido: 2,3%)
- Cid Gomes (PDT): 4,8% de 167 votos (mediana do partido: 2,3%)
- Eliane Nogueira (PP): 4,7% de 128 votos (mediana do partido: 4,3%)

## Temas com mais votos imprevisíveis

