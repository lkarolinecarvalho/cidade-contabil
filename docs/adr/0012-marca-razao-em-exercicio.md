# ADR-0012 — Marca: o jogo se chama Razão, na coleção Em Exercício

**Status:** aceito.

## Contexto

O jogo nasceu como "Cidade Contábil". A dona do produto criou uma marca-mãe para os
jogos de aprendizagem para concurseiros: **Em Exercício** ("Estude dentro do cargo.").
O jogo irmão, de Direito Penal, passou de "Delegacia" para **Distrito 01**. Este jogo
precisava de um nome curto, do vocabulário da matéria e sem "cidade", que é o mundo do
jogo e não o produto.

## Decisão

1. **O produto se chama Razão.** Endosso: "Razão · um jogo em exercício". No texto
   corrido, "Em Exercício"; no logo e no endosso, minúsculas: "em exercício".
2. **O que mudou:**
   - pacotes `@cidade/ledger`, `@cidade/content` e `@cidade/game` viraram
     `@razao/ledger`, `@razao/content` e `@razao/game`; o pacote raiz virou `razao`;
   - o `<title>` da página e a tela de título do jogo ("Razão", com "um jogo em
     exercício" abaixo);
   - títulos de CLAUDE.md, README, GDD; o roadmap registra o appId do M8.
3. **appId para o M8:** `com.lkarolinecarvalho.razao`, appName "Razão". O Capacitor
   ainda não foi configurado e nada foi publicado em loja, então não há appId antigo
   para migrar.
4. **O que ficou de propósito:**
   - **a cidade do jogo continua "cidade"**: o mapa, a praça, "Abrir a cidade",
     `CenaCidade`, os estabelecimentos. Nome do produto ≠ mundo do jogo;
   - **chaves de salvamento** não mudam quando existirem. Hoje o jogo ainda não salva
     nada (o M8 traz o IndexedDB); a chave nova não deve depender do nome do produto;
   - ADRs antigos e `docs/referencias/` (conceito original, história da campanha) são
     registro histórico e mantêm o nome antigo;
   - a pasta e o repositório `cidade-contabil` ficam com o nome atual até nova decisão.

## Consequências

- Textos novos usam "Razão" para o produto e "cidade" para o lugar do jogo.
- A identidade visual do jogo não muda. A marca-mãe e as regras de uso estão em
  [docs/marca.md](../marca.md).
- Renomear a pasta, o repositório ou o endereço do GitHub Pages exige outra decisão.
