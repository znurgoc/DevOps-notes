# Network Devices — Ağ Cihazları

Ağ cihazları, bilgisayarların ve sunucuların birbirleriyle
iletişim kurmasını sağlayan fiziksel veya sanal bileşenlerdir.

## 1. End Devices ve Intermediary Devices

### End Devices (Uç Cihazlar)

Verinin kaynağı veya hedefi olan cihazlardır.

- Bilgisayar
- Sunucu
- Akıllı telefon
- Sanal makine

### Intermediary Devices (Ara Cihazlar)

Uç cihazlar arasındaki veri iletişimini sağlayan
ve yöneten cihazlardır.

- Router
- Switch
- Access Point

!!! tip "Akılda kalsın"
    Uç cihazlar veriyi gönderir veya alır.
    Ara cihazlar verinin hedefe ulaşmasına yardımcı olur.

---

## 2. Switch (Anahtar)

Aynı yerel ağdaki cihazları birbirine bağlayan
ve Ethernet frame'lerini ileten ağ cihazıdır.

### Nasıl çalışır?

Switch, cihazların MAC adreslerini öğrenerek
MAC Address Table adı verilen bir tablo oluşturur.

Bu tablo sayesinde hedef MAC adresini bildiğinde
veriyi ilgili porta yönlendirir.

Temel olarak OSI modelinin 2. katmanında
(Data Link Layer) çalışır.

### Gerçek hayat örneği

Bir apartmanda her dairenin farklı bir numarası
olduğunu düşünelim.

Postacı, mektubu bütün dairelere bırakmak yerine
doğru daireye teslim eder.

Switch de benzer şekilde veriyi ilgili cihaza iletir.

### DevOps örneği

Bir veri merkezinde aynı yerel ağda bulunan:

- Web sunucusu
- Backend sunucusu
- Veritabanı sunucusu

switch üzerinden haberleşebilir.

Sanal makinelerde de fiziksel switch yerine
virtual switch kullanılabilir.

!!! note "Bilinmesi gereken"
    Switch temel olarak MAC adresleriyle çalışır.
    Layer 3 switch'ler ayrıca routing yapabilir.

---

## 3. Router (Yönlendirici)

Farklı ağları birbirine bağlayan ve IP paketlerini
hedef ağa doğru yönlendiren cihazdır.

### Nasıl çalışır?

Router, paketin hedef IP adresini inceler.

Routing Table (yönlendirme tablosu) üzerinden
paketin hangi yola gönderileceğini belirler.

OSI modelinin 3. katmanında (Network Layer) çalışır.

### Gerçek hayat örneği

Switch'i bir apartmanın içindeki posta dağıtımı,
router'ı ise farklı şehirler arasındaki posta
dağıtım merkezi gibi düşünebiliriz.

Switch aynı yerel ağdaki iletişimi sağlar.
Router farklı ağlar arasındaki iletişimi sağlar.

### DevOps örneği

Bir şirketin iki farklı ağı olduğunu düşünelim:

- Uygulama ağı: 192.168.1.0/24
- Veritabanı ağı: 192.168.2.0/24

Bu ağlar arasındaki iletişim için routing gerekir.

Router veya sanal yönlendirme bileşenleri,
paketlerin doğru ağa ulaşmasını sağlar.

Ancak firewall kuralları bu iletişime izin vermelidir.

AWS ve Azure gibi bulut platformlarında da
sanal yönlendirme mekanizmaları kullanılır.

---

## 4. Router ve Switch Arasındaki Fark

| Özellik | Switch | Router |
|---|---|---|
| Temel görevi | Aynı ağdaki cihazları bağlamak | Farklı ağları bağlamak |
| Kullandığı adres | MAC adresi | IP adresi |
| OSI katmanı | Layer 2 | Layer 3 |
| İlettiği veri | Frame | Packet |
| Kullandığı tablo | MAC Address Table | Routing Table |

Bu karşılaştırma klasik Layer 2 switch ve
router için geçerlidir.

!!! tip "Akılda kalsın"
    Switch = Ağ içi iletişim.

    Router = Ağlar arası iletişim.

---

## 5. NIC — Network Interface Card

Bir cihazın ağa bağlanmasını sağlayan ağ
arayüzü donanımıdır.

Network Adapter veya Network Interface
olarak da adlandırılabilir.

Fiziksel veya sanal olabilir.

### Gerçek hayat örneği

Bir bilgisayarın Ethernet kablosuyla veya
Wi-Fi üzerinden ağa bağlanabilmesi için
uygun bir ağ adaptörüne ihtiyacı vardır.

### DevOps örneği

Bir Linux sunucusunda birden fazla ağ arayüzü
bulunabilir.

Örneğin:

- Bir arayüz uygulama trafiği için.
- Bir arayüz yönetim trafiği için.
- Bir arayüz özel ağ bağlantısı için.

Linux'ta karşılaşabileceğimiz bazı arayüz isimleri:

| Arayüz | Açıklama |
|---|---|
| eth0 | Ethernet arayüzü için kullanılan isimlerden biri |
| ens33 | Ethernet arayüzü için kullanılan diğer bir isim |
| lo | Loopback arayüzü |
| wlan0 | Kablosuz ağ arayüzü için kullanılan isimlerden biri |
| docker0 | Docker'ın varsayılan bridge arayüzü |

Arayüz isimleri sisteme ve yapılandırmaya göre değişebilir.

### Önemli Linux komutları

```bash
ip link show
```

Ağ arayüzlerini ve bağlantı durumlarını gösterir.

```bash
ip addr show
```

Ağ arayüzlerini, IP ve MAC adreslerini gösterir.

```bash
ip -br addr
```

Ağ arayüzlerini ve IP adreslerini kısa formatta gösterir.

!!! tip "DevOps bağlantısı"
    Bir sunucuya erişemediğimizde ilk kontrollerden
    biri ağ arayüzünün durumunu ve IP adresini
    incelemektir.

---

## 6. Access Point (AP)

Kablosuz cihazların yerel ağa bağlanmasını
sağlayan ağ cihazıdır.

### Gerçek hayat örneği

Bir üniversitede farklı katlara yerleştirilen
Wi-Fi erişim noktaları sayesinde öğrenciler
üniversitenin ağına bağlanabilir.

### Router ile farkı

Access Point kablosuz ağ erişimi sağlar.

Router farklı ağlar arasında yönlendirme yapar.

Ev tipi kablosuz router'lar bu iki görevi
aynı cihaz içerisinde gerçekleştirebilir.

---

## 7. Modem

İnternet servis sağlayıcısının kullandığı
iletişim ortamı ile yerel ağ arasındaki
sinyal dönüşümünü sağlayan cihazdır.

### ISP nedir?

Internet Service Provider (İnternet Servis Sağlayıcısı),
internete erişim hizmeti sunan kuruluştur.

### Modem ve Router farkı

- Modem: Servis sağlayıcısının bağlantı ortamına erişim sağlar.
- Router: Farklı ağlar arasında veri yönlendirir.
- Switch: Yerel ağdaki cihazları birbirine bağlar.
- Access Point: Kablosuz ağ erişimi sağlar.

Evde modem olarak adlandırdığımız cihazlar
çoğunlukla bu işlevlerden birkaçını bir arada sunar.

---

## 8. Virtual Network Devices

DevOps ortamlarında ağ cihazlarının her zaman
fiziksel olması gerekmez.

Yazılım tabanlı ağ bileşenleri de kullanılabilir.

| Bileşen | Görevi |
|---|---|
| Virtual Switch | Sanal makineler arasında ağ iletişimi |
| Virtual NIC | Sanal makinenin ağ arayüzü |
| Linux Bridge | Ağ arayüzlerini Layer 2 seviyesinde bağlamak |
| Virtual Router | Sanal ağlar arasında yönlendirme |

### Docker örneği

Docker, Linux üzerinde varsayılan bridge ağını
kullanarak container'ların birbirleriyle
haberleşmesini sağlayabilir.

```bash
docker network ls
```

Docker ağlarını listeler.

```bash
docker network inspect bridge
```

Varsayılan bridge ağının yapılandırmasını gösterir.

Bu komutların çalışması için Docker'ın kurulu
ve çalışıyor olması gerekir.

Docker Networking bölümünde bu konuyu
daha ayrıntılı inceleyeceğiz.

---

## 9. Mini Lab — Ağ Sorunu Tespit Etme

### Senaryo

Bir Linux sunucusunun internete erişemediğini düşünelim.

Sorunun nereden kaynaklandığını araştırıyoruz.

### Adım 1 — Ağ arayüzlerini kontrol et

```bash
ip link show
```

İlgili ağ arayüzü aktif mi?

### Adım 2 — IP adresini kontrol et

```bash
ip addr show
```

Sunucu uygun bir IP adresine sahip mi?

### Adım 3 — Routing tablosunu kontrol et

```bash
ip route
```

Default route (varsayılan rota) var mı?

Örnek çıktı:

```text
default via 192.168.1.1 dev eth0
```

Bu çıktı, daha özel bir rota bulunmadığında
paketlerin 192.168.1.1 adresindeki gateway'e
eth0 arayüzü üzerinden gönderileceğini belirtir.

### Adım 4 — Gateway erişimini test et

```bash
ping -c 4 192.168.1.1
```

Kendi sistemindeki gateway adresini kullanmalısın.

### Adım 5 — Harici IP adresine erişimi test et

```bash
ping -c 4 1.1.1.1
```

### Adım 6 — Alan adı üzerinden erişimi test et

```bash
curl -I https://example.com
```

IP adresine erişebildiğimiz halde alan adı
üzerinden erişemiyorsak DNS ayarlarını da
kontrol etmeliyiz.

!!! warning "Önemli"
    Ping başarısızlığı tek başına ağın çalışmadığını
    kanıtlamaz. ICMP trafiği engellenmiş olabilir.

    Curl hatası da DNS, TCP, TLS veya HTTP
    kaynaklı olabilir. Hata mesajı incelenmelidir.

---

## 10. Sözlü Mülakat Soruları

??? question "Router nedir?"
    Farklı ağları birbirine bağlayan ve IP paketlerini
    hedef ağa doğru yönlendiren cihazdır.

??? question "Switch nedir?"
    Yerel ağdaki cihazları birbirine bağlayan ve
    Ethernet frame'lerini ileten cihazdır.

??? question "Router ve switch arasındaki temel fark nedir?"
    Klasik switch MAC adresleriyle ağ içi iletişim,
    router IP adresleriyle ağlar arası iletişim sağlar.

??? question "Switch hangi OSI katmanında çalışır?"
    Klasik switch Layer 2, yani Data Link katmanında
    çalışır. Layer 3 switch'ler routing de yapabilir.

??? question "Router hangi tabloyu kullanır?"
    Routing Table, yani yönlendirme tablosunu kullanır.

??? question "NIC nedir?"
    Bir cihazın ağa bağlanmasını sağlayan fiziksel
    veya sanal ağ arayüzüdür.

??? question "Ağ cihazlarının fiziksel olması zorunlu mudur?"
    Hayır. Virtual switch, virtual router ve virtual NIC
    gibi sanal ağ bileşenleri kullanılabilir.

??? question "Linux sunucusunun IP adresini nasıl öğrenirsin?"
    ip addr show veya ip -br addr komutuyla öğrenirim.

??? question "Linux sunucusunun routing tablosunu nasıl görürsün?"
    ip route komutunu kullanırım.

??? question "Bir sunucu internete erişemiyorsa ilk neyi kontrol edersin?"
    Ağ arayüzünü, IP adresini, routing tablosunu,
    gateway erişimini ve ardından DNS gibi diğer
    bileşenleri kontrol ederim.

??? question "Access Point ve router aynı şey midir?"
    Hayır. Access Point kablosuz ağ erişimi sağlar.
    Router farklı ağlar arasında yönlendirme yapar.

---

## Quick Reference — Hap Bilgiler

| Kavram | Hatırlanması gereken |
|---|---|
| End Device | Verinin kaynağı veya hedefi |
| Intermediary Device | Ağ iletişimini sağlayan ara cihaz |
| Switch | MAC — Layer 2 |
| Router | IP — Layer 3 |
| NIC | Ağ arayüzü |
| Access Point | Kablosuz ağ erişimi |
| Modem | Servis sağlayıcısı bağlantısı |
| ISP | İnternet servis sağlayıcısı |
| Virtual Switch | Sanal ağ anahtarı |
| ip addr | IP ve ağ arayüzü bilgileri |
| ip link | Ağ arayüzlerinin durumu |
| ip route | Yönlendirme tablosu |

---

**Kaynak:** Cisco Networking Essentials 3.0,
Module 2 ve Module 4 — Ağ bileşenleri.

Sanal ağ cihazları, ayrıntılı çalışma mantığı,
DevOps senaryoları, Linux komutları ve mülakat
soruları ek çalışma notlarıdır.

---

## 11. MAC Address

MAC (Media Access Control) Address, ağ arayüzlerini Data Link Layer seviyesinde tanımlamak için kullanılan adrestir.

Ethernet ağlarında genellikle 48 bit uzunluğundadır ve hexadecimal olarak gösterilir.

Örnek:

`00:1A:2B:3C:4D:5E`

Switch cihazları Ethernet frame'lerini iletirken MAC adreslerinden yararlanır.

## IP Address ve MAC Address Farkı

| IP Address | MAC Address |
|---|---|
| Layer 3 | Layer 2 |
| Mantıksal adres | Ağ arayüzü adresi |
| Router tarafından kullanılır | Switch tarafından kullanılır |
| Ağlar arasında iletişim sağlar | Yerel ağda frame iletiminde kullanılır |
| Değişebilir | Yazılımsal olarak da değiştirilebilir |

!!! tip "Akılda Kalsın"

    IP adresi, verinin hangi ağdaki hedefe ulaşacağını belirlemeye yardımcı olur.

    MAC adresi, Ethernet üzerindeki bir sonraki yerel hedefe frame gönderilmesini sağlar.

---

## ARP (Address Resolution Protocol)

ARP, yerel ağda bilinen bir IPv4 adresine karşılık gelen MAC adresini bulmak için kullanılan protokoldür.

Bir cihaz hedefin IPv4 adresini biliyor olabilir. Ancak Ethernet frame'ini gönderebilmek için hedefin veya bir sonraki ağ cihazının MAC adresine de ihtiyaç duyar.

ARP bu ihtiyacı karşılar.

## ARP Nasıl Çalışır?

Aynı yerel ağda bulunan iki Linux sunucusu düşünelim.

| Cihaz | IP Address | MAC Address |
|---|---|---|
| Server A | 192.168.1.10 | 00:AA:AA:AA:AA:01 |
| Server B | 192.168.1.20 | 00:BB:BB:BB:BB:02 |

Server A, Server B ile iletişim kurmak istiyor ancak MAC adresini bilmiyor.

### 1. ARP Request

Server A yerel ağa broadcast mesajı gönderir.

Mesajın anlamı:

192.168.1.20 IP adresi kime ait?

MAC adresini bana bildir.

ARP Request için kullanılan Ethernet broadcast adresi:

`FF:FF:FF:FF:FF:FF`

### 2. ARP Reply

Server B, kendi MAC adresini Server A'ya bildirir.

Bu cevap normal koşullarda unicast olarak gönderilir.

### 3. ARP Cache

Server A öğrendiği IP ve MAC adresi eşleşmesini geçici olarak saklar.

### 4. Data Transmission

Server A artık Server B'ye uygun Ethernet frame'lerini gönderebilir.

---

## ARP Cache Nedir?

Öğrenilen IPv4 ve MAC adresi eşleşmelerinin geçici olarak saklandığı tablodur.

Her iletişim öncesinde yeniden ARP Request gönderilmesini önlemeye yardımcı olur.

Örnek:

| IP Address | MAC Address |
|---|---|
| 192.168.1.1 | 00:AA:BB:CC:DD:01 |
| 192.168.1.20 | 00:BB:BB:BB:BB:02 |

### Linux Üzerinde ARP Tablosunu Görüntüleme

```bash
ip neigh
```

Alternatif eski komut:

```bash
arp -a
```

### Windows Üzerinde ARP Tablosunu Görüntüleme

```powershell
arp -a
```

!!! tip "DevOps İçin Önemli"

    Modern Linux sistemlerinde ip neigh komutunu öğrenmek daha faydalıdır.

---

## Hedef Farklı Bir Ağdaysa Ne Olur?

Server A'nın IP adresi:

`192.168.1.10/24`

Default Gateway:

`192.168.1.1`

Uzak sunucunun IP adresi:

`10.0.0.20`

Server A, uzak sunucunun MAC adresini ARP ile bulmaya çalışmaz.

Bunun yerine default gateway'in MAC adresini öğrenir ve Ethernet frame'ini gateway'e gönderir.

IP paketinin hedef adresi uzak sunucunun IP adresi olarak kalır.

!!! warning "Çok Önemli"

    ARP yerel bağlantıda çalışır.

    Router cihazları normal koşullarda ARP broadcast mesajlarını başka ağlara iletmez.

---

## ARP ve DNS Farkı

| ARP | DNS |
|---|---|
| IPv4 adresinden MAC adresini bulur | Alan adından IP adresini bulabilir |
| Yerel ağda çalışır | Yerel ve uzak DNS sunucularıyla çalışabilir |
| Ethernet iletişiminde kullanılır | İsim çözümlemesinde kullanılır |

Örnek DNS çözümlemesi:

`example.com -> 93.184.216.34`

Örnek ARP çözümlemesi:

`192.168.1.1 -> 00:AA:BB:CC:DD:01`

---

## ARP Spoofing

ARP mesajlarının güvenilirliğini kötüye kullanan bir ağ saldırısı türüdür.

Saldırgan, sahte IP ve MAC adresi eşleşmeleri oluşturarak ağ trafiğinin yanlış cihaza yönlendirilmesine neden olabilir.

Olası sonuçları:

- Ağ trafiğinin ele geçirilmesi.
- Man-in-the-Middle saldırıları.
- Bağlantı kesintileri.

Korunma yöntemleri:

- Network Segmentation.
- Dynamic ARP Inspection destekleyen ağ cihazları.
- Ağ trafiğinin izlenmesi.
- HTTPS ve SSH gibi şifreli protokollerin kullanılması.

Şifreleme, ARP Spoofing saldırısını doğrudan engellemez ancak iletişim içeriğinin korunmasına yardımcı olur.

---

## IPv6 ve ARP

IPv6, ARP protokolünü kullanmaz.

Bunun yerine NDP (Neighbor Discovery Protocol) mekanizmasından yararlanır.

NDP, ICMPv6 mesajlarını kullanır.

---

## Gerçek Hayatta DevOps — Troubleshooting

Bir şirketin aynı yerel ağda bulunan iki Linux sunucusunun iletişim kuramadığını düşünelim.

Server A:

`192.168.1.10`

Server B:

`192.168.1.20`

### 1. IP adresini kontrol et

```bash
ip addr
```

### 2. Routing Table kontrol et

```bash
ip route
```

### 3. Bağlantıyı test et

```bash
ping -c 4 192.168.1.20
```

### 4. Neighbor Table kontrol et

```bash
ip neigh
```

Örnek çıktı:

```text
192.168.1.20 dev eth0 FAILED
```

FAILED durumu, komşu adresinin çözümlenemediğini gösterebilir.

Olası nedenler:

- Hedef sunucu kapalı olabilir.
- Yanlış IP adresi kullanılmış olabilir.
- Ağ arayüzü çalışmıyor olabilir.
- VLAN yapılandırması hatalı olabilir.
- Layer 2 bağlantı problemi olabilir.

!!! note "Troubleshooting"

    Ping başarısızlığı tek başına ARP problemi olduğunu kanıtlamaz.

    Firewall, routing veya ICMP kısıtlamaları da kontrol edilmelidir.

---

## Sözlü Mülakat Soruları

??? question "ARP nedir?"

    Yerel ağda bilinen IPv4 adresine karşılık gelen MAC adresini bulmak için kullanılan protokoldür.

??? question "ARP Request hangi iletişim türünü kullanır?"

    Broadcast.

??? question "ARP Reply hangi iletişim türünü kullanır?"

    Normal koşullarda Unicast.

??? question "ARP Cache ne işe yarar?"

    Öğrenilen IPv4 ve MAC adresi eşleşmelerini geçici olarak saklar.

??? question "ARP ve DNS arasındaki fark nedir?"

    DNS alan adını IP adresine çözümleyebilir. ARP ise yerel ağdaki IPv4 adresine karşılık gelen MAC adresini bulur.

??? question "Uzak bir ağdaki sunucuya erişirken hangi MAC adresi kullanılır?"

    Yerel Ethernet bağlantısında bir sonraki ağ cihazının, genellikle default gateway'in MAC adresi kullanılır.

??? question "Linux üzerinde ARP tablosunu nasıl incelersin?"

    ip neigh komutu ile.

??? question "IPv6 ARP kullanır mı?"

    Hayır. IPv6, Neighbor Discovery Protocol kullanır.
