---
title: "Guia do usuário do MissRelay"
lang: pt-BR
permalink: /pt-BR/manual/
---

# Guia do usuário do MissRelay

> 2026-12-20 · Para a versão 1.0 do app. Os recursos marcados como **Pro** nas tabelas são liberados quando você compra o Pro.

## 1. O que o MissRelay faz

Quando você deixa o celular em casa, ou o celular do trabalho está na bolsa, o MissRelay avisa você em outro lugar **só sobre o que você perdeu**.

- Ele encaminha chamadas perdidas, mensagens de texto e notificações de apps de mensagens como WhatsApp, Signal ou LINE para o **Telegram** ou para o **e-mail**.
- Você pode fazer com que ele encaminhe só as notificações que você **não viu em 1 minuto (ou no tempo que escolher)**, para não receber uma enxurrada de mensagens que chegaram enquanto você olhava o celular.
- Não há nenhum servidor no meio. O celular envia direto para o seu próprio bot do Telegram e para a sua própria conta de e-mail. Sem anúncios.

O que ele não faz:

- Ele não sabe de nada que **não mostre uma notificação** no celular. Chats silenciados e apps que escondem a prévia das mensagens não enviam o conteúdo, ou não enviam nada.
- Ele não envia enquanto o celular está desligado ou sem internet (ele tenta de novo por um tempo quando a conexão volta).
- Ele não responde. Só avisa.

## 2. Comece em 5 minutos

<img src="{{ site.baseurl }}/manual-img/pt-BR/1-top.jpg" alt="Comece em 5 minutos" width="300">

1. **Permita o acesso a notificações** · Abra o app, toque em **Configurações de acesso a notificações** e ative o MissRelay. Pronto quando o topo da tela mostrar "Acesso a notificações permitido".
2. **Escolha onde receber** · Configure o Telegram ([seção 3](#3-receber-no-telegram)), o e-mail ([seção 4](#4-receber-por-e-mail--pro)) ou os dois, e confira a entrega com **Enviar mensagem de teste** / **Enviar e-mail de teste**.
3. **Escolha o que encaminhar** · Em **Regras de encaminhamento**, configure chamadas perdidas, SMS e outros apps ([seção 5](#5-regras-de-encaminhamento)).
4. **Ative** · Ative **Encaminhamento automático** lá embaixo e toque em **Salvar configurações**. Pronto quando aparecer "Salvo · vale para novas notificações".

As alterações só valem depois que você toca em **Salvar configurações**. Salvar cancela as notificações que estavam em espera, e as novas notificações seguem as novas configurações.

## 3. Receber no Telegram

Você precisa de uma conta do Telegram e de um **bot** que só você usa. Criar um bot é grátis e leva um minuto.

### 3-1. Criar um bot

1. No Telegram, procure **@BotFather** e abra o chat (a conta oficial com o selo azul de verificação).
2. Envie `/newbot` e escolha um nome para o bot e um nome de usuário que termine em `_bot`.
3. Copie o **token** que o BotFather enviar (ele é parecido com `123456789:AA...`).
   O token funciona como uma senha. Não mostre para ninguém.
4. Um bot só pode mandar mensagens para você depois que você mandar uma mensagem para ele primeiro. Você vai fazer isso no próximo passo.

### 3-2. Adicionar ao app

<img src="{{ site.baseurl }}/manual-img/pt-BR/2-telegram-email.jpg" alt="Adicionar ao app" width="300">

1. Ative **Enviar pelo Telegram**.
2. Digite o **Token do bot**.
3. No **Telegram onde você quer receber os alertas** (outro celular ou um computador), abra o chat com seu bot e toque em **Começar (/start)** ou envie qualquer mensagem.
4. No app, toque em **Encontrar ID do chat automaticamente**. Vai aparecer "Encontrado: nome" e o campo **ID do chat privado** será preenchido. Confira se o nome é o seu.
5. Toque em **Enviar mensagem de teste**. Se "MissRelay · teste de conexão" chegar no Telegram, está funcionando.
6. Toque em **Salvar configurações** lá embaixo para guardar.

- As mensagens enviadas a um bot ficam nos servidores do Telegram por só 24 horas. Toque no botão logo depois de enviar a mensagem.
- Qualquer pessoa pode procurar o nome de usuário de um bot, então outra pessoa pode ter mandado mensagem para o seu bot. Se várias pessoas mandaram, o app preenche a mais recente e avisa você, então sempre confira o nome.
- Se aparecer "Este bot usa webhook, então os chats dele não podem ser lidos", o bot está sendo usado para outra coisa. Crie um bot novo só para os alertas.
- Para digitar você mesmo: abra `https://api.telegram.org/bot<token>/getUpdates` em um navegador e use o número que vem depois de `"chat":{"id":` no resultado.

O token fica criptografado no celular e não é mostrado de novo ("Token salvo · digite só para alterar"). Digite de novo só se quiser alterar.

> Recomendamos ler os alertas do Telegram em **outro aparelho** (outro celular ou um computador). Se você receber no Telegram do mesmo celular, só vai ver a notificação duas vezes. Nesse caso, o app não encaminha de novo a notificação que volta ([seção 8](#8-privacidade-e-segurança)).

## 4. Receber por e-mail · Pro

O MissRelay **envia e-mails da sua própria conta de e-mail para você mesmo** (ou para outro endereço). Para isso, você precisa de uma **senha de app** dessa conta de e-mail.

### 4-1. O que é uma senha de app?

Não é a senha que você usa para entrar na conta. É uma **senha separada que o seu serviço de e-mail cria para outros programas**. A maioria dos serviços exige a verificação em duas etapas antes de deixar você criar uma. Se depois você excluir essa senha de app, o MissRelay também perde o acesso.

Uma senha de app é a chave de toda essa caixa de e-mail. Ela fica criptografada no celular, mas recomendamos uma **conta de e-mail separada só para alertas**.

### 4-2. Preparar cada serviço

<img src="{{ site.baseurl }}/manual-img/pt-BR/5-mail-providers.jpg" alt="Preparar cada serviço" width="300">

Quando você digita o seu endereço, o serviço é escolhido automaticamente e os passos de configuração aparecem na tela. O Gmail aparece primeiro, depois os serviços do país do seu celular.

| Serviço | O que fazer |
|---|---|
| Gmail | Conta do Google → Segurança → ative a Verificação em duas etapas e depois crie uma **Senha de app** |
| iCloud | Conta Apple → Início de Sessão e Segurança → **Senhas Específicas de Apps** |
| Yahoo | Segurança da conta → Senhas de app |
| AOL | Segurança da conta → Senhas de app |
| Zoho Mail | Com a verificação em duas etapas ativada, Zoho Accounts → Segurança → Senhas específicas de app (contas zoho.com; para outras regiões, use Personalizado) |
| GMX, WEB.DE | Configurações → POP3 & IMAP: permita o acesso por programas de e-mail externos; com a verificação em duas etapas ativada, use uma senha específica de app |
| T-Online | Configurações de login da Telekom: senha para programas de e-mail (E-Mail-Passwort) |
| Yandex | Yandex ID → Segurança → Senhas de app (para o e-mail) e, nas configurações do e-mail, permita o acesso por programas de e-mail |
| Mail.ru | Configurações → Segurança → Senhas para aplicativos externos (é preciso ter um número de telefone vinculado) |
| ukr.net | Nas configurações do e-mail, permita o acesso por programas de e-mail (IMAP) |
| Yahoo! JAPAN | Configurações do e-mail → permita o acesso IMAP/POP/SMTP |
| Naver, Daum, Kakao Mail, Nate (Coreia) | Nas configurações do e-mail, ative IMAP/SMTP; Naver, Daum e Kakao também precisam de uma senha de app depois de ativar a verificação em duas etapas |
| Personalizado | E-mail do trabalho e outros. Digite o endereço do servidor, a porta e a criptografia (465 TLS desde o início / 587 STARTTLS) |

**Não compatíveis:** contas Outlook, Hotmail e Microsoft 365 corporativas bloqueiam o login com senha de app, então não podem ser usadas. Servidores de e-mail sem criptografia também não são conectados.

### 4-3. Adicionar ao app

1. Ative **Enviar por e-mail**.
2. Digite o **Endereço do remetente (conta de login)** e a **Senha de app**. Se a senha de app tiver espaços, pode digitar do jeito que está.
3. Deixe o **Destinatário** vazio para enviar para você.
4. Confira a entrega com **Enviar e-mail de teste**. Olhe também a pasta de spam.

O **assunto é a primeira linha** do texto encaminhado e o corpo é o resto. O nome do remetente aparece como "MissRelay".

## 5. Regras de encaminhamento

### 5-1. Chamadas perdidas

<img src="{{ site.baseurl }}/manual-img/pt-BR/3-rules.jpg" alt="Chamadas perdidas" width="300">

| Configuração | Descrição | |
|---|---|---|
| Encaminhar chamadas perdidas na hora | Envia assim que o app de telefone padrão mostra uma notificação de chamada perdida | |
| Incluir quem ligou | O nome, se o número estiver nos seus contatos; senão, o número | |
| Prefixos de número a ignorar | Ex.: `1800,1900`. Chamadas perdidas de números que começam com esses prefixos não são encaminhadas | Pro |

- As regras de ignorar valem só para chamadas perdidas.
- Os números salvos nos seus contatos aparecem só como nomes na notificação do app de telefone, então as regras de ignorar não pegam esses números. Use as regras de ignorar para números que não estão nos seus contatos.
- Mostrar o número em vez do nome do contato nas chamadas perdidas exige a permissão de registro de chamadas, por isso não está na versão 1.0.
- Chamadas não atendidas e recusadas não são diferenciadas (depende da notificação do app de telefone).

### 5-2. SMS (app de SMS padrão)

| Configuração | Descrição | |
|---|---|---|
| Não encaminhar / Encaminhar na hora / Encaminhar se não lida | Veja [5-4](#5-4-encaminhar-na-hora-e-encaminhar-se-não-lida) | |
| Espera (minutos) | Quanto tempo o Encaminhar se não lida espera, de 1 a 1440 minutos | |
| Incluir remetente | Nome do contato ou número | |
| Mostrar número em vez do nome | Envia o número mesmo para contatos salvos (sem permissão extra) | Pro |
| Incluir conteúdo | Envia também o texto da mensagem | |

### 5-3. Outros apps (WhatsApp, Signal, LINE e outros)

<img src="{{ site.baseurl }}/manual-img/pt-BR/4-apps.jpg" alt="Outros apps (WhatsApp, Signal, LINE e outros)" width="300">

1. Toque em **Escolher apps** e escolha os apps dos quais você quer receber alertas. Os apps que mostraram notificações de mensagens recentemente ficam no topo, marcados com "mensagens recentes".
2. Todos os apps escolhidos **compartilham** as regras abaixo (modo de encaminhamento, tempo de espera, remetente, conteúdo).

| Configuração | Descrição | |
|---|---|---|
| 1 app | | Gratuito |
| 2 ou mais apps | | Pro |
| Incluir remetente | E o nome do chat em grupos | |
| Incluir conteúdo | O texto da mensagem | |
| Encaminhar também notificações que não são mensagens dos apps escolhidos | Por padrão, só as notificações de mensagens são enviadas. Ative para enviar também as outras notificações do app (ex.: um e-mail novo em um app de e-mail) | Pro |

- A maioria dos apps de mensagens **não informa números de telefone**, então só os nomes são enviados.
- As suas próprias respostas não são encaminhadas.
- Mensagens já encaminhadas do mesmo chat não são enviadas de novo; só as novas são.

### 5-4. Encaminhar na hora e Encaminhar se não lida

- **Encaminhar na hora** · Envia no momento em que a notificação aparece.
- **Encaminhar se não lida** · Envia só se a notificação **ainda estiver lá** depois do **tempo de espera**. Se você ler a mensagem ou dispensar a notificação antes disso, nada é enviado.
  - É especialmente útil com apps de mensagens que limpam a notificação do celular quando você lê o chat no computador.
  - Com a economia de bateria ativa, pode atrasar alguns minutos.

### 5-5. Bateria

Ative **Avisar quando a bateria estiver fraca**, escolha os níveis ao lado de **Avisar em** (20% e 10% vêm ativados) e toque em **Salvar configurações**.

- Cada nível é enviado **uma vez só** por descarga. Se a bateria oscilar em torno de 20%, ele não é reenviado.
- Nada é enviado durante o carregamento. Depois de carregar 10% acima de um nível (por exemplo, até 30% para o aviso de 20%), esse nível pode ser enviado de novo.
- **Avisar quando terminar de carregar** envia uma mensagem por carga. Celulares que param de carregar antes para proteger a bateria podem nunca indicar carga completa.
- O celular avisa o MissRelay sempre que a bateria muda. O app não verifica nada periodicamente, então quase não gasta bateria.
- Os avisos de bateria são gratuitos e vão para o mesmo chat do Telegram ou e-mail, só com **Encaminhamento automático** ativado.

```
Bateria fraca · 10%
```

## 6. Como ficam as mensagens encaminhadas

A primeira linha é `tipo · remetente · nome do chat`, e o conteúdo começa na linha seguinte (só entram os itens que você ativou).

```
SMS · Ana Souza
A reunião passou para as 15h
```
```
WhatsApp · Rafael · Família
Rafael: Jantar às 7?
```
```
Chamada perdida · +55 11 0000-0000
```

- Um alerta de Encaminhar se não lida com remetente e conteúdo desativados fica assim: `SMS · notificações não lidas`.
- Se um alerta for enviado mais de 5 minutos depois que a notificação chegou, o horário original é adicionado ao final da primeira linha, assim: `· recebido 14:10` (com a data, se não foi hoje).
- Em outros apps, o nome do app aparece no lugar do tipo (ex.: `WhatsApp · ...`).

## 7. Como ler a linha de status

O resultado mais recente aparece embaixo das configurações do Telegram e do e-mail.

| O que aparece | O que significa |
|---|---|
| enviado | Foi enviado |
| nova tentativa em N min | Falhou (por exemplo, por um problema de rede) e vai tentar de novo depois de 1, 5, 15 e 30 minutos |
| interrompido | Um erro que tentar de novo não resolve (token, senha etc.), então parou |
| expirado após 1 hora | Não foi possível enviar por mais de uma hora, então desistiu |
| resposta perdida · possível duplicata | Foi enviado, mas a confirmação não voltou. O mesmo alerta pode chegar duas vezes |
| Último ignorado · chamada perdida … | Coincidiu com um número a ignorar, então não foi enviado |
| Último eco ignorado · … | Uma mensagem encaminhada voltou a este celular como notificação, então não foi enviada de novo |

## 8. Privacidade e segurança

- O MissRelay **não tem servidor.** O celular envia direto para os servidores do Telegram ou para o seu servidor de e-mail.
- Se você ativar remetente ou conteúdo, essas informações **ficam no chat do Telegram ou na caixa de e-mail que recebe.** Com eles desativados, só é enviado o fato de que, por exemplo, "chegou um SMS".
- O token do bot e a senha de app são criptografados com o armazenamento seguro do celular (Android Keystore).
- O conteúdo das notificações não é guardado no celular. Só os horários são registrados, para saber quais mensagens já foram enviadas.
- Para a lista de "mensagens recentes", só são registrados o **nome do app e o horário** das notificações de mensagens (guardados por 30 dias e nunca enviados para lugar nenhum).
- Se uma mensagem encaminhada voltar como notificação no Telegram ou em um app de e-mail deste celular, ela não é enviada de novo. Para isso, a primeira linha das mensagens enviadas nos últimos 10 minutos fica guardada por pouco tempo, só na memória.
- Sem anúncios e sem ferramentas de análise.
- No Android 15 e mais recentes, conteúdo sensível das notificações, como códigos de verificação, pode ficar oculto para outros apps. Nesse caso, o alerta é enviado sem o conteúdo.

## 9. Pausar e desativar

- **Parar o encaminhamento automático agora** · Para na hora e cancela todas as notificações em espera e as novas tentativas.
- Desative **Encaminhamento automático** e toque em **Salvar configurações** · Tem o mesmo efeito.
- Para parar de vez, desative o **acesso a notificações** do MissRelay nas configurações do celular ou desinstale o app.
- Os botões de teste funcionam mesmo com o encaminhamento automático desativado.

## 10. Idioma

<img src="{{ site.baseurl }}/manual-img/pt-BR/6-languages.jpg" alt="Idioma" width="300">

Em **Idioma**, no topo da tela de configurações, escolha Padrão do sistema ou um dos 12 idiomas (English, Español, Português (Brasil), Français, Deutsch, Türkçe, Русский, Українська, Bahasa Indonesia, Tiếng Việt, 한국어, 日本語). O texto encaminhado (como "SMS" e "Chamada perdida") também segue esse idioma. No Android 12 e anteriores, o app segue o idioma do celular.

## 11. Gratuito e Pro

| | Gratuito | Pro |
|---|---|---|
| Chamadas perdidas, SMS | ✓ | ✓ |
| Outros apps | 1 | Ilimitados |
| Receber no Telegram | ✓ | ✓ |
| Receber por e-mail, também junto com o Telegram | | ✓ |
| Encaminhar na hora / se não lida | ✓ | ✓ |
| Incluir remetente e conteúdo | ✓ | ✓ |
| Avisos de bateria | ✓ | ✓ |
| Números em vez de nomes, números a ignorar | | ✓ |
| Encaminhar notificações que não são mensagens | | ✓ |

O Pro é uma compra única. Com a mesma conta do Google, ele é restaurado automaticamente depois de reinstalar o app ou em um celular novo. Se você voltar para a versão gratuita, as suas configurações do Pro não são apagadas; elas ficam desativadas e voltam como estavam quando você comprar de novo.

## 12. Solução de problemas

**A mensagem de teste não chega (Telegram)**
- "Falha no envio · verifique a rede e o token": copie o token de novo e digite outra vez. Verifique também a sua conexão com a internet.
- "Falha no envio · HTTP 400/403": o ID do chat está errado, ou você não tocou em **Começar (/start)** no chat com o bot. Tente preencher de novo com **Encontrar ID do chat automaticamente**.

**O e-mail de teste não chega**
- "falha no login · verifique o endereço e a senha de app": confira se você digitou a **senha de app**, e não a sua senha normal.
- "login recusado · verifique a configuração SMTP da conta": Naver, Daum, Kakao e Nate precisam de IMAP/SMTP ativado nas configurações do e-mail.
- "falha na conexão segura": verifique o endereço do servidor, a porta e a criptografia que você digitou em Personalizado.
- Olhe a pasta de spam.

**O encaminhamento automático não chega**
- Confira se o topo da tela mostra "Acesso a notificações permitido", se **Encaminhamento automático** está ativado lá embaixo e se você tocou em **Salvar configurações**.
- Com Encaminhar se não lida, confira se você não abriu nem dispensou a notificação dentro do tempo de espera.
- Confira se o app mostra uma notificação no celular. Chats silenciados não são encaminhados.
- Em outros apps, confira se você escolheu o app em **Escolher apps**.
- Em alguns celulares, a economia de bateria pode bloquear o trabalho em segundo plano. Pode ajudar definir Configurações do celular → Aplicativos → MissRelay → Bateria como **Sem restrições**.

**O mesmo alerta chega duas vezes**
- Se a linha de status mostrou "resposta perdida · possível duplicata", ele foi enviado de novo por causa de um problema de rede.
- Se o Telegram e o e-mail estiverem ativados, você recebe um de cada.

**Os números não aparecem no lugar dos nomes**
- A maioria dos apps de mensagens não informa números.
- Na versão 1.0, as chamadas perdidas de contatos salvos mostram o nome (ainda não dá para trocar por números).

## 13. Limites conhecidos

- Ele funciona a partir das notificações, então, dependendo do fabricante do celular e da versão do app, pode deixar algo passar ou interpretar errado. Foi testado em um Galaxy S20 FE (Android 13) com Samsung Phone, Samsung Messages e KakaoTalk.
- Depois de reiniciar o celular, ou se o app for forçado a parar, as notificações em espera e as novas tentativas podem se perder.
- Quando várias chamadas perdidas são agrupadas em uma única notificação ("3 chamadas perdidas"), só a mais recente é usada.

## 14. Contato

Envie perguntas, relatos de bugs, sugestões e correções de tradução pelo [GitHub Issues](https://github.com/textrix/missrelay-pub/issues/new/choose). Escolha o formulário adequado e preencha todos os campos. Você pode escrever em português.

As issues são públicas. Nunca publique o seguinte; substitua por `xxx`, também nas capturas de tela: Token do bot, Senha de app, ID do chat privado, endereços de e-mail, números de telefone, nomes de contatos, conteúdo das mensagens.

Para o que você não pode compartilhar publicamente, use o e-mail da [Política de Privacidade (em inglês)](https://textrix.github.io/missrelay-pub/privacy/).
