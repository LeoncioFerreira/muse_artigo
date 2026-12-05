# Tarefa: reconstruir a página com a identidade visual oficial do Muse

## Contexto

Existe uma página estática de artigo em `/home/leoncio/site-muse/index.html` (HTML único,
sem build, sem framework). Ela está publicada no GitHub Pages e o conteúdo textual NÃO
deve ser alterado — apenas o design.

O site oficial do Muse (muse.ai) foi inspecionado e estes são os valores **reais**
extraídos de lá. Use exatamente estes:

```
Fundo da página:      #FCFCFC  (rgb(252,252,252))
Texto principal:      #111112  (rgb(17,17,18))
Texto secundário:     rgba(0,4,9,0.59)
Azul de ação:         #0064D4  (rgb(0,100,212))
Superfície sutil:     #F3F4F5  (rgb(243,244,245))
Branco:               #FFFFFF
Logo (gradiente):     #0082FB -> #0064E0 -> #0040DC  (stops em 25.48%, 69.71%, 100%)
Fonte:                optimisticAI, "optimisticAI Fallback", Optimistic, system-ui, sans-serif
```

Tom geral: **claro, limpo, generoso em espaço em branco, cantos bem arredondados
(16–24px), tipografia grande e apertada (letter-spacing negativo no título)**.
É o oposto do dark mode — não use fundo escuro.

## Arquivos disponíveis em `/home/leoncio/site-muse/assets/`

- `muse-logo.svg` — LOGO OFICIAL do Muse (gradiente azul). Use no cabeçalho.
- `icon-envelope.webp`, `icon-airplane.webp`, `icon-cart.webp`,
  `icon-piggybank.webp`, `icon-calendar.webp` — ícones oficiais do site,
  64x64, que representam: email, viagem, compra, economia, agenda.

Use esses ícones para ilustrar a seção "o que o Muse faz" — são do próprio produto.

## O que entregar

Reescreva `/home/leoncio/site-muse/index.html` com:

1. **Cabeçalho**: logo SVG oficial + wordmark "Muse" em texto, e ao lado um badge
   discreto "Código de convite".
2. **Hero**: título grande (h1) com a última expressão destacada em azul `#0064D4`.
   Parágrafo de abertura em texto secundário.
3. **Cartão do código**: destaque principal da página. Fundo `#F3F4F5`, cantos 24px,
   borda sutil, o código `6FQKPG` em `ui-monospace` bem grande em `#111112`, com
   botão azul (`#0064D4`, texto branco, pílula) escrito "Resgatar agora".
   O código deve ser clicável para copiar (JS de 5 linhas, sem biblioteca).
   abaixo, texto pequeno: "1 bilhão de tokens para você e para quem convidou".
4. **Seção "O que o Muse faz"**: grade com 5 itens usando os ícones webp oficiais
   (email, viagem, compra, economia, agenda) — título curto e uma linha cada.
5. **Aviso dos 48h**: cartão com fundo levemente azulado (`#EDF4FE`), borda esquerda
   azul, padding confortável. Não usar laranja.
6. **Por que resgatar antes**: lista numerada, números em círculo azul claro.
7. **Passo a passo**: lista de 5 passos, cada um em cartão com borda sutil.
8. **Para quem programa**: bloco com `<code>` estilizado (fundo `#F3F4F5`,
   monospace) citando `base_url`, Meta Model API, Gadget SDK, skills.
9. **O que não prometo** e o fechamento.
10. **Rodapé** discreto.

## Regras técnicas (obrigatórias)

- **Arquivo único**, sem dependências externas, sem CDN, sem framework.
- Fontes: usar `font-family: optimisticAI, "optimisticAI Fallback", Optimistic, system-ui, -apple-system, "Segoe UI", Roboto, sans-serif`
  (não carregue a fonte, só declare a pilha — cai no system-ui).
- **Mobile-first**: funciona bem em 360px de largura. Nada de overflow horizontal.
- Contraste AA: texto `#111112` sobre `#FCFCFC` e branco sobre `#0064D4`.
- Respeitar `prefers-reduced-motion`.
- Sem emoji no texto corrido (o título da aba pode manter o cavalo 🐴 se já existia).
- O código `6FQKPG` e o link `https://muse.ai/join?lang=pt` devem aparecer no
  cartão do topo E no cartão do fim.
- **Não invente fatos novos.** Mantenha o texto existente. Se precisar encurtar
  rótulo de seção, pode — mas não acrescente estatística, número ou promessa.

## Verificação antes de terminar

1. Abra o arquivo e confirme que não há tag quebrada.
2. Confirme que aparecem exatamente 3 ocorrências de `6FQKPG` no HTML.
3. Confirme que `assets/muse-logo.svg` é referenciado.
4. Rode `python3 -m http.server` na pasta e confirme HTTP 200 (opcional).

Ao terminar, responda apenas com um resumo de 5 linhas do que mudou.
