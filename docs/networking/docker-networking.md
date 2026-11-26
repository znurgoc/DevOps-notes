# Docker Networking

## 1. Docker Networking nedir?

Docker Networking, container'ların
birbirleriyle, host makineyle ve
dış ağlarla iletişim kurmasını
sağlayan ağ altyapısıdır.

Docker container'ları izole
ortamlarda çalışır.

Ancak uygulamaların çalışabilmesi
için çoğu zaman diğer servislerle
iletişim kurmaları gerekir.

### Gerçek hayat örneği

Bir web uygulamasında:

- Nginx
- Django
- PostgreSQL
- Redis

farklı container'larda çalışabilir.

```text
Internet
    |
  Nginx
    |
  Django
   /  \
Redis PostgreSQL
```

Bu container'ların birbirleriyle
iletişim kurabilmesi Docker
Networking ile sağlanabilir.

---

## 2. Host ve Container farkı

### Host

Docker'ın çalıştığı ana sistemdir.

### Container

Uygulamanın izole bir ortamda
çalıştırıldığı yapıdır.

Bir host üzerinde birden fazla
container çalışabilir.

```text
Host Machine
|
|-- Container A
|-- Container B
|-- Container C
```

Container'lar kullanılan ağ
modeline göre kendi IP adreslerine
ve ağ arayüzlerine sahip olabilir.

!!! tip "Akılda kalsın"
    Host = Docker'ın çalıştığı sistem.

    Container = İzole uygulama ortamı.

---

## 3. Network Namespace

Network Namespace, Linux
üzerinde ağ kaynaklarının
birbirinden izole edilmesini
sağlayan mekanizmadır.

Bir container kendi ağ ortamında
şu kaynaklara sahip olabilir:

- Network Interface
- IP Address
- Routing Table
- Loopback Interface

Bu nedenle iki farklı container
aynı iç port numarasını
kullanabilir.

```text
Container A -> Port 80

Container B -> Port 80
```

Ancak aynı host IP ve port
kombinasyonunu aynı anda iki
container için yayınlayamayız.

---

## 4. Docker Network türleri

Docker farklı network driver
seçenekleri sunar.

| Network Driver | Görevi |
|---|---|
| Bridge | Aynı host üzerindeki container iletişimi |
| Host | Host ağ ortamını kullanma |
| None | Harici ağ bağlantısı olmadan çalışma |
| Overlay | Farklı Docker host'ları arasında ağ |
| Macvlan | Container'ı fiziksel ağda ayrı cihaz gibi gösterme |
| IPvlan | IP tabanlı gelişmiş ağ bağlantısı |

!!! note "Çalışma önceliği"
    Başlangıç seviyesinde Bridge,
    Host ve None network türlerini
    iyi öğren.

    Overlay mantığını bil.

    Macvlan ve IPvlan ayrıntılarına
    şimdilik girmen gerekmez.

---

## 5. Bridge Network

Bridge Network, Docker'ın
yaygın olarak kullanılan ağ
modelidir.

Aynı Docker host üzerindeki
container'ların sanal bir ağ
üzerinden iletişim kurmasını sağlar.

```text
Docker Host
|
|-- Virtual Bridge
    |
    |-- Container A
    |-- Container B
    |-- Container C
```

Container'lar bu ağ üzerinde
IP adresleri alabilir.

Örnek:

```text
Container A: 172.18.0.2
Container B: 172.18.0.3
Container C: 172.18.0.4
```

IP adresleri örnektir ve
ortama göre değişebilir.

### Default Bridge

Docker Engine üzerinde
network belirtilmeden
container oluşturulduğunda
genellikle varsayılan bridge
ağı kullanılır.

```bash
docker run -d --name web nginx
```

### User-Defined Bridge

Kullanıcının oluşturduğu
özel bridge ağıdır.

```bash
docker network create app-network
```

Container'ı bu ağa bağlamak:

```bash
docker run -d --name web --network app-network nginx
```

User-defined bridge ağlarında
container'lar birbirlerine
isimleriyle erişebilir.

!!! success "DevOps için önemli"
    Birden fazla container ile
    çalışırken user-defined bridge
    ağlarını tercih etmek genellikle
    daha kullanışlıdır.

---

## 6. Default Bridge ve User-Defined Bridge

| Default Bridge | User-Defined Bridge |
|---|---|
| Docker tarafından oluşturulur | Kullanıcı tarafından oluşturulur |
| Varsayılan ağdır | Uygulamaya özel ağdır |
| Otomatik isim çözümleme yoktur | Container DNS desteği vardır |
| Daha sınırlı izolasyon | Uygulamaya özel izolasyon |

Örneğin:

```text
Frontend Container
        |
   app-network
        |
Backend Container
```

Frontend, backend container'ına
uygun network üzerinde ismiyle
erişebilir.

```text
http://backend:8000
```

IP adresini ezberlemeye
gerek kalmaz.

---

## 7. Host Network

Host Network kullanıldığında
container, Linux Docker Engine
üzerinde host'un network
namespace'ini paylaşır.

```bash
docker run --rm --network host nginx
```

### Özellikleri

- Ayrı container IP adresi kullanılmaz.
- Host ağ ortamı paylaşılır.
- Port mapping gerekmez.
- Ağ izolasyonu azalır.
- Port çakışması yaşanabilir.

Örneğin Nginx container'ı
80 portunda çalışıyorsa host
üzerindeki başka bir servis
aynı adres ve portu kullanamaz.

!!! warning "Docker Desktop"
    Host networking davranışı
    işletim sistemine göre değişir.

    Docker Desktop 4.34 ve üzeri
    sürümlerde desteklenen host
    networking özelliğinin
    ayrıca etkinleştirilmesi
    gerekebilir.

---

## 8. None Network

None Network, container'ın
harici ağ bağlantısı olmadan
çalıştırılmasını sağlar.

```bash
docker run --rm --network none alpine ip addr
```

Container içerisinde loopback
arayüzü bulunabilir ancak
normal dış ağ bağlantısı yoktur.

### Kullanım alanları

- Ağ erişimi gerektirmeyen işlemler.
- İzole veri işleme görevleri.
- Bazı güvenlik odaklı çalışmalar.

---

## 9. Overlay Network

Overlay Network, farklı Docker
host'ları üzerinde çalışan
container'ların ortak bir mantıksal
ağ üzerinden iletişim kurmasını
sağlayabilir.

```text
Docker Host A       Docker Host B
     |                    |
 Container A          Container B
     |                    |
     +-- Overlay Network-+
```

Docker Swarm ortamlarında
kullanılan önemli ağ
modellerinden biridir.

!!! note "Kubernetes bağlantısı"
    Kubernetes de farklı node'lar
    üzerindeki Pod'ların iletişim
    kurmasını sağlar.

    Ancak Kubernetes networking
    doğrudan Docker Overlay
    Network ile aynı şey değildir.

    Kubernetes ağ altyapısında
    CNI eklentileri kullanılır.

---

## 10. Docker IP Addressing

Docker, oluşturulan ağlar
içerisinde container'lara
IP adresleri atayabilir.

### Network listesini görüntüleme

```bash
docker network ls
```

### Network detaylarını inceleme

```bash
docker network inspect bridge
```

### Container detaylarını inceleme

```bash
docker inspect web
```

Container IP adresi,
network bilgileri ve diğer
yapılandırmalar incelenebilir.

!!! warning "Önemli"
    Container IP adresleri
    yeniden oluşturma sırasında
    değişebilir.

    Uygulama bağlantılarında
    mümkün olduğunca servis
    isimlerini kullan.

---

## 11. Docker DNS

Docker, user-defined network
üzerindeki container'ların
birbirlerini isimleriyle
bulabilmesini sağlar.

Örneğin:

```text
backend -> 172.18.0.2
database -> 172.18.0.3
redis -> 172.18.0.4
```

Backend uygulaması PostgreSQL'e
şu adresle bağlanabilir:

```text
database:5432
```

Redis bağlantısı:

```text
redis:6379
```

Docker'ın embedded DNS
mekanizması user-defined
network'lerde isim çözümleme
sağlar.

Container içerisinde DNS
yapılandırmasını incelemek:

```bash
cat /etc/resolv.conf
```

User-defined network üzerinde
127.0.0.11 adresi Docker'ın
embedded DNS sunucusu olarak
görülebilir.

!!! tip "Mülakat bilgisi"
    Docker container'ları arasında
    iletişim kurarken sabit IP
    kullanmak yerine servis
    isimlerini tercih ederiz.

---

## 12. Port Mapping

Port Mapping, host üzerindeki
bir portun container portuna
yönlendirilmesidir.

```bash
docker run -d --name web -p 8080:80 nginx
```

Burada:

```text
8080 -> Host Port

80 -> Container Port
```

Kullanıcı tarayıcı üzerinden:

```text
http://localhost:8080
```

adresine eriştiğinde istek
container'ın 80 portuna
yönlendirilir.

```text
Browser
   |
Host:8080
   |
Container:80
   |
Nginx
```

### Port mapping sözdizimi

```text
-p HOST_PORT:CONTAINER_PORT
```

### Farklı host portları

```bash
docker run -d --name web1 -p 8081:80 nginx
```

```bash
docker run -d --name web2 -p 8082:80 nginx
```

Her iki container da kendi
içerisinde 80 portunu kullanır.

Ancak host portları farklıdır.

| Container | Host Port | Container Port |
|---|---|---|
| web1 | 8081 | 80 |
| web2 | 8082 | 80 |

---

## 13. Port Publishing ve EXPOSE farkı

Dockerfile içerisinde:

```dockerfile
EXPOSE 8000
```

EXPOSE, uygulamanın hangi
portta çalışmasının beklendiğini
belirten bir metadata bilgisidir.

Tek başına portu host
üzerinde yayınlamaz.

Port yayınlamak için:

```bash
docker run -p 8000:8000 my-app
```

kullanılabilir.

| EXPOSE | Port Publishing |
|---|---|
| Port hakkında bilgi verir | Host üzerinden erişim sağlar |
| Dockerfile içerisinde kullanılabilir | docker run -p ile kullanılabilir |
| Tek başına port yayınlamaz | Port yönlendirmesi oluşturur |

!!! tip "Mülakat bilgisi"
    EXPOSE 8000 yazmak,
    uygulamanın otomatik olarak
    internete açılması anlamına
    gelmez.

---

## 14. 127.0.0.1 ve 0.0.0.0 farkı

### 127.0.0.1

Loopback adresidir.

Bir container içerisindeki
127.0.0.1, o container'ın
kendi ağ ortamını ifade eder.

### 0.0.0.0

Bir uygulamanın tüm yerel
IPv4 ağ arayüzlerinde
dinlemesini belirtmek için
kullanılabilir.

### Django örneği

Geliştirme ortamında:

```bash
python manage.py runserver 127.0.0.1:8000
```

Uygulama yalnızca kendi
loopback arayüzünde dinler.

Docker içerisinde:

```bash
python manage.py runserver 0.0.0.0:8000
```

Uygulama container'ın diğer
ağ arayüzlerinden de gelen
bağlantıları kabul edebilir.

Production ortamında Gunicorn
gibi uygun bir sunucu kullanılır.

```bash
gunicorn config.wsgi:application --bind 0.0.0.0:8000
```

config yerine gerçek Django
proje modülü kullanılmalıdır.

!!! danger "Sık yapılan hata"
    Port mapping doğru olsa bile
    uygulama container içerisinde
    yalnızca 127.0.0.1 üzerinde
    dinliyorsa dışarıdan erişim
    sağlanamayabilir.

---

## 15. Container içerisinde localhost

İki farklı container olduğunu
düşünelim.

```text
Container A: Django

Container B: PostgreSQL
```

Django içerisinde şu bağlantı
adresi kullanılıyor:

```text
localhost:5432
```

Bu adres Django container'ının
kendisini ifade eder.

PostgreSQL farklı container'da
çalıştığı için bağlantı
başarısız olabilir.

Doğru yaklaşım:

```text
database:5432
```

Her iki container da uygun
ortak network üzerinde
bulunmalıdır.

!!! success "DevOps için çok önemli"
    Container içerisindeki localhost,
    başka bir container veya host
    makine anlamına gelmez.

---

## 16. Container'dan Host'a erişim

Bazen container içerisindeki
uygulamanın host makinede
çalışan bir servise erişmesi
gerekebilir.

Docker Desktop ortamında:

```text
host.docker.internal
```

adresinden yararlanılabilir.

Örneğin host üzerinde
8000 portunda çalışan API:

```text
http://host.docker.internal:8000
```

Linux Docker Engine üzerinde
gerekirse şu eşleme kullanılabilir:

```bash
docker run --add-host=host.docker.internal:host-gateway my-app
```

Host üzerindeki servisin uygun
ağ arayüzünde dinlemesi ve
firewall kurallarının bağlantıya
izin vermesi gerekir.

---

## 17. Docker Network komutları

### Ağları listeleme

```bash
docker network ls
```

### Yeni ağ oluşturma

```bash
docker network create app-network
```

### Ağ detaylarını inceleme

```bash
docker network inspect app-network
```

### Container'ı ağa bağlama

```bash
docker network connect app-network web
```

### Container'ı ağdan ayırma

```bash
docker network disconnect app-network web
```

### Kullanılmayan ağı silme

```bash
docker network rm app-network
```

### Kullanılmayan ağları temizleme

```bash
docker network prune
```

!!! warning "Dikkat"
    Prune komutları kullanılmayan
    kaynakları silebilir.

    Production ortamında etkisini
    anlamadan çalıştırma.

---

## 18. Docker Subnet ve Gateway

Docker network oluştururken
özel subnet ve gateway
belirlenebilir.

```bash
docker network create --subnet 172.25.0.0/24 --gateway 172.25.0.1 custom-network
```

Bu örnekte:

```text
Network: 172.25.0.0/24

Gateway: 172.25.0.1
```

Container'lara bu ağdan
IP adresleri atanabilir.

### Neden önemlidir?

- Ağ segmentasyonu.
- IP adresi planlaması.
- VPN bağlantıları.
- Routing problemleri.
- Subnet çakışmalarını önleme.

!!! warning "Subnet çakışması"
    Docker ağı ile şirket VPN ağı
    aynı IP aralığını kullanırsa
    routing problemleri yaşanabilir.

    Özel subnet belirlemeden önce
    mevcut ağları kontrol et.

---

## 19. Docker ve NAT

Bridge network üzerindeki
container'lar, varsayılan Docker
yapılandırmalarında NAT yardımıyla
dış ağlara erişebilir.

```text
Container Private IP
         |
     Docker Bridge
         |
      Host NAT
         |
       Internet
```

Container'ın dışarıya gönderdiği
trafikte kaynak IP adresi
host'un uygun ağ adresine
çevrilebilir.

Bu işlem IP Masquerading
olarak da adlandırılır.

Port Publishing işlemlerinde
de NAT ve ilgili ağ yönlendirme
mekanizmaları kullanılabilir.

Docker Desktop gibi ortamlarda
uygulama ayrıntıları farklı
olabilir.

---

## 20. Docker Compose Networking

Docker Compose, birden fazla
container'ın birlikte
yönetilmesini sağlar.

Varsayılan olarak Compose
projesine özel bir network
oluşturulur.

Servisler birbirlerine servis
isimleriyle erişebilir.

### Örnek compose.yaml

```yaml
services:
  backend:
    image: my-django-app
    ports:
      - "127.0.0.1:8000:8000"
    environment:
      DB_HOST: database
      DB_PORT: "5432"
      DB_NAME: appdb
      DB_USER: appuser
      DB_PASSWORD: ${DB_PASSWORD}

  database:
    image: postgres:16
    environment:
      POSTGRES_DB: appdb
      POSTGRES_USER: appuser
      POSTGRES_PASSWORD: ${DB_PASSWORD}
```

Backend, PostgreSQL'e
şu adresle erişebilir:

```text
database:5432
```

PostgreSQL portunu host
üzerinde yayınlamak gerekmez.

Bu örnek bir mimari şablondur.

Çalışması için gerçek Django
image'ı, veritabanı ayarları
ve parola yapılandırması gerekir.

---

## 21. Docker Compose Network Isolation

Farklı uygulama katmanları
ayrı network'lerde çalıştırılabilir.

```text
Frontend Network
       |
     Nginx
       |
     Backend
       |
Database Network
       |
   PostgreSQL
```

### Örnek compose.yaml

```yaml
services:
  nginx:
    image: nginx:alpine
    ports:
      - "127.0.0.1:8080:80"
    networks:
      - frontend

  backend:
    image: my-backend
    networks:
      - frontend
      - database-network

  database:
    image: postgres:16
    environment:
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    networks:
      - database-network

networks:
  frontend:
    driver: bridge

  database-network:
    driver: bridge
    internal: true
```

Bu mimaride:

- Nginx frontend ağına bağlıdır.
- Backend iki ağa da bağlıdır.
- PostgreSQL yalnızca database
  ağına bağlıdır.
- PostgreSQL portu host üzerinde
  yayınlanmamıştır.
- Database ağı harici bağlantılara
  karşı izole edilmiştir.

Nginx'in backend'e istek
iletmesi için ayrıca reverse
proxy yapılandırması gerekir.

!!! tip "Network Segmentation"
    Her container'ın her
    container'a erişebilmesi
    gerekmez.

---

## 22. Docker Network Security

Docker ortamında ağ güvenliği
için şu prensipler önemlidir:

- Gereksiz portları yayınlama.
- Uygulamaya özel network oluştur.
- Veritabanını internete açma.
- Container'ları ihtiyaçlarına
  göre farklı ağlara ayır.
- Gereksiz host networking kullanma.
- Parolaları kaynak kodda saklama.
- TLS kullanılması gereken
  bağlantıları koru.

### Güvensiz olabilecek örnek

```yaml
ports:
  - "5432:5432"
```

Bu yapı PostgreSQL portunu
varsayılan olarak host'un
tüm uygun adreslerinde
yayınlayabilir.

### Daha kontrollü yerel erişim

```yaml
ports:
  - "127.0.0.1:5432:5432"
```

Ancak yalnızca diğer
container'ların veritabanına
erişmesi gerekiyorsa port
yayınlamamak daha uygundur.

---

## 23. depends_on ve Health Check

Docker Compose içerisinde
depends_on, servislerin başlatılma
sırasını yönetebilir.

```yaml
depends_on:
  - database
```

Ancak veritabanı container'ının
başlatılmış olması, veritabanının
bağlantı kabul etmeye hazır
olduğu anlamına gelmez.

### Health Check örneği

```yaml
services:
  database:
    image: postgres:16
    environment:
      POSTGRES_USER: appuser
      POSTGRES_DB: appdb
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U appuser -d appdb"]
      interval: 5s
      timeout: 3s
      retries: 10

  backend:
    image: my-backend
    depends_on:
      database:
        condition: service_healthy
```

Bu yapı backend'in başlatılmasını
database health check sonucuna
bağlayabilir.

Uygulamanın daha sonra oluşabilecek
bağlantı kesintilerine karşı da
retry mekanizması bulunmalıdır.

---

## 24. Docker Networking Troubleshooting

### Senaryo 1

Container çalışıyor ancak
tarayıcıdan erişilemiyor.

Kontrol edilecekler:

- Container gerçekten çalışıyor mu?
- Port mapping doğru mu?
- Uygulama doğru portta mı?
- Uygulama 0.0.0.0 üzerinde
  dinliyor mu?
- Firewall bağlantıya izin veriyor mu?

```bash
docker ps
```

```bash
docker port web
```

```bash
docker logs web
```

```bash
docker inspect web
```

---

### Senaryo 2

Backend veritabanına bağlanamıyor.

Kontrol edilecekler:

- DB_HOST doğru mu?
- localhost yanlış mı kullanılmış?
- Container'lar aynı network'te mi?
- Database servisi çalışıyor mu?
- Database bağlantıya hazır mı?
- Kullanıcı adı ve parola doğru mu?

```bash
docker compose ps
```

```bash
docker compose logs database
```

```bash
docker network ls
```

```bash
docker network inspect NETWORK_NAME
```

NETWORK_NAME yerine gerçek
network adı yazılmalıdır.

---

### Senaryo 3

Container DNS çözümlemesi
başarısız oluyor.

```bash
docker exec backend cat /etc/resolv.conf
```

Container image'ında getent
bulunuyorsa:

```bash
docker exec backend getent hosts database
```

Kontrol edilecekler:

- Servis adı doğru mu?
- Ortak network var mı?
- Hedef container mevcut mu?
- DNS yapılandırması doğru mu?

---

### Senaryo 4

Port already allocated hatası.

Örnek hata:

```text
Bind for 0.0.0.0:8080 failed:
port is already allocated
```

Host üzerindeki 8080 portu
başka bir işlem veya container
tarafından kullanılıyor olabilir.

Docker container'larını kontrol et:

```bash
docker ps
```

Linux:

```bash
sudo ss -ltnp
```

Windows PowerShell:

```powershell
Get-NetTCPConnection -LocalPort 8080
```

Alternatif boş bir port kullan:

```bash
docker run -d --name web2 -p 8081:80 nginx
```

---

## 25. Mini Lab — Container İletişimi

### Amaç

İki container'ın özel bir
Docker ağı üzerinde isimleriyle
iletişim kurmasını öğrenmek.

Docker Desktop çalışıyor
olmalıdır.

### Adım 1 — Network oluştur

```bash
docker network create networking-lab
```

### Adım 2 — Nginx container oluştur

```bash
docker run -d --name lab-web --network networking-lab nginx:alpine
```

### Adım 3 — Test container oluştur

```bash
docker run --rm --network networking-lab alpine wget -qO- http://lab-web
```

Beklenen sonuç:

Nginx'in varsayılan HTML
sayfası terminalde görüntülenir.

Burada lab-web isimli container'a
IP adresi kullanmadan eriştik.

### Adım 4 — Network detaylarını incele

```bash
docker network inspect networking-lab
```

### Adım 5 — Host üzerinden erişimi düşün

Nginx container'ının portu
host üzerinde yayınlanmadı.

Bu nedenle localhost üzerinden
doğrudan erişim sağlamak için
ayrıca port yayınlama
yapılandırması gerekir.

### Adım 6 — Laboratuvarı temizle

```bash
docker rm -f lab-web
```

```bash
docker network rm networking-lab
```

!!! success "Lab kazanımları"
    User-defined bridge network.

    Container DNS.

    Container-to-container iletişim.

    Port yayınlamadan servis erişimi.

---

## 26. Mini Lab — Docker Compose ve DNS

### Amaç

Docker Compose servislerinin
birbirlerine servis isimleriyle
erişmesini test etmek.

### Proje yapısı

```text
docker-network-lab/
    compose.yaml
```

### compose.yaml

```yaml
services:
  web:
    image: nginx:alpine
    ports:
      - "127.0.0.1:8080:80"

  client:
    image: alpine
    command: ["sleep", "3600"]
```

### Adım 1 — Servisleri başlat

```bash
docker compose up -d
```

### Adım 2 — Servisleri kontrol et

```bash
docker compose ps
```

### Adım 3 — Container DNS test et

```bash
docker compose exec client nslookup web
```

### Adım 4 — HTTP bağlantısını test et

```bash
docker compose exec client wget -qO- http://web:80
```

### Adım 5 — Host üzerinden test et

Windows PowerShell:

```powershell
curl.exe http://localhost:8080
```

Linux:

```bash
curl http://localhost:8080
```

### Adım 6 — Farkı anla

Container içerisinden:

```text
http://web:80
```

Host makineden:

```text
http://localhost:8080
```

İki bağlantı da aynı Nginx
servisine ulaşır.

Ancak farklı ağ yolları
kullanılır.

### Adım 7 — Temizle

```bash
docker compose down
```

---

## 27. Sözlü Mülakat Soruları

??? question "Docker Networking nedir?"
    Container'ların birbirleriyle,
    host makineyle ve dış ağlarla
    iletişim kurmasını sağlayan
    ağ altyapısıdır.

??? question "Bridge Network nedir?"
    Aynı Docker host üzerindeki
    container'ların sanal ağ
    üzerinden iletişim kurmasını
    sağlayan ağ modelidir.

??? question "User-defined bridge avantajı nedir?"
    Uygulamaya özel ağ izolasyonu
    ve container isimleriyle
    otomatik DNS çözümleme sağlar.

??? question "Host Network nedir?"
    Linux Docker Engine üzerinde
    container'ın host ağ ortamını
    paylaşmasıdır.

??? question "None Network nedir?"
    Container'ın harici ağ
    bağlantısı olmadan çalışmasını
    sağlayan ağ modelidir.

??? question "Overlay Network nedir?"
    Farklı Docker host'ları
    üzerindeki container'ların
    ortak mantıksal ağ üzerinden
    iletişim kurmasını sağlayabilir.

??? question "docker run -p 8080:80 ne demektir?"
    Host üzerindeki 8080 portunun
    container içerisindeki 80
    portuna yönlendirilmesidir.

??? question "EXPOSE portu dışarıya açar mı?"
    Hayır. EXPOSE tek başına
    host üzerinde port yayınlamaz.

??? question "İki container aynı portta çalışabilir mi?"
    Evet. Ayrı ağ ortamlarında
    aynı container portunu
    kullanabilirler.

    Ancak aynı host IP ve port
    kombinasyonu iki kez
    yayınlanamaz.

??? question "Container içerisinde localhost neyi ifade eder?"
    Normal izole ağ modelinde
    container'ın kendi ağ
    ortamını ifade eder.

??? question "Django başka bir container'daki PostgreSQL'e nasıl bağlanır?"
    Ortak network üzerinde
    PostgreSQL servis adı ve
    5432 portu kullanılarak.

    Örnek: database:5432

??? question "Container IP adresini sabit yazmak neden önerilmez?"
    Container yeniden oluşturulunca
    IP adresi değişebilir.

    Servis isimleri daha esnek
    bir bağlantı sağlar.

??? question "Docker network listesini nasıl görüntülersin?"
    docker network ls

??? question "Bir network'ün detaylarını nasıl incelersin?"
    docker network inspect NETWORK_NAME

??? question "depends_on servisin hazır olduğunu garanti eder mi?"
    Basit depends_on kullanımı
    yalnızca başlatılma sırasını
    yönetir.

    Hazır olma durumunu beklemek
    için health check ve uygun
    condition kullanılabilir.

??? question "Container çalışıyor ama erişilemiyor. Ne yaparsın?"
    Container durumunu, logları,
    port mapping'i, uygulamanın
    bind adresini, network ve
    firewall yapılandırmasını
    kontrol ederim.

---

## Quick Reference — Hap Bilgiler

| Kavram | Görevi |
|---|---|
| Bridge | Aynı host üzerindeki sanal ağ |
| Host | Host ağ ortamını paylaşma |
| None | Harici ağ bağlantısı olmaması |
| Overlay | Farklı host'lar arasında ağ |
| Docker DNS | Container isim çözümleme |
| Port Mapping | Host ve container port eşleme |
| EXPOSE | Container port metadata bilgisi |
| Network Namespace | Ağ kaynaklarının izolasyonu |
| NAT | IP adresi çevirisi |
| Gateway | Diğer ağlara erişim noktası |
| localhost | Kendi ağ ortamı |
| 0.0.0.0 | Tüm yerel IPv4 arayüzlerinde dinleme |
| host.docker.internal | Container'dan host'a erişim adı |
| Health Check | Servis sağlık kontrolü |

| Komut | Görevi |
|---|---|
| docker network ls | Ağları listeleme |
| docker network create | Ağ oluşturma |
| docker network inspect | Ağ detayları |
| docker network connect | Container'ı ağa bağlama |
| docker network disconnect | Container'ı ağdan ayırma |
| docker network rm | Ağ silme |
| docker inspect | Container detayları |
| docker port | Port eşlemeleri |
| docker logs | Container logları |
| docker exec | Container içerisinde komut çalıştırma |
| docker compose ps | Servis durumları |
| docker compose logs | Servis logları |

!!! success "DevOps için mutlaka öğren"
    Bridge Network.

    User-defined Network.

    Docker DNS.

    Port Mapping.

    EXPOSE ve Port Publishing farkı.

    localhost ve 0.0.0.0 farkı.

    Docker Compose Networking.

    Network Isolation.

    Health Check.

    Docker Networking Troubleshooting.
