# TCP & UDP — Transport Layer Protocols

## 1. Transport Layer nedir?

Transport Layer, OSI modelinin 4. katmanıdır.

Farklı cihazlarda çalışan uygulamalar arasında
veri iletişimini sağlar.

Bu katmanın en önemli iki protokolü:

- TCP (Transmission Control Protocol)
- UDP (User Datagram Protocol)

IP adresi verinin hangi cihaza gideceğini,
port numarası ise hangi uygulamaya veya
servise ulaşacağını belirlemeye yardımcı olur.

### Gerçek hayat örneği

Bir şirkete kargo gönderdiğimizi düşünelim.

- IP adresi: Şirketin adresi.
- Port numarası: İlgili departman.
- TCP/UDP: Gönderim yöntemi.

---

## 2. TCP nedir?

TCP (Transmission Control Protocol),
bağlantı odaklı ve güvenilir veri iletimi
sağlayan bir taşıma katmanı protokolüdür.

Veri gönderilmeden önce bağlantı kurulur.

TCP'nin özellikleri:

- Connection-oriented (bağlantı odaklı).
- Verilerin sıralı iletilmesini sağlar.
- Kayıp verileri yeniden gönderebilir.
- Alındı onayı (ACK) kullanır.
- Akış kontrolü sağlar.
- Ağ yoğunluğuna göre gönderim hızını ayarlar.

TCP, bağlantı devam ettiği sürece güvenilir
bir byte akışı sağlamayı amaçlar.

### Gerçek hayat örneği

Bir arkadaşımıza önemli belgeler gönderiyoruz.

Her belgenin ulaştığını kontrol ediyoruz.
Eksik belge varsa yeniden gönderiyoruz.

TCP'nin çalışma mantığı buna benzer.

### TCP nerelerde kullanılır?

| Protokol / Servis | Yaygın port |
|---|---|
| HTTP | 80 |
| HTTPS (HTTP/1.1 ve HTTP/2) | 443 |
| SSH | 22 |
| PostgreSQL | 5432 |
| MySQL | 3306 |
| Redis | 6379 |
| SMTP | 25 |

### DevOps örneği

Bir Django uygulamasının PostgreSQL
veritabanına bağlandığını düşünelim.

```text
Django Backend
      |
      | TCP 5432
      |
PostgreSQL Database
```

Veritabanına gönderilen sorguların eksiksiz
ve doğru sırayla iletilmesi önemlidir.

Bu nedenle PostgreSQL ağ bağlantılarında
TCP kullanılır.

!!! warning "Önemli"
    TCP'nin güvenilir olması, verilerin
    şifrelendiği anlamına gelmez.

    Şifreleme için TLS gibi ek mekanizmalar
    kullanılmalıdır.

---

## 3. UDP nedir?

UDP (User Datagram Protocol),
bağlantısız bir taşıma katmanı protokolüdür.

Veri göndermeden önce TCP gibi bir
bağlantı kurmaz.

UDP'nin özellikleri:

- Connectionless (bağlantısız).
- Teslim garantisi vermez.
- Sıralı teslim garantisi vermez.
- Kendiliğinden yeniden gönderim yapmaz.
- Düşük protokol yüküne sahiptir.
- Gecikmeye duyarlı uygulamalarda kullanılabilir.

Gerekli durumlarda uygulamalar kendi
güvenilirlik mekanizmalarını oluşturabilir.

### Gerçek hayat örneği

Canlı bir futbol karşılaşması izlediğimizi
düşünelim.

Görüntünün küçük bir bölümü kaybolduğunda
yayının sürekli durup eksik görüntüyü
beklemesini istemeyiz.

Yayının devam etmesi daha önemli olabilir.

UDP bu tür gecikmeye duyarlı iletişimlerde
tercih edilebilir.

### UDP nerelerde kullanılır?

| Protokol / Servis | Yaygın port |
|---|---|
| DNS sorguları | 53 |
| DHCP Server | 67 |
| DHCP Client | 68 |
| NTP | 123 |
| HTTP/3 (QUIC üzerinden) | 443 |
| Bazı VPN protokolleri | Değişken |

Canlı ses, görüntü ve çevrim içi oyunlarda
da UDP kullanılabilir.

!!! note "DNS"
    DNS yalnızca UDP kullanmaz.

    TCP üzerinden de çalışabilir.
    Yaygın DNS sorgularında UDP kullanılırken
    bazı büyük yanıtlar ve zone transferleri
    için TCP kullanılabilir.

---

## 4. TCP ve UDP arasındaki farklar

| Özellik | TCP | UDP |
|---|---|---|
| Bağlantı | Bağlantı odaklı | Bağlantısız |
| Teslim kontrolü | Var | Yerleşik değil |
| Sıralı teslim | Var | Garanti edilmez |
| Yeniden gönderim | Var | Yerleşik değil |
| Handshake | Var | Yok |
| Protokol yükü | Daha yüksek | Daha düşük |
| Kullanım | Web, SSH, DB | DNS, NTP, canlı iletişim |

!!! tip "Akılda kalsın"
    TCP = Kontrollü ve güvenilir veri akışı.

    UDP = Bağlantısız ve düşük protokol yükü.

    UDP her durumda TCP'den daha hızlı değildir.
    Gerçek performans uygulamaya ve ağ koşullarına
    bağlıdır.

---

## 5. Three-Way Handshake nedir?

TCP bağlantısının kurulması için kullanılan
üç aşamalı bağlantı mekanizmasıdır.

Aşamalar:

1. SYN
2. SYN-ACK
3. ACK

```text
Client                    Server
   |                         |
   | -------- SYN ---------> |
   |                         |
   | <----- SYN + ACK ------ |
   |                         |
   | -------- ACK ---------> |
   |                         |
   |   Connection Established
   |                         |
   | <====== DATA =========> |
```

### SYN (Synchronize)

Client, server ile bağlantı kurmak ister.

### SYN-ACK

Server bağlantı isteğini aldığını bildirir
ve kendi bağlantı parametrelerini gönderir.

### ACK (Acknowledgment)

Client, server'ın cevabını onaylar.

TCP bağlantısı kurulmuş olur.

### Gerçek hayat örneği

Telefon görüşmesi başlatmak gibi düşünebiliriz.

- Client: Alo, beni duyuyor musun?
- Server: Evet, seni duyuyorum. Sen beni duyuyor musun?
- Client: Evet, duyuyorum.

Artık iletişim başlayabilir.

### DevOps örneği

Linux sunucusuna SSH ile bağlanırken:

```bash
ssh user@192.168.1.10
```

SSH protokolü çalışmaya başlamadan önce
TCP bağlantısı kurulur.

TCP bağlantısı kurulamazsa SSH oturumu
da başlatılamaz.

!!! tip "Mülakat bilgisi"
    Three-Way Handshake:

    SYN -> SYN-ACK -> ACK

    TCP bağlantısı kurmak için kullanılır.

    UDP'de bu mekanizma bulunmaz.

---

## 6. TCP bağlantısı nasıl sonlandırılır?

TCP bağlantıları normal şekilde
sonlandırılırken FIN ve ACK mesajları
kullanılabilir.

```text
Client                    Server
   | -------- FIN ---------> |
   | <------- ACK ---------- |
   | <------- FIN ---------- |
   | -------- ACK ---------> |
```

Bu yaygın bir bağlantı sonlandırma örneğidir.

Gerçek bağlantılarda bazı mesajlar
birleştirilebilir.

### FIN nedir?

Gönderen tarafın artık veri göndermeyeceğini
belirtir.

### RST nedir?

TCP bağlantısının reddedilmesi veya
aniden sonlandırılması için kullanılabilir.

### DevOps örneği

Bir uygulamanın loglarında şu hatayı görebiliriz:

```text
Connection reset by peer
```

Bu hata TCP bağlantısının karşı taraf
veya aradaki bir ağ bileşeni tarafından
resetlenmiş olabileceğini gösterir.

Uygulama logları, proxy ve ağ
yapılandırmaları incelenmelidir.

---

## 7. Sequence Number ve ACK

TCP, verilerin sırasını takip etmek için
sequence number kullanır.

ACK numarası ise alıcının sıradaki
beklediği byte numarasını belirtir.

Veri kaybolursa TCP gerekli verileri
yeniden gönderebilir.

Bu işleme retransmission adı verilir.

### DevOps için önemi

Ağ üzerinde sürekli TCP retransmission
görülmesi şu problemlere işaret edebilir:

- Paket kaybı.
- Ağ yoğunluğu.
- Ağ bağlantısı problemleri.

Wireshark veya tcpdump gibi araçlarla
bu durumlar incelenebilir.

---

## 8. Port nedir?

Port, ağ iletişiminde uygulamaların
ve servislerin ayırt edilmesini sağlayan
16 bitlik sayısal bir tanımlayıcıdır.

Port numaraları 0 ile 65535 arasındadır.

Port 0 normal servis bağlantıları için
kullanılmaz.

Bir sunucu üzerinde aynı anda farklı
uygulamalar çalışabilir.

```text
Server IP: 192.168.1.10

SSH:         22
Nginx:       80
HTTPS:       443
PostgreSQL:  5432
Django:      8000
```

IP adresi aynı olsa bile farklı portlar
üzerinden farklı servislere erişilebilir.

### TCP ve UDP portları

TCP ve UDP ayrı port numarası alanlarına
sahiptir.

Örneğin:

```text
53/TCP
53/UDP
```

aynı port numarasını kullanmalarına rağmen
farklı transport protokolleridir.

Firewall kurallarında port numarasının
yanında protokol de önemlidir.

---

## 9. Source Port ve Destination Port

Bir client, server'a bağlantı kurarken
kaynak ve hedef port numaraları kullanılır.

Örnek:

```text
Client IP:        192.168.1.15
Source Port:      51234

Server IP:        192.168.1.20
Destination Port: 443

Protocol:         TCP
```

Client'ın kaynak portu genellikle işletim
sistemi tarafından geçici olarak atanır.

Bu tür portlara ephemeral port denir.

Server ise belirli bir port üzerinde
bağlantı bekleyebilir.

### DevOps örneği

Bir web sunucusuna aynı anda binlerce
kullanıcı bağlanabilir.

Hepsi server'ın 443 portuna bağlansa bile
kaynak IP ve port bilgileri farklı
olabileceğinden bağlantılar ayırt edilir.

---

## 10. Socket nedir?

Socket, uygulamaların ağ üzerinden
veri gönderip alabilmesi için işletim
sisteminin sunduğu iletişim uç noktasıdır.

Bir ağ uç noktası genellikle IP adresi
ve port numarasıyla ifade edilir.

Örnek:

```text
192.168.1.10:8000
```

Bir TCP bağlantısı şu dört bilgiyle
ayırt edilebilir:

- Source IP
- Source Port
- Destination IP
- Destination Port

Transport protokolü de dahil edildiğinde
bu bilgilere 5-tuple adı verilir.

### DevOps örneği

```text
192.168.1.15:51234
         |
         | TCP
         |
192.168.1.10:8000
```

Client, Django uygulamasının çalıştığı
server'a TCP bağlantısı kurmaktadır.

---

## 11. TCP Connection States

Linux sunucularında TCP bağlantılarının
durumlarını inceleyebiliriz.

| Durum | Anlamı |
|---|---|
| LISTEN | Yeni bağlantı bekleniyor |
| SYN-SENT | Bağlantı isteği gönderildi |
| SYN-RECV | Bağlantı isteği alındı |
| ESTABLISHED | Bağlantı kuruldu |
| CLOSE-WAIT | Karşı taraf bağlantıyı kapatıyor, yerel uygulamanın kapatması bekleniyor |
| TIME-WAIT | Kapanan bağlantı için geçici bekleme |

### Linux komutları

```bash
ss -tan
```

TCP bağlantılarını ve durumlarını gösterir.

```bash
ss -lnt
```

Dinleme durumundaki TCP socket'lerini gösterir.

```bash
sudo ss -lntp
```

Dinleyen TCP portlarını ve ilgili process
bilgilerini gösterir.

```bash
sudo ss -lnup
```

UDP socket'lerini ve ilgili process
bilgilerini gösterir.

### Gerçek DevOps senaryosu

Bir Django uygulamasının çalışmadığı
bildiriliyor.

İlk olarak uygulamanın beklenen portta
dinleyip dinlemediğini kontrol ederiz.

```bash
sudo ss -lntp
```

Örnek çıktı:

```text
LISTEN  0  128  127.0.0.1:8000
```

Uygulama yalnızca localhost üzerinde
dinlemektedir.

Başka bir cihazdan doğrudan erişim
sağlanamamasının nedeni bu olabilir.

---

## 12. Connection Refused ve Timeout

DevOps çalışmalarında en sık
karşılaşılabilecek bağlantı hatalarındandır.

### Connection Refused

```text
Connection refused
```

TCP bağlantı isteğinin reddedildiğini
gösterir.

Olası nedenler:

- Hedef servis çalışmıyor.
- İlgili portta dinleyen uygulama yok.
- Yanlış port kullanılıyor.
- Firewall bağlantıyı aktif olarak reddediyor.

### Connection Timeout

```text
Connection timed out
```

Beklenen süre içerisinde bağlantı
kurulamadığını veya yanıt alınamadığını
gösterir.

Olası nedenler:

- Firewall paketleri sessizce düşürüyor.
- Routing problemi var.
- Hedef sunucuya ulaşılamıyor.
- Ağ üzerinde paket kaybı var.

### Connection Reset

```text
Connection reset by peer
```

TCP bağlantısının resetlendiğini gösterir.

Olası nedenler:

- Uygulama bağlantıyı aniden kapattı.
- Proxy bağlantıyı sonlandırdı.
- Servis yeniden başlatıldı.
- Aradaki ağ bileşeni bağlantıyı resetledi.

!!! warning "Troubleshooting"
    Bu hatalar tek başına problemin kesin
    nedenini göstermez.

    Ağ, firewall ve uygulama logları
    birlikte incelenmelidir.

---

## 13. Ping çalışıyor ama uygulama açılmıyor

Ping, ICMP protokolünü kullanır.

Bir sunucunun ping isteğine cevap vermesi,
TCP veya UDP servislerinin çalıştığını
kanıtlamaz.

### Gerçek DevOps senaryosu

```bash
ping -c 4 192.168.1.10
```

Ping başarılı.

Ancak:

```bash
curl http://192.168.1.10:8000
```

Connection refused hatası veriyor.

Bu durumda IP seviyesinde erişim mevcut
olabilir ancak uygulamanın TCP portunda
bir problem vardır.

Kontrol edilmesi gerekenler:

- Uygulama çalışıyor mu?
- Doğru portta dinliyor mu?
- Firewall erişime izin veriyor mu?
- Dinleme adresi doğru mu?

!!! tip "Akılda kalsın"
    Ping başarılı = ICMP iletişimi başarılı.

    Uygulamanın çalıştığı anlamına gelmez.

---

## 14. DevOps için bağlantı test komutları

### ping

```bash
ping -c 4 192.168.1.10
```

ICMP üzerinden ağ erişimini test eder.

### curl

```bash
curl -v --connect-timeout 5 https://example.com
```

HTTP/HTTPS bağlantısını test eder.

Bağlantı ve protokol ayrıntılarını gösterir.

### netcat (nc)

```bash
nc -vz -w 3 192.168.1.10 5432
```

PostgreSQL'in TCP portuna bağlantı
kurulup kurulamadığını test eder.

Başarılı olması veritabanı kullanıcı
bilgilerinin doğru olduğunu kanıtlamaz.

Yalnızca TCP bağlantısının kurulabildiğini
gösterir.

### tcpdump

```bash
sudo tcpdump -i any -nn 'tcp port 8000'
```

8000 numaralı TCP portuyla ilişkili
ağ trafiğini görüntüler.

TCP handshake ve bağlantı problemlerini
incelemek için kullanılabilir.

```bash
sudo tcpdump -i any -nn 'udp port 53'
```

UDP üzerinden gerçekleşen DNS trafiğini
incelemek için kullanılabilir.

Yalnızca yetkili olduğumuz sistemlerde
ağ trafiği yakalamalıyız.

---

## 15. Docker'da TCP ve UDP

Docker container portları host
bilgisayara yayınlanabilir.

### TCP port yayınlama

```bash
docker run --rm -p 127.0.0.1:8080:80/tcp nginx
```

Host bilgisayarın 8080 numaralı TCP
portunu container'ın 80 numaralı
TCP portuna yönlendirir.

```text
Host:      127.0.0.1:8080
Container: 80/TCP
```

Tarayıcıdan:

```text
http://127.0.0.1:8080
```

adresine erişebiliriz.

### UDP port yayınlama

UDP kullanan bir uygulama için port
yayınlama biçimi şu şekildedir:

```text
-p 5353:53/udp
```

Docker'da protokol belirtilmezse
varsayılan olarak TCP kullanılır.

### Docker Compose örneği

```yaml
services:
  web:
    image: nginx
    ports:
      - "127.0.0.1:8080:80/tcp"
```

!!! warning "Önemli"
    Dockerfile içerisindeki EXPOSE komutu
    tek başına portu host üzerinde yayınlamaz.

    Bunun için port publishing yapılandırması
    gerekir.

---

## 16. Kubernetes'te TCP ve UDP

Kubernetes Service kaynaklarında
transport protokolü belirtilebilir.

Örnek:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-service
spec:
  selector:
    app: web
  ports:
    - protocol: TCP
      port: 80
      targetPort: 8080
```

Bu Service, kendisine 80 numaralı TCP
portundan gelen trafiği uygun Pod'ların
8080 numaralı portuna yönlendirir.

- port: Service'in portu.
- targetPort: Hedef Pod portu.
- protocol: Transport protokolü.

Kubernetes Service kaynaklarında
varsayılan protokol TCP'dir.

UDP de yapılandırılabilir.

---

## 17. Mini Lab — TCP bağlantısını inceleme

Bu uygulamayı Python kurulu bir Linux
veya WSL ortamında yapabiliriz.

### Adım 1 — Test klasörü oluştur

```bash
mkdir tcp-lab
cd tcp-lab
```

### Adım 2 — HTTP server başlat

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

### Adım 3 — Yeni terminal aç

Dinleyen portu kontrol et:

```bash
ss -lntp
```

Beklenen dinleme adresi:

```text
127.0.0.1:8000
```

### Adım 4 — Bağlantıyı test et

```bash
curl -v http://127.0.0.1:8000
```

HTTP isteğinin başarılı olduğunu gözlemle.

### Adım 5 — TCP bağlantısını test et

Netcat kuruluysa:

```bash
nc -vz 127.0.0.1 8000
```

TCP bağlantısı başarılı olmalıdır.

### Adım 6 — Server'ı durdur

İlk terminalde Ctrl+C tuşlarına bas.

Ardından tekrar dene:

```bash
curl http://127.0.0.1:8000
```

Başka bir servis aynı portta çalışmıyorsa
connection refused hatası alınabilir.

!!! success "Bu deneyde ne öğrendik?"
    Bir uygulamanın portta dinlemesini,
    TCP bağlantısının kurulmasını ve
    servis durduğunda bağlantının
    neden reddedilebildiğini gözlemledik.

---

## 18. Mini Lab — Python ile UDP

### UDP Server

udp_server.py isimli dosya oluştur.

```python
import socket

server = socket.socket(
    socket.AF_INET,
    socket.SOCK_DGRAM
)

server.bind(("127.0.0.1", 9999))

print("UDP Server listening...")

data, address = server.recvfrom(1024)

print("Received:", data.decode())
print("Client:", address)

server.close()
```

### UDP Client

udp_client.py isimli dosya oluştur.

```python
import socket

client = socket.socket(
    socket.AF_INET,
    socket.SOCK_DGRAM
)

client.sendto(
    b"Hello DevOps!",
    ("127.0.0.1", 9999)
)

client.close()
```

İlk terminalde:

```bash
python3 udp_server.py
```

İkinci terminalde:

```bash
python3 udp_client.py
```

Server tarafında beklenen çıktı:

```text
UDP Server listening...
Received: Hello DevOps!
Client: ('127.0.0.1', ...)
```

### Burada ne oldu?

Client, TCP handshake gerçekleştirmeden
UDP datagramı gönderdi.

UDP server mesajı aldı.

Client tarafında sendto işleminin
başarılı olması mesajın karşı tarafa
kesinlikle ulaştığını kanıtlamaz.

---

## 19. Sözlü Mülakat Soruları

??? question "TCP ve UDP hangi OSI katmanında çalışır?"
    Transport Layer, yani Layer 4.

??? question "TCP ve UDP arasındaki temel fark nedir?"
    TCP bağlantı odaklıdır ve güvenilir,
    sıralı veri akışı sağlar.

    UDP bağlantısızdır ve yerleşik teslim
    garantisi sağlamaz.

??? question "Three-Way Handshake nedir?"
    TCP bağlantısı kurmak için kullanılan
    SYN, SYN-ACK ve ACK aşamalarından oluşan
    mekanizmadır.

??? question "UDP neden tercih edilir?"
    Düşük protokol yükü ve bağlantı kurma
    zorunluluğunun bulunmaması nedeniyle
    gecikmeye duyarlı uygulamalarda
    tercih edilebilir.

??? question "TCP şifreleme sağlar mı?"
    Hayır. Şifreleme için TLS gibi ek
    mekanizmalar kullanılmalıdır.

??? question "DNS TCP mi UDP mi kullanır?"
    Her ikisini de kullanabilir.
    Yaygın sorgularda UDP 53 kullanılır.

??? question "HTTPS hangi transport protokolünü kullanır?"
    HTTP/1.1 ve HTTP/2 genellikle TCP kullanır.
    HTTP/3 ise UDP üzerinde çalışan QUIC kullanır.

??? question "Port nedir?"
    Ağ iletişiminde uygulamaları ve
    servisleri ayırt etmeye yarayan
    sayısal tanımlayıcıdır.

??? question "Socket nedir?"
    Uygulamaların ağ iletişimi için
    kullandığı iletişim uç noktasıdır.

??? question "TCP LISTEN durumu ne anlama gelir?"
    Bir uygulamanın yeni TCP bağlantıları
    beklediğini gösterir.

??? question "ESTABLISHED ne demektir?"
    TCP bağlantısının kurulmuş olduğunu
    gösterir.

??? question "Linux'ta dinleyen TCP portlarını nasıl görürsün?"
    ss -lnt veya process bilgileri için
    sudo ss -lntp komutunu kullanırım.

??? question "Connection refused hatası neden oluşabilir?"
    Hedef portta dinleyen servis bulunmaması
    veya bağlantının aktif olarak
    reddedilmesi nedeniyle oluşabilir.

??? question "Connection timeout neden oluşabilir?"
    Firewall, routing, paket kaybı veya
    hedefe erişim problemleri nedeniyle
    oluşabilir.

??? question "Ping başarılı ama web sitesi açılmıyor. Neden?"
    Ping ICMP kullanır. Web servisi farklı
    bir protokol ve port üzerinden çalışır.

    Uygulama, port, firewall ve routing
    ayarlarını kontrol ederim.

??? question "Bir veritabanının TCP portunu nasıl test edersin?"
    nc -vz komutuyla hedef IP ve port
    üzerinden TCP bağlantısını test ederim.

??? question "Docker'da varsayılan port protokolü nedir?"
    TCP. UDP kullanmak için port eşlemesinde
    /udp belirtilebilir.

??? question "TCP retransmission nedir?"
    TCP'nin kaybolduğu düşünülen verileri
    yeniden göndermesidir.

---

## Quick Reference — Hap Bilgiler

| Kavram | Hatırlanması gereken |
|---|---|
| TCP | Güvenilir, bağlantı odaklı |
| UDP | Bağlantısız |
| Transport Layer | OSI Layer 4 |
| SYN | Bağlantı başlatma |
| SYN-ACK | Bağlantı isteğine cevap |
| ACK | Alındı onayı |
| FIN | Veri gönderimini sonlandırma |
| RST | Bağlantıyı resetleme |
| Retransmission | Yeniden veri gönderimi |
| Port | Servis tanımlayıcısı |
| Socket | İletişim uç noktası |
| LISTEN | Bağlantı bekleniyor |
| ESTABLISHED | Bağlantı kuruldu |
| Connection Refused | Bağlantı reddedildi |
| Timeout | Beklenen sürede yanıt alınamadı |
| ss -lntp | Dinleyen TCP portları |
| ss -lnup | UDP socket'leri |
| nc -vz | TCP port testi |
| curl -v | HTTP/HTTPS bağlantı testi |
| tcpdump | Ağ trafiği analizi |

!!! success "DevOps için mutlaka öğren"
    TCP ve UDP arasındaki fark.

    Three-Way Handshake.

    Port ve socket mantığı.

    Connection refused ve timeout farkı.

    Linux üzerinde port kontrolü.

    Docker port publishing.

    Ping başarısının uygulama erişimini
    garanti etmediği.

---

**Kaynak:** Cisco Networking Essentials,
Module 5 — Network Communication Models.

TCP/UDP ayrıntıları, socket, Linux komutları,
Docker, Kubernetes, Python uygulamaları ve
troubleshooting senaryoları DevOps odaklı
ek çalışma notlarıdır.
