---
name: rotina-do-grupo
description: Rotina diária automática do grupo do WhatsApp da Casa em Conta. Busca cupons e achadinhos no Mercado Livre, gera os links de afiliado e monta os 2 pacotes do dia (9h e 19h30) prontos para copiar e colar, com bom dia ou boa noite, cupons, achadinhos explicados e despedida. Use nas rodadas agendadas do PC ou quando o dono pedir "prepara os posts de hoje".
---

# Rotina do grupo: os 2 pacotes do dia

Objetivo: o dono só copia e cola. A equipe procura, confere, explica e escreve; o envio no WhatsApp é **sempre manual** (robô de envio pode banir o número e o grupo se perde junto).

## Horários (fixos, decididos pelo dono em 02/12/2026)

| Quando | O que acontece |
|---|---|
| **06h** | O dono liga o PC. O Chrome abre com a conta do ML logada. |
| **06:15** (tarefa agendada no app do Claude no PC) | **Rodada da manhã:** cupons do dia + achadinhos + textos do **pacote da manhã**. Salva o lote e manda aviso no celular. Se o PC ligou depois das 06:15, roda assim que o app do Claude abrir. |
| **09h** | O dono posta o **pacote da manhã**. |
| **17:15** (tarefa agendada; à tarde o PC fica sempre ligado) | **Rodada da tarde:** busca de cupons **do zero** (frescos para a noite) + achadinhos + textos do **pacote da noite**. Salva no mesmo lote e avisa. |
| **19h30** | O dono posta o **pacote da noite**. |

Segunda e quarta, o pacote da manhã leva a **enquete** (skill `enquete-da-semana`).

Cada pacote é montado poucas horas antes de ir para o grupo, para os cupons e preços chegarem frescos (decisão do dono em 02/12/2026).

Se uma rodada falhar: às 08h e às 18h uma checagem na nuvem procura o pacote no lote do dia (repositório privado) e, se não achar, manda aviso "a rodada não rodou: abre o Claude no PC e pede *prepara o pacote da manhã* (ou *da noite*)".

## O que cada pacote leva (nesta ordem, uma mensagem por bloco)

**Pacote da manhã (9h)**
1. **Bom dia** (curto, 2 a 4 linhas, com o tema do dia).
2. **Cupons do dia** (skill `cupons-do-dia`): 1 mensagem com 1 a 10 cupons. Se não houver cupom bom, pule (nunca poste cupom fraco só para ter).
3. **Achadinhos:** 3 a 4 posts, um produto por post.
4. **Enquete** (só segunda e quarta).
5. **Despedida da manhã** (1 a 2 linhas: "à noite tem mais, às 19h30").

**Pacote da noite (19h30)**
1. **Boa noite** (curto, puxando o tema).
2. **Achadinhos:** 2 a 3 posts (pode ser o "diário da obra" da skill `post-de-oferta`).
3. **Cupons da noite** (skill `cupons-do-dia`, busca nova à tarde). Cupom que já foi de manhã só volta se ainda vale e é forte, com "ainda dá tempo".
4. **Despedida** ("amanhã às 9h tem mais").

Máximo de ~7 mensagens por pacote. Grupo que recebe mensagem demais vai para o silencioso e não compra.

## Passo a passo de cada rodada (manhã e tarde)

1. **Tema do dia:** tema vencedor da última enquete (arquivo `posts/enquetes.md` no repositório privado), dentro do período do `calendario-de-ofertas`. Sem enquete válida, use só o calendário.
2. **Cupons:** agente `cacador-de-cupons` (skill `cupons-do-dia`).
3. **Achadinhos:** agente `curador-de-ofertas`, 3 a 4 produtos do tema (pacote da manhã) ou 2 a 3 (pacote da noite), sem repetir os da manhã, com mistura de faixas de preço (até R$ 30, R$ 50 e R$ 100).
4. **Links de afiliado:** para cada produto e cupom, gerar o link pela **barra de afiliados do ML** no Chrome logado (botão de compartilhar/gerar link). Copiar o link exatamente como o ML gerou. Se a barra não aparecer, avisar o dono e usar a vitrine `https://meli.la/2BbXAdh` só naquele item.
5. **Textos:** agente `redator-de-posts` (skill `post-de-oferta`), com a linha **"Por que escolhi"** em cada achadinho.
6. **Revisão:** agente `guardiao` (preço conferido, link do ML, nada de desconto falso, nada de "comenta").
7. **Salvar** em `posts/AAAA-MM-DD.md` no repositório **privado**, com commit e push.
8. **Aviso no celular:** "Pacotes de hoje prontos: X cupons, Y achadinhos. Tema: ___." Se houver mais de 10 cupons bons, o aviso diz "**cupons esperando sua validação**" (ver `cupons-do-dia`).

## Formato do arquivo do lote (`posts/AAAA-MM-DD.md`)

```
# Lote de DD/MM (tema: ___)
Rodada da manhã: 06:15 • rodada da tarde: 17:15

## Pacote da manhã (9h)
### 1. Bom dia
(bloco para copiar)
### 2. Cupons
...
## Pacote da noite (19h30)
...
## Bastidores (não postar)
- Por que estes produtos e não outros; o que foi descartado e por quê
- Cupons em validação (se houver)
- Preços e horários em que foram vistos
```

Cada mensagem fica dentro de um bloco de código, para copiar com um toque.

## Regras que nunca mudam

- Nunca invente produto, preço, desconto, nota, prazo ou cupom. Se não deu para conferir, fica de fora.
- Nada de clicar em "enviar" no WhatsApp, nem usar extensão ou serviço de disparo.
- Nunca peça nem guarde senha, código de verificação ou QR code (ML ou WhatsApp). Quem faz login é o dono.
- Dados do dia a dia (lotes, enquetes, resultados) vão para o repositório **privado**, nunca para este.
- Aviso no celular só no fim de cada rodada (manhã e tarde) e na falha. Nada de aviso a cada passo.
