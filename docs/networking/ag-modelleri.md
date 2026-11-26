# OSI & TCP/IP — Ağ İletişim Modelleri

## 1. Network Protocol Nedir?

Ağ üzerindeki cihazların birbirleriyle nasıl iletişim
kuracağını belirleyen kurallar bütünüdür.

### Gerçek hayat örneği

İki insanın anlaşabilmesi için ortak bir dil
konuşması gerekir.

Bilgisayarların da anlaşabilmesi için ortak
iletişim kurallarına ihtiyacı vardır.

Bu kurallara protokol denir.

| Protokol | Görevi |
|---|---|
| HTTP | Web iletişimi |
| TCP | Güvenilir veri aktarımı |
| UDP | Bağlantısız veri aktarımı |
| IP | Adresleme ve yönlendirme |
| DNS | Alan adı çözümleme |
| SSH | Güvenli uzak sunucu erişimi |
| DHCP | Otomatik ağ yapılandırması |

Bir ağ iletişiminde birden fazla protokol
birlikte çalışabilir.

---

## 2. OSI Modeli Nedir?

OSI (Open Systems Interconnection), ağ iletişimini
7 farklı katmana ayıran bir referans modelidir.

Her katmanın kendine ait bir görevi vardır.

### Neden katmanlara ayırıyoruz?

- Ağ iletişiminin nasıl gerçekleştiğini anlamak.
- Teknolojileri standartlaştırmak.
- Farklı sistemlerin birlikte çalışmasını sağlamak.
- Ağ sorunlarını daha kolay tespit etmek.

### DevOps için önemi

Bir web uygulamasına erişilemiyorsa sorun:

- Fiziksel bağlantıda,
- IP adreslemesinde,
- TCP bağlantısında,
- Firewall kurallarında,
- DNS çözümlemesinde,
- Uygulamanın kendisinde

olabilir.

OSI modeli sorunu sistematik olarak
araştırmamızı sağlar.

---

## 3. OSI Modelinin 7 Katmanı

| Katman | İngilizce | Türkçe | Temel görevi |
|---|---|---|---|
| 7 | Application | Uygulama | Uygulamalar arası iletişim |
| 6 | Presentation | Sunum | Veri formatı ve gösterimi |
| 5 | Session | Oturum | İletişim oturumlarının yönetimi |
| 4 | Transport | Taşıma | Uçtan uca veri aktarımı |
| 3 | Network | Ağ | IP adresleme ve yönlendirme |
| 2 | Data Link | Veri Bağlantı | Yerel ağda frame iletimi |
| 1 | Physical | Fiziksel | Bitlerin fiziksel iletimi |

---

## 4. Layer 1 — Physical Layer

Verinin elektriksel, optik veya radyo sinyalleri
aracılığıyla iletilmesini sağlar.

### Örnekler

- Ethernet kablosu
- Fiber optik kablo
- Radyo sinyalleri

Bu katmandaki veri birimi bit'tir.

### Gerçek hayat örneği

Bir telefon görüşmesinde sesimizin karşı tarafa
ulaşabilmesi için bir iletişim ortamına
ihtiyaç duymamız gibi düşünülebilir.

### DevOps örneği

Fiziksel bir sunucunun Ethernet kablosu çıkarılırsa
sunucu çalışmaya devam edebilir ancak ilgili ağ
bağlantısı kesilir.

```bash
ip link show
```

Ağ arayüzlerinin durumunu kontrol eder.

!!! tip "Akılda kalsın"

    Layer 1 = Fiziksel bağlantı ve sinyaller.

---

## 5. Layer 2 — Data Link Layer

Yerel ağ bağlantısı üzerinden frame'lerin
iletilmesini sağlar.

### Önemli kavramlar

- MAC Address
- Ethernet Frame
- Switch
- VLAN
- Bridge

Switch, MAC adreslerini kullanarak
frame'leri ilgili porta yönlendirir.

### Gerçek hayat örneği

Bir apartmanda mektubun doğru daireye
teslim edilmesi gibi düşünülebilir.

### DevOps örneği

Aynı Docker bridge ağına bağlı iki container'ın
iletişiminde sanal ağ arayüzleri ve Linux bridge
gibi Layer 2 bileşenleri kullanılabilir.

```bash
ip link show
```

Ağ arayüzlerinin MAC adresleri de bu komutla
incelenebilir.

!!! tip "Akılda kalsın"

    Layer 2 = MAC + Switch + Frame.

---

## 6. Layer 3 — Network Layer

IP adresleme ve farklı ağlar arasında
paketlerin yönlendirilmesini sağlar.

### Önemli kavramlar

- IPv4
- IPv6
- Router
- Routing Table
- ICMP

Bu katmandaki veri birimi packet (paket)
olarak adlandırılır.

### Gerçek hayat örneği

İstanbul'dan Ankara'ya bir kargo gönderdiğimizi
düşünelim.

Kargonun hangi şehre ve adrese gideceği,
yönlendirme işlemini belirler.

Ağ katmanında da hedef IP adresi kullanılarak
paketlerin hangi ağa gönderileceği belirlenir.

### DevOps örneği

Backend sunucusu ve veritabanı farklı subnet'lerde
bulunuyorsa aralarında routing yapılması gerekir.

Uygun rota bulunmadığında paketler hedefe
ulaşamayabilir.

```bash
ip addr
```

IP adreslerini gösterir.

```bash
ip route
```

Yönlendirme tablosunu gösterir.

```bash
ping -c 4 1.1.1.1
```

ICMP kullanarak IP erişilebilirliğini test eder.

!!! tip "Akılda kalsın"

    Layer 3 = IP + Router + Packet.

---

## 7. Layer 4 — Transport Layer

Uygulamalar arasındaki uçtan uca veri
aktarımıyla ilgilenir.

DevOps için en önemli katmanlardan biridir.

### Önemli kavramlar

- TCP
- UDP
- Port Number
- Socket
- TCP Connection

### TCP (Transmission Control Protocol)

Bağlantı odaklı, güvenilir ve sıralı
veri aktarımı sağlar.

Kayıp verilerin yeniden gönderilmesini
sağlayan mekanizmaları vardır.

### UDP (User Datagram Protocol)

Bağlantı kurmadan veri gönderir.

Verinin teslim edilmesini veya doğru sırayla
ulaşmasını garanti etmez.

### Gerçek hayat örneği

TCP, teslimatı takip edilen bir kargo
gönderisine benzetilebilir.

UDP ise karşı tarafın alıp almadığını
kontrol etmeden mesaj göndermeye benzer.

### Port nedir?

Bir cihaz üzerindeki ağ iletişiminin
hangi uygulama veya servise ait olduğunu
belirlemeye yardımcı olan numaradır.

| Servis | Yaygın port |
|---|---|
| SSH | 22/TCP |
| HTTP | 80/TCP |
| HTTPS | 443/TCP |
| HTTP/3 | 443/UDP |
| DNS | 53/TCP ve UDP |
| PostgreSQL | 5432/TCP |
| MySQL | 3306/TCP |

### DevOps örneği

Bir Linux sunucusuna ping atabiliyoruz ancak
SSH ile bağlanamıyoruz.

Sunucu ağ üzerinden erişilebilir olabilir fakat:

- SSH servisi çalışmıyor olabilir.
- SSH portu dinlenmiyor olabilir.
- Firewall bağlantıyı engelliyor olabilir.

```bash
ss -lnt
```

Dinleme durumundaki TCP portlarını gösterir.

```bash
nc -vz 192.168.1.10 22
```

Belirtilen IP adresinin 22 numaralı TCP portuna
bağlantı kurulup kurulamadığını test eder.

IP adresi örnek olarak verilmiştir.

!!! tip "Akılda kalsın"

    Layer 4 = TCP + UDP + Port.

    Bir IP adresine erişebilmek, o cihazdaki
    bütün servislere erişebileceğimiz anlamına gelmez.

---

## 8. Layer 5 — Session Layer

İletişim oturumlarının kurulması, yönetilmesi
ve sonlandırılmasıyla ilgilenen katmandır.

### Gerçek hayat örneği

Bir telefon görüşmesinin başlatılması,
sürdürülmesi ve sonlandırılması gibi
düşünülebilir.

### DevOps için bilinmesi gereken

Modern TCP/IP uygulamalarında oturum yönetimi
genellikle uygulamalar ve ilgili protokoller
tarafından gerçekleştirilir.

OSI modelindeki Session Layer her zaman
ayrı bir yazılım katmanı olarak bulunmaz.

!!! tip "Akılda kalsın"

    Layer 5 = İletişim oturumlarının yönetimi.

---

## 9. Layer 6 — Presentation Layer

Verinin karşı taraf tarafından anlaşılabilecek
biçimde temsil edilmesiyle ilgilenir.

### Temel işlevler

- Veri formatlama
- Kodlama
- Sıkıştırma
- Şifreleme ve şifre çözme

### Gerçek hayat örneği

Türkçe konuşan bir kişiyle İngilizce konuşan
bir kişi arasındaki çevirmen gibi düşünülebilir.

### DevOps örneği

Uygulamalar arasında JSON formatında veri
alışverişi yapılması veya iletişimde
şifreleme kullanılması bu katmanın
işlevleriyle ilişkilendirilebilir.

TLS, OSI modelinin sunum katmanı işlevleriyle
sıklıkla ilişkilendirilir. Ancak gerçek TCP/IP
yığınında kesin olarak tek bir OSI katmanına
yerleştirilmesi doğru değildir.

!!! tip "Akılda kalsın"

    Layer 6 = Verinin temsil edilme biçimi.

---

## 10. Layer 7 — Application Layer

Uygulamaların ağ üzerinden iletişim kurmak
için kullandığı protokolleri kapsar.

### Önemli protokoller

- HTTP
- HTTPS
- DNS
- SSH
- DHCP
- SMTP

### Gerçek hayat örneği

Bir restoranda müşterinin menüden yemek
seçip sipariş vermesi gibi düşünülebilir.

İletişimin amacı bu seviyede belirlenir.

### DevOps örneği

Bir kullanıcı MoviePick uygulamasında
film listesini görüntülemek istediğinde
tarayıcı HTTP isteği gönderir.

Örnek istek:

```http
GET /filmler/ HTTP/1.1
Host: example.com
```

Sunucu isteği işler ve HTTP cevabı döndürür.

### Önemli HTTP durum kodları

| Kod | Anlamı |
|---|---|
| 200 | İstek başarılı |
| 301 | Kalıcı yönlendirme |
| 400 | Hatalı istek |
| 401 | Kimlik doğrulama gerekli |
| 403 | Erişim reddedildi |
| 404 | Kaynak bulunamadı |
| 500 | Sunucu tarafında hata |
| 502 | Upstream sunucudan geçersiz cevap |
| 503 | Servis kullanılamıyor |
| 504 | Upstream cevap zaman aşımı |

```bash
curl -I https://example.com
```

HTTP HEAD isteği göndererek cevap başlıklarını
görüntüler.

```bash
curl -v https://example.com
```

Bağlantı, TLS ve HTTP iletişimi hakkında
ayrıntılı bilgi gösterir.

!!! tip "Akılda kalsın"

    Layer 7 = HTTP, DNS, SSH ve uygulama iletişimi.

    HTTP 500 hatası almak, uygulama seviyesinde
    bir HTTP cevabı alabildiğimizi gösterir.

---

## 11. TCP/IP Modeli Nedir?

İnternet iletişiminde kullanılan TCP/IP protokol
ailesinin işlevlerini açıklayan katmanlı modeldir.

Dört katmandan oluşur.

| Katman | Görevi | Örnekler |
|---|---|---|
| Application | Uygulama iletişimi | HTTP, DNS, SSH |
| Transport | Uçtan uca aktarım | TCP, UDP |
| Internet | Adresleme ve yönlendirme | IP, ICMP |
| Network Access | Yerel ağ ve fiziksel iletim | Ethernet, Wi-Fi |

OSI modeli bir referans modelidir.

TCP/IP modeli ise TCP/IP protokol ailesinin
iletişim işlevlerini açıklar.

---

## 12. OSI ve TCP/IP Karşılaştırması

| OSI Modeli | TCP/IP Modeli |
|---|---|
| Application (7) | Application |
| Presentation (6) | Application |
| Session (5) | Application |
| Transport (4) | Transport |
| Network (3) | Internet |
| Data Link (2) | Network Access |
| Physical (1) | Network Access |

!!! tip "Akılda kalsın"

    OSI = 7 katmanlı referans modeli.

    TCP/IP = 4 katmanlı protokol modeli.

    Her iki model de ağ iletişimini anlamamıza
    yardımcı olur.

---

## 13. Encapsulation (Kapsülleme)

Verinin ağ üzerinden gönderilmeye hazırlanırken
ilgili protokol bilgileriyle kapsüllenmesi işlemidir.

Veri üst katmandan alt katmana doğru ilerlerken
ilgili protokol bilgileri eklenir.

Bu bilgiler genellikle Header (başlık) olarak
eklenir. Ethernet gibi bazı protokollerde
Trailer (son ek) de bulunur.

### Gerçek hayat örneği

Bir arkadaşımıza mektup gönderdiğimizi düşünelim.

- Mektup: Göndermek istediğimiz veri.
- Zarf: Veriyi kapsülleyen yapı.
- Gönderici adresi: Kaynak adres.
- Alıcı adresi: Hedef adres.

Mektubun doğru kişiye ulaşabilmesi için
adres bilgilerinin eklenmesi gerekir.

Ağ iletişiminde de veri, iletim için gerekli
bilgilerle katman katman hazırlanır.

### Encapsulation nasıl gerçekleşir?

Bir kullanıcının HTTP üzerinden web sunucusuna
istek gönderdiğini düşünelim.

#### Application Layer

Tarayıcı HTTP isteğini oluşturur.

```http
GET / HTTP/1.1
Host: example.com
```

Bu aşamada uygulama verisi bulunur.

#### Transport Layer

TCP, veriye TCP Header bilgilerini ekler.

Örneğin:

- Source Port: 51000
- Destination Port: 80

Bu aşamada veri TCP Segment olarak adlandırılır.

#### Network Layer

IP Header eklenir.

Örneğin:

- Source IP: 192.168.1.10
- Destination IP: 203.0.113.20

Bu aşamada veri Packet olarak adlandırılır.

IP adresleri örnek amaçlı verilmiştir.

#### Data Link Layer

Ethernet Header ve Trailer eklenir.

Ethernet Header içerisinde kaynak ve
hedef MAC adresleri bulunur.

Bu aşamada veri Frame olarak adlandırılır.

#### Physical Layer

Frame, fiziksel ağ ortamında iletilecek
sinyallerle temsil edilir.

Elektriksel, optik veya kablosuz sinyaller
kullanılabilir.

### Encapsulation şeması

```text
Application Data
       |
       v
[TCP Header | Data]
       |
       v
[IP Header | TCP Header | Data]
       |
       v
[Ethernet Header | IP Header | TCP Header | Data | FCS]
       |
       v
      Bits
```

---

## 14. De-encapsulation (Kapsülden Çıkarma)

Hedef cihazın aldığı veriyi alt katmanlardan
üst katmanlara doğru işlemesidir.

Her katman kendisine ait protokol bilgilerini
inceler ve ilgili içeriği üst katmana iletir.

Encapsulation işleminin tersidir.

### Nasıl gerçekleşir?

1. Fiziksel ortamdan sinyaller alınır.
2. Ethernet frame işlenir.
3. IP paketi işlenir.
4. TCP segmenti işlenir.
5. Uygulama verisi ilgili uygulamaya teslim edilir.

### Encapsulation ve De-encapsulation karşılaştırması

```text
Gönderici:

Data -> Segment -> Packet -> Frame -> Bits

Alıcı:

Bits -> Frame -> Packet -> Segment -> Data
```

!!! tip "Akılda kalsın"

    Encapsulation = Verinin gönderime hazırlanması.

    De-encapsulation = Alınan verinin katmanlar
    boyunca işlenerek uygulamaya teslim edilmesi.

---

## 15. Header, Payload ve Trailer

### Header

Verinin iletilmesi ve işlenmesi için gerekli
protokol bilgilerinin bulunduğu bölümdür.

Örneğin:

- Kaynak IP adresi.
- Hedef IP adresi.
- Kaynak port numarası.
- Hedef port numarası.
- Kaynak ve hedef MAC adresleri.

Bu bilgiler ilgili protokolün başlığında bulunur.

### Payload

Bir protokolün taşıdığı içeriktir.

Örneğin TCP segmentinin payload bölümü
uygulamadan gelen veriyi taşıyabilir.

Bir IP paketinin payload bölümü ise
TCP segmentini taşıyabilir.

### Trailer

Bazı protokollerde verinin sonuna eklenen bilgidir.

Örneğin Ethernet frame'in sonundaki FCS
(Frame Check Sequence), iletim sırasında oluşan
hataların tespit edilmesine yardımcı olur.

### Karşılaştırma

| Kavram | Görevi |
|---|---|
| Header | Protokol başlık bilgilerini taşır |
| Payload | İlgili protokolün taşıdığı içeriktir |
| Trailer | Sona eklenen protokol bilgileridir |

```text
+----------+----------+----------+
|  Header  | Payload  | Trailer  |
+----------+----------+----------+
```

Bu şema trailer içeren bir protokol
veri biriminin basitleştirilmiş gösterimidir.

!!! tip "Gerçek hayat örneği"

    Bir kargo paketinde:

    Header = Adres ve gönderi bilgileri.

    Payload = Kutunun içerisindeki ürün.

    Trailer = İletim kontrolüne yardımcı olan
    ek bilgiler gibi düşünülebilir.

---

## 16. PDU (Protocol Data Unit)

Verinin ağ modelinin ilgili katmanındaki
protokol veri birimidir.

| OSI Katmanı | PDU |
|---|---|
| Application | Data |
| Presentation | Data |
| Session | Data |
| Transport (TCP) | Segment |
| Transport (UDP) | Datagram |
| Network | Packet |
| Data Link | Frame |
| Physical | Bits |

### Segment, Packet ve Frame arasındaki fark

- Segment: TCP taşıma katmanındaki veri birimi.
- Datagram: UDP taşıma katmanındaki veri birimi.
- Packet: Ağ katmanındaki veri birimi.
- Frame: Veri bağlantı katmanındaki veri birimi.

!!! tip "Ezberlenmesi gereken sıra"

    Data → Segment → Packet → Frame → Bits

    Bu sıralama TCP ve Ethernet kullanılan
    bir iletişim örneğidir.

---

## 17. Router Üzerinden Geçerken Ne Olur?

Bir IP paketi router üzerinden başka bir
ağa gönderildiğinde Ethernet frame'in
MAC adresleri değişebilir.

Router gelen Layer 2 frame'i işler,
IP paketinin hedef adresini inceler ve
paketi uygun çıkış arayüzüne yönlendirir.

Yeni bağlantı Ethernet kullanıyorsa paket
yeni bir Ethernet frame içerisinde gönderilir.

Normal yönlendirme sırasında:

- Kaynak ve hedef IP adresleri korunur.
- Ethernet kaynak ve hedef MAC adresleri
  ilgili bağlantıya göre değişir.
- IPv4 TTL değeri azaltılır.

### TTL (Time To Live) Nedir?

Bir IPv4 paketinin ağ içerisinde sonsuza
kadar dolaşmasını önleyen IP Header alanıdır.

Router paketi yönlendirirken TTL değerini
en az bir azaltır.

TTL değeri sıfıra ulaştığında paket düşürülür.

IPv6 protokolünde benzer görevi Hop Limit
alanı gerçekleştirir.

### DevOps örneği

Bir paketin hedef sunucuya ulaşırken hangi
router'lardan geçtiğini incelemek için Linux
üzerinde traceroute kullanılabilir.

```bash
traceroute example.com
```

Traceroute, TTL değerlerinden ve ilgili
ağ cevaplarından yararlanarak güzergah
hakkında bilgi edinmeye çalışır.

Bazı router'lar cevap vermeyebilir.
Bu durum tek başına bağlantının
başarısız olduğunu göstermez.

!!! warning "NAT ve PAT istisnası"

    Normal routing sırasında kaynak ve hedef
    IP adresleri korunur.

    NAT kullanıldığında kaynak veya hedef
    IP adresleri değiştirilebilir.

    PAT kullanıldığında port numaraları da
    değiştirilebilir.

---

## 18. Gerçek DevOps Senaryosu — MoviePick

MoviePick Django uygulamasının bir Linux
sunucusunda yayınlandığını düşünelim.

Kullanıcı tarayıcıdan uygulamaya erişmek istiyor.

Bu örnekte HTTPS, TCP ve HTTP/1.1
kullanıldığını varsayıyoruz.

### İletişim nasıl gerçekleşir?

1. DNS, alan adını IP adresine çözümler.
2. Tarayıcı hedef sunucunun 443 numaralı
   portuna TCP bağlantısı kurar.
3. TLS bağlantısı oluşturulur.
4. HTTP isteği şifreli bağlantı üzerinden gönderilir.
5. IP paketleri ağlar arasında yönlendirilir.
6. Yerel bağlantılarda frame'ler iletilir.
7. Veriler fiziksel ortam üzerinden taşınır.
8. Sunucu isteği işler ve cevap döndürür.

DNS, TCP, TLS ve HTTP iletişiminin her aşamasında
veriler ilgili alt katmanlar üzerinden taşınır.

### Protokollerin görevleri

| Protokol | Görevi |
|---|---|
| DNS | Alan adını IP adresine çözümleme |
| HTTP | Uygulama isteği ve cevabı |
| TLS | İletişimin şifrelenmesi |
| TCP | Güvenilir veri aktarımı |
| IP | Adresleme ve yönlendirme |
| Ethernet | Yerel bağlantıda frame iletimi |

!!! tip "Önemli ayrım"

    IP adresi hangi ağ uç noktasına ulaşacağımızı,
    port numarası ise o uç noktadaki hangi
    servisle iletişim kuracağımızı belirlemeye
    yardımcı olur.

---

## 19. Troubleshooting — Ağ Sorunlarını Çözme

### Senaryo

Bir kullanıcı web uygulamasına erişemediğini
bildiriyor.

Bir DevOps mühendisi olarak sorunu katmanlara
ayırarak inceleyebiliriz.

### Layer 1 ve Layer 2 kontrolü

```bash
ip link show
```

Ağ arayüzü aktif mi?

```bash
ip neigh
```

Yerel ağdaki komşu adresleri çözümlenebiliyor mu?

### Layer 3 kontrolü

```bash
ip addr
ip route
ping -c 4 1.1.1.1
```

- IP adresi doğru mu?
- Uygun bir rota var mı?
- Test edilen IP adresine erişilebiliyor mu?

### DNS kontrolü

```bash
dig example.com
```

Alan adı doğru şekilde çözümleniyor mu?

### Layer 4 kontrolü

```bash
nc -vz example.com 443
```

HTTPS için kullanılan TCP portuna
bağlantı kurulabiliyor mu?

Sunucunun kendi terminalinde:

```bash
ss -lnt
```

İlgili servis portu dinliyor mu?

### TLS ve Layer 7 kontrolü

```bash
curl -v https://example.com
```

- TLS bağlantısı kurulabiliyor mu?
- HTTP cevabı geliyor mu?
- Sunucu hangi durum kodunu döndürüyor?

### Yaygın hata mesajları

| Hata | Olası neden |
|---|---|
| Network is unreachable | Ağ veya routing sorunu |
| Connection refused | Servis dinlemiyor veya bağlantı reddediliyor |
| Connection timed out | Firewall, routing veya bağlantı sorunu |
| Could not resolve host | DNS çözümleme sorunu |
| SSL certificate problem | TLS sertifikası doğrulama sorunu |
| HTTP 500 | Uygulama veya sunucu tarafında hata |
| HTTP 502 | Proxy ve upstream iletişiminde sorun |
| HTTP 503 | Servis kullanılamıyor |
| HTTP 504 | Upstream cevap zaman aşımı |

### Katmanlara göre olası problemler

| Katman | Olası problem |
|---|---|
| Application | HTTP 500 hatası |
| Transport | TCP bağlantısı başarısız |
| Network | Yanlış IP adresi veya routing problemi |
| Data Link | ARP veya yerel ağ bağlantı problemi |
| Physical | Fiziksel bağlantı problemi |

!!! warning "Önemli"

    Hata mesajları bize sorunun kaynağı hakkında
    ipucu verir ancak tek başına kesin teşhis değildir.

    Ping başarısızlığı, hedefin kesinlikle
    erişilemez olduğunu kanıtlamaz.

    ICMP trafiği firewall tarafından
    engellenmiş olabilir.

    Loglar, servis durumu ve ağ yapılandırması
    birlikte incelenmelidir.

---

## 20. Wireshark ve tcpdump

Wireshark ve tcpdump, ağ trafiğini
yakalamak ve incelemek için kullanılan araçlardır.

### Wireshark

Grafiksel arayüze sahip ağ protokolü
analiz aracıdır.

Ağ paketlerini ayrıntılı şekilde
incelemeye yardımcı olur.

### tcpdump

Komut satırı üzerinden ağ trafiğini
yakalamak ve incelemek için kullanılan araçtır.

Özellikle grafiksel arayüzü bulunmayan
Linux sunucularında faydalıdır.

### Hangi bilgiler incelenebilir?

- Kaynak ve hedef IP adresleri.
- TCP ve UDP port numaraları.
- TCP bağlantı bayrakları.
- DNS sorguları.
- Ethernet frame bilgileri.

Görülebilen bilgiler kullanılan ağ arayüzüne
ve yakalama yöntemine göre değişebilir.

### Temel tcpdump kullanımı

```bash
sudo tcpdump -i any -nn -c 10
```

Komutun açıklaması:

| Parametre | Görevi |
|---|---|
| sudo | Yönetici yetkisiyle çalıştırır |
| -i any | Desteklenen tüm ağ arayüzlerini dinler |
| -nn | Adres ve port isim çözümlemesini kapatır |
| -c 10 | 10 paket yakaladıktan sonra durur |

### HTTPS trafiğini incelemek

```bash
sudo tcpdump -i any -nn -c 10 'tcp port 443'
```

TCP 443 portuyla ilişkili trafiği gösterir.

### DNS trafiğini incelemek

```bash
sudo tcpdump -i any -nn -c 10 'port 53'
```

53 numaralı portu kullanan geleneksel
DNS trafiğini incelemeye yardımcı olur.

### Belirli bir IP adresinin trafiğini incelemek

```bash
sudo tcpdump -i any -nn -c 10 'host 192.168.1.10'
```

Belirtilen IP adresiyle ilişkili ağ
paketlerini gösterir.

### Gerçek DevOps senaryosu

Bir backend uygulaması veritabanına bağlanamıyor.

Veritabanının PostgreSQL olduğunu ve
5432 numaralı TCP portunu kullandığını
varsayalım.

```bash
sudo tcpdump -i any -nn 'tcp port 5432'
```

Bu komutla veritabanı portuyla ilişkili
ağ trafiği incelenebilir.

İstek gönderiliyor mu?

Karşı taraftan cevap geliyor mu?

TCP bağlantısı kurulabiliyor mu?

Bu soruların cevaplarını araştırarak
problemin kaynağına yaklaşabiliriz.

Komutu durdurmak için Ctrl + C kullanılır.

!!! note "Önemli"

    HTTPS kullanıldığında uygulama verisi
    şifrelenir.

    Paket yakalama araçları IP adresleri ve
    port numaraları gibi bilgileri görebilir,
    ancak normal koşullarda şifreli HTTP
    içeriğini doğrudan okuyamaz.

    tcpdump aracının sistemde kurulu olması
    ve trafik yakalama yetkisinin bulunması gerekir.

    Yalnızca yetkili olduğumuz sistemlerde
    ağ trafiğini incelemeliyiz.

---

## 21. Layer 4 ve Layer 7 Load Balancer

DevOps alanında L4 ve L7 ifadeleriyle
sıklıkla karşılaşılır.

### Layer 4 Load Balancer

Trafiği IP adresi, port ve taşıma katmanı
bağlantı bilgilerine göre dağıtır.

### Layer 7 Load Balancer

HTTP gibi uygulama protokollerini anlayarak
istekleri içeriklerine göre yönlendirebilir.

### Karşılaştırma

| Özellik | Layer 4 | Layer 7 |
|---|---|---|
| Katman | Transport | Application |
| Yönlendirme | IP ve port bilgileri | HTTP içeriği |
| URL path kontrolü | Hayır | Evet |
| HTTP Header kontrolü | Hayır | Evet |

### Gerçek DevOps örneği

Bir web sitesinde:

- /api/ istekleri backend servisine,
- /images/ istekleri görsel servisine,
- /admin/ istekleri yönetim servisine

yönlendirilebilir.

Bu, Layer 7 seviyesinde yapılan
yönlendirmeye bir örnektir.

```text
                Kullanıcı
                    |
                    v
           Layer 7 Load Balancer
              /      |      \
             /       |       \
          /api/   /images/   /admin/
            |        |          |
         Backend   Görsel     Yönetim
         Servisi   Servisi    Servisi
```

Proxy & Load Balancer bölümünde bu konu
daha ayrıntılı olarak incelenmektedir.

---

## 22. Sözlü Mülakat Soruları

??? question "Network Protocol nedir?"

    Ağ üzerindeki cihazların birbirleriyle nasıl
    iletişim kuracağını belirleyen kurallar bütünüdür.

??? question "OSI modeli nedir ve neden kullanılır?"

    Ağ iletişimini yedi katmana ayıran referans
    modelidir. Ağ iletişimini anlamak,
    standartlaştırmak ve sorunları analiz etmek
    için kullanılır.

??? question "OSI ve TCP/IP arasındaki fark nedir?"

    OSI yedi katmanlı bir referans modelidir.

    TCP/IP ise internet iletişiminde kullanılan
    protokol ailesini açıklayan dört katmanlı modeldir.

??? question "Router ve switch hangi katmanlarda çalışır?"

    Router Layer 3, klasik switch Layer 2
    seviyesinde çalışır.

??? question "TCP ve UDP hangi katmanda çalışır?"

    Layer 4, Transport Layer.

??? question "TCP ve UDP arasındaki fark nedir?"

    TCP bağlantı odaklı, güvenilir ve sıralı
    veri aktarımı sağlar.

    UDP bağlantısızdır ve verinin teslimini
    veya sıralı ulaşmasını garanti etmez.

??? question "IP adresi ile port numarası arasındaki fark nedir?"

    IP adresi ağdaki uç noktayı, port numarası
    ise ilgili taşıma protokolündeki servis veya
    iletişim uç noktasını belirlemeye yardımcı olur.

??? question "HTTP ve DNS hangi katmanda çalışır?"

    Layer 7, Application Layer.

??? question "Encapsulation nedir?"

    Verinin gönderilmeden önce gerekli protokol
    başlıkları ve gerektiğinde son eklerle
    kapsüllenmesi işlemidir.

??? question "De-encapsulation nedir?"

    Alınan verinin ilgili protokol bilgileri
    işlenerek üst katmanlara teslim edilmesidir.

??? question "Header ve Payload arasındaki fark nedir?"

    Header, ilgili protokolün kontrol ve
    adresleme gibi bilgilerini içerir.

    Payload ise protokolün taşıdığı içeriktir.

??? question "PDU nedir?"

    Protocol Data Unit, ilgili katmandaki
    protokol veri birimidir.

??? question "Segment, Packet ve Frame arasındaki fark nedir?"

    TCP segmenti taşıma katmanına,
    IP paketi ağ katmanına,
    frame ise veri bağlantı katmanına aittir.

??? question "IP adresleri hangi katmanda bulunur?"

    Network Layer, yani Layer 3.

??? question "TCP port numaraları hangi katmanda bulunur?"

    Transport Layer, yani Layer 4.

??? question "MAC adresleri hangi katmanda bulunur?"

    Data Link Layer, yani Layer 2.

??? question "Router üzerinden geçerken MAC adresleri değişir mi?"

    Farklı Ethernet bağlantıları arasında
    yönlendirme yapılırken yeni frame oluşturulur
    ve ilgili MAC adresleri değişir.

??? question "Router üzerinden geçerken IP adresleri değişir mi?"

    Normal routing sırasında kaynak ve hedef
    IP adresleri korunur.

    NAT kullanıldığında değiştirilebilir.

??? question "TTL nedir?"

    IPv4 paketinin ağ içerisinde sonsuza kadar
    dolaşmasını önleyen IP Header alanıdır.

    Router paketi yönlendirirken TTL değerini azaltır.

??? question "Ping başarılı ama SSH başarısız. Neden?"

    IP erişimi mevcut olabilir ancak SSH servisi
    durmuş, port kapalı veya firewall tarafından
    engellenmiş olabilir.

??? question "HTTP 500 hatası hangi seviyede incelenir?"

    Uygulama seviyesinde incelenir.

    Uygulama ve sunucu logları kontrol edilmelidir.

??? question "L4 ve L7 Load Balancer arasındaki fark nedir?"

    L4, IP ve port gibi bağlantı bilgilerine göre;

    L7 ise HTTP isteğinin içeriğine göre
    trafik yönlendirebilir.

??? question "tcpdump ne işe yarar?"

    Ağ trafiğini yakalamak ve incelemek için
    kullanılan komut satırı aracıdır.

??? question "Wireshark ve tcpdump arasındaki fark nedir?"

    Wireshark grafiksel arayüz üzerinden
    ağ paketlerini analiz etmeye yardımcı olur.

    tcpdump ise komut satırı üzerinden
    ağ trafiğini yakalamak ve incelemek için kullanılır.

??? question "Bir web uygulamasına erişilemiyorsa hangi komutları kullanırsın?"

    Ağ arayüzleri için ip link,

    IP ve routing için ip addr ve ip route,

    Komşu tablosu için ip neigh,

    Erişilebilirlik için ping,

    DNS için dig,

    TCP portu için nc ve ss,

    HTTP ve TLS için curl,

    Ağ paketlerini incelemek için tcpdump
    kullanabilirim.

---

## Quick Reference — Hap Bilgiler

### OSI katmanları

| Katman | Hatırlanması gereken |
|---|---|
| L7 Application | HTTP, DNS, SSH |
| L6 Presentation | Veri formatı |
| L5 Session | Oturum yönetimi |
| L4 Transport | TCP, UDP, Port |
| L3 Network | IP, Router, Packet |
| L2 Data Link | MAC, Switch, Frame |
| L1 Physical | Sinyal, Kablo, Bit |

### Temel kavramlar

| Kavram | Hatırlanması gereken |
|---|---|
| Encapsulation | Verinin kapsüllenmesi |
| De-encapsulation | Kapsülden çıkarma |
| Header | Protokol başlık bilgileri |
| Payload | Taşınan içerik |
| Trailer | Sona eklenen protokol bilgileri |
| PDU | Protokol veri birimi |
| Segment | TCP veri birimi |
| Datagram | UDP veri birimi |
| Packet | Network Layer |
| Frame | Data Link Layer |
| Bits | Physical Layer |
| TTL | IPv4 paketinin dolaşımını sınırlar |
| FCS | Ethernet hata tespiti |

### Önemli Linux komutları

| Komut | Görevi |
|---|---|
| ip link | Ağ arayüzlerinin durumu |
| ip addr | IP adreslerini görüntüleme |
| ip route | Routing tablosunu görüntüleme |
| ip neigh | Komşu tablosunu görüntüleme |
| ping | IP erişilebilirliğini test etme |
| traceroute | Ağ güzergahını inceleme |
| dig | DNS sorgulama |
| ss -lnt | Dinlenen TCP portlarını görüntüleme |
| nc -vz | TCP port bağlantısını test etme |
| curl | HTTP ve TLS iletişimini inceleme |
| tcpdump | Ağ trafiğini yakalama |

!!! success "DevOps için en önemli katmanlar"

    Layer 3: IP ve routing.

    Layer 4: TCP, UDP ve portlar.

    Layer 7: HTTP, DNS ve uygulama iletişimi.

    Layer 2 bilgisi de yerel ağ, ARP,
    Docker bridge ve sanal ağ sorunlarının
    anlaşılması açısından önemlidir.

    Diğer katmanların temel görevleri bilinmelidir.

!!! note "Uygulama ortamı"

    Bu sayfadaki terminal komutları ağırlıklı
    olarak Linux sistemleri içindir.

    Windows kullanıcıları uygun komutları
    WSL veya Linux sanal makinesi üzerinde
    deneyebilir.

    dig, nc, traceroute ve tcpdump gibi
    araçların ayrıca kurulması gerekebilir.

    WSL'nin ağ yapısı fiziksel Linux sunucusundan
    farklı olabilir.

---

## Kaynaklar

**Cisco Networking Essentials 3.0**

- Module 5 — Communication Principles
- Module 7 — The Access Layer

OSI ve TCP/IP modelleri, protokol kavramları
ve encapsulation konuları Cisco eğitim
dokümanları temel alınarak hazırlanmıştır.

DevOps senaryoları, Linux komutları,
MoviePick örneği, PDU ayrıntıları, TTL,
NAT, PAT, Wireshark, tcpdump ve sözlü
mülakat soruları tamamlayıcı çalışma notlarıdır.
