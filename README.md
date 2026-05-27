# PoE2 Filter Debugger

Ferramenta de página única para perceber **por que um item apareceu (Show) ou foi escondido (Hide)** por um loot filter do Path of Exile 2. Escolhe um filtro, cola um item, e vê o veredito, qual regra ganhou, e porquê — sem ter de ler o `.filter` inteiro à mão.

> Ferramenta pessoal, em pt-PT. Tudo corre no browser; nada é enviado para lado nenhum.

## Como usar

1. Abre o [`index.html`](index.html) no browser (duplo clique, ou `open index.html`).
2. Escolhe um filtro built-in **ou** carrega o teu próprio `.filter`.
3. Cola o item no campo de texto (ver formatos abaixo).
4. Carrega em **Analisar**.

O resultado mostra:

- **Veredito** — Mostrado / Escondido / Sem correspondência.
- **Regra vencedora** destacada, com o número da linha no filtro.
- **Porquê** — cada condição da regra avaliada (✓ passou, ✗ falhou, ◇ indeterminado).
- **Código** do `.filter` da regra, com syntax highlighting.
- **Pré-visualização** de como o item apareceria, com as cores/borda do filtro.

## Formatos de item aceites

O input é auto-detetado entre dois formatos:

| Formato | Como obter | Sinais detetados |
|---|---|---|
| **Clipboard do jogo** | `Ctrl+C` em cima do item, dentro do jogo | `Item Class:`, `Rarity:`, separadores `--------` |
| **Export `.item`** | ficheiro/export alternativo | `Unique ID:`, `LevelReq:`, `Implicits:` |

O formato `.item` **não traz `Item Class`**. Como a maioria das regras de filtro assenta em `Class`, nesses casos a app avalia o veredito por `Rarity`, `BaseType` e `iLvl`, e assinala a limitação no resultado. Para precisão total, usa o clipboard do jogo.

## Ambiguidade do clipboard (importante)

O clipboard do PoE2 **não inclui** dois dados que alguns filtros usam:

- **`AreaLevel`** (nível da zona onde dropou). Por defeito mostram-se todas as regras compatíveis para os vários AreaLevels, marcadas com o badge `AreaLevel`. Indica o AreaLevel à mão para filtrar só as regras que aplicariam de facto.
- **`DropLevel`**. Regras que dependem disto são assumidas como permissivas (não são excluídas, mas o facto é assinalado).

## Filtros built-in

A app referencia os 7 níveis do filtro do NeverSink (Soft → Uber Plus Strict), mas **só o `2 — Semi-Strict` (NeverSink v0.9.1) vem embebido** neste build. Os restantes níveis mostram um aviso; para usá-los, carrega o `.filter` correspondente manualmente.

## Como funciona

`index.html` é totalmente autocontido — sem build, sem dependências, sem servidor:

- **Parser do filtro** — lê regras `Show`/`Hide`, condições, styling e cadeias `Continue`.
- **Parser do item** — dois parsers (clipboard e `.item`) com auto-deteção de formato.
- **Motor de matching** — corre as regras pela ordem do filtro; a primeira regra terminal (não-`Continue`) que casa decide o veredito, acumulando o styling pelo caminho.

Tudo em JavaScript no cliente, com o filtro embebido como string para o artefacto ser self-contained.

## Estrutura

```
index.html          # a app inteira (markup, estilos, lógica, filtro embebido)
item-example.item   # item de exemplo no formato .item
ui-example.jpeg     # referência de UI do jogo
PRODUCT.md          # contexto de produto/design (usado pelo skill impeccable)
```

## Limitações

- Só o filtro Semi-Strict está embebido (ver acima).
- O parser de itens é heurístico; formatos invulgares podem não ser lidos na perfeição.
- O veredito reproduz a lógica de matching, mas não é o engine oficial do jogo — trata-o como guia de depuração, não como fonte de verdade absoluta.

## Créditos

- Filtro: [NeverSink's Indepth Loot Filter for PoE 2](https://github.com/NeverSinkDev/NeverSink-Filter-for-PoE2) · edita/personaliza em [FilterBlade.xyz](https://www.filterblade.xyz).
- Path of Exile 2 © Grinding Gear Games.

## Licença

[MIT](LICENSE) © 2026 Vittor Borges. Aplica-se ao código desta ferramenta; o filtro embebido pertence ao NeverSink, sob a licença do projeto original.
