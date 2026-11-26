# Routing & NAT

## 1. Routing nedir?

Routing (yönlendirme), ağ paketlerinin
kaynak cihazdan hedef ağa ulaşabilmesi
için uygun yolun belirlenmesi işlemidir.

Bu işlem router veya yönlendirme
yapabilen diğer cihazlar tarafından
gerçekleştirilir.

### Gerçek hayat örneği

İstanbul'dan Ankara'ya gitmek
istediğimizi düşünelim.

Navigasyon uygulaması hedefe ulaşmak
için hangi yolları kullanacağımızı
belirler.

Routing de ağ paketleri için benzer
bir görevi yerine getirir.

```text
Client
   |
   v
Router
   |
   v
Internet
   |
   v
Destination Server
```

!!! tip "Akılda kalsın"
    Routing, paketin hedef ağa
    hangi yoldan ulaşacağını belirler.

---

## 2. Router nedir?

Router, farklı IP ağları arasında
paketlerin yönlendirilmesini sağlayan
ağ cihazıdır.

Router, hedef IP adresini ve routing
table bilgilerini kullanarak paketin
hangi arayüzden veya sonraki
yönlendiriciye gönderileceğini belirler.

### Switch ve Router farkı

| Switch | Router |
|---|---|
| Genellikle aynı yerel ağda çalışır | Farklı ağları birbirine bağlar |
| MAC adreslerini kullanır | IP adreslerini kullanır |
| Genellikle Layer 2 | Layer 3 |

Layer 3 switch gibi cihazlar
routing işlemi de yapabilir.

---

## 3. Default Gateway nedir?

Default Gateway, cihazın doğrudan
ulaşamadığı ağlara paket göndermek
için kullandığı varsayılan çıkış
noktasıdır.

### Gerçek hayat örneği

Bilgisayarımızın ağ bilgileri:

```text
IP Address:      192.168.1.20
Subnet Mask:     255.255.255.0
Default Gateway: 192.168.1.1
```

Bilgisayarımız 192.168.1.30 adresine
ulaşmak istediğinde aynı yerel ağ
üzerinden doğrudan iletişim kurabilir.

Ancak 8.8.8.8 adresine ulaşmak
istediğinde, daha özel bir route
yoksa paketi default gateway'e
gönderir.

```text
Computer
192.168.1.20
      |
      v
Default Gateway
192.168.1.1
      |
      v
Internet
```

!!! warning "Önemli"
    Default gateway yanlış
    yapılandırılırsa cihaz yerel
    ağdaki cihazlarla iletişim
    kurabilir ancak diğer ağlara
    ulaşamayabilir.

---

## 4. Routing Table nedir?

Routing Table, bir cihazın ağ
paketlerini hangi yoldan göndereceğini
belirlemek için kullandığı tablodur.

Linux üzerinde routing table
görüntülemek için:

```bash
ip route
```

Örnek çıktı:

```text
default via 192.168.1.1 dev eth0

192.168.1.0/24 dev eth0
proto kernel scope link
src 192.168.1.20
```

### Çıktının anlamı

| İfade | Anlamı |
|---|---|
| default | Varsayılan route |
| via | Sonraki yönlendiricinin adresi |
| dev eth0 | Kullanılacak ağ arayüzü |
| 192.168.1.0/24 | Doğrudan bağlı ağ |
| src | Tercih edilen kaynak IP |

### Windows üzerinde

```powershell
route print
```

Default gateway bilgisi için:

```powershell
ipconfig
```

---

## 5. Default Route nedir?

Daha özel bir yönlendirme kaydı
bulunmadığında kullanılan route'tur.

IPv4 için:

```text
0.0.0.0/0
```

IPv6 için:

```text
::/0
```

### Örnek

```text
0.0.0.0/0 via 192.168.1.1
```

Daha özel bir route bulunmadığında
paket 192.168.1.1 adresindeki
gateway'e gönderilir.

!!! tip "DevOps bağlantısı"
    AWS VPC route table
    yapılandırmalarında 0.0.0.0/0
    ifadesiyle sık karşılaşılır.

---

## 6. Longest Prefix Match

Routing table içerisinde bir hedefe
uyan birden fazla route bulunabilir.

Router, normal yönlendirme seçiminde
hedef IP adresine uyan en uzun
prefix'e sahip route'u tercih eder.

### Örnek

```text
0.0.0.0/0       via Gateway A
10.0.0.0/8      via Gateway B
10.1.0.0/16     via Gateway C
10.1.2.0/24     via Gateway D
```

Hedef IP:

```text
10.1.2.50
```

Seçilecek route:

```text
10.1.2.0/24 via Gateway D
```

Çünkü /24 diğer eşleşmelerden
daha spesifik bir ağ tanımıdır.

!!! tip "Akılda kalsın"
    Daha uzun prefix, daha spesifik
    bir hedef ağ anlamına gelir.

---

## 7. Static Routing ve Dynamic Routing

### Static Routing

Yönlendirme kayıtlarının yönetici
tarafından manuel olarak
tanımlanmasıdır.

Linux örneği:

```bash
sudo ip route add 10.20.0.0/16 \
via 192.168.1.1
```

Bu komut, uygun ağ yapılandırması
bulunduğunda 10.20.0.0/16 ağına
giden paketleri belirtilen
gateway'e yönlendirir.

### Dynamic Routing

Router'ların routing protokolleri
aracılığıyla ağ bilgilerini
öğrenmesi ve güncellemesidir.

Yaygın routing protokolleri:

- RIP
- OSPF
- BGP

| Static Routing | Dynamic Routing |
|---|---|
| Manuel yapılandırma | Protokollerle öğrenilir |
| Küçük ve sabit ağlara uygun | Değişken ve büyük ağlara uygun |
| Değişiklikler manuel yapılır | Değişikliklere uyum sağlayabilir |

!!! note "DevOps çalışma önceliği"
    Başlangıç seviyesinde OSPF ve
    RIP yapılandırmalarını ezberlemek
    zorunlu değildir.

    Routing table, default route
    ve gateway mantığına öncelik ver.

    BGP'nin temel mantığını bilmek
    ileri seviye cloud ve Kubernetes
    networking çalışmalarında faydalıdır.

---

## 8. BGP nedir?

BGP (Border Gateway Protocol),
bağımsız ağ sistemleri arasında
erişilebilirlik bilgilerinin
paylaşılmasını sağlayan bir
routing protokolüdür.

İnternet üzerindeki büyük ağların
birbirleriyle yönlendirme bilgisi
paylaşmasında önemli rol oynar.

### DevOps için kullanım alanları

- Cloud bağlantıları
- Hybrid cloud
- Data center networking
- Kubernetes networking çözümleri
- MetalLB gibi load balancer çözümleri

Başlangıç seviyesinde çalışma
mantığını bilmek yeterlidir.

---

## 9. NAT nedir?

NAT (Network Address Translation),
ağ paketlerinin kaynak veya hedef
IP adreslerinin değiştirilmesi
işlemidir.

Private IP adreslerine sahip
cihazların internet erişiminde
yaygın olarak kullanılır.

### Gerçek hayat örneği

Evimizde internete bağlı cihazlar:

```text
Laptop: 192.168.1.10
Phone:  192.168.1.11
Tablet: 192.168.1.12
```

Router'ın örnek public IP adresi:

```text
203.0.113.10
```

Router, NAT ve port çevirisi
kullanarak bu cihazların aynı
public IP üzerinden internete
erişmesini sağlayabilir.

```text
Laptop ----\
Phone ------ Router ---- Internet
Tablet ----/
```

!!! tip "Akılda kalsın"
    Routing paketin yolunu belirler.

    NAT paketin adres bilgilerini
    değiştirir.

---

## 10. Private IP ve Public IP

### Private IP

İnternet üzerinde doğrudan
yönlendirilmeyen özel IPv4
adresleridir.

| Private IP aralığı | CIDR |
|---|---|
| 10.0.0.0 - 10.255.255.255 | 10.0.0.0/8 |
| 172.16.0.0 - 172.31.255.255 | 172.16.0.0/12 |
| 192.168.0.0 - 192.168.255.255 | 192.168.0.0/16 |

### Public IP

İnternet üzerinde global olarak
yönlendirilebilen IP adresidir.

Public IP sahibi olmak, bir servisin
otomatik olarak erişilebilir olduğu
anlamına gelmez.

Firewall, routing ve servis
yapılandırmaları da önemlidir.

### DevOps için önemi

Veritabanı sunucuları genellikle
private ağlarda tutulur.

İnternete açık olması gereken
servisler ise uygun public erişim
mekanizmaları üzerinden sunulur.

---

## 11. NAT türleri

### Static NAT

Bir IP adresinin başka bir IP
adresine sabit olarak eşlenmesidir.

Genellikle bire bir eşleme
mantığıyla çalışır.

### Dynamic NAT

Bir adres havuzundan uygun bir
IP adresinin dinamik olarak
atanmasıdır.

### PAT (Port Address Translation)

Birden fazla cihazın aynı public
IP adresini farklı port eşlemeleri
kullanarak paylaşabilmesini sağlar.

NAPT veya NAT Overload olarak da
adlandırılabilir.

| NAT türü | Çalışma mantığı |
|---|---|
| Static NAT | Sabit adres eşlemesi |
| Dynamic NAT | Adres havuzundan eşleme |
| PAT | IP ve port üzerinden eşleme |

Ev router'larında yaygın olarak
PAT kullanılır.

---

## 12. PAT nasıl çalışır?

İki bilgisayarın aynı web sitesine
bağlandığını düşünelim.

```text
Client A
192.168.1.10:50001

Client B
192.168.1.11:50001
```

Router, bağlantıları örneğin şu
şekilde eşleyebilir:

```text
192.168.1.10:50001
        |
        v
203.0.113.10:61001

192.168.1.11:50001
        |
        v
203.0.113.10:61002
```

Her iki cihaz aynı public IP
adresini kullanır.

Router, bağlantı durumunu ve
port eşlemelerini takip ederek
gelen cevapları doğru cihazlara
iletir.

---

## 13. SNAT ve DNAT

DevOps için özellikle önemli
iki NAT kavramıdır.

### SNAT (Source NAT)

Paketin kaynak IP adresinin
değiştirilmesidir.

Genellikle dış ağlara çıkan
trafikte kullanılır.

```text
Before SNAT:

Source:      192.168.1.10
Destination: 8.8.8.8

After SNAT:

Source:      203.0.113.10
Destination: 8.8.8.8
```

### DNAT (Destination NAT)

Paketin hedef IP adresinin
değiştirilmesidir.

Port forwarding gibi işlemlerde
hedef port da değiştirilebilir.

```text
Before DNAT:

Destination: 203.0.113.10:8080

After DNAT:

Destination: 192.168.1.20:80
```

| Kavram | Değiştirilen bilgi |
|---|---|
| SNAT | Kaynak adres |
| DNAT | Hedef adres |

!!! tip "Ezberleme yöntemi"
    S = Source

    D = Destination

---

## 14. Port Forwarding nedir?

Belirli bir IP adresine ve porta
gelen trafiğin başka bir IP adresine
veya porta yönlendirilmesidir.

### Gerçek DevOps senaryosu

Bir web uygulaması private ağdaki
sunucuda çalışıyor.

```text
Public IP:  203.0.113.10
Private IP: 192.168.1.20
Web Port:   80
```

Port forwarding yapılandırması:

```text
203.0.113.10:8080
        |
        v
192.168.1.20:80
```

Kullanıcı public IP adresinin
8080 portuna bağlandığında trafik
iç ağdaki web sunucusunun
80 portuna iletilir.

!!! warning "Güvenlik"
    Port forwarding ile bir servisi
    erişilebilir hale getirmek,
    güvenlik riskleri oluşturabilir.

    Yalnızca gerekli servisleri aç.

---

## 15. Docker ve NAT

Docker'ın varsayılan bridge ağında
container'lar kendi IP adreslerine
sahip olabilir.

Örnek:

```text
Docker Host: 192.168.1.20

Container A: 172.17.0.2
Container B: 172.17.0.3
```

Container'ların dış ağlara erişimi
için Docker, varsayılan bridge ağında
genellikle masquerading kullanır.

### Masquerading nedir?

Çıkış arayüzünün IP adresini
kullanan bir SNAT yöntemidir.

Container dış ağa eriştiğinde
kaynak adresi host'un çıkış
arayüzünün adresine çevrilebilir.

### Docker Port Mapping

```bash
docker run -d --name web \
-p 8080:80 nginx
```

```text
Host:8080
    |
    v
Container:80
```

Linux üzerindeki standart Docker
bridge yapılandırmasında port
yayınlama işlemi NAT ve forwarding
kurallarıyla gerçekleştirilebilir.

Docker Desktop gibi ortamlarda
ek sanallaştırma ve forwarding
mekanizmaları bulunabilir.

---

## 16. AWS VPC ve Routing

VPC (Virtual Private Cloud),
AWS içerisinde oluşturulan
mantıksal olarak izole bir
sanal ağdır.

Bir VPC içerisinde farklı
subnet'ler oluşturulabilir.

Örnek:

```text
VPC: 10.0.0.0/16

Public Subnet:  10.0.1.0/24
Private Subnet: 10.0.2.0/24
```

### Public Subnet

Route table içerisinde Internet
Gateway'e doğrudan route bulunan
subnet'tir.

Bir EC2 instance'ın IPv4 internet
erişimi için uygun public IP,
routing ve güvenlik kuralları
da gereklidir.

### Private Subnet

Internet Gateway'e doğrudan
internet route'u bulunmayan
subnet'tir.

Private subnet içerisindeki
sunucuların dışarıya IPv4 internet
erişimi için NAT Gateway gibi
çözümler kullanılabilir.

---

## 17. Internet Gateway ve NAT Gateway

### Internet Gateway (IGW)

VPC ile internet arasındaki
iletişimi destekleyen AWS
bileşenidir.

Public subnet route table örneği:

```text
Destination    Target

10.0.0.0/16    local
0.0.0.0/0      igw-123
```

### NAT Gateway

Private subnet içerisindeki
sunucuların internet gibi dış
ağlara bağlantı başlatmasını
sağlayabilir.

Public NAT Gateway, internetten
başlatılan istenmeyen bağlantıları
private sunuculara iletmez.

Private subnet route table örneği:

```text
Destination    Target

10.0.0.0/16    local
0.0.0.0/0      nat-123
```

### Gerçek DevOps senaryosu

Private subnet içerisindeki
bir backend sunucusunun işletim
sistemi paketlerini güncellemesi
gerekiyor.

```bash
sudo apt update
```

Sunucunun public IP adresi yok.

NAT Gateway ve uygun route
yapılandırması sayesinde sunucu
internete bağlantı başlatabilir.

```text
Private EC2
     |
     v
NAT Gateway
(Public Subnet)
     |
     v
Internet Gateway
     |
     v
Internet
```

!!! warning "Maliyet"
    AWS NAT Gateway ücretli
    bir hizmettir.

    Öğrenme aşamasında ücretli
    kaynak oluşturmadan önce
    fiyatlandırmayı kontrol et.

---

## 18. Routing ve NAT güvenlik ilişkisi

NAT tek başına bir firewall
veya eksiksiz bir güvenlik
mekanizması değildir.

Ağ güvenliği için ayrıca:

- Firewall
- Security Groups
- Network ACL
- Network Policies
- Erişim kontrolü

gibi mekanizmalar kullanılır.

!!! danger "Önemli"
    Private IP kullanmak tek
    başına bir sunucunun tamamen
    güvenli olduğunu göstermez.

---

## 19. Linux Routing komutları

### Ağ arayüzlerini görüntüleme

```bash
ip addr
```

### Routing table görüntüleme

```bash
ip route
```

### Belirli bir hedefe giden route

```bash
ip route get 8.8.8.8
```

Bu komut, işletim sisteminin
belirtilen hedef için seçtiği
route'u gösterir.

### Gateway bağlantısını test etme

```bash
ping -c 4 192.168.1.1
```

Kendi ağının gateway adresini kullan.

### Paketlerin izlediği yolu inceleme

```bash
traceroute example.com
```

Alternatif:

```bash
tracepath example.com
```

### IP forwarding durumunu inceleme

```bash
sysctl net.ipv4.ip_forward
```

Örnek çıktı:

```text
net.ipv4.ip_forward = 1
```

1 değeri IPv4 forwarding
özelliğinin etkin olduğunu
gösterir.

### NAT kurallarını inceleme

iptables kullanılan sistemlerde:

```bash
sudo iptables -t nat -L -n -v
```

nftables kullanılan sistemlerde:

```bash
sudo nft list ruleset
```

Bu komutlar mevcut kuralları
incelemek için kullanılabilir.

---

## 20. Routing Troubleshooting

### Senaryo 1

Sunucu yerel ağdaki cihazlara
erişebiliyor ancak internete
erişemiyor.

Kontrol edilecekler:

- Default gateway
- Default route
- NAT yapılandırması
- Firewall
- Üst ağ bağlantısı

```bash
ip route
```

```bash
ip route get 1.1.1.1
```

```bash
ping -c 4 1.1.1.1
```

Ping başarısızlığı tek başına
internet bağlantısının olmadığını
kanıtlamaz. ICMP engellenmiş olabilir.

### Senaryo 2

IP adresine erişilebiliyor ancak
domain adına erişilemiyor.

Olası neden DNS problemidir.

```bash
nslookup example.com
```

```bash
dig example.com
```

### Senaryo 3

Docker container internete
erişemiyor.

Kontrol edilecekler:

- Container network
- Default route
- DNS yapılandırması
- Host internet bağlantısı
- NAT ve firewall kuralları

```bash
docker network ls
```

```bash
docker network inspect bridge
```

### Senaryo 4

AWS private subnet içerisindeki
sunucu paket güncellemesi yapamıyor.

Kontrol edilecekler:

- Private subnet route table
- NAT Gateway durumu
- Public subnet route table
- Internet Gateway
- Security Group outbound kuralları
- Network ACL kuralları
- DNS çözümleme

!!! tip "DevOps yaklaşımı"
    Problemi önce ağ seviyesinde,
    sonra DNS ve uygulama
    seviyesinde incele.

---

## 21. Mini Lab — Routing Analizi

### Amaç

Bilgisayarımızın routing table
yapısını ve internet erişiminde
kullandığı gateway'i öğrenmek.

### Adım 1

IP adresini görüntüle.

Linux:

```bash
ip addr
```

Windows:

```powershell
ipconfig
```

### Adım 2

Routing table'ı görüntüle.

Linux:

```bash
ip route
```

Windows:

```powershell
route print
```

### Adım 3

Default gateway adresini belirle.

### Adım 4

Gateway bağlantısını test et.

Windows örneği:

```powershell
ping 192.168.1.1
```

Kendi gateway adresini kullan.

### Adım 5

İnternet üzerindeki bir hedefe
giden yolu incele.

Windows:

```powershell
tracert example.com
```

Linux:

```bash
traceroute example.com
```

Bazı ara router'lar traceroute
isteklerine cevap vermeyebilir.

### Adım 6

Aşağıdaki soruları cevapla:

- Bilgisayarımın IP adresi nedir?
- Default gateway adresim nedir?
- Subnet mask değerim nedir?
- Default route hangi arayüzü kullanıyor?
- Hedefe giderken hangi ağ geçitleri
  gözlemlenebiliyor?

!!! success "Lab kazanımları"
    Routing table okuma.

    Default gateway tespiti.

    Ağ bağlantısı testi.

    Paket yolunu inceleme.

---

## 22. Sözlü Mülakat Soruları

??? question "Routing nedir?"
    Ağ paketlerinin hedef ağa
    ulaşması için uygun yolun
    belirlenmesi işlemidir.

??? question "Default gateway nedir?"
    Daha özel bir route bulunmadığında
    diğer ağlara erişim için kullanılan
    varsayılan sonraki yönlendiricidir.

??? question "Routing table nasıl görüntülenir?"
    Linux üzerinde ip route
    komutuyla görüntülenir.

??? question "0.0.0.0/0 ne anlama gelir?"
    Tüm IPv4 adreslerini kapsayan
    prefix'tir. Routing table'da
    default route olarak kullanılabilir.

??? question "NAT nedir?"
    Ağ paketlerinin kaynak veya
    hedef IP adreslerinin
    değiştirilmesi işlemidir.

??? question "Routing ve NAT farkı nedir?"
    Routing paketin yolunu belirler.

    NAT paketin adres bilgilerini
    değiştirir.

??? question "PAT nedir?"
    Birden fazla cihazın aynı
    public IP adresini port
    eşlemeleri kullanarak
    paylaşmasını sağlar.

??? question "SNAT ve DNAT farkı nedir?"
    SNAT kaynak adresini,
    DNAT hedef adresini değiştirir.

??? question "Docker container nasıl internete çıkar?"
    Varsayılan bridge ağında
    genellikle host üzerinden
    routing ve masquerading
    kullanılarak dış ağa erişir.

??? question "AWS NAT Gateway ne işe yarar?"
    Private subnet içerisindeki
    kaynakların dış ağlara
    bağlantı başlatmasını sağlar.

??? question "Public ve Private Subnet farkı nedir?"
    Public subnet'in Internet
    Gateway'e doğrudan route'u vardır.

    Private subnet'in doğrudan
    internet gateway route'u yoktur.

??? question "NAT bir firewall mıdır?"
    Hayır. NAT adres çevirisi yapar.

    Firewall trafik kontrolü sağlar.

??? question "Sunucu internete erişemiyorsa ne yaparsın?"
    IP adresini, routing table'ı,
    default gateway'i, DNS'i,
    NAT ve firewall kurallarını
    kontrol ederim.

---

## Quick Reference — Hap Bilgiler

| Kavram | Görevi |
|---|---|
| Routing | Paket yönlendirme |
| Router | Farklı ağları bağlama |
| Routing Table | Yönlendirme kayıtları |
| Default Gateway | Varsayılan çıkış noktası |
| Default Route | Daha özel route yoksa kullanılır |
| NAT | IP adresi çevirisi |
| PAT | IP ve port eşlemesi |
| SNAT | Kaynak adres çevirisi |
| DNAT | Hedef adres çevirisi |
| Masquerading | Çıkış IP'sini kullanan SNAT |
| Port Forwarding | Gelen trafiği başka hedefe iletme |
| VPC | Sanal özel ağ |
| Internet Gateway | VPC internet bağlantısı |
| NAT Gateway | Private kaynakların dış ağ erişimi |
| BGP | Ağlar arası routing protokolü |

| Komut | Görevi |
|---|---|
| ip addr | IP ve arayüz bilgileri |
| ip route | Routing table |
| ip route get IP | Hedef için seçilen route |
| ping | ICMP erişim testi |
| traceroute | Paket yolunu inceleme |
| route print | Windows routing table |
| tracert | Windows paket yolu |
| docker network ls | Docker ağları |
| docker network inspect | Docker ağ detayları |

!!! success "DevOps için mutlaka öğren"
    Routing table okuma.

    Default gateway ve default route.

    Private IP ve Public IP.

    NAT, PAT, SNAT ve DNAT.

    Docker NAT mantığı.

    AWS Public ve Private Subnet.

    Internet Gateway ve NAT Gateway.

    Routing troubleshooting.
