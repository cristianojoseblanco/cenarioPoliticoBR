# Modelo de voto individual

786.779 votos (Sim × Não/Obstrução) em 1.970 votações. Validação cruzada por votação (5 grupos).

| Modelo | Acerto | AUC | Log-loss |
| --- | --- | --- | --- |
| M0 · segue o partido | 93,0% | 0,939 | 0,244 |
| M1 · partido, governo e colegas | 93,0% | 0,972 | 0,204 |
| M2 · + perfil do deputado e tema | 94,3% | 0,984 | 0,155 |

Votos imprevisíveis (probabilidade do voto observado abaixo de 20%): 20.236 (2,6%); 81,4% deles contra a orientação do partido.

## O que mais pesa na previsão (M2)

- colegas_sim: 0,7830
- plenario_sim: 0,0570
- dep_disciplina: 0,0492
- dep_apoio_gov: 0,0320
- or_partido: 0,0156
- or_governo: 0,0131
- colegas_n: 0,0069
- dep_sim: 0,0054

## Mais imprevisíveis (100+ votos)

- Nelho Bezerra (UNIÃO): 9,3% de 216 votos (mediana do partido: 3,8%)
- Rodrigo Maia (DEM): 8,6% de 491 votos (mediana do partido: 2,4%)
- Patrick Dorneles (PSD): 8,5% de 106 votos (mediana do partido: 3,1%)
- Ricardo Izar (PP): 7,8% de 1.275 votos (mediana do partido: 1,8%)
- Daniel Coelho (CIDADANIA): 7,4% de 1.583 votos (mediana do partido: 4,5%)
- Danrlei de Deus Hinterholz (PSD): 7,4% de 853 votos (mediana do partido: 3,1%)
- Tabata Amaral (PDT): 7,3% de 1.754 votos (mediana do partido: 3,4%)
- Angela Amin (PP): 7,2% de 1.799 votos (mediana do partido: 1,8%)
- Mauro Nazif (PSB): 7,2% de 1.774 votos (mediana do partido: 2,5%)
- Bozzella (PSL): 6,9% de 1.698 votos (mediana do partido: 1,6%)

## Temas com mais votos imprevisíveis

- Política, Partidos e Eleições: 4,1% de 42.204 votos
- Educação: 2,7% de 52.101 votos
- Energia, Recursos Hídricos e Minerais: 2,7% de 69.707 votos
- Administração Pública: 2,7% de 226.423 votos
- Saúde: 2,5% de 118.412 votos
- Viação, Transporte e Mobilidade: 2,4% de 59.886 votos
