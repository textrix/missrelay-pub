---
title: "MissRelay Kullanım Kılavuzu"
lang: tr
permalink: /tr/manual/
---

# MissRelay Kullanım Kılavuzu

> 2026-12-20 · Uygulama sürümü 1.0 için. Tablolarda **Pro** ile işaretlenen özellikler Pro satın aldığınızda açılır.

## 1. MissRelay ne yapar?

Telefonunuzu evde unuttuğunuzda ya da iş telefonunuz çantanızda kaldığında MissRelay, **yalnızca kaçırdıklarınızı** size başka bir yerde bildirir.

- Cevapsız aramaları, kısa mesajları ve WhatsApp, Signal veya LINE gibi mesajlaşma uygulamalarının bildirimlerini **Telegram** veya **e-posta** ile iletir.
- Yalnızca **1 dakika (ya da seçtiğiniz süre) boyunca bakmadığınız** bildirimleri iletmesini sağlayabilirsiniz; böylece telefona bakarken gelen mesajlar size yağmur gibi yağmaz.
- Arada sunucu yoktur. Telefon doğrudan kendi Telegram botunuza ve kendi e-posta hesabınıza gönderir. Reklam yoktur.

Yapamadıkları:

- Telefonda **bildirim göstermeyen** hiçbir şeyden haberi olamaz. Sessize alınmış sohbetler ve mesaj önizlemesini gizleyen uygulamalar içerik göndermez ya da hiçbir şey göndermez.
- Telefon kapalıyken veya çevrimdışıyken gönderemez (bağlantı geri geldiğinde bir süre yeniden dener).
- Yanıt veremez. Yalnızca haber verir.

## 2. 5 dakikada başlayın

<img src="{{ site.baseurl }}/manual-img/tr/1-top.jpg" alt="5 dakikada başlayın" width="300">

1. **Bildirim erişimine izin verin** · Uygulamayı açın, **Bildirim erişimi ayarları** düğmesine dokunun ve MissRelay'i açın. Ekranın üstünde "Bildirim erişimine izin verildi" yazıyorsa bu adım tamamdır.
2. **Nerede alacağınızı seçin** · Telegram'ı ([bölüm 3](#3-telegramda-alma)), e-postayı ([bölüm 4](#4-e-posta-ile-alma--pro)) ya da ikisini birden kurun ve **Test mesajı gönder** / **Test e-postası gönder** ile ulaşıp ulaşmadığını kontrol edin.
3. **Neyin iletileceğini seçin** · **İletme kuralları** altında cevapsız aramaları, SMS'i ve diğer uygulamaları ayarlayın ([bölüm 5](#5-neler-iletilir)).
4. **Açın** · En alttaki **Otomatik iletme** seçeneğini açın ve **Ayarları kaydet** düğmesine dokunun. "Kaydedildi · yeni bildirimlere uygulanır" mesajını görüyorsanız tamamdır.

Değişiklikler yalnızca **Ayarları kaydet** düğmesine dokunduktan sonra geçerli olur. Kaydettiğinizde bekleyen bildirimler iptal edilir; yeni bildirimler yeni ayarlara göre işlenir.

## 3. Telegram'da alma

Bir Telegram hesabına ve yalnızca sizin kullandığınız bir **bota** ihtiyacınız var. Bot oluşturmak ücretsizdir ve bir dakika sürer.

### 3-1. Bot oluşturun

1. Telegram'da **@BotFather** hesabını bulun ve sohbeti açın (mavi onay işaretli resmi hesap).
2. `/newbot` gönderin, ardından bot için bir ad ve `_bot` ile biten bir kullanıcı adı seçin.
3. BotFather'ın verdiği **token** değerini kopyalayın (`123456789:AA...` gibi görünür).
   Token bir şifre gibidir. Kimseye göstermeyin.
4. Bot size ancak siz ona önce mesaj gönderdikten sonra yazabilir. Bunu bir sonraki adımda yapacaksınız.

### 3-2. Uygulamaya ekleyin

<img src="{{ site.baseurl }}/manual-img/tr/2-telegram-email.jpg" alt="Uygulamaya ekleyin" width="300">

1. **Telegram ile gönder** seçeneğini açın.
2. **Bot token'ı** alanına token'ı girin.
3. **Uyarıları almak istediğiniz Telegram'da** (başka bir telefonda veya bilgisayarda) botunuzla sohbeti açın ve **Başlat (/start)** düğmesine dokunun ya da herhangi bir mesaj gönderin.
4. Uygulamada **Sohbet kimliğini otomatik bul** düğmesine dokunun. "Bulundu: ad" yazar ve **Özel sohbet kimliği** alanı doldurulur. Adın sizin adınız olduğunu kontrol edin.
5. **Test mesajı gönder** düğmesine dokunun. Telegram'a "MissRelay · bağlantı testi" gelirse çalışıyor demektir.
6. Kalıcı olması için en alttaki **Ayarları kaydet** düğmesine dokunun.

- Bota gönderilen mesajlar Telegram sunucularında yalnızca 24 saat kalır. Mesajı gönderdikten kısa süre sonra düğmeye dokunun.
- Botların kullanıcı adını herkes arayabilir, bu yüzden botunuza başka biri de mesaj göndermiş olabilir. Birden fazla kişi gönderdiyse uygulama en sonuncuyu doldurur ve bunu size söyler; bu yüzden adı mutlaka kontrol edin.
- "Bu bot webhook kullandığı için sohbetleri okunamıyor" mesajını görürseniz bot başka bir iş için kullanılıyordur. Yalnızca uyarılar için yeni bir bot oluşturun.
- Kimliği kendiniz girmek için: tarayıcıda `https://api.telegram.org/bot<token>/getUpdates` adresini açın ve sonuçta `"chat":{"id":` ifadesinden sonra gelen sayıyı kullanın.

Token telefonda şifrelenmiş olarak saklanır ve bir daha gösterilmez ("Token kaydedildi · değiştirmek için girin"). Yalnızca değiştirmek istediğinizde yeniden girin.

> Uyarıları Telegram'da **başka bir cihazda** (başka bir telefonda veya bilgisayarda) okumanızı öneririz. Aynı telefondaki Telegram'da alırsanız aynı bildirimi iki kez görmüş olursunuz. Bu durumda uygulama geri gelen bildirimi yeniden iletmez ([bölüm 8](#8-gizlilik-ve-güvenlik)).

## 4. E-posta ile alma · Pro

MissRelay **kendi e-posta hesabınızdan kendinize** (veya başka bir adrese) e-posta gönderir. Bunun için o e-posta hesabına ait bir **uygulama şifresi** gerekir.

### 4-1. Uygulama şifresi nedir?

Oturum açarken kullandığınız şifre değildir. **E-posta hizmetinizin diğer programlar için oluşturduğu ayrı bir şifredir.** Çoğu hizmet, bunu oluşturabilmeniz için önce 2 adımlı doğrulamayı açmanızı ister. Bu uygulama şifresini daha sonra silerseniz MissRelay'in erişimi de kesilir.

Uygulama şifresi o posta kutusunun tamamının anahtarıdır. Telefonda şifrelenmiş olarak saklanır, ancak **yalnızca uyarılar için ayrı bir e-posta hesabı** kullanmanızı öneririz.

### 4-2. Hizmetlere göre hazırlık

<img src="{{ site.baseurl }}/manual-img/tr/5-mail-providers.jpg" alt="Hizmetlere göre hazırlık" width="300">

Adresinizi girdiğinizde hizmet otomatik olarak seçilir ve kurulum adımları ekranda görünür. Önce Gmail, ardından telefonunuzun ülkesindeki hizmetler listelenir.

| Hizmet | Yapılacaklar |
|---|---|
| Gmail | Google Hesabı → Güvenlik → 2 Adımlı Doğrulama'yı açın, ardından bir **Uygulama şifresi** oluşturun |
| iCloud | Apple Hesabı → Giriş ve Güvenlik → **Uygulamaya Özel Parolalar** |
| Yahoo | Hesap güvenliği → Uygulama şifreleri |
| AOL | Hesap güvenliği → Uygulama şifreleri |
| Zoho Mail | 2 adımlı doğrulama açıkken Zoho Accounts → Güvenlik → uygulamaya özel şifreler (zoho.com hesapları; diğer bölgeler için Özel) |
| GMX, WEB.DE | Ayarlar → POP3 & IMAP: harici e-posta programlarıyla erişime izin verin; 2 adımlı doğrulama açıksa uygulamaya özel bir şifre kullanın |
| T-Online | Telekom giriş ayarları: e-posta programları için şifre (E-Mail-Passwort) |
| Yandex | Yandex ID → Güvenlik → Uygulama şifreleri (Mail için); ayrıca Yandex Mail ayarları → E-posta programları bölümünde e-posta istemcilerine izin verin |
| Mail.ru | Ayarlar → Güvenlik → Harici uygulamalar için şifreler (hesaba bağlı bir telefon numarası gerekir) |
| ukr.net | Posta ayarlarında posta programları (IMAP) için erişimi açın |
| Yahoo! JAPAN | Posta ayarları → IMAP/POP/SMTP erişimine izin verin |
| Naver, Daum, Kakao Mail, Nate (Kore) | Posta ayarlarında IMAP/SMTP'yi açın; Naver, Daum ve Kakao için ayrıca 2 adımlı doğrulamadan sonra bir uygulama şifresi gerekir |
| Özel | İş e-postası ve diğerleri. Sunucu adresini, bağlantı noktasını ve şifrelemeyi girin (465 Baştan TLS / 587 STARTTLS) |

**Desteklenmeyenler:** Outlook, Hotmail ve iş Microsoft 365 hesapları uygulama şifresiyle oturum açmayı engellediği için kullanılamaz. Şifreleme kullanmayan posta sunucularına da bağlanılmaz.

### 4-3. Uygulamaya ekleyin

1. **E-posta ile gönder** seçeneğini açın.
2. **Gönderen adresi (giriş hesabı)** ve **Uygulama şifresi** alanlarını doldurun. Uygulama şifresinde boşluklar varsa olduğu gibi girebilirsiniz.
3. Kendinize göndermek için **Alıcı** alanını boş bırakın.
4. **Test e-postası gönder** ile ulaşıp ulaşmadığını kontrol edin. Spam klasörüne de bakın.

İletilen metnin **ilk satırı konu**, geri kalanı ileti gövdesi olur. Gönderen adı "MissRelay" olarak görünür.

## 5. Neler iletilir

### 5-1. Cevapsız aramalar

<img src="{{ site.baseurl }}/manual-img/tr/3-rules.jpg" alt="Cevapsız aramalar" width="300">

| Ayar | Açıklama | |
|---|---|---|
| Cevapsız aramaları hemen ilet | Varsayılan telefon uygulaması cevapsız arama bildirimi gösterir göstermez gönderir | |
| Arayanı ekle | Numara kişilerinizdeyse ad, değilse numara | |
| Yok sayılacak numara önekleri | Ör. `444,0850`. Bu rakamlarla başlayan numaralardan gelen cevapsız aramalar iletilmez | Pro |

- Yok sayma kuralları yalnızca cevapsız aramalara uygulanır.
- Kişilerinizde kayıtlı numaralar telefon uygulamasının bildiriminde yalnızca ad olarak göründüğü için yok sayma kurallarına takılmaz. Yok sayma kurallarını kişilerinizde olmayan numaralar için kullanın.
- Cevapsız aramalarda kişi adı yerine numara göstermek arama kayıtları izni gerektirdiği için 1.0 sürümünde yoktur.
- Cevaplanmayan ve reddedilen aramalar ayırt edilmez (telefon uygulamasının bildirimine göre çalışır).

### 5-2. SMS (varsayılan SMS uygulaması)

| Ayar | Açıklama | |
|---|---|---|
| İletme / Hemen ilet / Okunmadıysa ilet | Bkz. [5-4](#5-4-hemen-ilet-ve-okunmadıysa-ilet) | |
| Bekleme (dakika) | Okunmadıysa ilet modunun ne kadar bekleyeceği, 1–1440 dakika | |
| Göndereni ekle | Kişi adı veya numara | |
| Ad yerine numara göster | Kayıtlı kişiler için de numarayı gönderir (ek izin gerekmez) | Pro |
| İçeriği ekle | Mesaj metnini de gönderir | |

### 5-3. Diğer uygulamalar (WhatsApp, Signal, LINE ve diğerleri)

<img src="{{ site.baseurl }}/manual-img/tr/4-apps.jpg" alt="Diğer uygulamalar (WhatsApp, Signal, LINE ve diğerleri)" width="300">

1. **Uygulama seç** düğmesine dokunun ve uyarı almak istediğiniz uygulamaları seçin. Yakın zamanda mesaj bildirimi gösteren uygulamalar "son mesajlar" etiketiyle en üstte yer alır.
2. Seçilen tüm uygulamalar aşağıdaki kuralları **ortak kullanır** (iletme modu, bekleme süresi, gönderen, içerik).

| Ayar | Açıklama | |
|---|---|---|
| 1 uygulama | | Ücretsiz |
| 2 veya daha fazla uygulama | | Pro |
| Göndereni ekle | Grup sohbetlerinde sohbet adı da eklenir | |
| İçeriği ekle | Mesaj metni | |
| Seçilen uygulamaların mesaj dışı bildirimlerini de ilet | Varsayılan olarak yalnızca mesaj bildirimleri gönderilir. Bunu açarsanız uygulamanın diğer bildirimleri de gönderilir (ör. bir e-posta uygulamasındaki yeni e-posta) | Pro |

- Çoğu mesajlaşma uygulaması **telefon numarası sağlamaz**, bu yüzden yalnızca adlar gönderilir.
- Kendi yanıtlarınız iletilmez.
- Aynı sohbetten daha önce iletilmiş mesajlar yeniden gönderilmez; yalnızca yeni mesajlar gönderilir.

### 5-4. Hemen ilet ve Okunmadıysa ilet

- **Hemen ilet** · Bildirim göründüğü anda gönderir.
- **Okunmadıysa ilet** · Yalnızca **bekleme süresi** dolduğunda bildirim **hâlâ duruyorsa** gönderir. Bu süre dolmadan mesajı okur veya bildirimi kapatırsanız hiçbir şey gönderilmez.
  - Sohbeti bilgisayarda okuduğunuzda telefondaki bildirimi kaldıran mesajlaşma uygulamalarında özellikle işe yarar.
  - Pil tasarrufu durumlarında birkaç dakika gecikebilir.

### 5-5. Pil

**Pil azaldığında bildir** seçeneğini açın, **Bildirilecek seviyeler** yanındaki seviyeleri seçin (varsayılan %20 ve %10) ve **Ayarları kaydet**'e dokunun.

- Her seviye her boşalmada **yalnızca bir kez** gönderilir. Pil %20 civarında inip çıksa da yeniden gönderilmez.
- Şarj sırasında hiçbir şey gönderilmez. Bir seviyenin %10 üzerine şarj edildikten sonra (ör. %20 için %30'a kadar) o seviye yeniden gönderilebilir.
- **Şarj tamamlanınca bildir** her şarjda bir mesaj gönderir. Pili korumak için şarjı erken durduran telefonlar hiçbir zaman "dolu" bildirmeyebilir.
- Telefon, pil her değiştiğinde MissRelay'e haber verir. Uygulama düzenli aralıklarla kontrol etmez, bu yüzden neredeyse hiç pil harcamaz.
- Pil bildirimleri ücretsizdir ve yalnızca **Otomatik iletme** açıkken aynı Telegram sohbetine veya e-postaya gider.

```
Pil zayıf · %10
```

## 6. İletilen mesajlar nasıl görünür

İlk satır `tür · gönderen · sohbet adı` biçimindedir ve içerik bir sonraki satırda başlar (yalnızca açtığınız öğeler eklenir).

```
SMS · Ayşe Yılmaz
Toplantı saat 15:00'e alındı
```
```
WhatsApp · Mehmet · Aile
Mehmet: Akşam 7'de yemek?
```
```
Cevapsız arama · +90 500 000 00 00
```

- Gönderen ve içerik kapalıyken bir Okunmadıysa ilet uyarısı `SMS · okunmamış bildirimler var` şeklinde görünür.
- Uyarı, bildirim geldikten 5 dakikadan uzun süre sonra gönderilirse ilk satırın sonuna `· geliş: 14:10` gibi asıl geliş saati eklenir (bugün değilse tarihle birlikte).
- Diğer uygulamalarda tür yerine uygulama adı yazar (ör. `WhatsApp · ...`).

## 7. Durum satırını okuma

En son sonuç Telegram ve e-posta ayarlarının altında görünür.

| Gösterilen | Anlamı |
|---|---|
| gönderildi | Gönderildi |
| N dk sonra yeniden denenecek | Gönderilemedi (ör. ağ sorunu); 1, 5, 15 ve 30 dakika sonra yeniden denenecek |
| durduruldu | Yeniden denemenin çözmeyeceği bir hata (token, şifre vb.) olduğu için durduruldu |
| 1 saat sonra süresi doldu | Bir saatten uzun süre gönderilemediği için vazgeçildi |
| yanıt kayboldu · yinelenmiş olabilir | Gönderildi ama onay gelmedi. Aynı uyarı iki kez gelebilir |
| Son yok sayılan · cevapsız arama … | Yok sayılacak bir numarayla eşleştiği için gönderilmedi |
| Son atlanan yankı · … | İletilen bir mesaj bu telefona bildirim olarak geri geldiği için yeniden gönderilmedi |

## 8. Gizlilik ve güvenlik

- MissRelay'in **sunucusu yoktur.** Telefon doğrudan Telegram sunucularına veya e-posta sunucunuza gönderir.
- Gönderen veya içeriği açarsanız bu bilgiler **alıcı Telegram sohbetinde veya posta kutusunda kalır.** Kapalıysa yalnızca örneğin "bir SMS geldi" bilgisi gönderilir.
- Bot token'ı ve uygulama şifresi, telefonun güvenli depolama alanıyla (Android Keystore) şifrelenir.
- Bildirim içeriği telefonda saklanmaz. Hangi mesajların zaten gönderildiğini ayırt etmek için yalnızca zamanlar kaydedilir.
- "Son mesajlar" listesi için mesaj bildirimlerinin yalnızca **uygulama adı ve zamanı** kaydedilir (30 gün tutulur, hiçbir yere gönderilmez).
- İletilen bir mesaj bu telefondaki Telegram'da veya bir e-posta uygulamasında bildirim olarak geri gelirse yeniden gönderilmez. Bunun için son 10 dakikada gönderilen mesajların ilk satırı kısa bir süre yalnızca bellekte tutulur.
- Reklam ve analiz aracı yoktur.
- Android 15 ve sonrasında doğrulama kodları gibi hassas bildirim içerikleri diğer uygulamalardan gizlenebilir. Bu durumda uyarı içerik olmadan gönderilir.

## 9. Duraklatma ve kapatma

- **Otomatik iletmeyi şimdi durdur** · Hemen durdurur ve bekleyen tüm bildirimleri ve yeniden denemeleri iptal eder.
- **Otomatik iletme** seçeneğini kapatıp **Ayarları kaydet** düğmesine dokunun · Aynı etkiye sahiptir.
- Tamamen durdurmak için telefon ayarlarından MissRelay'in **bildirim erişimini** kapatın veya uygulamayı kaldırın.
- Test düğmeleri otomatik iletme kapalıyken de çalışır.

## 10. Dil

<img src="{{ site.baseurl }}/manual-img/tr/6-languages.jpg" alt="Dil" width="300">

Ayarlar ekranının üstündeki **Dil** bölümünden Sistem varsayılanı seçeneğini veya 12 dilden birini seçin (English, Español, Português (Brasil), Français, Deutsch, Türkçe, Русский, Українська, Bahasa Indonesia, Tiếng Việt, 한국어, 日本語). İletilen metin ("SMS" ve "Cevapsız arama" gibi) de bu dili izler. Android 12 ve öncesinde uygulama telefonun dilini kullanır.

## 11. Ücretsiz ve Pro

| | Ücretsiz | Pro |
|---|---|---|
| Cevapsız aramalar, SMS | ✓ | ✓ |
| Diğer uygulamalar | 1 | Sınırsız |
| Telegram'da alma | ✓ | ✓ |
| E-posta ile alma, Telegram ile birlikte de | | ✓ |
| Hemen ilet / Okunmadıysa ilet | ✓ | ✓ |
| Gönderen ve içerik ekleme | ✓ | ✓ |
| Pil bildirimleri | ✓ | ✓ |
| Ad yerine numara, yok sayılacak numaralar | | ✓ |
| Mesaj dışı bildirimleri iletme | | ✓ |

Pro tek seferlik bir satın almadır. Aynı Google hesabını kullandığınızda, yeniden yüklemeden sonra veya yeni bir telefonda otomatik olarak geri yüklenir. Ücretsiz sürüme dönerseniz Pro ayarlarınız silinmez; kapalı kalır ve yeniden satın aldığınızda olduğu gibi geri gelir.

## 12. Sorun giderme

**Test mesajı gelmiyor (Telegram)**
- "Gönderilemedi · ağı ve token'ı kontrol edin": token'ı yeniden kopyalayıp tekrar girin. İnternet bağlantınızı da kontrol edin.
- "Gönderilemedi · HTTP 400/403": sohbet kimliği yanlış ya da botla sohbette **Başlat (/start)** düğmesine dokunmadınız. **Sohbet kimliğini otomatik bul** ile yeniden doldurmayı deneyin.

**Test e-postası gelmiyor**
- "oturum açılamadı · adresi ve uygulama şifresini kontrol edin": normal şifrenizi değil, **uygulama şifresini** girdiğinizden emin olun.
- "oturum açma reddedildi · hesabın SMTP ayarını kontrol edin": Naver, Daum, Kakao ve Nate için posta ayarlarında IMAP/SMTP'nin açılması gerekir.
- "güvenli bağlantı kurulamadı": Özel için girdiğiniz sunucu adresini, bağlantı noktasını ve şifrelemeyi kontrol edin.
- Spam klasörünüze bakın.

**Otomatik iletimler gelmiyor**
- Ekranın üstünde "Bildirim erişimine izin verildi" yazdığını, alttaki **Otomatik iletme** seçeneğinin açık olduğunu ve **Ayarları kaydet** düğmesine dokunduğunuzu kontrol edin.
- Okunmadıysa ilet modunda, bekleme süresi içinde bildirimi açmadığınızı veya kapatmadığınızı kontrol edin.
- Uygulamanın telefonda bildirim gösterdiğini kontrol edin. Sessize alınmış sohbetler iletilmez.
- Diğer uygulamalar için uygulamayı **Uygulama seç** bölümünde seçtiğinizi kontrol edin.
- Bazı telefonlarda pil tasarrufu arka plan çalışmasını engelleyebilir. Telefon ayarları → Uygulamalar → MissRelay → Pil seçeneğini **Kısıtlanmamış** olarak ayarlamak işe yarayabilir.

**Aynı uyarı iki kez geliyor**
- Durum satırında "yanıt kayboldu · yinelenmiş olabilir" yazıyorsa, bir ağ sorunu nedeniyle yeniden gönderilmiştir.
- Hem Telegram hem e-posta açıksa her birinden bir tane alırsınız.

**Adlar yerine numaralar görünmüyor**
- Çoğu mesajlaşma uygulaması numara sağlamaz.
- 1.0 sürümünde kayıtlı kişilerden gelen cevapsız aramalar ad olarak görünür (numaraya geçiş henüz yok).

## 13. Bilinen sınırlamalar

- Bildirimler üzerinden çalıştığı için telefon üreticisine ve uygulama sürümüne bağlı olarak bir şeyi kaçırabilir veya yanlış değerlendirebilir. Galaxy S20 FE (Android 13) üzerinde Samsung Telefon, Samsung Mesajlar ve KakaoTalk ile denenmiştir.
- Yeniden başlatmadan sonra veya uygulama zorla durdurulursa bekleyen bildirimler ve yeniden denemeler kaybolabilir.
- Birden fazla cevapsız arama tek bir bildirimde birleştirildiğinde ("3 cevapsız arama"), yalnızca en sonuncusu kullanılır.

## 14. Bize ulaşın

Sorularınızı, hata bildirimlerinizi, önerilerinizi ve çeviri düzeltmelerinizi [GitHub Issues](https://github.com/textrix/missrelay-pub/issues/new/choose) üzerinden gönderin. Uygun formu seçip tüm alanları doldurun. Türkçe yazabilirsiniz.

Issue'lar herkese açıktır. Aşağıdakileri asla paylaşmayın; ekran görüntüleri dahil, yerlerine `xxx` yazın: bot token'ı, uygulama şifresi, özel sohbet kimliği, e-posta adresleri, telefon numaraları, kişi adları, mesaj içerikleri.

Herkese açık paylaşamayacağınız konular için [Gizlilik Politikası (İngilizce)](https://textrix.github.io/missrelay-pub/privacy/) sayfasındaki e-posta adresini kullanın.
