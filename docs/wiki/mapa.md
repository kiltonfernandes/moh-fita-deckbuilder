[Início](../../README.md) · [Wiki](../../README.md#wiki)

# São Paulo, mundo aberto e metrô

Mundo · Definido · 2026-12-17

O jogo deve impressionar pelo tamanho percebido, fidelidade geográfica e variedade da cidade. As ruas dentro de cada região formam mapas exploráveis e conectados, com referências reconhecíveis de São Paulo. A escala métrica e os limites de cada bairro serão detalhados na produção.

## Escopo inicial: Linha 4-Amarela
Sete estações operacionais, no trecho entre Higienópolis-Mackenzie e Butantã, na ordem:
- Higienópolis-Mackenzie
- Paulista
- Oscar Freire
- Fradique Coutinho
- Faria Lima
- Pinheiros
- Butantã

Correção de escopo: a contagem anterior omitia Faria Lima. O trecho inclusivo contém sete estações, conforme relatório da ViaQuatro. Fonte: https://www.viaquatro.com.br/Media/InvestorRelations/Files/577a354e45ec4c09bc5c3dd9ea771fda_rap-consolidado-1-compactado-1.pdf (p. 28). 

## Viagem e expansão
O jogador usa o metrô como fast travel. Cada região é carregada sob demanda durante a viagem, preservando estados de exploração, eventos e NPCs. As estações além do trecho inicial aparecem fora de operação no universo do jogo, com sinalização coerente. Futuras expansões podem reabrir outras estações, conectar novos mapas e incluir conteúdo adicional, sem exigir reconstrução do núcleo. 

## Produção
Mapas de exterior e seus marcos devem ser pesquisados e validados na implementação. Dividir a cidade em setores, testar streaming, colisões, memória e tempo de carregamento. O protótipo pode começar em uma área pequena do MASP, com métricas para ampliar a escala.

## Distribuição confirmada dos 375 colecionadores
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

## Cidade em funcionamento
A estação e as regiões usam o mesmo relógio do jogo. Os rivais têm rotinas, podem duelar entre si e frequentar outros lugares conforme a simulação. Preservar estado de cada região quando descarregada. O relógio não depende da região ativa. Horários de lojas, metrô, minigames, shows e eventos especiais são pontos de desenho.

## Mapa jogável da versão 0.14.0
O botão Mapa e a tecla T na rua abrem a cidade. No celular, toque em Mapa. Escolha uma região pelo nome ou pelo número, use E ou o botão de aproximação para ir ao bairro e à quadra. Esc recua uma escala. Em uma quadra com acesso ativo, G ou Ir a pé conduz o filho até a porta. F mostra pistas. As sete regiões estão no mapa. A exploração a pé nesta entrega abrange a Paulista no trecho do MASP. As durações do metrô são simuladas e a partida conserva o saldo.

## Como alterar uma quadra
Cada região tem uma chave e nove quadras independentes. O endereço continua pertencendo ao lugar quando o ocupante muda. O arquivo game/mapa.json reúne a posição, a chave, o cadastro, os ocupantes e os acessos. A visão geral usa miniaturas. Os detalhes em game/quadras são carregados por bairro, em grupos de até nove, e o cache é limpo ao sair. O gerador production/mapa.mjs escolhe arquitetura, materiais e vegetação com base na chave de cada quadra.

Teste de isolamento em cópia da 0.14.0. Mudar o centro de Fradique Coutinho para uma praça alterou o arquivo fra-4.png e o registro correspondente. As 62 outras artes e seus registros permaneceram idênticos. O teste preservou a versão publicada. Para inserir uma região, ainda é preciso ampliar a lista de seleção, a folha de miniaturas e validar a migração das partidas.

## Mapa na 0.35.0

As sete paradas agora permitem viajar. A grade de 63 quadras continua em três escalas, com um trecho a pé em cada região. Na avenida, a planta do MASP usa oito camadas importadas do Tiled. As seis calçadas novas têm saída do metrô, uma fachada com pista, um ponto de gravação e um treino local. Os demais lotes desenhados ficam disponíveis para expansão.

Abra Mapa, selecione a região e use Som para marcar a gravação. Para um duelo fora da Paulista, aproxime o bairro onde está, escolha a quadra 8 e toque em Ir ao duelo. As teclas padrão são T para o mapa e X para o metrô. O painel de ajustes permite mudar para U e Y.

O teste com uma oitava região validou o registro, a escolha e a ampliação de doze lotes em dados de teste. Para abrir outra região aos jogadores, será preciso desenhar os novos lotes, incluir a parada na interface e validar as viagens e as partidas salvas.

## São Paulo a pé na edição 0.200.0

A rua contínua liga os sete bairros numa cidade vista de cima. Cada uma das 63 divisões anteriores dá origem a um setor de dezesseis quarteirões. Os endereços conservam a posição desde a rua até a folha do mapa. São 144 quadras por região e 1.008 no total, em uma interpretação de São Paulo com distâncias próprias.

O desenho se organiza em camadas de piso, jardim, fachada, movimento e luz. A mistura de peças permite mudar uma vitrine ou uma calçada e conservar o resto da rua. O mapa geral dá uma visão ilustrada da Linha 4. A folha de cada bairro mostra miniaturas das construções. O último nível aproxima a rua e numera as portas.

Toque em Mapa ou pressione T. Selecione uma região, uma quadra e uma parada. Use Seguir a pé para ir até ela, B para pedalar ou X para abrir o metrô. As setas interrompem a rota. Para retomar a campanha, toque em História. Em um trecho externo da campanha, use Cidade. O mapa anterior permanece disponível em Mapa da campanha.

Na quadra 79 da Paulista, peça a primeira pista no vão do MASP. O caderno em Cartões organiza gravações, animais, pedidos e lembranças do pai. Na página da Sprint 200, a seção Sete bairros para ouvir reúne 21 vistas com dia, noite e garoa, além dos sete temas.

## Dois mapas e uma ação por vez na 0.200.1

O painel no rodapé mostra o objetivo atual. Na Paulista, use Começar para ouvir o pedido no vão do MASP. Aceite, pegue a fita no café e leve-a de volta. O botão amarelo e a tecla E fazem a mesma coisa. Durante o trajeto, essa ação passa a ser Parar. Use o chão ou as setas para andar livremente.

Em Mapa, toque em um dos sete bairros de São Paulo. Arraste para ver outras quadras e toque em uma delas para escolher o endereço no painel lateral. Os dois mapas usam perspectiva isométrica. A escolha da porta, a marcação e os favoritos ficam no próprio bairro. Quando já estiver no destino, use a ação indicada para interagir. Fora dele, escolha Seguir a pé. A tecla T abre e fecha o mapa, F troca o filtro no bairro e Esc volta. Vírgula e ponto alternam os destinos da quadra.

O passeio continua visto de cima e preserva os endereços das 1.008 quadras. Cartões mostra o pedido, a gravação e o bicho de cada bairro. Menu reúne Como jogar, Campanha, metrô, acervo, salvamento e opções. Use Cidade nas ruas da campanha para voltar ao passeio. As partidas da 0.200.0 podem ser retomadas no mesmo aparelho, perfil e modo de jogo.

---

Cards vinculados · 1, 7, 14, 16, 19, 66, 67, 68, 69, 70, 71, 72, 88, 89, 90, 91, 92, 93, 94, 76, 17, 20, 40, 84, 73
