# PokeIdle: vendas do Mercado

Vendas do Histórico global do Mercado do PokeIdle, publicadas automaticamente pelo coletor a cada 30 minutos. A aba Mercado da [Calculadora PokeIdle](https://calculadora-pokeidle.vercel.app) lê daqui.

**Sem nicks:** vendedor, comprador, quem capturou, apelidos e ids de pokemon nunca entram.

## Arquivos

- `indice.json`: o que existe. Para cada espécie (`pokemon`) e cada item (`itens`), o nome e quantas vendas há em cada dia.
- `pokemon/<speciesId>/<AAAA-MM-DD>.json`: as vendas de uma espécie num dia (UTC).
- `itens/<item>/<AAAA-MM-DD>.json`: as vendas de um item num dia (UTC).

Ficam só os últimos 30 dias. Cada publicação substitui o repositório por um commit só, para o histórico não crescer.

Cada arquivo de dia traz `colunas` e `vendas`. Cada venda é um vetor na ordem de `colunas`, para o arquivo ficar pequeno:

```json
{
  "versao": 1,
  "grupo": "itens",
  "chave": "cocoon-stone",
  "nome": "Cocoon Stone",
  "dia": "2026-12-21",
  "colunas": ["id", "em", "moeda", "preco", "quantidade", "mesmaPessoa"],
  "vendas": [[4292122, 1797862600228, "gold", 17200, 1, 0]]
}
```

- `moeda`: `gold` ou `orb`.
- `preco`: o valor bruto da venda, do lote inteiro (nos itens, divida por `quantidade`).
- `mesmaPessoa`: 1 quando vendedor e comprador parecem a mesma pessoa (troca entre contas próprias; o preço não diz nada sobre o mercado).

## Licença

Todos os direitos reservados. O repositório é público só para o site conseguir ler; isso não concede licença de uso. Projeto de fã, não oficial, sem ligação com o PokeIdle, a Nintendo ou a The Pokémon Company. Veja [LICENSE](LICENSE).
