---

## 20. DHCP (Dynamic Host Configuration Protocol)

Ağa bağlanan cihazların gerekli ağ yapılandırma
bilgilerini otomatik olarak almasını sağlayan
protokoldür.

DHCP sayesinde her cihazın ağ ayarlarını
manuel olarak yapılandırmak gerekmez.

### DHCP hangi bilgileri sağlar?

- IP Address
- Subnet Mask
- Default Gateway
- DNS Server
- Lease Time

Lease Time, IP adresinin istemciye ne kadar
süreyle tahsis edildiğini belirtir.

### Gerçek hayat örneği

Bir otele giriş yaptığımızı düşünelim.

Otel resepsiyonu bize uygun bir oda verir.
Hangi odada kalacağımızı kendimiz belirlemek
zorunda değiliz.

DHCP sunucusu da benzer şekilde ağa bağlanan
cihazlara uygun IP adresleri tahsis eder.

- Otel resepsiyonu: DHCP Server.
- Müşteri: DHCP Client.
- Oda numarası: IP Address.
- Konaklama süresi: Lease Time.

### Gerçek DevOps örneği

Bir şirketin altyapısında 100 sanal makine
oluşturulduğunu düşünelim.

Her makineye manuel olarak IP adresi vermek
zaman alır ve yapılandırma hatalarına
neden olabilir.

DHCP kullanılarak ağ yapılandırması
otomatik olarak sağlanabilir.

---

## 21. DHCP DORA Süreci

Bir istemcinin DHCP üzerinden ilk kez IPv4
adresi alması genellikle dört aşamada gerçekleşir.

### 1. Discover

İstemci ağda DHCP sunucusu arar.

Henüz kullanılabilir bir IPv4 adresi olmadığı
için başlangıçta broadcast mesajı gönderir.

### 2. Offer

DHCP sunucusu istemciye uygun bir IP adresi
ve ağ yapılandırma bilgileri teklif eder.

### 3. Request

İstemci seçtiği IP adresi teklifini
kullanmak istediğini bildirir.

### 4. Acknowledge (ACK)

DHCP sunucusu IP adresinin tahsisini onaylar.

İstemci gerekli ağ yapılandırmasını uygular.

### DORA şeması

```text
DHCP Client                 DHCP Server
     |                           |
     |------ Discover ---------->|
     |                           |
     |<------- Offer ------------|
     |                           |
     |------- Request ---------->|
     |                           |
     |<-------- ACK -------------|
     |                           |
     IP yapılandırması tamamlanır.
```

### DHCP port numaraları

| Taraf | Port |
|---|---|
| DHCP Server | UDP 67 |
| DHCP Client | UDP 68 |

!!! tip "Ezberle"

    DORA:

    D = Discover (Keşfet)

    O = Offer (Teklif et)

    R = Request (Talep et)

    A = Acknowledge (Onayla)

---

## 22. DHCP Lease ve DHCP Reservation

### DHCP Lease

DHCP sunucusunun bir IP adresini belirli
bir süre boyunca istemciye tahsis etmesidir.

İstemci, tahsis süresi sona ermeden önce
IP adresinin kullanım süresini yenileyebilir.

Dynamic IP kullanılması, IP adresinin
her bağlantıda mutlaka değişeceği
anlamına gelmez.

### DHCP Reservation

DHCP sunucusunun belirli bir istemciye
her seferinde aynı IP adresini tahsis
edecek şekilde yapılandırılmasıdır.

İstemci, MAC adresi veya ilgili istemci
tanımlayıcısı üzerinden belirlenebilir.

### Gerçek DevOps örneği

Bir monitoring sunucusunun IP adresinin
sürekli aynı kalmasını istiyoruz.

Ancak sunucunun ağ ayarlarını DHCP
üzerinden yönetmek istiyoruz.

DHCP Reservation kullanarak sunucuya
aynı IP adresinin tahsis edilmesini
sağlayabiliriz.

| Yöntem | Açıklama |
|---|---|
| Static IP | IP adresi manuel yapılandırılır |
| Dynamic IP | DHCP otomatik adres tahsis eder |
| DHCP Reservation | DHCP belirli istemciye aynı adresi tahsis eder |

---

## 23. Default Gateway Nedir?

Bir cihazın kendi yerel IP ağı dışındaki
hedeflere ulaşmak için kullandığı varsayılan
yönlendirme noktasıdır.

Genellikle bir router'ın yerel ağdaki
IP adresidir.

Daha özel bir rota bulunmadığında paketler
varsayılan rota üzerinden gönderilir.

### Örnek ağ yapılandırması

```text
IP Address:      192.168.1.10
Subnet Mask:     255.255.255.0
Default Gateway: 192.168.1.1
DNS Server:      8.8.8.8
```

Cihazın bulunduğu ağ:

```text
192.168.1.0/24
```

Cihaz aynı ağdaki 192.168.1.20 adresine
ulaşmak istediğinde normal koşullarda
router üzerinden geçmesi gerekmez.

Ancak 8.8.8.8 gibi farklı bir ağdaki
adrese ulaşmak istediğinde uygun bir
özel rota yoksa default gateway kullanılır.

### Gerçek hayat örneği

Bir sitenin içerisinde bulunan binalar
arasında dolaşmak için sitenin dışına
çıkmamız gerekmez.

Ancak başka bir mahalleye gitmek için
sitenin çıkış kapısını kullanırız.

Default gateway, ağımızın çıkış kapısı
gibi düşünülebilir.

### Linux üzerinde Default Gateway öğrenme

```bash
ip route
```

Örnek çıktı:

```text
default via 192.168.1.1 dev eth0
192.168.1.0/24 dev eth0 scope link
```

Bu çıktıda:

- default: Varsayılan rota.
- via 192.168.1.1: Default gateway adresi.
- dev eth0: Kullanılan ağ arayüzü.

### Gerçek DevOps senaryosu

Bir Linux sunucusu aynı ağdaki veritabanına
bağlanabiliyor ancak internetten yazılım
güncellemelerini indiremiyor.

Olası nedenler:

- Default gateway tanımlanmamış olabilir.
- Gateway adresi yanlış olabilir.
- Router erişilemiyor olabilir.
- NAT veya firewall yapılandırması hatalı olabilir.
- DNS çözümlemesi başarısız olabilir.

Bu durumda ilk kontrollerden biri:

```bash
ip route
```

Belirli bir hedef için hangi rotanın
kullanılacağını öğrenmek için:

```bash
ip route get 8.8.8.8
```

!!! tip "Akılda kalsın"

    IP Address = Benim ağ adresim.

    Subnet Mask = Hangi IP ağına ait olduğum.

    Default Gateway = Diğer ağlara çıkış noktam.

    DNS Server = Alan adlarını çözümleyen sunucu.

---

## 24. DHCP Troubleshooting

Bir cihazın beklenen IP adresini alamadığını
düşünelim.

Örneğin Windows bilgisayarda şu IP adresi
görülüyor:

```text
169.254.20.15
```

Bu adres IPv4 link-local aralığındadır.

Windows, DHCP sunucusundan adres alamadığında
otomatik olarak bu aralıktan adres seçebilir.

Bu mekanizma APIPA (Automatic Private IP
Addressing) olarak bilinir.

### Olası sorunlar

- DHCP sunucusu çalışmıyor olabilir.
- DHCP adres havuzu dolmuş olabilir.
- Ağ arayüzü aktif olmayabilir.
- Sanal makinenin ağ yapılandırması hatalı olabilir.
- DHCP Relay yapılandırması hatalı olabilir.
- İlgili ağ trafiği engelleniyor olabilir.

### Linux üzerinde kontrol

```bash
ip -br addr
ip link show
ip route
```

Bu komutlarla IP adresleri, ağ arayüzleri
ve routing tablosu incelenebilir.

### DHCP trafiğini inceleme

```bash
sudo tcpdump -i any -nn 'udp port 67 or udp port 68'
```

Bu komut DHCPv4 trafiğini incelemeye
yardımcı olur.

Komutu durdurmak için Ctrl+C kullanılır.

DHCP Discover gönderiliyor mu?

DHCP Offer cevabı geliyor mu?

Bu sorular üzerinden problemin hangi
aşamada oluştuğu araştırılabilir.

### Windows üzerinde kontrol

```cmd
ipconfig /all
```

IP adresi, DHCP durumu, subnet mask,
default gateway ve DNS bilgilerini gösterir.

DHCP adresini yenilemek için:

```cmd
ipconfig /renew
```

!!! warning "Önemli"

    169.254.x.x adresi görülmesi tek başına
    kesin bir DHCP arızası kanıtı değildir.

    Bazı sistemler link-local adresleri
    bilinçli olarak kullanabilir.

    Ağ yapılandırmasını değiştiren işlemler
    uzaktan bağlı olduğumuz sunucularda
    bağlantının kesilmesine neden olabilir.

---

## 25. DHCP Relay Nedir?

DHCP istemcilerinin farklı bir IP ağında
bulunan DHCP sunucusuna ulaşmasına yardımcı
olan mekanizmadır.

DHCP Discover mesajı başlangıçta
broadcast olarak gönderilir.

Router'lar normal koşullarda bu broadcast
mesajlarını farklı ağlara iletmez.

DHCP Relay, DHCP mesajlarını ilgili
DHCP sunucusuna aktarabilir.

### Gerçek DevOps örneği

Bir şirketin üç farklı subnet'i olsun:

```text
Backend Network:    192.168.10.0/24
Database Network:   192.168.20.0/24
Monitoring Network: 192.168.30.0/24
```

Her subnet için ayrı DHCP sunucusu
kurmak yerine uygun DHCP Relay
yapılandırmasıyla merkezi bir DHCP
sunucusu kullanılabilir.

Bu sayede ağ yapılandırmasının merkezi
olarak yönetilmesi kolaylaşır.

---

## 26. IPv6 Dual Stack

Bir cihazın veya ağın IPv4 ve IPv6
protokollerini aynı anda desteklemesidir.

IPv4 ve IPv6 arasında geçiş sürecinde
kullanılan yöntemlerden biridir.

### Örnek

Bir sunucunun hem IPv4 hem de IPv6
adresi olabilir.

```text
IPv4: 192.168.1.10
IPv6: 2001:db8::10
```

Bu adresler örnek amaçlı verilmiştir.

Uygun ağ yapılandırmasıyla sunucu
her iki protokol üzerinden de
iletişim kurabilir.

### Gerçek DevOps örneği

Bir web uygulamasına bazı kullanıcılar
erişebilirken bazı kullanıcılar
erişemiyor.

Sunucunun IPv4 bağlantısı düzgün
çalışıyor ancak IPv6 routing veya
firewall yapılandırması hatalı olabilir.

Bu durumda her iki bağlantıyı ayrı
ayrı test etmek gerekir.

```bash
curl -4 -v https://example.com
```

```bash
curl -6 -v https://example.com
```

DNS kayıtlarını kontrol etmek için:

```bash
dig A example.com
dig AAAA example.com
```

IPv6 routing tablosunu incelemek için:

```bash
ip -6 route
```

!!! tip "Akılda kalsın"

    Dual Stack = IPv4 ve IPv6 birlikte çalışır.

    IPv4 üzerinden erişilebilen bir servis,
    IPv6 üzerinden erişilebilir olmak zorunda değildir.

---

## 27. IPv6 Geçiş Yöntemleri

IPv4 ve IPv6 ağlarının birlikte çalışabilmesi
için farklı yöntemler geliştirilmiştir.

| Yöntem | Açıklama |
|---|---|
| Dual Stack | IPv4 ve IPv6 birlikte çalışır |
| Tunneling | IPv6 paketi IPv4 paketi içerisinde taşınabilir |
| Translation | IPv4 ve IPv6 arasında protokol dönüşümü yapılır |

### NAT64

IPv6 kullanan istemcilerin IPv4 kullanan
servislerle iletişim kurmasına yardımcı
olan bir çeviri mekanizmasıdır.

!!! note "DevOps çalışma önceliği"

    Dual Stack konusunu iyi bilmek önemlidir.

    Tunneling ve NAT64 konularının şimdilik
    temel çalışma mantığını bilmek yeterlidir.

---

## 28. IPv6 Link-Local Address

IPv6 ağlarında yalnızca ilgili yerel
bağlantıda kullanılabilen adreslerdir.

IPv6 link-local adres aralığı:

```text
fe80::/10
```

Bu adresler router tarafından farklı
ağlara yönlendirilmez.

IPv6 Neighbor Discovery gibi yerel
ağ işlemlerinde kullanılır.

### Linux üzerinde görüntüleme

```bash
ip -6 addr
```

Örnek çıktı:

```text
inet6 fe80::1234:5678:abcd:1234/64 scope link
```

### IPv4 ve IPv6 Link-local karşılaştırması

| Özellik | IPv4 | IPv6 |
|---|---|---|
| Adres aralığı | 169.254.0.0/16 | fe80::/10 |
| Kullanım | Yerel bağlantı | Yerel bağlantı |
| Router üzerinden iletim | Hayır | Hayır |

!!! warning "Önemli"

    IPv6 link-local adresinin bulunması
    normal bir durumdur.

    Bir IPv6 adresinin fe80 ile başlaması
    DHCP sunucusunun arızalı olduğu
    anlamına gelmez.

---

## 29. Özel IP Adresleri — Özet

| Adres | Anlamı |
|---|---|
| 127.0.0.0/8 | IPv4 loopback adres aralığı |
| 127.0.0.1 | Yaygın IPv4 loopback adresi |
| ::1 | IPv6 loopback adresi |
| 0.0.0.0 | Dinleme adresi olarak tüm IPv4 arayüzleri |
| 0.0.0.0/0 | IPv4 varsayılan rota |
| :: | IPv6 unspecified adresi |
| ::/0 | IPv6 varsayılan rota |
| 169.254.0.0/16 | IPv4 link-local |
| fe80::/10 | IPv6 link-local |
| 255.255.255.255 | IPv4 limited broadcast |
| 224.0.0.0/4 | IPv4 multicast |
| ff00::/8 | IPv6 multicast |

---

## 30. Ek Sözlü Mülakat Soruları

??? question "DHCP nedir?"

    Cihazların IP adresi, subnet mask,
    default gateway ve DNS gibi ağ
    yapılandırma bilgilerini otomatik
    olarak almasını sağlayan protokoldür.

??? question "DHCP DORA süreci nedir?"

    Discover, Offer, Request ve Acknowledge
    aşamalarından oluşan IPv4 adres tahsis
    sürecidir.

??? question "DHCP hangi portları kullanır?"

    DHCPv4 sunucusu UDP 67, istemcisi
    UDP 68 portunu kullanır.

??? question "DHCP Lease nedir?"

    IP adresinin istemciye belirli bir
    süre boyunca tahsis edilmesidir.

??? question "DHCP Reservation nedir?"

    DHCP sunucusunun belirli bir istemciye
    aynı IP adresini tahsis edecek şekilde
    yapılandırılmasıdır.

??? question "Default Gateway nedir?"

    Daha özel bir rota bulunmadığında
    diğer ağlara ulaşmak için kullanılan
    varsayılan yönlendirme noktasıdır.

??? question "Default Gateway olmadan aynı ağdaki cihazlarla iletişim kurulabilir mi?"

    Evet. Yerel ağ yapılandırması doğruysa
    aynı bağlantıdaki cihazlarla iletişim
    kurulabilir.

    Farklı ağlara erişmek için uygun
    routing yapılandırması gerekir.

??? question "169.254.x.x adresi görürsen ne düşünürsün?"

    IPv4 link-local adresidir.

    Otomatik IP yapılandırması bekleniyorsa
    DHCP ve ağ bağlantısını kontrol ederim.

??? question "DHCP Relay ne işe yarar?"

    DHCP istemcilerinin farklı bir ağda
    bulunan DHCP sunucusuyla iletişim
    kurmasına yardımcı olur.

??? question "IPv6 Dual Stack nedir?"

    IPv4 ve IPv6 protokollerinin aynı
    cihazda veya ağda birlikte kullanılmasıdır.

??? question "IPv6 link-local adresi hangi aralıktadır?"

    fe80::/10 aralığındadır.

    Yalnızca ilgili yerel bağlantıda kullanılır.

??? question "IPv4 çalışıyor ancak IPv6 çalışmıyor. Ne yaparsın?"

    IPv6 adresini, routing tablosunu,
    DNS AAAA kayıtlarını ve firewall
    yapılandırmasını kontrol ederim.

    curl -4 ve curl -6 komutlarıyla
    bağlantıları ayrı ayrı test ederim.

??? question "Linux üzerinde DHCP trafiğini nasıl incelersin?"

    tcpdump kullanarak UDP 67 ve UDP 68
    portlarıyla ilişkili trafiği incelerim.

---
