# Network Security

## 1. Network Security nedir?

Network Security (Ağ Güvenliği),
ağların, sunucuların, uygulamaların
ve ağ üzerinden taşınan verilerin
yetkisiz erişimlere ve saldırılara
karşı korunmasıdır.

### DevOps için neden önemlidir?

Bir DevOps Engineer yalnızca
uygulamayı çalıştırmakla değil,
güvenli bir ortamda çalışmasını
sağlamakla da ilgilenir.

Örneğin:

- Sunuculara kimler bağlanabilir?
- Hangi portlar internete açık?
- Veritabanına kimler erişebilir?
- Ağ trafiği şifreleniyor mu?
- Container'lar birbirlerine
  erişebiliyor mu?

Bu sorular ağ güvenliği ile
doğrudan ilişkilidir.

---

## 2. CIA Triad

Bilgi güvenliğinin üç temel
prensibidir.

| Kavram | Anlamı |
|---|---|
| Confidentiality | Gizlilik |
| Integrity | Bütünlük |
| Availability | Erişilebilirlik |

### Confidentiality

Bilgilerin yalnızca yetkili
kişiler tarafından erişilebilir
olmasıdır.

Örnek:

Veritabanındaki kullanıcı
bilgilerine herkesin erişememesi.

### Integrity

Bilgilerin yetkisiz şekilde
değiştirilmemesidir.

Örnek:

Bir banka hesabındaki bakiyenin
yetkisiz kişilerce değiştirilememesi.

### Availability

Sistemlerin ihtiyaç duyulduğunda
erişilebilir olmasıdır.

Örnek:

Bir e-ticaret sitesinin yoğun
trafik altında da hizmet vermesi.

!!! tip "DevOps bağlantısı"
    HTTPS: Confidentiality ve Integrity.

    Monitoring ve Load Balancing:
    Availability.

---

## 3. Firewall nedir?

Firewall (Güvenlik Duvarı),
gelen ve giden ağ trafiğini
belirli kurallara göre kontrol
eden güvenlik mekanizmasıdır.

Trafiği izin verilen veya
engellenen kurallara göre işler.

### Gerçek hayat örneği

Bir şirketin girişinde güvenlik
görevlisi olduğunu düşünelim.

- Çalışanlar içeri girebilir.
- Yetkili ziyaretçiler girebilir.
- Yetkisiz kişiler engellenir.

Firewall da ağ trafiği için
benzer bir görev gerçekleştirir.

### Örnek firewall kuralları

| Port | Servis | Karar |
|---|---|---|
| 80 | HTTP | Allow |
| 443 | HTTPS | Allow |
| 22 | SSH | Sadece yönetici IP |
| 5432 | PostgreSQL | Sadece backend |
| Diğerleri | Gereksiz servisler | Deny |

!!! tip "Akılda kalsın"
    Firewall, hangi ağ trafiğinin
    geçebileceğini kontrol eder.

---

## 4. Inbound ve Outbound Traffic

### Inbound Traffic

Bir sunucuya veya ağa dışarıdan
gelen trafiktir.

Örnek:

Kullanıcının web sunucusuna
HTTPS isteği göndermesi.

### Outbound Traffic

Bir sunucudan veya ağdan
dışarıya gönderilen trafiktir.

Örnek:

Linux sunucusunun paket
güncellemesi için internete
bağlanması.

```text
Internet
   |
   | Inbound
   v
Server
   |
   | Outbound
   v
Internet
```

### DevOps senaryosu

Bir AWS EC2 sunucusunda:

Inbound:

- HTTPS istekleri
- SSH bağlantıları

Outbound:

- Paket güncellemeleri
- Harici API istekleri
- Docker image indirme

Inbound ve outbound kuralları
ayrı ayrı kontrol edilebilir.

---

## 5. Stateful ve Stateless Firewall

### Stateful Firewall

Bağlantıların durumunu takip eder.

İzin verilen bir bağlantının
cevap trafiğine otomatik olarak
izin verebilir.

Örneğin sunucu dışarıya HTTPS
bağlantısı başlatırsa, bağlantının
cevabı mevcut bağlantı durumuna
göre kabul edilebilir.

### Stateless Firewall

Bağlantı durumunu takip etmeden
paketleri tanımlanan kurallara
göre değerlendirir.

Gelen ve giden trafik için
uygun kurallar ayrı ayrı
tanımlanmalıdır.

| Stateful | Stateless |
|---|---|
| Bağlantı durumunu takip eder | Bağlantı durumunu takip etmez |
| Cevap trafiğini tanıyabilir | Her yön ayrı değerlendirilir |
| AWS Security Group | AWS Network ACL |

---

## 6. Linux Firewall — UFW

UFW (Uncomplicated Firewall),
Linux üzerinde firewall
yönetimini kolaylaştıran bir
araçtır.

Özellikle Ubuntu sistemlerinde
yaygın olarak kullanılır.

### Firewall durumunu kontrol etme

```bash
sudo ufw status verbose
```

### HTTP trafiğine izin verme

```bash
sudo ufw allow 80/tcp
```

### HTTPS trafiğine izin verme

```bash
sudo ufw allow 443/tcp
```

### Belirli bir IP için SSH izni

```bash
sudo ufw allow from 192.168.1.50 \
to any port 22 proto tcp
```

### Bir portu engelleme

```bash
sudo ufw deny 3306/tcp
```

Kuralların sırası ve mevcut
izinler sonucu etkileyebilir.

### Kuralları numaralı görüntüleme

```bash
sudo ufw status numbered
```

### Bir kuralı silme

```bash
sudo ufw delete 3
```

Buradaki 3, silinmek istenen
kuralın güncel sıra numarasıdır.

### Firewall'u etkinleştirme

```bash
sudo ufw enable
```

!!! danger "Dikkat"
    Uzak sunucuda firewall'u
    etkinleştirmeden önce SSH
    bağlantına izin verildiğinden
    emin ol.

    Aksi halde kendi sunucuna
    erişimini kaybedebilirsin.

---

## 7. iptables ve nftables

Linux sistemlerinde paket
filtreleme ve NAT işlemlerinde
Netfilter altyapısı kullanılır.

### iptables

Linux firewall kurallarını
yönetmek için kullanılan
araçlardan biridir.

```bash
sudo iptables -L -n -v
```

### nftables

Modern Linux sistemlerinde
kullanılan paket filtreleme
altyapısı ve araçlarıdır.

```bash
sudo nft list ruleset
```

### Temel chain kavramları

| Chain | Görevi |
|---|---|
| INPUT | Sisteme gelen trafik |
| OUTPUT | Sistemden çıkan trafik |
| FORWARD | Sistem üzerinden iletilen trafik |

### DevOps için önemi

Docker, container ağlarını ve
port yayınlama işlemlerini
yönetirken Linux firewall
mekanizmalarından yararlanabilir.

!!! note "Çalışma önceliği"
    Başlangıç seviyesinde karmaşık
    iptables kurallarını ezberlemek
    zorunlu değildir.

    Firewall mantığını ve mevcut
    kuralları incelemeyi öğrenmek
    daha önemlidir.

---

## 8. ACL nedir?

ACL (Access Control List),
erişim izinlerini belirleyen
kurallar listesidir.

Ağ ortamlarında şu bilgilere
göre trafik kontrolü yapılabilir:

- Source IP
- Destination IP
- Protocol
- Port

### Gerçek hayat örneği

Bir şirketin veritabanına
yalnızca backend sunucularının
erişmesini istiyoruz.

```text
Backend Server -> Database : Allow

Public Internet -> Database : Deny
```

Bu erişim kontrolü uygun
ACL veya firewall kurallarıyla
sağlanabilir.

---

## 9. AWS Security Group

Security Group, AWS kaynaklarının
ağ arayüzleri seviyesinde trafik
kontrolü sağlayan sanal firewall
mekanizmasıdır.

### Özellikleri

- Stateful çalışır.
- Inbound kuralları bulunur.
- Outbound kuralları bulunur.
- Allow kuralları tanımlanır.
- Açık bir Deny kuralı tanımlanmaz.
- İzin verilmeyen trafik engellenir.

### Örnek Web Server Security Group

| Type | Port | Source |
|---|---|---|
| HTTPS | 443 | 0.0.0.0/0 |
| HTTP | 80 | 0.0.0.0/0 |
| SSH | 22 | Yönetici IP /32 |

HTTP erişimi yalnızca ihtiyaç
varsa açılmalıdır.

### 0.0.0.0/0 ne demektir?

Tüm IPv4 adreslerini kapsar.

Bir SSH kuralında kullanılırsa
ağ üzerinden erişebilen herhangi
bir IPv4 adresinden SSH bağlantısı
başlatılmasına izin verebilir.

Bu durum kimlik doğrulamasını
ortadan kaldırmaz ancak saldırı
yüzeyini genişletir.

!!! danger "Güvenlik"
    SSH portunu mümkün olduğunca
    belirli yönetici IP adresleriyle
    sınırlandır.

    Veritabanı portlarını gereksiz
    yere internete açma.

---

## 10. AWS Network ACL

Network ACL (NACL), AWS VPC
içerisinde subnet seviyesinde
trafik kontrolü sağlar.

### Özellikleri

- Stateless çalışır.
- Subnet seviyesinde uygulanır.
- Allow ve Deny kuralları vardır.
- Kurallar numara sırasına göre
  değerlendirilir.
- İlk eşleşen kural uygulanır.

### Security Group ve NACL farkı

| Security Group | Network ACL |
|---|---|
| Ağ arayüzü seviyesinde | Subnet seviyesinde |
| Stateful | Stateless |
| Allow kuralları | Allow ve Deny kuralları |
| Tüm kurallar değerlendirilir | İlk eşleşen kural uygulanır |

!!! tip "Mülakat bilgisi"
    Security Group ve NACL,
    AWS ağ güvenliğinin farklı
    seviyelerinde çalışır.

---

## 11. Least Privilege Principle

Least Privilege (En Az Yetki)
prensibi, bir kullanıcıya veya
servise yalnızca görevini yerine
getirmek için ihtiyaç duyduğu
yetkilerin verilmesidir.

### Gerçek DevOps senaryosu

Bir Django uygulamasının
PostgreSQL veritabanına
bağlanması gerekiyor.

Gereken erişim:

```text
Django Backend -> PostgreSQL:5432
```

Gereksiz erişim:

```text
Entire Internet -> PostgreSQL:5432
```

Veritabanına yalnızca gerekli
uygulamaların erişebilmesi
sağlanmalıdır.

!!! success "Güvenlik yaklaşımı"
    Her şeyi açıp daha sonra
    kapatmak yerine, varsayılan
    olarak erişimi sınırlandır.

    Yalnızca ihtiyaç duyulan
    bağlantılara izin ver.

---

## 12. SSH Security

SSH, uzak sunuculara güvenli
bağlantı kurmak için kullanılır.

Varsayılan portu TCP 22'dir.

```bash
ssh user@SERVER_IP
```

### SSH Key Authentication

Parola yerine açık ve özel
anahtarlar kullanılarak kimlik
doğrulaması yapılabilir.

Anahtar oluşturma:

```bash
ssh-keygen -t ed25519
```

Oluşan dosyalar:

```text
id_ed25519
id_ed25519.pub
```

| Dosya | Görevi |
|---|---|
| id_ed25519 | Private Key |
| id_ed25519.pub | Public Key |

Public key uzak sunucuya
eklenebilir.

Private key kullanıcıda
güvenli şekilde saklanmalıdır.

### SSH güvenlik önerileri

- SSH key kullan.
- Private key'i paylaşma.
- Anahtar için passphrase kullan.
- Root ile doğrudan girişi sınırlandır.
- SSH erişimini gerekli IP'lerle sınırlandır.
- Başarısız girişleri izle.
- Anahtarlı erişim doğrulandıktan sonra
  parola girişini kapatmayı değerlendir.

!!! danger "GitHub güvenliği"
    Private key dosyaları hiçbir
    zaman GitHub repository'sine
    yüklenmemelidir.

---

## 13. Encryption ve TLS

Encryption (Şifreleme),
verilerin yetkisiz kişiler
tarafından okunmasını
zorlaştırmak için kullanılır.

TLS (Transport Layer Security),
ağ üzerinden güvenli iletişim
sağlayan bir protokoldür.

### HTTP ve HTTPS farkı

| HTTP | HTTPS |
|---|---|
| TLS şifrelemesi yok | TLS kullanır |
| Varsayılan port 80 | Varsayılan port 443 |
| Trafik okunabilir | Trafik şifrelenir |

### Gerçek hayat örneği

Bir kullanıcı giriş formuna
parolasını yazıyor.

HTTP kullanıldığında ağ
üzerindeki trafiği görebilen
kişiler veriyi okuyabilir.

HTTPS kullanıldığında iletişim
TLS ile korunur.

TLS ayrıca veri bütünlüğü ve
sunucu kimliğinin doğrulanmasını
destekler.

!!! warning "Önemli"
    HTTPS kullanmak uygulamanın
    tüm güvenlik açıklarını
    ortadan kaldırmaz.

---

## 14. SSL/TLS Certificate

TLS sertifikası, bir sunucunun
kimliğinin doğrulanmasında
kullanılır.

Günlük kullanımda SSL sertifikası
olarak da adlandırılır.

Modern HTTPS bağlantılarında
TLS kullanılır.

### Certificate Authority (CA)

Dijital sertifikalar düzenleyen
ve güven ilişkisini destekleyen
kuruluştur.

Örnek:

- Let's Encrypt
- DigiCert

Let's Encrypt ücretsiz TLS
sertifikaları sağlayabilir.

### Sertifika süresini kontrol etme

```bash
openssl s_client \
-connect example.com:443 \
-servername example.com </dev/null 2>/dev/null \
| openssl x509 -noout -dates
```

Örnek çıktı:

```text
notBefore=...
notAfter=...
```

### DevOps için önemi

TLS sertifikasının süresi
dolduğunda kullanıcılar güvenlik
uyarısıyla karşılaşabilir.

Bu nedenle sertifika yenileme
işlemleri otomatikleştirilmeli
ve sertifika süreleri izlenmelidir.

---

## 15. VPN nedir?

VPN (Virtual Private Network),
ağlar veya cihazlar arasında
güvenli iletişim tüneli
oluşturmak için kullanılır.

### Gerçek DevOps senaryosu

Bir şirketin production
sunucuları doğrudan internete
açık değil.

DevOps Engineer önce şirketin
VPN ağına bağlanır.

Ardından private sunucuya
SSH bağlantısı kurabilir.

```text
DevOps Engineer
       |
       v
      VPN
       |
       v
Private Network
       |
       v
Production Server
```

Yaygın VPN teknolojileri:

- WireGuard
- OpenVPN
- IPsec

!!! tip "DevOps bağlantısı"
    VPN, private cloud kaynaklarına
    ve şirket içi sistemlere güvenli
    erişim için kullanılabilir.

---

## 16. Network Segmentation

Network Segmentation, bir ağın
daha küçük ve kontrollü
bölümlere ayrılmasıdır.

Amaç, gereksiz erişimleri
sınırlandırmak ve güvenlik
risklerinin yayılmasını azaltmaktır.

### Gerçek DevOps mimarisi

```text
Internet
   |
   v
Public Network
Load Balancer
   |
   v
Private Application Network
Backend Servers
   |
   v
Private Database Network
PostgreSQL
```

Kullanıcılar doğrudan
veritabanına erişmez.

İstekler gerekli uygulama
katmanları üzerinden ilerler.

!!! tip "Akılda kalsın"
    Her servisin her servise
    erişebilmesi gerekmez.

---

## 17. Docker Network Security

Docker container'ları farklı
ağlarda çalıştırılabilir.

Bir uygulamanın ihtiyaç duymadığı
container'lara erişimi uygun ağ
yapılandırmalarıyla sınırlandırılabilir.

### Docker Compose örneği

```yaml
services:
  web:
    image: nginx
    ports:
      - "127.0.0.1:8080:80"
    networks:
      - frontend

  backend:
    image: my-backend
    networks:
      - frontend
      - backend

  db:
    image: postgres:16
    environment:
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    networks:
      - backend

networks:
  frontend:
  backend:
    internal: true
```

Bu örnekte:

- Nginx host üzerinden yerel
  olarak erişilebilir.
- Backend iki ağa da bağlıdır.
- PostgreSQL yalnızca backend
  ağına bağlıdır.
- PostgreSQL portu host üzerinde
  yayınlanmamıştır.

Bu bir mimari örneğidir.

Çalışan bir uygulama için gerçek
backend image'ı ve Nginx proxy
yapılandırması da gerekir.

### Docker ve UFW

Docker'ın yayınladığı portlar,
bazı Linux yapılandırmalarında
UFW kurallarını beklenmedik
şekilde aşabilir.

Bu nedenle yalnızca UFW çıktısına
bakarak container'ın dışarıya
kapalı olduğu varsayılmamalıdır.

!!! warning "Güvenlik"
    Gereksiz container portlarını
    host üzerinde yayınlama.

    Parolaları Dockerfile veya
    GitHub repository'sine yazma.

---

## 18. Kubernetes Network Policy

Network Policy, Kubernetes
ortamında Pod'lar arasındaki
ağ erişimini kontrol etmek için
kullanılır.

### Gerçek DevOps senaryosu

Bir uygulamada üç farklı
bileşen bulunuyor:

- Frontend Pod
- Backend Pod
- Database Pod

İstenen iletişim:

```text
Frontend -> Backend : Allow

Backend -> Database : Allow

Frontend -> Database : Deny
```

Bu yapı uygun Network Policy
kurallarıyla oluşturulabilir.

### Örnek Network Policy

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: database-access
spec:
  podSelector:
    matchLabels:
      app: database
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: backend
      ports:
        - protocol: TCP
          port: 5432
```

Bu politika database etiketli
Pod'lara aynı namespace içindeki
backend etiketli Pod'lardan
TCP 5432 trafiğine izin verir.

Başka politikalar ek izinler
sağlayabilir.

!!! warning "Önemli"
    Network Policy'nin uygulanması
    için kullanılan Kubernetes
    ağ eklentisinin bu özelliği
    desteklemesi gerekir.

---

## 19. WAF nedir?

WAF (Web Application Firewall),
web uygulamalarına gelen HTTP
ve HTTPS trafiğini uygulama
seviyesinde inceleyen güvenlik
mekanizmasıdır.

Bazı yaygın web saldırılarına
karşı koruma sağlayabilir.

Örnek:

- SQL Injection
- Cross-Site Scripting (XSS)
- Zararlı HTTP istekleri

### Firewall ve WAF farkı

| Network Firewall | WAF |
|---|---|
| Ağ trafiğini kontrol eder | Web isteklerini inceler |
| IP, port, protokol | HTTP içeriği ve kuralları |
| Ağ seviyesinde koruma | Uygulama seviyesinde koruma |

WAF, güvenli kod geliştirme
ihtiyacını ortadan kaldırmaz.

---

## 20. IDS ve IPS

### IDS (Intrusion Detection System)

Şüpheli ağ aktivitelerini
tespit eden ve uyarı üreten
sistemdir.

### IPS (Intrusion Prevention System)

Şüpheli aktiviteleri tespit
edebilir ve uygun kurallara
göre engelleyebilir.

| IDS | IPS |
|---|---|
| Tespit eder | Tespit eder ve engelleyebilir |
| Uyarı üretir | Trafiğe müdahale edebilir |

!!! note "Çalışma önceliği"
    DevOps başlangıç seviyesinde
    IDS ve IPS arasındaki farkı
    bilmek yeterlidir.

---

## 21. DDoS ve Brute Force

### DDoS

Distributed Denial of Service,
bir sistemin kaynaklarını yoğun
trafikle tüketerek hizmetin
erişilebilirliğini bozmayı
amaçlayan saldırı türüdür.

Korunma yöntemleri:

- DDoS Protection
- CDN
- Rate Limiting
- Trafik filtreleme
- Monitoring

Load Balancing ve Auto Scaling
bazı yoğunlukların yönetilmesine
yardımcı olabilir ancak tek başına
DDoS koruması değildir.

### Brute Force

Çok sayıda kimlik doğrulama
denemesiyle geçerli parolanın
veya erişim bilgisinin bulunmaya
çalışılmasıdır.

Korunma yöntemleri:

- SSH Key Authentication
- Multi-Factor Authentication
- Rate Limiting
- Fail2ban
- Erişim kısıtlamaları

---

## 22. Fail2ban nedir?

Fail2ban, sistem loglarını
inceleyerek tekrarlanan şüpheli
giriş denemelerine karşı geçici
IP engelleme uygulayabilen
bir güvenlik aracıdır.

Örneğin bir sunucuya sürekli
başarısız SSH girişleri
yapılıyorsa ilgili IP adresi
geçici olarak engellenebilir.

Servis durumunu kontrol etme:

```bash
sudo systemctl status fail2ban
```

Aktif jail'leri görüntüleme:

```bash
sudo fail2ban-client status
```

SSH jail durumunu inceleme:

```bash
sudo fail2ban-client status sshd
```

Bu komutlar Fail2ban kurulu
ve ilgili jail yapılandırılmışsa
kullanılabilir.

---

## 23. Network Security Troubleshooting

### Senaryo 1

Nginx çalışıyor ancak siteye
dışarıdan erişilemiyor.

Kontrol sırası:

```bash
systemctl status nginx
```

```bash
sudo ss -tulnp
```

```bash
curl -I http://localhost
```

```bash
sudo ufw status verbose
```

Cloud ortamında ayrıca:

- Security Group
- Network ACL
- Route Table
- Public IP
- Load Balancer

kontrol edilmelidir.

### Senaryo 2

Backend uygulaması PostgreSQL
veritabanına bağlanamıyor.

```bash
nc -vz DB_HOST 5432
```

Kontrol edilecekler:

- Database servisi çalışıyor mu?
- 5432 portu dinleniyor mu?
- Firewall bağlantıya izin veriyor mu?
- Security Group doğru mu?
- DNS doğru IP adresini döndürüyor mu?
- Database erişim izinleri doğru mu?

DB_HOST yerine gerçek ve yetkili
veritabanı adresi kullanılmalıdır.

### Senaryo 3

SSH bağlantısı kurulamıyor.

Olası nedenler:

- SSH servisi çalışmıyor.
- Port 22 engellenmiş.
- Security Group izin vermiyor.
- Yanlış kullanıcı adı kullanılıyor.
- SSH key yanlış.
- Sunucuya giden route bulunmuyor.

Ayrıntılı bağlantı incelemesi:

```bash
ssh -v user@SERVER_IP
```

### Senaryo 4

HTTPS sertifika hatası alınıyor.

Kontrol edilecekler:

- Sertifika süresi dolmuş mu?
- Domain sertifikayla eşleşiyor mu?
- Sertifika zinciri geçerli mi?
- Sunucunun sistem saati doğru mu?

```bash
curl -v https://example.com
```

!!! tip "DevOps yaklaşımı"
    Güvenlik mekanizmalarını tamamen
    kapatmak yerine problemin hangi
    kuraldan kaynaklandığını belirle.

---

## 24. Mini Lab — Firewall ve Port Kontrolü

### Amaç

Dinlenen portları, servisleri
ve firewall durumunu incelemek.

Bu çalışmayı kendi Linux test
ortamında yap.

### Adım 1

Dinlenen portları görüntüle.

```bash
sudo ss -tulnp
```

### Adım 2

Firewall durumunu incele.

```bash
sudo ufw status verbose
```

### Adım 3

Nginx kuruluysa servis
durumunu kontrol et.

```bash
systemctl status nginx
```

### Adım 4

Yerel HTTP bağlantısını test et.

```bash
curl -I http://localhost
```

### Adım 5

Mevcut firewall kurallarını
incele.

```bash
sudo ufw status numbered
```

### Adım 6

Aşağıdaki soruları cevapla:

- Hangi portlar dinleniyor?
- Portları hangi servisler kullanıyor?
- Firewall aktif mi?
- Hangi bağlantılara izin verilmiş?
- Gereksiz bir port yayınlanmış mı?

!!! success "Lab kazanımları"
    Firewall kurallarını inceleme.

    Açık ve dinlenen portları ayırt etme.

    Servis durumunu kontrol etme.

    Ağ güvenliği troubleshooting.

---

## 25. Mini Lab — Docker Güvenli Port Yayınlama

### Amaç

Bir container'ın portunu yalnızca
yerel erişime açmayı öğrenmek.

### Adım 1

Nginx container oluştur.

```bash
docker run -d --name security-lab \
-p 127.0.0.1:8080:80 nginx
```

Windows PowerShell kullanıyorsan
komutu tek satırda çalıştır.

### Adım 2

Port eşlemesini kontrol et.

```bash
docker port security-lab
```

Beklenen çıktı:

```text
80/tcp -> 127.0.0.1:8080
```

### Adım 3

Yerel bağlantıyı test et.

```bash
curl -I http://localhost:8080
```

Windows üzerinde gerekirse
curl.exe kullan.

### Adım 4

Container bilgilerini incele.

```bash
docker inspect security-lab
```

### Adım 5

Laboratuvarı temizle.

```bash
docker rm -f security-lab
```

!!! tip "Lab kazanımı"
    Bir container'ın portunu tüm
    ağ arayüzlerine açmak yerine
    yalnızca localhost üzerinde
    yayınlamayı öğrendik.

---

## 26. Sözlü Mülakat Soruları

??? question "Firewall nedir?"
    Ağ trafiğini belirli güvenlik
    kurallarına göre kontrol eden
    mekanizmadır.

??? question "Inbound ve outbound farkı nedir?"
    Inbound sisteme gelen,
    outbound sistemden çıkan
    ağ trafiğidir.

??? question "Stateful firewall nedir?"
    Bağlantı durumunu takip eden
    firewall türüdür.

??? question "Security Group ve NACL farkı nedir?"
    Security Group ağ arayüzü
    seviyesinde ve stateful çalışır.

    NACL subnet seviyesinde
    ve stateless çalışır.

??? question "0.0.0.0/0 ne anlama gelir?"
    Tüm IPv4 adreslerini kapsar.

??? question "Least Privilege nedir?"
    Yalnızca ihtiyaç duyulan
    erişim ve yetkilerin
    verilmesi prensibidir.

??? question "SSH private key GitHub'a yüklenir mi?"
    Hayır. Private key güvenli
    şekilde saklanmalıdır.

??? question "HTTP ve HTTPS farkı nedir?"
    HTTPS, HTTP iletişimini
    TLS kullanarak korur.

??? question "Veritabanı neden private ağda tutulur?"
    Gereksiz dış erişimleri
    sınırlandırmak ve saldırı
    yüzeyini azaltmak için.

??? question "VPN ne işe yarar?"
    Cihazlar veya ağlar arasında
    güvenli iletişim tüneli
    oluşturmak için kullanılır.

??? question "Docker container portu nasıl yalnızca localhost'a açılır?"
    Port yayınlama sırasında
    127.0.0.1 adresi belirtilir.

    Örnek:

    docker run -p 127.0.0.1:8080:80 nginx

??? question "Kubernetes Network Policy nedir?"
    Pod'ların ağ trafiğini
    kontrol eden mekanizmadır.

??? question "WAF nedir?"
    Web uygulamalarına gelen
    HTTP ve HTTPS trafiğini
    uygulama seviyesinde inceler.

??? question "IDS ve IPS farkı nedir?"
    IDS şüpheli aktiviteleri
    tespit eder.

    IPS ayrıca uygun kurallara
    göre engelleyebilir.

??? question "Firewall ve NAT aynı şey midir?"
    Hayır.

    Firewall trafik kontrolü yapar.

    NAT adres çevirisi yapar.

??? question "Sunucu çalışıyor ancak dışarıdan erişilemiyor. Ne yaparsın?"
    Servis durumunu, dinlenen portu,
    bind adresini, firewall'u,
    Security Group kurallarını
    ve routing yapılandırmasını
    kontrol ederim.

---

## Quick Reference — Hap Bilgiler

| Kavram | Görevi |
|---|---|
| Firewall | Ağ trafiğini kontrol eder |
| Inbound | Gelen trafik |
| Outbound | Giden trafik |
| Stateful | Bağlantı durumunu takip eder |
| Stateless | Paketleri kurallara göre değerlendirir |
| UFW | Linux firewall yönetimi |
| ACL | Erişim kontrol kuralları |
| Security Group | AWS ağ arayüzü güvenliği |
| NACL | AWS subnet güvenliği |
| Least Privilege | En az yetki |
| SSH Key | Anahtarlı kimlik doğrulama |
| TLS | Güvenli ağ iletişimi |
| VPN | Güvenli ağ tüneli |
| Network Policy | Kubernetes Pod trafik kontrolü |
| WAF | Web uygulaması güvenliği |
| IDS | Saldırı tespiti |
| IPS | Saldırı tespiti ve engelleme |
| Fail2ban | Şüpheli girişlere karşı IP engelleme |

| Komut | Görevi |
|---|---|
| sudo ufw status | Firewall durumu |
| sudo ufw status numbered | Numaralı kurallar |
| sudo ss -tulnp | Dinlenen portlar |
| sudo iptables -L -n -v | Firewall kurallarını inceleme |
| sudo nft list ruleset | nftables kuralları |
| ssh -v user@host | SSH bağlantı analizi |
| nc -vz HOST PORT | TCP bağlantı testi |
| curl -v URL | HTTP/HTTPS analizi |
| docker port NAME | Container port eşlemeleri |
| docker inspect NAME | Container detayları |

!!! success "DevOps için mutlaka öğren"
    Firewall mantığı.

    Inbound ve Outbound Traffic.

    Stateful ve Stateless farkı.

    Security Group ve Network ACL.

    SSH Key Authentication.

    HTTPS ve TLS.

    Least Privilege prensibi.

    Docker Network Security.

    Kubernetes Network Policy.

    Network Security Troubleshooting.
