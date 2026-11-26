# Proxy & Load Balancer

## 1. Proxy nedir?

Proxy, istemci ile hedef sunucu
arasında aracılık yapan sistemdir.

İstemci ve sunucu arasındaki
iletişim proxy üzerinden
gerçekleştirilebilir.

```text
Client -> Proxy -> Server
```

Proxy kullanım amaçları:

- Güvenlik
- Erişim kontrolü
- Caching
- Trafik yönetimi
- İstek yönlendirme
- IP adreslerini gizleme

İki önemli proxy türü vardır:

- Forward Proxy
- Reverse Proxy

---

## 2. Forward Proxy nedir?

Forward Proxy, istemciler adına
hedef sunuculara istek gönderen
aracı sistemdir.

```text
Client
   |
   v
Forward Proxy
   |
   v
Internet
```

### Gerçek hayat örneği

Bir şirketin çalışanlarının
internet erişimi proxy üzerinden
gerçekleştiriliyor.

Şirket, proxy aracılığıyla:

- Belirli sitelere erişimi engelleyebilir.
- İnternet trafiğini kontrol edebilir.
- Erişim kayıtlarını tutabilir.
- İçerikleri cache üzerinde saklayabilir.

Hedef sunucu, ağ bağlantısının
kaynağı olarak proxy adresini
görebilir.

Ancak bu durum istemcinin tamamen
anonim olduğunu garanti etmez.

!!! tip "Akılda kalsın"
    Forward Proxy, istemci adına çalışır.

---

## 3. Reverse Proxy nedir?

Reverse Proxy, sunucuların önünde
bulunan ve istemcilerden gelen
istekleri uygun backend sunucusuna
ileten aracı sistemdir.

```text
Client
   |
   v
Reverse Proxy
   |
   v
Backend Server
```

Kullanıcı doğrudan backend
sunucusuyla iletişim kurmak yerine
reverse proxy üzerinden erişebilir.

### Reverse Proxy kullanım amaçları

- Backend sunucularını doğrudan
  dış erişime açmamak.
- HTTPS ve TLS yönetimi.
- Load Balancing.
- Caching.
- Rate Limiting.
- URL ve domain bazlı yönlendirme.
- Merkezi trafik yönetimi.

### Yaygın Reverse Proxy araçları

- Nginx
- HAProxy
- Traefik
- Caddy
- Envoy

!!! success "DevOps için önemli"
    Reverse Proxy mantığını mutlaka
    uygulamalı olarak öğren.

---

## 4. Forward Proxy ve Reverse Proxy farkı

| Forward Proxy | Reverse Proxy |
|---|---|
| İstemci adına çalışır | Sunucular adına çalışır |
| İstemcilerin önündedir | Sunucuların önündedir |
| Dışarıya giden istekleri yönetir | Gelen istekleri yönetir |
| İstemci erişimini kontrol edebilir | Backend erişimini yönetebilir |
| Kurumsal internet erişimi | Web uygulaması yayınlama |

!!! tip "Ezberleme yöntemi"
    Forward Proxy = Client tarafı.

    Reverse Proxy = Server tarafı.

---

## 5. Nginx nedir?

Nginx, yüksek performanslı bir
web server ve reverse proxy
yazılımıdır.

Nginx farklı amaçlarla
kullanılabilir:

- Web Server
- Reverse Proxy
- Load Balancer
- TLS Termination
- Static File Serving
- Caching
- Rate Limiting

### Ubuntu üzerinde kurulum

```bash
sudo apt update
sudo apt install nginx
```

### Servis durumunu kontrol etme

```bash
systemctl status nginx
```

### Yapılandırmayı test etme

```bash
sudo nginx -t
```

### Yapılandırmayı yeniden yükleme

```bash
sudo systemctl reload nginx
```

### Önemli dosya ve klasörler

| Dosya / Klasör | Görevi |
|---|---|
| /etc/nginx/nginx.conf | Ana yapılandırma |
| /etc/nginx/conf.d/ | Ek yapılandırmalar |
| /etc/nginx/sites-available/ | Site yapılandırmaları |
| /etc/nginx/sites-enabled/ | Etkin site yapılandırmaları |
| /var/log/nginx/access.log | Erişim kayıtları |
| /var/log/nginx/error.log | Hata kayıtları |

Dosya yapısı işletim sistemine
ve kurulum yöntemine göre değişebilir.

sites-available ve sites-enabled
özellikle Debian ve Ubuntu
kurulumlarında yaygındır.

---

## 6. Django ve Reverse Proxy

Bir Django uygulamasının
production ortamında çalıştığını
düşünelim.

Uygulama Gunicorn üzerinden
8000 portunda çalışıyor.

```text
User
   |
   v
Nginx :443
   |
   v
Gunicorn :8000
   |
   v
Django Application
   |
   v
PostgreSQL :5432
```

### Bileşenlerin görevleri

| Bileşen | Görevi |
|---|---|
| Nginx | Gelen HTTP/HTTPS isteklerini yönetir |
| Gunicorn | Python WSGI uygulamasını çalıştırır |
| Django | Uygulama mantığını gerçekleştirir |
| PostgreSQL | Verileri saklar |

Kullanıcı doğrudan Gunicorn'un
8000 portuna erişmek zorunda değildir.

Nginx, gelen istekleri Gunicorn'a
iletebilir.

!!! warning "Production ortamı"
    Django runserver geliştirme
    amaçlıdır.

    Production ortamında uygun
    bir WSGI veya ASGI sunucusu
    kullanılmalıdır.

---

## 7. Nginx Reverse Proxy yapılandırması

Örnek Nginx yapılandırması:

```nginx
server {
    listen 80;
    server_name example.com;

    location / {
        proxy_pass http://127.0.0.1:8000;

        proxy_set_header Host $host;

        proxy_set_header X-Real-IP
                         $remote_addr;

        proxy_set_header X-Forwarded-For
                         $proxy_add_x_forwarded_for;

        proxy_set_header X-Forwarded-Proto
                         $scheme;
    }
}
```

### Yapılandırmanın anlamı

| Direktif | Görevi |
|---|---|
| listen | Dinlenecek port |
| server_name | İlgili domain adı |
| location | İstek yoluna göre işlem |
| proxy_pass | İsteğin iletileceği backend |
| proxy_set_header | Backend'e gönderilen header bilgileri |

Kullanıcı example.com adresine
istek gönderdiğinde Nginx,
isteği yerel 8000 portundaki
uygulamaya iletir.

Bu örnek yalnızca HTTP
yapılandırmasıdır.

Production ortamında HTTPS,
uygulama güvenliği ve gerekli
domain yapılandırmaları ayrıca
yapılmalıdır.

---

## 8. Proxy Headers

Reverse Proxy kullanıldığında
backend sunucusu doğrudan
istemci yerine proxy ile
iletişim kurabilir.

Bu nedenle bazı HTTP header
bilgileri backend'e iletilir.

### X-Real-IP

Proxy'nin gördüğü istemci
IP adresini iletebilir.

### X-Forwarded-For

İstemci ve aradaki proxy
adresleri hakkında bilgi
taşıyabilir.

### X-Forwarded-Proto

İsteğin HTTP veya HTTPS
üzerinden geldiğini belirtmek
için kullanılabilir.

### Host

İsteğin hedef host bilgisini
backend'e iletmek için
kullanılabilir.

!!! warning "Güvenlik"
    Forwarded header bilgileri
    istemci tarafından da
    gönderilebilir.

    Backend yalnızca güvenilir
    proxy'lerden gelen ve uygun
    şekilde işlenen header
    bilgilerine güvenmelidir.

---

## 9. Load Balancer nedir?

Load Balancer (Yük Dengeleyici),
gelen ağ trafiğini birden fazla
sunucu veya uygulama instance'ı
arasında dağıtan sistemdir.

```text
              Client
                 |
                 v
           Load Balancer
           /     |     \
          v      v      v
       Server1 Server2 Server3
```

### Kullanım amaçları

- Trafiği dağıtmak.
- Tek sunucunun aşırı yüklenmesini
  önlemeye yardımcı olmak.
- High Availability sağlamak.
- Ölçeklenebilirliği desteklemek.
- Sağlıksız sunuculara trafik
  gönderilmesini önlemek.

### Gerçek hayat örneği

Bir e-ticaret sitesine aynı anda
binlerce kullanıcı erişiyor.

Tüm istekleri tek bir sunucunun
karşılaması performans sorunlarına
neden olabilir.

Load Balancer, istekleri uygun
sunucular arasında dağıtabilir.

---

## 10. Reverse Proxy ve Load Balancer farkı

| Reverse Proxy | Load Balancer |
|---|---|
| Gelen istekleri backend'e iletir | Trafiği birden fazla hedefe dağıtır |
| Tek backend ile çalışabilir | Genellikle birden fazla hedef vardır |
| TLS yönetimi yapabilir | Yük dağıtımı yapar |
| URL bazlı yönlendirme yapabilir | Sağlıklı hedefleri seçebilir |

Bu iki kavram birbirini dışlamaz.

Nginx aynı anda hem Reverse Proxy
hem de Load Balancer olarak
kullanılabilir.

!!! tip "Mülakat bilgisi"
    Her reverse proxy'nin yük
    dengelemesi yapması gerekmez.

    Bir Layer 7 load balancer
    reverse proxy olarak da
    çalışabilir.

---

## 11. Load Balancing algoritmaları

### Round Robin

İstekler sırayla sunuculara
dağıtılır.

```text
Request 1 -> Server A
Request 2 -> Server B
Request 3 -> Server C
Request 4 -> Server A
```

Basit ve yaygın bir yöntemdir.

### Weighted Round Robin

Sunuculara farklı ağırlıklar
verilir.

```text
Server A: Weight 3
Server B: Weight 1
```

Server A, Server B'ye göre
daha fazla istek alabilir.

Farklı kapasitelere sahip
sunucularda kullanılabilir.

### Least Connections

Aktif bağlantı sayısı daha az
olan uygun sunucu tercih edilir.

Uzun süreli bağlantıların
bulunduğu sistemlerde
faydalı olabilir.

### IP Hash

İstemci IP adresine dayalı
bir seçim mekanizmasıdır.

Aynı istemcinin aynı backend'e
yönlendirilmesine yardımcı olabilir.

Backend değişiklikleri ve NAT
gibi durumlar sonucu etkileyebilir.

| Algoritma | Çalışma mantığı |
|---|---|
| Round Robin | Sırayla dağıtır |
| Weighted Round Robin | Ağırlığa göre dağıtır |
| Least Connections | Daha az aktif bağlantısı olanı seçer |
| IP Hash | IP bilgisine göre seçim yapar |

---

## 12. Layer 4 ve Layer 7 Load Balancer

### Layer 4 Load Balancer

Transport Layer seviyesinde
çalışır.

TCP ve UDP trafiğini IP,
port ve bağlantı bilgilerine
göre yönlendirebilir.

HTTP içeriğini incelemesi
gerekmez.

### Layer 7 Load Balancer

Application Layer seviyesinde
çalışır.

HTTP isteklerini anlayabilir.

Şu bilgilere göre yönlendirme
yapabilir:

- URL path
- Domain / Host
- HTTP headers
- Cookies

### Gerçek DevOps senaryosu

```text
example.com/api/
        |
        v
Backend API

example.com/images/
        |
        v
Image Service
```

Layer 7 Load Balancer,
isteğin URL yoluna göre farklı
servislere yönlendirme yapabilir.

| Layer 4 | Layer 7 |
|---|---|
| Transport Layer | Application Layer |
| TCP / UDP | HTTP / HTTPS gibi protokoller |
| IP ve port bazlı | İçerik ve URL bazlı |
| HTTP içeriğini bilmesi gerekmez | HTTP bilgilerini değerlendirebilir |
| AWS NLB | AWS ALB |

---

## 13. Nginx Load Balancer yapılandırması

```nginx
upstream backend_servers {
    server 10.0.0.11:8000;
    server 10.0.0.12:8000;
    server 10.0.0.13:8000;
}

server {
    listen 80;

    location / {
        proxy_pass http://backend_servers;
    }
}
```

### upstream nedir?

Nginx içerisinde backend
sunucularından oluşan bir
grubu tanımlamak için
kullanılabilir.

Varsayılan olarak Round Robin
yük dağıtımı kullanılır.

### Least Connections örneği

```nginx
upstream backend_servers {
    least_conn;

    server 10.0.0.11:8000;
    server 10.0.0.12:8000;
}
```

### Weighted Round Robin örneği

```nginx
upstream backend_servers {
    server 10.0.0.11:8000 weight=3;
    server 10.0.0.12:8000 weight=1;
}
```

Bu örnekte ilk sunucuya daha
yüksek trafik ağırlığı verilmiştir.

---

## 14. Health Check nedir?

Health Check, bir servisin
trafik almaya uygun durumda
olup olmadığını kontrol etmek
için yapılan testtir.

### Gerçek hayat örneği

```text
Server A -> Healthy
Server B -> Unhealthy
Server C -> Healthy
```

Load Balancer, uygun sağlık
kontrolü mekanizmasıyla Server B'yi
trafik dağıtımından çıkarabilir.

### Health Check Endpoint

Bir uygulama sağlık durumunu
göstermek için özel bir HTTP
endpoint sağlayabilir.

```text
GET /health
```

Örnek cevap:

```json
{
    "status": "healthy"
}
```

HTTP Status Code:

```text
200 OK
```

### Active Health Check

Load Balancer belirli aralıklarla
backend sunucularına test
istekleri gönderir.

### Passive Health Check

Gerçek trafik sırasında oluşan
bağlantı hataları ve başarısız
istekler değerlendirilir.

Nginx Open Source temel olarak
passive health check mekanizmaları
sağlar.

Nginx Plus ve diğer bazı load
balancer çözümleri active health
check özellikleri de sunar.

!!! tip "DevOps bağlantısı"
    Kubernetes Readiness Probe,
    uygulamanın trafik almaya
    hazır olup olmadığını
    değerlendirmek için kullanılır.

---

## 15. High Availability ve Single Point of Failure

### High Availability (HA)

Bir sistemin bileşen arızalarına
rağmen hizmet vermeye devam
edebilmesini hedefleyen
mimari yaklaşımdır.

### Single Point of Failure (SPOF)

Arızalandığında tüm sistemin
çalışmasını durdurabilecek
tek bir bileşendir.

### Örnek

```text
Client -> Single Server
```

Sunucu arızalanırsa uygulama
erişilemez hale gelebilir.

Alternatif:

```text
Client
   |
Load Balancer
   |
   +-- Server A
   +-- Server B
   +-- Server C
```

Bir backend sunucusu arızalansa
bile diğer sağlıklı sunucular
hizmet vermeye devam edebilir.

Ancak tek bir Load Balancer da
Single Point of Failure olabilir.

Load Balancer katmanının da
yüksek erişilebilirliği
sağlanmalıdır.

---

## 16. Vertical ve Horizontal Scaling

### Vertical Scaling

Mevcut sunucunun kaynaklarının
artırılmasıdır.

```text
2 CPU / 4 GB RAM
        |
        v
8 CPU / 16 GB RAM
```

Scale Up olarak da adlandırılır.

### Horizontal Scaling

Sisteme yeni sunucular veya
uygulama instance'ları eklenmesidir.

```text
1 Server -> 3 Servers
```

Scale Out olarak da adlandırılır.

| Vertical Scaling | Horizontal Scaling |
|---|---|
| Sunucu güçlendirilir | Sunucu sayısı artırılır |
| Scale Up | Scale Out |
| Donanım sınırları bulunur | Dağıtık mimari gerektirebilir |

!!! success "DevOps bağlantısı"
    Docker, Kubernetes, Auto Scaling
    ve Load Balancer sistemleri
    horizontal scaling yaklaşımında
    önemli rol oynar.

---

## 17. Sticky Sessions

Sticky Session, bir istemcinin
isteklerinin mümkün olduğunca
aynı backend sunucusuna
yönlendirilmesidir.

Session Affinity olarak da
adlandırılır.

### Neden kullanılır?

Bir uygulama kullanıcı oturumunu
yalnızca kendi sunucusunun
belleğinde saklıyor olabilir.

Kullanıcının başka bir sunucuya
yönlendirilmesi durumunda oturum
bilgisi kaybolabilir.

### Alternatif yaklaşım

Session bilgilerinin ortak
bir veri deposunda saklanması.

Örneğin:

```text
Server A ----\
Server B ----- Redis
Server C ----/
```

Bu sayede farklı backend
sunucuları ortak oturum
bilgilerine erişebilir.

!!! tip "DevOps yaklaşımı"
    Uygulamanın stateless olması
    veya oturum bilgilerinin ortak
    bir depoda tutulması horizontal
    scaling işlemini kolaylaştırabilir.

---

## 18. TLS Termination

TLS Termination, istemciden
gelen TLS bağlantısının proxy
veya load balancer üzerinde
sonlandırılmasıdır.

```text
Client
   |
   | HTTPS
   v
Load Balancer
   |
   | HTTP veya HTTPS
   v
Backend Server
```

### Avantajları

- Sertifika yönetimini merkezileştirir.
- Backend sunucularının TLS
  işlem yükünü azaltabilir.
- HTTP içeriğine göre yönlendirme
  yapılmasını kolaylaştırabilir.

### TLS Passthrough

Şifreli trafik TLS bağlantısı
sonlandırılmadan backend'e
iletilir.

### TLS Re-encryption

İstemcinin TLS bağlantısı proxy
üzerinde sonlandırılır.

Proxy ile backend arasında yeni
bir TLS bağlantısı oluşturulur.

!!! warning "Güvenlik"
    Proxy ile backend arasındaki
    trafik HTTP ise bu bölümde
    TLS şifrelemesi bulunmaz.

    Güvenlik gereksinimlerine göre
    backend bağlantıları da TLS
    ile korunmalıdır.

---

## 19. Path-Based ve Host-Based Routing

### Path-Based Routing

URL yoluna göre farklı
servislere yönlendirme yapılır.

```text
example.com/api/   -> API Service
example.com/blog/  -> Blog Service
example.com/media/ -> Media Service
```

Nginx örneği:

```nginx
server {
    listen 80;

    location /api/ {
        proxy_pass http://api:8000;
    }

    location /blog/ {
        proxy_pass http://blog:8000;
    }
}
```

Bu örnekte ilgili servis
isimlerinin DNS üzerinden
çözümlenebilmesi gerekir.

### Host-Based Routing

Domain veya subdomain bilgisine
göre yönlendirme yapılır.

```text
api.example.com  -> API Server
blog.example.com -> Blog Server
```

Bu yöntem mikroservis
mimarilerinde yaygın olarak
kullanılabilir.

---

## 20. Caching nedir?

Caching, sık kullanılan
verilerin geçici olarak
saklanmasıdır.

Reverse Proxy bazı cevapları
cache üzerinde saklayarak
backend'e gönderilen istek
sayısını azaltabilir.

### Avantajları

- Daha hızlı cevap süresi.
- Backend yükünün azalması.
- Ağ trafiğinin azalması.

!!! warning "Güvenlik"
    Kullanıcıya özel veya hassas
    veriler yanlış yapılandırılmış
    ortak cache üzerinde
    saklanmamalıdır.

---

## 21. Rate Limiting nedir?

Rate Limiting, belirli bir
süre içerisinde kabul edilen
istek sayısını sınırlandırır.

Örneğin:

```text
Maximum: 10 requests/second
```

Kullanım amaçları:

- API kaynaklarını korumak.
- Aşırı istekleri sınırlandırmak.
- Brute force riskini azaltmak.
- Hizmetin erişilebilirliğini
  korumaya yardımcı olmak.

HTTP 429 Too Many Requests,
istek sınırının aşıldığını
belirtmek için kullanılabilir.

Rate Limiting tek başına
eksiksiz DDoS koruması değildir.

---

## 22. AWS Load Balancer türleri

AWS Elastic Load Balancing
farklı yük dengeleme
seçenekleri sunar.

### Application Load Balancer (ALB)

- Layer 7 seviyesinde çalışır.
- HTTP ve HTTPS trafiğini yönetir.
- Path-based routing destekler.
- Host-based routing destekler.
- Web uygulamalarında yaygındır.

### Network Load Balancer (NLB)

- Layer 4 seviyesinde çalışır.
- TCP, UDP ve TLS listener
  seçenekleri bulunur.
- Ağ bağlantıları seviyesinde
  trafik dağıtımı yapar.

### Gateway Load Balancer (GWLB)

Firewall gibi sanal ağ güvenliği
bileşenlerinin ölçeklenebilir
şekilde kullanılmasına yardımcı olur.

| Tür | Kullanım |
|---|---|
| ALB | Web uygulamaları ve HTTP API |
| NLB | Transport seviyesinde trafik |
| GWLB | Ağ güvenliği bileşenleri |

!!! note "Çalışma önceliği"
    Başlangıç seviyesinde ALB
    ve NLB farkını öğrenmek
    yeterlidir.

    AWS kaynakları ücret
    oluşturabilir.

---

## 23. Kubernetes ve Load Balancing

Kubernetes içerisinde Service,
uygun Pod'lara ağ erişimi
sağlayan bir mekanizmadır.

### Service türleri

| Tür | Görevi |
|---|---|
| ClusterIP | Cluster içi erişim |
| NodePort | Node portu üzerinden erişim |
| LoadBalancer | Harici load balancer entegrasyonu |

LoadBalancer türünün harici
yük dengeleyici oluşturabilmesi
için uygun altyapı desteği gerekir.

### Ingress

HTTP ve HTTPS trafiğinin
Kubernetes Service'lerine
yönlendirilmesi için kurallar
tanımlamayı sağlar.

Ingress kurallarının uygulanması
için bir Ingress Controller
gereklidir.

```text
Internet
   |
   v
Ingress Controller
   |
   +-- API Service
   |       |
   |       +-- API Pods
   |
   +-- Web Service
           |
           +-- Web Pods
```

Gateway API de Kubernetes
trafik yönetiminde kullanılan
daha gelişmiş bir yaklaşımdır.

---

## 24. Önemli HTTP hata kodları

| Kod | Anlamı |
|---|---|
| 200 | OK |
| 301 | Moved Permanently |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 429 | Too Many Requests |
| 500 | Internal Server Error |
| 502 | Bad Gateway |
| 503 | Service Unavailable |
| 504 | Gateway Timeout |

### 502 Bad Gateway

Proxy, upstream sunucusundan
geçerli bir cevap alamadığında
oluşabilir.

Olası nedenler:

- Backend servisi çalışmıyor.
- Yanlış upstream portu.
- Bağlantı reddediliyor.
- Backend bağlantıyı kapatıyor.
- Geçersiz upstream cevabı.

### 503 Service Unavailable

Servisin geçici olarak istek
karşılayamadığını belirtir.

Olası nedenler:

- Bakım çalışması.
- Aşırı yük.
- Sağlıklı hedef bulunmaması.

### 504 Gateway Timeout

Proxy veya gateway, upstream
sunucusundan zamanında cevap
alamadığında oluşabilir.

Olası nedenler:

- Backend çok yavaş.
- Ağ bağlantısı problemi.
- Veritabanı sorguları yavaş.
- Timeout yapılandırması.

!!! tip "Mülakat bilgisi"
    502: Geçerli upstream cevabı
    alınamadı.

    503: Servis şu anda
    kullanılabilir değil.

    504: Upstream zamanında
    cevap vermedi.

---

## 25. Nginx Troubleshooting

### Senaryo

Kullanıcı web sitesine erişiyor
ancak 502 Bad Gateway hatası
alıyor.

### Adım 1 — Nginx durumunu kontrol et

```bash
systemctl status nginx
```

### Adım 2 — Yapılandırmayı test et

```bash
sudo nginx -t
```

### Adım 3 — Backend portunu kontrol et

```bash
sudo ss -ltnp
```

### Adım 4 — Backend'e doğrudan istek gönder

```bash
curl -v http://127.0.0.1:8000
```

### Adım 5 — Nginx loglarını incele

```bash
sudo tail -n 50 /var/log/nginx/error.log
```

```bash
sudo tail -n 50 /var/log/nginx/access.log
```

### Adım 6 — Backend loglarını incele

Gunicorn bir systemd servisi
olarak yapılandırılmışsa:

```bash
sudo journalctl -u gunicorn -n 50
```

Docker kullanılıyorsa:

```bash
docker logs --tail 50 backend
```

### Adım 7 — Ağ yapılandırmasını incele

- Backend IP adresi doğru mu?
- Backend portu doğru mu?
- DNS çözümlemesi çalışıyor mu?
- Firewall bağlantıya izin veriyor mu?
- Container'lar aynı ağda mı?

!!! success "DevOps yaklaşımı"
    Hatayı çözmek için önce
    isteğin hangi bileşende
    başarısız olduğunu belirle.

---

## 26. Mini Lab — Docker ile Nginx Load Balancer

### Amaç

İki farklı backend container'ı
oluşturmak ve Nginx ile
istekleri bu container'lar
arasında dağıtmak.

Docker Desktop çalışıyor
olmalıdır.

### Proje yapısı

```text
proxy-lab/
    compose.yaml
    nginx.conf
    server-a/
        index.html
    server-b/
        index.html
```

### Adım 1 — Server A içeriği

server-a/index.html:

```html
<h1>Response from Server A</h1>
```

### Adım 2 — Server B içeriği

server-b/index.html:

```html
<h1>Response from Server B</h1>
```

### Adım 3 — Nginx yapılandırması

nginx.conf:

```nginx
events {}

http {
    upstream backend_servers {
        server server-a:80;
        server server-b:80;
    }

    server {
        listen 80;

        location / {
            proxy_pass http://backend_servers;
        }
    }
}
```

### Adım 4 — Docker Compose

compose.yaml:

```yaml
services:
  server-a:
    image: nginx:alpine
    volumes:
      - ./server-a/index.html:/usr/share/nginx/html/index.html:ro

  server-b:
    image: nginx:alpine
    volumes:
      - ./server-b/index.html:/usr/share/nginx/html/index.html:ro

  load-balancer:
    image: nginx:alpine
    ports:
      - "127.0.0.1:8080:80"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
    depends_on:
      - server-a
      - server-b
```

Backend container'larının
portları host üzerinde
yayınlanmamıştır.

Yalnızca Load Balancer
host üzerinden erişilebilir.

### Adım 5 — Sistemi başlat

```bash
docker compose up -d
```

### Adım 6 — Container durumunu kontrol et

```bash
docker compose ps
```

### Adım 7 — İstek gönder

Windows PowerShell:

```powershell
1..6 | ForEach-Object {
    curl.exe -s http://localhost:8080
}
```

Linux:

```bash
for i in {1..6}; do
    curl -s http://localhost:8080
done
```

Beklenen örnek çıktı:

```text
<h1>Response from Server A</h1>
<h1>Response from Server B</h1>
<h1>Response from Server A</h1>
<h1>Response from Server B</h1>
```

İsteklerin tam sırası başlangıç
durumu ve worker yapılandırması
gibi etkenlere göre değişebilir.

### Adım 8 — Bir backend'i durdur

```bash
docker compose stop server-a
```

Tekrar istek gönder.

```bash
curl http://localhost:8080
```

Nginx, passive health check ve
upstream hata yönetimi sayesinde
uygun koşullarda diğer backend'e
istek gönderebilir.

### Adım 9 — Logları incele

```bash
docker compose logs load-balancer
```

### Adım 10 — Laboratuvarı temizle

```bash
docker compose down
```

!!! success "Lab kazanımları"
    Docker Compose.

    Reverse Proxy.

    Nginx yapılandırması.

    Round Robin Load Balancing.

    Container DNS.

    Network Isolation.

    Backend arızası testi.

    Log analizi.

---

## 27. Sözlü Mülakat Soruları

??? question "Proxy nedir?"
    İstemci ve hedef sunucu
    arasında aracılık yapan
    sistemdir.

??? question "Forward Proxy nedir?"
    İstemciler adına hedef
    sunuculara istek gönderen
    aracı sistemdir.

??? question "Reverse Proxy nedir?"
    Sunucuların önünde bulunan
    ve gelen istekleri uygun
    backend'e ileten sistemdir.

??? question "Nginx nedir?"
    Web server, reverse proxy
    ve load balancer olarak
    kullanılabilen yazılımdır.

??? question "Load Balancer nedir?"
    Gelen trafiği birden fazla
    uygun sunucu veya uygulama
    instance'ı arasında dağıtır.

??? question "Round Robin nedir?"
    İsteklerin sunuculara
    sırayla dağıtılmasıdır.

??? question "Least Connections nedir?"
    Aktif bağlantı sayısı daha
    az olan uygun sunucunun
    tercih edilmesidir.

??? question "Layer 4 ve Layer 7 farkı nedir?"
    Layer 4 transport seviyesinde
    IP, port ve bağlantı bilgilerini
    kullanır.

    Layer 7 uygulama seviyesinde
    HTTP bilgilerine göre
    yönlendirme yapabilir.

??? question "Health Check nedir?"
    Bir servisin trafik almaya
    uygun durumda olup olmadığını
    değerlendiren kontroldür.

??? question "High Availability nedir?"
    Bileşen arızalarına rağmen
    sistemin erişilebilirliğini
    korumayı hedefleyen yaklaşımdır.

??? question "Horizontal Scaling nedir?"
    Sisteme yeni sunucular veya
    uygulama instance'ları
    eklenmesidir.

??? question "TLS Termination nedir?"
    TLS bağlantısının proxy
    veya load balancer üzerinde
    sonlandırılmasıdır.

??? question "Sticky Session nedir?"
    Bir istemcinin isteklerinin
    mümkün olduğunca aynı backend'e
    yönlendirilmesidir.

??? question "502 Bad Gateway hatası neden oluşur?"
    Proxy'nin upstream sunucusundan
    geçerli cevap alamaması
    nedeniyle oluşabilir.

??? question "504 Gateway Timeout nedir?"
    Upstream sunucusunun zamanında
    cevap vermemesi durumunda
    oluşabilir.

??? question "AWS ALB ve NLB farkı nedir?"
    ALB Layer 7 seviyesinde,
    NLB Layer 4 seviyesinde
    trafik yönetimi sağlar.

??? question "Nginx yapılandırmasını nasıl test edersin?"
    sudo nginx -t komutuyla.

??? question "Nginx loglarını nerede bulursun?"
    Yaygın Linux kurulumlarında:

    /var/log/nginx/access.log

    /var/log/nginx/error.log

---

## Quick Reference — Hap Bilgiler

| Kavram | Görevi |
|---|---|
| Forward Proxy | İstemci adına aracılık |
| Reverse Proxy | Sunucu adına aracılık |
| Nginx | Web server ve proxy |
| Load Balancer | Trafik dağıtımı |
| Round Robin | Sırayla dağıtım |
| Least Connections | Bağlantı sayısına göre dağıtım |
| Health Check | Servis sağlık kontrolü |
| Layer 4 | Transport seviyesinde dağıtım |
| Layer 7 | Application seviyesinde dağıtım |
| High Availability | Yüksek erişilebilirlik |
| SPOF | Tek hata noktası |
| Horizontal Scaling | Instance sayısını artırma |
| Vertical Scaling | Instance kaynaklarını artırma |
| Sticky Session | Backend oturum bağlılığı |
| TLS Termination | TLS bağlantısını sonlandırma |
| Rate Limiting | İstek sayısını sınırlandırma |
| ALB | AWS Layer 7 Load Balancer |
| NLB | AWS Layer 4 Load Balancer |
| Ingress | Kubernetes HTTP/HTTPS routing |

| Komut | Görevi |
|---|---|
| nginx -t | Yapılandırma testi |
| systemctl status nginx | Servis durumu |
| systemctl reload nginx | Yapılandırmayı yeniden yükleme |
| curl -v URL | HTTP bağlantı analizi |
| ss -ltnp | Dinlenen TCP portları |
| docker compose ps | Container durumları |
| docker compose logs | Container logları |
| docker compose up -d | Servisleri başlatma |
| docker compose down | Servisleri kaldırma |

!!! success "DevOps için mutlaka öğren"
    Forward ve Reverse Proxy farkı.

    Nginx yapılandırması.

    Load Balancing algoritmaları.

    Layer 4 ve Layer 7 farkı.

    Health Check.

    High Availability.

    Horizontal Scaling.

    TLS Termination.

    HTTP 502, 503 ve 504 hataları.

    Docker ile Load Balancer kurulumu.
