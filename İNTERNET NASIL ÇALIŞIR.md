Bir geliştirici olarak internetin nasıl çalıştığını merak etmeniz ve okumanız emin olun sizi diğer geliştiricilerden ayıracaktır. 
Bu kısımda internetten önce öğrenmeniz gereken bir kavram bulunuyor değerli okurlar. 

### AĞ 
- Ağ aslında kısaca birbirine bağlı bilgisayarlar zinciridir. Mesela modeminizi bir bilgisayar sayalım telefonunuz bilgisayarınız ve tabletiniz modeme bağlı. Sürekli bir veri akışı mevcut. Bu sizin local ağınızdır. Mahalledeki herkesin böyle bir ağı olduğunu düşünelim. 

- İşte bu ağlar topluluğuna biz internet diyoruz. Aslında temel amacı herhangi bir konuma bağlı kalmayacak bir iletişim kanalı kurmaktır. 

- İnternet kendi içinde cihazlar arası veri trafiğini yönetmekle sorumlu birbirine bağlı yönlendiricileri oluşturan genel ağdır. 
- İnternet üzerinden veri gönderdiğinizde bu veri küçük paketlere bölünür ve yönlendiriciye gider. Yönlendirici paketi inceler ve sonraki yönlendiriciye gönderir bu adım paket hedefe ulaşana kadar devam eder. 

IP -> İnternet Protokolü -> Paketlerin doğru hedefe gitmesinden sorumludur.
TCP -> İletim Kontrol Protokolü  -> Paket parçalarının doğru sırayla ve eksiksiz gitmesinden sorumludur. 


Şimdilik bu ikisini bilmeniz yeterlidir.Bu  temel kavramları anlamak sizi bir geliştirici veya yazılımcıdan ziyade sistem kuran bir mühendise dönüştürecektir. 



### NEDEN PROTOKOLLER VAR ?
- Protokoller bir nevi iletişimin koşullarıdır. Bir iletişimi tipikleştiren ve güvenli kılan o an kullanılan protokollerdir. İnternette bir çok protokol kullanılmaktadır 

- IP, veri paketlerini doğru hedeflerine yönlendirmekten sorumluyken, TCP ve UDP paketlerin güvenilir ve verimli bir şekilde iletilmesini sağlar. DNS, alan adlarını IP adreslerine çevirmek için kullanılır ve HTTP, istemciler ve sunucular arasında veri aktarımı için kullanılır.

# Alan Adı ve IP Adreslerinin Farkları 

### IP NEDİR?
- En basit tanımıyla IP internet üzerindeki cihazların birbiriyle bağlantı kurmak için kullandığı temel kurallar dizisidir.
- Ağdaki her cihazın bir IPsi olması gerekmektedir. IP hem burdaki adreslemeyi sağlar hemde paket iletiminde adres niteliği taşır.

 - Alan adıysa Ip'lerin tersine insanlar tarafından okunabilen adreslerdir mesela google.com gibi örnekler verilebilir. 

#### İki Tür IP Adresi Vardır 

**IPv4
- En yaygın kullanılan versiyon
- `192.168.1.1` veya `172.217.16.142` (Google) gibi görünür.
- Dört adet sayıdan oluşur ve her sayı 0-255 arasındadır buda toplamda 32 bit yapar
- Yaklaşık 4.3 milyar benzersiz adres üretebilir. Bu sayı, internete bağlanan cihazların artmasıyla tükenmeye başlamıştır.

- **IPv6 (Internet Protocol version 6):**

- IPv4 adreslerinin tükenmesi sorununa çözüm olarak geliştirilmiştir.
    
- Çok daha uzundur (128-bit) ve `2001:0db8:85a3:0000:0000:8a2e:0370:7334` gibi görünür.
    
- Neredeyse sonsuz sayıda (trilyonlarca) adres sağlayabilir. Geleceğin standardıdır.


### HTTP ve HTTPS'ye  Giriş

HTTP  : Hypertext Transfer Protocol 
HTTPS :  HTTP Secure 

HTTP bir istemcı ve sunucu arasında veri aktarımı için kullanılan bir protokoldür. Bir web sitesini ziyaret ettiğinizde tarayıcınız sunucuya bir http isteği göndererek açmaya çalıştığınız web sayfasını yada başka bir medyayı talep eder.  Daha sonra sunucu tarayıcıya istenilen bilgileri tekrar HTTP yanıtı olarak gönderir. 

### HTTP ANATOMİSİ 
```HTTP
POST /api/haberler HTTP/1.1 // Bu kısımda istek detaylarını yazarız 
Host: www.orneksite.com -- İsteğin nereye olacağı 
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) -- İsteğin yapıldığı cihaz, bot ,tarayıcı 
Content-Type: application/json -- Ne gönderildiği ve formatı 
Authorization: Bearer abc123xyz --Yetkilendirme 

{
  "kategori": "yapay-zeka",  -- istek detayları 
  "limit": 10
}
```

### Hızlı Karşılaştırma Tablosu

|**Özellik**|**HTTP**|**HTTPS**|
|---|---|---|
|**Açılımı**|Hypertext Transfer Protocol|Hypertext Transfer Protocol **Secure**|
|**Veri Durumu**|Düz Metin (Okunabilir)|Şifrelenmiş (Okunamaz)|
|**Güvenlik**|Yok (Hackerlar veriyi çalabilir)|Yüksek (Aradaki kimse veriyi okuyamaz)|
|**Port**|80|443|
|**Sertifika**|Gerekmez|SSL/TLS Sertifikası Şarttır|
|**Kullanım Yeri**|Artık neredeyse hiç kullanılmıyor|Modern webin ve API'lerin %99'u (Standart)|
 - Burda şu konuya açıklık getirelim asla kodunuzda httpmi yoksa httpsmi kullanacağınızı yazmazsınız. Sizin yazdığınız uygulama tıpkı bir http olarak konuşur. Tüm güvenlik önlemi aslında sunucuda alınmaktadır. 
 - 