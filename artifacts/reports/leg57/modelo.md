# Modelo de voto individual

459.293 votos (Sim × Não/Obstrução) em 1.138 votações. Validação cruzada por votação (5 grupos).

| Modelo | Acerto | AUC | Log-loss |
| --- | --- | --- | --- |
| M0 · segue o partido | 89,2% | 0,914 | 0,324 |
| M1 · partido, governo e colegas | 88,0% | 0,944 | 0,296 |
| M2 · + perfil do deputado e tema | 92,8% | 0,977 | 0,187 |

Votos imprevisíveis (probabilidade do voto observado abaixo de 20%): 13.293 (2,9%); 45,5% deles contra a orientação do partido.

## O que mais pesa na previsão (M2)

- colegas_sim: 0,7129
- dep_disciplina: 0,0735
- plenario_sim: 0,0720
- dep_apoio_gov: 0,0660
- or_governo: 0,0603
- dep_sim: 0,0156
- or_partido: 0,0138
- comunidade: 0,0071

## Mais imprevisíveis (100+ votos)

- Rafael Fera (PODE): 11,6% de 284 votos (mediana do partido: 3,8%)
- Kim Kataguiri (UNIÃO): 10,3% de 901 votos (mediana do partido: 3,6%)
- Paulinho da Força (SOLIDARIEDADE): 9,9% de 414 votos (mediana do partido: 6,2%)
- Marco Bertaiolli (PSD): 9,3% de 107 votos (mediana do partido: 3,5%)
- Luiz Carlos Hauly (PODE): 8,8% de 809 votos (mediana do partido: 3,8%)
- Weliton Prado (SOLIDARIEDADE): 8,6% de 834 votos (mediana do partido: 6,2%)
- Hugo Leal (PSD): 8,5% de 740 votos (mediana do partido: 3,5%)
- Newton Cardoso Jr (MDB): 8,2% de 539 votos (mediana do partido: 3,7%)
- Glaustin da Fokus (PODE): 7,9% de 669 votos (mediana do partido: 3,8%)
- Flavinha (MDB): 7,8% de 102 votos (mediana do partido: 3,7%)

## Temas com mais votos imprevisíveis

- Energia, Recursos Hídricos e Minerais: 3,1% de 24.652 votos
- Administração Pública: 2,9% de 131.505 votos
- Direitos Humanos e Minorias: 2,9% de 71.789 votos
- Finanças Públicas e Orçamento: 2,9% de 176.146 votos
- Meio Ambiente e Desenvolvimento Sustentável: 2,9% de 46.769 votos
- Direito Penal e Processual Penal: 2,8% de 37.436 votos
