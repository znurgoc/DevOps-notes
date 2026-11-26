# DNS — Domain Name System

## 1. DNS nedir?

DNS (Domain Name System), alan adlarıyla
ilişkili IP adreslerini ve diğer ağ
bilgilerini çözümleyen dağıtık ve
hiyerarşik bir sistemdir.

İnsanlar web sitelerine alan adlarıyla,
bilgisayarlar ise IP adresleri üzerinden
erişir.

```text
example.com
     |
     | DNS Resolution
     v
192.0.2.10 (örnek IP)
```

DNS, internetin telefon rehberi gibi
düşünülebilir.

### Gerçek hayat örneği

Telefon rehberimizde arkadaşlarımızın
telefon numaralarını ezberlemeyiz.

İsimlerine tıkladığımızda telefonumuz
ilgili numarayı bulur.

DNS de alan adlarıyla ilişkili IP
adreslerini bulmamıza yardımcı olur.

### DevOps için neden önemlidir?

- Web sitelerinin yayınlanması.
- Cloud servislerine erişim.
- Docker container iletişimi.
- Kubernetes Service Discovery.
- Load balancing.
- Mikroservis iletişimi.
- Uygulama bağlantı hatalarının çözülmesi.

!!! tip "Akılda kalsın"
    DNS yalnızca internet siteleri için
    kullanılmaz.

    Şirket içi ağlarda, container'larda
    ve Kubernetes cluster'larında da
    kullanılabilir.

---

## 2. DNS nasıl çalışır?

Tarayıcıya example.com yazdığımızda
ilgili sunucunun IP adresinin
bulunması gerekir.

DNS çözümleme sürecinde şu bileşenler
bulunabilir:

- DNS Client.
- Recursive Resolver.
- Root DNS Server.
- TLD DNS Server.
- Authoritative DNS Server.

```text
Client
   |
   v
Recursive Resolver
   |
   +----> Root DNS Server
   |
   +----> TLD DNS Server (.com)
   |
   +----> Authoritative DNS Server
   |
   v
IP Address
```

Cache içerisinde geçerli bir cevap
bulunuyorsa tüm aşamaların yeniden
gerçekleştirilmesi gerekmez.

### Recursive Resolver

Client adına DNS sorgularını gerçekleştirir
ve sonuçları cache içerisinde saklayabilir.

Yaygın public DNS resolver örnekleri:

| Sağlayıcı | IPv4 adresi |
|---|---|
| Google DNS | 8.8.8.8 |
| Cloudflare DNS | 1.1.1.1 |
| Quad9 | 9.9.9.9 |

### Root DNS Server

DNS hiyerarşisinin en üst seviyesinde
bulunur.

Resolver'ı ilgili TLD sunucularına
yönlendirir.

### TLD DNS Server

Top-Level Domain sunucusudur.

Örnek TLD'ler:

- .com
- .org
- .net
- .tr

İlgili alan adının authoritative
DNS sunucularına yönlendirme sağlar.

### Authoritative DNS Server

Alan adına ait yetkili DNS kayıtlarını
sağlayan sunucudur.

Örneğin example.com alan adının
A kaydını döndürebilir.

---

## 3. DNS hangi portu kullanır?

Geleneksel DNS iletişimi:

- UDP 53
- TCP 53

Yaygın DNS sorgularında UDP kullanılır.

TCP ise bazı büyük DNS yanıtlarında,
UDP yanıtının kesilmesi durumunda
ve zone transferlerinde kullanılabilir.

### Şifreli DNS

| Protokol | Yaygın port |
|---|---|
| DNS | TCP/UDP 53 |
| DNS over TLS (DoT) | TCP 853 |
| DNS over HTTPS (DoH) | 443 |

!!! warning "Önemli"
    DNS yalnızca UDP kullanır demek
    doğru değildir.

    TCP üzerinden de çalışabilir.

---

## 4. Domain ve Subdomain

Domain, ağ kaynaklarını isimlerle
tanımlamak için kullanılır.

Örnek:

```text
example.com
```

Subdomain, bir alan adının altında
bulunan isimdir.

```text
api.example.com
blog.example.com
admin.example.com
monitoring.example.com
```

### Gerçek DevOps senaryosu

Bir şirketin farklı servisleri
bulunmaktadır.

| Domain | Servis |
|---|---|
| example.com | Frontend |
| api.example.com | Backend API |
| grafana.example.com | Monitoring |
| gitlab.example.com | GitLab |
| docs.example.com | Dokümantasyon |

Bu servisler aynı sunucuda veya farklı
sunucularda çalışabilir.

DNS kayıtları ve reverse proxy
yapılandırmalarıyla ilgili servislere
erişim sağlanabilir.

---

## 5. FQDN nedir?

FQDN (Fully Qualified Domain Name),
bir alan adının DNS hiyerarşisindeki
tam adıdır.

Örnek:

```text
api.example.com.
```

Sondaki nokta DNS root seviyesini
temsil eder.

Günlük kullanımda bu nokta çoğunlukla
yazılmaz.

### DevOps örneği

Kubernetes içerisinde bir servisin
tam DNS adı şu şekilde olabilir:

```text
postgres.default.svc.cluster.local
```

- postgres: Service adı.
- default: Namespace.
- svc: Service alanı.
- cluster.local: Cluster domain.

Cluster domain yapılandırmaya göre
farklı olabilir.

---

## 6. DNS Record Types

DNS kayıtları, alan adlarıyla ilişkili
bilgileri saklar.

DevOps için en önemli kayıt türleri:

| Record | Görevi |
|---|---|
| A | IPv4 adresi |
| AAAA | IPv6 adresi |
| CNAME | Başka bir alan adına takma ad |
| MX | E-posta sunucuları |
| TXT | Metin ve doğrulama bilgileri |
| NS | Yetkili DNS sunucuları |
| PTR | Reverse DNS |
| SOA | DNS zone yönetim bilgileri |
| SRV | Servis konumu ve port bilgileri |
| CAA | Sertifika düzenleme yetkisi |

---

## 7. A Record

Bir alan adını IPv4 adresiyle
ilişkilendirir.

```text
api.example.com -> 192.0.2.10
```

### Gerçek DevOps senaryosu

Bir Django uygulamasını cloud
sunucusuna deploy ettik.

Sunucunun örnek IP adresi:

```text
192.0.2.10
```

DNS üzerinde A kaydı oluşturuyoruz.

```text
Type: A
Name: api
Value: 192.0.2.10
TTL: 300
```

Artık DNS çözümlemesi sonucunda
api.example.com bu IP adresine
yönlendirilir.

Ancak web sunucusu, firewall ve
uygulama yapılandırmaları da doğru
olmalıdır.

!!! warning "Önemli"
    A kaydı oluşturmak tek başına
    uygulamayı internete açmaz.

    DNS yalnızca isim çözümlemesini
    sağlar.

---

## 8. AAAA Record

Alan adını IPv6 adresiyle ilişkilendirir.

```text
example.com -> 2001:db8::10
```

A kaydı IPv4, AAAA kaydı IPv6
için kullanılır.

### DevOps senaryosu

Bir sunucunun hem IPv4 hem IPv6
adresi bulunabilir.

DNS üzerinde hem A hem AAAA kaydı
tanımlanabilir.

IPv6 yapılandırması hatalıysa bazı
kullanıcılar bağlantı problemi
yaşayabilir.

---

## 9. CNAME Record

Canonical Name Record, bir alan adını
başka bir alan adına takma ad olarak
bağlar.

```text
www.example.com
       |
       | CNAME
       v
example.com
       |
       | A Record
       v
192.0.2.10
```

### Gerçek DevOps senaryosu

Bir dokümantasyon sitesini GitHub
Pages üzerinde yayınladığımızı
düşünelim.

```text
docs.example.com
       |
       | CNAME
       v
username.github.io
```

Bu sayede özel alan adımız üzerinden
GitHub Pages sitesine erişebiliriz.

GitHub Pages tarafında da custom
domain yapılandırılması gerekir.

!!! tip "Mülakat bilgisi"
    A Record -> IPv4 adresi.

    AAAA Record -> IPv6 adresi.

    CNAME Record -> Başka bir DNS adı.

!!! note "Kısıtlama"
    Standart CNAME kaydı, aynı DNS
    isminde başka normal kayıtlarla
    birlikte bulunamaz.

    Bu nedenle zone apex üzerinde
    standart CNAME kullanımı uygun
    değildir.

---

## 10. TXT Record

DNS içerisinde metin bilgisi
saklamak için kullanılır.

Yaygın kullanım alanları:

- Domain sahipliği doğrulaması.
- SPF.
- DKIM.
- DMARC.
- TLS sertifikası doğrulaması.

### Gerçek DevOps senaryosu

Let's Encrypt üzerinden DNS-01
yöntemiyle TLS sertifikası almak
istiyoruz.

Sistem bizden aşağıdaki gibi
bir TXT kaydı oluşturmamızı isteyebilir.

```text
_acme-challenge.example.com

TXT "verification-token"
```

Bu kayıt, ilgili alan adı üzerinde
kontrolümüz olduğunu doğrulamak
için kullanılabilir.

---

## 11. MX Record

Mail Exchange Record, alan adına
gelen e-postaların hangi mail
sunucularına gönderileceğini belirtir.

```text
example.com

MX 10 mail1.example.com
MX 20 mail2.example.com
```

Daha düşük preference değeri
daha yüksek önceliğe sahiptir.

DevOps başlangıç seviyesinde
MX kaydının görevini bilmek yeterlidir.

---

## 12. NS Record

Name Server Record, bir DNS zone
için yetkili isim sunucularını belirtir.

Örnek:

```text
example.com

NS ns1.example.net
NS ns2.example.net
```

### DevOps örneği

Bir alan adının DNS yönetimini başka
bir DNS sağlayıcısına taşırken
nameserver yapılandırmalarının
güncellenmesi gerekebilir.

---

## 13. PTR Record ve Reverse DNS

Normal DNS sorgusunda alan adından
IP adresine ulaşılır.

Reverse DNS sorgusunda IP adresinden
ilişkili DNS adına ulaşılmaya çalışılır.

```text
Forward DNS:

example.com -> IP Address

Reverse DNS:

IP Address -> DNS Name
```

Reverse DNS için PTR kayıtları
kullanılır.

### Linux komutu

```bash
dig -x 8.8.8.8
```

Bir IP adresinin reverse DNS kaydını
sorgular.

!!! note "Önemli"
    Her IP adresinin PTR kaydı olmak
    zorunda değildir.

    Forward ve reverse DNS kayıtları
    otomatik olarak birbirinin aynısı
    olmak zorunda değildir.

---

## 14. DNS Cache nedir?

DNS Cache, daha önce yapılan DNS
sorgularının sonuçlarının geçici
olarak saklanmasıdır.

DNS cache şu bileşenlerde bulunabilir:

- Tarayıcı.
- İşletim sistemi.
- DNS resolver.
- Uygulamalar.

### Neden kullanılır?

- DNS sorgu sayısını azaltır.
- İsim çözümlemesini hızlandırabilir.
- DNS sunucularındaki yükü azaltır.

### Gerçek DevOps senaryosu

Bir uygulamayı eski sunucudan
yeni sunucuya taşıdık.

```text
Eski IP: 192.0.2.10
Yeni IP: 192.0.2.20
```

DNS kaydını güncelledik.

Ancak bazı kullanıcılar hâlâ eski
sunucuya erişiyor.

Bunun nedeni eski DNS cevabının
cache içerisinde bulunması olabilir.

---

## 15. TTL nedir?

TTL (Time To Live), DNS kayıtlarının
cache içerisinde ne kadar süre
saklanabileceğini belirten değerdir.

Saniye cinsinden ifade edilir.

| TTL | Süre |
|---|---|
| 60 | 1 dakika |
| 300 | 5 dakika |
| 3600 | 1 saat |
| 86400 | 24 saat |

### Gerçek DevOps senaryosu

Bir uygulamanın sunucusunu yarın
değiştireceğiz.

Mevcut DNS kaydının TTL değeri
86400 saniye.

Taşıma öncesinde TTL değerini
300 saniyeye düşürebiliriz.

Ancak daha önce cache'e alınmış
kayıtlar eski TTL süreleri dolana
kadar kullanılabilir.

Bu nedenle TTL değişikliği yeterince
önceden yapılmalıdır.

!!! tip "Akılda kalsın"
    Düşük TTL, DNS değişikliklerinin
    daha hızlı fark edilmesine yardımcı
    olabilir.

    Ancak daha fazla DNS sorgusuna
    neden olabilir.

---

## 16. DNS Propagation

DNS değişikliklerinin farklı resolver
ve cache sistemlerinde zamanla
görülmeye başlamasıdır.

DNS kaydı değiştirildiğinde herkesin
aynı anda yeni IP adresini görmesi
garanti değildir.

### DevOps örneği

Yeni sunucuya deployment yaptık.

Bazı kullanıcılar yeni uygulamayı,
bazıları eski uygulamayı görüyor.

Kontrol edilmesi gerekenler:

- Authoritative DNS kayıtları.
- TTL değerleri.
- Recursive resolver cache'leri.
- Eski sunucunun durumu.

Bu süreçte eski sunucuyu hemen
kapatmak kullanıcıların erişim
problemi yaşamasına neden olabilir.

---

## 17. /etc/hosts dosyası

Linux sistemlerinde isim ve IP
eşleştirmelerinin yerel olarak
tanımlanabildiği dosyadır.

```bash
cat /etc/hosts
```

Örnek içerik:

```text
127.0.0.1 localhost
192.0.2.10 api.example.com
```

Sistem yapılandırmasına bağlı olarak
bu dosya DNS sorgusundan önce
kontrol edilebilir.

### Gerçek DevOps senaryosu

Yeni bir sunucu hazırladık.

Henüz herkese açık DNS kaydını
değiştirmek istemiyoruz.

Kendi test bilgisayarımızdaki
hosts dosyasına yeni IP adresini
ekleyerek uygulamayı test edebiliriz.

Bu değişiklik yalnızca ilgili
bilgisayarı etkiler.

!!! warning "Önemli"
    hosts dosyasındaki eski bir kayıt,
    DNS doğru olsa bile uygulamanın
    yanlış IP adresine bağlanmasına
    neden olabilir.

---

## 18. /etc/resolv.conf nedir?

Linux sistemlerinde DNS resolver
yapılandırmasıyla ilişkili dosyadır.

```bash
cat /etc/resolv.conf
```

Örnek:

```text
nameserver 1.1.1.1
nameserver 8.8.8.8
```

Bu bilgiler sistemin kullanabileceği
DNS sunucularını belirtir.

Modern Linux dağıtımlarında bu dosya
systemd-resolved veya NetworkManager
tarafından yönetilebilir.

Bu nedenle doğrudan değiştirmek
her zaman kalıcı çözüm değildir.

### systemd-resolved

```bash
resolvectl status
```

DNS yapılandırmasını incelemek
için kullanılabilir.

```bash
resolvectl query example.com
```

Sistem üzerinden isim çözümleme
sorgusu gerçekleştirir.

```bash
sudo resolvectl flush-caches
```

systemd-resolved DNS cache'ini
temizler.

Bu komutlar systemd-resolved
kullanılan sistemler içindir.

---

## 19. dig komutu

dig (Domain Information Groper),
DNS sorgularını incelemek için
kullanılan bir araçtır.

DevOps ve network troubleshooting
için oldukça önemlidir.

### Temel sorgu

```bash
dig example.com
```

### Yalnızca kısa sonucu göster

```bash
dig example.com +short
```

### A kaydını sorgula

```bash
dig example.com A
```

### AAAA kaydını sorgula

```bash
dig example.com AAAA
```

### MX kaydını sorgula

```bash
dig example.com MX
```

### TXT kaydını sorgula

```bash
dig example.com TXT
```

### NS kaydını sorgula

```bash
dig example.com NS
```

### Belirli DNS resolver kullan

```bash
dig @1.1.1.1 example.com
```

```bash
dig @8.8.8.8 example.com
```

Farklı resolver'lardan gelen
sonuçları karşılaştırabiliriz.

### DNS hiyerarşisini incele

```bash
dig +trace example.com
```

Root seviyesinden başlayarak
DNS delegasyon sürecini incelemeye
yardımcı olur.

Bazı ağlarda doğrudan DNS sorguları
engellenebilir.

---

## 20. dig çıktısı nasıl okunur?

Örnek ve temsili çıktı:

```text
;; ->>HEADER<<- opcode: QUERY,
status: NOERROR

;; ANSWER SECTION:
api.example.com. 300 IN A 192.0.2.10

;; Query time: 24 msec
;; SERVER: 1.1.1.1#53
```

### ANSWER SECTION

DNS sorgusunun cevap kayıtlarını
gösterir.

```text
api.example.com. 300 IN A 192.0.2.10
```

| Alan | Anlamı |
|---|---|
| api.example.com | DNS adı |
| 300 | Kalan TTL |
| IN | Internet sınıfı |
| A | Record türü |
| 192.0.2.10 | IPv4 adresi |

### Query Time

DNS sorgusunun ne kadar sürede
cevaplandığını gösterir.

### SERVER

Sorgunun cevaplandığı DNS
sunucusunu gösterir.

---

## 21. DNS Response Codes

| Kod | Anlamı |
|---|---|
| NOERROR | DNS sorgusu hata olmadan işlendi |
| NXDOMAIN | Sorgulanan DNS adı mevcut değil |
| SERVFAIL | DNS sunucusu sorguyu tamamlayamadı |
| REFUSED | DNS sunucusu sorguyu reddetti |

### NXDOMAIN

```text
status: NXDOMAIN
```

Sorgulanan DNS adının mevcut
olmadığını belirtir.

Olası nedenler:

- Yanlış domain adı.
- Eksik DNS yapılandırması.
- Henüz oluşturulmamış subdomain.

### SERVFAIL

```text
status: SERVFAIL
```

DNS sunucusunun sorguyu başarıyla
tamamlayamadığını gösterir.

Olası nedenler:

- Upstream DNS problemi.
- DNSSEC doğrulama hatası.
- Authoritative DNS erişim problemi.

### NOERROR

Sorgunun hata olmadan işlendiğini
gösterir.

Ancak istenen kayıt türünün mutlaka
bulunduğu anlamına gelmez.

!!! tip "Mülakat bilgisi"
    NXDOMAIN: DNS adı bulunamadı.

    SERVFAIL: DNS çözümleme işlemi
    başarıyla tamamlanamadı.

---

## 22. nslookup komutu

DNS sorgulamak için kullanılan
bir diğer araçtır.

Windows ve Linux sistemlerinde
kullanılabilir.

```bash
nslookup example.com
```

Belirli DNS sunucusunu kullanmak:

```bash
nslookup example.com 8.8.8.8
```

MX kaydını sorgulamak:

```bash
nslookup -type=MX example.com
```

### dig ve nslookup farkı

dig genellikle DNS yanıtlarının
ayrıntılı incelenmesinde tercih edilir.

nslookup ise hızlı DNS kontrolleri
için kullanılabilir.

---

## 23. getent komutu

Linux sisteminin normal isim
çözümleme mekanizmasını kullanarak
sonuçları gösterir.

```bash
getent hosts example.com
```

IPv4 adreslerini incelemek için:

```bash
getent ahostsv4 example.com
```

### DevOps için neden önemli?

dig doğrudan DNS sorgusu yapar.

getent ise sistemin isim çözümleme
yapılandırmasını kullanır.

Bu nedenle hosts dosyası veya
sistem yapılandırması nedeniyle
sonuçlar farklı olabilir.

---

## 24. Docker Networking ve DNS

Docker container'ları birbirleriyle
IP adresleri veya uygun ağlarda
container isimleri üzerinden
iletişim kurabilir.

User-defined bridge network
üzerinde Docker, container isimleri
için otomatik DNS çözümlemesi sağlar.

### Gerçek DevOps senaryosu

Bir Django uygulaması ve PostgreSQL
veritabanı çalıştırıyoruz.

```text
Docker Network

Django Container
       |
       | db:5432
       v
PostgreSQL Container
```

Django uygulamasında veritabanı
sunucusunu IP adresiyle tanımlamak
yerine servis adı kullanılabilir.

```text
DB_HOST=db
DB_PORT=5432
```

Container yeniden oluşturulduğunda
IP adresi değişebilir.

Servis adı sabit kaldığı sürece
uygulama yeni IP adresini
çözümleyebilir.

### Docker Compose örneği

```yaml
services:
  web:
    build: .
    environment:
      DB_HOST: db
      DB_PORT: "5432"

  db:
    image: postgres:16
    environment:
      POSTGRES_PASSWORD: ${DB_PASSWORD}
```

Bu örnek DNS mantığını göstermek
içindir. Tam bir Django deployment
yapılandırması değildir.

DB_PASSWORD güvenli şekilde
tanımlanmalı ve uygulama tarafında
da gerekli bağlantı bilgileri
yapılandırılmalıdır.

Docker Compose varsayılan olarak
servislerin iletişim kurabileceği
bir ağ oluşturur.

!!! danger "Sık yapılan hata"
    Bir container içerisinde localhost
    yazıldığında genellikle o container'ın
    kendisi kastedilir.

    Başka bir container'a bağlanmak için
    uygun ağdaki servis adı kullanılmalıdır.

---

## 25. Kubernetes DNS ve CoreDNS

Kubernetes cluster'larında servislerin
isim üzerinden bulunabilmesi için
DNS mekanizması kullanılır.

CoreDNS yaygın olarak kullanılan
cluster DNS bileşenidir.

### Service Discovery nedir?

Uygulamaların diğer servisleri
isimleri üzerinden bulabilmesidir.

```text
Frontend Pod
     |
     | backend-service
     v
Backend Service
     |
     v
Backend Pods
```

Frontend uygulamasının her Pod'un
IP adresini bilmesi gerekmez.

Backend Service adı üzerinden
iletişim kurabilir.

### Kubernetes DNS örneği

```text
backend-service.default.svc.cluster.local
```

| Bölüm | Anlamı |
|---|---|
| backend-service | Service adı |
| default | Namespace |
| svc | Service alanı |
| cluster.local | Cluster domain |

Aynı namespace içerisindeki
uygulamalar çoğunlukla kısa servis
adını kullanabilir.

Farklı namespace için:

```text
backend-service.production
```

gibi bir isim kullanılabilir.

### DNS problemi nasıl incelenir?

```bash
kubectl get services
```

```bash
kubectl get pods -n kube-system
```

```bash
kubectl get endpointslices
```

CoreDNS loglarını incelemek için
yaygın bir örnek:

```bash
kubectl logs -n kube-system \
  deployment/coredns
```

CoreDNS deployment adı cluster
yapılandırmasına göre değişebilir.

!!! tip "DevOps için önemi"
    Pod IP adresleri değişebilir.

    Kubernetes Service ve DNS,
    uygulamaların sabit isimler
    üzerinden iletişim kurmasına
    yardımcı olur.

---

## 26. Cloud Networking ve DNS

Cloud ortamlarında DNS yönetimi
için çeşitli servisler bulunur.

| Cloud Provider | DNS Servisi |
|---|---|
| AWS | Route 53 |
| Microsoft Azure | Azure DNS |
| Google Cloud | Cloud DNS |

### Public DNS

İnternet üzerinden çözümlenebilen
DNS kayıtlarıdır.

Örnek:

```text
api.example.com
```

### Private DNS

Belirli özel ağlar içerisinden
çözümlenebilen DNS kayıtlarıdır.

Örnek:

```text
database.internal.example.com
```

### Gerçek DevOps senaryosu

Bir uygulamanın frontend servisi
internete açık olabilir.

Ancak veritabanı yalnızca private
network üzerinden erişilebilir.

Private DNS kullanılarak veritabanı
servisine özel ağ içerisinden
isimle erişilebilir.

!!! warning "Güvenlik"
    Private DNS tek başına erişim
    kontrolü sağlamaz.

    Firewall, routing ve cloud
    güvenlik kuralları da doğru
    yapılandırılmalıdır.

---

## 27. DNS ve Load Balancing

Bir alan adı birden fazla IP adresiyle
ilişkilendirilebilir.

```text
api.example.com
       |
       +-- 192.0.2.10
       |
       +-- 192.0.2.20
       |
       +-- 192.0.2.30
```

Bu yaklaşım DNS tabanlı trafik
dağıtımında kullanılabilir.

### DNS Round Robin

DNS cevaplarında birden fazla
sunucu adresinin döndürülmesi
ve sıralamanın değiştirilebilmesi
yöntemidir.

Ancak DNS cache nedeniyle trafik
her zaman eşit dağıtılmaz.

Standart DNS Round Robin tek başına
sunucuların sağlık durumunu kontrol
etmez.

### Load Balancer ile farkı

Load balancer, yapılandırmasına
bağlı olarak:

- Health check yapabilir.
- Trafiği sağlıklı sunuculara gönderebilir.
- Farklı algoritmalar kullanabilir.

DNS tabanlı dağıtım ve load balancer
birlikte de kullanılabilir.

---

## 28. DNSSEC nedir?

DNS Security Extensions, DNS
kayıtlarının doğruluğunun ve
bütünlüğünün kriptografik olarak
doğrulanmasına yardımcı olur.

DNSSEC, sahte DNS cevaplarına karşı
koruma sağlayabilir.

Ancak DNS sorgularını şifrelemez.

!!! tip "Akılda kalsın"
    DNSSEC: DNS verisinin doğrulanması.

    DoH ve DoT: DNS iletişiminin
    şifrelenmesi.

---

## 29. DNS Troubleshooting

Bir uygulama alan adı üzerinden
erişilemiyor.

Öncelikle problemin DNS kaynaklı
olup olmadığını anlamalıyız.

### Adım 1 — DNS çözümlemesini kontrol et

```bash
dig example.com +short
```

IP adresi dönüyor mu?

### Adım 2 — Farklı resolver ile karşılaştır

```bash
dig @1.1.1.1 example.com
```

```bash
dig @8.8.8.8 example.com
```

Sonuçlar farklı mı?

### Adım 3 — Sistem çözümlemesini kontrol et

```bash
getent hosts example.com
```

### Adım 4 — HTTP bağlantısını test et

```bash
curl -v --connect-timeout 5 \
  https://example.com
```

### Adım 5 — DNS'i geçici olarak atlayarak test et

```bash
curl -v \
  --resolve api.example.com:443:192.0.2.10 \
  https://api.example.com
```

Bu komut curl'ün ilgili alan adı
için belirtilen IP adresini
kullanmasını sağlar.

URL'deki alan adı korunduğundan
HTTP Host ve TLS SNI bilgileri de
alan adıyla uyumlu kalır.

Buradaki IP adresi temsili bir
dokümantasyon adresidir.

Gerçek testte yetkili olduğumuz
sunucunun IP adresi kullanılmalıdır.

### Olası hata mesajları

| Hata | Olası problem |
|---|---|
| Could not resolve host | İsim çözümleme problemi |
| NXDOMAIN | DNS adı bulunamadı |
| SERVFAIL | DNS çözümleme başarısız |
| Connection refused | Servis veya port problemi |
| Connection timed out | Ağ, firewall veya bağlantı problemi |
| Certificate error | TLS doğrulama problemi |

!!! warning "Önemli"
    Her bağlantı hatası DNS hatası
    değildir.

    DNS başarılı olsa bile TCP,
    TLS veya HTTP seviyesinde
    problem yaşanabilir.

---

## 30. Mini Lab — DNS ve HTTP Raporu

Bu uygulama Linux veya WSL ortamında
gerçekleştirilebilir.

Ubuntu üzerinde gerekli araçları
kurmak için:

```bash
sudo apt update
sudo apt install dnsutils curl
```

### Adım 1 — DNS sorgusu

```bash
dig example.com A
```

### Adım 2 — Kısa DNS sonucu

```bash
dig example.com +short
```

### Adım 3 — Farklı resolver'ları karşılaştır

```bash
dig @1.1.1.1 example.com A
```

```bash
dig @8.8.8.8 example.com A
```

### Adım 4 — TTL değerini incele

```bash
dig example.com A +noall +answer
```

### Adım 5 — HTTP başlıklarını incele

```bash
curl -I https://example.com
```

### Adım 6 — HTTP durum kodunu öğren

```bash
curl -sS -o /dev/null \
  -w "HTTP Status: %{http_code}\n" \
  https://example.com
```

### Adım 7 — Bağlantı sürelerini incele

```bash
curl -sS -o /dev/null \
  -w "DNS: %{time_namelookup}s\nTCP: %{time_connect}s\nTLS: %{time_appconnect}s\nTotal: %{time_total}s\n" \
  https://example.com
```

Bu süreler isteğin başlangıcından
ilgili aşamaya kadar geçen toplam
süreleri gösterir.

Her aşamanın bağımsız süresi değildir.

---

## 31. Mini Proje — DNS/HTTP Report Script

DNS ve HTTP kontrollerini otomatik
yapan basit bir Bash script'i
hazırlayabiliriz.

Dosya adı:

```text
network-report.sh
```

```bash
#!/usr/bin/env bash

DOMAIN="${1:-example.com}"

echo "============================"
echo "DNS & HTTP REPORT"
echo "============================"

echo "Domain: $DOMAIN"
echo "Date: $(date)"

echo ""
echo "[1] DNS Records"
dig "$DOMAIN" A +noall +answer

echo ""
echo "[2] Cloudflare DNS"
dig @1.1.1.1 "$DOMAIN" A +short

echo ""
echo "[3] Google DNS"
dig @8.8.8.8 "$DOMAIN" A +short

echo ""
echo "[4] HTTP Headers"
curl -I --max-time 10 "https://$DOMAIN"

echo ""
echo "[5] Connection Metrics"
curl -sS -o /dev/null \
  --max-time 10 \
  -w "HTTP: %{http_code}\nDNS: %{time_namelookup}s\nTotal: %{time_total}s\n" \
  "https://$DOMAIN"

echo ""
echo "Report finished."
```

### Çalıştırma izni ver

```bash
chmod +x network-report.sh
```

### Script'i çalıştır

```bash
./network-report.sh example.com
```

### Sonucu dosyaya kaydet

```bash
./network-report.sh example.com \
  > report.txt 2>&1
```

Bu script ile:

- DNS kayıtlarını sorgulayabiliriz.
- Farklı resolver'ları karşılaştırabiliriz.
- HTTP başlıklarını inceleyebiliriz.
- Bağlantı sürelerini ölçebiliriz.
- Sonuçları rapor dosyasına yazabiliriz.

!!! note "Geliştirme fikri"
    Bu script başlangıç seviyesinde
    bir raporlama örneğidir.

    Daha sonra hata kontrolü, exit code,
    JSON çıktı ve otomatik alarm
    özellikleri eklenebilir.

---

## 32. Sözlü Mülakat Soruları

??? question "DNS nedir?"
    Alan adlarıyla ilişkili IP adreslerini
    ve diğer DNS kayıtlarını çözümleyen
    dağıtık ve hiyerarşik sistemdir.

??? question "DNS hangi portu kullanır?"
    Geleneksel DNS, TCP ve UDP 53
    üzerinden çalışabilir.

??? question "A ve AAAA kayıtlarının farkı nedir?"
    A kaydı IPv4, AAAA kaydı IPv6
    adresini belirtir.

??? question "CNAME nedir?"
    Bir DNS adını başka bir DNS adına
    takma ad olarak bağlayan kayıttır.

??? question "TTL nedir?"
    DNS kayıtlarının cache içerisinde
    ne kadar süre saklanabileceğini
    belirten değerdir.

??? question "DNS kaydını değiştirdim ama eski IP dönüyor. Neden?"
    Önceki DNS kaydı cache içerisinde
    bulunuyor olabilir.

    TTL ve authoritative DNS kayıtlarını
    kontrol ederim.

??? question "DNS sorgularını hangi komutla incelersin?"
    dig veya nslookup kullanırım.

??? question "Farklı DNS resolver'ları nasıl karşılaştırırsın?"
    dig @1.1.1.1 ve dig @8.8.8.8
    komutlarıyla aynı alan adını
    sorgularım.

??? question "NXDOMAIN nedir?"
    Sorgulanan DNS adının mevcut
    olmadığını belirtir.

??? question "SERVFAIL nedir?"
    DNS sunucusunun sorguyu başarıyla
    tamamlayamadığını belirtir.

??? question "IP adresiyle erişim var ama domain ile erişim yok. Ne yaparsın?"
    DNS kayıtlarını, resolver
    yapılandırmasını, hosts dosyasını
    ve cache durumunu kontrol ederim.

    Ayrıca HTTP Host ve TLS sertifikası
    gibi alan adına bağlı yapılandırmaları
    incelerim.

??? question "Docker'da neden container IP adresi yerine servis adı kullanılır?"
    Container IP adresleri değişebilir.

    Servis adı üzerinden DNS çözümlemesi
    daha esnek iletişim sağlar.

??? question "Kubernetes'te CoreDNS ne işe yarar?"
    Cluster içerisindeki DNS çözümleme
    ve servis keşfi işlemlerini sağlar.

??? question "Service Discovery nedir?"
    Uygulamaların diğer servisleri
    isimleri üzerinden bulabilmesidir.

??? question "DNSSEC DNS trafiğini şifreler mi?"
    Hayır. DNS verisinin doğruluğunu
    ve bütünlüğünü doğrulamaya yardımcı
    olur.

??? question "Private DNS nedir?"
    Belirli özel ağlardan çözümlenebilen
    DNS isimleri ve kayıtlarıdır.

??? question "DNS kaydı oluşturmak uygulamayı internete açar mı?"
    Tek başına hayır.

    Ağ erişimi, firewall, web server
    ve uygulama yapılandırmaları da
    doğru olmalıdır.

---

## Quick Reference — Hap Bilgiler

| Kavram | Hatırlanması gereken |
|---|---|
| DNS | İsim çözümleme sistemi |
| Resolver | DNS sorgularını çözümler |
| Root Server | TLD seviyesine yönlendirir |
| TLD | .com, .org, .net gibi alanlar |
| Authoritative Server | Yetkili DNS kayıtları |
| A | IPv4 |
| AAAA | IPv6 |
| CNAME | Başka bir DNS adına takma ad |
| MX | Mail server |
| TXT | Metin ve doğrulama bilgileri |
| NS | Name server |
| PTR | Reverse DNS |
| TTL | Cache süresi |
| FQDN | Tam DNS adı |
| NXDOMAIN | DNS adı mevcut değil |
| SERVFAIL | Çözümleme başarısız |
| CoreDNS | Kubernetes DNS bileşeni |
| Service Discovery | Servislerin isimle bulunması |
| DNSSEC | DNS verisinin doğrulanması |

| Komut | Görevi |
|---|---|
| dig example.com | DNS sorgusu |
| dig +short | Kısa DNS sonucu |
| dig @1.1.1.1 | Belirli resolver kullanma |
| dig +trace | DNS delegasyonunu inceleme |
| dig -x IP | Reverse DNS |
| nslookup | DNS sorgulama |
| getent hosts | Sistem isim çözümlemesi |
| cat /etc/hosts | Yerel isim eşleştirmeleri |
| cat /etc/resolv.conf | Resolver yapılandırması |
| resolvectl status | DNS durum bilgisi |
| curl -I | HTTP yanıt başlıkları |
| curl --resolve | Belirli IP ile HTTP/TLS testi |

!!! success "DevOps için mutlaka öğren"
    DNS çalışma mantığı.

    A, AAAA ve CNAME kayıtları.

    TTL ve DNS Cache.

    dig ve nslookup komutları.

    DNS troubleshooting.

    Docker container isim çözümlemesi.

    Kubernetes CoreDNS ve Service Discovery.

    DNS ve HTTP raporunun hazırlanması.
