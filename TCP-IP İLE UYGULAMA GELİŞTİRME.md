TCP-IP protokolü eksiksiz ve doğru sıralı veri iletiminde kullanılan yaygın protokollerden birisidir. 
Burda değinmemiz gereken bir kaç teknik terim vardır. 

### <font color="#ff0000">Portlar </font>
- İki cihaz haberleşirken mesaj doğru bilgisayara gittiği gibi doğru uygulamayada gitmelidir. 
- IP apartman numarası port ise kapı numarası gibidir. 

Bir bilgisayarda ortalama 65.536 tane port bulunur. Bu portlar otomatik olarak dağıtılmazlar. Bu portlar standart olarak 3 kategoriye ayrılmıştır 


1. İyi Bİlinen Portlar ( 0-1023)
Bu portlar internet ortamına ayrılmıştır. Bu portlara erişiminiz için genellikle root yetkisi gerekmektedir. 

<font color="#00b050">80 : Http ( Şifresiz web trafiği)</font>
<font color="#00b050">443 : HTTPS (Şifreli Web Trafiği)</font>
<font color="#00b050">22 : SSH ( Sunucuya uzaktan komut satırı bağlantısı)</font>
<font color="#00b050">21: FTP (Dosya Transferi)</font>

2. Kayıtlı Portlar (1024-49151)

Bu portlar geliştiricilerin ve yazılım şirletlerinin kullandığı daha özgür portlardır.

<font color="#00b050">3306 : MySql Veritabanı </font>
<font color="#00b050">5432 : Postgre Sql Veritabanı </font>
<font color="#00b050">8000,8080 : yerel Frameworkler </font>

3. Dİnamik Portlar (49152-65635)

İşin yönetim kısmının en zor olduğu kısım burasıdır. Bu portları sunucular değil sunucuya bağlanan müşteriler kullanır tarayıcınızdan bir web sitesine girmek istediğinizde işletim sisteminiz size bu aralıktan rastgele bir port verir ve geçici süre kullanırsınız. 
Veri paketi sunucunun `443` numaralı portuna gider, sunucu cevabı hazırladığında senin bilgisayarındaki o geçici `52041` numaralı porta geri yollar. İşlem bitince ve tarayıcı sekmesini kapattığında bu port sistem tarafından serbest bırakılır.


Bu kısımda konuştuğumuz portlar tamamen yazılımsaldır.  Bu portlar işletim sisteminin çekirdeğinde tutulan devasa bir socket tablosu veya bir tür yönlendirme rehberidir. 


### Veri Porta Nasıl Gelir 
- İnternetten gelen veri paketi ya ethernet ya da wifi alıcısına çarpar. Ağ kartınız bunu 1 ve 0 lara çevirerek işletim sistemine teslim eder. 

- Bu paketi alan işletim sistemi üzerindeki TCP/IP etiketini okur o etikette şuna benzer bir bilgi yazar. 192.168.1.5 3306 bunlardan birisi cihazın IPsi diğeri ise uygulamanın çalıştığı porttur. 
- Ardından işletim sistemi kernelde çalışan socket tablosundan o portu hangi uygulamanın dinlediğine bakar ve yönlendirir. 

### Portları Bizmi Belirliyoruz 

 Bir uygulama bir veya birden fazla api kullanabilir. Ve bu kısmı tamamen belirleyen geliştiricidir. 
 - **Port Nedir?** Fiziksel bir kablo girişi değil, işletim sisteminin çekirdeğinde (RAM'de) tutulan **mantıksal bir kapı numarasıdır.**
    
- **Görevi:** Sunucuya gelen veri paketini (IP sayesinde binaya ulaşan veriyi), içerideki **doğru uygulamaya** (Web, Veritabanı, Oyun vs.) yönlendirmektir.
    
- **Bağımsızlık:** Bir uygulamanın hangi portu (veya portları) dinleyeceğine işletim sistemi değil, tamamen **geliştirici** karar verir.
    
- **Kapasite Yanılgısı:** Bir port (örneğin `8000` portu) sadece 1 kişiyi dinlemez. Aynı port üzerinden aynı anda on binlerce kullanıcı uygulamaya bağlanabilir; port bir sınır değil, sadece bir adres etiketidir.
    

**⚙️ Mühendislik Standardı (Best Practice)** Uygulama geliştirirken port numarası asla kodun içine sabitlenmez (Hardcoding). Uygulamanın her sunucuda çökmeden çalışabilmesi için port bilgisi **Çevre Değişkenleri (.env)** üzerinden dinamik olarak çekilir.

Python

```
# Doğru Kullanım
import os
dinlenecek_port = os.getenv("PORT", 8000)
app.run(port=dinlenecek_port)
```