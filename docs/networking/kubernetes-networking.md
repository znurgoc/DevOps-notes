# Kubernetes Networking

## 1. Kubernetes nedir?

Kubernetes (K8s), container
tabanlı uygulamaların dağıtımını,
ölçeklendirilmesini ve yönetimini
otomatikleştiren bir container
orchestration platformudur.

Kubernetes ile:

- Container yönetimi.
- Automatic Scaling.
- Load Balancing.
- Service Discovery.
- Self-Healing.
- Deployment.
- Network Management.

işlemleri gerçekleştirilebilir.

Kubernetes'in kısaltması K8s'tir.

---

## 2. Docker ve Kubernetes farkı

| Docker | Kubernetes |
|---|---|
| Container oluşturma ve çalıştırma | Container tabanlı uygulamaları yönetme |
| Image oluşturma | Deployment yönetimi |
| Container Networking | Cluster Networking |
| Docker Compose | Deployment ve Service |
| Container seviyesinde yönetim | Cluster seviyesinde yönetim |

Docker ve Kubernetes birbirinin
doğrudan alternatifi değildir.

Kubernetes, containerd ve CRI-O
gibi uyumlu container runtime'ları
kullanabilir.

Docker ile oluşturulan uyumlu
container image'ları Kubernetes
ortamında çalıştırılabilir.

---

## 3. Kubernetes Cluster nedir?

Cluster, Kubernetes tarafından
yönetilen makinelerden oluşan
sistemdir.

İki temel bileşeni vardır:

- Control Plane
- Worker Node

```text
Kubernetes Cluster
|
|-- Control Plane
|
|-- Worker Node 1
|     |-- Pod A
|     |-- Pod B
|
|-- Worker Node 2
      |-- Pod C
      |-- Pod D
```

### Control Plane

Cluster'ın yönetiminden,
planlamasından ve istenen
durumun korunmasından sorumludur.

### Worker Node

Uygulamaların Pod'lar içerisinde
çalıştırıldığı fiziksel veya
sanal makinedir.

---

## 4. Pod nedir?

Pod, Kubernetes içerisinde
dağıtılabilen en küçük çalışma
birimidir.

Bir Pod içerisinde bir veya
birden fazla container bulunabilir.

```text
Pod
|
|-- Application Container
|-- Sidecar Container
```

Aynı Pod içerisindeki
container'lar ağ ortamını
paylaşır.

Bu nedenle:

- Aynı Pod IP adresini kullanırlar.
- Aynı port alanını paylaşırlar.
- localhost üzerinden birbirlerine
  erişebilirler.

### Örnek

```text
Pod IP: 10.244.1.5

Application: Port 8000
Sidecar: Port 9000
```

Application container,
sidecar container'a şu adresle
erişebilir:

```text
localhost:9000
```

!!! warning "Docker ile farkı"
    Ayrı Docker container'ları
    normal bridge ağında kendi
    ağ ortamlarına sahiptir.

    Aynı Kubernetes Pod'u
    içerisindeki container'lar
    ağ ortamını paylaşır.

---

## 5. Kubernetes Network Model

Kubernetes ağ modelinde temel
beklentiler şunlardır:

- Her Pod kendi IP adresine
  sahip olur.
- Pod'lar uygun ağ politikaları
  kapsamında birbirleriyle
  iletişim kurabilir.
- Pod'lar farklı node'larda
  olsalar bile birbirlerine
  erişebilir.
- Pod-to-Pod iletişiminde
  NAT yapılması gerekmez.

```text
Worker Node 1       Worker Node 2
     |                    |
   Pod A                Pod B
10.244.1.5          10.244.2.8
     |                    |
     +---- Pod Network ---+
```

Bu iletişimin sağlanmasında
CNI eklentileri önemli rol oynar.

---

## 6. Kubernetes iletişim türleri

Kubernetes Networking içerisinde
dört temel iletişim türü bulunur.

| İletişim | Açıklama |
|---|---|
| Container-to-Container | Aynı Pod içerisindeki iletişim |
| Pod-to-Pod | Farklı Pod'lar arasındaki iletişim |
| Pod-to-Service | Pod'un bir Service'e erişmesi |
| External-to-Service | Cluster dışından uygulamaya erişim |

!!! tip "DevOps için önemli"
    Bir bağlantı problemi yaşandığında
    önce hangi iletişim türünde
    problem olduğunu belirle.

---

## 7. CNI nedir?

CNI (Container Network Interface),
container ağ bağlantılarının
yapılandırılmasına yönelik
standart bir arayüzdür.

Kubernetes ortamında CNI
eklentileri Pod ağının
oluşturulmasına yardımcı olur.

### Yaygın CNI çözümleri

- Calico
- Cilium
- Flannel
- Antrea

CNI çözümleri kullanılan
teknolojiye göre şu görevleri
gerçekleştirebilir:

- Pod IP adresi atama.
- Network Interface oluşturma.
- Pod-to-Pod iletişimi.
- Routing.
- Network Policy uygulama.

Her CNI çözümü aynı özellikleri
desteklemek zorunda değildir.

### Cilium ve eBPF

Cilium, eBPF teknolojisinden
yararlanarak networking,
güvenlik ve gözlemlenebilirlik
özellikleri sunabilir.

!!! note "Çalışma önceliği"
    Başlangıçta CNI'ın ne işe
    yaradığını bilmek yeterlidir.

    eBPF, VXLAN ve BGP gibi
    ileri seviye konulara
    daha sonra çalışılabilir.

---

## 8. Pod IP adresleri neden doğrudan kullanılmaz?

Pod'lar kalıcı değildir.

Bir Pod silindiğinde veya yeniden
oluşturulduğunda IP adresi
değişebilir.

```text
Old Pod: 10.244.1.5

New Pod: 10.244.2.9
```

Bir uygulama doğrudan eski
Pod IP adresini kullanıyorsa
bağlantı başarısız olabilir.

Bu problemi çözmek için
Kubernetes Service kullanılır.

---

## 9. Kubernetes Service nedir?

Service, bir veya birden fazla
Pod'a kararlı bir ağ erişim
noktası sağlayan Kubernetes
kaynağıdır.

```text
Client
   |
   v
Service
   |
   +-- Pod A
   +-- Pod B
   +-- Pod C
```

Pod IP adresleri değişse bile
Service üzerinden uygulamaya
erişilmeye devam edilebilir.

Service kullanım amaçları:

- Service Discovery.
- Kararlı ağ erişimi.
- Trafik dağıtımı.
- Uygulamalar arası iletişim.
- Pod IP değişikliklerini yönetme.

!!! success "DevOps için çok önemli"
    Uygulamalar arasında bağlantı
    kurarken değişebilen Pod IP
    adresleri yerine Service
    isimlerini kullan.

---

## 10. Labels ve Selectors

Kubernetes Service, hangi
Pod'lara trafik göndereceğini
genellikle label ve selector
bilgileriyle belirler.

### Pod Label

```yaml
labels:
  app: backend
```

### Service Selector

```yaml
selector:
  app: backend
```

Service, selector ile eşleşen
Pod'ları hedef olarak kullanabilir.

```text
Service Selector: app=backend
            |
            +-- Pod A: app=backend
            +-- Pod B: app=backend

                Pod C: app=database
                (Eşleşmez)
```

!!! warning "Sık yapılan hata"
    Service selector ile Pod
    label bilgileri eşleşmiyorsa
    Service'in uygun hedefi
    bulunmayabilir.

---

## 11. Kubernetes Service türleri

| Service Type | Kullanım amacı |
|---|---|
| ClusterIP | Cluster içi erişim |
| NodePort | Node IP ve port üzerinden erişim |
| LoadBalancer | Harici yük dengeleyici entegrasyonu |
| ExternalName | Harici DNS adına yönlendirme |

Başlangıç seviyesinde en önemli
Service türleri:

- ClusterIP
- NodePort
- LoadBalancer

---

## 12. ClusterIP

ClusterIP, Kubernetes Service
için varsayılan Service türüdür.

Uygulamaya cluster içerisinden
erişilmesini sağlar.

```text
Frontend Pod
      |
      v
Backend Service
ClusterIP: 10.96.0.20
      |
      +-- Backend Pod A
      +-- Backend Pod B
```

### Örnek Service

```yaml
apiVersion: v1
kind: Service
metadata:
  name: backend-service
spec:
  type: ClusterIP
  selector:
    app: backend
  ports:
    - port: 80
      targetPort: 8000
```

Burada:

- Service adı: backend-service
- Service portu: 80
- Pod uygulama portu: 8000

Cluster içerisindeki uygun
bir Pod şu adresle erişebilir:

```text
http://backend-service:80
```

ClusterIP, normal koşullarda
cluster dışından doğrudan
erişilebilir değildir.

### Kullanım alanları

- Backend API.
- PostgreSQL.
- Redis.
- Internal Microservices.

---

## 13. NodePort

NodePort, bir Service'e node
üzerindeki belirli bir port
aracılığıyla erişim sağlar.

Varsayılan NodePort aralığı:

```text
30000 - 32767
```

Bu aralık cluster
yapılandırmasına göre
değiştirilebilir.

### Örnek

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
      targetPort: 80
      nodePort: 30080
```

İstek yolu:

```text
Client
   |
Node IP:30080
   |
Service:80
   |
Pod:80
```

Örnek erişim adresi:

```text
http://192.168.1.10:30080
```

Node IP adresinin erişilebilir
olması ve ağ güvenlik
kurallarının bağlantıya izin
vermesi gerekir.

!!! note "Production ortamı"
    Web uygulamalarını doğrudan
    NodePort ile yayınlamak
    yerine çoğu mimaride
    LoadBalancer, Ingress veya
    Gateway çözümleri tercih edilir.

---

## 14. LoadBalancer Service

LoadBalancer türü, uygun altyapı
desteğiyle Service için harici
bir yük dengeleyici
oluşturulmasını sağlayabilir.

```text
Internet
   |
External Load Balancer
   |
Kubernetes Service
   |
   +-- Pod A
   +-- Pod B
   +-- Pod C
```

### Örnek

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-service
spec:
  type: LoadBalancer
  selector:
    app: web
  ports:
    - port: 80
      targetPort: 80
```

Cloud ortamlarında uygun
entegrasyonlar sayesinde
harici load balancer
oluşturulabilir.

Örnek ortamlar:

- AWS EKS
- Azure AKS
- Google GKE

Yerel veya bare-metal cluster
ortamlarında ek çözümler
gerekebilir.

Örneğin MetalLB.

!!! warning "Önemli"
    LoadBalancer Service
    oluşturmak her ortamda
    otomatik olarak harici
    IP adresi alınacağını
    garanti etmez.

    Cloud ortamlarında maliyet
    oluşturabilir.

---

## 15. ExternalName Service

ExternalName, bir Kubernetes
Service adını başka bir
DNS adına eşlemek için
kullanılabilir.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: external-api
spec:
  type: ExternalName
  externalName: api.example.com
```

DNS üzerinden CNAME benzeri
bir yönlendirme sağlanır.

Diğer Service türleri gibi
Pod'lara trafik dağıtmaz.

---

## 16. port, targetPort ve nodePort farkı

Kubernetes Networking içerisinde
en çok karıştırılan kavramlardan
biridir.

```yaml
ports:
  - port: 80
    targetPort: 8000
    nodePort: 30080
```

| Alan | Görevi |
|---|---|
| port | Service'in sunduğu port |
| targetPort | Pod içerisindeki hedef uygulama portu |
| nodePort | Node üzerinden erişim portu |

İstek yolu:

```text
Node:30080
    |
Service:80
    |
Pod:8000
```

### Docker ile karşılaştırma

Docker:

```text
-p 8080:80
```

Kubernetes:

```text
nodePort -> port -> targetPort
```

İki sistemin port yönlendirme
mantıkları benzer amaçlara
hizmet edebilir ancak aynı
mekanizma değildir.

---

## 17. Deployment ve Service farkı

Deployment, uygulamanın istenen
sayıda Pod ile çalıştırılmasını
ve güncellenmesini yönetir.

Service ise bu Pod'lara
ağ üzerinden erişim sağlar.

```text
Deployment
   |
   +-- Pod A
   +-- Pod B
   +-- Pod C

Service
   |
   +-- Pod A
   +-- Pod B
   +-- Pod C
```

| Deployment | Service |
|---|---|
| Pod yönetimi | Ağ erişimi |
| Replica sayısı | Trafik dağıtımı |
| Rolling Update | Service Discovery |
| Uygulama yaşam döngüsü | Kararlı erişim noktası |

---

## 18. EndpointSlice nedir?

EndpointSlice, bir Service'in
ağ hedefleri hakkında bilgi
tutan Kubernetes kaynağıdır.

Service selector ile eşleşen
Pod'ların IP adresleri ve
hazır olma durumları gibi
bilgileri içerebilir.

### Kontrol komutu

```bash
kubectl get endpointslices
```

Belirli bir Service için:

```bash
kubectl get endpointslices -l kubernetes.io/service-name=backend-service
```

Service'e erişilemiyorsa
EndpointSlice kaynaklarının
incelenmesi önemlidir.

!!! tip "Troubleshooting"
    Service var ancak uygun
    endpoint bulunmuyorsa
    Pod durumunu, readiness
    kontrolünü ve selector
    bilgilerini incele.

---

## 19. kube-proxy nedir?

kube-proxy, Kubernetes
node'larında Service ağ
kurallarının uygulanmasına
yardımcı olan bileşendir.

Service adresine gelen
trafiğin uygun backend
hedeflerine ulaşmasını
sağlayan mekanizmalarda
rol oynar.

Kullanılan altyapıya göre
iptables veya nftables gibi
Linux ağ mekanizmalarından
yararlanabilir.

Bazı CNI çözümleri kube-proxy
yerine alternatif Service
trafik yönetimi sağlayabilir.

!!! note "Çalışma önceliği"
    Şimdilik kube-proxy'nin
    Service trafiğindeki
    görevini bilmek yeterlidir.

---

## 20. Kubernetes DNS ve CoreDNS

Kubernetes ortamında
Service Discovery için
DNS kullanılır.

CoreDNS, Kubernetes
cluster'larında yaygın
olarak kullanılan DNS
çözümüdür.

### Örnek servisler

```text
backend-service
database-service
redis-service
```

Backend uygulaması PostgreSQL'e
şu adresle bağlanabilir:

```text
database-service:5432
```

Aynı namespace içerisinde
kısa Service adı kullanılabilir.

### DNS kayıt yapısı

```text
service-name.namespace.svc.cluster.local
```

Örnek:

```text
database-service.default.svc.cluster.local
```

cluster.local yaygın varsayılan
cluster domain'idir ancak
değiştirilebilir.

!!! success "DevOps için önemli"
    Docker Compose servis isimleri
    ile Kubernetes Service DNS
    mantığı benzer amaçlara
    hizmet eder.

---

## 21. Namespace nedir?

Namespace, Kubernetes
kaynaklarının mantıksal olarak
gruplandırılmasını sağlar.

Örneğin:

```text
Cluster
|
|-- development
|-- testing
|-- production
```

Farklı namespace'lerde
aynı isimde Service
oluşturulabilir.

### Namespace listeleme

```bash
kubectl get namespaces
```

### Namespace içerisindeki Pod'lar

```bash
kubectl get pods -n production
```

### Farklı namespace'e erişim

Development namespace'indeki
bir Pod, production namespace
içerisindeki API Service'e
şu isimle erişebilir:

```text
api-service.production
```

Ağ politikalarının bağlantıya
izin vermesi gerekir.

!!! warning "Güvenlik"
    Namespace tek başına
    ağ izolasyonu sağlamaz.

    Ağ erişimini sınırlandırmak
    için Network Policy gibi
    mekanizmalar kullanılmalıdır.

---

## 22. Ingress nedir?

Ingress, cluster dışından gelen
HTTP ve HTTPS trafiğinin
Kubernetes Service'lerine
yönlendirilmesi için kurallar
tanımlayan Kubernetes kaynağıdır.

```text
Internet
   |
Ingress Controller
   |
   +-- Frontend Service
   |
   +-- Backend Service
```

### Kullanım amaçları

- Domain bazlı yönlendirme.
- URL path bazlı yönlendirme.
- HTTPS yönetimi.
- Merkezi HTTP trafik yönetimi.
- Reverse Proxy.

### Örnek

```text
example.com/      -> frontend-service

example.com/api/  -> backend-service
```

Bu yapı sayesinde farklı
uygulamalar tek bir giriş
noktası üzerinden sunulabilir.

---

## 23. Ingress ve Ingress Controller farkı

Ingress, trafik yönlendirme
kurallarını tanımlar.

Ingress Controller, bu
kuralları uygulayan
yazılımdır.

| Ingress | Ingress Controller |
|---|---|
| Kubernetes kaynağı | Çalışan yazılım |
| Routing kuralları | Kuralları uygulama |
| YAML ile tanımlanır | Cluster'da çalıştırılır |

Örnek controller çözümleri:

- Traefik
- HAProxy Kubernetes Ingress Controller
- Contour

!!! warning "Önemli"
    Yalnızca Ingress YAML
    dosyası oluşturmak yeterli
    değildir.

    Uyumlu bir Ingress Controller
    kurulmuş ve yapılandırılmış
    olmalıdır.

---

## 24. Ingress YAML örneği

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: application-ingress
spec:
  ingressClassName: traefik
  rules:
    - host: example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: frontend-service
                port:
                  number: 80

          - path: /api
            pathType: Prefix
            backend:
              service:
                name: backend-service
                port:
                  number: 80
```

Bu örnekte:

- example.com/ frontend'e gider.
- example.com/api backend'e gider.

ingressClassName değeri
cluster'daki gerçek IngressClass
ile eşleşmelidir.

İlgili Service'lerin mevcut
olması gerekir.

Bu örnek URL path bilgisini
otomatik olarak silmez.

Backend'in /api yolunu
karşılayabilmesi veya uygun
rewrite yapılandırmasının
yapılması gerekir.

---

## 25. Gateway API nedir?

Gateway API, Kubernetes
ortamında trafik yönetimi
için geliştirilmiş bir API
kaynakları ailesidir.

Ingress'e göre daha esnek
ve ayrıntılı trafik
yönlendirme özellikleri
sunmayı hedefler.

Temel kaynaklarından bazıları:

- GatewayClass
- Gateway
- HTTPRoute
- GRPCRoute

```text
Client
   |
Gateway
   |
HTTPRoute
   |
Service
   |
Pods
```

Gateway API'nin çalışması
için uygun bir controller
ve gerekli API kaynakları
bulunmalıdır.

!!! note "Çalışma önceliği"
    Önce Service ve Ingress
    mantığını öğren.

    Daha sonra Gateway API
    üzerinde uygulamalı çalış.

---

## 26. Network Policy nedir?

Network Policy, Pod'lar
arasındaki ağ erişiminin
kontrol edilmesini sağlayan
Kubernetes kaynağıdır.

Şu sorulara cevap verebilir:

- Hangi Pod hangi Pod'a erişebilir?
- Hangi portlara izin verilir?
- Hangi namespace'lerden erişilebilir?
- Pod dışarıya bağlantı kurabilir mi?

### Ingress Traffic

Pod'a gelen ağ trafiğidir.

### Egress Traffic

Pod'dan çıkan ağ trafiğidir.

```text
Ingress -> Pod -> Egress
```

Network Policy'nin uygulanması
için kullanılan ağ çözümünün
bu özelliği desteklemesi gerekir.

!!! warning "Önemli"
    Network Policy içerisindeki
    ingress terimi ile Kubernetes
    Ingress kaynağı aynı şey değildir.

---

## 27. Network Policy örneği

Bir PostgreSQL Pod'una yalnızca
backend Pod'larının erişmesini
istediğimizi düşünelim.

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

Bu politika, seçilen database
Pod'larının gelen trafiğini
sınırlandırır.

Aynı namespace içerisindeki
app=backend etiketli Pod'ların
5432 TCP portuna erişmesine
izin verir.

Diğer politikalar ek izinler
sağlayabilir.

```text
Backend  -> Database :5432  ALLOW

Frontend -> Database :5432  DENY
```

Bu örnekte başka izin veren
politika olmadığı varsayılmıştır.

---

## 28. Default Deny Network Policy

Bir namespace içerisindeki
tüm Pod'lara gelen trafiği
varsayılan olarak sınırlandırmak
için kullanılabilir.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-ingress
spec:
  podSelector: {}
  policyTypes:
    - Ingress
```

Gerekli bağlantılar daha sonra
ayrı Network Policy kaynakları
ile açıkça tanımlanabilir.

!!! warning "Production ortamı"
    Default Deny politikaları
    uygulama iletişimini kesebilir.

    Gerekli bağlantılar
    belirlenmeden uygulanmamalıdır.

    Egress trafiği de
    sınırlandırılıyorsa DNS
    erişimi unutulmamalıdır.

---

## 29. Kubernetes Health Probes

Kubernetes, container'ların
sağlık ve hazır olma
durumlarını değerlendirmek
için probe mekanizmaları sunar.

### Liveness Probe

Container'ın sağlıklı şekilde
çalışıp çalışmadığını kontrol eder.

Tekrarlanan başarısızlıklar
container'ın yeniden
başlatılmasına neden olabilir.

### Readiness Probe

Pod'un trafik almaya hazır
olup olmadığını kontrol eder.

Hazır olmayan Pod normal
Service trafiğinin hedefi
olmaktan çıkarılabilir.

### Startup Probe

Yavaş başlayan uygulamaların
başlatılma sürecini kontrol eder.

Başarılı olana kadar liveness
ve readiness kontrollerinin
başlamasını engeller.

| Probe | Temel görevi |
|---|---|
| Liveness | Uygulama sağlıklı mı? |
| Readiness | Trafik almaya hazır mı? |
| Startup | Uygulama başladı mı? |

---

## 30. Readiness Probe örneği

```yaml
readinessProbe:
  httpGet:
    path: /health
    port: 8000
  initialDelaySeconds: 5
  periodSeconds: 10
```

Kubernetes belirli aralıklarla
uygulamanın /health adresini
kontrol edebilir.

Uygulamanın ilgili endpoint'i
gerçekten sağlaması gerekir.

!!! tip "Load Balancer bağlantısı"
    Readiness Probe, hazır
    olmayan uygulamalara trafik
    gönderilmesini önlemeye
    yardımcı olur.

---

## 31. kubectl port-forward

Port Forward, yerel makineden
bir Kubernetes Pod'una veya
Service üzerinden seçilen
bir Pod'a geçici erişim
sağlamak için kullanılabilir.

```bash
kubectl port-forward service/web-service 8080:80
```

Yerel erişim:

```text
http://localhost:8080
```

Pod üzerinden erişim:

```bash
kubectl port-forward pod/POD_NAME 8080:80
```

Kullanım alanları:

- Development.
- Debugging.
- Geçici servis erişimi.
- Uygulama testi.

!!! warning "Önemli"
    Port Forward kalıcı bir
    production yayınlama
    yöntemi değildir.

---

## 32. Kubernetes Networking komutları

### Node'ları görüntüleme

```bash
kubectl get nodes -o wide
```

### Pod IP adreslerini görüntüleme

```bash
kubectl get pods -o wide
```

### Service listesini görüntüleme

```bash
kubectl get svc
```

### Tüm namespace'lerdeki Service'ler

```bash
kubectl get svc -A
```

### Service detaylarını inceleme

```bash
kubectl describe svc web-service
```

### Pod detaylarını inceleme

```bash
kubectl describe pod POD_NAME
```

### Pod loglarını inceleme

```bash
kubectl logs POD_NAME
```

### Container içerisinde komut çalıştırma

```bash
kubectl exec -it POD_NAME -- sh
```

### Ingress kaynaklarını görüntüleme

```bash
kubectl get ingress
```

### Network Policy kaynaklarını görüntüleme

```bash
kubectl get networkpolicy
```

### EndpointSlice kaynaklarını görüntüleme

```bash
kubectl get endpointslices
```

### Cluster olaylarını inceleme

```bash
kubectl get events --sort-by=.metadata.creationTimestamp
```

---

## 33. Kubernetes Networking Troubleshooting

### Senaryo 1 — Service'e erişilemiyor

İlk olarak Pod durumunu kontrol et.

```bash
kubectl get pods -o wide
```

Service durumunu incele.

```bash
kubectl get svc
```

Service selector bilgisini kontrol et.

```bash
kubectl describe svc backend-service
```

Pod label bilgilerini görüntüle.

```bash
kubectl get pods --show-labels
```

EndpointSlice kaynaklarını incele.

```bash
kubectl get endpointslices -l kubernetes.io/service-name=backend-service
```

Kontrol edilecekler:

- Pod çalışıyor mu?
- Pod Ready durumda mı?
- Selector ve label eşleşiyor mu?
- targetPort doğru mu?
- Network Policy bağlantıya
  izin veriyor mu?

---

### Senaryo 2 — DNS çözümlemesi çalışmıyor

Geçici bir test Pod'u oluştur.

```bash
kubectl run dns-test --rm -it --restart=Never --image=busybox:1.36 -- sh
```

Pod içerisinde:

```bash
nslookup kubernetes.default
```

Uygulama Service'ini test et.

```bash
nslookup backend-service
```

DNS yapılandırmasını incele.

```bash
cat /etc/resolv.conf
```

CoreDNS Pod'larını kontrol et.

```bash
kubectl get pods -n kube-system -l k8s-app=kube-dns
```

Bu label yaygın Kubernetes
kurulumlarında kullanılır.

Cluster dağıtımına göre
değişiklik gösterebilir.

---

### Senaryo 3 — Ingress çalışmıyor

```bash
kubectl get ingress
```

```bash
kubectl describe ingress application-ingress
```

```bash
kubectl get ingressclass
```

Kontrol edilecekler:

- Ingress Controller çalışıyor mu?
- IngressClass doğru mu?
- Domain doğru IP adresine
  çözümleniyor mu?
- Service mevcut mu?
- Service'in uygun endpoint'i
  bulunuyor mu?
- TLS sertifikası doğru mu?
- Path yönlendirmesi doğru mu?

---

### Senaryo 4 — LoadBalancer EXTERNAL-IP Pending

```bash
kubectl get svc
```

Örnek çıktı:

```text
NAME    TYPE           EXTERNAL-IP
web     LoadBalancer   <pending>
```

Olası nedenler:

- Cloud Load Balancer
  entegrasyonu bulunmuyor.
- Yerel cluster kullanılıyor.
- Altyapı yetkilendirmesi hatalı.
- Load Balancer oluşturma
  işlemi henüz tamamlanmadı.
- Cloud kaynak limitleri aşıldı.

Yerel ortamlarda geçici test
için port-forward kullanılabilir.

---

## 34. Mini Lab — Kubernetes Deployment ve Service

### Amaç

Bir Nginx uygulamasını iki
Pod ile çalıştırmak ve
ClusterIP Service üzerinden
erişim sağlamak.

### Gereksinimler

- Docker Desktop Kubernetes,
  Minikube veya kind gibi
  çalışan bir Kubernetes cluster.
- kubectl.

Öncelikle bağlantıyı kontrol et.

```bash
kubectl get nodes
```

### Adım 1 — Dosya oluştur

```text
kubernetes-lab/
    web.yaml
```

### web.yaml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-deployment
spec:
  replicas: 2
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
        - name: nginx
          image: nginx:alpine
          ports:
            - containerPort: 80
          readinessProbe:
            httpGet:
              path: /
              port: 80
            periodSeconds: 5

---

apiVersion: v1
kind: Service
metadata:
  name: web-service
spec:
  type: ClusterIP
  selector:
    app: web
  ports:
    - port: 80
      targetPort: 80
```

### Adım 2 — Kaynakları oluştur

```bash
kubectl apply -f web.yaml
```

### Adım 3 — Deployment durumunu kontrol et

```bash
kubectl rollout status deployment/web-deployment
```

### Adım 4 — Pod IP adreslerini incele

```bash
kubectl get pods -o wide
```

### Adım 5 — Service'i incele

```bash
kubectl get svc web-service
```

### Adım 6 — EndpointSlice incele

```bash
kubectl get endpointslices -l kubernetes.io/service-name=web-service
```

### Adım 7 — Yerel makineden eriş

```bash
kubectl port-forward service/web-service 8080:80
```

Tarayıcıdan:

```text
http://localhost:8080
```

Beklenen sonuç:

Nginx varsayılan web sayfası.

Port-forward komutu çalışırken
terminal açık kalmalıdır.

### Adım 8 — Cluster içinden erişim

Yeni bir terminal aç.

```bash
kubectl run network-test --rm -it --restart=Never --image=busybox:1.36 -- sh
```

Test Pod'u içerisinde:

```bash
nslookup web-service
```

```bash
wget -qO- http://web-service
```

Beklenen sonuç:

Service DNS adı çözümlenir
ve Nginx HTML cevabı alınır.

Test Pod'undan çık.

```bash
exit
```

### Adım 9 — Horizontal Scaling

```bash
kubectl scale deployment web-deployment --replicas=3
```

```bash
kubectl get pods -o wide
```

EndpointSlice kaynaklarını
tekrar incele.

```bash
kubectl get endpointslices -l kubernetes.io/service-name=web-service
```

Yeni Pod hazır olduğunda
Service'in uygun hedefleri
arasına eklenebilir.

### Adım 10 — Self-Healing testi

```bash
kubectl get pods
```

Deployment'a ait bir Pod'un
gerçek adını kullan.

```bash
kubectl delete pod POD_NAME
```

```bash
kubectl get pods -w
```

Deployment, istenen replica
sayısını korumak için yeni
Pod oluşturabilir.

Yeni Pod'un IP adresi
değişebilir ancak Service
adı aynı kalır.

Port-forward seçilen Pod
silinirse kesilebilir.

Bu durumda komutu yeniden
başlatmak gerekebilir.

### Adım 11 — Laboratuvarı temizle

Port-forward ve watch
komutlarını Ctrl+C ile durdur.

```bash
kubectl delete -f web.yaml
```

!!! success "Lab kazanımları"
    Deployment.

    Pod Networking.

    ClusterIP Service.

    Labels ve Selectors.

    CoreDNS.

    Service Discovery.

    EndpointSlice.

    Port Forward.

    Horizontal Scaling.

    Self-Healing.

---

## 35. Sözlü Mülakat Soruları

??? question "Kubernetes nedir?"
    Container tabanlı uygulamaların
    dağıtımını, ölçeklendirilmesini
    ve yönetimini otomatikleştiren
    orchestration platformudur.

??? question "Pod nedir?"
    Kubernetes içerisinde
    dağıtılabilen en küçük
    çalışma birimidir.

??? question "Aynı Pod içerisindeki container'lar nasıl iletişim kurar?"
    Ağ ortamını paylaştıkları
    için localhost ve ilgili
    port üzerinden iletişim
    kurabilirler.

??? question "CNI nedir?"
    Container ağ bağlantılarının
    yapılandırılması için
    kullanılan standart arayüzdür.

??? question "Kubernetes Service nedir?"
    Pod'lara kararlı ağ erişimi
    sağlayan Kubernetes kaynağıdır.

??? question "Pod IP adresini neden doğrudan kullanmayız?"
    Pod yeniden oluşturulduğunda
    IP adresi değişebilir.

??? question "ClusterIP nedir?"
    Cluster içerisinden erişim
    sağlayan varsayılan Service
    türüdür.

??? question "NodePort nedir?"
    Node IP adresi ve belirli
    bir port üzerinden Service'e
    erişim sağlayan Service türüdür.

??? question "LoadBalancer Service nedir?"
    Uygun altyapı desteğiyle
    harici load balancer
    entegrasyonu sağlayan
    Service türüdür.

??? question "port ve targetPort farkı nedir?"
    port, Service'in sunduğu
    porttur.

    targetPort, Pod içerisindeki
    hedef uygulama portudur.

??? question "CoreDNS nedir?"
    Kubernetes ortamında DNS
    çözümlemesi ve Service
    Discovery sağlayan yaygın
    DNS çözümüdür.

??? question "Ingress nedir?"
    HTTP ve HTTPS trafiğinin
    Kubernetes Service'lerine
    yönlendirilmesi için
    kurallar tanımlayan kaynaktır.

??? question "Ingress Controller nedir?"
    Ingress kurallarını uygulayan
    çalışan yazılımdır.

??? question "Network Policy nedir?"
    Pod'ların gelen ve çıkan
    ağ trafiğini kontrol etmek
    için kullanılan kaynaktır.

??? question "Namespace tek başına ağ izolasyonu sağlar mı?"
    Hayır. Ağ izolasyonu için
    uygun Network Policy veya
    başka güvenlik mekanizmaları
    gerekir.

??? question "Readiness ve Liveness Probe farkı nedir?"
    Readiness, uygulamanın
    trafik almaya hazır olup
    olmadığını kontrol eder.

    Liveness, container'ın
    sağlıklı çalışıp çalışmadığını
    değerlendirir.

??? question "Service var ama uygulamaya erişilemiyor. Ne yaparsın?"
    Pod durumunu, readiness
    kontrolünü, Service selector,
    EndpointSlice, targetPort,
    DNS ve Network Policy
    bilgilerini kontrol ederim.

??? question "Pod silinirse Service IP adresi değişir mi?"
    Yalnızca Pod'un silinmesi
    normal koşullarda Service
    IP adresini değiştirmez.

??? question "kubectl port-forward ne işe yarar?"
    Yerel makineden Kubernetes
    uygulamasına geçici erişim
    sağlar.

---

## Quick Reference — Hap Bilgiler

| Kavram | Görevi |
|---|---|
| Cluster | Kubernetes çalışma ortamı |
| Node | Fiziksel veya sanal makine |
| Pod | En küçük dağıtım birimi |
| Deployment | Pod yaşam döngüsü yönetimi |
| Replica | Uygulama kopyası |
| CNI | Container ağ yapılandırma arayüzü |
| Service | Kararlı ağ erişim noktası |
| ClusterIP | Cluster içi erişim |
| NodePort | Node portu üzerinden erişim |
| LoadBalancer | Harici yük dengeleyici entegrasyonu |
| ExternalName | Harici DNS adı eşlemesi |
| CoreDNS | DNS ve Service Discovery |
| Namespace | Kaynakların mantıksal gruplandırılması |
| Label | Kaynak etiketi |
| Selector | Kaynak seçme mekanizması |
| EndpointSlice | Service hedef bilgileri |
| kube-proxy | Service ağ kuralları |
| Ingress | HTTP/HTTPS routing kuralları |
| Ingress Controller | Ingress kurallarını uygulama |
| Gateway API | Gelişmiş trafik yönetimi |
| Network Policy | Pod ağ erişim kontrolü |
| Readiness Probe | Trafik almaya hazır olma kontrolü |
| Liveness Probe | Container sağlık kontrolü |
| Port Forward | Geçici yerel erişim |

| Komut | Görevi |
|---|---|
| kubectl get nodes | Node listesi |
| kubectl get pods -o wide | Pod ve IP bilgileri |
| kubectl get svc | Service listesi |
| kubectl describe svc | Service detayları |
| kubectl get endpointslices | Service hedefleri |
| kubectl get ingress | Ingress listesi |
| kubectl get networkpolicy | Ağ politikaları |
| kubectl logs | Container logları |
| kubectl exec | Container içinde komut |
| kubectl port-forward | Geçici yerel erişim |
| kubectl apply -f | Kaynak oluşturma veya güncelleme |
| kubectl delete -f | Tanımlanan kaynakları silme |

!!! success "DevOps için mutlaka öğren"
    Pod Networking.

    Service Discovery.

    ClusterIP, NodePort ve LoadBalancer.

    port, targetPort ve nodePort.

    Labels ve Selectors.

    CoreDNS.

    Ingress ve Ingress Controller.

    Network Policy.

    Readiness ve Liveness Probe.

    Kubernetes Networking Troubleshooting.
