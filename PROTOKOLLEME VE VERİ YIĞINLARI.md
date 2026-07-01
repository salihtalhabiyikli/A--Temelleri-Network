  - Cihazlar arasındaki iletişimin başarılı bir şekilde sürdürülebilmesi bir dizi protokol arasındaki etkileşime bağlıdır.
- Bu protokoller cihazlara yüklenen farklı yazılım ve donanımlar ile uygulanır.

## 🧱 **1️⃣ OSI (Open Systems Interconnection) Modeli**

**7 katmandan** oluşur.  
Her katman bir öncekine hizmet eder, bir sonrakine veri sağlar.

| Katman No | Katman Adı                    | Görevi                                                                        | Örnek Protokoller             |
| --------- | ----------------------------- | ----------------------------------------------------------------------------- | ----------------------------- |
| **7**     | **Uygulama (Application)**    | Kullanıcıya en yakın katman. Uygulamalar burada ağ servislerini kullanır.     | HTTP, HTTPS, FTP, DNS, SMTP   |
| **6**     | **Sunum (Presentation)**      | Veriyi gösterime hazır hale getirir, şifreleme veya sıkıştırma yapar.         | SSL/TLS, JPEG, MPEG           |
| **5**     | **Oturum (Session)**          | İki sistem arasındaki bağlantıyı kurar, yönetir ve sonlandırır.               | NetBIOS, RPC                  |
| **4**     | **Taşıma (Transport)**        | Veriyi paketlere böler, sıralar, hatasız iletim sağlar.                       | TCP, UDP                      |
| **3**     | **Ağ (Network)**              | Paketlerin hedefe hangi yoldan gideceğine karar verir (yönlendirme).Router    | IP, ICMP, IPsec               |
| **2**     | **Veri Bağlantı (Data Link)** | Aynı ağ içindeki cihazlar arası veri iletimi.                                 | Ethernet, PPP, MAC            |
| **1**     | **Fiziksel (Physical)**       | Elektrik sinyalleri, kablolar, fiber, radyo dalgaları gibi fiziksel ortamlar. | RJ45, Wi-Fi, USB, fiber optik |

| Aşama | Katman     | Ne olur                                     | Protokoller      |
| ----- | ---------- | ------------------------------------------- | ---------------- |
| 1️⃣   | Uygulama   | Tarayıcı HTTP isteği oluşturur.             | HTTP             |
| 2️⃣   | Taşıma     | İstek TCP bağlantısına paketlenir.          | TCP              |
| 3️⃣   | İnternet   | Paket IP adresine yönlendirilir.            | IP               |
| 4️⃣   | Ağ erişimi | Paket fiziksel kablo/sinyal ile gönderilir. | Ethernet / Wi-Fi |
```arduino
Uygulama    ← HTTP, FTP, DNS
Taşıma      ← TCP, UDP
İnternet    ← IP, ICMP
Ağ Erişim   ← Ethernet, Wi-Fi, MAC
```
ipconfig /all
```
C:\Users\msı>ipconfig /all

Windows IP Configuration

   Host Name . . . . . . . . . . . . : DESKTOP-NELI3GU
   Primary Dns Suffix  . . . . . . . :
   Node Type . . . . . . . . . . . . : Hybrid
   IP Routing Enabled. . . . . . . . : No
   WINS Proxy Enabled. . . . . . . . : No
   DNS Suffix Search List. . . . . . : kayseri.edu.tr

Ethernet adapter Ethernet:

   Media State . . . . . . . . . . . : Media disconnected
   Connection-specific DNS Suffix  . :
   Description . . . . . . . . . . . : Realtek PCIe GbE Family Controller
   Physical Address. . . . . . . . . : 34-5A-60-8B-78-55
   DHCP Enabled. . . . . . . . . . . : Yes
   Autoconfiguration Enabled . . . . : Yes

Ethernet adapter Ethernet 2:

   Connection-specific DNS Suffix  . :
   Description . . . . . . . . . . . : VirtualBox Host-Only Ethernet Adapter
   Physical Address. . . . . . . . . : 0A-00-27-00-00-0A
   DHCP Enabled. . . . . . . . . . . : No
   Autoconfiguration Enabled . . . . : Yes
   Link-local IPv6 Address . . . . . : fe80::f3ad:77f8:e483:c2ce%10(Preferred)
   IPv4 Address. . . . . . . . . . . : 192.168.56.1(Preferred)
   Subnet Mask . . . . . . . . . . . : 255.255.255.0
   Default Gateway . . . . . . . . . :
   DHCPv6 IAID . . . . . . . . . . . : 772407335
   DHCPv6 Client DUID. . . . . . . . : 00-01-00-01-30-42-3E-06-34-5A-60-8B-78-55
   NetBIOS over Tcpip. . . . . . . . : Enabled

Wireless LAN adapter Yerel Ağ Bağlantısı* 9:

   Media State . . . . . . . . . . . : Media disconnected
   Connection-specific DNS Suffix  . :
   Description . . . . . . . . . . . : Microsoft Wi-Fi Direct Virtual Adapter
   Physical Address. . . . . . . . . : 9C-67-D6-8F-D8-98
   DHCP Enabled. . . . . . . . . . . : Yes
   Autoconfiguration Enabled . . . . : Yes

Wireless LAN adapter Yerel Ağ Bağlantısı* 10:

   Media State . . . . . . . . . . . : Media disconnected
   Connection-specific DNS Suffix  . :
   Description . . . . . . . . . . . : Microsoft Wi-Fi Direct Virtual Adapter #2
   Physical Address. . . . . . . . . : 9E-67-D6-8F-D8-97
   DHCP Enabled. . . . . . . . . . . : Yes
   Autoconfiguration Enabled . . . . : Yes

Wireless LAN adapter Wi-Fi:

   Connection-specific DNS Suffix  . : kayseri.edu.tr
   Description . . . . . . . . . . . : Intel(R) Wi-Fi 6E AX211 160MHz
   Physical Address. . . . . . . . . : 9C-67-D6-8F-D8-97
   DHCP Enabled. . . . . . . . . . . : Yes
   Autoconfiguration Enabled . . . . : Yes
   Link-local IPv6 Address . . . . . : fe80::dde:5961:b015:326%18(Preferred)
   IPv4 Address. . . . . . . . . . . : 10.200.162.85(Preferred)
   Subnet Mask . . . . . . . . . . . : 255.255.248.0
   Lease Obtained. . . . . . . . . . : 6 Kasım 2025 Perşembe 09:19:52
   Lease Expires . . . . . . . . . . : 7 Kasım 2025 Cuma 01:27:16
   Default Gateway . . . . . . . . . : 10.200.160.1
   DHCP Server . . . . . . . . . . . : 10.200.0.8
   DHCPv6 IAID . . . . . . . . . . . : 261908438
   DHCPv6 Client DUID. . . . . . . . : 00-01-00-01-30-42-3E-06-34-5A-60-8B-78-55
   DNS Servers . . . . . . . . . . . : 10.200.0.2
                                       10.200.0.3
   NetBIOS over Tcpip. . . . . . . . : Enabled

Ethernet adapter Bluetooth Ağ Bağlantısı:

   Media State . . . . . . . . . . . : Media disconnected
   Connection-specific DNS Suffix  . :
   Description . . . . . . . . . . . : Bluetooth Device (Personal Area Network)
   Physical Address. . . . . . . . . : 9C-67-D6-8F-D8-9B
   DHCP Enabled. . . . . . . . . . . : Yes
   Autoconfiguration Enabled . . . . : Yes
```

### 📋 **Bilgiler:**

| Bilgi                        | Açıklama                                         |
| ---------------------------- | ------------------------------------------------ |
| **Host Name**                | Bilgisayarın ağdaki adı                          |
| **Description**              | Ağ kartının adı (örneğin Intel Wi-Fi 6 AX200)    |
| **Physical Address**         | MAC adresi (benzersiz donanım kimliği)           |
| **DHCP Enabled**             | IP otomatik mi alıyor (Yes/No)                   |
| **IPv4 Address**             | Cihazına atanmış IP adresi (örnek: 192.168.1.10) |
| **Subnet Mask**              | Ağ maskesi (örnek: 255.255.255.0)                |
| **Default Gateway**          | Modemin IP adresi (örnek: 192.168.1.1)           |
| **DNS Servers**              | Alan adlarını çözen sunucuların IP adresleri     |
| **Lease Obtained / Expires** | IP kiralama süresi (DHCP ile alındıysa)          |

### 💡 **Ekstra Faydalı Komutlar:**

|Komut|Açıklama|
|---|---|
|`ipconfig`|Temel IP bilgilerini gösterir (sadece IPv4, ağ geçidi vb.)|
|`ipconfig /release`|IP adresini bırakır (yeniden almak için kullanılır).|
|`ipconfig /renew`|DHCP’den yeni IP adresi ister.|
|`ipconfig /flushdns`|DNS önbelleğini temizler (site açılmıyorsa işe yarar).|
### **YENİ KOMUTLAR**  
### 🔹 **1. Message Format (Mesaj Biçimi)**

Bir cihazdan diğerine gönderilen **veri paketlerinin yapısını** ifade eder.  
Her mesaj belirli bir **başlık (header)**, **veri (data)** ve bazen de **son (trailer)** kısmından oluşur.  
👉 Örnek:  
Bir e-posta gönderirken mesajın formatı “kimden”, “kime”, “konu” ve “gövde” gibi bölümler içerir.

---

### 🔹 **2. Message Size (Mesaj Boyutu)**

Gönderilen mesajın **ne kadar büyük** olduğunu belirtir.  
Ağlarda her paketin **maksimum boyutu** vardır. (Örneğin Ethernet’te genelde 1500 byte).  
Çok büyük veri gönderilecekse, **paketlere bölünür**.

---

### 🔹 **3. Timing (Zamanlama)**

İletişimde verilerin **ne zaman, hangi hızla** gönderileceğini belirler.  
Üç önemli unsur:

- **Kronoloji:** Kim önce konuşacak?
    
- **Hız (Speed):** Veri saniyede kaç bit gönderiliyor?
    
- **Senkronizasyon:** Gönderici ve alıcı aynı hızda mı çalışıyor?
    

---

### 🔹 **4. Encoding (Kodlama)**

Bilgilerin **1’ler ve 0’lar** hâline nasıl çevrildiğini belirler.  
Örneğin:  
Bir “A” harfi bilgisayarda **01000001** olarak temsil edilir.  
Bu, verinin kablo üzerinden iletilebilmesi için gereklidir.

---

### 🔹 **5. Encapsulation (Kapsülleme)**

Veri bir katmandan diğerine geçerken, **her katman kendi başlığını ekler**.  
👉 Örnek:  
Uygulama Katmanı → TCP Başlığı → IP Başlığı → Ethernet Başlığı → Bitler.  
Yani veri, **katman katman sarılır** (tıpkı bir hediye paketi gibi).

---

### 🔹 **6. Message Pattern (İletişim Deseni)**

Cihazlar arasındaki iletişim **nasıl ilerliyor**?

- **Unicast:** 1 cihaza gönderim (örnek: WhatsApp mesajı) 
    
- **Broadcast:** Tüm ağdaki cihazlara gönderim
    
- **Multicast:** Belirli bir grup cihaza gönderim (örnek: canlı yayın)
    

---

### 🔹 **7. Standards (Standartlar)**

Ağlar arasında uyumluluk için belirlenen **kurallar**dır.  
Farklı üreticilerin cihazlarının birbirini anlaması için standartlar gerekir.  
👉 Örnek: Wi-Fi, Ethernet, Bluetooth standartları.


---

### 🔹 **9. TCP/IP Model**

İnternetin temel iletişim modeli.  
4 Katmandan oluşur:

1. **Network Access (Fiziksel + Veri bağlantı)**
**Görevleri:**

- Veriyi bit'lere (1 ve 0'lara) dönüştürmek.
    
- Sinyali kabloya (Ethernet) veya havaya (Wi-Fi) göndermek.
    
- Aynı ağdaki cihazların birbirini bulmasını (ARP Protokolü) sağlamak.
    
2. **Internet (IP)**
    
3. **Transport (TCP, UDP)**
-  Üst katmandan gelen büyük veriyi alır ve "segment" (parça) veya "datagram" adı verilen daha küçük parçalara böler. Hedefte bu parçaları tekrar birleştirir.
    
5. **Application (HTTP, FTP, DNS, vb.)**
    

---

### 🔹 **10. OSI Reference Model**

Daha detaylı bir modeldir.  
7 Katmandan oluşur:

1. **Physical** – Kablo, sinyaller
    
2. **Data Link** – MAC adresi, çerçeveler
    
3. **Network** – IP adresi, yönlendirme
    
4. **Transport** – TCP/UDP bağlantıları
    
5. **Session** – Oturum yönetimi
    
6. **Presentation** – Veri biçimi, şifreleme
    
7. **Application** – Kullanıcıya yakın protokoller (HTTP, FTP…)
    

---

### 🔹 **11. HTTP (HyperText Transfer Protocol)**

Web sitelerinin **tarayıcılarla iletişim kurmasını sağlayan** protokoldür.  
İstemci (senin tarayıcın) ile sunucu arasında “istek” ve “yanıt” gönderilir.

---

### 🔹 **12. TCP (Transmission Control Protocol)**

Verinin **güvenli ve sıralı** şekilde ulaşmasını sağlar.  
Kaybolan paketleri yeniden ister.  
Örnek: Web, e-posta, dosya transferi.

---

### 🔹 **13. Ethernet**

Kablolu ağlarda en yaygın kullanılan teknolojidir.  
Cihazların **fiziksel olarak** birbirine bağlanmasını sağlar.  
Veriler “frame (çerçeve)” denen birimlerle iletilir.

---

### 🔹 **14. MAC Address (Media Access Control Adresi)**

Her ağ kartına **benzersiz olarak atanmış kimlik numarasıdır**.  
👉 Örnek: `00:1A:2B:3C:4D:5E`  
Aynı IP ağı içindeki cihazları **donanım düzeyinde** ayırt eder.

[[AĞ TEMELLERİ]]
