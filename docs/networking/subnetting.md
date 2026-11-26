# Subnetting & CIDR — Alt Ağlara Bölme

## 1. Subnet nedir?

Subnet (Subnetwork), daha büyük bir IP ağı
içerisinde oluşturulan daha küçük bir ağdır.

Subnetting ise bir ağı daha küçük alt ağlara
bölme işlemidir.

### Neden subnetting yaparız?

- Ağ yönetimini kolaylaştırmak.
- IP adreslerini daha verimli kullanmak.
- Broadcast trafiğini sınırlandırmaya yardımcı olmak.
- Farklı servisleri birbirinden ayırmak.
- Güvenlik politikalarını uygulamak.

### Gerçek hayat örneği

Büyük bir şirket binası düşünelim.

Bütün çalışanları tek bir salona yerleştirmek
yerine farklı departmanlara ayırıyoruz:

- Yazılım departmanı
- Muhasebe departmanı
- İnsan kaynakları
- Sistem yönetimi

Subnetting de büyük bir ağı daha küçük ve
yönetilebilir bölümlere ayırmaya benzer.

### DevOps örneği

Bir şirketin bulut ortamındaki ağları:

| Subnet | Kullanım amacı |
|---|---|
| 10.0.1.0/24 | Web sunucuları |
| 10.0.2.0/24 | Backend sunucuları |
| 10.0.3.0/24 | Veritabanı sunucuları |
| 10.0.4.0/24 | Monitoring sunucuları |

Her servis grubu farklı bir subnet içerisinde
çalışabilir.

Bu ağlar arasındaki iletişim routing ve
güvenlik kurallarıyla yönetilebilir.

!!! warning "Önemli"

    Subnetting tek başına güvenlik sağlamaz.

    Firewall ve erişim kuralları da gereklidir.

---

## 2. Subnet Mask nedir?

Subnet mask, IPv4 adresinin hangi bitlerinin
network, hangi bitlerinin host bölümüne
ait olduğunu belirler.

Örnek:

```text
IP Address:  192.168.1.10
Subnet Mask: 255.255.255.0
```

Subnet mask'in binary gösterimi:

```text
11111111.11111111.11111111.00000000
```

- 1 olan bitler: Network kısmı.
- 0 olan bitler: Host kısmı.

Bu örnekte ilk 24 bit network,
son 8 bit host bölümüdür.

```text
192.168.1 . 10
---------   --
 Network   Host
```

Bu ayrım yalnızca bu subnet mask için geçerlidir.

### DevOps için önemi

Bir Linux sunucusunun hangi IP ağına ait
olduğunu anlamak için IP adresiyle birlikte
subnet mask veya CIDR bilgisine bakılır.

---

## 3. CIDR nedir?

CIDR (Classless Inter-Domain Routing),
IP adreslerini ve ağ prefix uzunluklarını
göstermek için kullanılan sınıfsız adresleme
ve yönlendirme yöntemidir.

Örnek:

```text
192.168.1.10/24
```

Buradaki /24, IP adresinin ilk 24 bitinin
network prefix olduğunu belirtir.

IPv4 toplam 32 bit olduğundan:

```text
Network bits = 24

Host bits = 32 - 24 = 8
```

### Sık kullanılan CIDR değerleri

| CIDR | Subnet Mask | Toplam adres |
|---|---|---|
| /8 | 255.0.0.0 | 16.777.216 |
| /16 | 255.255.0.0 | 65.536 |
| /24 | 255.255.255.0 | 256 |
| /25 | 255.255.255.128 | 128 |
| /26 | 255.255.255.192 | 64 |
| /27 | 255.255.255.224 | 32 |
| /28 | 255.255.255.240 | 16 |
| /29 | 255.255.255.248 | 8 |
| /30 | 255.255.255.252 | 4 |
| /31 | 255.255.255.254 | 2 |
| /32 | 255.255.255.255 | 1 |

!!! tip "Akılda kalsın"

    CIDR sayısı büyüdükçe ağ küçülür.

    /16 ağı, /24 ağından daha büyüktür.

    /32 tek bir IPv4 adresini belirtir.

---

## 4. Network Address nedir?

Bir subnet'in kendisini tanımlayan adrestir.

Örnek:

```text
IP Address: 192.168.1.15/24

Network: 192.168.1.0/24
```

Network adresinde host bitlerinin tamamı 0'dır.

Geleneksel IPv4 subnet'lerinde network adresi
normal bir host adresi olarak kullanılmaz.

### Gerçek hayat örneği

Bir apartmanın tamamını temsil eden adres
gibi düşünebiliriz.

Daire numarası ise apartmanın içerisindeki
belirli bir host'u temsil eder.

---

## 5. Broadcast Address nedir?

Bir IPv4 subnet'indeki tüm host'lara yönelik
broadcast iletişiminde kullanılan adrestir.

Örnek:

```text
Network:   192.168.1.0/24

Broadcast: 192.168.1.255
```

Broadcast adresinde host bitlerinin tamamı 1'dir.

### Gerçek hayat örneği

Bir apartmanda yalnızca bir daireye mesaj
göndermek yerine bütün dairelere anons
yapılması gibi düşünülebilir.

### Broadcast türleri

| Tür | Örnek |
|---|---|
| Directed Broadcast | 192.168.1.255 (/24 için) |
| Limited Broadcast | 255.255.255.255 |

Router'lar varsayılan olarak yerel broadcast
trafiğini diğer ağlara iletmez.

IPv6 protokolünde broadcast bulunmaz.

---

## 6. Broadcast Domain nedir?

Broadcast Domain (Yayın Alanı), bir cihazın
gönderdiği Layer 2 broadcast mesajının
ulaşabildiği ağ alanıdır.

Aynı broadcast domain içerisindeki cihazlar
birbirlerinin broadcast mesajlarını alabilir.

### Gerçek hayat örneği

Bir okulda 100 öğrencinin aynı salonda
bulunduğunu düşünelim.

Öğretmen bir duyuru yaptığında salondaki
bütün öğrenciler bu duyuruyu duyar.

Bu salon bir broadcast domain gibidir.

Öğrencileri dört ayrı sınıfa ayırdığımızda
bir sınıfta yapılan duyuru diğer sınıflara
ulaşmaz.

Her sınıf ayrı bir broadcast domain gibi
düşünülebilir.

### Broadcast kullanılan işlemler

- ARP Request
- DHCP Discover
- İlk DHCP Request gibi bazı DHCP mesajları

### Switch davranışı

```text
         Switch
       /    |    \
      /     |     \
    PC-1   PC-2   PC-3
```

Bu cihazların aynı VLAN içerisinde
bulunduğunu varsayalım.

PC-1 bir ARP Request gönderdiğinde
PC-2 ve PC-3 de bu broadcast frame'ini alır.

Switch, broadcast frame'ini aynı VLAN
içerisindeki uygun portlara iletir.

Frame'in geldiği porta geri göndermez.

### Router davranışı

```text
      Network A
   192.168.1.0/24
          |
       Switch A
          |
        Router
          |
       Switch B
          |
      Network B
   192.168.2.0/24
```

Network A içerisindeki yerel broadcast
trafiği normal koşullarda Network B'ye
aktarılmaz.

!!! tip "Akılda kalsın"

    Switch = Broadcast trafiğini aynı VLAN
    içerisinde iletir.

    Router = Broadcast domain'leri ayırır.

---

## 7. Büyük Broadcast Domain Problemleri

Çok fazla cihazın aynı broadcast domain
içerisinde bulunması, broadcast trafiğinin
artmasına neden olabilir.

Örneğin 400 cihazın aynı yerel ağda
bulunduğunu düşünelim.

Bir cihaz broadcast mesajı gönderdiğinde
aynı yayın alanındaki diğer cihazlar
bu mesajı alır.

Çok fazla broadcast trafiği oluşursa
ağ performansı olumsuz etkilenebilir.

### Olası problemler

- Gereksiz ağ trafiği.
- Bant genişliği tüketimi.
- Cihazların işlem yükünün artması.
- Ağ performansının düşmesi.
- Ağ problemlerinden daha fazla cihazın etkilenmesi.

### Broadcast Storm nedir?

Broadcast trafiğinin kontrolsüz şekilde
artarak ağ kaynaklarını tüketmesi durumudur.

Özellikle Layer 2 döngüleri broadcast
storm oluşmasına neden olabilir.

### Çözüm yöntemleri

- VLAN kullanmak.
- Ağı daha küçük bölümlere ayırmak.
- Broadcast domain'leri ayırmak.
- Layer 2 döngülerini önlemek.
- Ağ trafiğini izlemek.

!!! warning "Önemli"

    Yalnızca IP adreslerini farklı subnet'lere
    ayırmak, Layer 2 broadcast domain'lerini
    otomatik olarak ayırmaz.

    VLAN, fiziksel ağ ayrımı veya uygun
    Layer 3 ağ sınırları gerekir.

---

## 8. Kullanılabilir IP Adresi Hesaplama

IPv4 adresleri 32 bit uzunluğundadır.

Toplam adres sayısı:

```text
2^(32 - CIDR)
```

Geleneksel IPv4 subnet'lerinde kullanılabilir
host adresi sayısı:

```text
2^(32 - CIDR) - 2
```

İki adres çıkarılmasının nedeni:

- Network Address
- Broadcast Address

### Örnek 1 — /24

```text
Host bits = 32 - 24 = 8

Toplam adres = 2^8 = 256

Kullanılabilir adres = 256 - 2 = 254
```

| Özellik | Adres |
|---|---|
| Network | 192.168.1.0 |
| İlk host | 192.168.1.1 |
| Son host | 192.168.1.254 |
| Broadcast | 192.168.1.255 |

### Örnek 2 — /26

```text
Host bits = 32 - 26 = 6

Toplam adres = 2^6 = 64

Kullanılabilir adres = 64 - 2 = 62
```

192.168.1.0/26 ağı için:

| Özellik | Adres |
|---|---|
| Network | 192.168.1.0 |
| İlk host | 192.168.1.1 |
| Son host | 192.168.1.62 |
| Broadcast | 192.168.1.63 |

### Hızlı hesaplama tablosu

| CIDR | Toplam IP | Kullanılabilir Host |
|---|---|---|
| /16 | 65536 | 65534 |
| /24 | 256 | 254 |
| /25 | 128 | 126 |
| /26 | 64 | 62 |
| /27 | 32 | 30 |
| /28 | 16 | 14 |
| /29 | 8 | 6 |
| /30 | 4 | 2 |

!!! warning "İstisnalar"

    /31, point-to-point bağlantılarda iki
    adresin de kullanılmasına izin verebilir.

    /32 tek bir adresi ifade eder.

    Bulut sağlayıcıları ayrıca bazı IP
    adreslerini kendi hizmetleri için ayırabilir.

---

## 9. Bir Ağı Alt Ağlara Bölmek

192.168.1.0/24 ağımız olduğunu düşünelim.

Bu ağı dört eşit subnet'e bölmek istiyoruz.

Dört subnet oluşturmak için host bölümünden
iki bit kullanırız.

```text
2^2 = 4 subnet

Yeni CIDR = 24 + 2 = /26
```

Her subnet 64 adres içerir.

| Subnet | Host aralığı | Broadcast |
|---|---|---|
| 192.168.1.0/26 | .1 - .62 | .63 |
| 192.168.1.64/26 | .65 - .126 | .127 |
| 192.168.1.128/26 | .129 - .190 | .191 |
| 192.168.1.192/26 | .193 - .254 | .255 |

### DevOps örneği

Bu dört subnet'i şu amaçlarla kullanabiliriz:

- Web servisleri
- Backend servisleri
- Veritabanları
- Monitoring servisleri

Her grubun IP adresi aralığı farklı olur.

---

## 10. İki IP Aynı Ağda mı?

### Örnek 1

```text
Server A: 192.168.1.10/24

Server B: 192.168.1.20/24
```

Her iki sunucunun network adresi:

```text
192.168.1.0/24
```

Bu nedenle aynı IP ağına aittirler.

### Örnek 2

```text
Server A: 192.168.1.10/24

Server B: 192.168.2.20/24
```

Network adresleri farklıdır.

```text
192.168.1.0/24

192.168.2.0/24
```

Bu ağlar arasındaki iletişim için
routing gerekir.

### Örnek 3 — Dikkat!

```text
Server A: 192.168.1.10/26

Server B: 192.168.1.70/26
```

İlk üç octet aynı olmasına rağmen bu
sunucular farklı subnet'lerdedir.

```text
Server A Network: 192.168.1.0/26

Server B Network: 192.168.1.64/26
```

!!! tip "Akılda kalsın"

    İki IP adresinin aynı ağda olup olmadığını
    anlamak için subnet mask veya CIDR
    bilgisine bakmak gerekir.

---

## 11. Default Gateway nedir?

Bir cihazın kendi yerel ağı dışındaki
hedeflere ulaşmak için kullandığı
varsayılan yönlendirme noktasıdır.

Örnek:

```text
IP Address:      192.168.1.10
Subnet Mask:     255.255.255.0
Default Gateway: 192.168.1.1
```

Sunucu aynı yerel ağdaki bir cihaza veri
gönderirken doğrudan yerel ağ iletişimini
kullanabilir.

Farklı bir ağdaki hedefe veri gönderirken
routing tablosunda daha özel bir rota yoksa
default gateway kullanılır.

### Gerçek hayat örneği

Default gateway'i bir sitenin dış dünyaya
açılan ana çıkış kapısı gibi düşünebiliriz.

Site içerisindeki bir komşuya gitmek için
ana çıkış kapısını kullanmamız gerekmez.

Ancak başka bir mahalleye gitmek için
siteden çıkmamız gerekir.

### Linux komutu

```bash
ip route
```

Örnek çıktı:

```text
default via 192.168.1.1 dev eth0

192.168.1.0/24 dev eth0
```

Bu çıktı sistemin varsayılan gateway'inin
192.168.1.1 olduğunu gösterir.

---

## 12. Network Segmentation nedir?

Network Segmentation, bir ağın daha küçük,
yönetilebilir ve kontrol edilebilir
bölümlere ayrılmasıdır.

### Neden Network Segmentation yapılır?

- Ağ performansını iyileştirmek.
- Ağ yönetimini kolaylaştırmak.
- Gereksiz broadcast trafiğini azaltmak.
- Servisleri birbirinden ayırmak.
- Güvenlik politikalarını uygulamak.
- Arızaların etkisini sınırlandırmak.

### Ağlar neye göre ayrılabilir?

| Yöntem | Örnek |
|---|---|
| Location | İstanbul ve Ankara ofisleri |
| Department | Yazılım ve muhasebe |
| Function | Backend ve database |
| Device Type | Sunucular ve bilgisayarlar |
| Environment | Development, Test, Production |

### Gerçek DevOps örneği — MoviePick

MoviePick uygulamasının gerçek bir sunucu
altyapısında yayınlandığını düşünelim.

Uygulamanın bütün bileşenlerini aynı ağda
tutmak yerine farklı ağlara ayırabiliriz.

| Ağ | CIDR | Servis |
|---|---|---|
| Web Network | 10.0.1.0/24 | Nginx |
| Backend Network | 10.0.2.0/24 | Django |
| Database Network | 10.0.3.0/24 | PostgreSQL |
| Monitoring Network | 10.0.4.0/24 | İzleme servisleri |

### Örnek mimari

```text
          Internet
              |
              v
     Nginx / Load Balancer
          10.0.1.0/24
              |
              v
        Django Backend
          10.0.2.0/24
              |
              v
          PostgreSQL
          10.0.3.0/24
```

Kullanıcıların doğrudan veritabanına
erişmesine gerek yoktur.

Kullanıcı web servisine erişir.

Web servisi backend uygulamasına,
backend uygulaması ise veritabanına
erişebilir.

### Örnek güvenlik kuralları

| Kaynak | Hedef | Port | Karar |
|---|---|---|---|
| Internet | Nginx | 443 | Allow |
| Nginx | Backend | 8000 | Allow |
| Backend | PostgreSQL | 5432 | Allow |
| Internet | PostgreSQL | 5432 | Deny |
| Web Network | PostgreSQL | 5432 | Deny |

Port numaraları örnek amaçlı verilmiştir.

Bu kurallar sayesinde yalnızca gerekli
servisler arasında iletişime izin verilebilir.

### Blast Radius nedir?

Bir arıza veya güvenlik olayından etkilenen
sistemlerin kapsamıdır.

Örneğin bir web sunucusu saldırıya uğrarsa
uygun ağ segmentasyonu ve erişim kuralları
saldırının diğer sunuculara yayılmasını
zorlaştırabilir.

!!! warning "Önemli"

    Network Segmentation tek başına
    güvenlik garantisi sağlamaz.

    Firewall, erişim politikaları ve
    kimlik doğrulama mekanizmalarıyla
    birlikte kullanılmalıdır.

---

## 13. VLAN (Virtual Local Area Network)

VLAN, fiziksel bir ağ altyapısını
mantıksal olarak farklı Layer 2
ağlarına ayırmayı sağlayan teknolojidir.

Aynı fiziksel switch üzerinde birden
fazla VLAN oluşturulabilir.

Her VLAN ayrı bir broadcast domain
oluşturur.

### Gerçek hayat örneği

Bir şirkette dört farklı departman
bulunduğunu düşünelim.

Her departman için ayrı fiziksel switch
satın almak yerine VLAN destekleyen
aynı switch üzerinde farklı mantıksal
ağlar oluşturabiliriz.

### Örnek VLAN yapılandırması

| VLAN ID | Kullanım | Subnet |
|---|---|---|
| 10 | Development | 192.168.10.0/24 |
| 20 | Production | 192.168.20.0/24 |
| 30 | Database | 192.168.30.0/24 |
| 40 | Management | 192.168.40.0/24 |

### Örnek ağ yapısı

```text
          Fiziksel Switch
            /        \
           /          \
       VLAN 10       VLAN 20
      Development   Production
        /   \         /   \
      PC1   PC2     PC3   PC4
```

VLAN 10 içerisindeki bir broadcast
frame'i VLAN 20 içerisindeki cihazlara
normal koşullarda ulaşmaz.

### Inter-VLAN Routing nedir?

Farklı VLAN'lar arasındaki IP iletişiminin
Layer 3 seviyesinde gerçekleştirilmesidir.

Router veya Layer 3 switch kullanılarak
gerçekleştirilebilir.

### DevOps için önemi

VLAN teknolojisiyle şu ortamlarda
karşılaşabiliriz:

- Veri merkezleri.
- Fiziksel sunucular.
- Sanal makineler.
- Sanallaştırma platformları.
- Kurumsal ağ altyapıları.

Yanlış VLAN yapılandırması nedeniyle
bir sunucu doğru IP adresine sahip
olmasına rağmen ilgili ağa erişemeyebilir.

!!! tip "Akılda kalsın"

    VLAN = Mantıksal Layer 2 ağ ayrımı.

    Her VLAN ayrı bir broadcast domain'dir.

    Farklı VLAN'ların IP iletişimi için
    Layer 3 routing gerekir.

---

## 14. Access Port ve Trunk Port

### Access Port

Genellikle bilgisayar veya sunucu gibi
uç cihazların belirli bir VLAN'a
bağlanması için kullanılan switch portudur.

Normal access port trafiği tek bir
VLAN ile ilişkilendirilir.

### Trunk Port

Tek bir fiziksel bağlantı üzerinden
birden fazla VLAN'a ait trafiğin
taşınmasını sağlar.

Genellikle switch'ler arasındaki
bağlantılarda kullanılır.

Sunucu ve sanallaştırma altyapılarında
da kullanılabilir.

### IEEE 802.1Q nedir?

Ethernet frame'lerine VLAN bilgisi
eklenmesini sağlayan standarttır.

Bu bilgi sayesinde frame'in hangi
VLAN'a ait olduğu belirlenebilir.

Bazı trunk yapılandırmalarında native
VLAN trafiği etiketsiz taşınabilir.

### Karşılaştırma

| Özellik | Access Port | Trunk Port |
|---|---|---|
| VLAN sayısı | Genellikle bir | Birden fazla |
| Kullanım | Uç cihaz bağlantısı | Switch ve sunucu bağlantısı |
| VLAN etiketi | Genellikle etiketsiz | Genellikle 802.1Q etiketli |

### Gerçek hayat örneği

Access Port, yalnızca belirli bir
departmana açılan kapı gibidir.

Trunk Port ise farklı departmanların
trafiğini taşıyan ortak bir koridor
gibi düşünülebilir.

!!! note "DevOps çalışma önceliği"

    Access Port, Trunk Port ve 802.1Q
    kavramlarının temel mantığını bilmek
    şimdilik yeterlidir.

    Cisco switch yapılandırma komutlarını
    ezberlemek zorunda değiliz.

---

## 15. VLAN ve Subnet Arasındaki Fark

VLAN ve Subnet birbirleriyle ilişkili
olmalarına rağmen aynı şey değildir.

| Özellik | VLAN | Subnet |
|---|---|---|
| OSI katmanı | Layer 2 | Layer 3 |
| Amaç | Mantıksal yerel ağ ayrımı | IP ağı ayrımı |
| Adresleme | MAC ve VLAN ID | IP ve CIDR |
| İlgili cihaz | Switch | Router ve Layer 3 Switch |

Genellikle her VLAN için ayrı bir
IP subnet'i yapılandırılır.

Örnek:

```text
VLAN 10 -> 192.168.10.0/24

VLAN 20 -> 192.168.20.0/24

VLAN 30 -> 192.168.30.0/24
```

Ancak VLAN ve subnet arasında zorunlu
olarak bire bir ilişki bulunmaz.

!!! tip "Akılda kalsın"

    VLAN = Layer 2 ağ ayrımı.

    Subnet = Layer 3 IP ağı ayrımı.

    Broadcast Domain = Broadcast mesajının
    ulaşabildiği ağ alanı.

    Network Segmentation = Ağın yönetilebilir
    bölümlere ayrılması için kullanılan
    genel yaklaşım.

---

## 16. 0.0.0.0/0 ve /32 nedir?

### 0.0.0.0/0

Bütün IPv4 adreslerini kapsayan CIDR
ifadesidir.

Routing tablosunda varsayılan rotayı
ifade etmek için kullanılabilir.

Firewall kurallarında kaynak adres
olarak kullanılırsa bütün IPv4
adreslerini kapsar.

### /32

Tek bir IPv4 adresini belirtir.

Örnek:

```text
192.168.1.10/32
```

### DevOps örneği — AWS Security Group

SSH erişimi için aşağıdaki iki kuralı
karşılaştıralım:

| Port | Source | Anlamı |
|---|---|---|
| 22 | 0.0.0.0/0 | Tüm IPv4 adreslerine izin |
| 22 | 203.0.113.10/32 | Yalnızca belirtilen IP'ye izin |

203.0.113.10 dokümantasyon amaçlı
örnek bir IP adresidir.

!!! danger "Güvenlik"

    SSH portunu gereksiz yere bütün
    internete açmak güvenlik riski
    oluşturabilir.

    Mümkün olduğunda erişim güvenilir
    kaynak adresleriyle sınırlandırılmalıdır.

---

## 17. AWS VPC ve Subnet Mantığı

VPC (Virtual Private Cloud), bulut
ortamında oluşturulan mantıksal olarak
izole edilmiş sanal ağdır.

AWS üzerinde örnek bir VPC oluşturalım:

```text
VPC: 10.0.0.0/16
```

Bu VPC içerisinde farklı subnet'ler
oluşturabiliriz.

```text
Public Subnet:   10.0.1.0/24

Backend Subnet:  10.0.2.0/24

Database Subnet: 10.0.3.0/24
```

### Public Subnet

AWS'de routing tablosunda Internet Gateway'e
doğrudan rota bulunan subnet'tir.

Bir sunucunun internet üzerinden IPv4
iletişimi kurabilmesi için ayrıca uygun
public IP ve güvenlik yapılandırması
gerekebilir.

### Private Subnet

Internet Gateway'e doğrudan rotası
bulunmayan subnet'tir.

Uygun NAT Gateway yapılandırmasıyla
internete çıkış sağlanabilir.

### Gerçek DevOps senaryosu

Bir e-ticaret uygulamasında:

- Load Balancer public subnet'lerde.
- Backend sunucuları private subnet'lerde.
- Veritabanları private subnet'lerde.

bulunabilir.

Böylece kullanıcılar uygulamaya
erişebilirken veritabanına doğrudan
internet erişimi verilmesi gerekmez.

### AWS adres hesaplama farkı

AWS, standart IPv4 subnet'lerinde
ilk dört ve son bir IP adresini ayırır.

Bu nedenle AWS üzerinde bir /24 subnet:

```text
256 - 5 = 251 kullanılabilir IP adresi
```

sağlar.

Geleneksel subnet hesabıyla cloud
platformunun kullanılabilir adres
hesabı aynı olmayabilir.

---

## 18. Docker Networking ve Subnet

Docker ağları da IP adresi aralıklarına
sahiptir.

Örnek bir Docker ağı:

```text
172.18.0.0/16
```

Bu ağdaki container'lar örneğin şu IP
adreslerini alabilir:

```text
Backend:  172.18.0.2

Database: 172.18.0.3

Redis:    172.18.0.4
```

Container IP adresleri yeniden oluşturma
sonrasında değişebilir.

Bu nedenle Docker Compose ortamında
servis isimlerinin kullanılması
tercih edilir.

### Docker ağlarını incelemek

```bash
docker network ls
```

Docker ağlarını listeler.

```bash
docker network inspect bridge
```

Varsayılan bridge ağının subnet ve
gateway bilgilerini gösterir.

### Özel Docker ağı oluşturmak

```bash
docker network create --subnet 172.30.10.0/24 devops-lab
```

Belirtilen subnet ile özel bir Docker
bridge ağı oluşturur.

```bash
docker network inspect devops-lab
```

Oluşturulan ağın bilgilerini gösterir.

Deney tamamlandıktan sonra:

```bash
docker network rm devops-lab
```

!!! warning "Önemli"

    Docker ağı oluştururken mevcut
    yerel ağ, VPN ve diğer Docker
    ağlarıyla IP aralıklarının
    çakışmamasına dikkat edilmelidir.

---

## 19. Overlapping Subnets — Çakışan Ağlar

İki ağın IP adresi aralıklarının kısmen
veya tamamen örtüşmesi durumudur.

Örnek:

```text
Şirket ağı: 192.168.1.0/24

VPN ağı:    192.168.1.0/24
```

Bu durumda hedef IP adresine ulaşmak
için hangi ağın kullanılacağı konusunda
routing sorunları oluşabilir.

### Gerçek DevOps senaryosu

Bir çalışan şirket VPN'ine bağlandığında
Docker container'larına erişemiyor olabilir.

Docker ağı ile VPN ağı çakışıyor olabilir.

Bu durumda:

```bash
ip route

docker network ls

docker network inspect bridge
```

komutlarıyla ağ aralıkları ve routing
tablosu incelenebilir.

!!! tip "DevOps için önemli"

    Yeni bir ağ oluşturmadan önce mevcut
    IP adresi aralıklarını kontrol et.

    Ağ planlaması, sonradan oluşabilecek
    routing problemlerini azaltır.

---

## 20. Kubernetes ve CIDR

Kubernetes ortamında da CIDR ifadeleri
ile karşılaşırız.

Örnek:

| Ağ | Örnek CIDR |
|---|---|
| Node Network | 10.0.0.0/16 |
| Pod Network | 10.244.0.0/16 |
| Service Network | 10.96.0.0/12 |

- Node Network: Kubernetes makinelerinin ağı.
- Pod Network: Pod IP adreslerinin ağı.
- Service Network: ClusterIP servislerinin adres aralığı.

Bu değerler örnektir ve Kubernetes
yapılandırmasına göre değişebilir.

Ağ aralıklarının uygun şekilde planlanması
ve çakışmaması önemlidir.

Kubernetes Networking bölümünde bu
konuyu daha ayrıntılı inceleyeceğiz.

---

## 21. Network Segmentation Troubleshooting

### Gerçek DevOps senaryosu

Bir Django backend uygulaması PostgreSQL
veritabanına bağlanamıyor.

Sunucuların ağ bilgileri:

```text
Backend IP:  10.0.2.10/24

Database IP: 10.0.3.10/24

DB Port:     5432/TCP
```

Bu iki sunucu farklı subnet'lerde
bulunmaktadır.

Bir DevOps mühendisi olarak sorunu
adım adım araştırmamız gerekir.

### Adım 1 — IP adresini kontrol et

```bash
ip -br addr
```

Sunucunun IP adresi ve CIDR bilgisi
doğru mu?

### Adım 2 — Routing tablosunu kontrol et

```bash
ip route
```

Database subnet'ine ulaşmak için
uygun bir rota bulunuyor mu?

### Adım 3 — Hedef için kullanılan rotayı öğren

```bash
ip route get 10.0.3.10
```

Paketin hangi ağ arayüzünden ve
hangi gateway üzerinden gönderileceğini
incelemeye yardımcı olur.

### Adım 4 — IP erişimini test et

```bash
ping -c 4 10.0.3.10
```

ICMP üzerinden hedefe erişilebilirlik
test edilir.

Ping başarısızlığı tek başına hedef
sunucunun erişilemez olduğunu kanıtlamaz.

### Adım 5 — TCP portunu kontrol et

```bash
nc -vz 10.0.3.10 5432
```

PostgreSQL portuna TCP bağlantısı
kurulabiliyor mu?

### Adım 6 — Güvenlik kurallarını kontrol et

- Firewall kuralları.
- Cloud Security Group kuralları.
- Network ACL kuralları.
- Varsa VLAN yapılandırması.
- Varsa Kubernetes Network Policy kuralları.

### Adım 7 — Database servisini kontrol et

Database sunucusunun terminalinde:

```bash
ss -lnt
```

PostgreSQL ilgili IP adresinde ve
5432 numaralı portta dinliyor mu?

### Olası hata nedenleri

| Problem | Olası neden |
|---|---|
| Network is unreachable | Routing veya ağ yapılandırması |
| Connection timed out | Firewall veya ağ bağlantısı |
| Connection refused | Servis dinlemiyor veya bağlantı reddediliyor |
| Authentication failed | Kimlik doğrulama problemi |

Bu hata mesajları kesin teşhis değil,
problemin kaynağına ilişkin ipuçlarıdır.

!!! success "DevOps yaklaşımı"

    Bir bağlantı hatasında hemen
    uygulama kodunu değiştirmek yerine
    sorunun hangi katmanda olduğunu araştır.

    IP Address -> Routing -> Firewall
    -> Port -> Application

    Bu kontroller sistematik troubleshooting
    yapmamıza yardımcı olur.

---

## 22. Mini Lab — Python ile Subnet Hesaplama

Python'un standart kütüphanesinde bulunan
ipaddress modülünü kullanarak subnet
hesaplamaları yapabiliriz.

Ek bir paket yüklememiz gerekmez.

```python
import ipaddress

network = ipaddress.ip_network("192.168.1.0/26")

print("Network:", network.network_address)
print("Broadcast:", network.broadcast_address)
print("Subnet Mask:", network.netmask)
print("Total Addresses:", network.num_addresses)

hosts = list(network.hosts())

print("First Host:", hosts[0])
print("Last Host:", hosts[-1])
print("Usable Hosts:", len(hosts))
```

Beklenen çıktı:

```text
Network: 192.168.1.0

Broadcast: 192.168.1.63

Subnet Mask: 255.255.255.192

Total Addresses: 64

First Host: 192.168.1.1

Last Host: 192.168.1.62

Usable Hosts: 62
```

Bu örnekte ağ küçük olduğu için host
adreslerini listeye dönüştürüyoruz.

Çok büyük ağlarda bütün adresleri
belleğe almak yerine doğrudan
hesaplama yapılmalıdır.

### İki IP'nin aynı ağda olup olmadığını kontrol etmek

```python
import ipaddress

network = ipaddress.ip_network("192.168.1.0/26")

print(ipaddress.ip_address("192.168.1.10") in network)

print(ipaddress.ip_address("192.168.1.70") in network)
```

Beklenen çıktı:

```text
True

False
```

### Bir ağı dört subnet'e bölmek

```python
import ipaddress

network = ipaddress.ip_network("192.168.1.0/24")

for subnet in network.subnets(new_prefix=26):
    print(subnet)
```

Beklenen çıktı:

```text
192.168.1.0/26

192.168.1.64/26

192.168.1.128/26

192.168.1.192/26
```

### İki ağın çakışıp çakışmadığını kontrol etmek

```python
import ipaddress

network1 = ipaddress.ip_network("192.168.1.0/24")

network2 = ipaddress.ip_network("192.168.1.0/26")

print(network1.overlaps(network2))
```

Beklenen çıktı:

```text
True
```

!!! success "DevOps bağlantısı"

    Python ile ağ aralıklarının kontrol
    edilmesi, IP doğrulama ve altyapı
    otomasyonu gibi işlemler gerçekleştirilebilir.

---

## 23. Sözlü Mülakat Soruları

??? question "Subnetting nedir?"

    Büyük bir IP ağının daha küçük alt
    ağlara bölünmesi işlemidir.

??? question "Subnetting neden kullanılır?"

    IP adreslerini verimli kullanmak,
    ağ yönetimini kolaylaştırmak ve
    ağ segmentasyonu sağlamak için kullanılır.

??? question "Subnet mask ne işe yarar?"

    IPv4 adresinin network ve host
    bölümlerini belirlemeye yardımcı olur.

??? question "CIDR nedir?"

    Sınıfsız IP adresleme ve yönlendirme
    yöntemidir.

    Ağ prefix uzunluğunu belirtmek için
    /24 gibi gösterimler kullanılır.

??? question "/24 ne anlama gelir?"

    IPv4 adresinin ilk 24 bitinin
    network prefix olduğunu belirtir.

??? question "/24 ağında kaç kullanılabilir IP vardır?"

    Geleneksel IPv4 subnet'inde 254
    kullanılabilir host adresi vardır.

??? question "/26 ağında kaç kullanılabilir IP vardır?"

    32 - 26 = 6 host biti vardır.

    2^6 - 2 = 62 kullanılabilir host
    adresi bulunur.

??? question "/16 mı daha büyüktür, /24 mü?"

    /16 daha büyüktür çünkü host
    adresleri için daha fazla bit ayrılmıştır.

??? question "Network Address nedir?"

    Bir subnet'in kendisini tanımlayan
    adrestir.

??? question "Broadcast Address nedir?"

    IPv4 subnet'indeki tüm host'lara
    yönelik broadcast iletişiminde
    kullanılan adrestir.

??? question "Broadcast Domain nedir?"

    Layer 2 broadcast mesajının
    ulaşabildiği ağ alanıdır.

??? question "Switch broadcast trafiğini iletir mi?"

    Evet. Aynı VLAN içerisindeki uygun
    portlara iletir.

    Frame'in geldiği porta geri göndermez.

??? question "Router broadcast domain'leri ayırır mı?"

    Evet. Router normal koşullarda
    yerel broadcast trafiğini diğer
    ağlara iletmez.

??? question "Büyük broadcast domain neden problem oluşturur?"

    Gereksiz broadcast trafiği ağ
    kaynaklarını tüketebilir ve
    cihazların işlem yükünü artırabilir.

??? question "Broadcast Storm nedir?"

    Broadcast trafiğinin kontrolsüz
    şekilde artarak ağ kaynaklarını
    tüketmesidir.

??? question "Network Segmentation nedir?"

    Bir ağın daha küçük, yönetilebilir
    ve kontrol edilebilir bölümlere
    ayrılmasıdır.

??? question "VLAN nedir?"

    Fiziksel ağ altyapısının mantıksal
    Layer 2 ağlarına ayrılmasını sağlayan
    teknolojidir.

??? question "VLAN hangi OSI katmanında çalışır?"

    Layer 2, Data Link Layer.

??? question "VLAN ve Subnet arasındaki fark nedir?"

    VLAN Layer 2 seviyesinde ağ ayrımı
    sağlar.

    Subnet Layer 3 seviyesinde IP
    ağlarının ayrılmasını sağlar.

??? question "Access Port ve Trunk Port farkı nedir?"

    Access Port genellikle tek bir VLAN
    ile ilişkilendirilir.

    Trunk Port birden fazla VLAN'ın
    trafiğini taşıyabilir.

??? question "802.1Q nedir?"

    Ethernet frame'lerine VLAN bilgisi
    eklenmesini sağlayan standarttır.

??? question "Farklı VLAN'lar nasıl iletişim kurar?"

    Inter-VLAN Routing kullanılarak
    Layer 3 seviyesinde iletişim
    kurulabilir.

??? question "Subnetting broadcast domain'leri otomatik olarak ayırır mı?"

    Hayır. VLAN, fiziksel ağ ayrımı
    veya uygun Layer 3 ağ sınırları
    gibi mekanizmalar gerekir.

??? question "Default Gateway nedir?"

    Daha özel bir rota bulunmadığında
    farklı ağlardaki hedeflere ulaşmak
    için kullanılan varsayılan
    yönlendirme noktasıdır.

??? question "0.0.0.0/0 ne anlama gelir?"

    Bütün IPv4 adreslerini kapsayan
    CIDR ifadesidir.

    Routing tablosunda default route
    olarak kullanılabilir.

??? question "/32 ne anlama gelir?"

    Tek bir IPv4 adresini belirtir.

??? question "Docker ağları neden çakışmamalıdır?"

    Çakışan IP aralıkları routing
    ve bağlantı problemlerine
    neden olabilir.

??? question "AWS VPC nedir?"

    AWS üzerinde oluşturulan mantıksal
    olarak izole edilmiş sanal ağdır.

??? question "AWS'de public ve private subnet farkı nedir?"

    Public subnet'in Internet Gateway'e
    doğrudan rotası vardır.

    Private subnet'in yoktur.

??? question "AWS /24 subnet'inde kaç kullanılabilir IPv4 adresi vardır?"

    AWS standart IPv4 subnet'lerinde
    beş adres ayırdığı için 251
    kullanılabilir adres bulunur.

??? question "Subnetting tek başına güvenlik sağlar mı?"

    Hayır. Routing, firewall ve erişim
    kuralları da uygun şekilde
    yapılandırılmalıdır.

??? question "Blast Radius nedir?"

    Bir arıza veya güvenlik olayından
    etkilenen sistemlerin kapsamıdır.

??? question "Veritabanını neden ayrı bir ağda tutabiliriz?"

    Erişimi kontrol etmek, saldırı
    yüzeyini azaltmak ve servisleri
    birbirinden ayırmak için.

??? question "Backend farklı subnet'teki veritabanına bağlanamıyor. Ne yaparsın?"

    Öncelikle IP adreslerini ve CIDR
    bilgilerini kontrol ederim.

    ip route ile routing tablosunu
    incelerim.

    ping ile IP erişimini test ederim.

    nc ile database portunu kontrol ederim.

    Firewall ve erişim kurallarını incelerim.

    Son olarak database servisinin
    çalışıp çalışmadığını kontrol ederim.

---

## Quick Reference — Hap Bilgiler

| Kavram | Hatırlanması gereken |
|---|---|
| Subnet | Alt ağ |
| Subnetting | Ağı alt ağlara bölmek |
| Subnet Mask | Network ve host ayrımı |
| CIDR | Network prefix gösterimi |
| /16 | 65.536 toplam adres |
| /24 | 256 toplam adres |
| /25 | 128 toplam adres |
| /26 | 64 toplam adres |
| /27 | 32 toplam adres |
| /28 | 16 toplam adres |
| /32 | Tek IP adresi |
| 0.0.0.0/0 | Tüm IPv4 adresleri |
| Network Address | Ağın adresi |
| Broadcast Address | IPv4 yayın adresi |
| Broadcast Domain | Broadcast mesajının ulaşabildiği alan |
| Broadcast Storm | Kontrolsüz broadcast trafiği |
| Default Gateway | Varsayılan yönlendirme noktası |
| Network Segmentation | Ağın yönetilebilir bölümlere ayrılması |
| VLAN | Mantıksal Layer 2 ağ ayrımı |
| Access Port | Genellikle tek VLAN bağlantısı |
| Trunk Port | Birden fazla VLAN trafiğini taşır |
| 802.1Q | VLAN etiketleme standardı |
| Inter-VLAN Routing | VLAN'lar arası IP iletişimi |
| Blast Radius | Arızadan etkilenen sistemlerin kapsamı |
| VPC | Sanal özel ağ |
| Overlapping Subnets | Çakışan ağ aralıkları |

### Önemli Linux komutları

| Komut | Görevi |
|---|---|
| ip addr | IP adreslerini gösterir |
| ip -br addr | IP adreslerini kısa formatta gösterir |
| ip route | Routing tablosunu gösterir |
| ip route get | Hedef için kullanılan rotayı gösterir |
| ip neigh | Komşu ağ bilgilerini gösterir |
| ping | ICMP erişimini test eder |
| nc -vz | TCP port bağlantısını test eder |
| ss -lnt | Dinleyen TCP portlarını gösterir |
| docker network ls | Docker ağlarını listeler |
| docker network inspect | Docker ağının detaylarını gösterir |

Linux komutları Linux veya uygun bir
WSL ortamında çalıştırılabilir.

Bazı komutların kullanılabilmesi için
ilgili paketlerin kurulu olması gerekir.

Docker komutları için Docker Engine
veya Docker Desktop çalışıyor olmalıdır.

!!! success "DevOps için mutlaka öğren"

    CIDR değerlerinin anlamı.

    Subnet hesaplamaları.

    IP adreslerinin aynı ağda olup
    olmadığını belirleme.

    Default Gateway mantığı.

    Broadcast Domain mantığı.

    Network Segmentation.

    VLAN ve Subnet arasındaki fark.

    Public ve Private Subnet farkı.

    Docker ve VPN ağlarının çakışması.

    0.0.0.0/0 ve /32 ifadelerinin
    güvenlik açısından önemi.

    Sistematik network troubleshooting.

---

## Kaynaklar

**Cisco Networking Essentials 3.0**

- Module 9 — IPv4 and Network Segmentation
- Section 9.3 — Network Segmentation

Broadcast Domain, Broadcast Traffic,
Subnetting ve Network Segmentation
konuları Cisco eğitim dokümanı temel
alınarak hazırlanmıştır.

VLAN, Access Port, Trunk Port, IEEE 802.1Q,
Inter-VLAN Routing, Broadcast Storm,
Blast Radius, CIDR hesaplamaları, AWS,
Docker, Kubernetes, Python uygulamaları,
Linux komutları ve gerçek hayat örnekleri
DevOps odaklı tamamlayıcı çalışma notlarıdır.
