# Modelo de voto individual

786.779 votos (Sim × Não/Obstrução) em 1.970 votações. Validação cruzada por votação (5 grupos).

| Modelo | Acerto | AUC | Log-loss |
| --- | --- | --- | --- |
| M0 · segue o partido | 93,0% | 0,939 | 0,244 |
| M1 · partido, governo e colegas | 92,9% | 0,972 | 0,205 |
| M2 · + perfil do deputado e tema | 94,3% | 0,984 | 0,155 |

Votos imprevisíveis (probabilidade do voto observado abaixo de 20%): 20.172 (2,6%); 81,5% deles contra a orientação do partido.

## O que mais pesa na previsão (M2)

- colegas_sim: 0,8260
- plenario_sim: 0,0504
- dep_disciplina: 0,0451
- dep_apoio_gov: 0,0338
- or_partido: 0,0203
- or_governo: 0,0140
- colegas_n: 0,0055
- dep_sim: 0,0049

## Mais imprevisíveis (100+ votos)

- Nelho Bezerra (UNIÃO): 8,8% de 216 votos (mediana do partido: 3,8%)
- Ricardo Izar (PP): 8,3% de 1.275 votos (mediana do partido: 1,9%)
- Rodrigo Maia (DEM): 8,1% de 491 votos (mediana do partido: 2,5%)
- Danrlei de Deus Hinterholz (PSD): 7,6% de 853 votos (mediana do partido: 3,0%)
- Mauro Nazif (PSB): 7,5% de 1.774 votos (mediana do partido: 2,4%)
- Gastão Vieira (PROS): 7,3% de 1.143 votos (mediana do partido: 3,4%)
- Hélio Costa (REPUBLICANOS): 7,2% de 1.803 votos (mediana do partido: 1,3%)
- Tabata Amaral (PDT): 7,1% de 1.754 votos (mediana do partido: 3,3%)
- Daniel Coelho (CIDADANIA): 7,1% de 1.583 votos (mediana do partido: 3,5%)
- Angela Amin (PP): 6,9% de 1.799 votos (mediana do partido: 1,9%)

## Temas com mais votos imprevisíveis

- Política, Partidos e Eleições: 4,2% de 42.204 votos
- Educação: 2,7% de 52.101 votos
- Energia, Recursos Hídricos e Minerais: 2,7% de 69.707 votos
- Administração Pública: 2,7% de 226.423 votos
- Viação, Transporte e Mobilidade: 2,4% de 59.886 votos
- Saúde: 2,4% de 118.412 votos
