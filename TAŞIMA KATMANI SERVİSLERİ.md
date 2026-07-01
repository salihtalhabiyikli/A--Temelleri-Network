Taşıma Katmanı (Transport Layer), ağ mimarisinin en kritik ve "işe yarar" katmanlarından biridir. OSI modelinde 4. katman, TCP/IP modelinde ise Uygulama Katmanı ile İnternet Katmanı arasında yer alır.

- Bu katmanın temel amacı farklı ana makinelerde çalışan uygulamalar arasında mantıksal bir bağ kurmaktır.
- Yani bundan bir önceki katman olan network katmanı paketleri bilgisayardan bilgisayara taşırken bu katman uygulamadan uygulamaya taşımaktadır 

- Bir paket bilgisayara geldiğinde (IP adresi sayesinde), Taşıma Katmanı bu paketin **hangi uygulamaya** (Chrome'a mı, Spotify'a mı, yoksa oyuna mı) gideceğini belirler.
    
- Bunu **Port Numaraları** ile yapar. Her uygulama kendine özel bir kapı numarası (port) kullanır.

- ### **A) Güvenli Yol: TCP**

- **Adı:** Transmission Control Protocol
    
- **Özelliği:** Güvenilir ve garantilidir.
    
- **Nasıl Çalışır:** Veriyi göndermeden önce bağlantı kurar. Paketler kaybolursa veya sırası bozulursa **fark eder ve düzeltir**.
    
- **Ne zaman kullanılır:** Veri kaybının kabul edilemez olduğu yerlerde. (Örnek: Web siteleri, e-posta, dosya indirme)
    
- **Dezavantajı:** Yavaştır, çünkü çok fazla kontrol yapar.
- 
TCP, veri göndermeden önce alıcıyla bir "el sıkışma" yapar. Bu, her iki tarafın da iletişime hazır olduğunu doğrular.

Bu işlem 3 adımdan oluşur (SYN, SYN-ACK, ACK):

1. **Gönderici (SYN):** Alıcıya bir **SYN** paketi gönderir.
    
    - _Anlamı: "Merhaba, seninle konuşmak istiyorum. Hazır mısın?"_
        
2. **Alıcı (SYN-ACK):** Göndericiye bir **SYN-ACK** paketi ile cevap verir.
    
    - _Anlamı: "Evet, hazırım. Sen de benim mesajımı aldın mı?"_
        
3. **Gönderici (ACK):** Alıcıya bir **ACK** paketi daha gönderir.
    
    - _Anlamı: "Mesajını aldım. Anlaştık. Veriyi göndermeye başlıyorum."_
        

Bu 3 adım tamamlandıktan sonra "bağlantı kurulmuş" sayılır ve asıl veri aktarımı başlar.

TCP, gönderdiği veriyi "segment" adı verilen daha küçük parçalara böler.

- **Sıra Numaraları (Sequence Numbers):** TCP, her segmente bir sıra numarası verir.
    
    - _Örneğin:_ 1. segment, 2. segment, 3. segment...
        
    - _Faydası:_ Alıcı, paketler karışık sırada gelse bile (ki bu sık olur) onları doğru sıraya dizebilir.
        
- **Onay Numaraları (Acknowledgement - ACKs):**
    
    - Alıcı, bir segmenti başarıyla aldığında, göndericiye bir **ACK (Onay)** paketi gönderir.
        
    - _Anlamı:_ "3 numaralı segmenti aldım, şimdi bana 4 numaralıyı gönder."
        
    - Eğer gönderici belirli bir süre içinde bir segment için ACK alamazsa, o segmentin yolda kaybolduğunu varsayar ve **aynı segmenti yeniden gönderir**.
        

Bu "Sıra Numarası + ACK + Yeniden Gönderme" mekanizması, veri kaybını neredeyse imkansız hale getirir.

### **B) Hızlı Yol: UDP**

- **Adı:** User Datagram Protocol
    
- **Özelliği:** Hızlı ve basit.
    
- **Nasıl Çalışır:** Kontrol veya düzeltme yapmaz. Veriyi sadece "fırlatır" ve ulaşıp ulaşmadığını umursamaz.
    
- **Ne zaman kullanılır:** Hızın, kaliteden daha önemli olduğu yerlerde. (Örnek: Online oyunlar, canlı yayın, video konferans)
    
- **Dezavantajı:** Güvenilmezdir, paketler kaybolabilir.[[AĞ TEMELLERİ]]