# Network Fundamentals — Ağ Temelleri

## Network (Ağ) nedir?

İki veya daha fazla cihazın veri alışverişi ve kaynak
paylaşımı yapabilmek için birbirine bağlanmasıdır.

İnternet ise birbirine bağlı çok sayıda ağdan oluşur.

### Gerçek hayat örneği

Evde telefonumuzun ve bilgisayarımızın aynı modeme
bağlanması küçük bir ağ oluşturur.

### DevOps örneği

Bir e-ticaret sisteminde web sunucusu, backend sunucusu
ve veritabanı sunucusu ağ üzerinden haberleşir.

Bu bağlantılardan biri kesilirse uygulama düzgün
çalışmayabilir.

---

## Host nedir?

Ağa bağlı olan ve ağ iletişimine doğrudan katılan
uç cihazdır.

Örneğin:

- Bilgisayar
- Sunucu
- Sanal makine (Virtual Machine)
- Akıllı telefon

---

## Client ve Server nedir?

### Client (İstemci)

Bir hizmeti veya bilgiyi talep eden taraftır.

### Server (Sunucu)

Gelen isteklere cevap veren ve hizmet sunan taraftır.

### Gerçek hayat örneği

Bir restoranda müşteri yemek siparişi verir.
Mutfak ise siparişi hazırlayarak müşteriye sunar.

- Müşteri: Client
- Mutfak: Server
- Sipariş: Request
- Hazırlanan yemek: Response

### DevOps örneği

Bir kullanıcı tarayıcı üzerinden Django uygulamasına
erişmek istediğinde tarayıcı sunucuya HTTP isteği gönderir.

Sunucu isteği işler ve kullanıcıya cevap döndürür.

Bir backend sunucusu, veritabanından veri isterken
kendisi de client rolünde olabilir.

!!! tip "Akılda kalsın"
    Client ve server birer roldür.
    Aynı cihaz hem client hem server olabilir.

---

## LAN ve WAN

### LAN — Local Area Network

Sınırlı bir alandaki yerel ağdır.

Örnek: Ev, ofis veya veri merkezindeki yerel ağ.

### WAN — Wide Area Network

Coğrafi olarak uzak ağları birbirine bağlayan geniş
alan ağıdır.

Örnek: Bir şirketin İstanbul ve Ankara ofislerinin
birbirine bağlanması.

### DevOps için önemi

Bir şirketin veritabanı sunucusuna yalnızca özel ağ
üzerinden erişilmesi sağlanabilir.

Böylece veritabanının doğrudan internete açılması
önlenebilir.

---

## Bandwidth (Bant Genişliği)

Bir ağ bağlantısının birim zamanda taşıyabileceği
verinin kapasitesidir.

Genellikle Mbps veya Gbps ile ifade edilir.

## Throughput

Birim zamanda gerçekten aktarılan veri miktarıdır.

Örneğin 100 Mbps kapasiteli bir bağlantıda gerçek
aktarım hızı 75 Mbps olabilir.

## Latency (Gecikme)

Verinin bir noktadan diğerine ulaşması için geçen
süredir. Genellikle milisaniye (ms) ile ölçülür.

### Gerçek hayat örneği

Bir otoyol düşünelim:

- Bandwidth: Yolun taşıyabileceği araç kapasitesi.
- Throughput: Gerçekte geçen araç sayısı.
- Latency: Bir aracın hedefe ulaşma süresi.

### DevOps örneği

Bir CI/CD pipeline'ında büyük bir Docker imajının
indirilmesi düşük throughput nedeniyle uzun sürebilir.

Backend ile veritabanı arasındaki yüksek latency ise
uygulamanın yavaş cevap vermesine neden olabilir.

---

## Mini Lab — Ağ bağlantısını test etmek

Linux terminalinde:

```bash
ping -c 4 example.com
```

ICMP üzerinden erişilebilirliği ve gidiş-dönüş
süresini (RTT) kontrol eder.

```bash
curl -I https://example.com
```

Web sunucusuna HTTP HEAD isteği gönderir ve
cevap başlıklarını gösterir.

!!! warning "Önemli"
    Ping başarısız olsa bile web sunucusu çalışıyor
    olabilir. ICMP trafiği engellenmiş olabilir.

---

## Sözlü Mülakat Soruları

??? question "Host nedir?"
    Ağ iletişimine doğrudan katılan uç cihazdır.

??? question "Client ve server arasındaki fark nedir?"
    Client hizmet talep eder, server hizmet sunar.

??? question "Bir sunucu aynı zamanda client olabilir mi?"
    Evet. Backend sunucusu veritabanına istek
    gönderdiğinde client rolündedir.

??? question "LAN ve WAN arasındaki fark nedir?"
    LAN sınırlı bir alanı kapsar. WAN uzak ağları
    birbirine bağlar.

??? question "Bandwidth ve throughput arasındaki fark nedir?"
    Bandwidth bağlantının kapasitesi, throughput ise
    gerçekleşen veri aktarım hızıdır.

??? question "Bandwidth yüksekse latency mutlaka düşük müdür?"
    Hayır. Kapasite ve gecikme farklı kavramlardır.

??? question "Ping başarılıysa web uygulaması kesin çalışıyor mudur?"
    Hayır. Ağ erişilebilir olabilir ancak web servisi
    durmuş veya ilgili port kapalı olabilir.

---

## Quick Reference — Hap Bilgiler

| Kavram | Anlamı |
|---|---|
| Network | Birbirine bağlı cihazlar |
| Host | Ağ iletişimine katılan uç cihaz |
| Client | İstek gönderen |
| Server | Hizmet sunan |
| Request | İstek |
| Response | Cevap |
| LAN | Yerel ağ |
| WAN | Geniş alan ağı |
| Bandwidth | Bağlantı kapasitesi |
| Throughput | Gerçek veri aktarım hızı |
| Latency | Gecikme |


---

## Bandwidth, Throughput ve Latency

### Bandwidth (Bant Genişliği)

Bir ağ bağlantısının birim zamanda taşıyabileceği teorik veri miktarıdır.

Genellikle şu birimlerle ifade edilir:

- bps: bit/saniye
- Kbps: kilobit/saniye
- Mbps: megabit/saniye
- Gbps: gigabit/saniye

Örneğin 1 Gbps kapasiteli bir ağ bağlantısı, teorik olarak saniyede 1 milyar bit taşıyabilir.

### Throughput (Gerçek Veri Aktarım Hızı)

Ağ üzerinden birim zamanda gerçekten aktarılan veri miktarıdır.

Bandwidth teorik kapasiteyi, throughput ise gerçekleşen aktarım hızını ifade eder.

Throughput değerini etkileyen faktörler:

- Ağ yoğunluğu
- Ağ cihazlarının kapasitesi
- Bağlantı üzerindeki darboğazlar
- Paket kayıpları
- Protokol ek yükleri

### Latency (Gecikme)

Verinin kaynaktan hedefe ulaşması için geçen süredir.

Genellikle milisaniye (ms) cinsinden ifade edilir.

!!! example "Gerçek Hayatta DevOps"

    Bir şirketin sunucusunda aşağıdaki değerler ölçülüyor:

    - Bandwidth: 1000 Mbps
    - Throughput: 200 Mbps
    - Latency: 150 ms

    Ağ bağlantısının kapasitesi yüksek olmasına rağmen gerçek aktarım hızı düşüktür ve gecikme yüksektir.

    Bir DevOps mühendisi ağ yoğunluğunu, paket kayıplarını, bağlantı kalitesini ve ağ üzerindeki darboğazları incelemelidir.

### Aralarındaki Fark

| Kavram | Anlamı |
|---|---|
| Bandwidth | Teorik veri taşıma kapasitesi |
| Throughput | Gerçekleşen veri aktarım hızı |
| Latency | Verinin hedefe ulaşma süresi |

!!! tip "Akılda Kalması İçin"

    Bir otoyol düşünelim.

    - Bandwidth: Yolun taşıyabileceği araç kapasitesi.
    - Throughput: Gerçekte geçen araç sayısı.
    - Latency: Bir aracın hedefine ulaşma süresi.

    Yolun geniş olması, araçların hedeflerine mutlaka hızlı ulaşacağı anlamına gelmez.

## Unicast, Broadcast ve Multicast

Ağ üzerinde verinin hangi alıcılara gönderildiğini ifade eden iletişim türleridir.

### Unicast (Bire Bir İletişim)

Bir cihazın tek bir hedef cihaza veri göndermesidir.

Örnekler:

- Bir web sunucusuna HTTP isteği göndermek.
- SSH ile bir Linux sunucusuna bağlanmak.
- Bir uygulamanın veritabanına sorgu göndermesi.

DevOps ortamlarında en sık karşılaşılan iletişim türüdür.

### Broadcast (Bire Tüm İletişim)

Bir cihazın kendi broadcast domain içerisindeki tüm cihazlara veri göndermesidir.

Örneğin:

192.168.1.0/24 ağının broadcast adresi:

`192.168.1.255`

IPv4 sınırlı broadcast adresi:

`255.255.255.255`

Router cihazları varsayılan olarak broadcast trafiğini diğer ağlara iletmez.

!!! example "Gerçek Hayatta DevOps"

    Yeni açılan bir cihaz henüz IP adresine sahip değildir.

    DHCP sunucusunu bulmak için yerel ağa DHCP Discover broadcast mesajı gönderir.

### Multicast (Bire Seçili Grup İletişimi)

Bir cihazın belirli bir multicast grubuna üye olan cihazlara veri göndermesidir.

IPv4 multicast adres aralığı:

`224.0.0.0 - 239.255.255.255`

Örnek kullanım alanları:

- Canlı yayın sistemleri
- Bazı routing protokolleri
- Multicast destekleyen servis keşif sistemleri

### İletişim Türlerinin Karşılaştırılması

| İletişim Türü | Hedef |
|---|---|
| Unicast | Tek bir cihaz |
| Broadcast | Broadcast domain içerisindeki tüm cihazlar |
| Multicast | Belirli bir cihaz grubu |

!!! warning "Önemli Bilgi"

    IPv6 protokolünde broadcast bulunmaz. Bunun yerine multicast gibi mekanizmalar kullanılır.

## DevOps Mülakat Soruları

??? question "Bandwidth ve Throughput arasındaki fark nedir?"

    Bandwidth teorik veri taşıma kapasitesidir. Throughput ise gerçekte gerçekleşen veri aktarım hızıdır.

??? question "Bandwidth yüksek olmasına rağmen bir uygulama yavaş çalışabilir mi?"

    Evet. Yüksek latency, paket kaybı, ağ yoğunluğu veya uygulama kaynaklı problemler nedeniyle yavaş çalışabilir.

??? question "Latency nedir?"

    Verinin kaynaktan hedefe ulaşması için geçen süredir.

??? question "SSH bağlantısı hangi iletişim türüne örnektir?"

    Unicast.

??? question "Router broadcast trafiğini diğer ağlara iletir mi?"

    Varsayılan olarak hayır.

??? question "DHCP Discover neden broadcast kullanır?"

    İstemci başlangıçta DHCP sunucusunun IP adresini bilmediği için broadcast kullanarak sunucuyu bulmaya çalışır.

??? question "Broadcast ve Multicast arasındaki fark nedir?"

    Broadcast ağ segmentindeki tüm cihazlara, multicast ise belirli bir gruba veri gönderir.


---

**Kaynak:** Cisco Networking Essentials 3.0,
Module 1 ve Module 2.

DevOps senaryoları ve terminal örnekleri ek çalışma
notlarıdır.
