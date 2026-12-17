[Início](../../README.md) · [Wiki](../../README.md#wiki)

# Combate por turnos

Gameplay · Em teste · 2026-12-17

Conceito: Life sim com deck builder de desafios entre colecionadores de São Paulo. Um Walkman especial de três slots reproduz até três fitas simultaneamente, com duração própria e interação de ataque e defesa. Disputar combates com entradas de moeda fictícia para ganhar ou perder dinheiro e reputação, com elegibilidade por nível.

## Regras confirmadas
- Roster fechado de 20 fitas selecionado antes da batalha.
- Ambos iniciam com 5 fitas na mão.
- Ambos recebem 2 pontos de energia a cada rodada. Energia não utilizada acumula para a rodada seguinte, sem teto definido.
- Cada fita possui ataque, defesa, custo de energia, duração de 1, 2, 3, 4, 5 ou mais turnos (dependendo do estilo) e poder opcional.
- Cada Walkman especial comporta até 3 fitas tocando ao mesmo tempo. Inserir paga custo de energia. A fita começa a tocar, atacar e defender na rodada em que entra.
- Enquanto uma fita toca, seus atributos de ataque e defesa continuam ativos durante as rodadas de sua duração. Se o rival não tiver defesa ativa, o ataque atinge diretamente seu PV.
- As músicas ativas tocam simultaneamente, produzindo cacofonia intencional. A duração tática em turnos é independente da duração do arquivo de áudio.
- PV base 50, com faixa de 45 a 55, derivado da defesa média das 20 fitas do roster (aprovado). Usar como referência PV = 50 + clamp(round((D − 4) × 5), −5, 5). D é média da defesa impressa. Calibrar valores e arredondamento após atributos finais.
- Cada duelista deposita uma entrada igual de moeda fictícia do jogo. O vencedor recebe o pote total e ganha reputação. O perdedor perde a entrada e reputação. O rival também é um colecionador.

## Resolução proposta para protótipo
1. Ambos recebem +2 energia, somada ao saldo anterior. Mão inicial de 5. Compra de 1 fita por rodada a partir da segunda é hipótese.
2. Cada lado escolhe fitas que consegue pagar e tem slot disponível. Pode passar e guardar energia. Cada inserção paga uma vez.
3. As fitas já ativas continuam tocando, e as recém-inseridas já entram na resolução da rodada. Somar ataques e defesas ativas de cada lado (após poderes, se aplicáveis).
4. Regra aprovada: dano a cada colecionador = max(0, ataque total do outro − sua defesa total). A ordem de escolha e o momento da resolução simultânea depois das escolhas continuam como proposta de teste. Não ter fita ativa implica zero defesa básica nessa resolução. Poderes podem alterar o cálculo.
5. Decrementar a duração de todas as fitas ativas em 1 após a resolução, liberar slot e encaminhar fita vencida à área de descarte. Fita de duração 1 participa da rodada de inserção, e fita de duração 3 participa de três rodadas. Não cobrar energia adicional enquanto toca.
6. Se vitória/derrota não ocorreu, conservar energia restante e iniciar a próxima rodada. Decidir regra de empate e ganho de recompensas.

## Exemplo aprovado pelo usuário
Rodada 1: cada lado tem 2 de energia e 5 fitas na mão. O protagonista toca uma fita de custo 1, sobra 1. Rival não tem fita jogável e conserva 2. A fita do protagonista ataca diretamente o PV adversário porque o rival não possui fita defensiva ativa. Rodada 2: o protagonista começa com 3 de energia (1 + 2). Rival com 4 (2 + 2). Se a fita do protagonista tiver duração maior que 1, ela continua ativa e ataca/defende na rodada 2 sem novo custo, ocupando um slot. Exemplo hipotético de atributos: ataque 4, defesa 2, duração 3: causa 4 de dano no primeiro turno a rival sem defesa e permanece por mais dois turnos.

## Pontos a validar
Ordem de escolha simultânea ou alternada, visibilidade da intenção inimiga, resolução simultânea, gatilhos e duração dos poderes (a soma de ataque menos defesa está confirmada), arredondamento de PV, compra e descarte/reciclagem, substituição antecipada de fita ativa, limite de mão e interação de poderes durante múltiplos turnos. Definir gatilhos de poderes (inserção, rodada ativa, eventos ou expiração) e prevenir loops. Misturar as três músicas ativas do jogador. Escutar também as três do adversário ou usar mix separado ainda está em aberto.

## Entrada e reputação
Exemplo aprovado: entrada R$10 fictícios por lado. Pote R$20, vencedor recupera sua entrada e ganha R$10 líquido, perdedor perde R$10. A reputação determina níveis e quem pode ser desafiado. Quanto maior a reputação, maior valor mínimo. Candidatos de balanceamento: 7 níveis, desafio com diferença máxima de 1 nível, entrada mínima do nível mais alto, R$20 a R$2.000 por lado, e duelo introdutório de R$10. Valores, empates, cancelamento e deltas ainda a definir. Reservar entradas atomicamente, não duplicar dinheiro, não deixar saldo negativo. NPCs duelam entre si no motor de combate sem renderização (ou modelo calibrado) e seguem as mesmas regras.

## Validação na Sprint 4
O primeiro duelo nasce de um encontro na rua. Thomas Mendes, o colecionador C056 da Paulista, fica no vão do MASP ao lado do banco. Aproxime-se e interaja ou toque nele. É possível recusar, revisar o acervo ou escolher entre um duelo guiado e outro livre. A exploração e o relógio ficam em pausa durante a batalha. O retorno mantém a etapa da missão Lado B e a seleção de 20 fitas.

No guia, Baile 404 custa 1 de energia, tem 4 de ataque, 3 de defesa e dura 3 rodadas. O jogador usa apenas essa fita. A mão preparada de Thomas tem custo mínimo 3, então ele passa e sofre 4 de dano. O saldo de 1 do protagonista vira 3 ao receber mais 2. O saldo de 2 de Thomas vira 4. A fita continua por duas rodadas sem outro pagamento. Se ela estiver na reserva, o jogador pode incluí-la no roster ou escolher o duelo livre.

Para testar na v0.4.0, a mão livre é sorteada e cada lado compra uma fita por rodada a partir da segunda. O descarte é reembaralhado quando a pilha acaba. O resumo aparece antes da ejeção e mostra dano, energia e duração. As escolhas são resolvidas simultaneamente. Se ambos chegarem a zero PV na mesma rodada, há empate. O botão de áudio alterna entre o Walkman do jogador, ambos e silêncio. Esta partida é de treino. Dinheiro, reputação e efeitos dos poderes ficam para etapas posteriores.

## Leitura da mesa na Sprint 5
Thomas fica na faixa de cima, o jogador na de baixo e a mão na base da tela. Cada Walkman mostra três posições, os PV e a energia disponível. As fitas em reprodução têm uma barra de duração e indicam quantas rodadas ainda contam, incluindo a atual.

Selecione uma fita com um clique, as setas ou as teclas de 1 a 5. Confira o custo pago uma vez, o ataque, a defesa e a duração. A previsão mostra a energia que sobraria, os novos totais e o dano com as fitas já visíveis. A resposta do rival pode mudar o resultado. F abre a ficha sem efetuar a jogada. Um clique em uma fita ativa permite consultar também as fitas de Thomas. Confirme com E e encerre a rodada com Espaço. O resumo mostra o dano recebido por cada lado e o saldo para o próximo turno.

## Encaixe e energia na versão 0.7.0
Quando uma fita entra em jogo, ela desliza até o compartimento e a tampa se fecha. As fitas de Thomas entram pela parte de cima da tela. A animação acompanha o estado dos dois aparelhos e conserva o cálculo simultâneo de dano.

Se a energia disponível for menor que o custo de uma fita, a opção escurece e informa quanto falta. A ficha continua acessível com F. A mão recupera o brilho conforme a energia volta. Para testar, toque Baile 404 no guia, encerre a primeira rodada e acompanhe a resposta de Thomas na segunda. Ajustes permite reduzir o movimento.

---

Cards vinculados · 29, 30, 31, 37, 38, 44, 79, 83, 106, 109, 116, 117, 120, 250, 251
