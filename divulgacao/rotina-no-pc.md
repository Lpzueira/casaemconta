# Rotina de postagem pelo PC

Como usar o grupo e a equipe do Claude pelo computador, sem depender do celular onde está o WhatsApp Business.

## 1. WhatsApp Business no PC (oficial)

1. No PC, abra o **WhatsApp** (app para Windows/Mac) ou https://web.whatsapp.com.
2. No celular do WhatsApp Business: *Configurações → Dispositivos conectados → Conectar dispositivo* e escaneie o QR code da tela do PC.
3. Pronto: o grupo e as conversas aparecem no PC. O celular não precisa ficar ao lado; só precisa entrar na internet de vez em quando (o WhatsApp desconecta os aparelhos se o celular ficar uns 14 dias sem abrir).

É o próprio recurso do WhatsApp, sem risco para o número.

## 2. Claude no PC, com o repositório

O repositório não "segura" uma conexão com o WhatsApp: ele guarda as instruções, a equipe de especialistas e os textos. O Claude trabalha no PC lendo o repositório:

1. Use o Claude Code no PC com os repositórios `Lpzueira/casaemconta` e `Lpzueira/casaemconta-privado`.
2. Para escolher produtos, o Claude precisa ver o Mercado Livre: no PC isso funciona com o navegador (Claude no Chrome) e a sua conta do ML logada. Na nuvem, o ML bloqueia as páginas de produto.
3. A rotina das 06:15 faz tudo sozinha (seção 3). Fora dela, peça, por exemplo: **"prepara os posts de hoje"**. O `cacador-de-cupons` e o `curador-de-ofertas` escolhem, o Claude gera os links pela barra de afiliados do ML e o `redator-de-posts` entrega os pacotes prontos.
4. Os lotes ficam guardados no repositório privado, em `posts/AAAA-MM-DD.md`.

## 3. Rotina automática (2 pacotes por dia)

O passo a passo completo está na skill `rotina-do-grupo`. Resumo:

| Horário | Quem faz | O quê |
|---|---|---|
| 06h | Você | Liga o PC (o Chrome abre com a conta do ML logada) |
| 06:15 (ou assim que o app do Claude abrir) | Claude (tarefa agendada no app do PC) | Cupons + achadinhos + links de afiliado + textos do pacote da manhã. Manda aviso no celular |
| 09h | Você | Posta o pacote da manhã (copiar e colar, uns 2 minutos) |
| 17:15 | Claude (o PC fica ligado à tarde) | Busca nova de cupons + achadinhos + textos do pacote da noite |
| 19h30 | Você | Posta o pacote da noite |

Segunda e quarta o pacote das 9h tem enquete (skill `enquete-da-semana`). Na terça e na quinta, mande o print do resultado.

### Para a rotina funcionar sozinha

- **PC:** em Configurações de energia, coloque "suspender" e "hibernar" em **Nunca** enquanto estiver na tomada (a tela pode apagar). Se o PC dormir, a rodada não roda.
- **Chrome:** deixe a conta do ML logada e marque "continuar conectado". Se o ML pedir login de novo, a rodada para e avisa você. **Quem digita senha e código é sempre você.**
- **App do Claude no PC:** fica aberto, com a extensão do Claude no Chrome conectada e os dois repositórios disponíveis.
- **Se a rodada falhar** (PC desligado, ML pedindo login): às 08h (manhã) ou às 18h (noite) chega um aviso no celular. Abra o Claude no PC e peça *"prepara o pacote da manhã"* (ou *da noite*).

### Pendente depois da validação

- Quando a rotina rodar sozinha sem erro, revisar de novo a **descrição do grupo** e a **mensagem fixada** com os horários definitivos.

### Postar

Abra o lote do dia (`posts/AAAA-MM-DD.md` no repositório privado), copie cada bloco na ordem e cole no grupo pelo WhatsApp do PC.

## O que não fazer

- **Não** use robôs, extensões de "disparo" ou serviços que automatizam o WhatsApp (Z-API, Evolution e parecidos), nem deixe um programa clicar em "enviar" por você. Isso quebra as regras do WhatsApp e pode **banir o número que administra o grupo**, e o grupo se perde junto.
- **Não** passe senha, código de verificação ou o QR code do WhatsApp para ninguém (nem para o Claude).
