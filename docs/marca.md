# Marca

Resumo para este repositório. O documento completo da marca fica no repositório do
Distrito 01, em `docs/marca.md` (hoje, no disco:
`c:\Users\lkaro\delegacia\docs\marca.md`).

## Em Exercício

- **Em Exercício** é a marca-mãe: uma coleção de jogos de aprendizagem para
  concurseiros.
- Assinatura: **"Estude dentro do cargo."**
- Grafia: "Em Exercício" no texto corrido; "em exercício", em minúsculas, no logo e
  no endosso.
- Jogos: **Distrito 01** (Direito Penal) e **Razão** (Contabilidade). Outras matérias
  virão depois.

## Razão

- Nome do jogo: **Razão** (antes "Cidade Contábil").
- Endosso: **"Razão · um jogo em exercício"**.
- Na tela de título: "Razão" e, abaixo, "um jogo em exercício".
- appId reservado para o M8: `com.lkarolinecarvalho.razao`; appName "Razão".

## Visual

- Crachá da marca-mãe: contorno marrom `#4A3728`, quadrado ouro `#F7C63C` e a letra
  "e" em Fraunces 800.
- Cada jogo herda o crachá com a sua cor e a sua inicial. A Razão usa o **verde** do
  jogo (`--verde: #3f6b3a`) e a letra "R".
- Títulos da marca em **Fraunces** (ainda não usada no app); texto em **Nunito**, a
  mesma fonte do jogo.
- O visual do jogo não muda: papel creme, contorno marrom, blocos isométricos.

## Nome do produto ≠ mundo do jogo

- "Razão" é o produto: títulos, README, `<title>`, tela de título, loja, pacotes.
- "Cidade" é o lugar do jogo: o mapa, a praça, "Abrir a cidade", `CenaCidade`,
  os estabelecimentos. Isso **não** muda.

## O que mudou e o que ficou

Mudou:

- pacotes `@cidade/*` → `@razao/*` e pacote raiz `razao`;
- `<title>` da página e tela de título;
- títulos de CLAUDE.md, README e GDD.

Ficou de propósito:

- **chaves de salvamento.** Hoje o jogo não salva nada; o IndexedDB vem no M8. Quando
  existir, a chave não muda com o nome do produto: mudar apagaria o progresso de quem
  joga;
- ADRs antigos e `docs/referencias/`: registro histórico, com o nome antigo;
- a pasta e o repositório `cidade-contabil`, até nova decisão.

Decisão registrada no [ADR-0012](adr/0012-marca-razao-em-exercicio.md).
