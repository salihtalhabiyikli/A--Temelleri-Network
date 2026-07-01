### IP NEDİR?
- En basit tanımıyla IP internet üzerindeki cihazların birbiriyle bağlantı kurmak için kullandığı temel kurallar dizisidir.
- Ağdaki her cihazın bir IPsi olması gerekmektedir. IP hem burdaki adreslemeyi sağlar hemde paket iletiminde adres niteliği taşır.

##### İKİ TÜR IP ADRESİ VARDIR.
**IPv4
- En yaygın kullanılan versiyon
- `192.168.1.1` veya `172.217.16.142` (Google) gibi görünür.
- Dört adet sayıdan oluşur ve her sayı 0-255 arasındadır buda toplamda 32 bit yapar
- Yaklaşık 4.3 milyar benzersiz adres üretebilir. Bu sayı, internete bağlanan cihazların artmasıyla tükenmeye başlamıştır.

- **IPv6 (Internet Protocol version 6):**

- IPv4 adreslerinin tükenmesi sorununa çözüm olarak geliştirilmiştir.
    
- Çok daha uzundur (128-bit) ve `2001:0db8:85a3:0000:0000:8a2e:0370:7334` gibi görünür.
    
- Neredeyse sonsuz sayıda (trilyonlarca) adres sağlayabilir. Geleceğin standardıdır

#### 2. Paketleme ve Yönlendirme (Packetization & Routing)

Büyük bir dosyayı internetten gönderdiğinizi düşünün. Bu dosya tek bir parça halinde gitmez.

1. **Paketleme (Packetization):** Veriniz (e-posta, fotoğraf, video) gönderilmeden önce **"paket"** (packet) veya **"datagram"** adı verilen küçük parçalara bölünür.
    
2. **Başlık Ekleme (Header):** IP, bu paketlerin her birinin önüne bir "IP Başlığı" (IP Header) ekler. Bu başlık, paketin kimlik kartı gibidir. İçinde en az şu bilgiler bulunur:
    
    - **Kaynak IP Adresi** (Gönderen kim?)
        
    - **Hedef IP Adresi** (Alıcı kim?)
        
    - Diğer teknik bilgiler (versiyon, paketin ömrü vb.)
        
3. **Yönlendirme (Routing):** Paketler yola çıktığında, **Router (Yönlendirici)** adı verilen cihazlar bu IP başlıklarını okur. Bir router, paketin hedef adresine bakar ve "Bu adrese ulaşmak için en iyi yol şudur" diyerek paketi bir sonraki router'a iletir. Bu işlem, paket hedefine ulaşana kadar devam eder.

### BİRAZ DAHA DERİNLEŞELİM
Bir IPv4 başlığı standart olarak **20 byte** uzunluğundadır (seçenekler yoksa) ve şöyle görünür:

Şimdi bu alanları tek tek, _gerçekten_ ne işe yaradıklarını anlayarak inceleyelim:

- **Version (Versiyon) (4 bit):**
    
    - Bu paketin hangi IP versiyonunu kullandığını söyler. IPv4 için bu değer her zaman `0100` (yani 4)'tür. IPv6 için `0110` (yani 6)'dır. Bir router bu alana baktığında "Tamam, bu bir IPv4 paketi, kuralları ona göre uygulayacağım" der.
        
- **IHL - Internet Header Length (Başlık Uzunluğu) (4 bit):**
    
    - IP başlığının _kendisinin_ ne kadar uzun olduğunu söyler. "Seçenekler" (Options) alanı kullanılırsa başlık 20 byte'tan uzun olabilir (maksimum 60 byte).
        
    - Bu alan 4 bitliktir ve 32-bit'lik (4 byte'lık) "kelimeler" halinde sayar.
        
    - _Örnek:_ Standart bir 20 byte'lık başlık için bu alandaki değer 5'tir (`5 * 4 byte = 20 byte`).
        
- **DSCP/ToS - Differentiated Services Code Point (Hizmet Tipi) (8 bit):**
    
    - Bu, "hizmet kalitesi" (QoS - Quality of Service) alanıdır.
        
    - Bir router'a bu paketin ne kadar _öncelikli_ olduğunu söyler.
        
    - _Örnek:_ Bir görüntülü görüşme (Zoom, Discord) paketinin, bir e-posta paketinden daha öncelikli iletilmesi gerekir. Bu alan "Beni öne al, ben gecikmeye gelemem!" diye işaretlenir. DevOps ve ağ yönetiminde bu alanı yapılandırmak çok önemlidir.
        
- **Total Length (Toplam Uzunluk) (16 bit):**
    
    - Paketin **tamamının** (başlık + içindeki veri) byte cinsinden toplam boyutunu belirtir.
        
    - Maksimum değeri 65,535 byte'tır (yaklaşık 64KB).

#### Parçalanma (Fragmentation) Alanları

Bu üç alan, IP'nin en karmaşık ama en kritik işlevlerinden birini yönetir: **Parçalanma (Fragmentation)**.

- **Identification (Kimlik Belirleme) (16 bit):**
    
    - Diyelim ki 6000 byte'lık bir veri göndereceksiniz ama ağınızın **MTU (Maximum Transmission Unit)** değeri 1500 byte. (MTU: Bir ağın tek seferde taşıyabildiği maksimum veri boyutu).
        
    - IP, bu 6000 byte'lık paketi 1500'lük 4 parçaya bölmek zorundadır.
        
    - Bu 4 parçanın da _aynı pakete ait olduğunu_ belirtmek için, dördüne de **aynı Identification numarasını** verir (örn: `ID: 501`).
        
- **Flags (Bayraklar) (3 bit):**
    
    - **Bit 0:** Rezervedir (kullanılmaz).
        
    - **Bit 1: DF (Don't Fragment - Parçalama!):** Eğer bu bit `1` ise, router'a "Bu paketi _sakın_ parçalama!" emrini verir. Router, paketi daha küçük MTU'lu bir ağa gönderemezse, parçalamak yerine paketi _düşürür_ (drop) ve göndericiye ICMP "Fragmentation Needed" (Parçalanma Lazım) hatası yollar. (Bu, `ping -f` komutuyla MTU tespiti yaparken kullanılır).
        
    - **Bit 2: MF (More Fragments - Daha Fazla Parça Var):** Eğer bu bit `1` ise, "Bu son parça değil, arkası gelecek" demektir. Son parçada bu bit `0` olur.
        
- **Fragment Offset (Parça Ofseti) (13 bit):**
    
    - Hedefteki bilgisayarın, `ID: 501` olan 4 parçayı hangi sırayla birleştireceğini söyler.
        
    - İlk parça için `Offset: 0`'dır. İkinci parça için (veri 1480 byte ise) `Offset: 1480` olur. Üçüncü için `Offset: 2960`...
        
    - Hedef bilgisayar, tüm parçalar gelene kadar (MF=0 olanı görene kadar) bekler, sonra ID'ye göre gruplar ve Offset'e göre sıraya dizip birleştirir.

    
	-  **Time To Live (TTL - Yaşam Süresi) (8 bit):**
    
    - Bu, siber güvenlik ve ağ sorun gidermede **en çok** kullanacağın alanlardan biridir.
        
    - Bir paketin ağda _sonsuza kadar_ dönmesini engeller (loop).
        
    - Gönderici paketi bir TTL değeriyle (örn: 64) yollar. Paket _her router'dan geçtiğinde_, router bu değeri **1 azaltır**.
        
    - TTL `0`'a ulaştığında, router paketi imha eder (düşürür) ve göndericiye bir ICMP "Time Exceeded" (Süre Doldu) mesajı yollar.
        
    - **`traceroute` (veya `tracert`) komutu tam olarak böyle çalışır!** Hedefe giden yolu keşfetmek için TTL=1, sonra TTL=2, sonra TTL=3... ile paketler yollayarak her router'dan "Time Exceeded" cevabı toplar.
        
- **Protocol (Protokol) (8 bit):**
    
    - IP'nin "Ben işimi bitirdim, benden sonra kim çalışacak?" dediği yerdir.
        
    - Bu alan, IP paketinin _içinde_ hangi verinin olduğunu söyler.
        
    - En yaygın değerler:
        
        - `6` = **TCP** (Güvenilir bağlantı)
            
        - `17` = **UDP** (Hızlı, garantisiz bağlantı - oyunlar, DNS)
            
        - `1` = **ICMP** (Ağ kontrol mesajları - Ping, Traceroute)
            
- **Header Checksum (Başlık Sağlaması) (16 bit):**
    
    - Paket yoldayken IP başlığının _kendisinde_ bir bozulma (bit hatası) olup olmadığını kontrol eder.
        
    - Her router paketi aldığında bu hesaplamayı yapar. Eğer bozuksa, paketi atar.
        
    - **ÖNEMLİ:** Bu, _içerideki veriyi (data)_ kontrol etmez! O iş TCP veya UDP'nindir.
        
- **Source IP Address (Kaynak IP Adresi) (32 bit):**
    
    - Paketi gönderen cihazın adresi.
        
- **Destination IP Address (Hedef IP Adresi) (32 bit):**
    
    - Paketin gitmesi gereken cihazın adresi.
        
- **Options (Seçenekler) (Değişken uzunluk):**
    
    - Genellikle kullanılmaz, ancak ağ testi veya özel yönlendirme (source routing) gibi nadir durumlar için ek bilgi taşır.

### . Derinlemesine Yönlendirme (Routing) Mekanizması

Router'ın paketi "yönlendirdiğini" söyledik. Peki _nasıl_?

Her router'ın (ve senin bilgisayarının) bir **Yönlendirme Tablosu (Routing Table)** vardır. Bu tablo, bir GPS gibidir.

Basit bir yönlendirme tablosu şöyle görünür (`route print` komutuyla görebilirsin):

|**Hedef Ağ (Network Destination)**|**Alt Ağ Maskesi (Netmask)**|**Ağ Geçidi (Gateway / Next Hop)**|**Arayüz (Interface)**|**Metrik (Metric)**|
|---|---|---|---|---|
|`0.0.0.0`|`0.0.0.0`|`192.168.1.1`|`192.168.1.100`|25|
|`192.168.1.0`|`255.255.255.0`|`On-link` (Bağlı)|`192.168.1.100`|281|
|`192.168.1.100`|`255.255.255.255`|`On-link` (Bağlı)|`192.168.1.100`|281|

**Süreç Adım Adım:**

1. Bir paket router'a gelir. Hedef IP: `8.8.8.8` (Google DNS).
    
2. Router tabloya bakar:
    
    - `8.8.8.8`, `192.168.1.100` ile eşleşiyor mu? Hayır.
        
    - `8.8.8.8`, `192.168.1.0` ağıyla eşleşiyor mu? Hayır.
        
3. Router son satıra gelir: `0.0.0.0` (diğer adıyla **Default Gateway** veya "Varsayılan Ağ Geçidi"). Bu, "Tabloda özel olarak bulamadığın _her şeyi_ buraya gönder" demektir.
    
4. Router, paketi `192.168.1.1` adresine (genellikle modem/ana router) iletir.
    
5. Modem paketi alır, kendi tablosuna bakar, o da kendi "Default Gateway"ine (yani İnternet Servis Sağlayıcının router'ına) yollar.
    
6. Bu işlem, paket hedefine varana kadar on(lar)ca router arasında tekrarlanır.


### IP'nin Zorunlu Yardımcıları (IP Tek Başına Çalışamaz)

IP, adresleme ve yönlendirme yapar ama _fiziksel_ ağda hareket edemez ve hata bildiremez. Bunun için iki protokole _kesinlikle_ muhtaçtır:

#### A) ARP (Address Resolution Protocol - Adres Çözümleme)

- **Sorun:** IP (mantıksal adres) `192.168.1.1`'e paket yollamak istiyor. Ancak Ethernet (fiziksel ağ) IP adresinden anlamaz. Ethernet, cihazların donanım adresi olan **MAC Adresi** (`AA:BB:CC:11:22:33` gibi) ile çalışır.
    
- **Çözüm (ARP):** Bilgisayarın (veya router'ın) paketi yollamadan hemen önce yerel ağa (LAN) **bağırması** gerekir:
    
    1. **ARP Request (Broadcast):** "HERKESE DUYURU: `192.168.1.1` IP adresine sahip olan cihaz kim? Lütfen MAC adresini söylesin."
        
    2. **ARP Reply (Unicast):** Sadece `192.168.1.1` olan cihaz (modem) cevap verir: "BENİM! MAC adresim `AA:BB:CC:11:22:33`."
        
- **Sonuç:** Bilgisayar artık IP paketini alır, onu bir Ethernet çerçevesine koyar ve "Hedef MAC" olarak `AA:BB:CC:11:22:33` adresini yazar. Paket _fiziksel olarak_ modeme böyle ulaşır.
    

#### B) ICMP (Internet Control Message Protocol - İnternet Kontrol Mesajları)

- **Sorun:** IP'nin doğası "güvenilmez" (unreliable) ve "bağlantısız" (connectionless) demiştik. Yani bir paket kaybolursa veya bir yere ulaşamazsa, IP'nin ruhu duymaz.
    
- **Çözüm (ICMP):** ICMP, IP'nin "hata bildirim" ve "kontrol" mekanizmasıdır. IP ile _aynı seviyede_ çalışır.
    
- **Kullanım Alanları:**
    
    - **Ping (Echo Request/Reply):** Bir makineye "Orada mısın?" diye sorar (`ICMP Tip 8` yollar), o da "Buradayım" diye cevap verir (`ICMP Tip 0`).
        
    - **Destination Unreachable (Hedefe Ulaşılamıyor):** Bir router bir adrese yolu bulamazsa, göndericiye bunu (`ICMP Tip 3`) bildirir.
        
    - **Time Exceeded (Süre Doldu):** Bir paketin TTL'i sıfırlanırsa, router bunu (`ICMP Tip 11`) bildirir. (Traceroute'un temeli).


- **IP Başlığı (Header)** paketin beynidir. **TTL** (loop engeller), **Protocol** (TCP/UDP/ICMP'yi söyler) ve **Fragmentation alanları** (ID, Flags, Offset) en kritik parçalarıdır.
    
- **Parçalanma (Fragmentation)**, büyük paketlerin küçük **MTU**'lu ağlardan geçebilmesi için bölünmesi ve hedefte birleştirilmesidir.
    
- **Yönlendirme (Routing)**, bir **Yönlendirme Tablosu** kullanarak yapılır. En önemli giriş **Default Gateway**'dir (`0.0.0.0`).
    
- IP, _fiziksel_ ağda hareket etmek için **ARP**'ye (IP -> MAC eşleşmesi) muhtaçtır.
    
- IP, _hata bildirimi_ yapmak için **ICMP**'ye (Ping, Hata Mesajları) muhtaçtır.
    
- IP'nin "güvenilmez" olması bir hata değil, **tasarım tercihidir**. Ağın işi paket taşımaktır. Hata kontrolü (güvenilirlik) ve sıralama işi, bir üst katman olan **TCP**'ye bırakılmıştır. Bu, ağı hızlı ve esnek yapar.

#### HACKİNK YAMALARINDA IP 

### 1. "Büyük Yalan": NAT (Network Address Translation)

Belki de tüm internet tarihindeki en önemli "yamadan" (hack) bahsediyoruz.

- **Sorun:** IPv4'te sadece ~4.3 milyar adres var. Ama dünyada 20 milyardan fazla internete bağlı cihaz (telefon, laptop, akıllı saat) var. Bu nasıl mümkün oluyor?
    
- **Cevap: NAT.**
    
- **Derin Bilgi:** IP protokolü tasarlanırken **"uçtan uca" (end-to-end)** prensibi vardı. Yani ağdaki her cihazın _benzersiz_ ve _herkese açık_ bir IP'si olmalıydı. `192.168.1.x` gibi **"Özel IP Adresleri"** (Private IPs) icat edildi.
    
- **Nasıl Çalışır:** Senin evindeki laptop (`192.168.1.10`), kedin Safir'in (Seni hatırladım) akıllı mama kabı (`192.168.1.11`) ve telefonun (`192.168.1.12`) aynı _özel_ ağı kullanır. Bu adresler internete çıkamaz.
    
- **NAT'ın Rolü:** Modemin (Router), bu üç cihazın da _tek bir gerçek, herkese açık (Public) IP_ (örn: `88.54.12.100`) arkasına "saklar".
    
    - Sen Google'a istek attığında, modemin senin `Kaynak IP: 192.168.1.10` adresini siler, kendi `Kaynak IP: 88.54.12.100` adresini yazar ve paketi yollar.
        
    - Cevap geldiğinde, modemin "Ha, bu cevap 10 saniye önce `192.168.1.10`'dan gelen isteğindi" der (bunu port numaralarıyla yapar, o TCP/UDP'nin konusu) ve paketi sana geri yönlendirir.
        
- **Neden "Derin":** NAT, IPv4'ü kurtaran şeydir ama aynı zamanda IP'nin temel felsefesini (uçtan uca) _bozmuştur_. P2P (Peer-to-Peer) bağlantıları (örn: bazı online oyunlar, torrent) NAT yüzünden inanılmaz zorlaşır. DevOps'ta "NAT Traversal" (NAT'ı delme) başlı başına bir sorundur.

### 2. Siber Güvenlik: IP'yi Silah Olarak Kullanmak

IP başlığındaki o küçük alanlarla oynamak, siber saldırıların temelini oluşturur.

- **Derin Bilgi 1: IP Spoofing (IP Sahteciliği)**
    
    - IP başlığının tasarımında bir _güven_ vardır: "Kaynak IP Adresi" alanının doğru olduğu varsayılır.
        
    - Saldırgan, bir paketi yollarken "Kaynak IP" alanına kendi IP'si yerine _senin_ IP'ni yazabilir.
        
    - **Kullanım Alanı:** **DDoS (Dağıtık Hizmet Reddi)** saldırıları. Saldırgan, binlerce sunucuya "Merhaba, ben 'kurbanın IP'siyim', bana şu büyük dosyayı gönder" diye istek atar. (Buna "Amplification Attack" denir). Tüm sunucuların cevabı, isteği _yapmayan_ kurbana (sana) yönelir ve ağını kilitler.
        
- **Derin Bilgi 2: Fragmentation Attacks (Parçalama Saldırıları)**
    
    - Sana anlattığım o `Flags` (MF biti) ve `Fragment Offset` alanlarını hatırladın mı?
        
    - **Teardrop Saldırısı:** Saldırgan, hedef sisteme _üst üste binen_ (overlapping) veya _eksik_ (missing) ofsetlere sahip IP parçaları yollar.
        
    - Hedefteki işletim sistemi, bu mantıksız parçaları (örn: "0-100. baytlar" ve "50-150. baytlar" gelen iki paket) birleştirmeye çalışırken kafası karışır, kilitlenir veya çöker (Kernel Panic / Blue Screen).
        
- **Derin Bilgi 3: Ağ Keşfi (Reconnaissance)**
    
    - `nmap` gibi araçlar, sadece IP'yi değil, ICMP'yi de ustaca kullanır.
        
    - **Ping Sweep:** Bir ağdaki (örn: `192.168.1.1`'den `192.168.1.254`'e kadar) tüm IP'lere tek tek ICMP Echo (Ping) atar. Cevap verenler "canlı", vermeyenler "ölü" (veya ICMP'yi engellemiş) olarak işaretlenir. Bu, bir saldırganın "ağda kimler var?" sorusuna aldığı ilk cevaptır.

### Sorun: "Güvene Dayalı" Orijinal IP

İlk olarak, temel sorunu tekrar hatırlayalım: İnternet 1970'lerde ve 80'lerde, birbirine güvenen küçük bir araştırma ve askeri kurum ağı olarak tasarlandı. Bu yüzden **IP protokolünün içinde güvenlik diye bir şey yoktur.**

- **Gizlilik Yok:** Bir IP paketi yolladığında, (başlık ve veri dahil) tamamen **şifresizdir (plain text)**. Araya giren (Man-in-the-Middle) herhangi biri, örneğin kafedeki Wi-Fi'yi izleyen biri, paketinin içeriğini (hangi siteye gittiğin, hangi veriyi yolladığın) okuyabilir.
    
- **Bütünlük/Doğrulama Yok:** Araya giren kişi, paketi sadece okumakla kalmaz, aynı zamanda _değiştirebilir_ (örn: banka sitesi yerine sahte bir siteye yönlendirebilir) veya "Kaynak IP" adresini (IP Spoofing) taklit edebilir.
    

### Çözüm: IPsec (IP Security)

Bu devasa güvenlik açığını kapatmak için IPsec geliştirildi. IPsec, tek bir protokol değil, bir **protokol paketidir (suite)**.

IPsec'in iki temel amacı vardır:

1. **Gizlilik (Encryption):** Paketleri şifreleyerek okunamaz hale getirmek.
    
2. **Kimlik Doğrulama ve Bütünlük (Authentication & Integrity):** Paketin yolda _değiştirilmediğini_ ve _gerçekten_ iddia ettiği göndericiden geldiğini garanti etmek.
    

IPsec bunu, IP katmanında (OSI Katman 3) çalışarak yapar. Yani uygulamaların (tarayıcın, oyunun) haberi bile olmadan, tüm trafiği otomatik olarak koruyabilir.

---

### IPsec Nasıl Çalışır? (İki Ana Mod)

IPsec'in trafiği nasıl koruduğuna dair iki farklı "modu" (yöntemi) vardır. Kafa karışıklığı genelde burada başlar.

#### 1. Transport Mode (Taşıma Modu)

Bu mod, daha "basit" olanıdır.

- **Ne Yapar:** Sadece IP paketinin _içindeki veriyi_ (payload) şifreler.
    
- **Neye Dokunmaz:** Orijinal IP başlığına (Kaynak IP, Hedef IP) **dokunmaz**. Onlar şifresiz kalır.
    
- **Analoji:** Zırhlı bir para çantası. Çantanın (veri) içi kilitlidir ve açılamaz, ancak çantayı kimin (Kaynak IP) kime (Hedef IP) götürdüğü dışarıdan bellidir.
    
- **Nerede Kullanılır:** Genellikle uçtan uca (end-to-end) güvenliğin gerektiği yerlerde. Örneğin, bir şirketin iç ağındaki iki sunucunun, aradaki ağa güvenmedikleri için kendi aralarındaki veritabanı trafiğini şifrelemesi gibi.
    
- **Dezavantajı:** Trafik analizi yapılabilir. Saldırgan, veriyi okuyamasa da _kimin kiminle_ konuştuğunu (IP adresleri açıkta olduğu için) görebilir.
    

#### 2. Tunnel Mode (Tünel Modu)

Bu, en yaygın, en güvenli ve **VPN**'lerin temelini oluşturan moddur.

- **Ne Yapar:** Orijinal IP paketinin **tamamını** (hem başlığı hem de veriyi) alır, bir kutuya koyar, kilitler (şifreler).
    
- **Sonra Ne Yapar:** Bu şifreli kutuyu, **YEPYENİ bir IP paketinin _verisi_ (payload) yapar.**
    
- **Sonuç:** Ortaya "paket içinde paket" çıkar. Dışarıdaki yeni paketin tamamen farklı IP başlıkları vardır.
    
- **Analoji:** Zırhlı bir kamyon. Orijinal para çantası (orijinal paket) ve kurye (orijinal IP başlığı) _birlikte_ kamyonun (yeni paket) kasasına kilitlenir. Kamyonun (yeni paket) üstünde ise sadece "A noktasından (senin evin) B noktasına (VPN sunucusu)" giden bir adres yazar. Kamyonun _içinde_ ne olduğu veya B noktasından sonra _nereye gideceği_ (gerçek hedefin) dışarıdan görünmez.
    

---

### 💚 VPN Örneği ile Tünel Modunu Somutlaştıralım

Senin hedefin Google'ın DNS'ine (`8.8.8.8`) bağlanmak. VPN kullanıyorsun.

**Adım 1: Orijinal (İç) Paket Oluşur (VPN OLMASAYDI GİDECEK OLAN)**

- **Kaynak IP:** `192.168.1.10` (Senin laptopun)
    
- **Hedef IP:** `8.8.8.8` (Google DNS)
    
- **Veri:** "https://www.google.com/search?q=google.com'un IP'si nedir?"
    

**Adım 2: IPsec (Tünel Modu) Devreye Girer**

- IPsec, bu paketin _tamamını_ alır ve şifreler.
    
- Artık elimizde `[şifrelenmiş anlamsız veri yığını: f90asdhf0asf8h]` var.
    

**Adım 3: Yeni (Dış) Paket Oluşur (TÜNEL PAKETİ)**

- Bu yeni paketin başına YENİ bir IP başlığı eklenir:
    
- **YENİ Kaynak IP:** `88.54.12.100` (Senin modeminin internet IP'si)
    
- **YENİ Hedef IP:** `185.10.20.30` (Senin VPN sunucunun IP'si)
    
- **YENİ Veri:** `[şifrelenmiş anlamsız veri yığını: f90asdhf0asf8h]`
    

**Yolculuk:**

1. Bu "Dış Paket" internete çıkar.
    
2. Yoldaki herkes (İnternet Servis Sağlayıcın, vs.) senin `88.54.12.100` adresinden VPN sunucusunun `185.10.20.30` adresine "bir şeyler" yolladığını görür.
    
3. Senin _asıl_ hedefinin `8.8.8.8` (Google) olduğunu **asla göremezler**.
    

**Varış (VPN Sunucusu):**

1. VPN sunucusu "Dış Paketi" alır. Dış başlığı (Yeni Hedef `185.10.20.30`) atar.
    
2. İçerideki şifreli veri yığınını (`f90asdhf0asf8h`) çözer.
    
3. İçinden _orijinal paketin_ çıktığını görür (Hedef: `8.8.8.8`).
    
4. Bu orijinal paketi alır ve Google'a kendi adına iletir.
    

İşte "Tünel" (Tunnel) denmesinin sebebi budur. Senin trafiğin, internetin içinden geçen görünmez bir tünel (seninle VPN sunucusu arasındaki şifreli bağlantı) ile korunur.

Özetle:

- **Transport Mode:** Sadece veriyi şifreler. IP'ler görünür.
    
- **Tunnel Mode (VPN):** Tüm paketi şifreler ve yeni bir paketle "kaplar". Gerçek hedefin görünmez
[[AĞ TEMELLERİ]]