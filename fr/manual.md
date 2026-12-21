---
title: "Guide d'utilisation de MissRelay"
lang: fr
permalink: /fr/manual/
---

# Guide d'utilisation de MissRelay

> 2026-12-20 · Pour la version 1.0 de l'application. Les fonctions marquées **Pro** dans les tableaux sont débloquées par l'achat de Pro.

## 1. Ce que fait MissRelay

Quand vous laissez votre téléphone à la maison, ou que votre téléphone professionnel reste au fond du sac, MissRelay vous signale **uniquement ce que vous avez manqué**, ailleurs.

- Il transfère les appels manqués, les SMS et les notifications de messageries comme WhatsApp, Signal ou LINE vers **Telegram** ou par **e-mail**.
- Vous pouvez ne transférer que les notifications **non consultées depuis 1 minute (ou le délai de votre choix)**, pour ne pas être submergé par les messages arrivés pendant que vous regardiez le téléphone.
- Aucun serveur intermédiaire. Le téléphone envoie directement à votre propre bot Telegram et à votre propre compte e-mail. Aucune publicité.

Ce qu'il ne peut pas faire :

- Il ne peut rien savoir de ce qui **n'affiche pas de notification** sur le téléphone. Les discussions en sourdine et les applis qui masquent l'aperçu des messages n'envoient aucun contenu, voire rien du tout.
- Il ne peut pas envoyer tant que le téléphone est éteint ou hors ligne (il réessaie pendant un moment une fois la connexion revenue).
- Il ne peut pas répondre. Il se contente de vous prévenir.

## 2. Démarrer en 5 minutes

<img src="{{ site.baseurl }}/manual-img/fr/1-top.jpg" alt="Démarrer en 5 minutes" width="300">

1. **Autoriser l'accès aux notifications** · Ouvrez l'application, appuyez sur **Paramètres d'accès aux notifications** et activez MissRelay. C'est bon quand le haut de l'écran indique « Accès aux notifications autorisé ».
2. **Choisir où recevoir** · Configurez Telegram ([section 3](#3-recevoir-dans-telegram)), l'e-mail ([section 4](#4-recevoir-par-e-mail--pro)) ou les deux, puis vérifiez la réception avec **Envoyer un message test** / **Envoyer un e-mail test**.
3. **Choisir quoi transférer** · Sous **Règles de transfert**, configurez les appels manqués, les SMS et les autres applis ([section 5](#5-règles-de-transfert)).
4. **Activer** · Activez **Transfert automatique** en bas de l'écran et appuyez sur **Enregistrer les paramètres**. C'est bon quand vous voyez « Enregistré · s'applique aux nouvelles notifications ».

Les modifications ne s'appliquent qu'après avoir appuyé sur **Enregistrer les paramètres**. L'enregistrement annule les notifications en attente, et les nouvelles notifications suivent les nouveaux paramètres.

## 3. Recevoir dans Telegram

Il vous faut un compte Telegram et un **bot** que vous êtes seul à utiliser. Créer un bot est gratuit et prend une minute.

### 3-1. Créer un bot

1. Dans Telegram, cherchez **@BotFather** et ouvrez la discussion (le compte officiel avec une coche bleue).
2. Envoyez `/newbot`, puis choisissez un nom pour le bot et un nom d'utilisateur se terminant par `_bot`.
3. Copiez le **jeton** que BotFather vous donne (il ressemble à `123456789:AA...`).
   Le jeton fonctionne comme un mot de passe. Ne le montrez à personne.
4. Un bot ne peut vous écrire qu'après que vous lui avez écrit en premier. Vous le ferez à l'étape suivante.

### 3-2. L'ajouter à l'application

<img src="{{ site.baseurl }}/manual-img/fr/2-telegram-email.jpg" alt="L'ajouter à l'application" width="300">

1. Activez **Envoyer via Telegram**.
2. Saisissez le **Jeton du bot**.
3. Dans le **Telegram où vous voulez recevoir les alertes** (un autre téléphone ou un ordinateur), ouvrez la discussion avec votre bot et appuyez sur **Démarrer (/start)** ou envoyez n'importe quel message.
4. Dans l'application, appuyez sur **Trouver l'ID automatiquement**. Vous verrez « Trouvé : nom » et le champ **ID de la discussion privée** sera rempli. Vérifiez que le nom est bien le vôtre.
5. Appuyez sur **Envoyer un message test**. Si « MissRelay · test de connexion » arrive dans Telegram, tout fonctionne.
6. Appuyez sur **Enregistrer les paramètres** en bas de l'écran pour conserver la configuration.

- Les messages envoyés à un bot ne restent que 24 heures sur les serveurs de Telegram. Appuyez sur le bouton peu après avoir envoyé le message.
- N'importe qui peut rechercher le nom d'utilisateur d'un bot, donc quelqu'un d'autre a pu écrire à votre bot. Si plusieurs personnes l'ont fait, l'application renseigne la plus récente et vous le signale : vérifiez donc toujours le nom.
- Si vous voyez « Ce bot utilise un webhook, ses discussions ne peuvent donc pas être lues », le bot sert déjà à autre chose. Créez un nouveau bot réservé aux alertes.
- Pour saisir l'ID vous-même : ouvrez `https://api.telegram.org/bot<jeton>/getUpdates` dans un navigateur et utilisez le nombre qui suit `"chat":{"id":` dans le résultat.

Le jeton est stocké chiffré sur le téléphone et n'est plus jamais affiché (« Jeton enregistré · saisir pour modifier »). Ne le saisissez à nouveau que pour le changer.

> Nous vous conseillons de lire les alertes dans Telegram sur un **autre appareil** (un autre téléphone ou un ordinateur). Si vous les recevez dans Telegram sur le même téléphone, vous recevez simplement la notification deux fois. Dans ce cas, l'application ne transfère pas à nouveau la notification qui revient ([section 8](#8-confidentialité-et-sécurité)).

## 4. Recevoir par e-mail · Pro

MissRelay **envoie un e-mail depuis votre propre compte de messagerie vers vous-même** (ou vers une autre adresse). Il vous faut un **mot de passe d'application** pour ce compte.

### 4-1. Qu'est-ce qu'un mot de passe d'application ?

Ce n'est pas le mot de passe que vous utilisez pour vous connecter. C'est un **mot de passe distinct que votre service de messagerie crée pour d'autres programmes**. La plupart des services exigent la validation en deux étapes avant de pouvoir en créer un. Si vous supprimez plus tard ce mot de passe d'application, MissRelay perd aussi l'accès.

Un mot de passe d'application est une clé qui ouvre toute la boîte mail. Il est stocké chiffré sur le téléphone, mais nous recommandons un **compte de messagerie distinct réservé aux alertes**.

### 4-2. Préparer chaque service

<img src="{{ site.baseurl }}/manual-img/fr/5-mail-providers.jpg" alt="Préparer chaque service" width="300">

Quand vous saisissez votre adresse, le service est détecté automatiquement et les étapes de configuration s'affichent à l'écran. Gmail apparaît en premier, puis les services du pays de votre téléphone.

| Service | Que faire |
|---|---|
| Gmail | Compte Google → Sécurité → activez la Validation en deux étapes, puis créez un **mot de passe d'application** |
| iCloud | Compte Apple → Connexion et sécurité → **Mots de passe pour app** |
| Yahoo | Sécurité du compte → Mots de passe d'application |
| AOL | Sécurité du compte → Mots de passe d'application |
| Zoho Mail | Avec la validation en deux étapes activée, Zoho Accounts → Sécurité → mots de passe spécifiques à l'application (comptes zoho.com ; pour les autres régions, utilisez Personnalisé) |
| GMX, WEB.DE | Paramètres → POP3 & IMAP : autorisez l'accès via des programmes de messagerie externes ; avec la validation en deux étapes activée, utilisez un mot de passe spécifique à l'application |
| T-Online | Paramètres de connexion Telekom : mot de passe pour les programmes de messagerie (E-Mail-Passwort) |
| Yandex | Yandex ID → Sécurité → Mots de passe d'application (pour Mail), et dans les paramètres de messagerie, autorisez l'accès aux clients de messagerie |
| Mail.ru | Paramètres → Sécurité → Mots de passe pour les applications externes (un numéro de téléphone associé est requis) |
| ukr.net | Dans les paramètres de messagerie, autorisez l'accès pour les programmes de messagerie (IMAP) |
| Yahoo! JAPAN | Paramètres de messagerie → autorisez l'accès IMAP/POP/SMTP |
| Naver, Daum, Kakao Mail, Nate (Corée) | Dans les paramètres de messagerie, activez IMAP/SMTP ; Naver, Daum et Kakao exigent aussi un mot de passe d'application après la validation en deux étapes |
| Personnalisé | Messagerie professionnelle et autres. Saisissez l'adresse du serveur, le port et le chiffrement (465 TLS dès le départ / 587 STARTTLS) |

**Non pris en charge :** les comptes Outlook, Hotmail et Microsoft 365 professionnels bloquent la connexion par mot de passe d'application et ne peuvent donc pas être utilisés. Les serveurs de messagerie sans chiffrement ne sont pas pris en charge non plus.

### 4-3. L'ajouter à l'application

1. Activez **Envoyer par e-mail**.
2. Saisissez l'**Adresse d'envoi (compte de connexion)** et le **Mot de passe d'application**. Si le mot de passe d'application contient des espaces, vous pouvez le saisir tel quel.
3. Laissez le champ **Destinataire** vide pour vous l'envoyer à vous-même.
4. Vérifiez la réception avec **Envoyer un e-mail test**. Regardez aussi dans le dossier des spams.

L'**objet correspond à la première ligne** du texte transféré et le corps contient le reste. Le nom de l'expéditeur s'affiche comme « MissRelay ».

## 5. Règles de transfert

### 5-1. Appels manqués

<img src="{{ site.baseurl }}/manual-img/fr/3-rules.jpg" alt="Appels manqués" width="300">

| Paramètre | Description | |
|---|---|---|
| Transférer immédiatement les appels manqués | Envoie dès que l'appli Téléphone par défaut affiche une notification d'appel manqué | |
| Inclure l'appelant | Le nom si le numéro figure dans vos contacts, sinon le numéro | |
| Préfixes à ignorer | Ex. `0162,0163`. Les appels manqués des numéros commençant ainsi ne sont pas transférés | Pro |

- Les règles d'exclusion ne s'appliquent qu'aux appels manqués.
- Les numéros enregistrés dans vos contacts n'apparaissent que sous forme de nom dans la notification de l'appli Téléphone, les règles d'exclusion ne les détectent donc pas. Utilisez-les pour les numéros absents de vos contacts.
- Afficher le numéro au lieu du nom du contact pour les appels manqués nécessite l'autorisation Journaux d'appels ; ce n'est donc pas disponible dans la version 1.0.
- Les appels sans réponse et les appels refusés ne sont pas distingués (l'application suit la notification de l'appli Téléphone).

### 5-2. SMS (appli SMS par défaut)

| Paramètre | Description | |
|---|---|---|
| Ne pas transférer / Transférer immédiatement / Transférer si non lu | Voir [5-4](#5-4-transférer-immédiatement-et-transférer-si-non-lu) | |
| Délai (minutes) | Durée d'attente de Transférer si non lu, de 1 à 1440 minutes | |
| Inclure l'expéditeur | Nom du contact ou numéro | |
| Afficher le numéro au lieu du nom | Envoie le numéro même pour les contacts enregistrés (aucune autorisation supplémentaire) | Pro |
| Inclure le contenu | Envoie aussi le texte du message | |

### 5-3. Autres applis (WhatsApp, Signal, LINE et autres)

<img src="{{ site.baseurl }}/manual-img/fr/4-apps.jpg" alt="Autres applis (WhatsApp, Signal, LINE et autres)" width="300">

1. Appuyez sur **Choisir des applis** et sélectionnez les applis dont vous voulez recevoir les alertes. Les applis ayant récemment affiché des notifications de messages apparaissent en haut, avec la mention « messages récents ».
2. Toutes les applis choisies **partagent** les règles ci-dessous (mode de transfert, délai, expéditeur, contenu).

| Paramètre | Description | |
|---|---|---|
| 1 appli | | Gratuit |
| 2 applis ou plus | | Pro |
| Inclure l'expéditeur | Et le nom du groupe pour les discussions de groupe | |
| Inclure le contenu | Le texte du message | |
| Transférer aussi les autres notifications des applis choisies | Par défaut, seules les notifications de messages sont envoyées. Activez cette option pour envoyer aussi les autres notifications de l'appli (par ex. un nouvel e-mail dans une appli de messagerie) | Pro |

- La plupart des messageries **ne fournissent pas les numéros de téléphone** : seuls les noms sont envoyés.
- Vos propres réponses ne sont pas transférées.
- Les messages déjà transférés depuis une même discussion ne sont pas renvoyés ; seuls les nouveaux le sont.

### 5-4. Transférer immédiatement et Transférer si non lu

- **Transférer immédiatement** · Envoie dès que la notification apparaît.
- **Transférer si non lu** · N'envoie que si la notification est **toujours là** après le **délai**. Si vous lisez le message ou fermez la notification avant, rien n'est envoyé.
  - Particulièrement utile pour les messageries qui effacent la notification du téléphone quand vous lisez la discussion sur un ordinateur.
  - En mode économie de batterie, l'envoi peut avoir quelques minutes de retard.

### 5-5. Batterie

Activez **Alerter quand la batterie est faible**, choisissez les seuils à côté de **Alerter à** (20 % et 10 % sont cochés par défaut), puis touchez **Enregistrer les paramètres**.

- Chaque seuil n'est envoyé **qu'une fois** par décharge. Osciller autour de 20 % ne le renvoie pas.
- Rien n'est envoyé pendant la charge. Après une recharge de 10 % au-dessus d'un seuil (par exemple jusqu'à 30 % pour l'alerte à 20 %), ce seuil peut être renvoyé.
- **Alerter quand la charge est terminée** envoie un message par charge. Les téléphones qui arrêtent la charge plus tôt pour protéger la batterie peuvent ne jamais signaler une charge complète.
- Le téléphone prévient MissRelay à chaque changement de batterie. L'appli ne vérifie rien à intervalles réguliers et ne consomme donc presque pas de batterie.
- Les alertes de batterie sont gratuites et arrivent dans le même chat Telegram ou la même boîte mail, seulement si **Transfert automatique** est activé.

```
Batterie faible · 10 %
```

## 6. À quoi ressemblent les messages transférés

La première ligne est `type · expéditeur · nom de la discussion`, et le contenu commence à la ligne suivante (seuls les éléments que vous avez activés sont inclus).

```
SMS · Julie Martin
La réunion est décalée à 15 h
```
```
WhatsApp · Lucas · Famille
Lucas : On dîne à 19 h ?
```
```
Appel manqué · 06 39 98 12 34
```

- Une alerte Transférer si non lu, avec l'expéditeur et le contenu désactivés, ressemble à `SMS · notifications non lues`.
- Si une alerte est envoyée plus de 5 minutes après l'arrivée de la notification, l'heure d'origine est ajoutée à la fin de la première ligne, par exemple `· reçu à 14:10` (avec la date si ce n'était pas aujourd'hui).
- Pour les autres applis, le nom de l'appli remplace le type (par ex. `WhatsApp · ...`).

## 7. Lire la ligne d'état

Le dernier résultat s'affiche sous les paramètres Telegram et e-mail.

| Affiché | Signification |
|---|---|
| envoyé | L'envoi a réussi |
| nouvel essai dans N min | L'envoi a échoué (par exemple, un problème de réseau) et sera retenté après 1, 5, 15 et 30 minutes |
| arrêté | Une erreur qu'un nouvel essai ne corrigera pas (jeton, mot de passe, etc.), l'envoi a donc été arrêté |
| expiré après 1 heure | L'envoi a été impossible pendant plus d'une heure, il a donc été abandonné |
| réponse perdue · doublon possible | Le message est parti mais aucune confirmation n'est revenue. La même alerte peut arriver deux fois |
| Dernier ignoré · appel manqué … | Correspondait à un numéro à ignorer, il n'a donc pas été envoyé |
| Dernier écho ignoré · … | Un message transféré est revenu sur ce téléphone sous forme de notification, il n'a donc pas été renvoyé |

## 8. Confidentialité et sécurité

- MissRelay **n'a pas de serveur.** Le téléphone envoie directement aux serveurs de Telegram ou à votre serveur de messagerie.
- Si vous activez l'expéditeur ou le contenu, ces informations **restent dans la discussion Telegram ou la boîte mail de réception.** S'ils sont désactivés, seul le fait que, par exemple, « un SMS est arrivé » est envoyé.
- Le jeton du bot et le mot de passe d'application sont chiffrés grâce au stockage sécurisé du téléphone (Android Keystore).
- Le contenu des notifications n'est pas stocké sur le téléphone. Seules les heures sont enregistrées, pour savoir quels messages ont déjà été envoyés.
- Pour la liste « messages récents », seuls le **nom de l'appli et l'heure** des notifications de messages sont enregistrés (conservés 30 jours, jamais envoyés nulle part).
- Si un message transféré revient sous forme de notification dans Telegram ou dans une appli de messagerie sur ce téléphone, il n'est pas renvoyé. Pour cela, la première ligne des messages envoyés au cours des 10 dernières minutes est conservée brièvement, en mémoire uniquement.
- Aucune publicité, aucun outil d'analyse.
- Sur Android 15 et versions ultérieures, le contenu sensible des notifications, comme les codes de vérification, peut être masqué aux autres applis. Dans ce cas, l'alerte est envoyée sans le contenu.

## 9. Suspendre et désactiver

- **Arrêter le transfert automatique** · Arrête immédiatement et annule toutes les notifications et tous les nouveaux essais en attente.
- Désactiver **Transfert automatique** puis appuyer sur **Enregistrer les paramètres** · Même effet.
- Pour tout arrêter, désactivez l'**accès aux notifications** de MissRelay dans les paramètres du téléphone, ou désinstallez l'application.
- Les boutons de test fonctionnent même quand le transfert automatique est désactivé.

## 10. Langue

<img src="{{ site.baseurl }}/manual-img/fr/6-languages.jpg" alt="Langue" width="300">

Sous **Langue**, en haut de l'écran des paramètres, choisissez « Langue par défaut du système » ou l'une des 12 langues (English, Español, Português (Brasil), Français, Deutsch, Türkçe, Русский, Українська, Bahasa Indonesia, Tiếng Việt, 한국어, 日本語). Le texte transféré (comme « SMS » et « Appel manqué ») suit aussi cette langue. Sur Android 12 et versions antérieures, l'application suit la langue du téléphone.

## 11. Gratuit et Pro

| | Gratuit | Pro |
|---|---|---|
| Appels manqués, SMS | ✓ | ✓ |
| Autres applis | 1 | Illimité |
| Réception dans Telegram | ✓ | ✓ |
| Réception par e-mail, aussi en même temps que Telegram | | ✓ |
| Transférer immédiatement / si non lu | ✓ | ✓ |
| Inclure l'expéditeur et le contenu | ✓ | ✓ |
| Alertes de batterie | ✓ | ✓ |
| Numéros au lieu des noms, numéros à ignorer | | ✓ |
| Transférer les notifications autres que les messages | | ✓ |

Pro est un achat unique. Avec le même compte Google, il est restauré automatiquement après une réinstallation ou sur un nouveau téléphone. Si vous revenez à la version gratuite, vos paramètres Pro ne sont pas supprimés : ils restent désactivés et reviennent tels quels si vous rachetez Pro.

## 12. Dépannage

**Le message test n'arrive pas (Telegram)**
- « Échec de l'envoi · vérifiez le réseau et le jeton » : copiez à nouveau le jeton et saisissez-le de nouveau. Vérifiez aussi votre connexion Internet.
- « Échec de l'envoi · HTTP 400/403 » : l'ID de discussion est incorrect, ou vous n'avez pas appuyé sur **Démarrer (/start)** dans la discussion avec le bot. Essayez de le renseigner à nouveau avec **Trouver l'ID automatiquement**.

**L'e-mail test n'arrive pas**
- « échec de la connexion · vérifiez l'adresse et le mot de passe d'application » : vérifiez que vous avez saisi le **mot de passe d'application** et non votre mot de passe habituel.
- « connexion refusée · vérifiez le paramètre SMTP du compte » : Naver, Daum, Kakao et Nate exigent l'activation d'IMAP/SMTP dans les paramètres de messagerie.
- « échec de la connexion sécurisée » : vérifiez l'adresse du serveur, le port et le chiffrement saisis pour Personnalisé.
- Regardez dans le dossier des spams.

**Le transfert automatique n'arrive pas**
- Vérifiez que le haut de l'écran indique « Accès aux notifications autorisé », que **Transfert automatique** est activé en bas, et que vous avez appuyé sur **Enregistrer les paramètres**.
- Avec Transférer si non lu, vérifiez que vous n'avez pas ouvert ou fermé la notification pendant le délai.
- Vérifiez que l'appli affiche bien une notification sur le téléphone. Les discussions en sourdine ne sont pas transférées.
- Pour les autres applis, vérifiez que vous avez sélectionné l'appli dans **Choisir des applis**.
- Sur certains téléphones, l'économie de batterie peut bloquer le travail en arrière-plan. Régler Paramètres du téléphone → Applications → MissRelay → Batterie sur **Non restreinte** peut aider.

**La même alerte arrive deux fois**
- Si la ligne d'état indiquait « réponse perdue · doublon possible », le message a été renvoyé à cause d'un problème de réseau.
- Si Telegram et l'e-mail sont tous deux activés, vous recevez une alerte de chaque côté.

**Les numéros ne s'affichent pas à la place des noms**
- La plupart des applis de messagerie ne fournissent pas les numéros.
- Dans la version 1.0, les appels manqués des contacts enregistrés affichent le nom (le passage aux numéros n'est pas encore disponible).

## 13. Limites connues

- L'application fonctionne à partir des notifications : selon le fabricant du téléphone et la version des applis, elle peut manquer quelque chose ou mal l'interpréter. Elle a été testée sur un Galaxy S20 FE (Android 13) avec Samsung Phone, Samsung Messages et KakaoTalk.
- Après un redémarrage, ou si l'application est arrêtée de force, les notifications et nouveaux essais en attente peuvent être perdus.
- Quand plusieurs appels manqués sont regroupés en une seule notification (« 3 appels manqués »), seul le plus récent est pris en compte.

## 14. Contact

Pour les questions, les signalements de bugs, les suggestions et les corrections de traduction, utilisez [GitHub Issues](https://github.com/textrix/missrelay-pub/issues/new/choose). Choisissez le formulaire adapté et remplissez tous les champs. Vous pouvez écrire en français.

Les issues sont publiques. Ne publiez jamais les éléments suivants ; remplacez-les par `xxx`, y compris dans les captures d'écran : Jeton du bot, Mot de passe d'application, ID de la discussion privée, adresses e-mail, numéros de téléphone, noms de contacts, contenu des messages.

Pour ce que vous ne pouvez pas partager publiquement, utilisez l'adresse e-mail indiquée dans la [politique de confidentialité (en anglais)](https://textrix.github.io/missrelay-pub/privacy/).
