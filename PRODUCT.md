# Product

## Register

product

## Users

Jogadores experientes de Path of Exile 2 (começando pelo próprio autor) que usam loot filters e querem entender, de forma determinística, por que um item específico apareceu (Show) ou foi escondido (Hide) por um filtro. Contexto de uso: alt-tab durante ou logo após uma sessão de jogo, com o item copiado do jogo (Ctrl+C) na mão. O utilizador já conhece a terminologia de PoE (AreaLevel, DropLevel, Waystone, rarity, item class) e quer poder, não tutorial. Ferramenta pessoal, em pt-PT, otimizada para densidade e velocidade de leitura em vez de onboarding.

## Product Purpose

Depurar a decisão de um loot filter. O utilizador escolhe um filtro (built-in 0–6 ou um `.filter` próprio), cola o texto de um item e recebe: o veredito (Show/Hide), exatamente qual regra ganhou, por que ganhou, e como o item apareceria. Sucesso = em segundos o utilizador entende a regra responsável sem ler o `.filter` inteiro à mão, incluindo a ambiguidade real do clipboard (AreaLevel/DropLevel não vêm copiados do jogo).

## Brand Personality

Grimório de loot. Dark-fantasy de Path of Exile sem imitar literalmente a UI oficial do jogo: atmosfera densa, dourado patinado sobre obsidiana, tipografia com peso de inscrição antiga, mas com a frieza de um instrumento de diagnóstico por baixo. Três palavras: arcano, preciso, sem ruído. O veredito e o código do filtro são os heróis; a ambientação serve a leitura, nunca compete com ela.

## Anti-references

- **SaaS genérico**: cards idênticos em grade, hero com número gigante, gradientes roxos, cantos arredondados fofos, ilustrações de mascote, cara de template Bootstrap/Tailwind padrão. Banido.
- Decoração que atrapalhe a leitura do veredito ou do código (brilhos, glow excessivo, glassmorphism).
- Tom de "produto para iniciantes" com tooltips por toda parte e copy paternalista.

## Design Principles

1. **O veredito é o herói.** Show vs Hide e a regra vencedora devem ser legíveis num relance; tudo o mais é coadjuvante.
2. **Densidade sem sufoco.** Ferramenta de poder: mostra muito, mas com ritmo e hierarquia que guiam o olho. Espaçamento variado, não monótono.
3. **Honestidade sobre ambiguidade.** Quando o clipboard não traz dado (AreaLevel/DropLevel), a UI assume isso explicitamente em vez de fingir certeza.
4. **Atmosfera a serviço da função.** O tema dark-fantasy reforça a identidade, mas recua diante do conteúdo técnico (código do filtro, números, classes).
5. **Código é cidadão de primeira classe.** Snippets do `.filter` com syntax highlighting e a linha vencedora destacada — não um bloco de texto morto.

## Accessibility & Inclusion

Alvo WCAG AA para texto e estados de veredito (não depender só de cor: Show/Hide carregam rótulo e ícone/forma, não apenas verde/vermelho). Respeitar `prefers-reduced-motion`. Texto base com tamanho confortável e line-length controlada nos blocos explicativos. Contraste suficiente do dourado sobre fundo escuro para corpo de texto, não só títulos.
