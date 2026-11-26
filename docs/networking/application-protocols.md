# Application Protocols

## 1. Application Layer nedir?

Application Layer, OSI modelinin 7. katmanıdır.

Uygulamaların ağ üzerinden iletişim kurabilmesi
için gerekli protokolleri içerir.

Örneğin:

- Web sitesine erişmek: HTTP / HTTPS
- Sunucuya uzaktan bağlanmak: SSH
- Alan adını IP adresine çevirmek: DNS
- Otomatik IP adresi almak: DHCP
- Dosya aktarmak: SFTP / SCP
- Sistem saatini eşitlemek: NTP

Bir DevOps mühendisi bu protokollerin çalışma
mantığını ve hangi durumlarda kullanıldığını
bilmelidir.

---

## 2. HTTP nedir?

HTTP (Hypertext Transfer Protocol),
client ve server arasında web kaynaklarının
aktarılmasını sağlayan bir uygulama katmanı
protokolüdür.

Varsayılan port: 80

HTTP, Request-Response mantığıyla çalışır.

- Client bir istek gönderir.
- Server isteği işler.
- Server bir cevap döndürür.

```text
Client (Browser)
       |
       | HTTP Request
       v
    Web Server
       |
       | HTTP Response
       v
Client (Browser)
```

### Gerçek hayat örneği

Bir restoranda yemek siparişi verdiğimizi
düşünelim.

- Müşteri: Client
- Sipariş: Request
- Mutfak: Server
- Gelen yemek: Response

HTTP iletişimi de buna benzer.

### DevOps örneği

Bir Django uygulamasının çalışıp çalışmadığını
terminal üzerinden kontrol edebiliriz.

```bash
curl http://localhost:8000
```

Sunucudan gelen HTTP yanıtını görürüz.

HTTP başlıklarını da görmek için:

```bash
curl -i http://localhost:8000
```

Bağlantı ayrıntılarını görmek için:

```bash
curl -v http://localhost:8000
```

---

## 3. HTTP Methods

HTTP metotları, client'ın server üzerinde
hangi işlemi yapmak istediğini belirtir.

| Method | Görevi |
|---|---|
| GET | Veri almak |
| POST | Veri göndermek / işlem başlatmak |
| PUT | Kaynağı tamamen güncellemek |
| PATCH | Kaynağı kısmen güncellemek |
| DELETE | Kaynağı silmek |
| HEAD | Yanıt başlıklarını almak |
| OPTIONS | İletişim seçeneklerini öğrenmek |

### Gerçek hayat örneği

Bir film öneri uygulamasında:

```text
GET    /api/films
POST   /api/films
PUT    /api/films/5
PATCH  /api/films/5
DELETE /api/films/5
```

- GET: Filmleri listele.
- POST: Yeni film ekle.
- PUT: Film kaydını tamamen güncelle.
- PATCH: Film kaydının bir bölümünü güncelle.
- DELETE: Filmi sil.

### DevOps için önemi

API testlerinde, health check işlemlerinde
ve uygulama hatalarını incelerken HTTP
metotlarıyla karşılaşırız.

```bash
curl -X GET http://localhost:8000/api/films
```

Bu komut, ilgili endpoint mevcutsa
film listesini istemek için kullanılır.

---

## 4. HTTP Status Codes

HTTP Status Code, server'ın client'a
gönderdiği işlemin sonucunu belirten
sayısal koddur.

| Kod grubu | Anlamı |
|---|---|
| 1xx | Bilgilendirme |
| 2xx | Başarılı |
| 3xx | Yönlendirme |
| 4xx | Client tarafıyla ilişkili hata |
| 5xx | Server tarafıyla ilişkili hata |

### DevOps için önemli HTTP kodları

| Kod | Anlamı |
|---|---|
| 200 OK | İstek başarılı |
| 201 Created | Kaynak oluşturuldu |
| 204 No Content | Başarılı, yanıt gövdesi yok |
| 301 Moved Permanently | Kalıcı yönlendirme |
| 302 Found | Geçici yönlendirme |
| 400 Bad Request | Geçersiz istek |
| 401 Unauthorized | Kimlik doğrulama gerekli veya geçersiz |
| 403 Forbidden | Erişim reddedildi |
| 404 Not Found | Kaynak bulunamadı |
| 429 Too Many Requests | Çok fazla istek |
| 500 Internal Server Error | Sunucu içi hata |
| 502 Bad Gateway | Upstream sunucudan geçersiz yanıt |
| 503 Service Unavailable | Servis kullanılamıyor |
| 504 Gateway Timeout | Upstream zamanında yanıt vermedi |

### Gerçek DevOps senaryosu: 502 Bad Gateway

Bir Django uygulamasının önünde Nginx
çalıştığını düşünelim.

```text
User
  |
  v
Nginx
  |
  v
Django Backend
```

Django uygulaması durmuşsa veya Nginx
yanlış backend portuna bağlanıyorsa
kullanıcı 502 hatası alabilir.

Kontrol edilecekler:

- Backend çalışıyor mu?
- Backend doğru portta dinliyor mu?
- Nginx yapılandırması doğru mu?
- Container çalışıyor mu?
- Uygulama loglarında hata var mı?

```bash
sudo systemctl status nginx
sudo ss -lntp
docker ps
docker logs container_name
```

### Gerçek DevOps senaryosu: 504 Gateway Timeout

Nginx, backend uygulamasına istek gönderiyor
ancak zamanında cevap alamıyor.

Olası nedenler:

- Yavaş veritabanı sorguları.
- Aşırı sunucu yükü.
- Backend uygulamasının takılması.
- Ağ bağlantısı problemleri.

!!! tip "Mülakat bilgisi"
    502: Gateway, upstream ile geçerli
    bir iletişim kuramadı.

    504: Gateway, upstream'den zamanında
    cevap alamadı.

---

## 5. HTTP Headers

HTTP Headers, istek ve yanıt hakkında
ek bilgiler taşıyan alanlardır.

| Header | Görevi |
|---|---|
| Content-Type | Verinin formatını belirtir |
| Authorization | Kimlik doğrulama bilgisi taşır |
| Host | Hedef alan adını belirtir |
| User-Agent | Client hakkında bilgi verir |
| Cache-Control | Önbellek davranışını belirler |
| Cookie | Client'ın cookie bilgilerini taşır |
| Set-Cookie | Server'ın cookie oluşturmasını sağlar |
| Location | Yönlendirme adresini belirtir |

### DevOps örneği

Bir API, JSON formatında veri bekliyor.

```bash
curl -X POST http://localhost:8000/api/films \
  -H "Content-Type: application/json" \
  -d '{"name":"Interstellar"}'
```

Bu örnekte Content-Type başlığı,
gönderilen verinin JSON olduğunu belirtir.

!!! warning "Güvenlik"
    Authorization header içerisindeki token
    ve kimlik doğrulama bilgileri GitHub'a
    veya herkese açık loglara yazılmamalıdır.

---

## 6. HTTPS nedir?

HTTPS (Hypertext Transfer Protocol Secure),
HTTP iletişiminin TLS ile korunmuş halidir.

Varsayılan port: 443

HTTPS sayesinde:

- Veriler şifrelenir.
- Verilerin değiştirilmesine karşı koruma sağlanır.
- Sunucunun kimliği doğrulanabilir.

### Gerçek hayat örneği

HTTP, açık bir kartpostal göndermek gibidir.

HTTPS ise mesajı, yalnızca ilgili tarafların
okuyabileceği korumalı bir zarfla göndermeye
benzer.

| Özellik | HTTP | HTTPS |
|---|---|---|
| Varsayılan port | 80 | 443 |
| Şifreleme | Yok | Var |
| Veri bütünlüğü koruması | Yok | Var |
| Sunucu kimlik doğrulaması | Yok | TLS sertifikasıyla |

!!! note "Transport Protocol"
    HTTP/1.1 ve HTTP/2 genellikle TCP kullanır.

    HTTP/3 ise UDP üzerinde çalışan
    QUIC protokolünü kullanır.

---

## 7. TLS nedir?

TLS (Transport Layer Security),
ağ üzerinden gerçekleşen iletişimi
koruyan bir güvenlik protokolüdür.

TLS üç temel özellik sağlar:

- Confidentiality: Gizlilik.
- Integrity: Veri bütünlüğü.
- Authentication: Kimlik doğrulama.

### SSL ve TLS arasındaki fark

SSL, TLS'in eski öncülüdür.

Günümüzde güvenli bağlantılar için
TLS 1.2 ve TLS 1.3 kullanılır.

SSL sertifikası ifadesi yaygın olarak
kullanılsa da modern sistemlerde
iletişim TLS ile korunur.

### TLS Certificate nedir?

Sunucunun kimliğinin doğrulanmasına
yardımcı olan dijital sertifikadır.

Bir sertifikada şu bilgiler bulunabilir:

- Alan adları.
- Geçerlilik başlangıç ve bitiş tarihi.
- Sertifikayı imzalayan kuruluş.
- Public key.

### CA nedir?

CA (Certificate Authority),
dijital sertifikaları imzalayan
sertifika otoritesidir.

Örnek: Let's Encrypt.

### TLS Handshake

Basitleştirilmiş çalışma mantığı:

```text
Client                 Server
   |                      |
   | ---- ClientHello --> |
   |                      |
   | <-- ServerHello ---- |
   | <-- Certificate ---- |
   |                      |
   | Kimlik doğrulama ve  |
   | anahtar oluşturma    |
   |                      |
   | <== Encrypted Data =>|
```

Bu gösterim TLS bağlantısının genel
mantığını anlatır. Mesajların ayrıntıları
TLS sürümüne göre değişebilir.

### DevOps örneği

Bir web sitesinin sertifikasının süresi
dolduğunda kullanıcılar güvenlik uyarısıyla
karşılaşabilir.

Uygulama çalışıyor olsa bile HTTPS
bağlantısı başarısız olabilir.

Sertifikayı incelemek için:

```bash
openssl s_client -connect example.com:443 \
  -servername example.com
```

Sertifika tarihlerini görmek için:

```bash
openssl s_client -connect example.com:443 \
  -servername example.com </dev/null 2>/dev/null \
  | openssl x509 -noout -dates
```

Bu komutlar Linux veya WSL ortamında
OpenSSL kuruluysa kullanılabilir.

!!! tip "DevOps için önemi"
    TLS sertifikalarının süresini izlemek,
    yenileme işlemlerini otomatikleştirmek
    ve HTTPS hatalarını çözmek önemlidir.

---

## 8. TLS Termination nedir?

TLS Termination, şifreli bağlantının
bir proxy veya load balancer üzerinde
sonlandırılmasıdır.

```text
User
  |
  | HTTPS :443
  v
Nginx / Load Balancer
  |
  | HTTP :8000
  v
Backend Application
```

Bu örnekte Nginx, HTTPS bağlantısını
karşılar ve backend'e HTTP isteği gönderir.

### DevOps için önemi

- Sertifikalar merkezi olarak yönetilebilir.
- Backend uygulamalarının yapılandırması
  sadeleşebilir.
- Birden fazla uygulama aynı proxy
  üzerinden yayınlanabilir.

!!! warning "Güvenlik"
    Proxy ile backend arasındaki trafiğin
    HTTP olması, bu bölümün şifrelenmediği
    anlamına gelir.

    Güvenlik gereksinimlerine göre backend
    bağlantısında da TLS kullanılmalıdır.

---

## 9. SSH nedir?

SSH (Secure Shell), uzak sistemlere
güvenli şekilde bağlanmayı sağlayan
bir ağ protokolüdür.

Varsayılan port: 22/TCP

SSH ile:

- Linux sunucularına bağlanabiliriz.
- Uzak sunucuda komut çalıştırabiliriz.
- Sistem yönetimi yapabiliriz.
- Dosya aktarabiliriz.
- Deployment işlemleri gerçekleştirebiliriz.

### Gerçek DevOps senaryosu

AWS üzerinde bir Linux sunucumuz var.

Kendi bilgisayarımızdan bu sunucuya
bağlanmak istiyoruz.

```bash
ssh ubuntu@192.168.1.10
```

Bağlantı kurulduktan sonra yazdığımız
komutlar uzak sunucu üzerinde çalışır.

```bash
docker ps
df -h
free -h
```

- docker ps: Çalışan container'lar.
- df -h: Disk kullanımı.
- free -h: Bellek kullanımı.

### SSH Key Authentication

SSH bağlantısında parola yerine
anahtar tabanlı kimlik doğrulama
kullanılabilir.

İki anahtar bulunur:

- Public Key: Açık anahtar.
- Private Key: Özel anahtar.

Anahtar oluşturmak için:

```bash
ssh-keygen -t ed25519
```

Public key'i sunucuya eklemek için:

```bash
ssh-copy-id user@192.168.1.10
```

Belirli bir private key ile bağlanmak için:

```bash
ssh -i ~/.ssh/id_ed25519 user@192.168.1.10
```

!!! danger "Çok önemli"
    Private key kimseyle paylaşılmaz.

    GitHub'a yüklenmez.

    Public key ise erişim yetkisi
    tanımlanacak sunucuya eklenebilir.

---

## 10. SSH Port Forwarding (SSH Tunnel)

SSH üzerinden şifreli bir tünel
oluşturulabilir.

### Gerçek DevOps senaryosu

Bir PostgreSQL veritabanı internete
açık değil.

Veritabanına doğrudan erişemiyoruz
ancak SSH sunucusuna erişimimiz var.

```bash
ssh -N -L 15432:127.0.0.1:5432 \
  user@192.168.1.10
```

```text
Local Computer
127.0.0.1:15432
       |
       | SSH Tunnel
       v
Remote Server
127.0.0.1:5432
       |
   PostgreSQL
```

Bu örnekte PostgreSQL, SSH sunucusunun
üzerinde çalışmaktadır.

Kendi bilgisayarımızdaki 15432 portuna
bağlandığımızda trafik SSH tüneli
üzerinden veritabanına ulaşır.

Bu yöntem, veritabanını doğrudan
internete açmadan erişim sağlayabilir.

---

## 11. DNS nedir?

DNS (Domain Name System), alan adlarıyla
ilişkili IP adreslerini ve diğer DNS
kayıtlarını çözümleyen sistemdir.

Port: 53/TCP ve 53/UDP

Örneğin:

```text
example.com
     |
     v
DNS Resolution
     |
     v
IP Address
```

DevOps'ta DNS şu alanlarda önemlidir:

- Domain yapılandırması.
- Cloud servisleri.
- Docker container iletişimi.
- Kubernetes service discovery.
- Load balancing.
- Uygulama bağlantı hataları.

DNS konusunu ayrı bir bölümde
detaylı olarak inceleyeceğiz.

---

## 12. DHCP nedir?

DHCP (Dynamic Host Configuration Protocol),
cihazlara otomatik olarak ağ yapılandırması
sağlayan bir protokoldür.

IPv4 için:

- DHCP Server: UDP 67
- DHCP Client: UDP 68

DHCP ile cihazlara şu bilgiler verilebilir:

- IP Address.
- Subnet Mask.
- Default Gateway.
- DNS Server.

### DORA süreci

DHCP'nin yaygın ilk adres alma süreci:

```text
D - Discover
O - Offer
R - Request
A - Acknowledge
```

- Discover: Client DHCP server arar.
- Offer: Server IP adresi teklif eder.
- Request: Client teklifi ister.
- Acknowledge: Server isteği onaylar.

### Gerçek hayat örneği

Telefonumuzla bir Wi-Fi ağına bağlandığımızda
IP adresini genellikle elle girmeyiz.

DHCP gerekli ağ bilgilerini otomatik
olarak sağlar.

### DevOps için önemi

- Virtual Machine ağ yapılandırması.
- Cloud instance ağ ayarları.
- Otomatik IP adresleme.
- Ağ bağlantısı sorunları.

---

## 13. FTP, SFTP ve SCP

### FTP (File Transfer Protocol)

Dosya aktarımı için kullanılan eski
bir protokoldür.

Kontrol bağlantısı: TCP 21

Veri aktarımı için ayrı bağlantılar
kullanabilir.

Standart FTP iletişimi şifrelenmez.

### SFTP (SSH File Transfer Protocol)

SSH üzerinden güvenli dosya aktarımı
sağlayan protokoldür.

Genellikle TCP 22 kullanır.

```bash
sftp user@192.168.1.10
```

### SCP (Secure Copy)

SSH üzerinden dosya kopyalamak için
kullanılan komuttur.

Yerel bilgisayardan sunucuya:

```bash
scp app.zip user@192.168.1.10:/home/user/
```

Sunucudan yerel bilgisayara:

```bash
scp user@192.168.1.10:/home/user/app.log .
```

Modern OpenSSH sürümlerinde scp komutu
varsayılan olarak SFTP protokolünü
kullanabilir.

### DevOps örneği

Bir sunucudaki log dosyasını kendi
bilgisayarımıza indirip incelemek
istiyoruz.

SCP veya SFTP kullanabiliriz.

| Özellik | FTP | SFTP | SCP |
|---|---|---|---|
| Şifreli aktarım | Hayır | Evet | Evet |
| Yaygın port | 21 (kontrol) | 22 | 22 |
| Kullanım | Eski sistemler | Dosya yönetimi | Dosya kopyalama |

!!! note "Önemli"
    SFTP, FTP'nin şifrelenmiş hali değildir.

    SSH tabanlı farklı bir protokoldür.

    FTPS ise FTP'nin TLS ile korunan halidir.

---

## 14. NTP nedir?

NTP (Network Time Protocol),
cihazların sistem saatlerini eşitlemek
için kullanılan protokoldür.

Varsayılan port: UDP 123

### DevOps için neden önemlidir?

Bir sistemde birden fazla sunucu,
container ve servis çalışabilir.

Bu sistemlerin saatleri farklıysa:

- Log kayıtlarını karşılaştırmak zorlaşır.
- TLS sertifikası doğrulaması bozulabilir.
- Token geçerlilik kontrolleri hata verebilir.
- Monitoring verileri yanlış zamanlarla
  ilişkilendirilebilir.

### Gerçek DevOps senaryosu

Bir uygulama saat 14:00'te hata veriyor.

Ancak veritabanı sunucusunun saati
5 dakika geride.

İki sistemin loglarını karşılaştırırken
olayın gerçek sırasını anlamak zorlaşır.

Linux sistem saatini kontrol etmek için:

```bash
timedatectl
```

Chrony kullanılan sistemlerde:

```bash
chronyc tracking
chronyc sources
```

!!! tip "Akılda kalsın"
    NTP sadece saatin doğru görünmesi
    için değil, dağıtık sistemlerin
    düzgün çalışması için de önemlidir.

---

## 15. SMTP nedir?

SMTP (Simple Mail Transfer Protocol),
e-posta göndermek için kullanılan
bir protokoldür.

| Port | Kullanım |
|---|---|
| TCP 25 | Sunucular arası e-posta aktarımı |
| TCP 587 | E-posta gönderimi (submission) |
| TCP 465 | Implicit TLS ile submission |

### DevOps örneği

Bir sunucunun CPU kullanımı çok yükseldi.

Monitoring sistemi yöneticilere
e-posta ile alarm gönderebilir.

```text
Server
  |
  v
Monitoring System
  |
  v
SMTP Server
  |
  v
DevOps Engineer
```

SMTP'nin ayrıntılı yönetimi başlangıç
seviyesinde zorunlu değildir.

Ne işe yaradığını bilmek yeterlidir.

---

## 16. Health Check nedir?

Health Check, bir uygulamanın çalışıp
çalışmadığını kontrol etmek için
kullanılan mekanizmadır.

Örneğin bir uygulamada:

```text
GET /health
```

endpoint'i bulunabilir.

Uygulama sağlıklıysa:

```text
HTTP 200 OK
```

yanıtı döndürebilir.

### DevOps örneği

```bash
curl -s -o /dev/null -w "%{http_code}\n" \
  http://localhost:8000/health
```

Bu komut HTTP status code değerini
görüntüler.

Health check mekanizmaları:

- Docker.
- Kubernetes.
- Load Balancer.
- Monitoring sistemleri.
- CI/CD pipeline'ları.

gibi alanlarda kullanılabilir.

!!! warning "Önemli"
    Bir endpoint'in 200 dönmesi,
    uygulamanın tüm özelliklerinin
    sorunsuz çalıştığını kanıtlamaz.

    Health check kapsamı doğru
    tasarlanmalıdır.

---

## 17. Mini Lab — HTTP Status Codes

Python kurulu bir Linux veya WSL
ortamında uygulanabilir.

### Adım 1: Test klasörü oluştur

```bash
mkdir http-lab
cd http-lab
echo "Hello DevOps" > index.html
```

### Adım 2: HTTP server başlat

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

### Adım 3: Yeni terminal aç

```bash
curl -i http://127.0.0.1:8000/index.html
```

Beklenen sonuç:

```text
HTTP/1.0 200 OK
```

### Adım 4: Olmayan dosyayı iste

```bash
curl -i http://127.0.0.1:8000/missing.html
```

Beklenen sonuç:

```text
HTTP/1.0 404 File not found
```

### Adım 5: Yalnızca header bilgilerini al

```bash
curl -I http://127.0.0.1:8000/index.html
```

### Adım 6: Bağlantı ayrıntılarını incele

```bash
curl -v http://127.0.0.1:8000/index.html
```

!!! success "Bu deneyde ne öğrendik?"
    HTTP request ve response mantığını,
    status code değerlerini ve curl
    komutunun kullanımını gözlemledik.

    Test bittikten sonra Ctrl+C ile
    HTTP server'ı durdurabiliriz.

---

## 18. Sözlü Mülakat Soruları

??? question "HTTP ve HTTPS arasındaki fark nedir?"
    HTTPS, HTTP iletişimini TLS ile korur.
    Gizlilik, veri bütünlüğü ve sunucu
    kimlik doğrulaması sağlar.

??? question "HTTP ve HTTPS hangi portları kullanır?"
    Varsayılan olarak HTTP 80,
    HTTPS 443 kullanır.

??? question "401 ve 403 arasındaki fark nedir?"
    401, geçerli kimlik doğrulama
    bilgilerinin bulunmadığını belirtir.

    403, server'ın erişime izin
    vermediğini belirtir.

??? question "502 ve 504 arasındaki fark nedir?"
    502, gateway'in upstream'den geçerli
    bir yanıt alamadığını belirtir.

    504, upstream'in zamanında yanıt
    vermediğini belirtir.

??? question "TLS ne işe yarar?"
    Ağ iletişiminde gizlilik, veri
    bütünlüğü ve kimlik doğrulama sağlar.

??? question "TLS Termination nedir?"
    TLS bağlantısının proxy veya load
    balancer gibi bir bileşen üzerinde
    sonlandırılmasıdır.

??? question "SSH ne işe yarar?"
    Uzak sistemlere güvenli bağlantı
    kurmayı ve yönetim işlemleri
    gerçekleştirmeyi sağlar.

??? question "SSH hangi portu kullanır?"
    Varsayılan olarak TCP 22.

??? question "Private key GitHub'a yüklenebilir mi?"
    Hayır. Private key gizli tutulmalıdır.

??? question "SSH Tunnel ne işe yarar?"
    Ağ trafiğinin SSH üzerinden
    şifreli şekilde taşınmasını sağlar.

??? question "DHCP ne işe yarar?"
    Cihazlara IP adresi ve diğer ağ
    yapılandırmalarını otomatik sağlar.

??? question "DORA nedir?"
    Discover, Offer, Request ve
    Acknowledge aşamalarından oluşan
    yaygın DHCP adres alma sürecidir.

??? question "FTP ve SFTP arasındaki fark nedir?"
    Standart FTP şifrelenmez.

    SFTP, SSH üzerinden güvenli
    dosya aktarımı sağlar.

??? question "NTP DevOps için neden önemlidir?"
    Sunucuların saatlerini eşitleyerek
    log, monitoring ve güvenlik
    işlemlerinin tutarlı çalışmasına
    yardımcı olur.

??? question "Health Check nedir?"
    Uygulamanın sağlık durumunu
    belirlemek için kullanılan
    kontrol mekanizmasıdır.

??? question "curl -I komutu ne yapar?"
    HTTP için HEAD isteği göndererek
    yanıt başlıklarını gösterir.

??? question "curl -v komutu ne yapar?"
    Bağlantı ve protokol ayrıntılarını
    görüntüler.

---

## Quick Reference — Hap Bilgiler

| Protokol | Varsayılan / yaygın port | Görevi |
|---|---|---|
| HTTP | 80 | Web iletişimi |
| HTTPS | 443 | TLS ile korunan web iletişimi |
| SSH | TCP 22 | Uzak sunucu yönetimi |
| DNS | TCP/UDP 53 | İsim çözümleme |
| DHCPv4 | UDP 67/68 | Otomatik IP yapılandırması |
| FTP | TCP 21 | Dosya aktarımı (kontrol) |
| SFTP | TCP 22 | Güvenli dosya aktarımı |
| NTP | UDP 123 | Zaman senkronizasyonu |
| SMTP | TCP 25/465/587 | E-posta gönderimi |

| Komut | Görevi |
|---|---|
| curl -I | HTTP başlıklarını inceleme |
| curl -v | Bağlantı ayrıntılarını inceleme |
| curl -i | Header ve response body görüntüleme |
| ssh user@IP | Uzak sunucuya bağlanma |
| ssh-keygen | SSH anahtarı oluşturma |
| scp | Dosya kopyalama |
| openssl s_client | TLS bağlantısını inceleme |
| timedatectl | Sistem saatini kontrol etme |

!!! success "DevOps için mutlaka öğren"
    HTTP request-response mantığı.

    HTTP status codes.

    Özellikle 401, 403, 404, 500,
    502, 503 ve 504 hataları.

    HTTPS ve TLS.

    SSH ve SSH Key Authentication.

    SSH Tunnel.

    curl komutunun kullanımı.

    Health Check mantığı.
