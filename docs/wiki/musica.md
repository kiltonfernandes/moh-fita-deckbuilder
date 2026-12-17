[Início](../../README.md) · [Wiki](../../README.md#wiki)

# Produção musical e toca-fitas

Áudio · Definido · 2026-12-16

Cada uma das 150 fitas terá uma música original de artista fictício. O jogador pode ouvir a faixa pelo toca-fitas no inventário, inclusive fora dos combates.

## Pipeline de produção
Investigar modelos de geração musical disponíveis no Hugging Face ou GitHub, incluindo ACE-Step como candidato. Suno fica como alternativa, sem decisão de assinatura. Comparar tempo e hardware, custo por faixa, diversidade, qualidade e licenças antes de selecionar. Baixa fidelidade é aceitável e coerente com a estética do jogo, usando filtragem, saturação, leve instabilidade e ruído de fita com cuidado para preservar a música.

## Gestão
Guardar metadados, versões e proveniência da produção de cada faixa, verificar licença do modelo, dos pesos e das saídas para distribuição. Otimizar codec, duração, volume e carregamento de arquivos. Custo e tempo de geração ainda precisam de benchmark.

## Escopo inicial e futuro
Tocar, pausar, parar e trocar fita no inventário. Playlists de exploração ficam para fases futuras. Durante a batalha, o Walkman especial deve reproduzir até 3 músicas ao mesmo tempo, correspondentes às fitas atualmente ativas. O caos musical, inclusive entre estilos contrastantes, é parte deliberada da identidade sonora. Inserir uma fita inicia seu áudio. Quando sua duração tática termina, o áudio cessa. Testar segmentos/loops, transições, nível de volume por faixa, prevenção de clipping e controles de acessibilidade. A duração em turnos é independente da duração real do arquivo. Ainda precisamos definir se o áudio do oponente também participa simultaneamente (até 6 faixas) ou se terá um mix separado.

---

Cards vinculados · 4, 48, 49, 63, 86, 102, 103, 104, 105, 106, 107, 108
