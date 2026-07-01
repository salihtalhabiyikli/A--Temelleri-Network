- Açılışı domain name systemdir 
- IP adreslerinin okunabilir hali yani alan adıdırlar 

- Alan adları siz tarayıcınıza youtube.com yerine 172.128.45 yazmayın diye vardır 
- DNS'ler hızlı olması amacıyla UDP protokolü kullanmaktadır bu protokol paket sorgusu yapmadan doğrudan eşleştirme yapmaktadır. 

-  Tarayıcıdan dnsye gelen veriler 1 ve 0 olarak gelir okunamazlar. 
Kısaca ;

- 53 numaralı UDP portundan gelen o anlamsız bayt yığınını (paketi) al.
    
- İçindeki "Soru" kısmını (Örn: `youtube.com`) cımbızla çekip çıkar (Parsing).
    
- Kendi veritabanına veya metin belgene bak (IP'si neymiş?).
    
- Bulduğun IP adresini tekrar o sıkı bayt formatına dönüştürüp (Encoding) müşteriye geri fırlat.

- Eğer bir dns sunucusu yazmayı düşünecek olursanız Python ve socket kütüphanesini  veya dahada hızlı olsun isterseniz C ve c# gibi teknolojileri kullanabilirsiniz. 
- Fakat ClaudeFlare gibi firmalar kendi uygulamalarını geliştiren mühendisler için ücrtsiz dns sunmaktadır.