# MÓ FITA! • Uma história de pai para filho

<!-- build:start -->
## 🎮 Build atual · v0.211.0 · O livro das mudanças

**Download** · O binário ainda não está no GitHub.

Em Pinheiros, abra o **Livro de mudanças** na quadra 90. Depois que um comércio trocar de dono, escolha **Localizar antigo dono** para reencontrá-lo. Na Faria Lima, os escritórios abrem às 8h e fecham às 19h, quando o salão de duelos da quadra 92 abre as portas. O salão fecha às 23h.

**Controles** · Pressione **T** para abrir o mapa, **6** para Pinheiros ou **5** para Faria Lima. Em **Endereços**, escolha a quadra. Use **E** para seguir e entrar. Na rua, **H** adianta uma hora.

**Testes da sprint 211** · Passaram 12 suítes do Godot e 14 testes JavaScript. A equipe conferiu 18 portas, os trajetos de 14 histórias e os horários de abertura e fechamento. No Godot, uma troca simulada identificou o antigo dono pelo nome e pelo marcador no mapa. Na prévia 2D do Chrome, a equipe abriu o livro e o salão.

**Limitações** · Os horários são provisórios e o mapa simplifica a posição das portas. A equipe conferiu o pacote localmente. Ainda faltam o teste em uma máquina Windows, a validação do WebGL 2 e a verificação do download autenticado em produção.

<!-- build:end -->

## O jogo

MÓ FITA! Uma história de pai para filho é um simulador de vida e um deck builder de fitas em São Paulo. A câmera vê as ruas de cima, em pixel art. O jogador cria o filho adulto e começa no apartamento que divide apenas com o pai, com pouco dinheiro, um Walkman especial e 20 fitas para a primeira batalha.

## Produção

[Quadro com 345 cards](docs/backlog.md) · [Histórico de 212 sprints](docs/sprints.md) · [Review da sprint 211](docs/sprints/211.md)

## Wiki

Os 92 artigos estão incluídos abaixo. Expanda um título para ler o texto completo. Os capítulos da campanha e as missões revelam partes da história.

### Projeto

<details>
<summary><strong>Visão do jogo</strong></summary>

Projeto · Definido · 2026-12-17

MÓ FITA! Uma história de pai para filho é um simulador de vida e um deck builder de fitas em São Paulo. A câmera vê as ruas de cima, em pixel art. O jogador cria o filho adulto e começa no apartamento que divide apenas com o pai, com pouco dinheiro, um Walkman especial e 20 fitas para a primeira batalha.
 
#### Um dia possível
Às 6h, ler a Sintoniza, marcar no mapa a vaga de um sebo e seguir até lá. Depois do turno, um colecionador comenta um fechamento na região. A conversa pode render um pin, um convite para show ou um duelo. À noite, montar o roster e combinar o próximo encontro pelo Papo.
 
#### O que continua acontecendo
375 colecionadores disputam dinheiro e reputação. A cidade muda de dono, de hábitos e de vitrines. Todos continuam com a mesma idade. Os títulos são finitos e os 21.430 exemplares têm dono e histórico. A campanha Domingo à Tarde acompanha a busca pela primeira gravação da banda de heavy metal do pai.
 
#### Escopo
Godot 4, sete regiões iniciais, 150 músicas, 45 missões fixas e oportunidades procedurais. O Estúdio organiza a produção. Os prazos do plano são estimativas para um protótipo inicial. Números de teste podem ser recalibrados sem alterar as regras de aquisição nem os dois finais.

#### Protótipo jogável 0.7.0
O recorte disponível começa na Paulista, perto de Thomas. O celular no canto inferior esquerdo abre com Z. A opção Domingo ou a Galeria conduz à estante do rádio, onde está a foto de 1987.

Use K para salvar e R para retomar. A gravação local inclui posição, calendário, fase, coleção, ordem das fitas, conversa, placares, vagas, rota e fotografia. O jogo lê os registros anteriores do Papo e da Sintoniza. Cada modo mantém seu próprio arquivo ou registro local, com recuperação do estado anterior quando possível. O relógio fica parado enquanto o jogo está fechado. Encerrar durante um duelo devolve o personagem à cidade ao reabrir.

---

Cards vinculados · 5, 9, 10, 75, 85, 121, 6, 8, 47, 148, 3, 15, 22, 87, 98

</details>

<details>
<summary><strong>Domingo à Tarde · campanha principal</strong></summary>

Projeto · Definido · 2026-12-16

Um filho adulto, um pai que trabalha a semana inteira e um rádio na sala. O filho procura a fita de estreia da antiga banda paulistana de heavy metal do pai para ouvi-la com ele. A busca não tem limite de dias nem exige romance, emprego específico ou todas as missões opcionais. A família é formada apenas pelos dois.
 
#### Sequência de capítulos
- 01 · Domingo à tarde. Fotografia com a marca de uma gráfica e pin de pista na Paulista.
- 02 · Antes de você nascer. Cartaz de 1987, crédito de guitarra e dois contatos do underground.
- 03 · Ecos do underground. Nome provisório do primeiro disco, Antes do Último Trem, e data da sessão de estreia.
- 04 · Cinco exemplares. Cinco registros únicos, pista da galeria e acesso à rota do final alternativo.
- 05 · A cidade tem memória. Pin de acesso restrito com lembrete, R$ 2.000 de entrada e nível Mestre ou Ícone indicados.
- 06 · A última fita. Pote, exemplar pessoal e manchete obrigatória. Um registro único impede duplicar o prêmio ao recarregar.
- 07 · Aperta o play. Créditos e retorno à cidade com relações, moradia, fitas e atividades intactas. O final alternativo nunca bloqueia o verdadeiro. Fora da janela, a audição é normal e o celular sugere o próximo domingo.
 
#### Regras de continuidade
A campanha começa com a descoberta da foto. Fora de domingo das 14h às 18h, o pai trabalha e está ausente do apartamento. No domingo ele vê o Palmeiras de costas. A foto esconde o rosto. O filho pode sair de casa e retornar em qualquer domingo. As condições são verificadas no instante em que o rádio começa a tocar.
 
#### Dois finais
A fita pessoal 001/005 e vitória registrada contra o Arquivista, no subsolo do Butantã, liberam o final verdadeiro. As cópias 002 a 005 conquistadas em outros duelos dão o final alternativo. Ouvir qualquer fita em outro aparelho não dispara os créditos. Nenhum final apaga o save. A rota verdadeira continua disponível após o alternativo. Gravar os dois marcos para impedir repetição automática do desfecho.
 
#### Direção
Nomes da banda, do disco, da galeria e de personagens secundários são propostas de roteiro. Os sete artigos por capítulo contêm objetivos e caminhos de recuperação. A aba História acompanha o roteiro e o ensaio visual da última cena.

---

Cards vinculados · 53, 54, 55, 56, 57, 58, 59, 64, 65

</details>

<details>
<summary><strong>Guia das 45 histórias de São Paulo</strong></summary>

Projeto · Definido · 2026-12-16

Cada missão fixa conta uma história que só se completa uma vez por partida. Os títulos, regiões e dificuldades estão definidos. Os nomes menores, recompensas e valores de teste podem mudar com o balanceamento. As histórias não expiram em definitivo. Se um endereço mudar, o Papo indica a próxima oportunidade.
 
| Região | Fáceis | Médias | Difíceis |
| Higienópolis-Mackenzie | 3 | 2 | 1 |
| Paulista | 2 | 4 | 2 |
| Oscar Freire | 2 | 2 | 1 |
| Fradique Coutinho | 2 | 3 | 1 |
| Faria Lima | 2 | 3 | 2 |
| Pinheiros | 2 | 3 | 2 |
| Butantã | 2 | 3 | 1 |
| Total | 15 | 20 | 10 |
 
#### Leitura
Na Wiki, selecione Missões fixas e filtre por bairro ou dificuldade. Cada ficha está ligada ao cartão de implementação. Grupos privados guardam objetivos por ID da missão. As histórias não exigem relações românticas nem entregam a fita pessoal como recompensa.

---

Cards vinculados · 144, 155

</details>

### Produção

<details>
<summary><strong>Sete sprints e backlog</strong></summary>

Produção · Definido · 2026-12-16

O plano de sete dias entrega um protótipo integrado no Godot 4. Uma pessoa, até oito horas de esforço por janela de 24 horas, sem prazo absoluto até iniciar a primeira sprint. As seis horas estimadas na maioria dos dias deixam margem para revisão e integração. Não há produção automática de código durante a contagem.
 
| Ciclo | Objetivo | Esforço |
| 1 | Criar a cena base e validar o controle do filho e a câmera. Mapear os gatilhos das duas rotas narrativas. | 8 h |
| 2 | Percorrer um trecho da Paulista, entrar e sair de uma loja e avançar o calendário de teste. | 6 h |
| 3 | Preparar 20 fitas de teste, validar a seleção para o duelo e calcular os PV. | 6 h |
| 4 | Jogar rodadas com os três slots, duração, dano e energia acumulada. Reproduzir o caso 3 contra 4. | 6 h |
| 5 | Responder a um colecionador de teste pelo Papo e disputar um duelo a partir da resposta. | 6 h |
| 6 | Abrir a edição das 6h, seguir o pin de uma vaga e registrá-la em Pendências. | 6 h |
| 7 | Achar a foto, salvar, voltar ao jogo e exportar uma demonstração testável do percurso da semana. | 6 h |
 
#### Escopo restante
Na data do planejamento, 2016 h no backlog sem sprint. Estimativas de ordem de grandeza, sujeitas a revisão após o teste. Iniciar pela fundação, depois cidade, acervo, duelo, celular, mapa e integração. O número do cartão é estável. Dependências estão nos detalhes. A tela Sprints recalcula a carga quando o escopo muda. Os cartões históricos da primeira versão ficam no arquivo.
 
#### Depois do protótipo
Priorizar persistência, geografia, catálogo, combate final e reputação. A seguir, ligar economia, vida cotidiana, relações e narrativa. Produzir os 45 roteiros jogáveis e os 15 trabalhos em lotes. Medir desempenho, corrigir bloqueios, verificar direitos de áudio e testar a exportação. O esforço de produção completa depende de arte, geração musical, escopo e testes adicionais.

---

Cards vinculados · 10, 5, 9, 6, 8, 7, 18, 24, 78, 109, 117, 79, 29, 31, 34, 33, 37, 113, 45, 41, 53, 47, 51, 50, 52, 74, 156, 23

</details>

<details>
<summary><strong>Sprints 8 a 14 · Arte, movimento e escala</strong></summary>

Produção · Definido · 2026-12-17

Partimos da versão 0.7.0 testada por Kilton. Cada janela tem até oito horas estimadas. Os cartões que já tinham uma parte implementada registram a estimativa original no histórico. A antecipação desta semana foi solicitada pelo proprietário.

#### Revisão do protótipo
O pai usava o mesmo corpo de um pedestre em pé. Faltavam apoio no sofá e gesto de repouso. O filho era desenhado à frente de todos, a passada arrastava o pé de apoio e os pedestres continuavam trocando os pés sem levar a velocidade em conta. A virada da foto era instantânea. À noite, uma única camada escurecia inclusive as fachadas. Cada ponto será revisto na cena e no modo 2D.

#### Medidas para crescer
Conservar a referência do pé, o tempo de jogo e os dados das versões anteriores. Medir as rotas usando os obstáculos, manter IDs estáveis, contar os trechos ativos e comparar avanço por minuto com saltos de calendário. Não transformar o ensaio de distância em cobrança de passagem.

| Sprint | Entrega | Cards | Estimativa | Critério de saída |
| 8 | Passos e silhuetas | MF-027, MF-254 | 8 h | Refinar o pixel art do filho e dos pedestres. Dar peso às passadas em oito direções, ordenar a profundidade e reservar ao pai uma pose sentada de costas, sem antecipar o desfecho. |
| 9 | O papel na dobradiça | MF-060 | 8 h | Animar a retirada e a virada da foto, aproximar a dobra e a letra do bilhete e preservar a descoberta ao pular ou reduzir o movimento. |
| 10 | A luz da Paulista | MF-025 | 8 h | Rever a paleta ao longo do dia, iluminar vitrines e sinalizar funcionamento, inclusive para quem chega à noite. Preservar a entrada em casa. |
| 11 | A pé ou de metrô | MF-076, MF-088 | 8 h | Calibrar distâncias, passos, ritmo do relógio e entradas. Mostrar no celular uma comparação de tempo e o traçado de referência das sete paradas da Linha 4, sem vender viagens. |
| 12 | Endereços com memória | MF-077, MF-094 | 8 h | Separar endereços, ocupantes e visitas por semente. Vincular os pontos interativos às estações e validar os acessos a pé, inclusive depois de reabrir o jogo. |
| 13 | Mais Paulista por vez | MF-016 | 8 h | Carregar só os trechos próximos, explorar as duas pontas do quarteirão e guardar o que mudou. Fazer dez idas e voltas e medir a retenção de recursos. |
| 14 | Uma cidade, um relógio | MF-128, MF-151 | 8 h | Fazer os bairros avançarem com o mesmo calendário de 336 dias. Usar eventos ordenados e sem duplicação, testar intervalos longos e expor o resumo na Agenda. |

#### Ajustes pedidos durante o desenvolvimento
A Sprint 8 passa a incluir MF-114, os dez poderes, juntamente com a revisão de movimento da batalha, a resposta da barra de vida, a entrada do Thomas e a indicação do efeito nos dois Walkmans. MF-027, MF-254 e MF-114 ocupam 2, 2 e 4 horas estimadas. A Sprint 9 inclui MF-030 para resolver combinações de poderes e testar os limites, com 2 horas além das 6 horas de MF-060. Estimativas registradas nos cartões.

O mapa das Sprints 11 a 13 será isométrico, com acesso direto na rua e pelo celular. Cada região terá seu próprio identificador, quarteirões e pontos de interesse. O estilo segue a referência da Paulista com pilares vermelhos, prédios de vidro, ipês e sombras em tons violetas. A cidade pode crescer em partes e manter o estado local quando um setor sair da memória.

#### Resultado das sete entregas
As sete versões de 0.8.0 a 0.14.0 foram publicadas no estúdio com 13 cartões concluídos, revisão por versão e arquivos de Windows x64. Na 0.14.0, os oito grupos de testes do Godot totalizaram 222 verificações. Foram testados os 676 pares ordenados de fitas, o avanço por dez anos de jogo e a ida e volta entre os dois extremos da rua. A diferença de memória estática entre a primeira e a décima amostra foi de 320 bytes. Esse ensaio mede o processo de teste em Godot sem janela. O perfil de GPU e de taxa de quadros em aparelho físico continua pendente.

#### Roteiro de teste
1. Em Builds, abra a versão 0.14.0. Na rua, use T, escolha Paulista, aproxime duas vezes e visite a quadra do MASP. Volte um nível e procure o Giro 33.
2. Abra o Papo e marque o duelo guiado. Toque Baile 404, feche a rodada e depois toque Garagem 9. O bônus de Reverb leva o ataque a 9. Veja a redução de defesa de Aço e Chuva do Thomas e compare o dano final. Use F para conferir a ficha da fita.
3. Confira a Agenda no celular, a mudança das vitrines à noite e a pista no verso da foto. Salve e retome para conferir a posição, o acervo e as visitas.

A prévia do navegador foi conferida em 2D. A soma SHA-256 do ZIP baixado pela página da 0.14.0 corresponde ao arquivo exportado. O executável em Windows, o jogo em WebGL 2 com GPU e o controle físico ainda precisam de teste em aparelho.

---

Cards vinculados · 27, 254, 60, 25, 76, 88, 77, 94, 16, 128, 151

</details>

<details>
<summary><strong>Sprints 15 a 21 · Da quadra à primeira viagem</strong></summary>

Produção · Definido · 2026-12-17

#### Ponto de partida
A versão 0.14.0 tem 63 quadras independentes, sete regiões consultáveis e um trecho caminhável na Paulista. A próxima etapa começa pelas ferramentas de criação e termina com a primeira ida e volta pelo metrô. A dupla escolhida para o piloto é Paulista e Higienópolis-Mackenzie. São paradas vizinhas no jogo e a portaria da faculdade oferece um destino fácil de reconhecer.

#### Planejamento
Os nove cartões somam 56 horas estimadas em sete ciclos de 24 horas corridas. Cada ciclo tem 8 horas de trabalho estimado. Os critérios abaixo são metas de teste. A execução desta etapa ainda não começou.

| Sprint | Entrega | Cartões | Critério de saída |
| 15 | Uma quadra por arquivo | MF-014 (8 h) | Importar a quadra do MASP do Tiled duas vezes. Preservar as portas, os limites, a colisão e os acessos sem duplicação. Conferir que as 62 vizinhas continuam idênticas. |
| 16 | Por baixo da marquise | MF-015 (8 h) | Separar o cenário em oito camadas. Caminhar atrás de uma árvore e sob a marquise, de dia e à noite. Conferir a posição dos pés e a leitura do personagem em Godot e 2D. |
| 17 | Onde o trem pode parar | MF-092 (4 h), MF-255 (4 h) | Sinalizar paradas indisponíveis e filtrar destinos de missões, vagas e bilhetes. Preparar a saída de um setor e restaurar a posição se a troca falhar. |
| 18 | Mais bairros no mesmo mapa | MF-093 (8 h) | Vincular estações e quadras a identificadores estáveis. Adicionar uma oitava região apenas no teste, com mais de nove quadras. Conferir a seleção, o zoom, a retirada do módulo e a leitura de uma partida antiga. |
| 19 | A cidade continua fora da tela | MF-091 (8 h) | Carregar o setor de destino por demanda e validar uma chegada livre. Alternar dez vezes entre Paulista e um trecho de teste de Higienópolis. Medir memória, preservar as visitas e conferir o compromisso de um morador na volta. |
| 20 | Da Paulista à portaria | MF-256 (4 h), MF-257 (4 h) | Preparar um trecho a pé na saída de Higienópolis-Mackenzie e uma prévia da viagem na Paulista. Exibir destino, tempo, custo e saldo. Cancelar ou rejeitar um pedido inválido deve preservar a partida. |
| 21 | Primeira viagem de ida e volta | MF-090 (8 h) | Viajar entre Paulista e Higienópolis-Mackenzie, andar até a portaria e voltar. Debitar uma vez por embarque concluído. Simular falha e toque duplo, salvar e retomar. Conservar a posição, a hora e o saldo em caso de falha. |

#### Direção de arte e expansão
Preservar o desenho isométrico das quadras e a visão de rua na exploração. Conservar o alinhamento entre a porta desenhada, a colisão e o ponto de chegada. No mapa, carregar apenas as miniaturas gerais e a área detalhada em foco. Repetir a troca de uma única quadra, verificar a identidade das vizinhas e medir tempo de carregamento, quadros e memória em condições comparáveis. A região adicional da Sprint 18 pertence ao ensaio de expansão. O plano de conteúdo continua com sete regiões.

#### Divisão do trabalho
MF-091 reserva 4 horas na Sprint 17 para registrar a origem e 8 horas na Sprint 19 para carregar o destino. MF-090 reserva 4 horas na Sprint 20 para conferir a viagem e 8 horas na Sprint 21 para executar a ida e volta. O quadro registra cada parte separadamente. O trecho da portaria terá 4 horas próprias. O restante de Higienópolis, as plataformas completas e a ligação de todos os acessos continuam em MF-066, MF-089 e MF-019.

#### Critérios comuns
Testar com uma partida nova e uma da versão anterior. Conferir toque, teclado, movimento reduzido, colisão e retorno ao mapa. Preservar acervo, pistas, visitas, edição do jornal e compromissos do Papo. Repetir o duelo com Thomas após a troca de bairro. Usar saldo de teste no piloto enquanto a economia estiver em desenvolvimento. Uma falha de embarque preserva os dados de origem e permite tentar novamente. Registrar os resultados e as limitações em cada review.

#### Decisões após o teste da 0.14.0
Verificar se a escala da quadra facilita localizar a porta, se os poderes dos dois Walkmans ficam claros e se o tempo das animações sustenta a tensão. Registrar o retorno na review do cartão correspondente e rever a ordem antes de ampliar o piloto.

#### Resultado do piloto em 17/12/2026

As sete versões da 0.15.0 à 0.21.0 têm uma Review própria. A planta do MASP passou por importação repetida e o teste de expansão inseriu e retirou uma oitava região de doze quadras. Na primeira viagem, os dois sentidos entre Paulista e Higienópolis custam um crédito e cinco minutos cada. Cancelar, tocar duas vezes e encontrar a saída bloqueada fazem parte dos testes.

Na 0.35.0, o pacote exportado completou doze idas e voltas entre a Paulista e Higienópolis. Descontamos as duas primeiras para medir a memória estática do Godot sem janela. Nas dez seguintes, o intervalo entre a menor e a maior amostra foi de 63.204 bytes. O extrato reteve os doze comprovantes mais recentes e o relógio avançou 120 minutos nas 24 viagens. A medição cobre a memória estática do motor nesse percurso. A memória de vídeo e o uso em aparelhos físicos dependem de testes próprios.

---

Cards vinculados · 14, 15, 92, 255, 93, 91, 256, 257, 90

</details>

<details>
<summary><strong>Sprints 22 a 35 · Sete estações e uma fita</strong></summary>

Produção · Definido · 2026-12-17

#### Decisão de produção
A versão 0.14.0 abre o mapa de sete regiões e permite caminhar na Paulista. As Sprints 15 a 21 já aprovadas para execução introduzem importação de quadras, camadas, viagens e a primeira ligação com Higienópolis. As sete seguintes ampliam a linha, ligam as calçadas e levam a uma coleta musical. As oito finais trabalham adversários, leitura da batalha, som, acesso por toque e a conclusão da fita.

#### Revisão de game design
Uma cidade grande precisa dar motivos para desembarcar. Cada estação terá uma silhueta, uma saída, uma gravação para procurar e um adversário com identidade. Os testes de ida e volta devem cobrir também cancelamento, falta de saldo, toque duplo e a volta à Paulista. A recompensa deve ficar disponível ao carregar a partida de novo.

Na batalha, o jogador deve conseguir antecipar o custo, enxergar o último turno e entender quando passou a perder. Reservar efeitos mais fortes para a virada de liderança e os últimos pontos de vida. Preservar o tempo de leitura. Manter textos quando o som estiver desligado e cortar deslocamentos ao reduzir movimento.

#### Plano de 22 a 35
Cada linha corresponde a oito horas estimadas. As estimativas servem ao planejamento e as entregas serão validadas por versão. Os testes usam saldos de demonstração. Os resultados da rodada, a evolução dos cartões e os limites ficam nas reviews.

| Sprint | Entrega | Cartões | Critério de saída |
| 22 | Duas plataformas, um trem | MF-258 | Dar identidade à Paulista e a Higienópolis, animar a chegada e a abertura das portas. Oferecer desembarque pela confirmação ou pelo toque. |
| 23 | Vitrines e escadarias | MF-259 | Abrir Oscar Freire e Fradique Coutinho, com plataformas, placas e ruas próprias. Confirmar que o mapa oferece viagem apenas às quatro paradas em operação. |
| 24 | Do centro ao Butantã | MF-089 | Abrir Faria Lima, Pinheiros e Butantã. Conferir as sete plataformas, os letreiros e o retorno à Paulista em ambas as direções. |
| 25 | A rua começa na saída | MF-019 | Ligar cada saída à calçada com ponto de retorno e duas fachadas interativas. Testar os 42 pares de viagem e o reembarque pelos acessos físicos. |
| 26 | Sete sons para uma fita | MF-260 | Criar um circuito opcional. Coletar uma gravação por região, conferir os carimbos, voltar ao local e preservar a coleção ao salvar. Oferecer recarga do bilhete de teste. |
| 27 | Onde fica a próxima gravação | MF-002, MF-261 | Apontar para a estação em outro setor e para a porta no mesmo bairro. Mostrar a distância de caminhada até o ponto marcado por uma rota livre. |
| 28 | Quem está no bairro | MF-262 | Encontrar seis colecionadores locais com nome e apresentação, desafiar em treino e voltar à mesma rua. Preservar as mensagens e o histórico de Thomas. |
| 29 | Cada rival tem um ritmo | MF-038 | Variar a preferência por ataque, defesa, duração ou economia de energia. Comparar decisões com a mesma mão e manter o duelo guiado reproduzível. |
| 30 | Duelo sem beco sem saída | MF-116 | Simular duelos com sementes fixas. Registrar empates, duração e estados de três slots cheios. Dar uma saída clara para passe e mão sem energia. |
| 31 | O clique da tampa | MF-049, MF-263 | Sonorizar o encaixe e a ejeção nos dois Walkmans, marcar o impacto e uma mudança na liderança. Respeitar silêncio e evitar repetir o som ao redesenhar. |
| 32 | A última volta da fita | MF-264 | Reforçar o último turno por texto, a ameaça de derrota, a leitura do dano e o ritmo da resposta. Com movimento reduzido, apresentar imediatamente o estado final. |
| 33 | O mapa acompanha a partida | MF-265 | Levar o jogador da cidade ao ponto ativo com um toque. Distinguir o bairro atual, o destino e os carimbos. Permitir desfazer a marcação e trocar o próximo ponto. |
| 34 | Jogar no próprio ritmo | MF-266 | Separar efeitos sonoros e movimento, permitir trocar atalhos e gravar as preferências. Fazer o embarque, a coleta e o duelo por toque ou teclado. |
| 35 | A cidade na fita | MF-267, MF-268 | Fechar o circuito com uma mixagem reproduzível e uma lembrança ao voltar. Revisar o primeiro percurso, a recuperação da partida e o duelo, registrando limites de cada plataforma. |

#### Entrega e revisão de design em 17/12/2026

As versões 0.15.0 a 0.35.0 estão no histórico com controles, capturas, testes e limites por cartão. A Review da 35 tem um roteiro curto e o arquivo com os resultados dos duelos. O objetivo da primeira sessão é ouvir como dois lugares distintos entram na mesma fita.

#### Primeiro teste

1. Na Paulista, use Mapa, Paulista e Som. Ouça o Pulso da Paulista no orelhão. No teclado, use T, 2 e B.
2. Abra o mapa, marque Oscar Freire e confirme a viagem. O débito só acontece na saída. Na calçada, toque no objetivo no alto à direita para chegar à loja Vinil Rosa.
3. Confira os dois carimbos em Metrô e Minha fita. Escolha uma gravação e use F para ouvi-la separadamente. Ao juntar as sete, use E para tocar a composição de 9,6 segundos.
4. Experimente o treino de Oscar Freire, depois o de Fradique Coutinho. No mapa do bairro atual, escolha a quadra 8. Se preferir uma leitura imediata do resultado, reduza o movimento em Metrô e Ajustes.

#### Ritmo das batalhas

O adversário anuncia seu estilo antes do duelo. O custo aparece na mão, a fita apagada avisa quando falta energia, e a mesa explica o passe. O encaixe nos dois aparelhos, o choque e a virada de liderança recebem sinais em instantes diferentes. A tela de resultado espera a decisão do jogador.

A série de 700 treinos em modo 2D foi repetida com as mesmas sementes e deu resultados idênticos. O jogador automático tenta jogar as fitas da esquerda para a direita e passa em toda nona rodada. Em um de cada dez treinos, ele só passa. A série serve para encontrar partidas longas, travamentos e combinações extremas. As taxas de vitória das pessoas ainda precisam de testes.

| Região | Perfil | Mediana em rodadas | Maior duração |
| Higienópolis | Cadência | 28,5 | 68 |
| Paulista | Equilíbrio | 14 | 23 |
| Oscar Freire | Pressão | 10 | 17 |
| Fradique Coutinho | Muralha | 29 | 56 |
| Faria Lima | Reserva | 24 | 41 |
| Pinheiros | Faísca | 11 | 18 |
| Butantã | Sustentação | 23,5 | 58 |

Houve 26 empates. A mediana geral foi de 17 rodadas, e 90% dos duelos terminaram até a 36ª. O principal risco é o tempo das partidas defensivas. No próximo teste com pessoas, anote quando o jogador começa a passar por falta de uma escolha interessante. Esse dado vai ajudar a decidir se vale encurtar a duração das defesas ou ajustar os incentivos para atacar.

#### Cobertura

A versão 35 teve 243 verificações no Godot sem janela, incluindo os 42 pares de origem e destino. O teste em 2D passou pela coleção completa, reprodução, restauração de partida, atalhos e toque. O navegador carregou as 21 edições. Os ZIPs baixados pelas Reviews 15 e 35 coincidiram byte por byte com os pacotes originais. O Windows, o controle físico e a execução em WebGL 2 com placa de vídeo ainda precisam de validação direta.

O bilhete é de demonstração, os duelos regionais são de treino e a coleção é opcional. A partida fica no armazenamento local de cada dispositivo e modo. O álbum guarda a fita para ouvir na volta.

---

Cards vinculados · 258, 259, 89, 19, 260, 2, 261, 262, 38, 116, 49, 263, 264, 265, 266, 267, 268

</details>

<details>
<summary><strong>Sprints 36 a 42 · Da fotografia ao catálogo da cidade</strong></summary>

Produção · Em teste · 2026-12-17

#### Primeira semana de produção
Na casa vivem o pai e o filho adulto. A primeira pista vem do verso da foto guardada na estante do rádio. Os capítulos 2 e 3 retomam o carimbo, o cartaz e o livro de sessões. A campanha continua acessível pela pesquisa pública. A gravação é uma pista que se pode reconhecer mesmo com o áudio desligado.

#### Coleção e catálogo
A matriz do catálogo da cidade serve para localizar os exemplares. Ouvir uma amostra no arquivo mantém o dono da fita. As 26 músicas do acervo jogável seguem disponíveis. A produção definitiva das músicas restantes é um item independente.

#### Plano de sete ciclos
Cada sprint tem oito horas estimadas de trabalho. Manter um jogo e uma Review por entrega, com os controles, limites e testes descritos.

| Sprint | Entrega | Cards | Critério de saída |
| 36 | O relógio da sala | MF-028, MF-269 | Mostrar o pai de costas só aos domingos, das 14h às 18h. Dar ao jogador a hora da próxima visita e um caminho claro para a foto. Conferir as quatro bordas de horário em dois domingos. |
| 37 | Som de fita | MF-086 | Comparar a fonte e a gravação em cassete em três estilos. Medir ruído, dinâmica e saturação. Ouvir voz e pulsação de teste com o mesmo volume de referência. |
| 38 | A primeira tomada | MF-004 | Compor o tema de guitarra de Ferro de Domingo. O portão de aço e a contagem distinguem a primeira tomada. Permitir comparar um motivo instrumental sem revelar a cópia pessoal antes da pista. |
| 39 | Antes de você nascer | MF-054, MF-270 | Virar a fotografia, comparar duas edições de 1987, caminhar até o cartaz da Paulista e alinhar o canhoto. Enviar a prova, descobrir o crédito do pai e abrir dois contatos mesmo sem amizade. |
| 40 | Ecos do underground | MF-055 | Ouvir técnica e baixista em qualquer ordem, por contato ou pelo arquivo público. Reconhecer a porta da oficina, conferir o livro de sessões e conservar os relatos ao retomar. |
| 41 | As prateleiras da cidade | MF-111, MF-271 | Completar a matriz de 150 títulos, 25 de cada gênero. Conferir 40 básicas e 110 especiais, as tiragens e os dez poderes. Oferecer uma escuta curta de cada título sem alterar a coleção do jogador. |
| 42 | Um número em cada fita | MF-118 | Registrar 21.430 seriais distintos com titular. Reservar 7.500 para rosters e 13.930 fora deles. Conferir a numeração das cinco promocionais e a reserva da 001 com o Arquivista. |

#### Entregas verificadas em 17/12/2026

As sete versões têm jogo no navegador, pacote de Windows e Review. O total de 622 verificações no Godot inclui testes repetidos entre versões. A coluna final conta verificações por edição, sem janela.

| Sprint | Versão para jogar | Review e Windows | Verificações |
| --- | --- | --- | --- |
| 36 | 0.36.0 | O relógio da sala | 77 |
| 37 | 0.37.0 | Som de fita | 84 |
| 38 | 0.38.0 | A primeira tomada | 85 |
| 39 | 0.39.0 | Antes de você nascer | 89 |
| 40 | 0.40.0 | Ecos do underground | 93 |
| 41 | 0.41.0 | As prateleiras da cidade | 96 |
| 42 | 0.42.0 | Um número em cada fita | 98 |

#### Teste da fotografia e da oficina

Abra Arquivo com Q. Procure a estante, vire e guarde a foto. Se o verso já estiver guardado, vá direto a Pistas. Os dois anúncios podem ser lidos em qualquer ordem. Depois do mural, a consulta pública permite reunir os relatos sem depender de amizade. O caderno preserva a leitura ao carregar a partida. Os testes em dois domingos confirmaram a presença do pai às 14h e às 17h59, e a ausência às 13h59 e às 18h.

#### O que entrou no catálogo

O catálogo tem seis gêneros com 25 títulos em cada um, 40 fitas básicas e 110 com poderes. O registro identifica as 21.430 cópias. Há 7.500 seriais nas seleções dos colecionadores e 13.930 fora delas. A edição MF150-001 continua com o Arquivista.

A mesa de escuta compara três pares de fontes. Os 123 estudos instrumentais de 4 a 4,95 segundos, as 26 músicas originais e a gravação da narrativa completam o catálogo de 150 títulos. O conjunto de batalha continua com os 26 originais. As músicas definitivas dos estudos, as compras e as trocas ficam para etapas posteriores.

#### Ambiente de teste

O teste pelo navegador usou o modo 2D e passou pelas 14 versões, com gravação local. O pacote de dados do Godot coincidiu nas duas exportações de cada edição. O arquivo da 0.49.0 baixado pela Review coincidiu com o ZIP gerado. Ainda faltam testes com o executável em Windows, WebGL 2 em GPU física e controle físico.

---

Cards vinculados · 28, 269, 86, 4, 54, 270, 55, 111, 271, 118

</details>

<details>
<summary><strong>Sprints 43 a 49 · Das cinco cópias à Galeria Sete Portas</strong></summary>

Produção · Em teste · 2026-12-17

#### Segunda semana de produção
A busca passa da história familiar ao acervo dos colecionadores. O coração desenhado ao lado de uma fita liga o recibo ao anúncio da relojoaria. O jogador chega à escada e conhece os requisitos da próxima etapa. O duelo do subsolo e os dois finais ficam para os capítulos 6 e 7.

#### Teste de ritmo
Os 700 treinos da versão 35 tiveram mediana de 17 rodadas e chegaram a 68. Oferecer uma variante curta voluntária, comparando com as mesmas mãos. Manter livre a duração das partidas normais.

#### Plano de sete ciclos
Cada sprint tem oito horas estimadas de trabalho. Manter um jogo e uma Review por entrega, com os controles, limites e testes descritos.

| Sprint | Entrega | Cards | Critério de saída |
| 43 | Quem guarda o quê | MF-119 | Fixar 375 colecionadores nas sete regiões com vinte seriais por roster. Consultar perfis, defesa e fitas por bairro. Repetir a distribuição pela mesma semente e conferir os totais. |
| 44 | Cinco exemplares | MF-056, MF-272 | Cruzar o recibo com o registro das cinco fitas, comparar uma gravação com a primeira tomada e identificar o coração em 001/005. Guardar os titulares conhecidos e reconhecer uma aquisição anterior. |
| 45 | De volta ao aplicativo | MF-032 | Integrar o caderno com Galeria, Papo, Acervo e Sintoniza. Manter os nove aplicativos e voltar à tela de origem, inclusive da Agenda para o jornal. |
| 46 | Horários que se cruzam | MF-036 | Unificar turno, encontro, aluguel e evento no relógio da cidade. Diante de conflito, preservar os dois horários para escolha. Guardar a decisão e calcular a próxima ocorrência. |
| 47 | A cidade tem memória | MF-057, MF-273 | Cruzar o coração do recibo com um anúncio, procurar a relojoaria no Butantã e marcar a Galeria Sete Portas. Reagendar para o próximo último sábado se a janela passar. Mostrar requisitos sem cobrar. |
| 48 | Ensaio de doze rodadas | MF-274, MF-275 | Oferecer um treino curto opcional contra os estilos regionais. Limitar a doze rodadas, decidir pelo saldo de PV e preservar o treino livre, os poderes e a campanha. Medir duas séries comparáveis. |
| 49 | A última vitrine | MF-085, MF-276 | Dar vida à chegada à galeria. Verificar os dois moradores, a grafia, os domingos, os registros e a volta após salvar. Preservar o rosto do pai, os requisitos do subsolo e a posse da 001. |

#### Entregas verificadas em 17/12/2026

As sete versões têm jogo no navegador, pacote de Windows e Review. O total de 1.007 verificações no Godot inclui testes repetidos entre versões. A coluna final conta verificações por edição, sem janela.

| Sprint | Versão para jogar | Review e Windows | Verificações |
| --- | --- | --- | --- |
| 43 | 0.43.0 | Quem guarda o quê | 107 |
| 44 | 0.44.0 | Cinco exemplares | 111 |
| 45 | 0.45.0 | De volta ao aplicativo | 113 |
| 46 | 0.46.0 | Horários que se cruzam | 116 |
| 47 | 0.47.0 | A cidade tem memória | 124 |
| 48 | 0.48.0 | Ensaio de doze rodadas | 127 |
| 49 | 0.49.0 | A última vitrine | 309 |

#### Teste do último sábado

Abra Pessoas com Q e 4. Há 375 colecionadores, distribuídos em sete regiões. Cada seleção contém 20 títulos distintos. Para testar a Agenda use J, depois Q. Tente marcar o turno e o encontro. Uma segunda confirmação troca o compromisso, F conserva a escolha e Esc volta à notícia.

No capítulo 5, reconheça o anúncio e vá ao Butantã. A espera na vitrine exige confirmação. A janela do dia 27 vai das 22h às 23h29. Às 23h30 o relógio mostra a próxima data. No teste com a primeira edição, rever o recibo na galeria fazia repetir o anúncio. Corrigimos a volta à entrada e verificamos a recuperação após salvar.

#### Avaliação do treino curto

Foram comparadas 700 partidas livres com 700 curtas, duas vezes. As repetições foram idênticas. Com a estratégia automática de teste, a mediana caiu de 17 para 12 rodadas. Das 700 partidas, 463 passaram da 12ª rodada no modo livre e 175 tiveram resultado diferente com o limite. Os empates passaram de 26 para 27. A opção curta ficou separada do duelo livre. Na rua, escolha D diante de um dos seis rivais fora da Paulista. O perfil de Thomas foi usado somente como referência na comparação.

#### Continuidade

A animação da vitrine fecha o capítulo 5. A fita permanece com o Arquivista. O subsolo pede 20 fitas, R$ 2.000 e nível Mestre ou Ícone. Economia, reputação, confronto e desfechos dos capítulos 6 e 7 continuam em aberto. A consulta de uma cópia alternativa já adquirida foi verificada com uma partida de teste.

#### Ambiente de teste

O teste pelo navegador usou o modo 2D e passou pelas 14 versões, com gravação local. O pacote de dados do Godot coincidiu nas duas exportações de cada edição. O arquivo da 0.49.0 baixado pela Review coincidiu com o ZIP gerado. Ainda faltam testes com o executável em Windows, WebGL 2 em GPU física e controle físico.

---

Cards vinculados · 119, 56, 272, 32, 36, 57, 273, 274, 275, 85, 276

</details>

<details>
<summary><strong>Sprints 50 a 72 · Da primeira vaga à Carteira</strong></summary>

Produção · Em teste · 2026-12-17

#### Planejamento até a edição 100
A casa do pai continua gratuita. Os valores são fictícios e as condições de cada serviço aparecem antes de aceitar. As 15 atividades compartilham o contrato e o extrato. Cada ofício tem seu próprio desafio e uma forma de corrigir erros.

Cada ciclo tem um objetivo jogável, uma versão e uma Review. A capacidade planejada é de até oito horas por ciclo. Os ajustes de estimativa preservam a indicação original nos comentários dos cards. A avaliação de quem joga fica em aberto.

| Sprint | Entrega | Card | Critério de saída |
| --- | --- | --- | --- |
| 50 | Três partidas na estante | MF-148 | Escolher entre três partidas locais, abrir uma nova em espaço vazio, importar a gravação da 49 e recuperar o registro anterior em caso de falha. Cada espaço guarda seus próprios eventos, saldo, vínculos e exemplares. |
| 51 | Quem é quem no circuito | MF-125 | Dar dinheiro e reputação aos 375 colecionadores com semente fixa. Conferir os sete níveis e os cinco fatores de saldo, incluindo dois Ícones. Conservar as alterações entre visitas. |
| 52 | As portas do circuito | MF-123 | Consultar o mesmo requisito de reputação na ficha, no contato e na visita. Mostrar o que falta e indicar uma opção acessível. Preservar a rua, os serviços já aceitos e a investigação pública. |
| 53 | Precisa-se de ajudante | MF-127 | Oferecer vagas de um a sete dias com endereço, prazo, turno, diária e bônus. Garantir uma opção gratuita na Paulista, impedir sobreposição e encerrar a vaga se o estabelecimento fechar. |
| 54 | Cartão de ponto | MF-154 | Unificar chegada, instrução, tentativa, correção, avaliação e comprovante por dia de contrato. Interromper o serviço e voltar à etapa em curso sem repetir uma diária. |
| 55 | O primeiro pagamento | MF-146 | Registrar presença e liquidar turnos uma única vez. Mostrar o ganho no extrato e acertar dias já prestados se houver encerramento antecipado. Validar quatro dias de R$ 45 com bônus de R$ 30. |
| 56 | Chiado no rádio | MF-181 | Ler o sinal, diagnosticar a falha, escolher a peça e testar o rádio. Conferir o som restaurado e repetir apenas a etapa errada. |
| 57 | A última entrega | MF-182 | Ordenar uma rota de entregas, distinguir os pacotes e colher o recibo do destinatário certo. Uma troca de endereço não pode consumir o pedido. |
| 58 | Virada no compasso | MF-183 | Escolher uma fita do acervo, reconhecer a pulsação e ajustar a entrada da próxima faixa. Oferecer a batida visual e permitir corrigir uma troca antecipada. |
| 59 | A foto da esquina | MF-184 | Ler a pauta, localizar o objeto e ajustar o enquadramento antes de entregar a foto. Evitar duplicatas e guardar a imagem autorizada. |
| 60 | Café de balcão | MF-185 | Memorizar a comanda, montar a bebida e entregar na mesa certa. Devolver a etapa incorreta para correção sem perder os acertos. |
| 61 | Chapa quente | MF-186 | Organizar a fila de pedidos, combinar preparo com prazo e liberar o lanche na janela de serviço. Treinar uma nova tentativa se passar do ponto. |
| 62 | O troco da feira | MF-187 | Pesar, separar a sacola e calcular o troco com valores inteiros. Conferir o caixa na entrega da encomenda. |
| 63 | O lote do sebo | MF-188 | Ler o carimbo, distinguir tiragens e arquivar a cópia no lote correto sem alterar os titulares do catálogo. |
| 64 | A roda empenada | MF-189 | Identificar a peça e ajustar a roda até o marcador de alinhamento entrar na faixa. Repetir a inspeção na bancada. |
| 65 | No ar em cinco | MF-190 | Sintonizar o retorno e controlar o nível do sinal. Encadear vinheta e bloco sem intervalo silencioso, com leitura visual da mesa. |
| 66 | Tinta na parede | MF-191 | Conferir a autorização, misturar as cores e aplicar um desenho por camadas. Manter a marca do mural no endereço depois de sair. |
| 67 | Passagem de som | MF-192 | Distribuir os instrumentos, ligar os canais na ordem e testar o palco. Corrigir a ligação errada antes de liberar o show. |
| 68 | Registro de duas cores | MF-193 | Alinhar matrizes, conferir a grafia no cartaz e separar o lote aprovado pela régua. Repetir o ajuste sem perder a composição. |
| 69 | O canteiro do bairro | MF-194 | Distribuir mudas conforme a incidência de luz, dosar a água e registrar o canteiro para uma visita posterior. |
| 70 | Lista na porta | MF-195 | Organizar a fila por horário, recusar ingresso repetido e manter a vaga válida. Fechar o turno com um único recibo. |
| 71 | O almoço e a condução | MF-147 | Escolher refeição, passagem ou caminhada sem saldo negativo. Conservar o retorno a pé até a Paulista e o acesso à primeira vaga quando faltar dinheiro. |
| 72 | Meu bolso, minha gente | MF-150 | Ligar Carteira, Contatos e Galeria ao extrato, às fichas e às lembranças de trabalho. Conferir o saldo e retomar o contato ou endereço de origem. |

#### Entrega de 17/12/2026 · Versões 0.50.0 a 0.72.0
Na rua, toque em Vida ou pressione 0. Em Meus espaços de partida, a primeira posição procura a gravação compatível no mesmo navegador, aparelho e modo de jogo. A segunda e a terceira guardam outras histórias. Confirme o saldo em Carteira e extrato antes e depois de trocar de partida.

#### Experimento de uma semana
Aceite um trabalho na Paulista. Erre uma escolha e retome a etapa. Termine o turno, confira o recibo e abra a partida novamente. O extrato deve registrar um único pagamento. Para verificar os valores, quatro diárias de R$ 45 com bônus de R$ 30 somam R$ 210.

Os 15 ofícios têm 45 variações. Cada turno combina três decisões próprias do serviço com um ajuste de tempo compartilhado. Os testes no modo 2D cobriram as 135 decisões com as respostas certas e com tentativas erradas, além da recuperação do registro anterior. Experimente a marcação visual com o som desligado.

#### Ponto de atenção
A edição 0.90.0 passou a pagar melhor pela experiência, com acréscimo de R$ 45 a cada quatro pontos de habilidade no mesmo ofício, até oito aumentos. Vale observar em que momento repetir o mesmo bico começa a cansar e quanto tempo sobra para o circuito.

---

Cards vinculados · 148, 125, 123, 127, 154, 146, 181, 182, 183, 184, 185, 186, 187, 188, 189, 190, 191, 192, 193, 194, 195, 147, 150

</details>

<details>
<summary><strong>Sprints 73 a 90 · O circuito e as chaves da cidade</strong></summary>

Produção · Em teste · 2026-12-17

#### Planejamento até a edição 100
O princípio de controle é conservar cada exemplar e cada entrada. Lojas, duelos, moradores, contratos e manchetes consultam os mesmos registros. O conjunto de 150 títulos aproveita as músicas e estudos já produzidos. A produção de faixas completas é uma frente separada.

Cada ciclo tem um objetivo jogável, uma versão e uma Review. A capacidade planejada é de até oito horas por ciclo. Os ajustes de estimativa preservam a indicação original nos comentários dos cards. A avaliação de quem joga fica em aberto.

| Sprint | Entrega | Card | Critério de saída |
| --- | --- | --- | --- |
| 73 | Todas as fitas na mesa | MF-080 | Associar cada um dos 150 títulos ao artista, gênero, bairro e trecho de áudio. Permitir montar seleções com títulos adquiridos do catálogo ampliado, mantendo as 26 músicas e suas capas. |
| 74 | O que está à venda | MF-124 | Marcar as comuns, as incomuns permitidas e quatro raras à venda. Exigir duelo pelas demais. Proteger a 001 e vedar permuta, compra de épica e venda por mensagem. |
| 75 | Balcão de compra e venda | MF-042 | Chegar ao balcão para negociar uma cópia por vez. Conferir saldo, titular, reputação e composição da seleção antes de confirmar. Recusar venda repetida. |
| 76 | Sete edições na banca | MF-130 | Editar onze seções diárias, um destaque por dia da semana e uma janela de sete edições. Preservar o acesso às vagas, endereços e manchetes ao retomar. |
| 77 | Quanto vale a fita | MF-141 | Calcular a cotação diária a partir de estoque, procura, popularidade, shows, duelos, vendas e serial. Exibir referência e preço final, respeitando o canal de cada raridade. |
| 78 | Valendo a entrada | MF-120 | Disputar partidas com o conjunto do rival. Conferir nível e saldo, reservar entradas iguais, pagar o vencedor e devolver em empate. Confirmar R$ 20 de cada lado e R$ 40 brutos. |
| 79 | Garimpo de sábado | MF-084 | Procurar exemplares em lojas, feiras, shows e encontros com colecionadores. Ligar a pista a um titular e à disputa presencial. Permitir ganhar as promocionais alternativas. |
| 80 | A história de cada cópia | MF-110 | Registrar serial, ocasião, data, antigo e novo titular. Consultar a cadeia de posse depois de comprar ou vencer, sem duplicar a fita ao carregar. |
| 81 | Enquanto a cidade dorme | MF-126 | Resolver duelos entre colecionadores em lotes limitados pelo relógio, pelo bairro e pelos saldos. Manter entradas, dinheiro e propriedade em equilíbrio e proteger o Arquivista. |
| 82 | Exclusivas das seis | MF-131 | Publicar toda transferência épica e lendária na primeira edição após a operação. Conferir a virada das 6h, o nome do titular e o número da cópia, inclusive para NPCs. |
| 83 | Dois Walkmans | MF-083 | Revisar os painéis de batalha, a mão, as seleções, os descartes e a leitura da defesa em telas menores. Dar acesso à inspeção sem perder o turno. |
| 84 | Última volta da bobina | MF-044 | Exibir o tempo restante nas seis posições, energia, PV e sinal textual no último turno. Conferir contadores antes e depois da resolução simultânea. |
| 85 | Um endereço por porta | MF-095 | Gerar fachadas e portas por lote nas sete regiões, com chave, uso e largura estáveis. Conferir os acessos e evitar entrada sobre obstáculo. |
| 86 | Do outro lado da porta | MF-096 | Explorar um interior por categoria com balcão, mobiliário, interação e saída acessíveis. Validar caminhos entre a porta e os objetos em uma amostra de mil endereços. |
| 87 | O que ficou na sala | MF-097 | Guardar diferenças por imóvel e geração do ocupante. Conferir que um objeto já recolhido permanece ausente após duas viagens e uma retomada. |
| 88 | A primeira chave | MF-139 | Ver o mesmo imóvel pelo anúncio e pela placa. Visitar e conferir o preço por bairro antes de assinar. Reservar a unidade e cobrar a primeira mensalidade juntos. |
| 89 | O vencimento | MF-140 | Cobrar após 28 dias, avisar com antecedência, aceitar regularização e aplicar sete dias de tolerância. Manter bens, agenda e o acesso à casa do pai ao retornar. |
| 90 | Três meses na cidade | MF-149 | Rodar cenários de 7, 30 e 90 dias. Publicar distribuição de saldos, duelos, mobilidade, vagas, moradia e concentração de dinheiro. Recontar os 21.430 seriais em cada cenário. |

#### Entrega de 17/12/2026 · Versões 0.73.0 a 0.90.0
O acervo permite usar os 150 títulos na seleção de batalha. Noventa podem passar pelo balcão. As demais cópias têm regras de disputa. Os rótulos e as amostras de áudio aproveitam as 26 capas e músicas de base. O histórico acompanha o número de série na compra, no duelo e na retomada.

Para testar, confira uma cópia no balcão antes de comprá-la e procure seu número no histórico depois. No duelo, toque na faixa superior ou pressione Tab para conferir as duas seleções. Observe as seis posições no último turno. A Sintoniza das 6h cobre as mudanças de titular das cópias épicas e lendárias.

#### Cidade simulada
Os 375 colecionadores resolvem os encontros entre si por uma regra simplificada. Os duelos do jogador usam as cartas e os poderes completos. Os totais abaixo são acumulados em uma simulação sem intervenção do jogador.

| Dias | Duelos | Transferências | Seriais distintos | Saldo conjunto |
| --- | --- | --- | --- | --- |
| 7 | 34 | 6 | 21.430 | R$ 264.290 |
| 30 | 128 | 21 | 21.430 | R$ 264.290 |
| 90 | 343 | 61 | 21.430 | R$ 264.290 |

O circuito manteve 7.500 exemplares nas seleções dos moradores. Seis notícias de transferências especiais apareceram na edição correspondente. Os arquivos cidade.csv e circuito.csv ficam na Review da edição 100.

#### Teste de bairro
As sete regiões têm 63 endereços, 18 imóveis para alugar e três pontos de interação em cada interior. O gerador foi testado separadamente em mil lotes e três mil posições. Visite o imóvel antes de alugar, volte depois da mudança e confira os avisos de vencimento. A cobrança vem após 28 dias e há mais sete para regularização. A casa do pai continua disponível.

---

Cards vinculados · 80, 124, 42, 130, 141, 120, 84, 110, 126, 131, 83, 44, 95, 96, 97, 139, 140, 149

</details>

<details>
<summary><strong>Sprints 91 a 100 · Do subsolo ao domingo em casa</strong></summary>

Produção · Em teste · 2026-12-17

#### Planejamento até a edição 100
A 001 continua com o Arquivista até a vitória válida. Há duas rotas de teste. Ganhar uma alternativa primeiro deve permitir seguir em busca da 001. A rota direta tem de levar ao mesmo reencontro. O jogo permanece aberto depois dos créditos.

Cada ciclo tem um objetivo jogável, uma versão e uma Review. A capacidade planejada é de até oito horas por ciclo. Os ajustes de estimativa preservam a indicação original nos comentários dos cards. A avaliação de quem joga fica em aberto.

| Sprint | Entrega | Card | Critério de saída |
| --- | --- | --- | --- |
| 91 | As quatro portas da memória | MF-099 | Fixar apartamento, gráfica, selo e subsolo no registro de endereços. Preservar suas pistas e destinos nas trocas de mês e mudanças de ocupante. |
| 92 | A senha do último sábado | MF-058 | Checar pistas, nível Mestre ou Ícone, 20 fitas, local, R$ 2.000 de cada lado e a janela do dia 27. Explicar cada pendência com um caminho de recuperação. |
| 93 | Quando a grade sobe | MF-062 | Encadear luz da vitrine, escada e estojo em três planos com legendas. Oferecer pausa e salto sem consumir a janela ou reservar dinheiro antes da confirmação. |
| 94 | O Arquivista | MF-039 | Duelo do capítulo 6 com a seleção do Ícone e reserva de R$ 2.000 por lado. Entregar pote e 001 somente na vitória. Devolver no empate, remarcar após derrota e impedir prêmio repetido. |
| 95 | Um pouco antes da guitarra | MF-063 | Ligar a prova com portão e contagem à cópia 001 e a versão de estúdio às outras quatro. Conferir a diferença no rádio da sala e na audição da coleção. |
| 96 | Domingo, lado B | MF-064 | Tocar uma das quatro alternativas no domingo, das 14h às 18h. Mostrar a mão do pai de costas marcando o ritmo, registrar a pista ausente e manter a busca depois dos créditos. |
| 97 | O braço do sofá | MF-061 | Animar o pai se virando e a aproximação dos dois ao rádio, com torcida baixando, legendas e quadros fixos em movimento reduzido. Proteger a primeira revelação do rosto. |
| 98 | Volta um pouquinho aí | MF-059 | Completar o capítulo 7 com a 001 do duelo confirmado, no rádio de casa durante a janela de domingo. Rebobinar com o pai. Fora do horário, tocar a música e sugerir a próxima visita. |
| 99 | Depois dos créditos | MF-065 | Gravar os dois desfechos separadamente, voltar à rua, preservar patrimônio, contatos e compromissos e rever lembranças sem repetir prêmios. |
| 100 | A fita que ficou | MF-052 | Validar do início aos créditos a rota direta e a alternativa seguida da verdadeira. Conferir retomada, coleção, perdas, registro único e cidade jogável depois do final. Entregar a edição 100 com orientação para os dois percursos. |

#### Entrega de 17/12/2026 · Versões 0.91.0 a 0.100.0
A edição 100 está em teste. Para continuar a campanha, entre na rua e abra o Arquivo 87 com Q. Para experimentar o capítulo 6 em outra partida, toque em Vida, abra Meus espaços de partida e selecione a posição 2 ou 3 vazia. Escolha Ensaio da galeria e confirme. Você começa no Butantã às 22h do dia 27, como Mestre, com as quatro pistas e R$ 6.000 do jogo.

#### Dois percursos para testar
- Caminho direto. Em Domingo, confira os requisitos da galeria e desça a escada. Confira a reserva da entrada, abra as pilhas e jogue o duelo. Depois da vitória, leve a primeira cópia ao rádio do pai.
- Lado B primeiro. Em Domingo, escolha Procurar uma alternativa antes do confronto na galeria. Vença a disputa pela promocional, volte à sala no domingo e ouça a gravação. Depois dos créditos, retome a busca pela primeira cópia.

No domingo, o pai está na sala das 14h às 18h. O rádio permite adiantar o relógio. As cenas usam quadros ilustrados, áudio instrumental e legendas. E pausa, F avança e D pula a cena. Repare no que acontece antes da guitarra, na reação do pai e no que fica salvo quando você volta à rua.

#### O que foi verificado
O Godot passou por 431 verificações sem janela. O teste das duas ordens percorreu a foto, as pistas, a galeria, a sala, os créditos e a retomada. Foram controlados o saldo, a reputação e os pontos de vida da rodada final para conferir desistência, empate, derrota, vitória e entrega única.

Em uma simulação separada, 30 percursos chegaram a Mestre após 1.095 duelos regulares no total. A mediana ficou em 33,5 duelos e 17 turnos pagos. Houve 23 vitórias na primeira tentativa contra o Arquivista, com o cálculo integral de combate e a localização e as pistas preparadas para o encontro. Esses números descrevem a estratégia automatizada.

As 51 edições da série foram verificadas no modo 2D. Os 100 pacotes de Windows passaram pela comparação de tamanho, SHA-256 e integridade dos arquivos internos. Faltam testes em PC Windows com placa gráfica e controle físicos. A avaliação do jogador continua aberta.

---

Cards vinculados · 99, 58, 62, 39, 63, 64, 61, 59, 65, 52

</details>

<details>
<summary><strong>Sprints 101 a 130 · A rua e o caderno</strong></summary>

Produção · Em teste · 2026-12-17

#### Plano de produção
As sete regiões conservam as 63 referências de bairro. O primeiro recorte de Paulista testa o movimento, o gesto de apontar no chão e a leitura de perto. A folha da cidade usa arte original com telhados vistos de cima, ipês e comércio paulistano.

A versão 0.100.0 é o ponto de partida. Cada entrega tem uma condição de teste e uma versão. As estimativas são de esforço planejado, com até oito horas por ciclo. O aceite do jogador fica em aberto.

| Sprint | Entrega | Card | Verificação |
| --- | --- | --- | --- |
| 101 | A esquina de casa | MF-277 | Sair do trecho da Paulista para uma rua vista de cima e voltar ao ponto de partida. Preservar o caminho da campanha. |
| 102 | Passos pela avenida | MF-001 | Atravessar quarteirões conectados a pé. A câmera acompanha o personagem e os pés respeitam as fachadas. |
| 103 | Por onde eu passei | MF-278 | Guardar o quarteirão e as coordenadas de cada partida. Aceitar partidas anteriores sem dados de caminhada. |
| 104 | Uma mão no celular | MF-279 | Tocar na calçada para andar, corrigir o destino com outro toque e interromper com as setas. |
| 105 | A pé ou correndo | MF-280 | Alternar caminhada e corrida sem acelerar a passagem do relógio nem atravessar paredes. |
| 106 | Perto da janela | MF-281 | Alternar a distância da câmera e manter o chão no mesmo ponto sob os pés. |
| 107 | Do portão à estação | MF-017 | Ligar a casa da Paulista à entrada da Linha 4 com referências reconhecíveis na rua. |
| 108 | A cidade cabe na memória | MF-282 | Gerar os quarteirões próximos sob demanda e limitar o conjunto mantido em memória ao cruzar setores. |
| 109 | No meio das árvores | MF-283 | Passar atrás de copas com uma indicação de presença e manter as sombras junto à base. |
| 110 | Fim de tarde | MF-284 | Usar o relógio da partida para alternar a luz do dia, o dourado do entardecer e a noite. |
| 111 | Lojas com a luz acesa | MF-285 | Acender janelas e postes ao anoitecer para ajudar a ler as fachadas. |
| 112 | Canteiros de bairro | MF-286 | Distribuir canteiros, arbustos e flores por tipo de rua e conservar o desenho na revisita. |
| 113 | Sombra no passeio | MF-287 | Variar a espécie das árvores e o ritmo das copas entre avenidas, jardins e ruas locais. |
| 114 | Fio de bandeirinhas | MF-288 | Dar às ruas de festa uma sequência de cores própria sobre o passeio. |
| 115 | Uma folha de cada vez | MF-289 | Animar partículas de estação e desligar o movimento decorativo com a preferência do celular. |
| 116 | O ponto de encontro | MF-290 | Encontrar um banco nas praças e sentar para adiantar uma hora no calendário. |
| 117 | Gente na calçada | MF-021 | Variar deslocamento, trabalho e descanso com o relógio e impedir filas em lojas fechadas. |
| 118 | Passe para o outro lado | MF-020 | Colocar carros em trechos ativos. Formar filas na luz vermelha e sinalizar a vez do pedestre. |
| 119 | Linhas de ônibus | MF-291 | Variar o transporte nas avenidas com ônibus e paradas identificáveis. |
| 120 | O caminho da padaria | MF-292 | Permitir uma pausa nas padarias para conhecer a especialidade e o horário da casa. |
| 121 | Caderno da cidade | MF-293 | Abrir no mapa uma visão desenhada dos bairros e selecionar um deles por toque ou teclado. |
| 122 | Cada bairro no papel | MF-294 | Aproximar a folha da região para ver a trama de ruas e selecionar um quarteirão. |
| 123 | O quarteirão por dentro | MF-295 | Ampliar a consulta até as portas e os pontos de encontro. Mostrar o mesmo desenho nas duas escalas. |
| 124 | O fio do caminho | MF-296 | Marcar um destino, acompanhar distância e direção na rua e retirar a marca quando quiser. |
| 125 | Traçar a caminhada | MF-297 | Calcular uma rota contínua pela calçada até a fachada, contornando edifícios e limites. |
| 126 | Passo a passo | MF-298 | Percorrer o trajeto marcado automaticamente. Interromper com movimento manual ou toque. |
| 127 | Os meus lugares | MF-299 | Salvar favoritos e reencontrar cada um no mapa com a mesma identificação depois de carregar. |
| 128 | Um desenho para cada parada | MF-129 | Filtrar símbolos por uso, alternar destinos do mesmo lote e limpar uma rota sem apagar o endereço. |
| 129 | Onde eu já estive | MF-300 | Marcar setores visitados e exibir o progresso por região durante a exploração. |
| 130 | Onde fica o norte | MF-301 | Adicionar uma bússola de bairro na rua com posição e acesso direto à folha regional. |

#### Entrega da série 0.101.0 a 0.130.0

Na edição 200, toque no piso para escolher um ponto livre ou na fachada para chegar à porta e interagir. Com as setas ou WASD, a primeira direção manual interrompe o percurso. Shift alterna entre caminhada e corrida. O botão de ampliação e a tecla O mudam a câmera entre 1×, 2× e 3×. Em História, a ação volta ao trecho da campanha. Cidade retoma o bairro.

O mapa abre pelo celular ou pelo atalho T. Na folha geral, toque numa região. A folha seguinte aproxima o bairro em doze linhas de doze quarteirões, com miniaturas das próprias fachadas e dos jardins. Toque numa quadra para escolher uma parada numerada. Marcar no mapa informa o destino e a distância. Seguir a pé inicia a rota. As entradas favoritas ficam salvas na partida.

O teste de interface percorreu a abertura das 100 edições novas em modo 2D. Na versão 200, a conferência visual incluiu a entrega do Butantã, a Paulista, a folha de quarteirões e o detalhe do MASP. O toque no piso ganhou um teste nativo específico para confirmar que a caminhada termina sem abrir a porta mais próxima.

---

Cards vinculados · 277, 1, 278, 279, 280, 281, 17, 282, 283, 284, 285, 286, 287, 288, 289, 290, 21, 20, 291, 292, 293, 294, 295, 296, 297, 298, 299, 129, 300, 301

</details>

<details>
<summary><strong>Sprints 131 a 165 · Sete bairros, sete cartões</strong></summary>

Produção · Em teste · 2026-12-17

#### Plano de produção
Cada região traz um marco, uma parada de comércio, uma gravação, um pedido curto de morador e um bicho. O propósito é reconhecer o bairro pelo som e pelos pequenos hábitos de quem vive nele.

A versão 0.100.0 é o ponto de partida. Cada entrega tem uma condição de teste e uma versão. As estimativas são de esforço planejado, com até oito horas por ciclo. O aceite do jogador fica em aberto.

| Sprint | Entrega | Card | Verificação |
| --- | --- | --- | --- |
| 131 | Pátio da faculdade | MF-302 | Abrir o circuito de Higienópolis com 144 quarteirões e seu marco central. Ligar a rota à estação e aos bairros vizinhos disponíveis. |
| 132 | Sebo de apostilas | MF-303 | Destacar uma segunda parada em Higienópolis com fachada, nome e interação local em Sebo de apostilas. |
| 133 | O sino do pátio | MF-304 | Gravar um som em Higienópolis e ouvi-lo novamente pelo caderno de campo. Evitar duplicação. |
| 134 | A dedicatória | MF-305 | Iniciar o pedido de Higienópolis, seguir a pista até outra porta e voltar para guardar um selo. |
| 135 | O gato da biblioteca | MF-306 | Encontrar o animal de Higienópolis, aproximar-se e guardar a lembrança no caderno. |
| 136 | Vão do MASP | MF-307 | Abrir o circuito de Paulista com 144 quarteirões e seu marco central. Ligar a rota à estação e aos bairros vizinhos disponíveis. |
| 137 | Banca da Cida | MF-308 | Destacar uma segunda parada em Paulista com fachada, nome e interação local em Banca da Cida. |
| 138 | O freio do ônibus | MF-309 | Gravar um som em Paulista e ouvi-lo novamente pelo caderno de campo. Evitar duplicação. |
| 139 | A fita do vão | MF-310 | Iniciar o pedido de Paulista, seguir a pista até outra porta e voltar para guardar um selo. |
| 140 | O vira-lata da banca | MF-311 | Encontrar o animal de Paulista, aproximar-se e guardar a lembrança no caderno. |
| 141 | Rua das vitrines | MF-312 | Abrir o circuito de Oscar Freire com 144 quarteirões e seu marco central. Ligar a rota à estação e aos bairros vizinhos disponíveis. |
| 142 | Ateliê de escuta | MF-313 | Destacar uma segunda parada em Oscar Freire com fachada, nome e interação local em Ateliê de escuta. |
| 143 | A tesoura | MF-314 | Gravar um som em Oscar Freire e ouvi-lo novamente pelo caderno de campo. Evitar duplicação. |
| 144 | O tecido da capa | MF-315 | Iniciar o pedido de Oscar Freire, seguir a pista até outra porta e voltar para guardar um selo. |
| 145 | O gato da vitrine | MF-316 | Encontrar o animal de Oscar Freire, aproximar-se e guardar a lembrança no caderno. |
| 146 | Escadaria do som | MF-317 | Abrir o circuito de Fradique com 144 quarteirões e seu marco central. Ligar a rota à estação e aos bairros vizinhos disponíveis. |
| 147 | Café do mural | MF-318 | Destacar uma segunda parada em Fradique com fachada, nome e interação local em Café do mural. |
| 148 | O pandeiro na janela | MF-319 | Gravar um som em Fradique e ouvi-lo novamente pelo caderno de campo. Evitar duplicação. |
| 149 | Um cartaz em duas cores | MF-320 | Iniciar o pedido de Fradique, seguir a pista até outra porta e voltar para guardar um selo. |
| 150 | O cachorro do café | MF-321 | Encontrar o animal de Fradique, aproximar-se e guardar a lembrança no caderno. |
| 151 | Torres de vidro | MF-322 | Abrir o circuito de Faria Lima com 144 quarteirões e seu marco central. Ligar a rota à estação e aos bairros vizinhos disponíveis. |
| 152 | Bicicletário | MF-323 | Destacar uma segunda parada em Faria Lima com fachada, nome e interação local em Bicicletário. |
| 153 | A campainha da bike | MF-324 | Gravar um som em Faria Lima e ouvi-lo novamente pelo caderno de campo. Evitar duplicação. |
| 154 | O crachá devolvido | MF-325 | Iniciar o pedido de Faria Lima, seguir a pista até outra porta e voltar para guardar um selo. |
| 155 | O cão da ciclovia | MF-326 | Encontrar o animal de Faria Lima, aproximar-se e guardar a lembrança no caderno. |
| 156 | Mercado de Pinheiros | MF-327 | Abrir o circuito de Pinheiros com 144 quarteirões e seu marco central. Ligar a rota à estação e aos bairros vizinhos disponíveis. |
| 157 | Feira de discos | MF-328 | Destacar uma segunda parada em Pinheiros com fachada, nome e interação local em Feira de discos. |
| 158 | O pregão | MF-329 | Gravar um som em Pinheiros e ouvi-lo novamente pelo caderno de campo. Evitar duplicação. |
| 159 | A caixa da feira | MF-330 | Iniciar o pedido de Pinheiros, seguir a pista até outra porta e voltar para guardar um selo. |
| 160 | O gato do mercado | MF-331 | Encontrar o animal de Pinheiros, aproximar-se e guardar a lembrança no caderno. |
| 161 | Jardim universitário | MF-332 | Abrir o circuito de Butantã com 144 quarteirões e seu marco central. Ligar a rota à estação e aos bairros vizinhos disponíveis. |
| 162 | Oficina de quintal | MF-333 | Destacar uma segunda parada em Butantã com fachada, nome e interação local em Oficina de quintal. |
| 163 | A água da praça | MF-334 | Gravar um som em Butantã e ouvi-lo novamente pelo caderno de campo. Evitar duplicação. |
| 164 | O parafuso da antena | MF-335 | Iniciar o pedido de Butantã, seguir a pista até outra porta e voltar para guardar um selo. |
| 165 | A capivara do jardim | MF-336 | Encontrar o animal de Butantã, aproximar-se e guardar a lembrança no caderno. |

#### Entrega da série 0.131.0 a 0.165.0

Cada bairro tem um marco na quadra 79, uma segunda parada na 80, um som na 67, um bicho na 91 e a resposta de um pedido na 92. Os três selos de um cartão correspondem ao pedido entregue, à gravação e ao encontro com o animal.

| Bairro | Primeira parada | Som | Encontro |
| --- | --- | --- | --- |
| Higienópolis | Pátio da faculdade | Sino do pátio | Gato da biblioteca |
| Paulista | Vão do MASP | Freio do ônibus | Vira-lata da banca |
| Oscar Freire | Rua das vitrines | Tesoura | Gato da vitrine |
| Fradique | Escadaria do som | Pandeiro na janela | Cachorro do café |
| Faria Lima | Torres de vidro | Campainha da bicicleta | Cão da ciclovia |
| Pinheiros | Mercado de Pinheiros | Pregão | Gato do mercado |
| Butantã | Jardim universitário | Água da praça | Capivara do jardim |

Os sete pedidos foram percorridos com ida, coleta e retorno. O teste repetiu as visitas à gravação e ao bicho para conferir que nenhum selo seria contado em dobro. Em Cartões, o verso de cada cartão conta uma lembrança do pai.

---

Cards vinculados · 302, 303, 304, 305, 306, 307, 308, 309, 310, 311, 312, 313, 314, 315, 316, 317, 318, 319, 320, 321, 322, 323, 324, 325, 326, 327, 328, 329, 330, 331, 332, 333, 334, 335, 336

</details>

<details>
<summary><strong>Sprints 166 a 185 · Da ponte à porta de casa</strong></summary>

Produção · Em teste · 2026-12-17

#### Plano de produção
Os três pontos de travessia ligam o Butantã a Pinheiros. A posição dos rivais segue seu bairro de origem e cada porta conserva sua chave. O relógio controla as visitas, a chuva e a iluminação.

A versão 0.100.0 é o ponto de partida. Cada entrega tem uma condição de teste e uma versão. As estimativas são de esforço planejado, com até oito horas por ciclo. O aceite do jogador fica em aberto.

| Sprint | Entrega | Card | Verificação |
| --- | --- | --- | --- |
| 166 | A margem do rio | MF-337 | Desenhar as margens entre Pinheiros e Butantã e restringir a travessia aos trechos de ponte. |
| 167 | A ponte do meio | MF-338 | Abrir outra passagem no centro do rio e recalcular as rotas pela travessia mais curta. |
| 168 | Pedalar junto ao rio | MF-339 | Abrir uma passagem ao sul e uma ciclovia, com caminho de volta a pé. |
| 169 | A bicicleta emprestada | MF-340 | Alternar a bicicleta e a caminhada na rua com velocidade e desenho próprios. |
| 170 | O atalho do morador | MF-040 | Abrir passagens ao visitar travessas. Guardar a descoberta e levar em conta o acesso ao seguir uma marca. |
| 171 | A chave de cada setor | MF-341 | Vincular as 63 portas conhecidas aos setores da cidade e abrir o registro correto de Bairro. |
| 172 | Horários na porta | MF-098 | Distinguir funcionamento público e privado, explicar o acesso e manter uma saída livre. |
| 173 | O salão da esquina | MF-342 | Entrar nos pequenos comércios da expansão e sair na mesma calçada. Dar identidade ao cômodo. |
| 174 | As pessoas de dentro | MF-100 | Escalar atendentes por turno e frequentadores por tipo de estabelecimento, com identidade ligada ao local. |
| 175 | Quem mora por aqui | MF-022 | Distribuir os 375 colecionadores por região e manter cada encontro separado dos pedestres decorativos. |
| 176 | Duelo na esquina | MF-343 | Desafiar um colecionador encontrado na caminhada pelo sistema de duelos e conferir o valor antes de jogar. |
| 177 | De volta ao centro | MF-344 | Ligar cada bairro aos seus pontos de história e à estação, mantendo a exploração ao voltar. |
| 178 | Passeio depois da garoa | MF-345 | Aplicar chuva e reflexos no chão conforme o dia e o horário. Oferecer uma indicação textual. |
| 179 | Debaixo do guarda-chuva | MF-346 | Trocar o desenho dos caminhantes e do protagonista durante a chuva. |
| 180 | As cores do ano | MF-347 | Variar vegetação e partículas entre os quatro períodos do calendário do jogo. |
| 181 | Vozes nas janelas | MF-048 | Ouvir a paisagem sonora de cada região com mudanças de período e transição gradual. |
| 182 | Passo na madeira | MF-348 | Diferenciar os passos na ponte, no jardim e na calçada, incluindo a pausa. |
| 183 | Volume da rua | MF-349 | Controlar o som ambiente da cidade à parte e guardar a escolha na partida. |
| 184 | Os sete cartões | MF-350 | Comparar as gravações, os bichos e os pedidos em uma página por região. |
| 185 | O recado no verso | MF-351 | Ler uma pequena lembrança de família quando o cartão do bairro estiver completo. |

#### Entrega da série 0.166.0 a 0.185.0

As três pontes ligam Pinheiros e Butantã pelas linhas 3, 7 e 11 da folha regional. Quem inicia um percurso a pé pode trocar para a bicicleta sem perder o destino. A travessa de uma praça pode ser aberta pelo ponto à esquerda. Depois disso, o cálculo do caminho considera a nova passagem.

A distribuição conserva os 63 imóveis da temporada e os 375 colecionadores. Uma residência pode recusar a entrada. O comércio comum usa balcões curtos, com desenhos compartilhados por categoria e atendimento conforme o horário. O apartamento e o Giro 33 levam às cenas da campanha.

A música muda ao cruzar a divisa. Há sete temas, sete gravações de campo e três sons de passo para diferenciar calçada, praça e ponte. O menu de pausa permite ajustar o volume da rua. A hora, a estação do ano, a garoa e a preferência de movimento reduzido alteram o desenho do passeio.

Os testes cobriram os 42 pares ordenados entre estações, as três passagens pelo rio e a barreira de água fora delas. A chegada pelo metrô descontou uma passagem e devolveu o personagem à rua do bairro escolhido.

Na versão 200, o teste em modo 2D colocou o personagem sobre cada um dos 3.152 pontos e acionou a interação ao meio-dia e às 23h. Nos 6.304 acionamentos, o comércio comum apresentou 1.385 balcões abertos ao meio-dia e 305 às 23h. As 627 portas de residências particulares mantiveram a restrição nos dois horários. O mesmo teste conferiu as referências dos 63 imóveis, dos 375 colecionadores e das 120 travessas. A contagem mede pontos de atendimento que compartilham cenas.

---

Cards vinculados · 337, 338, 339, 340, 40, 341, 98, 342, 100, 22, 343, 344, 345, 346, 347, 48, 348, 349, 350, 351

</details>

<details>
<summary><strong>Sprints 186 a 200 · Uma fita para a cidade</strong></summary>

Produção · Em teste · 2026-12-17

#### Plano de produção
As gravações e os pedidos formam um roteiro para casa. A verificação final inclui migração, rotas, custo de simulação e uma edição para jogar no navegador e no Windows.

A versão 0.100.0 é o ponto de partida. Cada entrega tem uma condição de teste e uma versão. As estimativas são de esforço planejado, com até oito horas por ciclo. O aceite do jogador fica em aberto.

| Sprint | Entrega | Card | Verificação |
| --- | --- | --- | --- |
| 186 | A trilha do pai | MF-352 | Seguir as sete referências do caderno em ordem e marcar a próxima parada disponível. |
| 187 | Rádio de bolso | MF-353 | Reproduzir em sequência as gravações de campo já feitas e interromper a seleção. |
| 188 | A banca no mapa | MF-354 | Acessar a Sintoniza e a pista da Bia a partir da banca da Paulista. |
| 189 | Chegar em casa | MF-355 | Ligar a fachada do apartamento à sala do pai e permitir a volta ao bairro. |
| 190 | Volta ao Giro 33 | MF-356 | Entrar no sebo da campanha a partir da rua nova e conferir o atendimento de acordo com o relógio. |
| 191 | Um endereço por linha | MF-357 | Oferecer uma lista de destinos importantes por região e permitir percorrê-la sem precisar distinguir as cores. |
| 192 | Fachada com nome | MF-358 | Alternar as placas sobre os lugares próximos para reconhecer entradas à distância. |
| 193 | Ao sair do vagão | MF-359 | Retomar a caminhada no entorno da estação de desembarque e preservar o destino marcado. |
| 194 | O caminho da volta | MF-360 | Acrescentar ao mapa uma ação de retorno à estação local e uma rota para casa. |
| 195 | De uma partida para outra | MF-361 | Validar e recuperar endereços e rotas das três partidas, inclusive ao carregar os dados da 100. |
| 196 | Os limites da linha | MF-073 | Distinguir os terminais da área em uso e documentar as conexões reservadas sem abrir atividades fora das sete estações. |
| 197 | Mais um bairro | MF-023 | Documentar a escala de uma expansão e testar a estabilidade das chaves existentes ao simular outra região. |
| 198 | A volta de mil esquinas | MF-362 | Auditar os 1.008 quarteirões, portas, limites, rotas e o retorno até uma estação. Gerar relatório por região. |
| 199 | Quanto pesa a avenida | MF-050 | Medir o tempo de simulação por quadro e a memória na rua densa com o relógio ativo. Registrar os limites da medição. |
| 200 | Uma fita para a cidade | MF-363 | Concluir o passeio dos sete cartões, gravar a lembrança final e manter a cidade aberta. Publicar a edição 200 com um passeio sugerido. |

#### Entrega da série 0.186.0 a 0.200.0

Na Paulista, procure o vão do MASP, na quadra 79. Use E para ouvir o pedido e confirme a busca. Depois de devolver a fita, abra Cartões e toque em Próxima pista do pai. A rota indica a próxima parada. Use E ao chegar. Os sete cartões completos permitem gravar a lembrança final e continuar explorando. O teste do Godot confirmou a retomada após a gravação.

O teste de migração criou três partidas de teste na 0.100.0 e as retomou na 0.200.0. Cada uma conservou o seu relógio. Depois de gravar posições, destinos, favoritos e níveis de aproximação diferentes, a reabertura respeitou os três registros e permitiu recalcular cada trajeto sem modificar os arquivos originais.

#### Escala e custo de ampliação

A cidade tem sete bairros, 63 setores, 1.008 quarteirões e 3.152 pontos de interação. Os 2.523 pontos principais incluem comércio, moradias, praças e estações. Os demais incluem moradores, bancos, travessas, bichos e sons. Os edifícios e jardins recombinam peças por bairro. Há 120 praças.

Na simulação de expansão, a oitava região acrescentou 144 quadras e nove lotes de referência, preservando os identificadores, posições, tipos e acessos das 1.008 existentes. Testamos um caminho de volta de cada quadra nova. A expansão jogável ainda exigiria arte, estação, horários, encontros, som, história, migração da partida e revisão das listas com sete entradas. O teste não abriu uma oitava estação ao jogador.

#### Conferência da edição 200

O cálculo das rotas foi verificado entre cada quarteirão e sua estação, entre todos os pares de estações e em 500 trajetos com pontos livres de partida e chegada. No Godot 4.8, 12 conjuntos somaram 520 verificações. Os pacotes de dados das 100 novas versões foram exportados para Web e Windows, comparados entre si e iniciados no Godot sem janela. Os 200 arquivos de Windows passaram por conferência de tamanho, SHA-256 e CRC. O botão da edição 200 foi testado no navegador até a confirmação do ZIP.

Uma segunda rodada carregou no Godot os pacotes reconstituídos das 100 novas edições. Cada verificação respeitou o que estava habilitado na versão, incluindo entrada, movimento, câmera do mapa, bicicleta e cartões. Na 200, a simulação de botões do controle incluiu seleção de região e quadra, pausa, pedido, telefone e interrupção de uma rota pelo movimento direto.

Em uma execução de 1.800 atualizações com bicicleta, relógio ativo e troca de região a cada 150 passos, a mediana do tempo de simulação ficou em 13 microssegundos. Em 95% das atualizações, o custo ficou em até 33 microssegundos. O maior tempo foi de 8,16 milissegundos. A memória estática do processo foi de 106,44 a 106,58 MB. O limite de registros de quadra em memória foi 35.

O ensaio exclui o tempo de desenho. A fluidez em placa gráfica, o controle físico e o executável em um PC Windows ainda precisam de teste nesses equipamentos. Os testes no navegador usaram o modo 2D. O aceite do jogador permanece em aberto.

---

Cards vinculados · 352, 353, 354, 355, 356, 357, 358, 359, 360, 361, 73, 23, 362, 50, 363

</details>

### Domingo à Tarde

<details>
<summary><strong>01 · Domingo à tarde</strong></summary>

Domingo à Tarde · Definido · 2026-12-17

O chaveiro tem duas chaves. Uma é do apartamento, a outra abre a velha estante do rádio. Na cozinha, o pai deixou um prato coberto e um bilhete com a letra apertada de quem já estava atrasado. É assim que os dois se encontram durante a semana.

No domingo, a TV toma conta da sala. O pai, de costas, acompanha o Palmeiras. O filho procura uma fita e encontra uma fotografia presa na dobradiça. Quatro músicos posam diante de uma parede de azulejos. Uma dobra cobre o rosto do guitarrista. No verso, a mesma letra do bilhete.

#### Objetivos e progresso
Crie o filho adulto, teste o Walkman e visite a sala. Examine a gaveta do rádio, vire a foto e guarde-a na Galeria. No Papo, fixe sua primeira anotação no grupo privado Pendências.

#### Rotas, tempo e recuperação
A foto fica disponível mesmo se a primeira tarde passar. A câmera conserva o pai de costas. A caligrafia e a data liberam a busca no arquivo da Sintoniza.

#### Consequência
Fotografia com a marca de uma gráfica e pin de pista na Paulista.

#### Domingo à tarde na versão 0.7.0
Abra o celular e escolha Galeria ou pressione V. A chave pequena abre a estante do rádio. O atalho de domingo leva o filho até a sala às 14h, com o pai de costas vendo o Palmeiras. Para preservar o prazo dos bicos, escolha ir no dia atual. A foto continua na gaveta durante a semana.

Toque na foto para virar. Compare o P de Paulista com a assinatura do bilhete. Guardar na Galeria fixa a pista em Papo, no grupo Pendências. Pular a cena entrega o mesmo registro. Abrir a gaveta outra vez consulta a foto que já está na Galeria.

A fita dourada aponta para a banca da Cida. O carimbo provisório diz Gráfica Paulista e a data é 1987. A consulta ao arquivo e a identificação do músico pertencem ao capítulo 2.

---

Cards vinculados · 28, 53, 60

</details>

<details>
<summary><strong>02 · Antes de você nascer</strong></summary>

Domingo à Tarde · Definido · 2026-12-16

No balcão de uma gráfica, a balconista pega a foto pelas bordas. “Essa parede ainda existe. A gente imprimia os ingressos bem ali.” Ela encontra uma prova de impressão em que o endereço estava errado. O show quase aconteceu sem plateia.

O filho reconhece o nome completo do pai nos créditos de guitarra. Durante anos, a única coisa que vira o pai tocar com os dedos era o ritmo da torcida no braço do sofá.

#### Objetivos e progresso
Compare o carimbo da foto com duas edições antigas do arquivo cultural, localize a gráfica pela fachada e sobreponha o canhoto ao cartaz. Envie o resultado ao contato da gráfica.

#### Rotas, tempo e recuperação
Um conhecido pode indicar o endereço. Sem contato, a edição digital oferece a mesma pista. O nome de trabalho da banda de heavy metal é Ferro de Domingo. A primeira fotografia continua sem revelar o rosto.

#### Consequência
Cartaz de 1987, crédito de guitarra e dois contatos do underground.

---

Cards vinculados · 54

</details>

<details>
<summary><strong>03 · Ecos do underground</strong></summary>

Domingo à Tarde · Definido · 2026-12-16

Um baixista aposentado só lembra que o estúdio ficava sobre uma oficina. A antiga técnica de som lembra do barulho da porta de aço entrando no começo de cada tomada. Os depoimentos se completam durante a viagem de metrô.

Na ficha da gravação há uma observação curta. “Guardar a primeira. Ele pediu.” Ninguém sabe ainda a quem se refere o pronome.

#### Objetivos e progresso
Procure a técnica em Pinheiros e o baixista pelo Papo em Fradique Coutinho, em qualquer ordem. Reúna dois relatos, reconheça o portão na foto e alinhe a marcação no livro de sessões.

#### Rotas, tempo e recuperação
Quem preferir explorar sozinho pode consultar o livro na associação e os relatos autorizados. A antiga oficina tem um ponto narrativo estável mesmo quando o comércio muda.

#### Consequência
Nome provisório do primeiro disco, Antes do Último Trem, e data da sessão de estreia.

---

Cards vinculados · 55

</details>

<details>
<summary><strong>04 · Cinco exemplares</strong></summary>

Domingo à Tarde · Definido · 2026-12-16

A dona do selo lembra da gravação de uma faixa do primeiro disco. A banda conseguiu pagar cinco cassetes promocionais antes de o dinheiro acabar. O pai levou a primeira para casa. Anos depois ela reapareceu no circuito de colecionadores.

A dona do selo põe a cópia do recibo à luz. Ao lado de 001 há o desenho de um pequeno coração torto, feito com duas voltas de caneta.

#### Objetivos e progresso
Consulte a tiragem no Acervo. Confira o recibo no selo e identifique a dedicatória e o trecho de ensaio que distinguem a 001/005. Registre em Pendências os últimos titulares conhecidos.

#### Rotas, tempo e recuperação
Todos os exemplares correspondem a um único título Legendary com uma faixa. O ensaio integra a introdução da cópia pessoal. As cópias 002 a 005 circulam somente por batalhas. Uma aquisição anterior é reconhecida retroativamente.

#### Consequência
Cinco registros únicos, pista da galeria e acesso à rota do final alternativo.

---

Cards vinculados · 56, 63

</details>

<details>
<summary><strong>05 · A cidade tem memória</strong></summary>

Domingo à Tarde · Definido · 2026-12-16

O filho acompanha as notícias de cada mudança de dono. Entre duas colunas da Sintoniza, um anúncio de conserto de relógios usa o mesmo coração desenhado no recibo. O anunciante conhece alguém que abre uma sala só quando a galeria fecha.

A resposta chega tarde. “Último sábado. Quando a última vitrine apagar, desce um lance. Leva vinte fitas.”

#### Objetivos e progresso
Cruze o selo do recibo com o anúncio arquivado, confirme o endereço com a relojoaria do Butantã e localize a escada da Galeria Sete Portas. Marque o próximo último sábado do mês na Agenda.

#### Rotas, tempo e recuperação
A galeria e a relojoaria são referências ficcionais fixas. Reputação e saldo insuficientes mostram quanto falta. Contatos e side quests podem abreviar a busca, sem substituir o confronto. Um evento passado oferece a próxima data.

#### Consequência
Pin de acesso restrito com lembrete, R$ 2.000 de entrada e nível Mestre ou Ícone indicados.

---

Cards vinculados · 57

</details>

<details>
<summary><strong>06 · A última fita</strong></summary>

Domingo à Tarde · Definido · 2026-12-16

O subsolo tem mais caixas do que espaço para andar. Entre elas, o Arquivista guarda uma fita com a caligrafia do bilhete. “Ele sempre voltava a gravação no mesmo pedaço. Você vai entender.”

O colecionador coloca o Walkman sobre a mesa. Pela primeira vez na busca inteira, os números de série estão ao alcance da mão.

#### Objetivos e progresso
Compareça ao subsolo da Galeria Sete Portas no Butantã no último sábado do mês, dia 27, entre 22h e 23h30. Apresente as pistas, reputação de Mestre ou Ícone e roster de 20. Cada lado reserva R$ 2.000. Vença o Ícone Arquivista e receba a 001/005.

#### Rotas, tempo e recuperação
O calendário começa na segunda. O horário limita o início do desafio. O duelo pode terminar depois. O Arquivista permanece Ícone e reserva sua entrada e a fita para a campanha. Empate devolve as entradas. Derrota ou ausência preserva pistas e agenda nova tentativa no mês seguinte.

#### Consequência
Pote, exemplar pessoal e manchete obrigatória. Um registro único impede duplicar o prêmio ao recarregar.

---

Cards vinculados · 39, 58, 62

</details>

<details>
<summary><strong>07 · Aperta o play</strong></summary>

Domingo à Tarde · Definido · 2026-12-16

O filho volta ao apartamento. O mesmo prato na cozinha, a mesma televisão na sala. No rádio, o botão de tocar precisa de um empurrão a mais. O ruído do portão de aço vem primeiro. Depois, a guitarra.

O volume da torcida diminui. O pai reconhece a tomada, demora um instante e se vira. Pela primeira vez vemos seu rosto. “Onde você arrumou isso?” O filho responde. “Deu um trampo, viu, pai...” O pai sorri. “Faz mais de trinta anos que eu não escuto essa música. Volta um pouquinho aí. Quero te mostrar uma coisa.”

#### Objetivos e progresso
Em qualquer domingo das 14h até antes das 18h, volte à sala do pai e escolha uma Legendary no rádio. A 001 obtida no duelo obrigatório abre a cena verdadeira. Uma das outras quatro abre o final alternativo, inclusive antes de vencer o Arquivista.

#### Rotas, tempo e recuperação
No final alternativo, o pai acompanha o compasso com os dedos, de costas. Falta a introdução. O filho anota a diferença e a busca continua após créditos breves. No verdadeiro, os dois rebobinam juntos. A câmera recua até a janela. Pai e filho conversam enquanto a música continua.

#### Consequência
Créditos e retorno à cidade com relações, moradia, fitas e atividades intactas. O final alternativo nunca bloqueia o verdadeiro. Fora da janela, a audição é normal e o celular sugere o próximo domingo.

---

Cards vinculados · 59, 61, 64, 65

</details>

<details>
<summary><strong>Cenas animadas e gatilhos</strong></summary>

Domingo à Tarde · Definido · 2026-12-16

Usar poucas cenas curtas, com legendas, pausa, pular e opção de movimento reduzido. Aplicar a mudança de estado tanto ao terminar quanto ao pular. Cada sequência salva um único marco de conclusão.
 
#### Fotografia
Na primeira abertura do móvel, cortar para o papel, foco na dobra e na caligrafia. Mostrar a inscrição da gráfica. O rosto do pai permanece fora do enquadramento. Entregar o arquivo e o pin ao sair.
 
#### A galeria fecha
Ao chegar com as pistas na janela certa, apagar a luz da vitrine, mostrar a escada e o brilho do estojo. Preservar o minuto de entrada. Só reservar o dinheiro na confirmação do duelo.
 
#### Os dois domingos
No alternativo, plano de costas, dedos no sofá e guitarra sem contagem. No verdadeiro, clique, portão, guitarra, torcida mais baixa, pausa e primeira virada do rosto do pai. Intercalar a frase sobre rebobinar e a aproximação dos dois. Cortar para a janela, créditos e continuidade. Tocar o arquivo da banda com licença verificada na versão Godot. O estudo visual do site usa dois quadros, texto e transições silenciosas.

---

Cards vinculados · 27, 60, 61, 62, 63, 64

</details>

### Missões fixas

<details>
<summary><strong>01 · Rádio de família</strong></summary>

Missões fixas · Definido · 2026-12-16

Higienópolis-Mackenzie · Fácil · História fixa 01/45

#### Como começa
Dona Neide chama no Papo depois da primeira leitura da Sintoniza. O radinho da cozinha só pega um lado do som.

#### O que o jogador faz
Passe na portaria da Rua das Palmeiras. Ouça o chiado de teste. Refaça a sequência de três contatos na bancada e sintonize a emissora que ela anotou.

#### Escolha e recuperação
Entregue o rádio restaurado ou ensine Neide a refazer a sintonia. Se errar, a bancada repete apenas a última sequência.

#### Recompensa e efeito na cidade
R$ 45 e o contato de Neide. A cozinha passa a tocar a emissora escolhida.

#### Registro no Papo
Ao aceitar, criar uma nota privada com o pin de Higienópolis-Mackenzie e a próxima ação. Cada etapa registra sua conclusão. Retomar pelo último objetivo confirmado, inclusive depois dos créditos. A entrega final concede a recompensa uma vez e arquiva a nota.

---

Cards vinculados · 201

</details>

<details>
<summary><strong>02 · O primeiro aluguel</strong></summary>

Missões fixas · Definido · 2026-12-16

Higienópolis-Mackenzie · Fácil · História fixa 02/45

#### Como começa
Ícaro bate à porta da imobiliária com duas malas e um anúncio antigo. Procure o pin de moradia depois de conhecer a portaria.

#### O que o jogador faz
Confira o identificador do prédio, compare dois anúncios com o orçamento de R$ 750 e visite o endereço disponível com Ícaro.

#### Escolha e recuperação
Escolha entre o quarto perto do metrô e a kitnet maior. Se ambos forem ocupados, a corretora reserva outro quarto no teto de preço.

#### Recompensa e efeito na cidade
R$ 40 e um vizinho que passa a mandar dicas de aluguel.

#### Registro no Papo
Ao aceitar, criar uma nota privada com o pin de Higienópolis-Mackenzie e a próxima ação. Cada etapa registra sua conclusão. Retomar pelo último objetivo confirmado, inclusive depois dos créditos. A entrega final concede a recompensa uma vez e arquiva a nota.

---

Cards vinculados · 202

</details>

<details>
<summary><strong>03 · Foto esquecida</strong></summary>

Missões fixas · Definido · 2026-12-16

Higienópolis-Mackenzie · Fácil · História fixa 03/45

#### Como começa
A fotógrafa Lina publicou a metade de uma imagem com a sombra de um vitral. Responda ao anúncio da manhã.

#### O que o jogador faz
Examine o desenho no verso. Compare a sombra com as fachadas próximas à faculdade e fotografe o vitral na luz da tarde.

#### Escolha e recuperação
Sobreponha as duas imagens na Galeria. Se a luz passar, salve o enquadramento e retorne no dia seguinte.

#### Recompensa e efeito na cidade
Uma fotografia restaurada e uma pista sobre o circuito de shows estudantis.

#### Registro no Papo
Ao aceitar, criar uma nota privada com o pin de Higienópolis-Mackenzie e a próxima ação. Cada etapa registra sua conclusão. Retomar pelo último objetivo confirmado, inclusive depois dos créditos. A entrega final concede a recompensa uma vez e arquiva a nota.

---

Cards vinculados · 203

</details>

<details>
<summary><strong>04 · Frequência universitária</strong></summary>

Missões fixas · Definido · 2026-12-16

Higienópolis-Mackenzie · Média · História fixa 04/45

#### Como começa
O coletivo do campus precisa de uma vinheta antes da primeira transmissão. Disponível depois do tutorial de Papo.

#### O que o jogador faz
Entre no grupo temporário, grave três sons no pátio e alinhe os picos da gravação na mesa de som. Volte ao estúdio no horário combinado.

#### Escolha e recuperação
Escolha a abertura ao vivo ou envie a montagem pronta. Atrasos transferem a estreia para o próximo bloco.

#### Recompensa e efeito na cidade
R$ 120, 15 de reputação e uma dedicatória na rádio do campus.

#### Registro no Papo
Ao aceitar, criar uma nota privada com o pin de Higienópolis-Mackenzie e a próxima ação. Cada etapa registra sua conclusão. Retomar pelo último objetivo confirmado, inclusive depois dos créditos. A entrega final concede a recompensa uma vez e arquiva a nota.

---

Cards vinculados · 204

</details>

<details>
<summary><strong>05 · A última locadora</strong></summary>

Missões fixas · Definido · 2026-12-16

Higienópolis-Mackenzie · Média · História fixa 05/45

#### Como começa
Beto fecha o balcão de vídeo e encontrou caixas sem índice. A Sintoniza mostra a data da despedida.

#### O que o jogador faz
Separe os três lotes pelas etiquetas, procure dois antigos clientes e confirme a procedência das gravações com cada um pelo Papo.

#### Escolha e recuperação
Monte uma exposição pública ou doe o catálogo à associação. Após o fechamento, as caixas ficam na guarda do síndico.

#### Recompensa e efeito na cidade
Um pôster para o quarto e acesso ao catálogo da associação.

#### Registro no Papo
Ao aceitar, criar uma nota privada com o pin de Higienópolis-Mackenzie e a próxima ação. Cada etapa registra sua conclusão. Retomar pelo último objetivo confirmado, inclusive depois dos créditos. A entrega final concede a recompensa uma vez e arquiva a nota.

---

Cards vinculados · 205

</details>

<details>
<summary><strong>06 · O colecionador invisível</strong></summary>

Missões fixas · Definido · 2026-12-16

Higienópolis-Mackenzie · Difícil · História fixa 06/45

#### Como começa
Um apelido aparece nos registros de três duelos do campus. Um veterano pede ajuda para conseguir uma revanche consensual.

#### O que o jogador faz
Relacione os gêneros dos rosters, compare horários públicos no ranking e envie um convite pelo administrador do grupo. Vença o rival na quadra reservada.

#### Escolha e recuperação
Respeite o pseudônimo ou aceite uma apresentação privada oferecida pelo rival. Após derrota, ele propõe uma nova data.

#### Recompensa e efeito na cidade
35 de reputação e acesso ao grupo fechado de desafios do campus.

#### Registro no Papo
Ao aceitar, criar uma nota privada com o pin de Higienópolis-Mackenzie e a próxima ação. Cada etapa registra sua conclusão. Retomar pelo último objetivo confirmado, inclusive depois dos créditos. A entrega final concede a recompensa uma vez e arquiva a nota.

---

Cards vinculados · 206

</details>

<details>
<summary><strong>07 · Um domingo na Paulista</strong></summary>

Missões fixas · Definido · 2026-12-16

Paulista · Fácil · História fixa 07/45

#### Como começa
A editora Iara procura um ensaio sobre músicos da avenida. A chamada reaparece aos domingos de manhã.

#### O que o jogador faz
Peça autorização a três artistas, registre uma apresentação aberta, um instrumento e o público. Selecione três enquadramentos distintos na Galeria.

#### Escolha e recuperação
Escolha a foto de capa. Se faltar alguém, preserve as fotos válidas até o domingo seguinte.

#### Recompensa e efeito na cidade
R$ 60 e uma matéria ilustrada na próxima Sintoniza.

#### Registro no Papo
Ao aceitar, criar uma nota privada com o pin de Paulista e a próxima ação. Cada etapa registra sua conclusão. Retomar pelo último objetivo confirmado, inclusive depois dos créditos. A entrega final concede a recompensa uma vez e arquiva a nota.

---

Cards vinculados · 207

</details>

<details>
<summary><strong>08 · Cartazes pela cidade</strong></summary>

Missões fixas · Definido · 2026-12-16

Paulista · Fácil · História fixa 08/45

#### Como começa
Nina entrega cartazes de um show independente na saída do metrô Paulista.

#### O que o jogador faz
Marque três murais autorizados, peça licença aos responsáveis e distribua o lote antes da passagem de som.

#### Escolha e recuperação
Escolha a ordem do percurso. Se um mural estiver ocupado, a produtora indica a parede da gráfica.

#### Recompensa e efeito na cidade
R$ 50 e uma entrada de pista para uma apresentação local.

#### Registro no Papo
Ao aceitar, criar uma nota privada com o pin de Paulista e a próxima ação. Cada etapa registra sua conclusão. Retomar pelo último objetivo confirmado, inclusive depois dos créditos. A entrega final concede a recompensa uma vez e arquiva a nota.

---

Cards vinculados · 208

</details>

<details>
<summary><strong>09 · Microfone aberto</strong></summary>

Missões fixas · Definido · 2026-12-16

Paulista · Média · História fixa 09/45

#### Como começa
Um cancelamento deixa dez minutos livres no palco sob o vão. Responda ao convite da produtora Nina.

#### O que o jogador faz
Convide dois artistas com agendas compatíveis, ajuste a caixa de som no teste de ritmo e anuncie a ordem no grupo do evento.

#### Escolha e recuperação
Escolha improviso ou repertório ensaiado. Se alguém desistir, um músico de rua pode completar o tempo.

#### Recompensa e efeito na cidade
R$ 100, 15 de reputação e novas apresentações no local.

#### Registro no Papo
Ao aceitar, criar uma nota privada com o pin de Paulista e a próxima ação. Cada etapa registra sua conclusão. Retomar pelo último objetivo confirmado, inclusive depois dos créditos. A entrega final concede a recompensa uma vez e arquiva a nota.

---

Cards vinculados · 209

</details>

<details>
<summary><strong>10 · O som dos prédios</strong></summary>

Missões fixas · Definido · 2026-12-16

Paulista · Média · História fixa 10/45

#### Como começa
A produtora Lua quer transformar a avenida em uma faixa instrumental. Aceite a encomenda depois de abrir a Galeria.

#### O que o jogador faz
Registre o elevador de um prédio comercial, passos na passarela e chuva ou vento na marquise. Alinhe as três amostras por pulso.

#### Escolha e recuperação
Priorize o compasso dos passos ou o ruído do elevador. O áudio de teste permite repetir uma captação ruim.

#### Recompensa e efeito na cidade
R$ 135 e uma lembrança sonora na Galeria, fora do catálogo de combate.

#### Registro no Papo
Ao aceitar, criar uma nota privada com o pin de Paulista e a próxima ação. Cada etapa registra sua conclusão. Retomar pelo último objetivo confirmado, inclusive depois dos créditos. A entrega final concede a recompensa uma vez e arquiva a nota.

---

Cards vinculados · 210

</details>

<details>
<summary><strong>11 · Sinal interrompido</strong></summary>

Missões fixas · Definido · 2026-12-16

Paulista · Média · História fixa 11/45

#### Como começa
O operador Davi perdeu o retorno de áudio minutos antes de uma entrevista. A rádio solicita um plantão.

#### O que o jogador faz
Ouça os dois canais, localize a falha no painel simulado e reconstrua a sequência de sinal. Confirme a transmissão com um ouvinte pelo Papo.

#### Escolha e recuperação
Use uma gravação reserva ou retome ao vivo. Se o bloco terminar, faça o teste no ensaio da manhã.

#### Recompensa e efeito na cidade
R$ 125 e um convite permanente para o mural de vagas da rádio.

#### Registro no Papo
Ao aceitar, criar uma nota privada com o pin de Paulista e a próxima ação. Cada etapa registra sua conclusão. Retomar pelo último objetivo confirmado, inclusive depois dos créditos. A entrega final concede a recompensa uma vez e arquiva a nota.

---

Cards vinculados · 211

</details>

<details>
<summary><strong>12 · A entrevista perdida</strong></summary>

Missões fixas · Definido · 2026-12-16

Paulista · Média · História fixa 12/45

#### Como começa
Uma repórter encontra uma transcrição com os minutos finais em branco. A pista aparece na retrospectiva de domingo.

#### O que o jogador faz
Compare duas falas com o arquivo da emissora, localize o entrevistado no café e peça permissão para recuperar o trecho que ele guardou.

#### Escolha e recuperação
Publique a versão autorizada ou entregue uma cópia só ao arquivo. Se o café fechar, o entrevistado informa onde estará.

#### Recompensa e efeito na cidade
R$ 130 e uma referência a um antigo produtor de metal.

#### Registro no Papo
Ao aceitar, criar uma nota privada com o pin de Paulista e a próxima ação. Cada etapa registra sua conclusão. Retomar pelo último objetivo confirmado, inclusive depois dos créditos. A entrega final concede a recompensa uma vez e arquiva a nota.

---

Cards vinculados · 212

</details>

<details>
<summary><strong>13 · Festival independente</strong></summary>

Missões fixas · Definido · 2026-12-16

Paulista · Difícil · História fixa 13/45

#### Como começa
Depois de ajudar no palco ou atingir 500 de reputação, a associação pede que você cubra dois turnos do festival.

#### O que o jogador faz
Cruze os horários de três bandas, reserve equipamento, faça a passagem de som e escolha quem abrirá o palco quando faltar tempo.

#### Escolha e recuperação
Distribua o atraso entre os shows ou mova uma apresentação para o café parceiro. Se a montagem falhar, repita o ensaio.

#### Recompensa e efeito na cidade
R$ 260, 40 de reputação e acesso ao backstage daquela edição.

#### Registro no Papo
Ao aceitar, criar uma nota privada com o pin de Paulista e a próxima ação. Cada etapa registra sua conclusão. Retomar pelo último objetivo confirmado, inclusive depois dos créditos. A entrega final concede a recompensa uma vez e arquiva a nota.

---

Cards vinculados · 213

</details>

<details>
<summary><strong>14 · O desafio da Paulista</strong></summary>

Missões fixas · Definido · 2026-12-16

Paulista · Difícil · História fixa 14/45

#### Como começa
O circuito convida colecionadores com roster válido e reputação de Veterano. As entradas aparecem antes da inscrição.

#### O que o jogador faz
Leia os perfis de três adversários, monte o roster e vença uma série contra especialistas em duração, defesa e combos.

#### Escolha e recuperação
Entre as rodadas escolha manter o deck ou registrar outro de 20. A derrota encerra a série e permite nova inscrição sem duplicar prêmios.

#### Recompensa e efeito na cidade
Potes dos duelos, 45 de reputação pela série e um estojo da Paulista.

#### Registro no Papo
Ao aceitar, criar uma nota privada com o pin de Paulista e a próxima ação. Cada etapa registra sua conclusão. Retomar pelo último objetivo confirmado, inclusive depois dos créditos. A entrega final concede a recompensa uma vez e arquiva a nota.

---

Cards vinculados · 214

</details>

<details>
<summary><strong>15 · Estilo próprio</strong></summary>

Missões fixas · Definido · 2026-12-16

Oscar Freire · Fácil · História fixa 15/45

#### Como começa
A figurinista Bia precisa de um look para a foto de um artista. Disponível ao abrir o inventário de roupas.

#### O que o jogador faz
Leia o pedido, combine duas cores e um acessório emprestado e fotografe o resultado diante do espelho da loja.

#### Escolha e recuperação
Escolha a versão de palco ou de rua. Se o cliente recusar, troque apenas a peça indicada.

#### Recompensa e efeito na cidade
Um acessório cosmético e a foto do ensaio.

#### Registro no Papo
Ao aceitar, criar uma nota privada com o pin de Oscar Freire e a próxima ação. Cada etapa registra sua conclusão. Retomar pelo último objetivo confirmado, inclusive depois dos créditos. A entrega final concede a recompensa uma vez e arquiva a nota.

---

Cards vinculados · 215

</details>

<details>
<summary><strong>16 · Entrega especial</strong></summary>

Missões fixas · Definido · 2026-12-16

Oscar Freire · Fácil · História fixa 16/45

#### Como começa
Um ateliê precisa enviar uma capa estampada para a loja de discos antes de fechar.

#### O que o jogador faz
Retire o pacote, confirme o número do pedido, marque o destino e entregue ao atendente indicado na mensagem.

#### Escolha e recuperação
Escolha o caminho curto ou a rota coberta. Fora de horário, deixe o pacote no balcão autorizado e recolha o recibo.

#### Recompensa e efeito na cidade
R$ 55 e uma indicação de trabalho em outra loja.

#### Registro no Papo
Ao aceitar, criar uma nota privada com o pin de Oscar Freire e a próxima ação. Cada etapa registra sua conclusão. Retomar pelo último objetivo confirmado, inclusive depois dos créditos. A entrega final concede a recompensa uma vez e arquiva a nota.

---

Cards vinculados · 216

</details>

<details>
<summary><strong>17 · A vitrine sonora</strong></summary>

Missões fixas · Definido · 2026-12-16

Oscar Freire · Média · História fixa 17/45

#### Como começa
Uma boutique vai abrir uma vitrine dedicada à cena independente. A gerente procura alguém com três faixas no acervo.

#### O que o jogador faz
Converse sobre o público, teste três trechos no toca-fitas e ordene a seleção para combinar com as mudanças de luz.

#### Escolha e recuperação
Escolha um encerramento calmo ou intenso. Se a seleção falhar, a gerente aponta a transição a corrigir.

#### Recompensa e efeito na cidade
R$ 110 e desconto em um cosmético da coleção.

#### Registro no Papo
Ao aceitar, criar uma nota privada com o pin de Oscar Freire e a próxima ação. Cada etapa registra sua conclusão. Retomar pelo último objetivo confirmado, inclusive depois dos créditos. A entrega final concede a recompensa uma vez e arquiva a nota.

---

Cards vinculados · 217

</details>

<details>
<summary><strong>18 · Edição de luxo</strong></summary>

Missões fixas · Definido · 2026-12-16

Oscar Freire · Média · História fixa 18/45

#### Como começa
Uma capa dourada traz um número de série que parece pertencer a outra edição. A lojista quer conferir a procedência.

#### O que o jogador faz
Consulte o Acervo, compare o carimbo do selo com a impressão da capa e pergunte ao titular registrado sobre uma restauração antiga.

#### Escolha e recuperação
Corrija a ficha ou separe o item para perícia. Sem resposta do titular, o recibo original confirma a procedência.

#### Recompensa e efeito na cidade
R$ 150 e consulta ao histórico de restaurações, sem criar outro exemplar.

#### Registro no Papo
Ao aceitar, criar uma nota privada com o pin de Oscar Freire e a próxima ação. Cada etapa registra sua conclusão. Retomar pelo último objetivo confirmado, inclusive depois dos créditos. A entrega final concede a recompensa uma vez e arquiva a nota.

---

Cards vinculados · 218

</details>

<details>
<summary><strong>19 · Lista de convidados</strong></summary>

Missões fixas · Definido · 2026-12-16

Oscar Freire · Difícil · História fixa 19/45

#### Como começa
Uma produtora convida um Especialista para uma audição reservada. Um lugar ainda depende de confirmação.

#### O que o jogador faz
Confirme a reputação com a curadoria, cumpra uma prova de seleção musical e dispute uma batalha de credenciamento contra o anfitrião.

#### Escolha e recuperação
Escolha levar um amigo elegível ou deixar a vaga na fila. Se perder, a lista reabre na edição seguinte.

#### Recompensa e efeito na cidade
Acesso à audição, 35 de reputação e um contato do circuito de raridades.

#### Registro no Papo
Ao aceitar, criar uma nota privada com o pin de Oscar Freire e a próxima ação. Cada etapa registra sua conclusão. Retomar pelo último objetivo confirmado, inclusive depois dos créditos. A entrega final concede a recompensa uma vez e arquiva a nota.

---

Cards vinculados · 219

</details>

<details>
<summary><strong>20 · Café com música</strong></summary>

Missões fixas · Definido · 2026-12-16

Fradique Coutinho · Fácil · História fixa 20/45

#### Como começa
Rita pede ajuda quando o café recebe uma apresentação acústica. Aceite o turno pelo anúncio.

#### O que o jogador faz
Confira a comanda, sirva três mesas no ritmo das pausas da apresentação e recolha o recibo do músico.

#### Escolha e recuperação
Priorize a mesa do artista ou a fila do balcão. Pedidos incorretos podem ser refeitos no intervalo.

#### Recompensa e efeito na cidade
R$ 55 e a gravação fotográfica do dia.

#### Registro no Papo
Ao aceitar, criar uma nota privada com o pin de Fradique Coutinho e a próxima ação. Cada etapa registra sua conclusão. Retomar pelo último objetivo confirmado, inclusive depois dos créditos. A entrega final concede a recompensa uma vez e arquiva a nota.

---

Cards vinculados · 220

</details>

<details>
<summary><strong>21 · Mural em branco</strong></summary>

Missões fixas · Definido · 2026-12-16

Fradique Coutinho · Fácil · História fixa 21/45

#### Como começa
João conseguiu autorização para pintar o portão da oficina. Fale com ele durante a manhã.

#### O que o jogador faz
Escolha a paleta no catálogo, monte o desenho por blocos e complete as três áreas marcadas antes da fotografia.

#### Escolha e recuperação
Assine a parceria ou deixe o crédito para o coletivo. A chuva pausa o serviço e mantém as áreas prontas.

#### Recompensa e efeito na cidade
R$ 65 e um mural persistente no endereço.

#### Registro no Papo
Ao aceitar, criar uma nota privada com o pin de Fradique Coutinho e a próxima ação. Cada etapa registra sua conclusão. Retomar pelo último objetivo confirmado, inclusive depois dos créditos. A entrega final concede a recompensa uma vez e arquiva a nota.

---

Cards vinculados · 221

</details>

<details>
<summary><strong>22 · Duas bandas, um palco</strong></summary>

Missões fixas · Definido · 2026-12-16

Fradique Coutinho · Média · História fixa 22/45

#### Como começa
Dois grupos receberam a mesma confirmação de horário no Papo. A casa pede que você encontre uma solução.

#### O que o jogador faz
Leia as reservas, escute os dois representantes e monte uma grade que respeite o último metrô e as trocas de equipamento.

#### Escolha e recuperação
Proponha um set compartilhado ou duas sessões. Se uma banda recusar, peça um segundo horário à produção.

#### Recompensa e efeito na cidade
R$ 115 e confiança com os músicos que aceitaram a solução.

#### Registro no Papo
Ao aceitar, criar uma nota privada com o pin de Fradique Coutinho e a próxima ação. Cada etapa registra sua conclusão. Retomar pelo último objetivo confirmado, inclusive depois dos créditos. A entrega final concede a recompensa uma vez e arquiva a nota.

---

Cards vinculados · 222

</details>

<details>
<summary><strong>23 · O selo da garagem</strong></summary>

Missões fixas · Definido · 2026-12-16

Fradique Coutinho · Média · História fixa 23/45

#### Como começa
Um selo pequeno recebeu seu primeiro lote de cassetes. A equipe precisa de um catálogo confiável.

#### O que o jogador faz
Compare a lista do lote com os exemplares já reservados, corrija capas invertidas e organize a entrega aos pontos de venda.

#### Escolha e recuperação
Priorize uma loja ou faça o lançamento em duas vitrines. Se a loja fechar, o lote volta para a distribuidora.

#### Recompensa e efeito na cidade
R$ 145 e acesso antecipado aos anúncios do selo, mantendo a tiragem original.

#### Registro no Papo
Ao aceitar, criar uma nota privada com o pin de Fradique Coutinho e a próxima ação. Cada etapa registra sua conclusão. Retomar pelo último objetivo confirmado, inclusive depois dos créditos. A entrega final concede a recompensa uma vez e arquiva a nota.

---

Cards vinculados · 223

</details>

<details>
<summary><strong>24 · Sessão experimental</strong></summary>

Missões fixas · Definido · 2026-12-16

Fradique Coutinho · Média · História fixa 24/45

#### Como começa
A percussionista Kika convida você para um ensaio com instrumentos pouco usuais.

#### O que o jogador faz
Associe cada objeto ao timbre, registre uma sequência curta e combine duas camadas seguindo a referência visual do metrônomo.

#### Escolha e recuperação
Selecione o arranjo final. Após uma falha, repita o trecho fora de tempo sem perder a primeira camada.

#### Recompensa e efeito na cidade
R$ 120 e crédito na sessão publicada pela Sintoniza.

#### Registro no Papo
Ao aceitar, criar uma nota privada com o pin de Fradique Coutinho e a próxima ação. Cada etapa registra sua conclusão. Retomar pelo último objetivo confirmado, inclusive depois dos créditos. A entrega final concede a recompensa uma vez e arquiva a nota.

---

Cards vinculados · 224

</details>

<details>
<summary><strong>25 · O circuito alternativo</strong></summary>

Missões fixas · Definido · 2026-12-16

Fradique Coutinho · Difícil · História fixa 25/45

#### Como começa
Um grupo de colecionadores veteranos divulga uma sequência de encontros em casas pequenas.

#### O que o jogador faz
Consiga duas indicações ou vença a seletiva pública, descubra os locais pelos cartazes e vença dois duelos com estilos opostos.

#### Escolha e recuperação
Priorize defesa longa ou combinações rápidas. Se uma casa mudar de dono, o organizador redireciona o segundo encontro.

#### Recompensa e efeito na cidade
40 de reputação e convite para garimpos com desafios especiais.

#### Registro no Papo
Ao aceitar, criar uma nota privada com o pin de Fradique Coutinho e a próxima ação. Cada etapa registra sua conclusão. Retomar pelo último objetivo confirmado, inclusive depois dos créditos. A entrega final concede a recompensa uma vez e arquiva a nota.

---

Cards vinculados · 225

</details>

<details>
<summary><strong>26 · Hora do almoço</strong></summary>

Missões fixas · Definido · 2026-12-16

Faria Lima · Fácil · História fixa 26/45

#### Como começa
Um restaurante da avenida acumulou entregas para o mesmo horário. Aceite o chamado antes do pico.

#### O que o jogador faz
Ordene três endereços, confirme cada comanda na portaria e recolha o último comprovante antes de voltar.

#### Escolha e recuperação
Faça o trecho a pé ou de bicicleta. Entregas atrasadas continuam válidas com redução da gorjeta.

#### Recompensa e efeito na cidade
R$ 50 e até R$ 15 de gorjeta.

#### Registro no Papo
Ao aceitar, criar uma nota privada com o pin de Faria Lima e a próxima ação. Cada etapa registra sua conclusão. Retomar pelo último objetivo confirmado, inclusive depois dos créditos. A entrega final concede a recompensa uma vez e arquiva a nota.

---

Cards vinculados · 226

</details>

<details>
<summary><strong>27 · A bicicleta vermelha</strong></summary>

Missões fixas · Definido · 2026-12-16

Faria Lima · Fácil · História fixa 27/45

#### Como começa
Uma entregadora ficou sem transporte depois de guardar a bicicleta em um bicicletário em reforma.

#### O que o jogador faz
Compare o recibo com o número do quadro, localize o depósito provisório com a administração e teste as rodas na oficina.

#### Escolha e recuperação
Acompanhe a retirada ou leve o comprovante à dona. Se a oficina estiver fechada, retome no próximo turno.

#### Recompensa e efeito na cidade
R$ 60 e acesso à bancada comunitária de bicicletas.

#### Registro no Papo
Ao aceitar, criar uma nota privada com o pin de Faria Lima e a próxima ação. Cada etapa registra sua conclusão. Retomar pelo último objetivo confirmado, inclusive depois dos créditos. A entrega final concede a recompensa uma vez e arquiva a nota.

---

Cards vinculados · 227

</details>

<details>
<summary><strong>28 · Do escritório ao palco</strong></summary>

Missões fixas · Definido · 2026-12-16

Faria Lima · Média · História fixa 28/45

#### Como começa
Rui guarda um baixo debaixo da mesa e recebeu um convite da antiga banda. Ele pede ajuda para voltar a tocar.

#### O que o jogador faz
Recupere a agenda de ensaios, reserve um horário livre depois do expediente e acompanhe a passagem de som.

#### Escolha e recuperação
Escolha o palco pequeno ou um ensaio aberto. Se houver choque de agenda, o grupo oferece o próximo horário viável.

#### Recompensa e efeito na cidade
20 de amizade com Rui e acesso ao grupo de ensaio.

#### Registro no Papo
Ao aceitar, criar uma nota privada com o pin de Faria Lima e a próxima ação. Cada etapa registra sua conclusão. Retomar pelo último objetivo confirmado, inclusive depois dos créditos. A entrega final concede a recompensa uma vez e arquiva a nota.

---

Cards vinculados · 228

</details>

<details>
<summary><strong>29 · Encomenda corporativa</strong></summary>

Missões fixas · Definido · 2026-12-16

Faria Lima · Média · História fixa 29/45

#### Como começa
Uma gráfica precisa entregar credenciais e cartazes para uma mostra cultural.

#### O que o jogador faz
Valide o pedido no Papo, ajuste as cores na serigrafia e distribua os dois lotes nos balcões certos.

#### Escolha e recuperação
Refaça as impressões ruins ou use as reservas autorizadas pelo cliente. Guarde o recibo final.

#### Recompensa e efeito na cidade
R$ 155 e uma estampa para camiseta.

#### Registro no Papo
Ao aceitar, criar uma nota privada com o pin de Faria Lima e a próxima ação. Cada etapa registra sua conclusão. Retomar pelo último objetivo confirmado, inclusive depois dos créditos. A entrega final concede a recompensa uma vez e arquiva a nota.

---

Cards vinculados · 229

</details>

<details>
<summary><strong>30 · A coleção particular</strong></summary>

Missões fixas · Definido · 2026-12-16

Faria Lima · Média · História fixa 30/45

#### Como começa
Uma colecionadora abre parte do arquivo do escritório a quem tiver sua indicação ou reputação de Veterano.

#### O que o jogador faz
Registre os números de três lotes, identifique a lacuna na sequência e localize o recibo de um empréstimo antigo.

#### Escolha e recuperação
Organize o catálogo por artista ou por data. Caso o prestador tenha mudado, procure o registro de transferência no Acervo.

#### Recompensa e efeito na cidade
R$ 150 e uma pista de colecionador, sem transferência de propriedade.

#### Registro no Papo
Ao aceitar, criar uma nota privada com o pin de Faria Lima e a próxima ação. Cada etapa registra sua conclusão. Retomar pelo último objetivo confirmado, inclusive depois dos créditos. A entrega final concede a recompensa uma vez e arquiva a nota.

---

Cards vinculados · 230

</details>

<details>
<summary><strong>31 · O leilão</strong></summary>

Missões fixas · Definido · 2026-12-16

Faria Lima · Difícil · História fixa 31/45

#### Como começa
Uma associação reúne interessados em uma das Rare autorizadas à venda. A inscrição exige reputação de Especialista.

#### O que o jogador faz
Confirme a elegibilidade da fita, pesquise três vendas recentes e defina um limite de dinheiro fictício antes de acompanhar a sessão.

#### Escolha e recuperação
Dê lances em dinheiro por um exemplar ou encerre como observador e entregue o relatório. Se o lote sair de circulação, a sessão passa ao próximo elegível.

#### Recompensa e efeito na cidade
30 de reputação pelo relatório. Apenas o vencedor paga e recebe o exemplar negociável.

#### Registro no Papo
Ao aceitar, criar uma nota privada com o pin de Faria Lima e a próxima ação. Cada etapa registra sua conclusão. Retomar pelo último objetivo confirmado, inclusive depois dos créditos. A entrega final concede a recompensa uma vez e arquiva a nota.

---

Cards vinculados · 231

</details>

<details>
<summary><strong>32 · O magnata das fitas</strong></summary>

Missões fixas · Definido · 2026-12-16

Faria Lima · Difícil · História fixa 32/45

#### Como começa
Um Ícone da Faria Lima aceita desafios de Mestres e Ícones no salão de uma torre comercial.

#### O que o jogador faz
Passe pela credencial, reserve a entrada dos dois lados e vença o duelo contra um roster de defesa alta e efeitos acumulados.

#### Escolha e recuperação
Escolha guardar energia ou pressionar cedo. Uma derrota deixa o convite em espera até a próxima rodada do circuito.

#### Recompensa e efeito na cidade
O pote, 45 de reputação e uma capa de Walkman exclusiva.

#### Registro no Papo
Ao aceitar, criar uma nota privada com o pin de Faria Lima e a próxima ação. Cada etapa registra sua conclusão. Retomar pelo último objetivo confirmado, inclusive depois dos créditos. A entrega final concede a recompensa uma vez e arquiva a nota.

---

Cards vinculados · 232

</details>

<details>
<summary><strong>33 · A caixa no fundo</strong></summary>

Missões fixas · Definido · 2026-12-16

Pinheiros · Fácil · História fixa 33/45

#### Como começa
Um sebo recebe um lote empoeirado e chama ajuda para conferir as etiquetas.

#### O que o jogador faz
Examine três caixas, identifique o gênero pelos trechos de áudio ou pistas visuais e separe a fita com o selo errado.

#### Escolha e recuperação
Indique a seção correta. Se errar, compare a lombada com o catálogo da loja.

#### Recompensa e efeito na cidade
R$ 50 e uma pista sobre a origem do lote.

#### Registro no Papo
Ao aceitar, criar uma nota privada com o pin de Pinheiros e a próxima ação. Cada etapa registra sua conclusão. Retomar pelo último objetivo confirmado, inclusive depois dos créditos. A entrega final concede a recompensa uma vez e arquiva a nota.

---

Cards vinculados · 233

</details>

<details>
<summary><strong>34 · Café depois do expediente</strong></summary>

Missões fixas · Definido · 2026-12-16

Pinheiros · Fácil · História fixa 34/45

#### Como começa
O dono do café precisa fechar o caixa enquanto o último cliente procura um objeto perdido.

#### O que o jogador faz
Revise as comandas, procure a bolsinha perto da mesa e confirme com o cliente uma característica do objeto antes de devolver.

#### Escolha e recuperação
Entregue pessoalmente ou deixe com o gerente mediante recibo. Retome pelo Papo se a porta fechar.

#### Recompensa e efeito na cidade
R$ 45 e um café por conta da casa.

#### Registro no Papo
Ao aceitar, criar uma nota privada com o pin de Pinheiros e a próxima ação. Cada etapa registra sua conclusão. Retomar pelo último objetivo confirmado, inclusive depois dos créditos. A entrega final concede a recompensa uma vez e arquiva a nota.

---

Cards vinculados · 234

</details>

<details>
<summary><strong>35 · O sebo mudou de dono</strong></summary>

Missões fixas · Definido · 2026-12-16

Pinheiros · Média · História fixa 35/45

#### Como começa
Uma visita a uma fachada com data de fundação nova chama atenção para o letreiro antigo. O arquivo da newsletter também oferece a pista.

#### O que o jogador faz
Compare as duas datas, consulte a edição do fechamento e siga o contato encaminhado pelo novo dono até a feira de usados.

#### Escolha e recuperação
Ajude o antigo livreiro a anunciar o novo ponto ou preserve sua privacidade. A associação mantém um endereço de contato se ele se mudar.

#### Recompensa e efeito na cidade
R$ 115 e uma página de memória do bairro na Galeria.

#### Registro no Papo
Ao aceitar, criar uma nota privada com o pin de Pinheiros e a próxima ação. Cada etapa registra sua conclusão. Retomar pelo último objetivo confirmado, inclusive depois dos créditos. A entrega final concede a recompensa uma vez e arquiva a nota.

---

Cards vinculados · 235

</details>

<details>
<summary><strong>36 · Fita sem etiqueta</strong></summary>

Missões fixas · Definido · 2026-12-16

Pinheiros · Média · História fixa 36/45

#### Como começa
Uma restauradora toca dez segundos de uma fita sem capa. Ela precisa identificar quem gravou a faixa.

#### O que o jogador faz
Compare o trecho com as pistas de gênero, consulte dois músicos e confira o carimbo do exemplar no arquivo do selo.

#### Escolha e recuperação
Envie o palpite com duas evidências. Se a atribuição estiver errada, a restauradora libera um segundo trecho.

#### Recompensa e efeito na cidade
R$ 130 e o crédito de pesquisador na ficha corrigida.

#### Registro no Papo
Ao aceitar, criar uma nota privada com o pin de Pinheiros e a próxima ação. Cada etapa registra sua conclusão. Retomar pelo último objetivo confirmado, inclusive depois dos créditos. A entrega final concede a recompensa uma vez e arquiva a nota.

---

Cards vinculados · 236

</details>

<details>
<summary><strong>37 · Encontro dos colecionadores</strong></summary>

Missões fixas · Definido · 2026-12-16

Pinheiros · Média · História fixa 37/45

#### Como começa
A feira histórica conhecida como feira de trocas precisa de espaço para escuta e venda de exemplares permitidos.

#### O que o jogador faz
Reserve três mesas, convide comerciantes habilitados e separe o palco de batalhas do balcão de venda em dinheiro.

#### Escolha e recuperação
Dê prioridade à escuta coletiva ou ao circuito de duelos. Se houver desistência, chame um suplente. Nenhuma permuta de fitas é permitida.

#### Recompensa e efeito na cidade
R$ 140 e uma credencial para edições futuras.

#### Registro no Papo
Ao aceitar, criar uma nota privada com o pin de Pinheiros e a próxima ação. Cada etapa registra sua conclusão. Retomar pelo último objetivo confirmado, inclusive depois dos créditos. A entrega final concede a recompensa uma vez e arquiva a nota.

---

Cards vinculados · 237

</details>

<details>
<summary><strong>38 · O arquivo underground</strong></summary>

Missões fixas · Definido · 2026-12-16

Pinheiros · Difícil · História fixa 38/45

#### Como começa
Um galpão que conserva fitas e cartazes dos anos 80 vai fechar. A associação precisa de alguém para salvar o inventário.

#### O que o jogador faz
Faça a triagem de três lotes, reúna os recibos e combine um transporte com o arquivo comunitário. Dispute o desafio musical do curador para expor o acervo.

#### Escolha e recuperação
Escolha expor os cartazes ou preservar o material em consulta privada. Se faltar tempo, os lotes seguem para guarda provisória.

#### Recompensa e efeito na cidade
40 de reputação e uma pista alternativa sobre um estúdio antigo, sem pular o Arquivista.

#### Registro no Papo
Ao aceitar, criar uma nota privada com o pin de Pinheiros e a próxima ação. Cada etapa registra sua conclusão. Retomar pelo último objetivo confirmado, inclusive depois dos créditos. A entrega final concede a recompensa uma vez e arquiva a nota.

---

Cards vinculados · 238

</details>

<details>
<summary><strong>39 · Rivalidade de décadas</strong></summary>

Missões fixas · Definido · 2026-12-16

Pinheiros · Difícil · História fixa 39/45

#### Como começa
Dois veteranos reivindicam a autoria de uma gravação. O grupo só aceita um mediador que já tenha vencido um duelo local.

#### O que o jogador faz
Ouça os dois separadamente, confronte as datas com uma agenda de shows e organize um duelo amistoso de encerramento.

#### Escolha e recuperação
Proponha crédito compartilhado ou documente as duas versões. Se um deles recusar o palco, faça a mediação pelo grupo.

#### Recompensa e efeito na cidade
35 de reputação. A decisão muda os diálogos e a possibilidade de um show conjunto.

#### Registro no Papo
Ao aceitar, criar uma nota privada com o pin de Pinheiros e a próxima ação. Cada etapa registra sua conclusão. Retomar pelo último objetivo confirmado, inclusive depois dos créditos. A entrega final concede a recompensa uma vez e arquiva a nota.

---

Cards vinculados · 239

</details>

<details>
<summary><strong>40 · Horta comunitária</strong></summary>

Missões fixas · Definido · 2026-12-16

Butantã · Fácil · História fixa 40/45

#### Como começa
Uma vizinha anuncia um mutirão junto ao centro cultural do bairro.

#### O que o jogador faz
Identifique as mudas pelas fichas, distribua três canteiros conforme a luz e registre a escala de cuidados no grupo.

#### Escolha e recuperação
Escolha ervas para a cozinha ou flores para a praça. A equipe cobre a irrigação se chover.

#### Recompensa e efeito na cidade
R$ 40 e uma planta para decorar o quarto.

#### Registro no Papo
Ao aceitar, criar uma nota privada com o pin de Butantã e a próxima ação. Cada etapa registra sua conclusão. Retomar pelo último objetivo confirmado, inclusive depois dos créditos. A entrega final concede a recompensa uma vez e arquiva a nota.

---

Cards vinculados · 240

</details>

<details>
<summary><strong>41 · Oficina de bairro</strong></summary>

Missões fixas · Definido · 2026-12-16

Butantã · Fácil · História fixa 41/45

#### Como começa
O responsável pelo centro comunitário pede uma manhã de manutenção de aparelhos.

#### O que o jogador faz
Classifique dois aparelhos pelo sintoma, complete os encaixes da bancada e confirme o teste de áudio ou vibração.

#### Escolha e recuperação
Comece pelo toca-fitas ou pelo rádio. Componentes incorretos voltam à bandeja para nova tentativa.

#### Recompensa e efeito na cidade
R$ 65 e um conjunto de componentes.

#### Registro no Papo
Ao aceitar, criar uma nota privada com o pin de Butantã e a próxima ação. Cada etapa registra sua conclusão. Retomar pelo último objetivo confirmado, inclusive depois dos créditos. A entrega final concede a recompensa uma vez e arquiva a nota.

---

Cards vinculados · 241

</details>

<details>
<summary><strong>42 · Frequência acadêmica</strong></summary>

Missões fixas · Definido · 2026-12-16

Butantã · Média · História fixa 42/45

#### Como começa
Uma ex-aluna procura uma antiga emissão experimental cujo prefixo aparece num caderno do campus.

#### O que o jogador faz
Cruze a grade da rádio com o caderno, ordene as amostras pelo horário e confirme com o operador a sequência original.

#### Escolha e recuperação
Reconstrua a emissão para o arquivo ou apresente uma sessão comentada. Se o operador faltar, o caderno digital preserva a pista.

#### Recompensa e efeito na cidade
R$ 130 e acesso às notas históricas da emissora.

#### Registro no Papo
Ao aceitar, criar uma nota privada com o pin de Butantã e a próxima ação. Cada etapa registra sua conclusão. Retomar pelo último objetivo confirmado, inclusive depois dos créditos. A entrega final concede a recompensa uma vez e arquiva a nota.

---

Cards vinculados · 242

</details>

<details>
<summary><strong>43 · A festa da república</strong></summary>

Missões fixas · Definido · 2026-12-16

Butantã · Média · História fixa 43/45

#### Como começa
Uma república ficou sem DJ na véspera de uma festa. O grupo procura alguém que conheça três estilos.

#### O que o jogador faz
Consulte as preferências dos moradores, faça uma seleção de três faixas e execute duas transições no minigame de ritmo.

#### Escolha e recuperação
Atenda a um pedido ou mantenha a sequência ensaiada. Se a festa acabar, o ensaio gravado vale como entrega parcial.

#### Recompensa e efeito na cidade
Até R$ 150 e 15 de amizade com o anfitrião pela apresentação completa.

#### Registro no Papo
Ao aceitar, criar uma nota privada com o pin de Butantã e a próxima ação. Cada etapa registra sua conclusão. Retomar pelo último objetivo confirmado, inclusive depois dos créditos. A entrega final concede a recompensa uma vez e arquiva a nota.

---

Cards vinculados · 243

</details>

<details>
<summary><strong>44 · A voz do passado</strong></summary>

Missões fixas · Definido · 2026-12-16

Butantã · Média · História fixa 44/45

#### Como começa
A Sintoniza relembra um radialista que entrevistava bandas de garagem. Um ouvinte reconhece o bordão.

#### O que o jogador faz
Localize o fã na banca, confirme o apelido do locutor e encaminhe uma mensagem pela rádio. Grave o depoimento com autorização.

#### Escolha e recuperação
Escolha uma entrevista pública ou uma conversa reservada. Se o encontro falhar, finalize por SMS.

#### Recompensa e efeito na cidade
20 de reputação e uma pista complementar sobre a cena de metal dos anos 80.

#### Registro no Papo
Ao aceitar, criar uma nota privada com o pin de Butantã e a próxima ação. Cada etapa registra sua conclusão. Retomar pelo último objetivo confirmado, inclusive depois dos créditos. A entrega final concede a recompensa uma vez e arquiva a nota.

---

Cards vinculados · 244

</details>

<details>
<summary><strong>45 · O guardião do acervo</strong></summary>

Missões fixas · Definido · 2026-12-16

Butantã · Difícil · História fixa 45/45

#### Como começa
Uma bibliotecária indica o curador do arquivo comunitário a quem já catalogou um lote ou atingiu o nível de Especialista.

#### O que o jogador faz
Reconstrua a ordem de três registros, localize um recibo desaparecido e vença o duelo de admissão do curador.

#### Escolha e recuperação
Consulte os cartazes ou ajude a indexar os áudios. Na derrota, o curador mantém os registros e oferece revanche. Ele é distinto do Arquivista.

#### Recompensa e efeito na cidade
45 de reputação e acesso à sala de consulta. O exemplar pessoal do pai continua exclusivo da campanha.

#### Registro no Papo
Ao aceitar, criar uma nota privada com o pin de Butantã e a próxima ação. Cada etapa registra sua conclusão. Retomar pelo último objetivo confirmado, inclusive depois dos créditos. A entrega final concede a recompensa uma vez e arquiva a nota.

---

Cards vinculados · 245

</details>

### Mundo

<details>
<summary><strong>São Paulo, mundo aberto e metrô</strong></summary>

Mundo · Definido · 2026-12-17

O jogo deve impressionar pelo tamanho percebido, fidelidade geográfica e variedade da cidade. As ruas dentro de cada região formam mapas exploráveis e conectados, com referências reconhecíveis de São Paulo. A escala métrica e os limites de cada bairro serão detalhados na produção.

#### Escopo inicial: Linha 4-Amarela
Sete estações operacionais, no trecho entre Higienópolis-Mackenzie e Butantã, na ordem:
- Higienópolis-Mackenzie
- Paulista
- Oscar Freire
- Fradique Coutinho
- Faria Lima
- Pinheiros
- Butantã

Correção de escopo: a contagem anterior omitia Faria Lima. O trecho inclusivo contém sete estações, conforme relatório da ViaQuatro. Fonte: https://www.viaquatro.com.br/Media/InvestorRelations/Files/577a354e45ec4c09bc5c3dd9ea771fda_rap-consolidado-1-compactado-1.pdf (p. 28). 

#### Viagem e expansão
O jogador usa o metrô como fast travel. Cada região é carregada sob demanda durante a viagem, preservando estados de exploração, eventos e NPCs. As estações além do trecho inicial aparecem fora de operação no universo do jogo, com sinalização coerente. Futuras expansões podem reabrir outras estações, conectar novos mapas e incluir conteúdo adicional, sem exigir reconstrução do núcleo. 

#### Produção
Mapas de exterior e seus marcos devem ser pesquisados e validados na implementação. Dividir a cidade em setores, testar streaming, colisões, memória e tempo de carregamento. O protótipo pode começar em uma área pequena do MASP, com métricas para ampliar a escala.

#### Distribuição confirmada dos 375 colecionadores
| Região | Colecionadores |
| Higienópolis-Mackenzie | 50 |
| Paulista | 65 |
| Oscar Freire | 45 |
| Fradique Coutinho | 50 |
| Faria Lima | 60 |
| Pinheiros | 60 |
| Butantã | 45 |
| Total | 375 |
A distribuição preserva os pesos regionais anteriores com metade dos rivais. Dinheiro e reputação influenciam acesso a estabelecimentos, bairros/áreas, shows, bastidores, rádios e eventos especiais. Requisitos de acesso específicos ainda serão definidos. As sete estações iniciais permanecem no escopo.

#### Cidade em funcionamento
A estação e as regiões usam o mesmo relógio do jogo. Os rivais têm rotinas, podem duelar entre si e frequentar outros lugares conforme a simulação. Preservar estado de cada região quando descarregada. O relógio não depende da região ativa. Horários de lojas, metrô, minigames, shows e eventos especiais são pontos de desenho.

#### Mapa jogável da versão 0.14.0
O botão Mapa e a tecla T na rua abrem a cidade. No celular, toque em Mapa. Escolha uma região pelo nome ou pelo número, use E ou o botão de aproximação para ir ao bairro e à quadra. Esc recua uma escala. Em uma quadra com acesso ativo, G ou Ir a pé conduz o filho até a porta. F mostra pistas. As sete regiões estão no mapa. A exploração a pé nesta entrega abrange a Paulista no trecho do MASP. As durações do metrô são simuladas e a partida conserva o saldo.

#### Como alterar uma quadra
Cada região tem uma chave e nove quadras independentes. O endereço continua pertencendo ao lugar quando o ocupante muda. O arquivo game/mapa.json reúne a posição, a chave, o cadastro, os ocupantes e os acessos. A visão geral usa miniaturas. Os detalhes em game/quadras são carregados por bairro, em grupos de até nove, e o cache é limpo ao sair. O gerador production/mapa.mjs escolhe arquitetura, materiais e vegetação com base na chave de cada quadra.

Teste de isolamento em cópia da 0.14.0. Mudar o centro de Fradique Coutinho para uma praça alterou o arquivo fra-4.png e o registro correspondente. As 62 outras artes e seus registros permaneceram idênticos. O teste preservou a versão publicada. Para inserir uma região, ainda é preciso ampliar a lista de seleção, a folha de miniaturas e validar a migração das partidas.

#### Mapa na 0.35.0

As sete paradas agora permitem viajar. A grade de 63 quadras continua em três escalas, com um trecho a pé em cada região. Na avenida, a planta do MASP usa oito camadas importadas do Tiled. As seis calçadas novas têm saída do metrô, uma fachada com pista, um ponto de gravação e um treino local. Os demais lotes desenhados ficam disponíveis para expansão.

Abra Mapa, selecione a região e use Som para marcar a gravação. Para um duelo fora da Paulista, aproxime o bairro onde está, escolha a quadra 8 e toque em Ir ao duelo. As teclas padrão são T para o mapa e X para o metrô. O painel de ajustes permite mudar para U e Y.

O teste com uma oitava região validou o registro, a escolha e a ampliação de doze lotes em dados de teste. Para abrir outra região aos jogadores, será preciso desenhar os novos lotes, incluir a parada na interface e validar as viagens e as partidas salvas.

#### São Paulo a pé na edição 0.200.0

A rua contínua liga os sete bairros numa cidade vista de cima. Cada uma das 63 divisões anteriores dá origem a um setor de dezesseis quarteirões. Os endereços conservam a posição desde a rua até a folha do mapa. São 144 quadras por região e 1.008 no total, em uma interpretação de São Paulo com distâncias próprias.

O desenho se organiza em camadas de piso, jardim, fachada, movimento e luz. A mistura de peças permite mudar uma vitrine ou uma calçada e conservar o resto da rua. O mapa geral dá uma visão ilustrada da Linha 4. A folha de cada bairro mostra miniaturas das construções. O último nível aproxima a rua e numera as portas.

Toque em Mapa ou pressione T. Selecione uma região, uma quadra e uma parada. Use Seguir a pé para ir até ela, B para pedalar ou X para abrir o metrô. As setas interrompem a rota. Para retomar a campanha, toque em História. Em um trecho externo da campanha, use Cidade. O mapa anterior permanece disponível em Mapa da campanha.

Na quadra 79 da Paulista, peça a primeira pista no vão do MASP. O caderno em Cartões organiza gravações, animais, pedidos e lembranças do pai. Na página da Sprint 200, a seção Sete bairros para ouvir reúne 21 vistas com dia, noite e garoa, além dos sete temas.

#### Dois mapas e uma ação por vez na 0.200.1

O painel no rodapé mostra o objetivo atual. Na Paulista, use Começar para ouvir o pedido no vão do MASP. Aceite, pegue a fita no café e leve-a de volta. O botão amarelo e a tecla E fazem a mesma coisa. Durante o trajeto, essa ação passa a ser Parar. Use o chão ou as setas para andar livremente.

Em Mapa, toque em um dos sete bairros de São Paulo. Arraste para ver outras quadras e toque em uma delas para escolher o endereço no painel lateral. Os dois mapas usam perspectiva isométrica. A escolha da porta, a marcação e os favoritos ficam no próprio bairro. Quando já estiver no destino, use a ação indicada para interagir. Fora dele, escolha Seguir a pé. A tecla T abre e fecha o mapa, F troca o filtro no bairro e Esc volta. Vírgula e ponto alternam os destinos da quadra.

O passeio continua visto de cima e preserva os endereços das 1.008 quadras. Cartões mostra o pedido, a gravação e o bicho de cada bairro. Menu reúne Como jogar, Campanha, metrô, acervo, salvamento e opções. Use Cidade nas ruas da campanha para voltar ao passeio. As partidas da 0.200.0 podem ser retomadas no mesmo aparelho, perfil e modo de jogo.

---

Cards vinculados · 1, 7, 14, 16, 19, 66, 67, 68, 69, 70, 71, 72, 88, 89, 90, 91, 92, 93, 94, 76, 17, 20, 40, 84, 73

</details>

<details>
<summary><strong>Edifícios, interiores e persistência</strong></summary>

Mundo · Definido · 2026-12-16

A ambição é permitir entrar virtualmente em qualquer edifício elegível. Exteriores seguem a identidade realista do bairro e os interiores são gerados por categoria, com restrições de espaço, circulação e uso.

#### Geração consistente
- Cada edifício tem identificador estável e uma semente associada ao endereço.
- A semente e as regras reproduzem paredes, móveis, decoração, ocupantes e características de forma determinística.
- Salvar alterações do jogador separadamente, como objetos coletados, decisões, consequências e estado das missões.
- Separar localização do imóvel e identidade do estabelecimento ocupante. A versão da semente do ocupante permite renovação sem apagar o edifício.
- Ambientes centrais da narrativa são feitos manualmente e protegidos da renovação.
- NPCs e atividades refletem categoria, horário e estado do estabelecimento.

#### Qualidade
Gerar variações por loja, lanchonete, residência, escritório e outros usos. Validar circulação, colisões, entradas, saídas, coerência visual e acessibilidade. Reutilizar variações e liberar memória de regiões distantes sem perder a continuidade do save. Regras de acesso, horário e exceções serão refinadas no protótipo.

#### Vida dos NPCs
A simulação em tempo de jogo continua quando a região está descarregada. Estado de dinheiro, reputação, roster, acervo, compromissos, localização e duelos de cada um dos 375 colecionadores deve persistir. Processar eventos em lotes e IDs idempotentes, sem renderizar todo mundo. A cidade nunca recria tiragens por reabertura de setor.

---

Cards vinculados · 18, 77, 95, 96, 97, 99, 100, 101, 151

</details>

<details>
<summary><strong>Ciclo de vida dos estabelecimentos</strong></summary>

Mundo · Definido · 2026-12-16

A cidade muda com a passagem do tempo simulado. Um estabelecimento pode permanecer por muitos anos, fechar ou dar espaço a outro comércio no mesmo imóvel.

#### Regra de renovação (purge)
Cada negócio mantém identificador próprio, semente, data de fundação, proprietário, NPCs, categoria e histórico. Um processo periódico avalia se deve continuar ou fechar. Quando houver substituição, gerar nova identidade e novo interior. Preservar o endereço, as consequências permanentes e os eventos históricos.

#### EST. MM/AA
A placa de cada estabelecimento procedural mostra o mês e o ano de abertura. Um novo negócio recebe uma nova data inicial. Alguns negócios muito antigos sobrevivem e se tornam referências locais. A chance de fechamento, intervalos de avaliação e influência de idade/economia ainda precisam de teste.

#### Memória do jogador
Ao retornar a um endereço já visitado e encontrar outro negócio, o filho pode comentar: “Eu me lembro diferente desse lugar. Parece que fechou e abriu com outro dono.” Mostrar a fala apenas quando houve mudança real desde a visita anterior.

#### Proteções
Locais fixos da história e negócios com missões ativas não devem desaparecer de maneira que impeça progresso. Registrar fechamento e inauguração com data e vínculo ao boletim Sintoniza. Nunca renovar somente porque um mapa foi descarregado da memória.

#### Economia e horários
A rotina de abertura e fechamento dos estabelecimentos acompanha o relógio de dia/noite. Compras e garimpos dos colecionadores são eventos persistentes com atualização de estoque e propriedade, e podem ser insumos para simular a economia local. Fechamentos definitivos não devem apagar exemplares físicos ou esconder caminhos necessários à coleção. Realocar estoque e registrar acontecimentos conforme regra a definir.

---

Cards vinculados · 21, 25, 97, 112, 139, 142

</details>

<details>
<summary><strong>Relógio da cidade, dia e noite</strong></summary>

Mundo · Definido · 2026-12-16

O calendário começa numa segunda-feira. Cada mês tem quatro semanas exatas, 28 dias, com último sábado no dia 27 e último domingo no dia 28. São 12 meses, 336 dias por ano. Datas, aniversários, aluguel, festas e tempo de existência dos negócios avançam. Ninguém envelhece. A idade e aparência permanecem estáveis.
 
#### Ritmo para o protótipo
Um minuto real corresponde a 30 minutos simulados, 48 minutos por dia completo. Congelar no menu de pausa, na escolha do turno e nas cenas. Dormir avança até a hora escolhida e processa todos os eventos do intervalo em ordem. Jogo fechado conserva o instante salvo.
| Período | Atividades |
| 06h–12h | Edição da Sintoniza, vagas, cafés e feiras |
| 12h–18h | Sebos, lojas e colecionadores. Domingo das 14h até antes das 18h, pai em casa |
| 18h–00h | Shows, bares e encontros. Dia 27, entrada na galeria das 22h até antes das 23h30 |
| 00h–06h | Comércio reduzido, trabalhos noturnos e fechamento dos dados editoriais |
 
#### Ordem dos eventos
Ordenar por instante, fase e ID. Primeiro fechar contratos e duelos, depois atualizar proprietários, compromissos e lojas, por fim emitir notícias e avisos. Agregar eventos distantes em lotes. Estados de memória usam o ID do fato, evitando pagar de novo ao acordar.

---

Cards vinculados · 24, 25, 26, 28, 128, 151

</details>

### Gameplay

<details>
<summary><strong>Catálogo e atributos das fitas</strong></summary>

Gameplay · Definido · 2026-12-17

O catálogo inicial terá exatamente 150 fitas cassete, cada uma com uma faixa musical de um artista fictício. Cada fita é uma unidade jogável do deck e um item colecionável.

#### Composição
| Tipo | Quantidade | Atributos |
| Básica | 40 | Ataque, defesa, custo e duração |
| Especial | 110 | Ataque, defesa, custo, duração e um poder especial |
| Total | 150 | 150 músicas |

Todas as fitas têm ID, título, artista fictício, gênero, raridade, ataque, defesa, custo em energia, duração tática em turnos e vínculo com o arquivo de áudio. Nas especiais, registrar o tipo de efeito e sua intensidade. As 40 básicas têm poder nulo e atributos competitivos suficientes para ter utilidade em decks.

#### Gêneros
A meta inicial é aproximadamente seis estilos. Proposta de trabalho: Metal, Rock/Punk, Samba/Brasileira, Hip-hop, Eletrônica e Jazz/Soul, inicialmente 25 fitas por estilo. Gêneros e distribuição ainda podem mudar. Artistas têm nomes, identidade, discografias e biografias próprias vinculadas à cidade. Quantidade de artistas a definir.

#### Coleção
Fitas obtidas por compra convencional e garimpo entram na coleção permanente. O jogador escolhe seu deck e pode ouvir as músicas encontradas. A coleção reúne até 150 títulos distintos. O roster fechado de combate contém exatamente 20 fitas, escolhidas no inventário antes do duelo. A mão inicial é de 5 fitas. Nenhuma alteração no roster durante o combate. Cada título tem tiragem física conforme raridade. Separar o título da faixa musical do exemplar físico individual. Como hipótese, permitir somente uma cópia do mesmo título por roster. A política de duplicatas no roster será testada. A hipótese anterior de lados A/B e múltiplas músicas foi adiada. Uma faixa por fita é o escopo inicial.

#### Duração e slots ativos
Duração própria de cada fita: 1, 2, 3, 4, 5 ou mais turnos, influenciada pelo estilo musical. Ao inserir a fita, pagar seu custo de energia uma vez. Ela começa a atacar e defender na rodada da inserção. Enquanto toca, ocupa um dos três slots do Walkman especial e seus atributos permanecem disponíveis nas rodadas seguintes até a duração acabar. Proposta de fluxo: decrementar duração após a resolução de cada rodada, ejetar ao chegar a zero. Duração tática é separada da duração em segundos da música. A distribuição das durações por estilo e regras de substituição antecipada são pontos de balanceamento.

#### Aquisição
Só há pagamento em dinheiro fictício por um exemplar autorizado. Common, algumas Uncommon e uma lista curta de Rare podem ser vendidas. Demais Rare, todas as Epic e Legendary exigem uma batalha vencida pelo exemplar. O garimpo fornece o encontro. Proibir trocas, presentes de fitas, permutas em grupo, contrapropostas e compras pelo Papo. Todo mundo segue os mesmos canais. A 001/005 é reservada ao duelo presencial da campanha.

#### Capas e encartes no acervo
Cada fita tem sua capa. No acervo, o rótulo dá lugar à capa enquanto a faixa toca. A arte também aparece ampliada no encarte. Ao parar, o acervo volta a mostrar o cassete. A rua, o rádio e o duelo continuam usando a identificação pelas fitas.

A opção Explorar banda abre a ficha do artista, com o bairro de origem em São Paulo, o ano de formação, o estilo, os integrantes, suas funções, uma história da gravação e a discografia com a faixa atual em destaque. Os artistas solo têm a equipe que participou da gravação. É possível voltar sem interromper a música, mudar de artista pelas setas e ouvir a fita pela própria ficha. As 26 fitas do protótipo têm capas e fichas individuais.

#### Discografias e formações na Sprint 5
Cada ficha mostra de 1 a 7 integrantes e de 1 a 12 álbuns. O sorteio é feito ao preparar o catálogo. Ao trocar de tela, fechar o jogo ou consultar a ficha em outro dispositivo, a história do mesmo artista permanece igual. O ano da estreia, a ordem dos discos e os nomes mencionados na biografia são preservados.

A fita representa exatamente um dos lançamentos, destacado em verde. A posição varia ao longo da carreira. Aço e Chuva é o quarto de sete álbuns do Motor de Vênus. O lançamento da Roda da Treze ocupa a décima posição entre doze álbuns. DJ Brisa Sul tem uma ficha solo com um álbum. Esses álbuns dão contexto aos 26 títulos jogáveis. A meta do catálogo completo continua em 150 fitas.

---

Cards vinculados · 78, 80, 81, 82, 104, 105, 109, 111, 118, 124, 248, 249, 252

</details>

<details>
<summary><strong>Combate por turnos</strong></summary>

Gameplay · Em teste · 2026-12-17

Conceito: Life sim com deck builder de desafios entre colecionadores de São Paulo. Um Walkman especial de três slots reproduz até três fitas simultaneamente, com duração própria e interação de ataque e defesa. Disputar combates com entradas de moeda fictícia para ganhar ou perder dinheiro e reputação, com elegibilidade por nível.

#### Regras confirmadas
- Roster fechado de 20 fitas selecionado antes da batalha.
- Ambos iniciam com 5 fitas na mão.
- Ambos recebem 2 pontos de energia a cada rodada. Energia não utilizada acumula para a rodada seguinte, sem teto definido.
- Cada fita possui ataque, defesa, custo de energia, duração de 1, 2, 3, 4, 5 ou mais turnos (dependendo do estilo) e poder opcional.
- Cada Walkman especial comporta até 3 fitas tocando ao mesmo tempo. Inserir paga custo de energia. A fita começa a tocar, atacar e defender na rodada em que entra.
- Enquanto uma fita toca, seus atributos de ataque e defesa continuam ativos durante as rodadas de sua duração. Se o rival não tiver defesa ativa, o ataque atinge diretamente seu PV.
- As músicas ativas tocam simultaneamente, produzindo cacofonia intencional. A duração tática em turnos é independente da duração do arquivo de áudio.
- PV base 50, com faixa de 45 a 55, derivado da defesa média das 20 fitas do roster (aprovado). Usar como referência PV = 50 + clamp(round((D − 4) × 5), −5, 5). D é média da defesa impressa. Calibrar valores e arredondamento após atributos finais.
- Cada duelista deposita uma entrada igual de moeda fictícia do jogo. O vencedor recebe o pote total e ganha reputação. O perdedor perde a entrada e reputação. O rival também é um colecionador.

#### Resolução proposta para protótipo
1. Ambos recebem +2 energia, somada ao saldo anterior. Mão inicial de 5. Compra de 1 fita por rodada a partir da segunda é hipótese.
2. Cada lado escolhe fitas que consegue pagar e tem slot disponível. Pode passar e guardar energia. Cada inserção paga uma vez.
3. As fitas já ativas continuam tocando, e as recém-inseridas já entram na resolução da rodada. Somar ataques e defesas ativas de cada lado (após poderes, se aplicáveis).
4. Regra aprovada: dano a cada colecionador = max(0, ataque total do outro − sua defesa total). A ordem de escolha e o momento da resolução simultânea depois das escolhas continuam como proposta de teste. Não ter fita ativa implica zero defesa básica nessa resolução. Poderes podem alterar o cálculo.
5. Decrementar a duração de todas as fitas ativas em 1 após a resolução, liberar slot e encaminhar fita vencida à área de descarte. Fita de duração 1 participa da rodada de inserção, e fita de duração 3 participa de três rodadas. Não cobrar energia adicional enquanto toca.
6. Se vitória/derrota não ocorreu, conservar energia restante e iniciar a próxima rodada. Decidir regra de empate e ganho de recompensas.

#### Exemplo aprovado pelo usuário
Rodada 1: cada lado tem 2 de energia e 5 fitas na mão. O protagonista toca uma fita de custo 1, sobra 1. Rival não tem fita jogável e conserva 2. A fita do protagonista ataca diretamente o PV adversário porque o rival não possui fita defensiva ativa. Rodada 2: o protagonista começa com 3 de energia (1 + 2). Rival com 4 (2 + 2). Se a fita do protagonista tiver duração maior que 1, ela continua ativa e ataca/defende na rodada 2 sem novo custo, ocupando um slot. Exemplo hipotético de atributos: ataque 4, defesa 2, duração 3: causa 4 de dano no primeiro turno a rival sem defesa e permanece por mais dois turnos.

#### Pontos a validar
Ordem de escolha simultânea ou alternada, visibilidade da intenção inimiga, resolução simultânea, gatilhos e duração dos poderes (a soma de ataque menos defesa está confirmada), arredondamento de PV, compra e descarte/reciclagem, substituição antecipada de fita ativa, limite de mão e interação de poderes durante múltiplos turnos. Definir gatilhos de poderes (inserção, rodada ativa, eventos ou expiração) e prevenir loops. Misturar as três músicas ativas do jogador. Escutar também as três do adversário ou usar mix separado ainda está em aberto.

#### Entrada e reputação
Exemplo aprovado: entrada R$10 fictícios por lado. Pote R$20, vencedor recupera sua entrada e ganha R$10 líquido, perdedor perde R$10. A reputação determina níveis e quem pode ser desafiado. Quanto maior a reputação, maior valor mínimo. Candidatos de balanceamento: 7 níveis, desafio com diferença máxima de 1 nível, entrada mínima do nível mais alto, R$20 a R$2.000 por lado, e duelo introdutório de R$10. Valores, empates, cancelamento e deltas ainda a definir. Reservar entradas atomicamente, não duplicar dinheiro, não deixar saldo negativo. NPCs duelam entre si no motor de combate sem renderização (ou modelo calibrado) e seguem as mesmas regras.

#### Validação na Sprint 4
O primeiro duelo nasce de um encontro na rua. Thomas Mendes, o colecionador C056 da Paulista, fica no vão do MASP ao lado do banco. Aproxime-se e interaja ou toque nele. É possível recusar, revisar o acervo ou escolher entre um duelo guiado e outro livre. A exploração e o relógio ficam em pausa durante a batalha. O retorno mantém a etapa da missão Lado B e a seleção de 20 fitas.

No guia, Baile 404 custa 1 de energia, tem 4 de ataque, 3 de defesa e dura 3 rodadas. O jogador usa apenas essa fita. A mão preparada de Thomas tem custo mínimo 3, então ele passa e sofre 4 de dano. O saldo de 1 do protagonista vira 3 ao receber mais 2. O saldo de 2 de Thomas vira 4. A fita continua por duas rodadas sem outro pagamento. Se ela estiver na reserva, o jogador pode incluí-la no roster ou escolher o duelo livre.

Para testar na v0.4.0, a mão livre é sorteada e cada lado compra uma fita por rodada a partir da segunda. O descarte é reembaralhado quando a pilha acaba. O resumo aparece antes da ejeção e mostra dano, energia e duração. As escolhas são resolvidas simultaneamente. Se ambos chegarem a zero PV na mesma rodada, há empate. O botão de áudio alterna entre o Walkman do jogador, ambos e silêncio. Esta partida é de treino. Dinheiro, reputação e efeitos dos poderes ficam para etapas posteriores.

#### Leitura da mesa na Sprint 5
Thomas fica na faixa de cima, o jogador na de baixo e a mão na base da tela. Cada Walkman mostra três posições, os PV e a energia disponível. As fitas em reprodução têm uma barra de duração e indicam quantas rodadas ainda contam, incluindo a atual.

Selecione uma fita com um clique, as setas ou as teclas de 1 a 5. Confira o custo pago uma vez, o ataque, a defesa e a duração. A previsão mostra a energia que sobraria, os novos totais e o dano com as fitas já visíveis. A resposta do rival pode mudar o resultado. F abre a ficha sem efetuar a jogada. Um clique em uma fita ativa permite consultar também as fitas de Thomas. Confirme com E e encerre a rodada com Espaço. O resumo mostra o dano recebido por cada lado e o saldo para o próximo turno.

#### Encaixe e energia na versão 0.7.0
Quando uma fita entra em jogo, ela desliza até o compartimento e a tampa se fecha. As fitas de Thomas entram pela parte de cima da tela. A animação acompanha o estado dos dois aparelhos e conserva o cálculo simultâneo de dano.

Se a energia disponível for menor que o custo de uma fita, a opção escurece e informa quanto falta. A ficha continua acessível com F. A mão recupera o brilho conforme a energia volta. Para testar, toque Baile 404 no guia, encerre a primeira rodada e acompanhe a resposta de Thomas na segunda. Ajustes permite reduzir o movimento.

---

Cards vinculados · 29, 30, 31, 37, 38, 44, 79, 83, 106, 109, 116, 117, 120, 250, 251

</details>

<details>
<summary><strong>Dez poderes especiais</strong></summary>

Gameplay · Em teste · 2026-12-17

Aprovado: os poderes são componentes reutilizáveis, com nomes em inglês, disponíveis em diferentes fitas e gêneros. Cada uma das 110 fitas especiais recebe um poder. As 40 básicas ficam sem efeito especial.

#### Catálogo de efeitos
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

#### Intensidade: cinco níveis candidatos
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

#### Adaptação ao novo Walkman de três slots
As regras de 16/12/2026 mantêm os 10 poderes reutilizáveis e acrescentam fitas com duração de vários turnos e três slots ativos simultâneos. Os efeitos podem disparar ao inserir, durante uma rodada ativa, ao receber/causar dano ou ao expirar. Classificar explicitamente cada efeito e testar empilhamento, efeito recorrente e duração, para que os poderes acompanhem a permanência da fita sem criar loops. Os gatilhos específicos continuam em teste.

#### Teste dos poderes nas versões 0.8.0 e 0.9.0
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

</details>

<details>
<summary><strong>Distribuição binomial e raridade</strong></summary>

Gameplay · Em teste · 2026-12-16

Decisão confirmada em 16/12/2026: a distribuição nominal dos poderes especiais usa somente as 110 fitas especiais. As 40 básicas ficam fora dessa contagem. A curva deve apoiar variedade, colecionismo e raridade, com parâmetros ajustáveis por testes.

#### Frequência nominal dos dez poderes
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

#### Raridade do catálogo completo
Proposta independente para as 150 fitas: Binomial(n=4, p=0,25), com inteiros pelos maiores restos. Esta raridade pode combinar ataque, defesa, custo, intensidade e escassez do efeito.

| Raridade | Fitas (proposta) |
| Common | 47 |
| Uncommon | 63 |
| Rare | 32 |
| Epic | 7 |
| Legendary | 1 |
| Total | 150 |

Ainda falta cruzar os dois eixos: matriz de 40 básicas + 110 especiais por cinco raridades, distribuição por gênero e poder, e valor de cada fita. Fitas básicas podem ser raras por seus atributos. Uma especial de baixo nível pode ser comum. Frequência nominal de um tipo de poder não é a taxa de encontrá-lo em uma loja/recompensa. Calibrar taxas de obtenção à parte, evitando raridade automaticamente superior em todo combate.

#### Critérios do catálogo
- Exatamente 150 IDs únicos e 150 faixas.
- 40 fitas com poder ausente e 110 com exatamente um poder válido.
- Soma dos dez poderes = 110.
- Soma das cinco raridades = 150.
- Validar força/custo, diversidade de decks e ausência de estratégias infinitas.

#### Tiragem por raridade
Decisão: cada título possui tiragem própria, baseada na sua raridade. Tiragens aprovadas como referência inicial: Common 200, Uncommon 150, Rare 75, Epic 25, Legendary 5 por título.
| Raridade | Títulos | Tiragem por título | Exemplares no mundo |
| Common | 47 | 200 | 9.400 |
| Uncommon | 63 | 150 | 9.450 |
| Rare | 32 | 75 | 2.400 |
| Epic | 7 | 25 | 175 |
| Legendary | 1 | 5 | 5 |
| Total | 150 | · | 21.430 |
Título e exemplar serão entidades diferentes. O poder e a faixa pertencem ao título. A propriedade pertence ao exemplar. A tiragem é finita no mundo, com inventários consistentes entre NPCs, lojas e recompensas. A geração procedural de NPCs não cria cópias além da tiragem.

#### Exemplares destinados aos rivais
375 colecionadores × 20 = 7.500 exemplares nos rosters (aprox. 35% dos 21.430). Reserva = 13.930 exemplares. Alocação interna candidata, proporcional ao estoque por raridade, arredondada para manter as somas e preservar três Legendary fora dos rosters:
| Raridade | Nos rosters | Reserva |
| Common | 3.290 | 6.110 |
| Uncommon | 3.307 | 6.143 |
| Rare | 840 | 1.560 |
| Epic | 61 | 114 |
| Legendary | 2 | 3 |
| Total | 7.500 | 13.930 |
Essa matriz por raridade é hipótese, ainda não fixada pelo usuário. Distribuição dos 375 colecionadores por região, número total de adversários e exemplares nos rosters foram aprovados. Títulos/obtenção específicos devem respeitar os canais de compra e garimpo e regras de acesso. Duração em turnos passa a compor atributos e balanceamento.

#### Distribuição de economia e reputação dos NPCs
Além da distribuição de tiragens, iniciar/reproduzir dinheiro e reputação dos 375 rivais por curvas binomiais. Ver artigo 'Simulação econômica dos colecionadores'. A distribuição inicial não será repartida novamente a cada carregamento, pois os atributos mudam por ações do jogador e dos NPCs. A matriz de exemplares representa o estado inicial. NPCs podem adquirir Rare, Epic e Legendary por garimpo e alterar seus rosters. Toda aquisição Epic/Legendary deve aparecer na Sintoniza.

---

Cards vinculados · 111, 114, 115, 118, 119, 125

</details>

<details>
<summary><strong>Colecionadores, tiragens e economia da cidade</strong></summary>

Gameplay · Em teste · 2026-12-16

O protagonista explora São Paulo e desafia outros colecionadores que possuem rosters fechados de 20 fitas. Vencer dá dinheiro e reputação. Cada rival possui identidade, gosto musical, PV derivado do roster e estado persistente. O Arquivista é um dos dois Ícones iniciais.

#### Escala confirmada
Os 150 títulos somam 21.430 exemplares. A conta é 47×200 + 63×150 + 32×75 + 7×25 + 1×5. Capacidade teórica de 1.071 rosters se toda tiragem fosse destinada a eles, com 10 cópias restantes. Os 375 rivais mantêm 20 exemplares por roster, totalizando 7.500 (aprox. 35%). Reserva 13.930 para jogador, lojas, coleções fora de roster e recompensas. As porcentagens são arredondadas. A contagem de exemplares é exata. Garantir caminho de aquisição viável dos 150 títulos.

| Região | Colecionadores |
| Higienópolis-Mackenzie | 50 |
| Paulista | 65 |
| Oscar Freire | 45 |
| Fradique Coutinho | 50 |
| Faria Lima | 60 |
| Pinheiros | 60 |
| Butantã | 45 |
| Total | 375 |

#### Alocação de exemplares por raridade (proposta para teste)
| Raridade | Nos rosters | Reserva |
| Common | 3.290 | 6.110 |
| Uncommon | 3.307 | 6.143 |
| Rare | 840 | 1.560 |
| Epic | 61 | 114 |
| Legendary | 2 | 3 |
| Total | 7.500 | 13.930 |

Exemplares numerados e propriedades persistentes. Na alocação candidata, dois dos cinco exemplares Legendary podem pertencer a rivais, três ficam em reserva para oportunidades especiais. A alocação por raridade ainda não foi aprovada. Não gerar cópias adicionais por encontro ou respawn. Rivais podem possuir acervos fora de seu roster se respeitarem a reserva.

#### Aquisição
Só há pagamento em dinheiro fictício por um exemplar autorizado. Common, algumas Uncommon e uma lista curta de Rare podem ser vendidas. Demais Rare, todas as Epic e Legendary exigem uma batalha vencida pelo exemplar. O garimpo fornece o encontro. Proibir trocas, presentes de fitas, permutas em grupo, contrapropostas e compras pelo Papo. Todo mundo segue os mesmos canais. A 001/005 é reservada ao duelo presencial da campanha.

#### Serial protegido
A distribuição de teste coloca a 001 com o Arquivista, outra cópia em um roster rival e três em reserva para desafios. Cada aquisição especial vem de um duelo. A edição seguinte da Sintoniza publica a mudança de titular.

---

Cards vinculados · 118, 119, 124, 125, 126, 131

</details>

<details>
<summary><strong>Simulação econômica dos colecionadores</strong></summary>

Gameplay · Em teste · 2026-12-16

#### Regra confirmada
375 rivais persistentes, com distribuição binomial inicial de dinheiro e reputação, capaz de mudar ao longo do tempo. Cada duelo usa exclusivamente dinheiro fictício dentro do jogo: os dois depositam o mesmo valor, o vencedor recebe a soma, o perdedor perde sua entrada. Vencer aumenta reputação. Perder reduz reputação. Reputação controla elegibilidade dos adversários e entrada mínima. NPCs duelam entre si e só negociam títulos autorizados por dinheiro. Toda aquisição Epic ou Legendary exige vitória em batalha. Cada aquisição de Epic ou Legendary entra na Sintoniza.

#### Proposta inicial: distribuição de reputação
Para garantir presença de todos os níveis, reservar 1 colecionador em cada um dos sete níveis e repartir os 368 restantes segundo Binomial(n=6, p=0,35), com método dos maiores restos. A distribuição proposta aparece na tabela.
| Nível | Colecionadores | Reputação | Entrada mínima por jogador |
| Novato | 29 | 0–99 | R$20 |
| Amador | 91 | 100–249 | R$50 |
| Entusiasta | 122 | 250–499 | R$100 |
| Veterano | 87 | 500–899 | R$200 |
| Especialista | 36 | 900–1499 | R$500 |
| Mestre | 8 | 1500–2499 | R$1000 |
| Ícone | 2 | 2500+ | R$2000 |
| Total | 375 | | |
Sortear reputação inicial individual dentro da faixa de nível, com seed persistente. Faixa superior inicial sugerida 2500–3000. Parâmetros iniciais para testar. O Arquivista tem piso de Ícone e mantém a reserva do duelo. Exemplo introdutório de R$10 cada lado pode ser permitido por tutorial.

#### Proposta inicial: dinheiro
Distribuir fator de liquidez por Binomial(n=4, p=0,5) mais 2. Multiplicar pela entrada mínima do nível inicial. Total aproximado por fator, arredondado para 375:
| Fator | NPCs |
| 2× | 23 |
| 3× | 94 |
| 4× | 141 |
| 5× | 94 |
| 6× | 23 |
| Total | 375 |
Permutar os fatores de forma determinística e supervisionar a matriz cruzada, para que reputação e dinheiro se correlacionem sem serem iguais. Exemplo: um Amador pode ter R$100–300 fictícios. Um Ícone, R$4000–12000. Esses são saldos iniciais. Dinheiro muda e pode ficar insuficiente para desafiar.

#### Regras candidatas de desafio
Permitir mesmo nível e um nível imediatamente acima ou abaixo. Mínimo por lado é o mínimo do maior nível entre os dois. Verificar saldo de ambos e reservar valor. Exemplo 10 + 10 = 20 brutos. Vencedor tem lucro 10 e perdedor perda 10. Empate/cancelamento devolve as entradas (proposta). Valores acima do mínimo, recusa e regras de revanche a definir. Pontos de reputação: hipótese +10 vencedor/−5 perdedor contra rival de mesmo nível. Ajuste pela diferença de nível e trava antifarming, com reputação nunca abaixo de zero. Todos os números ainda a calibrar.

#### Simulação de vida
Agendar encontros NPC x NPC usando relógio do jogo, disponibilidade, localização, reputação e saldo. Mesmo engine de deck builder, em modo sem renderização, ou resolução rápida calibrada pelo engine. Respeitar 20 fitas, 3 slots, PV, energia e dano aprovados. Registrar ID do duelo, participantes, horário, entradas, resultado e deltas de reputação. Transferir o pote sem criar moeda. Em empate devolver. Prosseguir em regiões descarregadas por eventos/filas, com estado persistente e deduplicação. Recalcular nível após resultados, não reinicializar distribuição.

#### Economia e estoque
NPCs utilizam dinheiro e reputação para aquisição de fitas por canais autorizados de compra e garimpo. Compras transferem saldo e propriedade de exemplar único. Garantir liquidez com possíveis fontes de rendimento do cotidiano (a definir). Compras de itens, roupas e ingressos direcionam dinheiro a vendedores. Evitar insolvência permanente, acumulação sem limite e ciclos abusivos. A Sintoniza publica cada aquisição Epic/Legendary às 6h, a partir de registros de transação, preservando tiragem, histórico e pistas. Sem apostas de dinheiro real e sem conversão da moeda em valor real.

#### Validação
Testar simulações de 7, 30 e 90 dias de jogo: distribuição de níveis, dinheiro, número de duelos, exemplares por titular, famílias de rosters, acesso do jogador às raridades, eventos da Sintoniza, concentração de riqueza e desempenho. Não fixar frequência, valores ou modelo de probabilidade sem testes.

---

Cards vinculados · 119, 120, 125, 126, 149, 151

</details>

<details>
<summary><strong>Personagem, reputação e acesso</strong></summary>

Gameplay · Definido · 2026-12-16

Criar o filho adulto com aparência, nome e preferências. Roupas e acessórios são cosméticos. Com dinheiro, pagar alimentação, transporte, moradia, ingressos, bicos que exigem material, itens e fitas permitidas. Caminhar, voltar ao pai e obter a primeira vaga permanecem gratuitos. A participação em bicos é opcional.
 
#### Quem aceita conversar
Regra inicial de teste. Cada pessoa declara uma reputação mínima. Por padrão, um colecionador aceita a partir do nível imediatamente inferior ao seu, um comerciante segue a licença do local e um contato de história segue os marcos da campanha. Conferir antes de abrir conversa, mensagem privada, venda ou convite. O acesso público à rua nunca exige reputação. Mandar mensagem em grupo não contorna limites. Se faltar prestígio, exibir o nível e uma atividade alcançável. Um compromisso aceito mantém canal de serviço para entrega.
 
#### Desafio
A conversa pode exigir reputação. Duelos conferem ainda a diferença de no máximo um nível e o saldo dos dois. Em vendas, dinheiro e reputação são necessários simultaneamente. Shows e bastidores também podem pedir credencial ou ingresso. Amizade, confiança e atração têm suas próprias escalas.
 
#### Aquisição
Só há pagamento em dinheiro fictício por um exemplar autorizado. Common, algumas Uncommon e uma lista curta de Rare podem ser vendidas. Demais Rare, todas as Epic e Legendary exigem uma batalha vencida pelo exemplar. O garimpo fornece o encontro. Proibir trocas, presentes de fitas, permutas em grupo, contrapropostas e compras pelo Papo. Todo mundo segue os mesmos canais. A 001/005 é reservada ao duelo presencial da campanha.

---

Cards vinculados · 121, 122, 123, 124, 147

</details>

### Áudio

<details>
<summary><strong>Produção musical e toca-fitas</strong></summary>

Áudio · Definido · 2026-12-16

Cada uma das 150 fitas terá uma música original de artista fictício. O jogador pode ouvir a faixa pelo toca-fitas no inventário, inclusive fora dos combates.

#### Pipeline de produção
Investigar modelos de geração musical disponíveis no Hugging Face ou GitHub, incluindo ACE-Step como candidato. Suno fica como alternativa, sem decisão de assinatura. Comparar tempo e hardware, custo por faixa, diversidade, qualidade e licenças antes de selecionar. Baixa fidelidade é aceitável e coerente com a estética do jogo, usando filtragem, saturação, leve instabilidade e ruído de fita com cuidado para preservar a música.

#### Gestão
Guardar metadados, versões e proveniência da produção de cada faixa, verificar licença do modelo, dos pesos e das saídas para distribuição. Otimizar codec, duração, volume e carregamento de arquivos. Custo e tempo de geração ainda precisam de benchmark.

#### Escopo inicial e futuro
Tocar, pausar, parar e trocar fita no inventário. Playlists de exploração ficam para fases futuras. Durante a batalha, o Walkman especial deve reproduzir até 3 músicas ao mesmo tempo, correspondentes às fitas atualmente ativas. O caos musical, inclusive entre estilos contrastantes, é parte deliberada da identidade sonora. Inserir uma fita inicia seu áudio. Quando sua duração tática termina, o áudio cessa. Testar segmentos/loops, transições, nível de volume por faixa, prevenção de clipping e controles de acessibilidade. A duração em turnos é independente da duração real do arquivo. Ainda precisamos definir se o áudio do oponente também participa simultaneamente (até 6 faixas) ou se terá um mix separado.

---

Cards vinculados · 4, 48, 49, 63, 86, 102, 103, 104, 105, 106, 107, 108

</details>

### Celular

<details>
<summary><strong>Sintoniza · a edição das 6h</strong></summary>

Celular · Definido · 2026-12-17

Assinatura gratuita no celular. Uma edição diária às 6h reúne o que aconteceu desde o fechamento anterior e o que está programado. A primeira ação de cada anúncio com endereço é “Ver no mapa”. Ela abre o destino com o pin certo e destaca a rota. O jogador pode consultar o local, iniciar um Papo, candidatar-se ou agendar a visita. Chegar ao local dá continuidade ao trabalho, duelo ou evento.
 
#### Onze seções
| Seção | Conteúdo por edição |
| Capa | 1 fato de maior relevância |
| Classificados | 5 a 12 vagas de 1 a 7 dias |
| Imóveis | 3 a 8 unidades disponíveis |
| Vitrine | 5 a 10 ofertas autorizadas |
| Garimpo | 1 a 3 pistas para oportunidades |
| Agenda cultural | 3 a 6 shows ou atividades |
| Circuito | 3 a 8 colecionadores e desafios |
| Negócios | Aberturas e encerramentos registrados |
| Mercado musical | Até 5 variações de preço |
| Exclusivas | Todas as aquisições Epic e Legendary |
| Histórias de SP | 1 a 3 relatos de bairro |
As quantidades são metas de teste. Uma seção pode ficar vazia se faltar conteúdo válido. Ofertas vencidas são sinalizadas. Um endereço que mudou de ocupante preserva a notícia antiga e mostra o contato atualizado.
 
#### Especial semanal
| Dia | Destaque |
| Segunda | Trampo da semana, contratos longos |
| Terça | Portas abertas, memória dos comércios |
| Quarta | Top 375, ranking dos colecionadores |
| Quinta | Caçadores de raridades, pistas |
| Sexta | Amplifica, agenda dos shows |
| Sábado | Rolê em SP, feiras e encontros |
| Domingo | Rebobina, retrospectiva |
 
#### Registro
Guardar sete edições na tela. Atribuir uma chave única para cada transferência efetivada. Todo ganho Epic e Legendary por NPC ou jogador entra na primeira edição após o fato, com data, local, serial, título e novo titular. Os eventos que chegam após o fechamento entram na edição seguinte. O estoque inicial não conta como aquisição. Nunca perder uma exclusiva por limite de vagas. Arquivar a edição mantém compromissos, manchetes investigativas e proveniência acessíveis em Pendências e Acervo.

#### Resenha da edição
Em toda edição diária da Sintoniza, inclusive no domingo, haverá uma resenha de uma das 150 fitas previstas para a cidade. A seção convive com a pauta de cada dia da semana. A resenha identifica artista, álbum, estilo e um detalhe da gravação que mereça uma segunda escuta. Termina com uma dica de duelo. Se a fita já estiver na coleção, o leitor poderá abrir o encarte no acervo.

No backlog, o MF-253 propõe uma rotação sem repetição até esgotar os títulos disponíveis. A seleção fica vinculada à edição. Abrir de novo o mesmo número mantém a resenha original.

#### Classificados jogáveis na Sprint 6
A versão 0.6.0 oferece uma vaga por edição. J abre a Sintoniza. Na segunda-feira, Beatriz procura ajuda com uma caixa de demos no Giro 33. Na terça, a Cida quer organizar os fanzines da banca. A semana tem sete anúncios em rotação, com destinos no sebo, na banca e no vão do MASP.

O relógio da cidade fica parado durante a leitura. Às 6h, a vaga da edição anterior vence. Use Antes e Depois para consultar as últimas sete edições disponíveis. Uma vaga que você já marcou continua acessível pelo histórico de Pendências. A visita termina com a confirmação no local. Contratação, pagamento e a resenha diária do MF-253 continuam no backlog.

#### Uma caixa de demos na versão 0.7.0
Nas segundas-feiras do jogo, a partir das 6h, a Bia pede ajuda para separar três fitas por gênero. O ponto de encontro fica no balcão do Giro 33. Se o jogador ler o anúncio e for à banca, a Cida oferece o caminho até a Bia. Também é possível marcar a vaga no mapa e seguir direto.

No balcão, escolha Concluir visita e depois Separar as demos. A Bia pede metal, eletrônica e samba. Um erro permite tentar de novo. Ao terminar, a confirmação fica na mesma nota em Pendências. A tarefa é de teste e ainda não paga salário. As outras vagas desta versão terminam na confirmação da visita.

---

Cards vinculados · 113, 129, 130, 131, 139, 127, 253

</details>

<details>
<summary><strong>Celular, apps e mapa com pins</strong></summary>

Celular · Definido · 2026-12-17

Cada função abre um aplicativo próprio. O botão voltar restaura a posição de leitura. O mapa conserva a rota ativa ao fechar o celular.
 
| Aplicativo | Para que serve |
| Papo | Mensagens verdes, convites e grupo pessoal Pendências |
| Sintoniza | Ler a edição e localizar anúncios |
| Agenda | Horários, lembretes e conflitos |
| Mapa | Destinos, pins, regiões e estações |
| Carteira | Receitas, gastos, aluguel e recibos |
| Acervo | Títulos, rosters, escuta e seriais |
| Contatos | Acesso, vínculos e histórico de pessoas |
| Galeria | Fotos da cidade, recibos históricos e pistas visuais |
| Configurações | Áudio, controles, tamanho de texto e movimento reduzido |
 
#### Ver no mapa
O toque abre a coordenada transitável da entrada válida. Cada pin guarda ID da origem, tipo, destino, prazo e próximo passo. Exibir distância, estação de acesso, horário e exigências. “Seguir” seleciona a rota. Marcar novamente reutiliza o pin, agrupar destinos sobrepostos e permitir filtrar ou remover. Se o destino estiver longe, guiar até o metrô e retomar no desembarque. Uma porta trancada indica o motivo sem consumir a ação.
 
| Forma do pin | Uso |
| Cassete dourada | Campanha |
| Balão violeta | História fixa |
| Raio azul | Pedido procedural |
| Maleta âmbar | Bico |
| Chave verde | Imóvel |
| Nota rosa | Show ou encontro |
| Duas fitas vermelhas | Duelo |
| Lupa turquesa | Comércio ou garimpo |
| M amarelo | Estação |
Combinar cor, ícone e rótulo de texto. Validar disponibilidade ao chegar. Fechamento, mudança de titular ou vencimento recalculam o próximo passo. Pins concluídos saem da rota e ficam no histórico.

#### Trajeto da vaga na Sprint 6
Abra a Sintoniza com J e escolha Ver no mapa. A maleta âmbar marca a entrada do local e o ponto verde indica sua posição na Paulista ou a saída do prédio. A nota aparece em Pendências assim que você abre o mapa. Voltar e marcar novamente preserva a mesma nota.

Seguir a pé conduz o personagem até a vaga. Ao entrar no Giro 33, a maleta passa para o balcão. Para interromper a caminhada, use as setas ou toque no piso. Toque no objetivo no alto à direita para retomar a rota. Ao concluir a visita ou vencer o prazo, o objetivo de Lado B reaparece.

#### O celular na versão 0.7.0
Na rua, no apartamento e no sebo, toque no aparelho no canto inferior esquerdo ou use Z. No controle, use B na rua. As setas escolhem um aplicativo, E ou A abre e Esc ou B volta. O relógio para enquanto o celular está aberto.

A tela reúne Papo, Sintoniza, Acervo, Galeria, Mapa, Agenda, Contatos, Carteira e Ajustes. Pendências tem um atalho na base do aparelho. A Agenda mostra a vaga da edição e o horário da TV. Contatos identifica Bia, Cida e Thomas. A Carteira resume as visitas e os resultados do treino. Em Ajustes, o jogador pode silenciar o som e reduzir o movimento das fitas.

---

Cards vinculados · 2, 32, 34, 35, 36, 41, 45, 129, 150, 46

</details>

<details>
<summary><strong>Papo · conversas, grupos e Pendências</strong></summary>

Celular · Definido · 2026-12-17

Mensageiro verde com conversas individuais, grupos permanentes e grupos temporários. Uma árvore de assunto é compartilhada com o diálogo presencial. Os mesmos contatos reagem a escolhas feitas nos dois canais. Mensagens chegam de acordo com o expediente e o conhecimento de cada NPC.
 
#### Pendências é um grupo só seu
Fixado no topo, contém somente o protagonista. Aceita notas livres, fotos, mensagens encaminhadas e registros automáticos de campanha, histórias fixas, pedidos, bicos e rolês. Cada nota de missão se atualiza no lugar com objetivo atual, pin, prazo, origem e situação. Permitir fixar, buscar, riscar e reabrir a conversa de origem. Apagar uma nota livre não cancela um contrato. Quando o grupo de origem fechar, o trecho relevante permanece legível.
 
#### Grupos procedurais
Usar uma chave de finalidade e entidade. Um grupo de bairro une moradores interessados, um de gênero reúne colecionadores ativos, um de bico reúne trabalhadores daquele contrato e um de show reúne convidados confirmados. Entrada por convite aceito ou vínculo ativo. Ao terminar o evento, publicar o resultado e arquivar o grupo temporário. Unificar eventos repetidos e impedir duplicar participantes. Um grupo permanente pode mudar de membros e de assunto. A entrada no grupo não dá acesso a conversas privadas bloqueadas.
 
#### Exemplo de conversa
Marcelo pergunta se você lembra da foto da banda. Ele encontrou um cliente que reconheceu a guitarra. “Manda o endereço” cria o pin da feira. “Bora comigo?” consulta amizade e Agenda. “Quem era?” pede outra pista. Uma resposta presencial posterior reconhece o que já foi lido e mantém apenas um objetivo ativo.

#### Primeiro contato jogável na Sprint 5
C abre a conversa com Thomas Mendes, o colecionador do vão do MASP. A hora vem do relógio do jogo e a primeira mensagem acompanha o ponto da missão Lado B. Responda com 1 ou 2, por toque ou com o direcional e A. Ao reabrir a conversa, Thomas se lembra da escolha entre Aço e Chuva e Chão de Sol. A fala no encontro também acompanha a preferência.

Aceitar o convite inicia o caminho até o banco. Lá, escolha o duelo guiado ou o livre. Recusar mantém o contato aberto. A partida terminada acrescenta o resultado, a rodada e os PV ao histórico. A desistência não conta como partida concluída. Quem aceitou pelo celular retorna à conversa. Quem abordou Thomas na rua volta ao mapa.

O teste guarda no dispositivo a preferência, a etapa, o contador de duelos e as 48 mensagens mais recentes, quando há armazenamento local disponível. Outros grupos e contatos adicionais seguem planejados.

#### Pendências na Sprint 6
G abre o grupo privado. Outra opção é entrar no Papo com C e tocar em Pendências no cabeçalho. A vaga marcada na Sintoniza ganha uma única nota com origem, data, endereço, horário e prazo. Thomas fica fora desse grupo. Use Ler anúncio para recuperar o texto original.

Ao chegar ao destino, a nota oferece Concluir visita. A confirmação registra a hora e mantém a mensagem no histórico. Vagas vencidas continuam legíveis. O dispositivo guarda as notas e a hora do último registro quando há armazenamento disponível. Os modos Godot e 2D usam arquivos separados. A versão 0.6.0 ainda reinicia a posição, a campanha e a coleção ao reabrir.

#### Retomar na versão 0.7.0
O grupo Pendências tem uma nota fixa para a foto de 1987. Toque nela para consultar o caminho até a banca ou rever a foto. Os anúncios continuam no histórico, cada um com o prazo da sua edição. Em Uma caixa de demos, a resposta da Bia acompanha a conclusão da separação por gênero.

A conversa com Thomas, a escolha anterior e o placar dos duelos encerrados acompanham a gravação da cidade. K salva e R retoma no mesmo dispositivo e modo de jogo.

---

Cards vinculados · 33, 34, 35, 36, 41, 132, 144, 37

</details>

### Relações

<details>
<summary><strong>Diálogo procedural, memória e 36 tons</strong></summary>

Relações · Definido · 2026-12-16

Cada um dos 375 colecionadores nasce com nome, profissão, bairro, rotina, afinidades por gênero, preferências e traços de 0 a 100 para extroversão, simpatia, competitividade, generosidade, curiosidade, humor, ambição, paciência e sensibilidade. Separar humor atual, agenda, saldo, vínculos, acervo e lembranças. Um tom principal e um secundário modulam a escrita.
 
#### Escolher assunto sem gerar texto em tempo real
Filtrar por fatos conhecidos, permissão e validade. Para cada candidato, normalizar os sinais de 0 a 100 e calcular a média ponderada. Personalidade 20%, acontecimentos pessoais 20%, vínculo 15%, memórias partilhadas 15%, bairro 10%, Sintoniza 10%, humor 5% e variação por semente 5%. Descontar 30 se repetiu nas últimas três conversas. Desempatar por ID. Guardar semente de mundo, par, data, fato e índice de conversa. A mesma mensagem reaberta conserva as escolhas.
 
#### Biblioteca de voz
| Família | Seis tons por família |
| Afeto | acolhedor, carinhoso, protetor, atencioso, solidário, gentil |
| Ritmo | lacônico, acelerado, pausado, direto, detalhista, tagarela |
| Humor | irônico, brincalhão, seco, provocador, espirituoso, autodepreciativo |
| Atitude | competitivo, cauteloso, confiante, desconfiado, conciliador, desafiador |
| Memória | nostálgico, contemplativo, saudoso, sonhador, poético, sentimental |
| Curiosidade | técnico, investigativo, entusiasmado, didático, cético, observador |
Cada tom escolhe abertura, frase factual e despedida. Diante do mesmo fechamento, o nostálgico diz “Comprei minha primeira fita ali”. O investigativo pergunta “Quem ficou com as caixas do fundo?”. Validar a informação antes de preencher cada lacuna. O tom não muda titular, preço, data ou recompensa.
 
#### Memória e custo
Carregar árvores compactas por tipo de assunto e reutilizar trechos em SMS, grupo e rua. Processar apenas quem recebe um evento. Armazenar por par as últimas 12 interações comuns e condensar as mais antigas em contadores. Promessas, consentimento, recusa, finais e marcos importantes têm registro próprio. Evitar consultar todos os pares por quadro.
 
#### Da fala à oportunidade
Um fato já conhecido pode gerar pista de garimpo, pedido ou convite. Conferir local em funcionamento, agenda, reputação, estoque e distância. Se houver pelo menos uma solução, oferecer ações. A aceitação cria uma instância por fato, pessoa e objetivo, liga a Pendências e sugere o pin. Revalidar ao chegar. Se o titular mudar, seguir a pista até o novo responsável. Sem solução válida, manter apenas a conversa.

#### Nome e sobrenome dos personagens
Cada NPC tem um primeiro nome e um sobrenome em português do Brasil. A identificação na rua e nas falas usa o nome completo. O próprio personagem pode se apresentar com um apelido. Na banca da Paulista, Aparecida Silveira diz que pode ser chamada de Cida. No Giro 33, Beatriz Pinto se apresenta como Bia.

O gerador usa Faker pt_BR, com uma semente por identificador. O catálogo conserva as combinações entre visitas e versões. O nome exibido pode ser corrigido sem alterar o identificador usado para vínculos, memórias ou acervo.

Na v0.3.0, há 375 nomes próprios de colecionadores distribuídos pelas sete regiões da Linha 4 e mais três personagens fixos. Cinco desses colecionadores aparecem como pedestres na Paulista. Pressione L ou toque em Nomes para ver quem está passando.

---

Cards vinculados · 33, 43, 133, 134, 142, 151, 247

</details>

<details>
<summary><strong>Amizade, presentes e shows</strong></summary>

Relações · Definido · 2026-12-16

Amizade varia de 0 a 1.000 por par, independentemente da reputação pública. Registrar saldo anterior, evento e ganho. Todos os valores abaixo são parâmetros de teste.
 
| Pontos | Vínculo | O que muda |
| 0 a 49 | Desconhecido | Apresentação se houver acesso |
| 50 a 149 | Conhecido | Trocar contato pessoal e SMS |
| 150 a 299 | Colega | Dicas e conversas pessoais |
| 300 a 499 | Amigo | Presentes pessoais e informações |
| 500 a 699 | Amigo próximo | Convite para shows e eventos |
| 700 a 899 | Grande amigo | Histórias pessoais |
| 900 a 1.000 | Melhor amigo | Confiança e falas exclusivas |
 
#### Ações
Conversa presencial +3, SMS +2, afinidade temática +6. Uma pontuação por fato e teto de 12 pontos de conversa ao dia. Um presente pessoal por dia pode valer +10, +20 ou +35 se favorito. Presentes não incluem fitas. Missão +40, evento conjunto +30 ou show favorito +60 em vez de +30. Falta sem aviso custa 25, promessa quebrada custa 50. Registrar uma penalidade por fato. Limitar o saldo ao intervalo.
 
#### Convites
Amizade de 500, acesso, interesse, saldo dos ingressos e agenda livre permitem convidar ou receber convite para um show. Um convite recusado respeitosamente não reduz amizade. Conferir local e horário, criar o grupo, salvar o pin e dar pontos só depois da presença. Oportunidades incluem foto autorizada, conversa no intervalo, minigame de ritmo e credencial de backstage. Contatos se encontram em eventos públicos e se comunicam pelo Papo. Não há visitas de NPCs à residência.

---

Cards vinculados · 135, 136, 152

</details>

<details>
<summary><strong>Romance · regras e estágios</strong></summary>

Relações · Em teste · 2026-12-16

Modelo determinístico de teste para pessoas adultas de quaisquer gêneros. Cada personagem possui interesses, preferências, limites e disponibilidade próprios. Amizade máxima pode permanecer platônica. Confirmar reciprocidade separadamente em cada mudança. Nenhum número substitui uma resposta afirmativa.
 
#### Estado do par
Amizade A, atração T e confiança C variam de 0 a 1.000. T e C têm um valor em cada direção para pares de NPCs. Usar o menor para avançar. Para o protagonista, a declaração do jogador registra o interesse e a pontuação mede a reação do NPC. Compatibilidade K de 0 a 100 é a soma arredondada de 40% afinidade musical, 30% atividades favoritas e 30% sobreposição de rotina. Cada sinal é a porcentagem de itens em comum sobre o total distinto, com conjunto vazio valendo zero. Calcular ao mudar preferências ou rotina e registrar a versão usada.
 
#### Eventos e memória
A e os limites de conversas seguem Amizade. T e C começam em zero. Primeira conversa significativa diária sobre interesse comum soma 10 a T se houver interesse compatível e 8 a C. Cumprir um compromisso social soma 25 a C. Comparecer a um show favorito soma 25 a T. Flertar com resposta positiva soma 20 a T no máximo uma vez ao dia. Um encontro aceito e frequentado soma 35 a T e 30 a C. Falta sem aviso desconta 40 de C. Violação de acordo desconta 100 de C e suspende convites românticos até conversa de reparação. Presentes só afetam A. Limitar cada métrica à escala. Uma chave de evento por par impede receber o mesmo ganho por SMS e presencialmente.
 
#### Avanço por decisão
| Estado de chegada | Exigências cumulativas iniciais | Ação necessária |
| Interesse | A ≥ 150, T ≥ 60, K ≥ 30 | Declarar interesse e receber reciprocidade |
| Paquera | A ≥ 300, T ≥ 120, C ≥ 80 | Aceitar o primeiro flerte |
| Encontros | A ≥ 500, T ≥ 200, C ≥ 150 | Ambos confirmam um show ou evento como encontro |
| Ficantes | A ≥ 550, T ≥ 300, C ≥ 220 | Dois encontros em dias distintos e conversa mútua |
| Namoro | A ≥ 700, T ≥ 450, C ≥ 400 | Quatro encontros, sete dias como ficantes e acordo aceito |
| Estável | A ≥ 850, T ≥ 650, C ≥ 650 | Oito encontros, 28 dias de namoro e confirmação mútua |
| Ex | Uma pessoa encerra o vínculo | Cancelar compromissos românticos futuros e guardar memória |
Avançar uma etapa por confirmação. Os critérios liberam a conversa. Queda de pontos sozinha não muda o rótulo. Aceitar um show entre amigos nunca equivale a aceitar um encontro. Nenhum romance é requisito de campanha.
 
#### Decisão reproduzível
Checar nesta ordem idade adulta, interesse e limites, acordos ativos, acesso e estágio, disponibilidade, ingresso e local. Recusa explícita permanece até a própria pessoa reabrir o assunto. Indisponibilidade de horário oferece a primeira data compatível. Para um convite elegível, calcular S = 0,35 × A/10 + 0,25 × T/10 + 0,25 × C/10 + 0,15 × K. Aceitar se S ≥ 35 e houver interesse confirmado em sair, adiar caso contrário. Sem nova rolagem ao carregar. Guardar o motivo no histórico do teste. NPCs seguem os mesmos critérios de reciprocidade.
 
#### Exemplo reproduzível
A 540, T 240, C 180, K 70. S = 18,9 + 6 + 4,5 + 10,5 = 39,9. Se ambos confirmarem e a agenda estiver livre, o primeiro encontro é marcado. Em um show favorito realizado, A sobe a 600, T a 300 e C a 235 contando compromisso e encontro. O par continua em Encontros até outra data e uma conversa sobre a relação. Com A 499 a opção de convidar ainda não aparece.

---

Cards vinculados · 137, 138, 152, 153

</details>

<details>
<summary><strong>Acordos simultâneos e separações</strong></summary>

Relações · Em teste · 2026-12-16

Manter uma relação por par, inclusive entre NPCs. Não impor limite numérico de parceiros. Cada pessoa escolhe os vínculos e acordos que aceita. As conversas de acordo são privadas e distinguem interesse, disponibilidade e consentimento.
 
| Acordo | Condição |
| Casual | Encontros livres dentro dos limites combinados |
| Exclusivo | Impede novos vínculos românticos até renegociação ou término |
| Aberto | Aceita outros encontros conforme permissões registradas |
| Poliamoroso | Permite múltiplos vínculos afetivos acordados |
 
#### Conflitos e término
Ao propor um novo acordo, conferir ambos os lados e os compromissos em vigor. Um acordo incompatível suspende a nova proposta. Preservar as relações existentes até uma conversa explícita. Aceitar alterações só com concordância das pessoas afetadas. Não marcar dois shows sobrepostos. Qualquer pessoa pode terminar. O término limpa a exclusividade e os planos românticos, mantém amizades e memórias relevantes. Propor reconciliação apenas após 14 dias, se ambos reabrirem o assunto, reiniciando pela etapa de interesse.
 
#### Casos de teste
Dois convites na mesma noite exigem remarcação. Um compromisso exclusivo impede nova paquera. Duas relações compatíveis mantêm seus próprios estágios. Uma recusa continua válida ao mudar de canal ou salvar e carregar. Ajustar prazos após testes.

---

Cards vinculados · 137, 138, 153

</details>

### Economia

<details>
<summary><strong>Apartamento do pai, aluguel e despejo</strong></summary>

Economia · Definido · 2026-12-16

O apartamento do pai é gratuito por tempo indeterminado. O filho pode morar fora, voltar ou visitar a sala todos os domingos. Anúncio da newsletter e placa de vaga no prédio referenciam a mesma unidade. Ver no mapa, visitar, consultar o preço final e confirmar a primeira mensalidade. Reservar e debitar juntos. Uma unidade já ocupada oferece novas opções no bairro.
 
| Imóvel | Base mensal fictícia |
| Casa do pai | Grátis |
| Quarto | R$ 400 |
| Kitnet | R$ 750 |
| Apartamento pequeno | R$ 1.200 |
| Intermediário | R$ 2.000 |
| Alto padrão | R$ 4.500 |
| Cobertura | R$ 8.000 |
Multiplicadores de teste, na ordem da Linha 4. Higienópolis 1,10, Paulista 1,20, Oscar Freire 1,40, Fradique 1,05, Faria Lima 1,30, Pinheiros 1,15 e Butantã 0,90. Arredondar o valor mensal para reais inteiros e manter o preço durante o contrato.
 
#### Vencimento
Cobrar a cada 28 dias no horário de assinatura. Lembrar três dias antes e avisar pelo Papo no primeiro atraso. Aceitar quitação antes de completar sete dias em atraso. No limite, encerrar, mover móveis para guarda, mover o filho para casa do pai e liberar o imóvel. Jamais perder dinheiro já registrado, fitas, progresso ou vínculos. Uma troca de proprietário não cancela a locação ativa.

---

Cards vinculados · 139, 140, 147

</details>

<details>
<summary><strong>Mercado e limites de negociação</strong></summary>

Economia · Definido · 2026-12-16

#### Aquisição
Só há pagamento em dinheiro fictício por um exemplar autorizado. Common, algumas Uncommon e uma lista curta de Rare podem ser vendidas. Demais Rare, todas as Epic e Legendary exigem uma batalha vencida pelo exemplar. O garimpo fornece o encontro. Proibir trocas, presentes de fitas, permutas em grupo, contrapropostas e compras pelo Papo. Todo mundo segue os mesmos canais. A 001/005 é reservada ao duelo presencial da campanha.
 
#### Preços propostos para a simulação
Referência de R$ 35 para Common, R$ 90 para Uncommon e R$ 350 para Rare permitida. Testar inicialmente quatro títulos Rare vendáveis. Para cada título permitido, normalizar procura menos oferta, popularidade, shows, desempenho em duelos, histórico de vendas e preferência pelo serial entre −1 e 1. Multiplicar a base por 1 + 0,30 × escassez + 0,15 × popularidade + 0,10 × shows + 0,10 × desempenho + 0,10 × histórico + 0,05 × serial. Limitar o multiplicador ao intervalo 0,5 a 2 e arredondar. Zero de estoque mostra indisponibilidade. Jamais oferecer uma cotação de compra para Epic ou Legendary.
 
#### Transação
Exigir que o vendedor aceite conversar, consultar reputação, titular, saldo e disponibilidade. Só o preço à vista em dinheiro por uma fita, sem barganha ou troca. Papo e newsletter apontam o destino. Conferir presencialmente e transferir dinheiro e serial uma única vez. Bloquear venda de fita comprometida em duelo e preservar um roster utilizável. Garimpos localizam adversários e requisitos. O valor de entrada do combate é separado da recompensa. Recalcular preços diariamente, mantendo negócios já concluídos. O jogador pode progredir por duelos, trabalhos e vendas autorizadas.

---

Cards vinculados · 42, 110, 118, 123, 124, 141

</details>

<details>
<summary><strong>Bicos e 15 minigames</strong></summary>

Economia · Definido · 2026-12-16

A Sintoniza oferece vagas diferentes a cada dia. Usar semente do dia, atividade compatível com o ocupante, bairro aberto, horário e local acessível. Variar modalidades em relação à edição anterior. Cada contrato dura de 1 a 7 dias e informa turno, endereço, dificuldade, requisitos, diária, bônus e total. Responder e ir ao pin para começar. Reputação baixa e falta de dinheiro sempre permitem ao menos um trabalho inicial acessível a pé.
 
#### Pagamento e habilidade
Pagar a diária a cada turno completo. Ao concluir D dias, somar bônus de R$ 5 × D × (D − 1) ÷ 2. Quatro dias a R$ 45 dão R$ 180 mais R$ 30. Repetir uma etapa não repete pagamento. Se o negócio fechar, acertar dias prestados, cancelar os próximos turnos e arquivar o grupo com recibo. Evoluir a habilidade da modalidade conforme o desempenho, liberando vagas mais difíceis. O colecionador pode parar de aceitar bicos quando os duelos e vendas sustentarem suas despesas.
 
| Atividade | Local | Objetivo |
| Eletrônica e reparos | Oficina | Diagnosticar o defeito pelo sinal, escolher componentes e remontar a sequência na bancada. |
| Entregas pela cidade | Restaurante | Otimizar endereços a pé ou de bicicleta, retirar pacotes e conferir recibos. |
| DJ e apresentações | Casa de shows | Escolher faixas do acervo e alinhar a troca ao ritmo visual ou sonoro. |
| Fotografia urbana | Redação | Localizar o tema do pedido, enquadrar e entregar imagens autorizadas distintas. |
| Barista | Café | Repetir a sequência de preparo e distribuir as bebidas por comanda. |
| Auxiliar de cozinha | Lanchonete | Ordenar a fila, controlar o tempo de preparo e montar lanches. |
| Feirante | Feira | Pesar produtos, separar sacolas e calcular o troco. |
| Auxiliar de sebo | Sebo | Distinguir edições, ler carimbos e guardar itens no lote certo. |
| Mecânico de bicicletas | Bicicletaria | Associar peças e testar o ajuste das rodas em um quebra-cabeça. |
| Operador de rádio | Rádio | Sintonizar o retorno, preparar o próximo bloco e controlar o volume. |
| Grafite e pintura | Ateliê | Misturar cores e preencher o mural encomendado em etapas. |
| Roadie | Palco | Organizar instrumentos, completar a sequência de montagem e testar o palco. |
| Gráfica e serigrafia | Gráfica | Alinhar camadas de cor, conferir nomes e separar o lote. |
| Jardinagem urbana | Horta | Distribuir mudas conforme a luz, irrigar e registrar a manutenção. |
| Atendimento em eventos | Bilheteria | Conferir ingressos e organizar filas por horário e acesso. |

---

Cards vinculados · 127, 146, 154, 181, 182, 183, 184, 185, 186, 187, 188, 189, 190, 191, 192, 193, 194, 195

</details>

### Missões procedurais

<details>
<summary><strong>Motor de missões procedurais</strong></summary>

Missões procedurais · Definido · 2026-12-16

Uma missão nasce de um fato persistente. Usar o ID do fato, solicitante, modelo e mundo para produzir a mesma instância mesmo após recarregar. Selecionar pessoas e lugares compatíveis, dentro do horário e da área liberada. Antes de oferecer, provar que há rota viável, tempo, acesso e recursos. Um NPC só pode contar o que conhece. Limitar a frequência por par e evitar repetir o mesmo tipo em dias seguidos.
 
#### Etapas
1. Escolher um modelo elegível e um fato ainda sem pedido ativo.
2. Preencher interlocutor, tom, local, motivo, objetivo e recompensa reservada.
3. Oferecer pela conversa, grupo ou Sintoniza. Ao aceitar, criar nota em Pendências, pin e prazo. Ao recusar, liberar reservas.
4. Ao mudar prédio, horário ou titular, recalcular a rota ou abrir um caminho alternativo. Não inventar um exemplar, pular uma exigência ou conceder acesso privado por mensagem.
5. Concluir e gravar o resultado uma única vez, inclusive em salvamentos e retomadas. Uma falha pode deixar lembrança e gerar um novo pedido a partir de outro fato.
 
#### Modelos
Fita procurada, recuperação de acervo, convite musical, revanche, reencontro, novo negócio, presente especial, investigação musical, feira de colecionadores, ajuda financeira, última oportunidade, coleção incompleta, ensaio de emergência, fotografia histórica e favor entre amigos.
 
#### Laboratório do Estúdio
O gerador da aba Missões usa exemplos ficcionais reproduzíveis por semente. Escolha bairro, dificuldade e motivo. A ficha mostra a origem, o diálogo, os pins, a agenda, as escolhas, a retomada e as consequências. Os dados são locais à demonstração. Apenas a criação explícita de um cartão salva o rascunho no quadro.

---

Cards vinculados · 132, 142, 143, 144, 145, 151

</details>

