# Tarefa 3: ajustar o final da página (título da aba + cartão de resgate)

Dois ajustes pequenos no `/home/leoncio/site-muse/index.html`. Nada de reescrever o
artigo — só estas duas coisas.

## 1. Título da aba (tooltip do navegador)

O `<title>` atual é:

```
<title>Código Muse — 1 bilhão de tokens | Muse</title>
```

Troque por um título que descreva o conteúdo (guia de uso), mantendo curto para caber
na aba. Sugestão de direção: `Muse na prática: como usar agenda, e-mail e WhatsApp`.
Você pode melhorar, mas sem passar de ~65 caracteres e sem emoji no `<title>`.

Atualize também `og:title` e o `<meta name="description">` para conversarem com o
novo título.

## 2. Cartão final: o gancho do 1 bilhão de tokens ao lado do código

Hoje o cartão final está assim:

```html
<span class="label">Ao resgatar, você ganha</span>
<p class="prize">1 bilhão de tokens</p>
<button type="button" class="code" title="Clique para copiar">6FQKPG</button>
<div class="card-actions">
  <a class="cta" href="https://muse.ai/join?lang=pt" target="_blank" rel="noopener">Resgatar agora</a>
</div>
```

Reorganize para que o **gancho fique evidente junto do código**, nesta ordem visual:

1. `<span class="label">` → "Use o código e ganhe"
2. `<p class="prize">` → "1 bilhão de tokens" (destaque grande, azul `#0064D4`,
   reaproveite a classe `.prize` que já existe no CSS)
3. o botão `.code` com `6FQKPG`
4. o botão `.cta` "Resgatar agora"

Regra de layout: em telas de 360px nada pode vazar na horizontal. Mantenha o cartão
centralizado. O código precisa continuar clicável para copiar (o JS existente usa a
classe `.code` — não mude o nome dela nem o `textContent`).

Não remova o cartão do TOPO (ele continua curto, só com o código).

## Restrições

- Não alterar o texto do artigo nem as seções existentes.
- Manter a paleta atual (`#FCFCFC`, `#111112`, `#0064D4`, `#F3F4F5`) e a logo no topo
  (`assets/muse-logo.svg`), que já está no lugar.
- Arquivo único, sem dependências externas.
- `6FQKPG` continua aparecendo **exatamente 2 vezes** no HTML.

## Verificação obrigatória

1. `grep -c 6FQKPG index.html` → `2`
2. Título novo presente no `<head>`, sem emoji, ≤ 65 caracteres.
3. O `.prize` está dentro do cartão final e antes do botão `.code`.
4. Nenhuma tag desbalanceada (valide com `html.parser`).
5. Responda em 4 linhas com o título novo e a confirmação dos itens.
