---
title: "Hướng dẫn sử dụng MissRelay"
lang: vi
permalink: /vi/manual/
---

# Hướng dẫn sử dụng MissRelay

> 2026-12-20 · Dành cho ứng dụng phiên bản 1.0. Các tính năng được đánh dấu **Pro** trong bảng sẽ được mở khóa khi bạn mua Pro.

## 1. MissRelay làm được gì

Khi bạn để quên điện thoại ở nhà, hoặc điện thoại công việc nằm trong túi, MissRelay báo cho bạn **chỉ những gì bạn đã bỏ lỡ**, ở một nơi khác.

- Ứng dụng chuyển tiếp cuộc gọi nhỡ, tin nhắn SMS và thông báo từ các ứng dụng nhắn tin như Zalo, Messenger hay WhatsApp đến **Telegram** hoặc **email**.
- Bạn có thể chỉ chuyển tiếp những thông báo **bạn chưa xem sau 1 phút (hoặc khoảng thời gian bạn chọn)**, để không bị ngập trong các tin nhắn đến đúng lúc bạn đang cầm điện thoại.
- Không có máy chủ trung gian. Điện thoại gửi trực tiếp đến bot Telegram của riêng bạn và tài khoản email của riêng bạn. Không có quảng cáo.

Những gì ứng dụng không làm được:

- Ứng dụng không biết về những gì **không hiện thông báo** trên điện thoại. Các cuộc trò chuyện đã tắt thông báo và các ứng dụng ẩn bản xem trước tin nhắn sẽ không gửi nội dung, hoặc không gửi gì cả.
- Ứng dụng không gửi được khi điện thoại tắt hoặc không có mạng (khi có mạng trở lại, ứng dụng sẽ thử lại trong một thời gian).
- Ứng dụng không thể trả lời. Nó chỉ báo cho bạn biết.

## 2. Bắt đầu trong 5 phút

<img src="{{ site.baseurl }}/manual-img/vi/1-top.jpg" alt="Bắt đầu trong 5 phút" width="300">

1. **Cho phép truy cập thông báo** · Mở ứng dụng, nhấn **Cài đặt quyền truy cập thông báo** và bật MissRelay. Xong khi phía trên màn hình hiện "Đã cho phép truy cập thông báo".
2. **Chọn nơi nhận** · Thiết lập Telegram ([mục 3](#3-nhận-qua-telegram)), email ([mục 4](#4-nhận-qua-email--pro)) hoặc cả hai, rồi kiểm tra bằng **Gửi tin nhắn thử** / **Gửi email thử**.
3. **Chọn nội dung cần chuyển tiếp** · Trong **Quy tắc chuyển tiếp**, thiết lập cuộc gọi nhỡ, SMS và ứng dụng khác ([mục 5](#5-quy-tắc-chuyển-tiếp)).
4. **Bật lên** · Bật **Tự động chuyển tiếp** ở cuối màn hình và nhấn **Lưu cài đặt**. Xong khi bạn thấy "Đã lưu · áp dụng cho thông báo mới".

Thay đổi chỉ có hiệu lực sau khi bạn nhấn **Lưu cài đặt**. Khi lưu, các thông báo đang chờ sẽ bị hủy, và thông báo mới sẽ theo cài đặt mới.

## 3. Nhận qua Telegram

Bạn cần một tài khoản Telegram và một **bot** chỉ mình bạn dùng. Tạo bot hoàn toàn miễn phí và chỉ mất một phút.

### 3-1. Tạo bot

1. Trong Telegram, tìm **@BotFather** và mở cuộc trò chuyện (tài khoản chính thức có dấu tích xanh).
2. Gửi `/newbot`, sau đó đặt tên cho bot và chọn tên người dùng (username) kết thúc bằng `_bot`.
3. Sao chép **token** mà BotFather gửi cho bạn (có dạng `123456789:AA...`).
   Token có tác dụng như mật khẩu. Đừng cho ai xem.
4. Bot chỉ có thể nhắn cho bạn sau khi bạn nhắn cho nó trước. Bạn sẽ làm việc đó ở bước tiếp theo.

### 3-2. Thêm vào ứng dụng

<img src="{{ site.baseurl }}/manual-img/vi/2-telegram-email.jpg" alt="Thêm vào ứng dụng" width="300">

1. Bật **Gửi qua Telegram**.
2. Nhập **Token bot**.
3. Trong **Telegram nơi bạn muốn nhận cảnh báo** (điện thoại khác hoặc máy tính), mở cuộc trò chuyện với bot và nhấn **Bắt đầu (/start)** hoặc gửi tin nhắn bất kỳ.
4. Trong ứng dụng, nhấn **Tự động tìm ID trò chuyện**. Bạn sẽ thấy "Đã tìm thấy: tên" và ô **ID trò chuyện riêng** được điền sẵn. Hãy kiểm tra đó đúng là tên của bạn.
5. Nhấn **Gửi tin nhắn thử**. Nếu "MissRelay · kiểm tra kết nối" đến Telegram là đã hoạt động.
6. Nhấn **Lưu cài đặt** ở cuối màn hình để lưu lại.

- Tin nhắn gửi cho bot chỉ được giữ trên máy chủ Telegram trong 24 giờ. Hãy nhấn nút ngay sau khi gửi tin nhắn.
- Ai cũng có thể tìm tên người dùng của bot, nên có thể người khác đã nhắn cho bot của bạn. Nếu có nhiều người nhắn, ứng dụng sẽ điền người nhắn gần nhất và báo cho bạn biết, vì vậy hãy luôn kiểm tra tên.
- Nếu bạn thấy "Bot này dùng webhook nên không đọc được các cuộc trò chuyện", bot đó đang được dùng cho việc khác. Hãy tạo một bot mới chỉ để nhận cảnh báo.
- Để tự nhập: mở `https://api.telegram.org/bot<token>/getUpdates` trong trình duyệt và dùng con số đứng sau `"chat":{"id":` trong kết quả.

Token được mã hóa, lưu trên điện thoại và sẽ không hiện lại nữa ("Đã lưu token · nhập để thay đổi"). Chỉ nhập lại khi bạn muốn thay đổi.

> Bạn nên đọc cảnh báo trong Telegram trên **một thiết bị khác** (điện thoại khác hoặc máy tính). Nếu nhận trong Telegram trên cùng điện thoại, bạn chỉ nhận cùng một thông báo hai lần. Khi đó, ứng dụng sẽ không chuyển tiếp lại thông báo quay về ([mục 8](#8-quyền-riêng-tư-và-bảo-mật)).

## 4. Nhận qua email · Pro

MissRelay **gửi thư từ tài khoản email của chính bạn đến chính bạn** (hoặc đến một địa chỉ khác). Bạn cần **mật khẩu ứng dụng** của tài khoản email đó.

### 4-1. Mật khẩu ứng dụng là gì?

Đây không phải mật khẩu bạn dùng để đăng nhập. Đó là **một mật khẩu riêng mà dịch vụ email tạo ra cho các chương trình khác**. Hầu hết dịch vụ yêu cầu bật xác minh 2 bước trước khi bạn có thể tạo. Nếu sau này bạn xóa mật khẩu ứng dụng đó, MissRelay cũng mất quyền truy cập.

Mật khẩu ứng dụng là chìa khóa mở toàn bộ hộp thư đó. Mật khẩu được mã hóa và lưu trên điện thoại, nhưng bạn nên dùng **một tài khoản email riêng chỉ để nhận cảnh báo**.

### 4-2. Chuẩn bị cho từng dịch vụ

<img src="{{ site.baseurl }}/manual-img/vi/5-mail-providers.jpg" alt="Chuẩn bị cho từng dịch vụ" width="300">

Khi bạn nhập địa chỉ, dịch vụ sẽ được chọn tự động và các bước thiết lập hiện trên màn hình. Gmail được xếp đầu tiên, sau đó là các dịch vụ thuộc quốc gia của điện thoại.

| Dịch vụ | Cần làm gì |
|---|---|
| Gmail | Tài khoản Google → Bảo mật → bật Xác minh 2 bước, rồi tạo **Mật khẩu ứng dụng** |
| iCloud | Tài khoản Apple → Đăng nhập và bảo mật → **Mật khẩu dành riêng cho ứng dụng** |
| Yahoo | Bảo mật tài khoản → Mật khẩu ứng dụng |
| AOL | Bảo mật tài khoản → Mật khẩu ứng dụng |
| Zoho Mail | Khi đã bật xác minh 2 bước, vào Zoho Accounts → Bảo mật → Mật khẩu dành riêng cho ứng dụng (tài khoản zoho.com; khu vực khác hãy dùng Tùy chỉnh) |
| GMX, WEB.DE | Cài đặt → POP3 & IMAP: cho phép truy cập từ chương trình email bên ngoài; nếu đã bật xác minh 2 bước, hãy dùng mật khẩu dành riêng cho ứng dụng |
| T-Online | Cài đặt đăng nhập Telekom: mật khẩu cho chương trình email (E-Mail-Passwort) |
| Yandex | Yandex ID → Bảo mật → Mật khẩu ứng dụng (cho Mail), và cho phép ứng dụng email trong cài đặt thư |
| Mail.ru | Cài đặt → Bảo mật → Mật khẩu cho ứng dụng bên ngoài (cần liên kết số điện thoại) |
| ukr.net | Trong cài đặt thư, cho phép truy cập từ chương trình email (IMAP) |
| Yahoo! JAPAN | Cài đặt thư → cho phép truy cập IMAP/POP/SMTP |
| Naver, Daum, Kakao Mail, Nate (Hàn Quốc) | Bật IMAP/SMTP trong cài đặt thư; Naver, Daum và Kakao còn cần mật khẩu ứng dụng sau khi bật xác minh 2 bước |
| Tùy chỉnh | Email công việc và các dịch vụ khác. Nhập địa chỉ máy chủ, cổng và kiểu mã hóa (465 TLS ngay từ đầu / 587 STARTTLS) |

**Không hỗ trợ:** Tài khoản Outlook, Hotmail và Microsoft 365 công việc chặn đăng nhập bằng mật khẩu ứng dụng nên không dùng được. Ứng dụng cũng không kết nối với máy chủ email không mã hóa.

### 4-3. Thêm vào ứng dụng

1. Bật **Gửi qua email**.
2. Nhập **Địa chỉ gửi (tài khoản đăng nhập)** và **Mật khẩu ứng dụng**. Nếu mật khẩu ứng dụng có dấu cách, bạn có thể nhập nguyên như vậy.
3. Để trống ô **Người nhận** nếu muốn gửi cho chính bạn.
4. Kiểm tra bằng **Gửi email thử**. Hãy xem cả thư mục thư rác.

**Tiêu đề là dòng đầu tiên** của nội dung chuyển tiếp, phần còn lại là nội dung thư. Tên người gửi hiện là "MissRelay".

## 5. Quy tắc chuyển tiếp

### 5-1. Cuộc gọi nhỡ

<img src="{{ site.baseurl }}/manual-img/vi/3-rules.jpg" alt="Cuộc gọi nhỡ" width="300">

| Cài đặt | Mô tả | |
|---|---|---|
| Chuyển tiếp cuộc gọi nhỡ ngay | Gửi ngay khi ứng dụng điện thoại mặc định hiện thông báo cuộc gọi nhỡ | |
| Kèm người gọi | Tên nếu số có trong danh bạ, nếu không thì là số | |
| Đầu số cần bỏ qua | VD: `1800,1900`. Cuộc gọi nhỡ từ các số bắt đầu bằng những đầu số này sẽ không được chuyển tiếp | Pro |

- Quy tắc bỏ qua chỉ áp dụng cho cuộc gọi nhỡ.
- Số đã lưu trong danh bạ chỉ hiện dưới dạng tên trong thông báo của ứng dụng điện thoại, nên quy tắc bỏ qua không lọc được. Hãy dùng quy tắc bỏ qua cho các số không có trong danh bạ.
- Muốn hiện số thay cho tên danh bạ ở cuộc gọi nhỡ thì cần quyền nhật ký cuộc gọi, nên tính năng này chưa có trong phiên bản 1.0.
- Cuộc gọi không trả lời và cuộc gọi bị từ chối không được phân biệt (theo thông báo của ứng dụng điện thoại).

### 5-2. SMS (ứng dụng SMS mặc định)

| Cài đặt | Mô tả | |
|---|---|---|
| Không chuyển tiếp / Chuyển tiếp ngay / Chuyển tiếp nếu chưa đọc | Xem [5-4](#5-4-chuyển-tiếp-ngay-và-chuyển-tiếp-nếu-chưa-đọc) | |
| Chờ (phút) | Thời gian chờ của Chuyển tiếp nếu chưa đọc, 1–1440 phút | |
| Kèm người gửi | Tên trong danh bạ hoặc số | |
| Hiện số thay cho tên | Gửi số ngay cả với liên hệ đã lưu (không cần thêm quyền) | Pro |
| Kèm nội dung | Gửi kèm nội dung tin nhắn | |

### 5-3. Ứng dụng khác (Zalo, Messenger, WhatsApp và nhiều ứng dụng khác)

<img src="{{ site.baseurl }}/manual-img/vi/4-apps.jpg" alt="Ứng dụng khác (Zalo, Messenger, WhatsApp và nhiều ứng dụng khác)" width="300">

1. Nhấn **Chọn ứng dụng** và chọn các ứng dụng bạn muốn nhận cảnh báo. Các ứng dụng gần đây có thông báo tin nhắn được xếp lên đầu, kèm nhãn "tin nhắn gần đây".
2. Tất cả ứng dụng đã chọn **dùng chung** các quy tắc bên dưới (chế độ chuyển tiếp, thời gian chờ, người gửi, nội dung).

| Cài đặt | Mô tả | |
|---|---|---|
| 1 ứng dụng | | Miễn phí |
| Từ 2 ứng dụng trở lên | | Pro |
| Kèm người gửi | Kèm cả tên nhóm với trò chuyện nhóm | |
| Kèm nội dung | Nội dung tin nhắn | |
| Chuyển tiếp cả thông báo không phải tin nhắn từ ứng dụng đã chọn | Mặc định chỉ gửi thông báo tin nhắn. Bật mục này để gửi cả các thông báo khác của ứng dụng (VD: thư mới trong ứng dụng email) | Pro |

- Hầu hết ứng dụng nhắn tin **không cung cấp số điện thoại**, nên chỉ có tên được gửi.
- Tin trả lời của chính bạn không được chuyển tiếp.
- Tin nhắn đã chuyển tiếp từ cùng một cuộc trò chuyện sẽ không được gửi lại; chỉ tin mới được gửi.

### 5-4. Chuyển tiếp ngay và Chuyển tiếp nếu chưa đọc

- **Chuyển tiếp ngay** · Gửi ngay khi thông báo xuất hiện.
- **Chuyển tiếp nếu chưa đọc** · Chỉ gửi nếu thông báo **vẫn còn** sau **thời gian chờ**. Nếu bạn đọc tin nhắn hoặc xóa thông báo trước đó, sẽ không có gì được gửi.
  - Đặc biệt hữu ích với các ứng dụng nhắn tin tự xóa thông báo trên điện thoại khi bạn đọc cuộc trò chuyện trên máy tính.
  - Khi điện thoại đang tiết kiệm pin, cảnh báo có thể trễ vài phút.

### 5-5. Pin

Bật **Báo khi pin yếu**, chọn các mức cạnh **Báo ở mức** (mặc định 20% và 10%) rồi nhấn **Lưu cài đặt**.

- Mỗi mức chỉ gửi **một lần** cho mỗi lần xả pin. Pin lên xuống quanh 20% cũng không gửi lại.
- Không gửi gì khi đang sạc. Sau khi sạc cao hơn một mức 10% (ví dụ lên 30% với mức 20%), mức đó có thể được gửi lại.
- **Báo khi sạc đầy** gửi một tin cho mỗi lần sạc. Điện thoại dừng sạc sớm để bảo vệ pin có thể không bao giờ báo đầy.
- Điện thoại tự báo cho MissRelay mỗi khi pin thay đổi. Ứng dụng không kiểm tra định kỳ nên gần như không tốn pin.
- Thông báo pin miễn phí và gửi tới cùng cuộc trò chuyện Telegram hoặc email, chỉ khi **Tự động chuyển tiếp** đang bật.

```
Pin yếu · 10%
```

## 6. Tin nhắn chuyển tiếp trông như thế nào

Dòng đầu tiên là `loại · người gửi · tên cuộc trò chuyện`, nội dung bắt đầu từ dòng tiếp theo (chỉ gồm các mục bạn đã bật).

```
SMS · Nguyễn Văn An
Cuộc họp dời sang 3 giờ chiều
```
```
Zalo · Lan · Gia đình
Lan: Tối nay 7 giờ ăn cơm nhé?
```
```
Cuộc gọi nhỡ · 0900 000 000
```

- Cảnh báo Chuyển tiếp nếu chưa đọc khi đã tắt cả người gửi lẫn nội dung sẽ có dạng `SMS · có thông báo chưa đọc`.
- Nếu cảnh báo được gửi sau hơn 5 phút kể từ khi thông báo đến, thời gian gốc được thêm vào cuối dòng đầu tiên, như `· đến lúc 14:10` (kèm ngày nếu không phải hôm nay).
- Với ứng dụng khác, tên ứng dụng thay cho loại (VD: `Zalo · ...`).

## 7. Đọc dòng trạng thái

Kết quả gần nhất hiện bên dưới phần cài đặt Telegram và email.

| Hiển thị | Ý nghĩa |
|---|---|
| đã gửi | Đã gửi thành công |
| thử lại sau N phút | Gửi thất bại (ví dụ do lỗi mạng) và sẽ thử lại sau 1, 5, 15 và 30 phút |
| đã dừng | Gặp lỗi mà thử lại cũng không khắc phục được (token, mật khẩu, v.v.) nên đã dừng |
| hết hạn sau 1 giờ | Không gửi được trong hơn một giờ nên đã bỏ qua |
| mất phản hồi · có thể bị trùng | Đã gửi nhưng không nhận được xác nhận. Cùng một cảnh báo có thể đến hai lần |
| Bỏ qua gần nhất · cuộc gọi nhỡ … | Khớp với số cần bỏ qua nên không gửi |
| Lần gần nhất bỏ qua tin quay lại · … | Tin nhắn đã chuyển tiếp quay lại điện thoại này thành thông báo nên không gửi lại |

## 8. Quyền riêng tư và bảo mật

- MissRelay **không có máy chủ.** Điện thoại gửi trực tiếp đến máy chủ của Telegram hoặc máy chủ email của bạn.
- Nếu bạn bật người gửi hoặc nội dung, các thông tin đó **sẽ nằm lại trong cuộc trò chuyện Telegram hoặc hộp thư nhận.** Khi tắt, chỉ có thông tin kiểu "có một tin SMS đến" được gửi đi.
- Token bot và mật khẩu ứng dụng được mã hóa bằng kho lưu trữ bảo mật của điện thoại (Android Keystore).
- Nội dung thông báo không được lưu trên điện thoại. Chỉ thời gian được ghi lại, để biết tin nhắn nào đã được gửi.
- Với danh sách "tin nhắn gần đây", chỉ **tên ứng dụng và thời gian** của thông báo tin nhắn được ghi lại (giữ 30 ngày, không bao giờ gửi đi đâu).
- Nếu tin nhắn đã chuyển tiếp quay lại thành thông báo trong Telegram hoặc ứng dụng email trên điện thoại này, nó sẽ không được gửi lại. Để làm được điều này, dòng đầu tiên của các tin đã gửi trong 10 phút gần nhất được giữ tạm thời, chỉ trong bộ nhớ.
- Không quảng cáo, không công cụ phân tích.
- Trên Android 15 trở lên, nội dung thông báo nhạy cảm như mã xác minh có thể bị ẩn với các ứng dụng khác. Khi đó, cảnh báo sẽ được gửi mà không kèm nội dung.

## 9. Tạm dừng và tắt

- **Dừng tự động chuyển tiếp ngay** · Dừng ngay lập tức và hủy tất cả thông báo đang chờ cùng các lần thử lại.
- Tắt **Tự động chuyển tiếp** và nhấn **Lưu cài đặt** · Có tác dụng tương tự.
- Để dừng hẳn, hãy tắt **quyền truy cập thông báo** của MissRelay trong cài đặt điện thoại, hoặc gỡ cài đặt ứng dụng.
- Các nút gửi thử vẫn hoạt động khi tự động chuyển tiếp đang tắt.

## 10. Ngôn ngữ

<img src="{{ site.baseurl }}/manual-img/vi/6-languages.jpg" alt="Ngôn ngữ" width="300">

Trong mục **Ngôn ngữ** ở đầu màn hình cài đặt, hãy chọn Mặc định của hệ thống hoặc một trong 12 ngôn ngữ (English, Español, Português (Brasil), Français, Deutsch, Türkçe, Русский, Українська, Bahasa Indonesia, Tiếng Việt, 한국어, 日本語). Văn bản chuyển tiếp (như "SMS" và "Cuộc gọi nhỡ") cũng theo ngôn ngữ này. Trên Android 12 trở xuống, ứng dụng theo ngôn ngữ của điện thoại.

## 11. Miễn phí và Pro

| | Miễn phí | Pro |
|---|---|---|
| Cuộc gọi nhỡ, SMS | ✓ | ✓ |
| Ứng dụng khác | 1 | Không giới hạn |
| Nhận qua Telegram | ✓ | ✓ |
| Nhận qua email, kể cả cùng lúc với Telegram | | ✓ |
| Chuyển tiếp ngay / nếu chưa đọc | ✓ | ✓ |
| Kèm người gửi và nội dung | ✓ | ✓ |
| Thông báo pin | ✓ | ✓ |
| Hiện số thay cho tên, số cần bỏ qua | | ✓ |
| Chuyển tiếp thông báo không phải tin nhắn | | ✓ |

Pro là gói mua một lần. Với cùng một tài khoản Google, Pro được khôi phục tự động sau khi cài lại hoặc trên điện thoại mới. Nếu bạn quay về bản miễn phí, các cài đặt Pro không bị xóa; chúng chỉ tạm tắt và sẽ trở lại như cũ khi bạn mua lại.

## 12. Khắc phục sự cố

**Tin nhắn thử không đến (Telegram)**
- "Gửi thất bại · kiểm tra mạng và token": sao chép lại token và nhập lại. Kiểm tra cả kết nối internet.
- "Gửi thất bại · HTTP 400/403": ID trò chuyện bị sai, hoặc bạn chưa nhấn **Bắt đầu (/start)** trong cuộc trò chuyện với bot. Hãy thử điền lại bằng **Tự động tìm ID trò chuyện**.

**Email thử không đến**
- "đăng nhập thất bại · kiểm tra địa chỉ và mật khẩu ứng dụng": hãy chắc chắn bạn đã nhập **mật khẩu ứng dụng**, không phải mật khẩu thông thường.
- "đăng nhập bị từ chối · kiểm tra cài đặt SMTP của tài khoản": Naver, Daum, Kakao và Nate cần bật IMAP/SMTP trong cài đặt thư.
- "kết nối bảo mật thất bại": kiểm tra địa chỉ máy chủ, cổng và kiểu mã hóa bạn đã nhập trong Tùy chỉnh.
- Kiểm tra thư mục thư rác.

**Cảnh báo tự động không đến**
- Kiểm tra phía trên màn hình có hiện "Đã cho phép truy cập thông báo", **Tự động chuyển tiếp** ở cuối màn hình đã bật, và bạn đã nhấn **Lưu cài đặt**.
- Với Chuyển tiếp nếu chưa đọc, kiểm tra xem bạn có mở hoặc xóa thông báo trong thời gian chờ hay không.
- Kiểm tra ứng dụng đó có hiện thông báo trên điện thoại. Các cuộc trò chuyện đã tắt thông báo sẽ không được chuyển tiếp.
- Với ứng dụng khác, kiểm tra bạn đã chọn ứng dụng đó trong **Chọn ứng dụng** chưa.
- Trên một số điện thoại, chế độ tiết kiệm pin có thể chặn hoạt động chạy nền. Đặt Cài đặt điện thoại → Ứng dụng → MissRelay → Pin thành **Không hạn chế** có thể giúp ích.

**Cùng một cảnh báo đến hai lần**
- Nếu dòng trạng thái từng hiện "mất phản hồi · có thể bị trùng", cảnh báo đã được gửi lại do lỗi mạng.
- Nếu bật cả Telegram và email, bạn sẽ nhận mỗi nơi một cảnh báo.

**Không hiện số thay cho tên**
- Hầu hết ứng dụng nhắn tin không cung cấp số.
- Trong phiên bản 1.0, cuộc gọi nhỡ từ liên hệ đã lưu sẽ hiện tên (chưa thể chuyển sang số).

## 13. Giới hạn đã biết

- Ứng dụng hoạt động dựa trên thông báo, nên tùy hãng điện thoại và phiên bản ứng dụng, đôi khi có thể bỏ sót hoặc nhận định sai. Ứng dụng đã được kiểm tra trên Galaxy S20 FE (Android 13) với ứng dụng Điện thoại và Tin nhắn của Samsung và KakaoTalk.
- Sau khi khởi động lại, hoặc nếu ứng dụng bị buộc dừng, các thông báo đang chờ và các lần thử lại có thể bị mất.
- Khi nhiều cuộc gọi nhỡ được gộp vào một thông báo ("3 cuộc gọi nhỡ"), chỉ cuộc gọi gần nhất được dùng.

## 14. Liên hệ

Hãy gửi câu hỏi, báo lỗi, góp ý và sửa bản dịch qua [GitHub Issues](https://github.com/textrix/missrelay-pub/issues/new/choose). Chọn biểu mẫu phù hợp và điền đầy đủ các mục. Bạn có thể viết bằng tiếng Việt.

Issue ở chế độ công khai, ai cũng xem được. Tuyệt đối không đăng những thông tin sau, hãy thay bằng `xxx`, kể cả trong ảnh chụp màn hình: token bot, mật khẩu ứng dụng, ID trò chuyện riêng, địa chỉ email, số điện thoại, tên trong danh bạ, nội dung tin nhắn.

Với nội dung không thể chia sẻ công khai, hãy dùng địa chỉ email trong [Chính sách quyền riêng tư (tiếng Anh)](https://textrix.github.io/missrelay-pub/privacy/).
