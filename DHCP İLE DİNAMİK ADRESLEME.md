**DHCP (Dynamic Host Configuration Protocol / Dinamik Ana Bilgisayar Yapılandırma Protokolü)**, bu "imkansız" işi otomatikleştiren, ağın "personel müdürü" gibi çalışan bir protokoldür.

İşi, ağa yeni katılan her cihaza otomatik olarak bir kimlik (IP adresi) ve "ağı nasıl kullanacağına" dair talimatlar (ağ geçidi, DNS) vermektir
### 🏨 Otel Resepsiyonu Analojisi

DHCP'yi anlamanın en iyi yolu, büyük bir otele giriş (check-in) sürecini düşünmektir:

- **Sen (Cihaz):** Otele (ağa) yeni giriş yaptın. Adresin veya oda numaran (IP adresin) yok.
    
- **Resepsiyon (DHCP Sunucusu):** Otelin (ağın) yöneticisidir. Hangi odaların (IP'lerin) boş, hangilerinin dolu olduğunu bilir.
    
- **Süreç:**
    
    1. Lobide (ağda) bağırırsın: "HEY! RESEPSİYON NEREDE? BİR ODA İSTİYORUM!"
        
    2. Resepsiyon (sunucu) sesini duyar: "Merhaba, size 305 numaralı odayı (IP) 3 gün (kira süresi) için verebilirim."
        
    3. Sen tekrar bağırırsın: "TAMAMDIR! 305 NUMARALI ODAYI ALIYORUM!"
        
    4. Resepsiyon (sunucu) defterine not eder: "Oda 305, 3 günlüğüne bu misafire verildi." ve anahtarı (tüm ayarları) sana uzatır.
    
    
    #### 1. (D) DISCOVER - Keşif

- **Kim:** Ağa yeni bağlanan cihaz (İstemci).
    
- **Ne yapar:** Cihazın IP adresi yoktur. Bu yüzden ağdaki _herkese_ bir **broadcast (yayın)** paketi yollar.
    
- **Paketin Derin Detayları:**
    
    - **Kaynak IP:** `0.0.0.0` (Çünkü bir IP'si _yok_. "Ben hiçkimseyim" der.)
        
    - **Hedef IP:** `255.255.255.255` (Ağdaki _herkese_ yönelik yayın adresi. "Biri beni duysun!" der.)
        
    - **Kaynak MAC:** Kendi fiziksel MAC adresi (örn: `AA:BB:CC:11:22:33`)
        
    - **Hedef MAC:** `FF:FF:FF:FF:FF:FF` (Ethernet'teki herkese yayın MAC'i)
        
- **Mesaj:** "Ağda bir DHCP sunucusu var mı? Bana bir IP adresi lazım."
    

#### 2. (O) OFFER - Teklif

- **Kim:** Ağı dinleyen DHCP Sunucusu (Genellikle modeminiz/router'ınız).
    
- **Ne yapar:** DISCOVER paketini duyar. Kendi "IP havuzundan" (pool) boşta olan bir IP adresi seçer (örn: `192.168.1.100`).
    
- **Paketin Detayları:**
    
    - Sunucu, bu teklifi istemciye (genellikle **unicast** veya **broadcast** olarak) geri yollar.
        
    - Eğer unicast yollarsa: Paketi doğrudan istemcinin `AA:BB:CC:11:22:33` MAC adresine yollar.
        
- **Mesaj:** "Merhaba `AA:BB:CC...` MAC adresli cihaz. Sana `192.168.1.100` adresini 24 saatliğine (kira süresi) teklif ediyorum."
    

#### 3. (R) REQUEST - İstek

- **Kim:** İstemci.
    
- **Ne yapar:** Teklifi alır. (Eğer ağda birden fazla DHCP sunucusu varsa, birden fazla OFFER alabilir, ancak genellikle ilk geleni seçer).
    
- **Paketin Derin Detayları:**
    
    - Bu paket _tekrar_ **broadcast (`255.255.255.255`)** olarak yollanır.
        
    - **Neden Broadcast?** Bu çok önemli bir detaydır. İstemci, bu yayınla hem seçtiği sunucuya "Teklifini kabul ediyorum" der, hem de (varsa) diğer sunuculara "Teklifleriniz için teşekkürler ama başkasını seçtim" demiş olur. Bu sayede teklifi reddedilen sunucular, rezerve ettikleri IP'leri tekrar havuza koyabilir.
        
- **Mesaj:** "Ey tüm ağ! Ben `192.168.1.100` adresini (X sunucusunun verdiği) istiyorum."
    

#### 4. (A) ACKNOWLEDGEMENT - Onay

- **Kim:** İstemcinin teklifini kabul ettiği DHCP Sunucusu.
    
- **Ne yapar:** İsteği (REQUEST) alır. Bu IP adresini kendi veritabanına "kiralandı" (leased) olarak kaydeder (hangi MAC adresine, ne kadar süreyle verildiğini yazar).
    
- **Paketin Detayları:**
    
    - Genellikle unicast olarak (doğrudan istemcinin MAC adresine) son bir onay paketi yollar.
        
- **Mesaj:** "Anlaşıldı. `192.168.1.100` adresi, 24 saatliğine senindir. Al, kullan."
    

**İşlem Tamamlandı:** İstemci (laptop) bu ACK paketini aldığı anda, `192.168.1.100` IP adresini kendi ağ yapılandırmasına _resmen_ atar ve ağa dahil olur.

---

### 🧐 Sadece IP Değil: DHCP Seçenekleri (Options)

DHCP'nin asıl gücü, sadece bir IP adresi vermesi değil; bir **konfigürasyon paketi** sunmasıdır. ACK paketinin içinde IP'den çok daha fazlası vardır:

1. **Alt Ağ Maskesi (Subnet Mask):** (Zorunlu) Örn: `255.255.255.0`
    
2. **Ağ Geçidi (Router/Gateway):** (Çok Önemli) İnternete çıkış kapısının adresi. Örn: `192.168.1.1`
    
3. **DNS Sunucuları:** (Çok Önemli) `google.com` gibi isimleri IP'ye çevirecek sunucuların adresleri. Örn: `192.168.1.1` ve/veya `8.8.8.8`
    
4. **Kira Süresi (Lease Time):** (Zorunlu) Bu IP'nin ne kadar süreyle sende kalacağı.
    
5. _(Gelişmiş)_ Alan Adı (Domain Name), NTP Sunucusu (saat ayarı için), TFTP Sunucusu (ağdan boot etmek için) ve onlarca başka ayar.
    

---

### 🕒 Kira (Lease) Süreci: T1 ve T2

DHCP, IP'leri kalıcı olarak vermez, **kiralar**. Süre (örn: 24 saat) bitince ne olur?

- **T1 (Yenileme - 50%):** Kira süresinin yarısına gelindiğinde (örn: 12. saatte), istemci _sessizce_ (sadece o sunucuya **unicast** ile) bir DHCP REQUEST yollar: "Merhaba, kiramı 24 saat daha uzatmak istiyorum." Sunucu "OK" (ACK) derse, süre sıfırlanır.
    
- **T2 (Tekrar Bağlama - 87.5%):** Eğer T1'de sunucu cevap vermezse (belki sunucu çöktü), istemci sürenin %87.5'ine kadar bekler (örn: 21. saatte). Artık "panikler" ve _herkese_ (**broadcast**) bir DHCP REQUEST yollar: "HEY! Benim kiramı kim uzatabilir?"
    
- **Kira Sonu (100%):** Cevap alamazsa, kira biter. İstemci IP adresini bırakmak (`0.0.0.0` olmak) ve tüm DORA sürecine baştan başlamak zorundadır.
    

---

### 🏢 Kurumsal Kullanım: DHCP Relay (En Önemli 'Hack')

Bu kısım DevOps için çok kritiktir.

- **Sorun:** IP konusunda ne öğrenmiştik? **Router'lar broadcast (yayın) paketlerini iletmez!**
    
- **Sonuç:** DHCP (DISCOVER ve REQUEST adımları) broadcast kullandığı için, DHCP _sadece kendi yerel ağı (subnet/VLAN) içinde_ çalışır.
    
- Peki, 10 katlı bir binada 10 farklı VLAN (muhasebe, IT, misafir...) varsa ve _tek bir merkezi_ DHCP sunucusu kullanmak istiyorsak ne yapacağız?
    
- **Çözüm: DHCP Relay (veya IP Helper):**
    
    1. Her VLAN'daki **Router**, DHCP broadcast'lerini (UDP 67) dinleyecek şekilde ayarlanır.
        
    2. Router, `0.0.0.0`'dan gelen bir DISCOVER paketi "duyduğunda", o paketi _durdurur_.
        
    3. Router, o paketi **unicast** (normal IP paket) olarak paketler ve merkezi DHCP sunucusunun _gerçek_ IP adresine (`10.0.0.5` diyelim) yollar.
        
    4. Merkezi sunucu, bu "Relay" paketini alır, paketin hangi router'dan geldiğine bakar ("Ha, bu 3. kattaki muhasebe VLAN'ından gelmiş") ve o VLAN'a uygun bir IP teklifi (örn: `192.168.3.100`) yapar.
        
    5. Cevabı router'a geri yollar, router da cevabı istemciye iletir.
        

Böylece, broadcast trafiği yerel ağda kalırken, biz tek bir sunucuyla tüm ağı yönetebiliriz.

### 🔐 Siber Güvenlik Boyutu: DHCP Spoofing

- **Saldırı:** DHCP'nin bir kimlik doğrulaması yoktur. Ağa bir saldırgan (elinde Raspberry Pi ile) bağlanır ve _sahte bir DHCP sunucusu_ (Rogue DHCP) çalıştırır.
    
- Senin laptopun "DISCOVER" diye bağırır.
    
- Saldırganın sahte sunucusu, _gerçek sunucudan daha hızlı_ "OFFER" yollar.
    
- Senin laptopun "REQUEST" ile bu sahte teklifi kabul eder.
    
- **Sonuç:** Saldırgan sana bir IP verir, _ancak_ **Ağ Geçidi (Gateway)** ve **DNS Sunucusu** olarak _kendi bilgisayarının IP'sini_ verir.
    
- Artık senin _tüm_ internet trafiğin (banka, şifreler, her şey) saldırganın bilgisayarı üzerinden geçer (**Man-in-the-Middle**).
    

Bu, DHCP'nin derinlemesine bir analiziydi. DORA süreci, kira yenileme (T1/T2) ve özellikle de router'ların broadcast sorununu aşan **DHCP Relay** kavramı en kritik noktalardır.

[[AĞ TEMELLERİ]]