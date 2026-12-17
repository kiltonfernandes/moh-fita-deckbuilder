[Início](../../README.md) · [Wiki](../../README.md#wiki)

# Dez poderes especiais

Gameplay · Em teste · 2026-12-17

Aprovado: os poderes são componentes reutilizáveis, com nomes em inglês, disponíveis em diferentes fitas e gêneros. Cada uma das 110 fitas especiais recebe um poder. As 40 básicas ficam sem efeito especial.

## Catálogo de efeitos
| Poder | Efeito proposto |
| Overload | +N de ataque por fita anteriormente jogada neste turno |
| Amplify | Aumenta em N% o próximo ataque |
| Distortion | Ignora N pontos de defesa adversária |
| Reverb | Repete N% do ataque anterior |
| Compression | Reduz em N o próximo dano recebido |
| Rewind | Retorna N fitas aleatórias do descarte à mão |
| Improvise | Compra N fitas |
| Syncopation | Reduz em N o custo de energia da próxima fita |
| Harmony | +N de ataque por gênero distinto anteriormente jogado neste turno |
| Feedback | Reflete N% do próximo dano efetivamente recebido |

## Intensidade: cinco níveis candidatos
| Poder | I | II | III | IV | V |
| Overload | +1 | +2 | +3 | +4 | +5 |
| Amplify | 20% | 35% | 50% | 75% | 100% |
| Distortion | 2 | 4 | 6 | 8 | 10 |
| Reverb | 20% | 35% | 50% | 75% | 100% |
| Compression | 2 | 4 | 6 | 8 | 10 |
| Rewind | 1 | 1 | 2 | 2 | 3 |
| Improvise | 1 | 1 | 2 | 2 | 3 |
| Syncopation | 1 | 1 | 2 | 2 | 3 |
| Harmony | +1 | +2 | +3 | +4 | +5 |
| Feedback | 20% | 35% | 50% | 75% | 100% |

Valores experimentais, não finais. Níveis e efeitos são configuráveis, com limites e gatilhos explícitos. Rewind, Improvise e Syncopation exigem testes de economia de ação. Reverb e Feedback não podem formar recursões ilimitadas. Confirmar duração de cada efeito e comportamento quando não houver alvo válido.

## Adaptação ao novo Walkman de três slots
As regras de 16/12/2026 mantêm os 10 poderes reutilizáveis e acrescentam fitas com duração de vários turnos e três slots ativos simultâneos. Os efeitos podem disparar ao inserir, durante uma rodada ativa, ao receber/causar dano ou ao expirar. Classificar explicitamente cada efeito e testar empilhamento, efeito recorrente e duração, para que os poderes acompanhem a permanência da fita sem criar loops. Os gatilhos específicos continuam em teste.

## Teste dos poderes nas versões 0.8.0 e 0.9.0
Entraram no treino as 19 fitas especiais de nível I do acervo atual. As 7 básicas são Último Metrô, Chão de Sol, Ferro Vivo, Fio Solto, Baile 404, Meia Volta, Viaduto. A distribuição do catálogo completo continua em aberto.

| Poder | Fitas | Valor no nível I | Disparo e duração |
| Overload | Sinal Azul, Rua de Mão | +1 ATQ por fita anterior neste turno. | Ao entrar, só nesta rodada |
| Amplify | Fita Dupla, Subestação, Luz de neon | +20% no próximo ataque. | Uma vez ao entrar, soma percentuais depois dos bônus |
| Distortion | Aço e Chuva | Ignora 2 pontos de defesa rival. | Em cada rodada em que toca, até o limite da defesa |
| Reverb | Garagem 9, Ponto Final | Repete 20% do ataque anterior. | Uma vez ao entrar, usa o ataque impresso total da rodada anterior |
| Compression | Luz Baixa, Na Sacada, Horizonte | Reduz em 2 o próximo dano sofrido. | Primeiro dano positivo após defesa enquanto toca |
| Rewind | Pela Janela | Recupera 1 fita do descarte. | Uma retirada aleatória do descarte na entrada, sem efeito se vazio |
| Improvise | De Esquina | Compra 1 fita extra. | Uma compra na entrada, com a regra de reciclar o descarte |
| Syncopation | Sem Catraca | A próxima fita custa 1 a menos. | Próxima entrada enquanto toca. Pode reduzir o custo a zero |
| Harmony | Fim da Feira, Chá das Seis, Valsa Violeta, Céu de Laje | +1 ATQ por estilo distinto já tocado no turno. | Ao entrar, conta cada gênero uma vez e só nesta rodada |
| Feedback | Martelo 86 | Devolve 20% do próximo dano. | Primeira perda de PV após os bloqueios enquanto toca. O eco encerra a cadeia |

No duelo, F exibe a ficha e os dois Walkmans informam o bônus ou o estado da reação. A prévia usa somente as fitas visíveis e preserva a ordem da pilha. O rival usa as mesmas regras. A resolução soma as duas forças antes de retirar PV, subtrai a defesa efetiva e o escudo, e aplica o eco uma única vez. A reflexão usa apenas os PV que a vítima poderia perder e fica limitada a 100%. Os percentuais são arredondados ao inteiro mais próximo, com meio ponto para cima. O sinal de menos diante de DEF na fita Distortion indica redução da defesa rival.

Para conferir, jogue Baile 404 e na rodada seguinte Garagem 9. As duas somam 8 de ataque impresso. Reverb acrescenta 1 pelos 4 pontos da primeira rodada. O total de 9 entra no cálculo contra a defesa do Thomas.

---

Cards vinculados · 30, 114, 115, 116
