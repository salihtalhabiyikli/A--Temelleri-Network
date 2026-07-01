### ***KAPSÜLLEME VE ETHERNET ÇERÇEVESİ(FRAME)***
- Her ileti, kaynak ve hedef adreslerini içeren çerçeve adı verilen belirli bir biçimle kapsüllenir

### **HİYERARŞİK AĞ TASARIMI**
- Burdaki ağlar iki kısma ayrılır. Fiziksel ve mantıksal adresler
- Fiziksel adres (MAC adresi) değişmez ağ arayüz kartına(NIC) bu adres bilgisi işlenir.
- Mantıksal adresler (IP) değişebilir ve genelliklle bir ağ yöneticisi tarafından kişisel olarak atanır.

#### **HİYERARŞİK AĞLARIN FAYDALARI 
- Bu ağlarda verimlilik fazladır 
- Fonksiyon optimizasyonu daha fazladır
- Ağa dahil olan cihazlar diğer cihazın performansını etkilemez

### **HİYERARŞİ KATMANLARI**

**Acces Layer** : Erişim katmanıdır. Bu katman LAN'daki host cihazların ağa bağlanmasını sağlar 
**Distribution Layer**: Dağıtım katmanıdır.Bu katman daha küçük yerel ağları birbirine bağlar.
**Core Layer** : Çekirdek katmandır.Bu katman dağıtım katmanları arasında yüksek hız sağlar

### ERİŞİM KATMANI/ ACCES LAYER
###### **ERİŞİM KATMANI CİHAZLARI**
- Erişim katmanı aygıtları ağa katılması istenen cihazlara(kablolu veya kablosuz) bağlantı yolu sunar
###### **ETHERNET HUBLARI**
- Hub'lar bir bağlantı noktasından aldığı sinyali diğer tüm bağlantı noktalarından gönderir
###### **ETHERNET ANAHTARLARI 
- Anahtar(swich)cihazlar MAC adres tablosu tutarlar 
- İleti paketini belirli bir bağlantı noktasına göndermek için bu MAC tablosunu kullanırlar.
 
 - Bu tabloda bir boşluk oluştuğunda ARP protokolü çalışır bu adresi öğrenip yerine yazar.
### BROADCAST YAYINLARI 
- Yerel ağdaki cihazlar diğer tüm aygıtlarla bağlantı kurmak için broadcast yayın paketleri kullanır
- Genel yayın yapabilmek için hedef MAC adresi; FFFF.FFFF.FFFF.dir
 
 - Bu görselde bir şirket ağı **3 farklı departmana** ayrılmış:

- **Production (Üretim)**
    
- **Sales (Satış)**
    
- **Marketing (Pazarlama)**
    

Her departman, **kendi Broadcast Domain’ine** (yayın alanına) sahip.
### 🔹 **Broadcast Domain Nedir?**

Bir **broadcast domain**, bir cihazın gönderdiği yayın paketinin (örneğin “ARP Request”) ulaşabileceği cihazlar grubudur.

- Yani bir bilgisayar, “Benim IP adresim bu, MAC adresim ne?” diye sorduğunda sadece kendi **broadcast domain’indeki** cihazlar bu yayını duyar.
    
- Farklı broadcast domain’ler **birbirinin trafiğini duymaz**.

- - Her alan (Production, Sales, Marketing) içinde:
    
    - Bir **switch** (anahtar)
        
    - Birkaç **bilgisayar (host)**  
        bulunuyor.  
        Bu switch’ler, kendi bölümündeki bilgisayarların birbirine bağlanmasını sağlıyor.
        
- Ortadaki **router (yönlendirici)**, üç alanı birbirine bağlıyor.
    
    - Router sayesinde farklı broadcast domain’ler **birbirine erişebilir** (örneğin Sales’ten Production’a veri gönderilebilir).
        
    - Ancak router, broadcast paketlerinin **bir alandan diğerine geçmesine izin vermez** → Bu da **ağ trafiğini azaltır**.
    ### 🔹 **Özetle:**

|Bileşen|Görevi|
|---|---|
|**Switch**|Aynı broadcast domain içinde cihazları bağlar.|
|**Router**|Farklı broadcast domain’leri birbirine bağlar.|
|**Broadcast Domain**|Aynı ağa bağlı cihazların yayın trafiğini paylaşabildiği alan.|
**LAN ÜZERİNDEKİ BİR CİHAZIN BAŞKA BİR CİHAZA PAKET GÖNDEREBİLMESİ İÇİN**
- SOURCE MAC
- SOURCE IP
- DESTİNATİON IP
- DESTİNATİON MAC bilgilerine sahip olunmalıdır.

[[AĞ TEMELLERİ]]