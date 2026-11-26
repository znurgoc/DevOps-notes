# Ports & Network Services

## 1. Port nedir?

Port, bir cihaz üzerindeki ağ iletişiminin
hangi uygulamaya veya servise ait olduğunu
belirlemeye yardımcı olan mantıksal bir numaradır.

IP adresi cihazı, port numarası ise
cihaz üzerindeki iletişim noktasını belirtir.

### Gerçek hayat örneği

Bir apartman düşünelim.

- Apartmanın adresi: IP adresi.
- Daire numarası: Port numarası.
- Dairede yaşayan kişi: Uygulama veya servis.

Apartmanın adresini bilmek tek başına
hangi daireye gideceğimizi belirlemez.

Benzer şekilde bir sunucunun IP adresini
bilmek, hangi servise bağlanacağımızı
belirlemek için yeterli değildir.

```text
192.168.1.10:80   -> Web Server
192.168.1.10:22   -> SSH
192.168.1.10:5432 -> PostgreSQL
```

Aynı sunucu üzerinde farklı portlarda
birden fazla servis çalışabilir.

!!! tip "Akılda kalsın"
    IP adresi hangi cihaz?

    Port numarası hangi iletişim noktası?

---

## 2. Port numarası aralıkları

Port numaraları 0 ile 65535 arasındadır.

| Aralık | Kategori |
|---|---|
| 0-1023 | Well-known Ports |
| 1024-49151 | Registered Ports |
| 49152-65535 | Dynamic / Private Ports |

Port 0 özel amaçlar için ayrılmıştır.

### Well-known Ports

Yaygın ağ servisleri için kullanılan
standart portlardır.

Örnek:

- SSH: 22
- HTTP: 80
- HTTPS: 443
- DNS: 53

Linux sistemlerinde varsayılan olarak
1024'ten küçük portlara bağlanmak
özel yetki gerektirebilir.

### Registered Ports

Çeşitli uygulamalar ve servisler için
kayıtlı port numaralarıdır.

Örnek:

- MySQL: 3306
- PostgreSQL: 5432
- Redis: 6379

### Dynamic Ports

Genellikle geçici istemci bağlantılarında
kullanılabilen portlardır.

İşletim sistemlerinin kullandığı geçici
port aralıkları farklı olabilir.

---

## 3. DevOps için önemli portlar

| Port | Protokol | Servis |
|---|---|---|
| 20/21 | TCP | FTP |
| 22 | TCP | SSH / SFTP |
| 25 | TCP | SMTP |
| 53 | TCP/UDP | DNS |
| 67/68 | UDP | DHCP |
| 80 | TCP | HTTP |
| 123 | UDP | NTP |
| 443 | TCP | HTTPS |
| 443 | UDP | HTTP/3 (QUIC) |
| 3000 | TCP | Grafana / geliştirme sunucuları |
| 3306 | TCP | MySQL |
| 5432 | TCP | PostgreSQL |
| 5672 | TCP | RabbitMQ |
| 6379 | TCP | Redis |
| 6443 | TCP | Kubernetes API Server |
| 8000 | TCP | Django / FastAPI |
| 8080 | TCP | Alternatif HTTP / Jenkins |
| 9090 | TCP | Prometheus |
| 9100 | TCP | Prometheus Node Exporter |
| 9200 | TCP | Elasticsearch HTTP API |
| 27017 | TCP | MongoDB |

Bunlar standart veya yaygın kullanılan
varsayılan portlardır.

Uygulamaların port numaraları
yapılandırma ile değiştirilebilir.

!!! tip "Öncelikli öğren"
    22, 53, 80, 443, 3000, 3306,
    5432, 6379, 6443, 8000, 8080 ve 9090.

---

## 4. Source Port ve Destination Port

Bir ağ bağlantısında kaynak port
ve hedef port bulunur.

### Source Port

Bağlantıyı başlatan cihazın kullandığı
kaynak port numarasıdır.

### Destination Port

Bağlantının ulaşmak istediği
hedef port numarasıdır.

### Gerçek hayat örneği

Tarayıcı üzerinden bir HTTPS
sitesine erişiyoruz.

```text
Client
192.168.1.5:52001
        |
        v
Web Server
192.0.2.10:443
```

- Source IP: 192.168.1.5
- Source Port: 52001
- Destination IP: 192.0.2.10
- Destination Port: 443

Sunucu cevap verirken kaynak ve hedef
bilgileri tersine döner.

Bu sayede bilgisayarımız gelen cevabın
hangi bağlantıya ait olduğunu anlayabilir.

---

## 5. Socket nedir?

Socket, uygulamaların ağ üzerinden
iletişim kurmasını sağlayan bir
yazılım iletişim noktasıdır.

Bir TCP bağlantısı şu bilgilerle
ayırt edilebilir:

- Source IP
- Source Port
- Destination IP
- Destination Port

Protokol bilgisi de dahil edildiğinde
bu yapı 5-tuple olarak adlandırılır.

### DevOps için önemi

Bir web sunucusu aynı anda binlerce
istemciye hizmet verebilir.

Tüm istemciler sunucunun 443 portuna
bağlansa bile bağlantılar birbirinden
ayırt edilebilir.

---

## 6. Listening Port nedir?

Bir uygulamanın gelen bağlantıları
kabul etmek için dinlediği porttur.

Örneğin Nginx çalışıyorsa 80 veya
443 portunu dinliyor olabilir.

Linux üzerinde:

```bash
ss -tuln
```

Örnek çıktı:

```text
Netid State  Local Address:Port
tcp   LISTEN 0.0.0.0:22
tcp   LISTEN 0.0.0.0:80
tcp   LISTEN 127.0.0.1:5432
```

Bu örnekte:

- SSH servisi 22 portunu dinliyor.
- Web sunucusu 80 portunu dinliyor.
- PostgreSQL yalnızca yerel IPv4
  bağlantılarını kabul ediyor.

!!! warning "Önemli"
    Bir portun dinleniyor olması,
    internet üzerinden erişilebilir
    olduğu anlamına gelmez.

    Firewall ve ağ yapılandırmaları
    bağlantıyı engelleyebilir.

---

## 7. Localhost ve 0.0.0.0 farkı

DevOps için en önemli konulardan biridir.

### 127.0.0.1

IPv4 loopback adresidir.

Bir uygulama yalnızca 127.0.0.1
adresini dinliyorsa doğrudan yerel
IPv4 bağlantılarını kabul eder.

### 0.0.0.0

Bir uygulamanın bind adresi olarak
kullanıldığında tüm yerel IPv4 ağ
arayüzlerinde dinlemesini sağlar.

| Bind adresi | Anlamı |
|---|---|
| 127.0.0.1 | Yerel IPv4 bağlantıları |
| 0.0.0.0 | Tüm yerel IPv4 arayüzleri |
| 192.168.1.10 | Belirli IPv4 arayüzü |

### Gerçek DevOps senaryosu

Django uygulamamızı başlatalım.

```bash
python manage.py runserver
```

Varsayılan olarak:

```text
127.0.0.1:8000
```

üzerinde çalışır.

Başka bir cihazdan doğrudan erişmek
istediğimizde bağlantı kuramayabiliriz.

Geliştirme ortamında:

```bash
python manage.py runserver 0.0.0.0:8000
```

komutuyla tüm IPv4 arayüzlerinde
dinlemesini sağlayabiliriz.

!!! warning "Production ortamı"
    Django runserver geliştirme
    amaçlıdır.

    Production ortamında Gunicorn
    veya uygun bir ASGI sunucusu
    tercih edilmelidir.

    0.0.0.0 kullanmak firewall
    kurallarını otomatik olarak açmaz.

---

## 8. Port Conflict nedir?

İki uygulamanın aynı IP adresi,
transport protokolü ve port üzerinde
uyumsuz şekilde dinlemeye çalışması
sonucunda oluşan çakışmadır.

### Gerçek DevOps senaryosu

Django uygulaması 8000 portunda
çalışıyor.

FastAPI uygulamasını da aynı adres
ve port üzerinde başlatıyoruz.

```text
Address already in use
```

hatası alabiliriz.

### Çözüm

Öncelikle portu hangi işlemin
kullandığını kontrol ederiz.

```bash
sudo ss -ltnp 'sport = :8000'
```

Alternatif:

```bash
sudo lsof -iTCP:8000 -sTCP:LISTEN
```

FastAPI uygulamasını farklı bir
portta başlatabiliriz.

```bash
uvicorn main:app --port 8001
```

!!! tip "Troubleshooting"
    Bir işlemi sonlandırmadan önce
    hangi servise ait olduğunu ve
    durdurmanın etkisini kontrol et.

---

## 9. Linux port kontrol komutları

### ss

Socket ve bağlantı bilgilerini
gösterir.

```bash
ss -tuln
```

| Parametre | Anlamı |
|---|---|
| -t | TCP |
| -u | UDP |
| -l | Listening sockets |
| -n | Sayısal adres ve portlar |
| -p | Process bilgisi |

İşlem bilgileriyle birlikte:

```bash
sudo ss -tulnp
```

Aktif TCP bağlantıları:

```bash
ss -tn state established
```

### lsof

Açık dosyaları ve ağ socket'lerini
kullanan işlemleri inceleyebilir.

```bash
sudo lsof -i :8000
```

### netstat

Ağ bağlantılarını ve dinlenen
portları gösteren eski bir araçtır.

```bash
netstat -tuln
```

Modern Linux sistemlerinde
genellikle ss tercih edilir.

---

## 10. Uzak sunucuda port testi

### netcat (nc)

Bir TCP portuna bağlantı kurulup
kurulamadığını test etmek için
kullanılabilir.

```bash
nc -vz example.com 443
```

| Parametre | Anlamı |
|---|---|
| -v | Ayrıntılı çıktı |
| -z | Veri göndermeden bağlantı testi |

### curl

HTTP veya HTTPS servislerini
test etmek için kullanılır.

```bash
curl -I https://example.com
```

Ayrıntılı bağlantı bilgileri:

```bash
curl -v https://example.com
```

### Windows PowerShell

```powershell
Test-NetConnection example.com -Port 443
```

TcpTestSucceeded değeri True ise
TCP bağlantısı kurulabilmiştir.

!!! warning "Önemli"
    TCP bağlantısının başarılı olması
    uygulamanın tamamen sağlıklı
    çalıştığını kanıtlamaz.

    Uygulama seviyesinde de
    kontrol yapılmalıdır.

---

## 11. Open, Closed ve Filtered Ports

| Durum | Anlamı |
|---|---|
| Open | Bağlantı kabul eden servis mevcut |
| Closed | Port erişilebilir ancak dinleyen servis yok |
| Filtered | Filtreleme nedeniyle durum kesin belirlenemiyor |

### Open Port

İlgili portta bağlantı kabul eden
bir servis bulunmaktadır.

### Closed Port

Hedefe ulaşılabilmektedir ancak
ilgili portta bağlantı kabul eden
bir servis bulunmayabilir.

### Filtered Port

Firewall veya başka bir ağ filtresi
nedeniyle portun durumu kesin
olarak belirlenememektedir.

### Sık karşılaşılan hatalar

| Hata | Olası neden |
|---|---|
| Connection refused | Servis çalışmıyor veya bağlantı reddediliyor |
| Connection timed out | Firewall, routing veya ağ problemi |
| Address already in use | Port çakışması |
| Could not resolve host | DNS problemi |

Hata mesajları kesin teşhis değil,
problemi araştırmak için ipucudur.

---

## 12. Firewall ve portlar

Firewall, ağ trafiğini belirli
kurallara göre kontrol eder.

Ubuntu üzerinde UFW kullanılabilir.

Mevcut kuralları incelemek:

```bash
sudo ufw status verbose
```

HTTPS trafiğine izin vermek:

```bash
sudo ufw allow 443/tcp
```

Belirli bir IP adresinden SSH
bağlantısına izin vermek:

```bash
sudo ufw allow from 192.168.1.50 to any port 22 proto tcp
```

### Gerçek DevOps senaryosu

Cloud sunucusunda Nginx çalışıyor.

Sunucu üzerinde:

```bash
curl http://localhost
```

komutu başarılı.

Ancak dışarıdan siteye erişilemiyor.

Olası nedenler:

- Firewall portu engelliyor.
- Cloud Security Group izin vermiyor.
- Uygulama yalnızca localhost dinliyor.
- Routing veya NAT problemi bulunuyor.

!!! danger "Güvenlik"
    Uzak sunucuda firewall kurallarını
    değiştirirken SSH erişimini
    kaybetmemeye dikkat et.

    Veritabanı portlarını gereksiz
    yere internete açma.

---

## 13. Docker Port Mapping

Docker container'ları kendi ağ
ortamlarında çalışabilir.

Container içerisindeki bir servise
host üzerinden erişmek için port
yayınlama kullanılabilir.

```bash
docker run -d --name web -p 8080:80 nginx
```

```text
Host Port: 8080
Container Port: 80
```

İstek akışı:

```text
Browser
localhost:8080
      |
      v
Docker Host :8080
      |
      v
Nginx Container :80
```

Tarayıcıdan:

```text
http://localhost:8080
```

adresine erişebiliriz.

### -p parametresi

```text
-p HOST_PORT:CONTAINER_PORT
```

Sol taraf host portu,
sağ taraf container portudur.

### Yalnızca yerel erişim

```bash
docker run -d -p 127.0.0.1:8080:80 nginx
```

Host portunun yalnızca yerel IPv4
arayüzünde yayınlanmasını sağlar.

---

## 14. Docker EXPOSE ve Publish farkı

Dockerfile içerisinde:

```dockerfile
EXPOSE 8000
```

ifadesi uygulamanın kullanması
beklenen portu belirtir.

Ancak tek başına portu host
üzerinde yayınlamaz.

Portu yayınlamak için:

```bash
docker run -p 8000:8000 myapp
```

kullanılabilir.

| Kavram | Görevi |
|---|---|
| EXPOSE | Container portunu belgeler |
| -p | Host üzerinde port yayınlar |
| -P | Expose edilen portları otomatik yayınlar |

!!! tip "Mülakat bilgisi"
    EXPOSE yazmak, uygulamayı
    otomatik olarak internete açmaz.

---

## 15. Docker Compose ve portlar

```yaml
services:
  web:
    image: nginx
    ports:
      - "8080:80"

  db:
    image: postgres:16
    environment:
      POSTGRES_PASSWORD: ${DB_PASSWORD}
```

Bu örnekte:

- Nginx host üzerinden 8080
  portuyla erişilebilir.
- PostgreSQL için host portu
  yayınlanmamıştır.
- Aynı Compose ağı içerisindeki
  uygun servisler db:5432 adresini
  kullanabilir.

### Gerçek DevOps senaryosu

Bir Django uygulamasının PostgreSQL
veritabanına bağlanması gerekiyor.

```text
DB_HOST=db
DB_PORT=5432
```

Veritabanına yalnızca uygulamanın
erişmesi gerekiyorsa PostgreSQL
portunu host üzerinde yayınlamak
zorunlu değildir.

!!! success "Güvenlik yaklaşımı"
    Yalnızca ihtiyaç duyulan
    servisleri dışarıya aç.

---

## 16. Kubernetes Port Kavramları

Kubernetes Service yapılandırmalarında
üç önemli port kavramı bulunur.

- port
- targetPort
- nodePort

Örnek:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-service
spec:
  type: NodePort
  selector:
    app: web
  ports:
    - port: 80
      targetPort: 8000
      nodePort: 30080
```

| Alan | Görevi |
|---|---|
| port | Service portu |
| targetPort | Pod üzerindeki uygulama portu |
| nodePort | Node üzerinde ayrılan port |

```text
Client
Node IP:30080
      |
      v
Service:80
      |
      v
Pod:8000
```

NodePort için varsayılan port
aralığı 30000-32767'dir.

Cluster yapılandırmasına göre
bu aralık değiştirilebilir.

Dışarıdan erişim için ilgili
ağ ve firewall kurallarının da
uygun olması gerekir.

---

## 17. Cloud Security Groups

Cloud ortamlarında sunuculara gelen
ve sunuculardan çıkan trafik güvenlik
kurallarıyla kontrol edilebilir.

AWS Security Group örneği:

| Servis | Port | Kaynak |
|---|---|---|
| HTTPS | 443 | İnternet |
| HTTP | 80 | İhtiyaç varsa internet |
| SSH | 22 | Yönetici IP adresi |
| PostgreSQL | 5432 | Backend Security Group |

### Gerçek DevOps senaryosu

Bir AWS EC2 sunucusunda web
uygulaması çalıştırıyoruz.

Uygulama düzgün çalışmasına rağmen
internet üzerinden erişilemiyor.

Security Group içerisinde ilgili
porta izin verilmemiş olabilir.

!!! warning "Güvenlik"
    0.0.0.0/0 tüm IPv4 adreslerini
    kapsar.

    SSH ve veritabanı portlarında
    gereksiz geniş erişim kurallarından
    kaçınılmalıdır.

---

## 18. Port Troubleshooting

Bir web uygulamasına erişilemediğinde
problemi adım adım incelemeliyiz.

### Adım 1 — Servis çalışıyor mu?

```bash
systemctl status nginx
```

### Adım 2 — Port dinleniyor mu?

```bash
sudo ss -tulnp
```

### Adım 3 — Yerel erişim var mı?

```bash
curl -I http://localhost
```

### Adım 4 — Bind adresi doğru mu?

```bash
ss -ltn
```

127.0.0.1 ve 0.0.0.0 farkını
kontrol et.

### Adım 5 — Firewall kontrolü

```bash
sudo ufw status verbose
```

### Adım 6 — Docker portları

```bash
docker ps
```

```bash
docker port web
```

### Adım 7 — Uzak bağlantı testi

```bash
nc -vz SERVER_IP 80
```

SERVER_IP yerine yetkili olduğumuz
sunucunun IP adresi yazılmalıdır.

### Adım 8 — Log kontrolü

```bash
sudo journalctl -u nginx -n 50
```

Docker kullanılıyorsa:

```bash
docker logs --tail 50 web
```

!!! tip "DevOps yaklaşımı"
    Rastgele port açmak yerine
    bağlantının hangi aşamada
    başarısız olduğunu tespit et.

---

## 19. Mini Lab — Docker Port Mapping

### Amaç

Host ve container portlarının
farkını uygulamalı öğrenmek.

### Adım 1

Nginx container oluştur.

```bash
docker run -d --name port-lab-1 -p 127.0.0.1:8080:80 nginx
```

### Adım 2

Tarayıcıdan eriş.

```text
http://localhost:8080
```

### Adım 3

İkinci Nginx container oluştur.

```bash
docker run -d --name port-lab-2 -p 127.0.0.1:8081:80 nginx
```

### Adım 4

Container'ları kontrol et.

```bash
docker ps
```

```bash
docker port port-lab-1
docker port port-lab-2
```

### Adım 5

Her iki servisi test et.

```bash
curl -I http://localhost:8080
curl -I http://localhost:8081
```

Windows PowerShell'de gerekirse
curl.exe kullan.

### Adım 6

Öğrendiğimiz yapı:

```text
Host:8080 -> Container 1:80

Host:8081 -> Container 2:80
```

Her iki container kendi ağ ortamında
80 portunu kullanabilir.

Host üzerinde ise farklı portlar
yayınlanmıştır.

### Adım 7

Laboratuvarı temizle.

```bash
docker rm -f port-lab-1 port-lab-2
```

!!! note "Lab kazanımları"
    Docker port mapping.

    Host ve container portu farkı.

    Aynı servisin birden fazla
    container üzerinde çalıştırılması.

    HTTP bağlantı testi.

---

## 20. Sözlü Mülakat Soruları

??? question "Port nedir?"
    Ağ iletişiminin hangi uygulama
    veya servise ait olduğunu
    belirlemeye yardımcı olan
    mantıksal numaradır.

??? question "IP adresi ve port farkı nedir?"
    IP adresi ağdaki cihazı veya
    arayüzü, port ise iletişim
    noktasını belirtir.

??? question "SSH hangi portu kullanır?"
    Varsayılan olarak TCP 22.

??? question "HTTP ve HTTPS portları nelerdir?"
    HTTP için 80, HTTPS için 443
    yaygın varsayılan portlardır.

??? question "PostgreSQL hangi portu kullanır?"
    Varsayılan olarak TCP 5432.

??? question "Linux'ta dinlenen portları nasıl görürsün?"
    ss -tuln komutuyla.

??? question "Bir portu hangi işlem kullanıyor?"
    sudo ss -tulnp veya lsof
    komutuyla kontrol ederim.

??? question "127.0.0.1 ve 0.0.0.0 farkı nedir?"
    127.0.0.1 yerel IPv4 loopback
    adresidir.

    0.0.0.0 bind adresi olarak
    tüm yerel IPv4 arayüzlerinde
    dinlemeyi sağlar.

??? question "Address already in use hatası nedir?"
    İlgili adres ve portun başka
    bir socket tarafından uyumsuz
    şekilde kullanılması olabilir.

??? question "Docker -p 8080:80 ne anlama gelir?"
    Host üzerindeki 8080 portunu
    container içerisindeki 80
    portuna eşler.

??? question "EXPOSE portu yayınlar mı?"
    Hayır. Container'ın kullanması
    beklenen portu belgeler.

??? question "Veritabanı portunu internete açmak gerekir mi?"
    Genellikle hayır.

    Yalnızca gerekli istemcilerin
    erişimine izin verilmelidir.

??? question "Kubernetes targetPort nedir?"
    Service trafiğinin yönlendirildiği
    hedef uygulama portudur.

??? question "Sunucu çalışıyor ama dışarıdan erişilemiyor. Ne yaparsın?"
    Servis durumunu, dinlenen portu,
    bind adresini, firewall kurallarını,
    cloud güvenlik kurallarını ve
    ağ bağlantısını kontrol ederim.

---

## Quick Reference — Hap Bilgiler

| Kavram | Hatırlanması gereken |
|---|---|
| Port | Mantıksal iletişim noktası |
| Source Port | Kaynak port |
| Destination Port | Hedef port |
| Listening Port | Bağlantı bekleyen port |
| Port Conflict | Port çakışması |
| 127.0.0.1 | IPv4 localhost |
| 0.0.0.0 | Bind için tüm IPv4 arayüzleri |
| Firewall | Trafik kontrolü |
| Port Mapping | Host-container port eşleme |
| EXPOSE | Container port bilgisi |
| Security Group | Cloud trafik kuralları |
| targetPort | Kubernetes hedef uygulama portu |

| Komut | Görevi |
|---|---|
| ss -tuln | Dinlenen socket'ler |
| sudo ss -tulnp | İşlem bilgileri |
| lsof -i :8000 | Portu kullanan işlemler |
| nc -vz HOST PORT | TCP bağlantı testi |
| curl -I URL | HTTP başlıklarını inceleme |
| ufw status | Firewall durumu |
| docker ps | Container ve port bilgileri |
| docker port NAME | Port eşlemeleri |
| docker logs NAME | Container logları |

!!! success "DevOps için mutlaka öğren"
    IP adresi ve port farkı.

    Yaygın servis portları.

    Listening ports.

    Localhost ve 0.0.0.0 farkı.

    Linux port kontrol komutları.

    Firewall ve Security Groups.

    Docker port mapping.

    Kubernetes port kavramları.

    Port troubleshooting.
