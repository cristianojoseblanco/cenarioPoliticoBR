# Modelo de voto individual

463.198 votos (Sim × Não/Obstrução) em 1.147 votações. Validação cruzada por votação (5 grupos).

| Modelo | Acerto | AUC | Log-loss |
| --- | --- | --- | --- |
| M0 · segue o partido | 89,2% | 0,914 | 0,324 |
| M1 · partido, governo e colegas | 88,1% | 0,943 | 0,296 |
| M2 · + perfil do deputado e tema | 92,9% | 0,977 | 0,186 |

Votos imprevisíveis (probabilidade do voto observado abaixo de 20%): 13.293 (2,9%); 45,6% deles contra a orientação do partido.

## O que mais pesa na previsão (M2)

- colegas_sim: 0,7672
- dep_disciplina: 0,0738
- plenario_sim: 0,0704
- dep_apoio_gov: 0,0617
- or_governo: 0,0586
- dep_sim: 0,0127
- or_partido: 0,0115
- colegas_n: 0,0081

## Mais imprevisíveis (100+ votos)

- Rafael Fera (PODE): 11,0% de 291 votos (mediana do partido: 4,1%)
- Dr. Daniel Soranz (PSD): 10,9% de 257 votos (mediana do partido: 3,6%)
- Paulinho da Força (SOLIDARIEDADE): 10,3% de 417 votos (mediana do partido: 6,0%)
- Marco Bertaiolli (PSD): 10,3% de 107 votos (mediana do partido: 3,6%)
- Kim Kataguiri (UNIÃO): 10,0% de 910 votos (mediana do partido: 3,6%)
- Weliton Prado (SOLIDARIEDADE): 9,4% de 842 votos (mediana do partido: 6,0%)
- Glaustin da Fokus (PODE): 8,7% de 678 votos (mediana do partido: 4,1%)
- Hugo Leal (PSD): 8,7% de 748 votos (mediana do partido: 3,6%)
- Chiquinho Brazão (UNIÃO): 8,2% de 182 votos (mediana do partido: 3,6%)
- Pedro Paulo (PSD): 8,1% de 604 votos (mediana do partido: 3,6%)

## Temas com mais votos imprevisíveis

- Energia, Recursos Hídricos e Minerais: 3,2% de 24.652 votos
- Administração Pública: 2,9% de 132.806 votos
- Direito Penal e Processual Penal: 2,9% de 37.436 votos
- Finanças Públicas e Orçamento: 2,9% de 177.469 votos
- Direitos Humanos e Minorias: 2,8% de 72.705 votos
- Economia: 2,7% de 66.601 votos
