[Início](../../README.md) · [Wiki](../../README.md#wiki)

# Edifícios, interiores e persistência

Mundo · Definido · 2026-12-16

A ambição é permitir entrar virtualmente em qualquer edifício elegível. Exteriores seguem a identidade realista do bairro e os interiores são gerados por categoria, com restrições de espaço, circulação e uso.

## Geração consistente
- Cada edifício tem identificador estável e uma semente associada ao endereço.
- A semente e as regras reproduzem paredes, móveis, decoração, ocupantes e características de forma determinística.
- Salvar alterações do jogador separadamente, como objetos coletados, decisões, consequências e estado das missões.
- Separar localização do imóvel e identidade do estabelecimento ocupante. A versão da semente do ocupante permite renovação sem apagar o edifício.
- Ambientes centrais da narrativa são feitos manualmente e protegidos da renovação.
- NPCs e atividades refletem categoria, horário e estado do estabelecimento.

## Qualidade
Gerar variações por loja, lanchonete, residência, escritório e outros usos. Validar circulação, colisões, entradas, saídas, coerência visual e acessibilidade. Reutilizar variações e liberar memória de regiões distantes sem perder a continuidade do save. Regras de acesso, horário e exceções serão refinadas no protótipo.

## Vida dos NPCs
A simulação em tempo de jogo continua quando a região está descarregada. Estado de dinheiro, reputação, roster, acervo, compromissos, localização e duelos de cada um dos 375 colecionadores deve persistir. Processar eventos em lotes e IDs idempotentes, sem renderizar todo mundo. A cidade nunca recria tiragens por reabertura de setor.

---

Cards vinculados · 18, 77, 95, 96, 97, 99, 100, 101, 151
