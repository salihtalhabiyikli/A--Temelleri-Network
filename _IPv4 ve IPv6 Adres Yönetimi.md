Bu, ağ (network) dünyasının tam olarak "muhasebe" ve "şehir planlama" kısmıdır. IP'yi ve DHCP'yi öğrendik; şimdi bu adresleri nasıl _verimli_ dağıtacağımızı, _böleceğimizi_ ve _planlayacağımızı_ konuşacağız.

Bu konuyu iki ayrı dünya olarak ele almalıyız:

1. **IPv4 Yönetimi:** Bir "kıtlık" yönetimidir. Eldeki sınırlı (4.3 milyar) adresi en verimli şekilde, israf etmeden kullanma sanatıdır.
    
2. **IPv6 Yönetimi:** Bir "bolluk" yönetimidir. Neredeyse sonsuz adresi olan bir evrende "düzen" ve "otomasyon" kurma bilimidir.
    

Hadi derine dalalım.

---

### 1. IPv4 Adres Yönetimi: Kıtlık Sanatı

Temel sorun: IPv4 adresleri bitti. Bu yüzden yönetimdeki her şey **koruma, paylaşma ve bölme** üzerine kuruludur.

#### A. Tarihsel Hata: Sınıflı (Classful) Adresleme

İlk başta, IPv4 adresleri "Sınıf" (Class) adı verilen devasa, katı bloklara ayrılmıştı:

- **Sınıf A:** `0.0.0.0` - `127.255.255.255`
    
    - _Örnek:_ `10.x.x.x`. İlk 8 bit ağ, son 24 bit host (cihaz).
        
    - _Anlamı:_ 126 adet ağ vardı ve her biri 16.7 _milyon_ cihaz alabilirdi (örn: IBM, HP gibi devlere verildi).
        
- **Sınıf B:** `128.0.0.0` - `191.255.255.255`
    
    - _Örnek:_ `172.16.x.x`. İlk 16 bit ağ, son 16 bit host.
        
    - _Anlamı:_ ~16,000 ağ ve her biri 65,534 cihaz alabilirdi (Üniversiteler, büyük şirketler).
        
- **Sınıf C:** `192.0.0.0` - `223.255.255.255`
    
    - _Örnek:_ `192.168.1.x`. İlk 24 bit ağ, son 8 bit host.
        
    - _Anlamı:_ ~2 milyon ağ ve her biri 254 cihaz alabilirdi (Küçük işletmeler).
        

**Yönetim Sorunu:** Bu sistem korkunç bir israftı. 300 cihaza ihtiyacı olan bir şirket Sınıf C (`254`) alamazdı, Sınıf B (`65,534`) almak zorundaydı. Bu da ~65,000 IP adresinin _çöpe gitmesi_ demekti.

#### B. Çözüm 1: Subnetting (Alt Ağlara Bölme)

Bu, IP yönetiminin en **temel** teknik becerisidir.

- **Amaç:** Bize verilen tek bir büyük ağı (örn: bir Sınıf C bloğu) daha küçük, yönetilebilir parçalara (alt ağlara) bölmek.
    
- **Neden?**
    
    1. **Güvenlik:** Muhasebe departmanının ağını, misafirlerin Wi-Fi ağından ayırmak.
        
    2. **Verimlilik:** Broadcast trafiğini azaltmak. (Bir broadcast sadece kendi alt ağı içinde kalır).
        
    3. **Organizasyon:** Ağı departmanlara, katlara veya binalara göre bölmek.
        
- Nasıl Çalışır (Hırsızlık Yöntemi):
    
    Alt Ağ Maskesi (Subnet Mask), bir IP adresinin ne kadarının "Ağ ID" (Network ID) ve ne kadarının "Host ID" (Cihaz ID) olduğunu belirler.
    
    Subnetting, Host ID'ye ait olan bit'leri çalıp, onları Network ID'ye eklemektir.
    
- Somut Örnek:
    
    Bize 192.168.1.0 ağı verildi.
    
    - **Standart Maske:** `255.255.255.0` (Binary: `11111111.11111111.11111111.00000000`)
        
    - **Anlamı:** İlk 24 bit Ağ içindir (`192.168.1`), son 8 bit Cihazlar içindir (`.0` - `.255`).
        
    - **Kapasite:** 2^8 - 2 = 254 cihazlı _tek bir ağ_.
        
    
    Diyelim ki bu ağı 4 ayrı departman için **4 küçük ağa** bölmek istiyoruz.
    
    1. 4 ağ oluşturmak için 2^**n** >= 4 formülüne ihtiyacımız var. **n = 2 bit.**
        
    2. Host kısmındaki 8 bitten **2 bit "çalarız"**.
        
    3. **Yeni Maske:** `...11111111.11**11**000000` (Çaldığımız 2 biti '1' yaptık).
        
    4. **Decimal Karşılığı:** `255.255.255.192`
        
    5. **Sonuç:**
        
        - **Ağ Bitleri:** 24 + 2 = 26 bit oldu. (`/26`)
            
        - **Host Bitleri:** 8 - 2 = 6 bit kaldı.
            
        - **Yeni Kapasite:** Her alt ağ 2^6 - 2 = 62 cihaz alabilir.
            
    6. **Yeni 4 Ağımız:**
        
        - Ağ 1 (Muhasebe): `192.168.1.0` (IP Aralığı: 1 - 62)
            
        - Ağ 2 (Yazılım): `192.168.1.64` (IP Aralığı: 65 - 126)
            
        - Ağ 3 (Satış): `192.168.1.128` (IP Aralığı: 129 - 190)
            
        - Ağ 4 (Misafir): `192.168.1.192` (IP Aralığı: 193 - 254)
            

#### C. Çözüm 2: CIDR (Classless Inter-Domain Routing)

Subnetting "içeride" israfı çözerken, CIDR "dışarıda" (internette) israfı ve verimsizliği çözdü.

- **Ne Yaptı:** "Sınıf" (A, B, C) kavramını **tamamen yok etti**.
    
- **Ne Getirdi:** **Prefix (Önek) Notasyonu**. `255.255.255.0` yazmak yerine `/24` yazmak. (`255.255.255.192` yerine `/26` yazmak gibi).
    
- **Dev Felsefesi (Supernetting):** CIDR'dan önce, bir ISS'nin 16 tane Sınıf C (`/24`) müşterisi varsa, internete "Bu 16 ağı benden alabilirsiniz" diye 16 ayrı rota (yol) anons etmek zorundaydı.
    
- CIDR ile ISS, bu 16 bloğu tek bir blokta birleştirebilir (örn: `/20` bloğu) ve internete **tek bir rota** anons edebilir.
    
- **Sonuç:** CIDR, 1990'ların ortasında internetin yönlendirme (routing) tablolarının patlamasını engelleyerek IPv4'ün ömrünü _on yıllarca_ uzattı.
    

#### D. Diğer Yönetim Araçları

- **Private IP (Özel IP - RFC 1918):** `10.x.x.x`, `172.16.x.x - 172.31.x.x` ve `192.168.x.x` bloklarının "özel" ilan edilmesi. Bu adresler internete çıkamaz.
    
- **NAT (Network Address Translation):** Binlerce özel IP'yi tek bir genel (public) IP arkasına saklayarak adres koruması sağladı. (Bunu konuşmuştuk).
    

---

### 2. IPv6 Adres Yönetimi: Bolluk Paradoksu

IPv6'da 128 bit (340 trilyon kere trilyon kere trilyon) adres vardır. Kıtlık yoktur. Yönetim felsefesi tamamen farklıdır.

#### A. Adres Yapısı ve Gösterimi

- **Tam Adres:** `2001:0db8:85a3:0000:0000:8a2e:0370:7334` (8 adet 16-bit'lik blok)
    
- **Yönetim (Kısaltma) Kuralları:**
    
    1. Her bloktaki baştaki sıfırlar atılabilir: `:0db8:` -> `:db8:` , `:0000:` -> `:0:`
        
    2. Arka arkaya gelen sıfır blokları bir kez :: ile değiştirilebilir:
        
        ...:0000:0000:... -> ...::...
        
- **Örnek:** `2001:0db8:0000:0000:1111:0000:0000:0001` -> `2001:db8::1111:0:0:1` veya `2001:db8:0:0:1111::1` (İkisi de aynı)
    

#### B. IPv6 Adres Tipleri (Yönetimdeki Kilit Nokta)

- **Global Unicast (`2000::/3`):** IPv4'teki Public IP'lerdir. İnternete çıkabilir.
    
- **Unique Local (`fc00::/7`):** IPv4'teki `192.168.x.x` gibi Özel IP'lerdir. İnternete çıkamaz. Şirket içi kullanım içindir.
    
- **Link-Local (`fe80::/10`):** Bu, IPv6'nın _en önemli_ yeniliklerinden biridir.
    
    - Bir cihaza IPv6'yı etkinleştirdiğiniz an, **otomatik olarak** (DHCP veya router olmadan) kendine bu bloktan bir IP atar.
        
    - Bu IP _sadece_ aynı fiziksel ağdaki (aynı switch'e bağlı) cihazlarla konuşmak için kullanılır.
        
    - ARP'nin (IPv4'te IP>MAC eşleşmesi) yerini alan **NDP (Neighbor Discovery Protocol)** bu adresler üzerinden çalışır.
        
- **Multicast (`ff00::/8`):**
    
    - **ÇOK ÖNEMLİ:** IPv6'da **BROADCAST YOKTUR!**
        
    - `255.255.255.255` diye bir adres yok. Ağdaki herkese bağırmak yerine, IPv6 "ilgili gruba" mesaj atar.
        
    - Örnek: `ff02::1` (Ağdaki _tüm_ cihazlar), `ff02::2` (Ağdaki _tüm router'lar_).
        

#### C. IPv6'da IP Dağıtımı (SLAAC vs DHCPv6)

IPv4'te adres almak için DHCP _şarttır_. IPv6'da ise 3 seçeneğiniz vardır:

1. **SLAAC (Stateless Address Autoconfiguration - Sunucusuz):**
    
    - _Yönetim felsefesi budur._
        
    - Cihaz açılır (Link-Local IP'sini kendi alır).
        
    - Ağa (router'a) `ff02::2` adresine bir "Router Solitication" (Router Arama) mesajı atar.
        
    - Router "Router Advertisement" (Router Anonsu) ile cevap verir: "Bizim ağımızın prefix'i (Ağ ID'si) `2001:db8:cafe:1::/64`."
        
    - Cihaz bu prefix'i (`...:1::`) alır, sonuna kendi 64-bit'lik Host ID'sini (genellikle MAC adresinden türetir - **EUI-64** veya gizlilik için _rastgele_ üretir) ekler ve IP'sini kendi kendine oluşturur.
        
    - **Avantaj:** DHCP sunucusu kurmaya ve yönetmeye gerek yoktur. (Stateless = Sunucu kayıt tutmaz).
        
2. **Stateful DHCPv6 (Sunuculu):**
    
    - Tıpkı IPv4'teki DHCP gibidir.
        
    - Bir DHCPv6 sunucusu vardır, IP'leri o dağıtır ve "Ben X IP'yi Y MAC adresine verdim" diye **kaydını (state) tutar**.
        
    - **Avantaj:** Tam kontrol. Hangi cihazın hangi IP'yi aldığını bilmek istediğiniz kurumsal ağlar için kullanılır.
        
3. **Stateless DHCPv6 (Hibrit):**
    
    - Cihaz, IP adresini **SLAAC** ile kendi alır.
        
    - Ama **DNS sunucusu**, **domain adı** gibi _diğer_ ayarları almak için DHCPv6 sunucusuna sorar.
        

---

### Özet: Yönetim Farklılıkları Tablosu

|**Özellik**|**IPv4 Yönetimi**|**IPv6 Yönetimi**|
|---|---|---|
|**Temel Felsefe**|Kıtlık, koruma, elde olanı bölme.|Bolluk, otomasyon, düzen.|
|**Ana Araçlar**|**Subnetting**, **CIDR**, **NAT**.|**SLAAC**, **NDP**, Adres Tipleri.|
|**Adres Atama**|Manuel (Statik) veya **DHCP** (Zorunlu).|Manuel, **SLAAC** veya **DHCPv6**.|
|**Yerel Ağ**|Broadcast (`255.255.255.255`)|**Multicast** (`ff02::1`) ve **Link-Local** (`fe80::`).|
|**Yerel İletişim**|**ARP** (IP > MAC)|**NDP** (Link-Local IP'ler üzerinden)|
|**"Özel IP"**|`192.168.x.x` (RFC 1918)|`fc00::/7` (Unique Local)|
|**Router'a İhtiyaç**|DHCP için şart değil (APIPA hariç).|SLAAC için **Router Anonsu** şart.|

Bu, iki protokolün "yönetim" tarafındaki en derin farklarıdır. IPv4'te her bir IP'yi sayarken, IPv6'da devasa `/64`'lük blokları (18 kentilyon IP) cihazlara "alın, kendiniz yönetin" diye fırlatırsınız.[[AĞ TEMELLERİ]]