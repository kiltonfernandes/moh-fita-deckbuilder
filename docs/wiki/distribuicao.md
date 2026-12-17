[Início](../../README.md) · [Wiki](../../README.md#wiki)

# Distribuição binomial e raridade

Gameplay · Em teste · 2026-12-16

Decisão confirmada em 16/12/2026: a distribuição nominal dos poderes especiais usa somente as 110 fitas especiais. As 40 básicas ficam fora dessa contagem. A curva deve apoiar variedade, colecionismo e raridade, com parâmetros ajustáveis por testes.

## Frequência nominal dos dez poderes
Hipótese inicial: garantir 3 fitas por poder (30 no total), distribuir as 80 restantes segundo Binomial(n=9, p=0,35), nos índices 0 a 9. Converter expectativas em inteiros pelo método dos maiores restos, mantendo exatamente 110 fitas. A ordem dos efeitos na curva é uma hipótese de balanceamento e poderá ser trocada sem modificar o catálogo total.

| Poder | Fitas |
| Overload | 5 |
| Distortion | 11 |
| Compression | 20 |
| Harmony | 25 |
| Amplify | 21 |
| Feedback | 12 |
| Reverb | 6 |
| Improvise | 4 |
| Rewind | 3 |
| Syncopation | 3 |
| Total | 110 |

## Raridade do catálogo completo
Proposta independente para as 150 fitas: Binomial(n=4, p=0,25), com inteiros pelos maiores restos. Esta raridade pode combinar ataque, defesa, custo, intensidade e escassez do efeito.

| Raridade | Fitas (proposta) |
| Common | 47 |
| Uncommon | 63 |
| Rare | 32 |
| Epic | 7 |
| Legendary | 1 |
| Total | 150 |

Ainda falta cruzar os dois eixos: matriz de 40 básicas + 110 especiais por cinco raridades, distribuição por gênero e poder, e valor de cada fita. Fitas básicas podem ser raras por seus atributos. Uma especial de baixo nível pode ser comum. Frequência nominal de um tipo de poder não é a taxa de encontrá-lo em uma loja/recompensa. Calibrar taxas de obtenção à parte, evitando raridade automaticamente superior em todo combate.

## Critérios do catálogo
- Exatamente 150 IDs únicos e 150 faixas.
- 40 fitas com poder ausente e 110 com exatamente um poder válido.
- Soma dos dez poderes = 110.
- Soma das cinco raridades = 150.
- Validar força/custo, diversidade de decks e ausência de estratégias infinitas.

## Tiragem por raridade
Decisão: cada título possui tiragem própria, baseada na sua raridade. Tiragens aprovadas como referência inicial: Common 200, Uncommon 150, Rare 75, Epic 25, Legendary 5 por título.
| Raridade | Títulos | Tiragem por título | Exemplares no mundo |
| Common | 47 | 200 | 9.400 |
| Uncommon | 63 | 150 | 9.450 |
| Rare | 32 | 75 | 2.400 |
| Epic | 7 | 25 | 175 |
| Legendary | 1 | 5 | 5 |
| Total | 150 | · | 21.430 |
Título e exemplar serão entidades diferentes. O poder e a faixa pertencem ao título. A propriedade pertence ao exemplar. A tiragem é finita no mundo, com inventários consistentes entre NPCs, lojas e recompensas. A geração procedural de NPCs não cria cópias além da tiragem.

## Exemplares destinados aos rivais
375 colecionadores × 20 = 7.500 exemplares nos rosters (aprox. 35% dos 21.430). Reserva = 13.930 exemplares. Alocação interna candidata, proporcional ao estoque por raridade, arredondada para manter as somas e preservar três Legendary fora dos rosters:
| Raridade | Nos rosters | Reserva |
| Common | 3.290 | 6.110 |
| Uncommon | 3.307 | 6.143 |
| Rare | 840 | 1.560 |
| Epic | 61 | 114 |
| Legendary | 2 | 3 |
| Total | 7.500 | 13.930 |
Essa matriz por raridade é hipótese, ainda não fixada pelo usuário. Distribuição dos 375 colecionadores por região, número total de adversários e exemplares nos rosters foram aprovados. Títulos/obtenção específicos devem respeitar os canais de compra e garimpo e regras de acesso. Duração em turnos passa a compor atributos e balanceamento.

## Distribuição de economia e reputação dos NPCs
Além da distribuição de tiragens, iniciar/reproduzir dinheiro e reputação dos 375 rivais por curvas binomiais. Ver artigo 'Simulação econômica dos colecionadores'. A distribuição inicial não será repartida novamente a cada carregamento, pois os atributos mudam por ações do jogador e dos NPCs. A matriz de exemplares representa o estado inicial. NPCs podem adquirir Rare, Epic e Legendary por garimpo e alterar seus rosters. Toda aquisição Epic/Legendary deve aparecer na Sintoniza.

---

Cards vinculados · 111, 114, 115, 118, 119, 125
