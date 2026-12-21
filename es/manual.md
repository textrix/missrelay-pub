---
title: "Guía de uso de MissRelay"
lang: es
permalink: /es/manual/
---

# Guía de uso de MissRelay

> 2026-12-20 · Para la versión 1.0 de la app. Las funciones marcadas como **Pro** en las tablas se desbloquean al comprar Pro.

## 1. Qué hace MissRelay

Cuando dejas el teléfono en casa o el teléfono del trabajo está en la mochila, MissRelay te avisa en otro lugar **solo de lo que te perdiste**.

- Reenvía llamadas perdidas, mensajes de texto y notificaciones de apps de mensajería como WhatsApp, Signal o LINE a **Telegram** o al **correo**.
- Puedes hacer que reenvíe solo las notificaciones que **no revisaste en 1 minuto (o el tiempo que elijas)**, para que no te lleguen montones de mensajes que recibiste mientras mirabas el teléfono.
- No hay ningún servidor de por medio. El teléfono envía directamente a tu propio bot de Telegram y a tu propia cuenta de correo. Sin anuncios.

Lo que no puede hacer:

- No puede saber nada que **no muestre una notificación** en el teléfono. Los chats silenciados y las apps que ocultan la vista previa de los mensajes no envían el contenido, o no envían nada.
- No puede enviar mientras el teléfono está apagado o sin conexión (reintenta durante un tiempo cuando vuelve a tener conexión).
- No puede responder. Solo te avisa.

## 2. Empieza en 5 minutos

<img src="{{ site.baseurl }}/manual-img/es/1-top.jpg" alt="Empieza en 5 minutos" width="300">

1. **Permite el acceso a notificaciones** · Abre la app, toca **Ajustes de acceso a notificaciones** y activa MissRelay. Listo cuando en la parte de arriba de la pantalla diga "Acceso a notificaciones permitido".
2. **Elige dónde recibir** · Configura Telegram ([sección 3](#3-recibir-en-telegram)), correo ([sección 4](#4-recibir-por-correo--pro)) o ambos, y comprueba la entrega con **Enviar mensaje de prueba** / **Enviar correo de prueba**.
3. **Elige qué reenviar** · En **Reglas de reenvío**, configura las llamadas perdidas, los SMS y otras apps ([sección 5](#5-reglas-de-reenvío)).
4. **Actívalo** · Activa **Reenvío automático** abajo y toca **Guardar ajustes**. Listo cuando veas "Guardado · se aplica a nuevas notificaciones".

Los cambios solo se aplican después de tocar **Guardar ajustes**. Al guardar se cancelan las notificaciones que estaban en espera, y las nuevas notificaciones siguen los nuevos ajustes.

## 3. Recibir en Telegram

Necesitas una cuenta de Telegram y un **bot** que solo uses tú. Crear un bot es gratis y toma un minuto.

### 3-1. Crear un bot

1. En Telegram, busca **@BotFather** y abre el chat (la cuenta oficial con la marca de verificación azul).
2. Envía `/newbot` y elige un nombre para el bot y un nombre de usuario que termine en `_bot`.
3. Copia el **token** que te da BotFather (se ve así: `123456789:AA...`).
   El token funciona como una contraseña. No se lo muestres a nadie.
4. Un bot solo puede escribirte después de que tú le escribas primero. Lo harás en el siguiente paso.

### 3-2. Agregarlo a la app

<img src="{{ site.baseurl }}/manual-img/es/2-telegram-email.jpg" alt="Agregarlo a la app" width="300">

1. Activa **Enviar por Telegram**.
2. Escribe el **Token del bot**.
3. En el **Telegram donde quieres recibir los avisos** (otro teléfono o una computadora), abre el chat con tu bot y toca **Iniciar (/start)** o envía cualquier mensaje.
4. En la app, toca **Buscar ID del chat automáticamente**. Verás "Encontrado: nombre" y el campo **ID del chat privado** se rellena. Comprueba que el nombre sea el tuyo.
5. Toca **Enviar mensaje de prueba**. Si llega "MissRelay · prueba de conexión" a Telegram, funciona.
6. Toca **Guardar ajustes** abajo para conservarlo.

- Los mensajes enviados a un bot se quedan en los servidores de Telegram solo 24 horas. Toca el botón poco después de enviar el mensaje.
- Cualquiera puede buscar el nombre de usuario de un bot, así que otra persona podría haberle escrito a tu bot. Si le escribieron varias personas, la app rellena la más reciente y te lo indica, así que revisa siempre el nombre.
- Si ves "Este bot usa un webhook, así que no se pueden leer sus chats", el bot se usa para otra cosa. Crea un bot nuevo solo para los avisos.
- Para escribirlo tú mismo: abre `https://api.telegram.org/bot<token>/getUpdates` en un navegador y usa el número que aparece después de `"chat":{"id":` en el resultado.

El token se guarda cifrado en el teléfono y no se vuelve a mostrar ("Token guardado · escríbelo solo para cambiarlo"). Escríbelo otra vez solo si quieres cambiarlo.

> Te recomendamos leer los avisos de Telegram en **otro dispositivo** (otro teléfono o una computadora). Si los recibes en Telegram en el mismo teléfono, solo te llega la notificación dos veces. En ese caso, la app no vuelve a reenviar la notificación que regresa ([sección 8](#8-privacidad-y-seguridad)).

## 4. Recibir por correo · Pro

MissRelay **envía correo desde tu propia cuenta de correo a ti mismo** (o a otra dirección). Para eso necesitas una **contraseña de aplicación** de esa cuenta de correo.

### 4-1. ¿Qué es una contraseña de aplicación?

No es la contraseña que usas para iniciar sesión. Es una **contraseña aparte que tu servicio de correo crea para otros programas**. La mayoría de los servicios piden activar la verificación en dos pasos antes de poder crear una. Si más adelante eliminas esa contraseña de aplicación, MissRelay también pierde el acceso.

Una contraseña de aplicación es la llave de todo ese buzón. Se guarda cifrada en el teléfono, pero te recomendamos una **cuenta de correo aparte solo para avisos**.

### 4-2. Preparar cada servicio

<img src="{{ site.baseurl }}/manual-img/es/5-mail-providers.jpg" alt="Preparar cada servicio" width="300">

Cuando escribes tu dirección, el servicio se elige automáticamente y los pasos de configuración aparecen en pantalla. Gmail aparece primero y luego los servicios del país de tu teléfono.

| Servicio | Qué hacer |
|---|---|
| Gmail | Cuenta de Google → Seguridad → activa la Verificación en dos pasos y luego crea una **Contraseña de aplicación** |
| iCloud | Cuenta de Apple → Inicio de sesión y seguridad → **Contraseñas específicas de apps** |
| Yahoo | Seguridad de la cuenta → Contraseñas de aplicaciones |
| AOL | Seguridad de la cuenta → Contraseñas de aplicaciones |
| Zoho Mail | Con la verificación en dos pasos activada, Zoho Accounts → Seguridad → Contraseñas específicas de aplicación (cuentas de zoho.com; para otras regiones usa Personalizado) |
| GMX, WEB.DE | Configuración → POP3 & IMAP: permite el acceso desde programas de correo externos; con la verificación en dos pasos activada, usa una contraseña específica de aplicación |
| T-Online | Configuración de inicio de sesión de Telekom: contraseña para programas de correo (E-Mail-Passwort) |
| Yandex | Yandex ID → Seguridad → Contraseñas de aplicaciones (para Correo), y en la configuración del correo permite el acceso desde programas de correo |
| Mail.ru | Configuración → Seguridad → Contraseñas para aplicaciones externas (se necesita un número de teléfono vinculado) |
| ukr.net | En la configuración del correo, permite el acceso desde programas de correo (IMAP) |
| Yahoo! JAPAN | Configuración del correo → permite el acceso IMAP/POP/SMTP |
| Naver, Daum, Kakao Mail, Nate (Corea) | En la configuración del correo, activa IMAP/SMTP; Naver, Daum y Kakao también necesitan una contraseña de aplicación después de activar la verificación en dos pasos |
| Personalizado | Correo del trabajo y otros. Escribe la dirección del servidor, el puerto y el cifrado (465 TLS desde el inicio / 587 STARTTLS) |

**No compatibles:** Las cuentas de Outlook, Hotmail y Microsoft 365 de empresa bloquean el acceso con contraseñas de aplicación, así que no se pueden usar. Tampoco se conecta a servidores de correo sin cifrado.

### 4-3. Agregarlo a la app

1. Activa **Enviar por correo**.
2. Escribe la **Dirección del remitente (cuenta de acceso)** y la **Contraseña de aplicación**. Si la contraseña de aplicación tiene espacios, puedes escribirla tal cual.
3. Deja vacío el **Destinatario** para enviártelo a ti.
4. Comprueba la entrega con **Enviar correo de prueba**. Revisa también la carpeta de spam.

El **asunto es la primera línea** del texto reenviado y el cuerpo es el resto. El remitente aparece como "MissRelay".

## 5. Reglas de reenvío

### 5-1. Llamadas perdidas

<img src="{{ site.baseurl }}/manual-img/es/3-rules.jpg" alt="Llamadas perdidas" width="300">

| Ajuste | Descripción | |
|---|---|---|
| Reenviar llamadas perdidas al instante | Envía en cuanto la app de teléfono predeterminada muestra una notificación de llamada perdida | |
| Incluir quién llama | El nombre si el número está en tus contactos; si no, el número | |
| Prefijos de número a ignorar | P. ej., `1800,1900`. No se reenvían las llamadas perdidas de números que empiezan así | Pro |

- Las reglas de ignorar solo se aplican a las llamadas perdidas.
- Los números guardados en tus contactos aparecen solo como nombres en la notificación de la app de teléfono, así que las reglas de ignorar no los detectan. Usa las reglas de ignorar para números que no estén en tus contactos.
- Mostrar el número en vez del nombre del contacto en las llamadas perdidas requiere el permiso de registro de llamadas, así que no está en la versión 1.0.
- No se distingue entre llamadas sin contestar y llamadas rechazadas (depende de la notificación de la app de teléfono).

### 5-2. SMS (app de SMS predeterminada)

| Ajuste | Descripción | |
|---|---|---|
| No reenviar / Reenviar al instante / Reenviar si no se lee | Consulta [5-4](#5-4-reenviar-al-instante-y-reenviar-si-no-se-lee) | |
| Espera (minutos) | Cuánto espera Reenviar si no se lee, de 1 a 1440 minutos | |
| Incluir remitente | Nombre del contacto o número | |
| Mostrar número en vez de nombre | Envía el número incluso para contactos guardados (sin permisos adicionales) | Pro |
| Incluir contenido | Envía también el texto del mensaje | |

### 5-3. Otras apps (WhatsApp, Signal, LINE y más)

<img src="{{ site.baseurl }}/manual-img/es/4-apps.jpg" alt="Otras apps (WhatsApp, Signal, LINE y más)" width="300">

1. Toca **Elegir apps** y elige las apps de las que quieres recibir avisos. Las apps que mostraron notificaciones de mensajes hace poco aparecen arriba, marcadas como "mensajes recientes".
2. Todas las apps elegidas **comparten** las reglas de abajo (modo de reenvío, espera, remitente, contenido).

| Ajuste | Descripción | |
|---|---|---|
| 1 app | | Gratis |
| 2 o más apps | | Pro |
| Incluir remitente | Y el nombre del chat en los grupos | |
| Incluir contenido | El texto del mensaje | |
| Reenviar también las notificaciones que no son mensajes de las apps elegidas | De forma predeterminada solo se envían las notificaciones de mensajes. Actívalo para enviar también las demás notificaciones de la app (p. ej., un correo nuevo en una app de correo) | Pro |

- La mayoría de las apps de mensajería **no dan números de teléfono**, así que solo se envían nombres.
- Tus propias respuestas no se reenvían.
- Los mensajes ya reenviados del mismo chat no se vuelven a enviar; solo se envían los nuevos.

### 5-4. Reenviar al instante y Reenviar si no se lee

- **Reenviar al instante** · Envía en el momento en que aparece la notificación.
- **Reenviar si no se lee** · Envía solo si la notificación **sigue ahí** pasado el **tiempo de espera**. Si lees el mensaje o descartas la notificación antes, no se envía nada.
  - Es muy útil con las apps de mensajería que borran la notificación del teléfono cuando lees el chat en una computadora.
  - Con el ahorro de batería activo, puede llegar unos minutos tarde.

### 5-5. Batería

Activa **Avisar cuando quede poca batería**, elige los niveles junto a **Avisar al** (20 % y 10 % vienen activados) y toca **Guardar ajustes**.

- Cada nivel se envía **una sola vez** por descarga. Si la batería sube y baja alrededor del 20 %, no se vuelve a enviar.
- No se envía nada mientras se carga. Tras cargar un 10 % por encima de un nivel (por ejemplo, hasta el 30 % para el aviso del 20 %), ese nivel puede volver a enviarse.
- **Avisar cuando termine de cargar** envía un mensaje por carga. Los teléfonos que dejan de cargar antes para proteger la batería quizá nunca indiquen carga completa.
- El teléfono avisa a MissRelay cada vez que cambia la batería. La app no comprueba nada periódicamente, así que casi no gasta batería.
- Los avisos de batería son gratis y llegan al mismo chat de Telegram o correo, solo con **Reenvío automático** activado.

```
Batería baja · 10 %
```

## 6. Cómo se ven los mensajes reenviados

La primera línea es `tipo · remitente · nombre del chat`, y el contenido empieza en la línea siguiente (solo se incluyen los elementos que activaste).

```
SMS · Lucía Gómez
La reunión se pasó a las 3 p. m.
```
```
WhatsApp · Diego · Familia
Diego: ¿Cenamos a las 7?
```
```
Llamada perdida · +52 55 0000 0000
```

- Un aviso de Reenviar si no se lee con el remitente y el contenido desactivados se ve así: `SMS · notificaciones sin leer`.
- Si un aviso se envía más de 5 minutos después de que llegó la notificación, se agrega la hora original al final de la primera línea, así: `· recibido 14:10` (con la fecha si no fue hoy).
- En otras apps, el nombre de la app ocupa el lugar del tipo (p. ej., `WhatsApp · ...`).

## 7. Cómo leer la línea de estado

El último resultado aparece debajo de los ajustes de Telegram y de correo.

| Lo que se muestra | Qué significa |
|---|---|
| enviado | Se envió |
| reintento en N min | Falló (por ejemplo, por un problema de red) y se volverá a intentar después de 1, 5, 15 y 30 minutos |
| detenido | Un error que reintentar no arregla (token, contraseña, etc.), así que se detuvo |
| caducado tras 1 hora | No se pudo enviar durante más de una hora, así que se abandonó |
| respuesta perdida · posible duplicado | Se envió, pero no llegó la confirmación. Es posible que el mismo aviso llegue dos veces |
| Último ignorado · llamada perdida … | Coincidió con un número a ignorar, así que no se envió |
| Último eco omitido · … | Un mensaje reenviado volvió a este teléfono como notificación, así que no se envió otra vez |

## 8. Privacidad y seguridad

- MissRelay **no tiene servidor.** El teléfono envía directamente a los servidores de Telegram o a tu servidor de correo.
- Si activas el remitente o el contenido, esa información **queda en el chat de Telegram o en el buzón que lo recibe.** Si están desactivados, solo se envía el hecho de que, por ejemplo, "llegó un SMS".
- El token del bot y la contraseña de aplicación se cifran con el almacenamiento seguro del teléfono (Android Keystore).
- El contenido de las notificaciones no se guarda en el teléfono. Solo se registran las horas, para saber qué mensajes ya se enviaron.
- Para la lista de "mensajes recientes", solo se registran el **nombre de la app y la hora** de las notificaciones de mensajes (se guardan 30 días y nunca se envían a ninguna parte).
- Si un mensaje reenviado vuelve como notificación en Telegram o en una app de correo de este teléfono, no se envía otra vez. Para esto, la primera línea de los mensajes enviados en los últimos 10 minutos se guarda brevemente, solo en memoria.
- Sin anuncios ni herramientas de analítica.
- En Android 15 y posteriores, el contenido sensible de las notificaciones, como los códigos de verificación, puede ocultarse a otras apps. En ese caso, el aviso se envía sin el contenido.

## 9. Pausar y desactivar

- **Detener el reenvío automático ya** · Se detiene al instante y cancela todas las notificaciones en espera y los reintentos.
- Desactiva **Reenvío automático** y toca **Guardar ajustes** · Tiene el mismo efecto.
- Para detenerlo por completo, desactiva el **acceso a notificaciones** de MissRelay en los ajustes del teléfono, o desinstala la app.
- Los botones de prueba funcionan aunque el reenvío automático esté desactivado.

## 10. Idioma

<img src="{{ site.baseurl }}/manual-img/es/6-languages.jpg" alt="Idioma" width="300">

En **Idioma**, en la parte de arriba de la pantalla de ajustes, elige Predeterminado del sistema o uno de los 12 idiomas (English, Español, Português (Brasil), Français, Deutsch, Türkçe, Русский, Українська, Bahasa Indonesia, Tiếng Việt, 한국어, 日本語). El texto reenviado (como "SMS" y "Llamada perdida") también sigue este idioma. En Android 12 y anteriores, la app sigue el idioma del teléfono.

## 11. Gratis y Pro

| | Gratis | Pro |
|---|---|---|
| Llamadas perdidas, SMS | ✓ | ✓ |
| Otras apps | 1 | Ilimitadas |
| Recibir en Telegram | ✓ | ✓ |
| Recibir por correo, también junto con Telegram | | ✓ |
| Reenviar al instante / si no se lee | ✓ | ✓ |
| Incluir remitente y contenido | ✓ | ✓ |
| Avisos de batería | ✓ | ✓ |
| Números en vez de nombres, números a ignorar | | ✓ |
| Reenviar notificaciones que no son mensajes | | ✓ |

Pro es un pago único. Con la misma cuenta de Google se restaura automáticamente al reinstalar la app o en un teléfono nuevo. Si vuelves a la versión gratuita, tus ajustes de Pro no se borran; quedan desactivados y vuelven tal como estaban cuando compras otra vez.

## 12. Solución de problemas

**No llega el mensaje de prueba (Telegram)**
- "Error al enviar · revisa la red y el token": copia el token otra vez y vuelve a escribirlo. Revisa también tu conexión a internet.
- "Error al enviar · HTTP 400/403": el ID del chat es incorrecto, o no tocaste **Iniciar (/start)** en el chat con el bot. Intenta rellenarlo otra vez con **Buscar ID del chat automáticamente**.

**No llega el correo de prueba**
- "error de inicio de sesión · revisa la dirección y la contraseña de aplicación": asegúrate de haber escrito la **contraseña de aplicación** y no tu contraseña normal.
- "inicio de sesión rechazado · revisa el ajuste SMTP de la cuenta": Naver, Daum, Kakao y Nate necesitan tener IMAP/SMTP activado en la configuración del correo.
- "falló la conexión segura": revisa la dirección del servidor, el puerto y el cifrado que escribiste en Personalizado.
- Revisa la carpeta de spam.

**No llega el reenvío automático**
- Comprueba que en la parte de arriba de la pantalla diga "Acceso a notificaciones permitido", que **Reenvío automático** esté activado abajo y que hayas tocado **Guardar ajustes**.
- Con Reenviar si no se lee, comprueba que no abriste ni descartaste la notificación dentro del tiempo de espera.
- Comprueba que la app muestre una notificación en el teléfono. Los chats silenciados no se reenvían.
- En otras apps, comprueba que elegiste la app en **Elegir apps**.
- En algunos teléfonos, el ahorro de batería puede bloquear el trabajo en segundo plano. Puede ayudar poner Ajustes del teléfono → Aplicaciones → MissRelay → Batería en **Sin restricciones**.

**El mismo aviso llega dos veces**
- Si la línea de estado decía "respuesta perdida · posible duplicado", se volvió a enviar por un problema de red.
- Si tienes activados Telegram y correo, recibes uno por cada uno.

**No aparecen números en vez de nombres**
- La mayoría de las apps de mensajería no dan números.
- En la versión 1.0, las llamadas perdidas de contactos guardados muestran el nombre (todavía no se puede cambiar a números).

## 13. Límites conocidos

- Funciona a partir de las notificaciones, así que, según el fabricante del teléfono y la versión de la app, puede pasar algo por alto o interpretarlo mal. Se comprobó en un Galaxy S20 FE (Android 13) con Samsung Phone, Samsung Messages y KakaoTalk.
- Después de reiniciar el teléfono, o si se fuerza la detención de la app, pueden perderse las notificaciones en espera y los reintentos.
- Cuando varias llamadas perdidas se juntan en una sola notificación ("3 llamadas perdidas"), solo se usa la más reciente.

## 14. Contacto

Envía preguntas, reportes de errores, sugerencias y correcciones de traducción en [GitHub Issues](https://github.com/textrix/missrelay-pub/issues/new/choose). Elige el formulario adecuado y completa todos los campos. Puedes escribir en español.

Los issues son públicos. Nunca publiques lo siguiente; reemplázalo por `xxx`, también en las capturas de pantalla: Token del bot, Contraseña de aplicación, ID del chat privado, direcciones de correo, números de teléfono, nombres de contactos, contenido de los mensajes.

Para lo que no puedas compartir públicamente, usa la dirección de correo de la [Política de privacidad (en inglés)](https://textrix.github.io/missrelay-pub/privacy/).
