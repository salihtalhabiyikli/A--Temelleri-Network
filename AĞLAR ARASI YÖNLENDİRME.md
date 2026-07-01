### **YEREL AĞLARIN BÖLÜNMESİ İÇİN KRİTERLER


##### BROADCAST CONTAİNMENT 
- Dağıtım katmanındaki yönlendiriciler genel yayın paketlerini bir LAN içerisinde kalacak şekilde sınırlandırabilir

#### SECURITY
- Dağıtım katmanındaki yönlendiriciler gizli bilgilerin bulunduğu belirli bilgisayar gruplarını ayırabilir koruyabilir

#### KONUMLAR 
- Dağıtım katmanındaki yönlendiriciler coğrafi olarak farklı lokasyonlara ayrılmış bir kuruluşun yerel ağlarını birbirine bağlamak için kullanılabilir

##### MANTIKSAL GRUPLAMA 
- Dağıtım katmanındaki yönlendiriciler şirket içindeki depertmanlar gibi ortak ihtiyaçları olan veya kaynaklara erişimi olan kullanıcıları mantıksal olarak gruplandırmak için yapılır.

### **YÖNLENDİRME**
Bu görsel, bir **veri paketinin ağ üzerinde taşınırken nasıl “kapsüllendiğini (encapsulation)”** gösteriyor.
## 🌐 **Genel Bakış**

Bu yapı bir **veri çerçevesi (frame)** ya da **paket**in farklı katmanlardaki adreslerini gösteriyor.

- MAC adresleri → **Veri Bağlantı (Data Link) katmanı**
    
- IP adresleri → **Ağ (Network) katmanı**
    
- Data + Trailer → **Üst katman verileri**
## 🧩 **1. Destination MAC Address (Hedef MAC Adresi)**

**BB:BB:BB:BB:BB:BB**  
Bu, verinin gideceği **yerel ağdaki cihazın donanım adresidir.**  
Her ağ kartına üretici tarafından atanır.

- Örneğin, “ben bu paketi aynı ağda B cihazına gönderiyorum” anlamına gelir.
    
- Bu adres **yönlendirme (routing)** sırasında her sıçramada (hop) **değişir**, çünkü her “router” paketi yeni MAC adresiyle gönderir.
    

---

## 🧩 **2. Source MAC Address (Kaynak MAC Adresi)**

**AA:AA:AA:AA:AA:AA**  
Bu, paketi gönderen cihazın ağ kartı adresidir.  
Her cihazın **benzersiz bir MAC adresi** vardır.  
Bu adres de yönlendirme boyunca **her sıçramada değişir** (örneğin, bir router’dan diğerine geçerken).

---

## 🧩 **3. Source IP Address (Kaynak IP Adresi)**

**10.0.0.1**  
Bu, paketi gönderen cihazın **mantıksal adresidir.**  
MAC adresi fiziksel, IP adresi ise mantıksaldır.  
IP adresleri ağlar arasında **değişmez** (paket hedefine ulaşana kadar aynı kalır).

---

## 🧩 **4. Destination IP Address (Hedef IP Adresi)**

**192.168.1.5**  
Bu, verinin ulaşmak istediği cihazın **IP adresidir.**  
Yani “paket, şu IP’ye ulaşsın” diyen bilgidir.  
MAC adresi değişebilir ama **hedef IP değişmez**.

---

## 🧩 **5. Data (Veri)**

Burada asıl iletilen içerik bulunur.  
Örneğin:

- HTTP isteği,
    
- E-posta içeriği,
    
- Dosya parçası,
    
- Ping paketi vb.
    

---

## 🧩 **6. Trailer (Çerçeve Sonu)**

Genellikle **Frame Check Sequence (FCS)** gibi hata denetimi verilerini içerir.  
Bu kısım, verinin bozulup bozulmadığını kontrol eder.

---

## ⚙️ **Kısaca Süreç:**

Bir cihazdan diğerine veri giderken şu şekilde ilerler 👇

| Katman                               | Adresleme Türü | Örnek                             |
| ------------------------------------ | -------------- | --------------------------------- |
| **Uygulama Katmanı**                 | Veri           | (örnek: HTTP isteği)              |
| **Ağ Katmanı (IP)**                  | IP adresleri   | 10.0.0.1 → 192.168.1.5            |
| **Veri Bağlantı Katmanı (Ethernet)** | MAC adresleri  | AA:AA:AA:... → BB:BB:BB:...       |
| **Fiziksel Katman**                  | Bitler         | 1’ler ve 0’lar ile kablodan geçer |

---

## 🚀 **Yönlendirme (Routing) Mantığı:**

- IP adresine göre **paket hangi ağa gideceğini bilir.**
    
- Her **router**, gelen paketin IP kısmına bakar:
    
    - “Hedef IP benim ağımda mı?” diye kontrol eder.
        
    - Değilse, **paketi bir sonraki router’a yollar.**
        
- Her yönlendirmede sadece **MAC adresleri yenilenir**, IP adresleri sabit kalır.

### YOL SEÇİMİ 
- Her yönlendiricinin her arabirimi farklı bir ağa bağlanır 
- Yönlendirme tablosu yerel ve uzak ağlara nasıl ulaşacağına ilişkin bilgiler içerir.
- Hedef IP adresi paketin dışına iletilecek arabirimi belirlemek için yönlendirme tablosundaki ağlarla karşılaştırılır ve kullanılır 
### YÖNLENDİRME TABLOSU GİRİŞLERİ 
- Bir yönlendirme tablosuna iki tür yol bilgisi eklenebilir
    - Diğer yöneticiden dinamik olarak öğreniliebilir
    - Bir ağ yöneticisi tarafından el ile girilebilir
- Varsayılan yol,paketleri yönlendirme tablosunda olmayan bir hedefe iletirken  kullanılan yönlendirici  arabirimidir
#### VARSAYILAN AĞ GEÇİDİ
- Bir ana bilgisayar aynı ağdaki bir aygıta mesaj gönderdiğinde mesajı doğrudan iletir ve MAC adresini bulmak için ARP'yi kullanır.
- Her ana bilgisayarın aynı ağdaki yönlendiricinin IP adresi olan doğru varsayılan ağ geçidine sahip olması çok önemlidir.

### LAN OLUŞTURMA 
- LAN'lar tek bir idari kontrol altında 
- Lan'lar genellikle kablolu ethernet veya kablosuzdur 

### 🔹 **1. Broadcast Containment (Yayın Kısıtlama)**

Bir **broadcast** (yayın) mesajı, aynı ağdaki tüm cihazlara gönderilen mesajdır.  
Örneğin bir cihaz “Benim IP adresim bu, MAC adresim kimde?” diye sorduğunda bu bir broadcast’tir.

**Broadcast containment**, bu tür yayınların **sadece kendi ağında kalmasını** sağlar.

- Router’lar **yayın trafiğini durdurur**, başka ağlara geçmesine izin vermez.
    
- Bu sayede **gereksiz ağ trafiği azaltılır.**
    

🧠 Örnek:  
Satış departmanındaki yayın mesajı, pazarlama ağına geçmez → performans artar.

---

### 🔹 **2. Logical Grouping (Mantıksal Gruplama)**

Cihazların **fiziksel olarak değil, mantıksal olarak gruplandırılması**dır.  
Yani aynı binada olmasalar bile aynı “ağ grubu” içinde olabilirler.

🧠 Örnek:  
VLAN (Virtual LAN) ile “Mühendislik” ve “Destek” ekiplerini ayrı gruplara bölebilirsin.

---

### 🔹 **3. Routing Table (Yönlendirme Tablosu)**

Router’ın **hangi IP adresine hangi yoldan ulaşacağını** gösteren bir listedir.  
Her router’ın kendi yönlendirme tablosu vardır.  
Tabloda şunlar bulunur:

- Hedef ağ (Destination Network)
    
- Ağ maskesi (Subnet Mask)
    
- Sonraki durak (Next Hop)
    
- Arabirim (Interface)
    

🧠 Örnek:

`Destination      Gateway        Interface 192.168.1.0      10.0.0.2       Gig0/0 10.0.0.0         Direct         Gig0/1`

---

### 🔹 **4. Path Selection (Yol Seçimi)**

Birden fazla yol varsa, router **en uygun yolu** seçer.  
Bu seçim **routing protokollerine (örneğin OSPF, RIP, EIGRP)** göre yapılır.

🧠 Örnek:  
Hem 10 ms hem 5 ms’lik iki rota varsa, **5 ms olan** seçilir.

---

### 🔹 **5. Default Gateway (Varsayılan Ağ Geçidi)**

Bir cihaz, kendi ağı dışında bir IP’ye ulaşmak isterse paketi **default gateway’e (modeme veya router’a)** yollar.  
Yani “ben bu adresi bilmiyorum, sen ilet” dediği kapıdır.

🧠 Örnek:  
Bilgisayarın IP’si: `192.168.1.10`  
Default gateway: `192.168.1.1`  
Sen google.com’a gittiğinde önce `192.168.1.1`’e gönderirsin, oradan internete çıkar.

---

### 🔹 **6. Default Route (Varsayılan Rota)**

Router’ın bilmediği bir IP adresine ulaşmak için kullandığı **varsayılan yönlendirme kuralıdır.**  
Yani “hangi ağa ait olduğunu bilmiyorsam, bu rotayı kullan” der.

🧠 Örnek:

`0.0.0.0/0 → 10.0.0.2`

Bu demektir ki:

> “Tüm bilinmeyen trafiği 10.0.0.2’ye gönder.”

---

### 🔹 **7. Local Area Network (LAN)**

**Aynı fiziksel alan içinde** bulunan cihazların oluşturduğu ağdır.  
Ev ağı, ofis ağı, laboratuvar ağı birer LAN’dır.  
LAN’larda genellikle Ethernet veya Wi-Fi kullanılır.

🧠 Örnek:  
Evinde modemine bağlı bilgisayar, tablet ve telefon aynı **LAN** içindedir.

---

### 🔹 **8. Local Network (Yerel Ağ)**

Bir cihazın **kendi bağlı olduğu ağ segmentidir.**  
Aynı IP bloğunu paylaşan cihazlar **aynı local network** içindedir.

🧠 Örnek:  
`192.168.1.0/24` ağına bağlı tüm cihazlar aynı local network’tedir.

---

### 🔹 **9. Remote Network (Uzak Ağ)**

Router’ın dışındaki, başka bir ağa ait IP bloğudur.  
Local network’te olmayan cihazlara ulaşmak için **routing** gerekir.

🧠 Örnek:  
Sen `192.168.1.10`’dasın, ama `10.0.0.5`’e bağlanmak istiyorsun → bu bir **remote network** bağlantısıdır.

---

## 🔁 **Özet Akış**

| Kavram                    | Ne Yapar                                           |
| ------------------------- | -------------------------------------------------- |
| **Broadcast Containment** | Yayın trafiğini sınırlar                           |
| **Logical Grouping**      | Cihazları mantıksal olarak böler (ör. VLAN)        |
| **Routing Table**         | Router’ın yön bilgilerini tutar                    |
| **Path Selection**        | En iyi yolu seçer                                  |
| **Default Gateway**       | Cihazın dış dünyaya çıkış kapısı                   |
| **Default Route**         | Router’ın bilinmeyen hedefler için kullandığı rota |
| **LAN**                   | Küçük yerel ağ                                     |
| **Local Network**         | Cihazın bulunduğu ağ                               |
| **Remote Network**        | Harici, başka bir ağ                               |
[[AĞ TEMELLERİ]]


