# Tarefa: reescrever o artigo para ser sobre COMO USAR o Muse, não sobre o código

## Diagnóstico do problema atual

O `index.html` hoje é um "post de convite": empurra o código `6FQKPG` quatro vezes,
tem 3 seções sobre resgate e pouca instrução real. Quem lê não aprende a usar o
produto. Pedido do autor: **mais conteúdo relevante de uso, menos pedido de código.**

Regra nova que você deve seguir: **o código aparece UMA vez, no cartão final.**
Nada de "resgate nas configurações em até 48h" repetido no meio do texto. O artigo
inteiro deve ser útil para quem já usa ou vai usar o Muse no dia a dia.

## Público

Pessoa comum brasileira (não programador) + uma seção curta para devs no fim.
Tom: direto, coloquial, sem jargão de marketing, sem emoji.

## Fontes oficiais (use SOMENTE isto como fato)

Extraído do site oficial muse.ai (landing page, hoje):

- Título do produto: "Muse — Your Personal AI Agent from Meta"
- Chamada: "Muse, AI that gets it done for you" / "shops for you"
- Descrição: "Built around your whole life — Give Muse a goal or task and it handles
  the rest, from saving money and improving your health to smart shopping"
- Serviços que ele conecta: **e-mail, viagem, compras, finanças/economia, agenda**
  (são exatamente os 5 ícones que estão em `assets/`: envelope, avião, carrinho,
  cofrinho, calendário)
- Canais: app iOS, Android e **dentro do WhatsApp** (integração oficial)
- Lançado no Brasil em português
- Marcas parceiras (dado de notícia): Magalu, Shopee, Rappi, Renner, Natura,
  Localiza, Decolar — mais de 30 no lançamento
- Do autor (experiência dele, use como relato em primeira pessoa): conecta o
  **Google Calendar** e o **e-mail**, cruza as duas fontes e **avisa pelo WhatsApp**
  sobre compromissos. Exemplo: reunião às 14h e voo às 15h30; e-mail importante
  perdido entre mensagens não lidas.
- Limites reais (não esconda): a Amazon bloqueou o agente e apontou falhas de
  segurança; há relato de reserva de Airbnb sem pedido e de instalação sem
  consentimento. Ele **pede aprovação antes de agir**.

Não invente: número de usuários, benchmark, funcionalidade que não está acima,
preço exato de assinatura, "melhor IA do mercado".

## Estrutura pedida (reescreva o corpo inteiro)

Mantenha o header, o cartão do código no TOPO (curto, sem texto de venda ao redor),
e o cartão do código no FIM. O corpo entre eles deve ser:

1. **h1**: algo sobre usar o Muse de verdade, não sobre resgatar código.
   Ex. de direção: "Muse no dia a dia: o que pedir, o que ele faz sozinho e onde
   ele erra". Escreva você, melhor que isso.

2. **"O que é, em 30 segundos"** — parágrafo curto com os 5 serviços (ícones).

3. **"O uso que muda a semana"** — esta é a seção mais importante. Detalhe o caso
   de agenda + e-mail + WhatsApp. Explique o que configurar (conectar calendário,
   conectar e-mail, habilitar o WhatsApp), o que pedir ao agente em linguagem
   natural, e o resultado concreto (conflito de horário, e-mail que importa,
   resumo de manhã e de noite). Mínimo de 4 parágrafos e uma lista.

4. **"Cinco pedidos que funcionam na prática"** — lista com 5 prompts reais,
   escritos como a pessoa falaria. Cada um com 1 linha do que esperar.

5. **"Automatizar rotina: a ordem certa"** — 4 passos: começar por leitura,
   depois rascunho, depois execução com aprovação, e só por último execução
   autônoma. Explicar por quê (caso Airbnb, caso Amazon).

6. **"Onde ele ainda erra"** — a seção de honestidade, com os casos reais.

7. **"Para quem programa"** — curta: Meta Model API compatível com OpenAI,
   Muse Gadget SDK (C, Apache-2.0, ESP32/Raspberry Pi), skills em Markdown.

8. **Fechamento** — o parágrafo do autor sobre o que mais o encantou (vigiar a vida
   e avisar no WhatsApp, no lugar onde ele já está), curto e pessoal.

## Regras técnicas

- Arquivo único, sem framework, sem CDN, sem assets externos além dos `assets/` locais.
- Manter a identidade visual JÁ EXISTENTE (fundo `#FCFCFC`, texto `#111112`,
  azul `#0064D4`, superfície `#F3F4F5`, fonte optimistic AI/system-ui).
  **Não mude a paleta.** Reaproveite as classes já existentes no `<style>`.
- Manter a classe `.code` clicável para copiar (o JS existente).
- Mobile-first, sem overflow em 360px.
- O código `6FQKPG` deve aparecer **exatamente 2 vezes** no HTML (cartão topo e fim).
- Não use emoji no texto corrido.
- Preserve o `<title>` e adicione `<meta name="description">` coerente com o novo texto.

## Verificação obrigatória antes de terminar

1. `grep -c 6FQKPG index.html` deve dar 2.
2. Não pode haver tag HTML desbalanceada (abra num parser ou conte tags principais).
3. Todas as 5 imagens `assets/icon-*.webp` referenciadas.
4. Nenhuma ocorrência de `muse-logo.svg` (a logo foi removida a pedido do autor).
5. Responda em 5 linhas dizendo o que mudou e confirmando os itens acima.
