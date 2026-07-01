- Bu kısımda httpsnin çalışma prensiplerinden bahsedeceğiz. 

- Şimdi biliyoruz ki kullanıcının attığı istekler sunucuya şifreli bir şekilde düşüyor burda biraz bu şifreleme mantığını konuşalım. 

- Bu işlem ne API üzerinde ne de sunucu girişinde yapılmaktadır. Bu işleme teknolojide TLS HandShake ismi verilmektedir. 
#### İŞLEMLER 

1. Tarayıcınız sunucu girişine gider ve "Ben sana bir istek yollayacağım ama aramızda gizli kalacak" der. 
2. Ardından sunucudan sizin tarayıcınıza güvenlik sertifikası ve public key gönderilir. 
3. Ardından bu şifreleme tamamen kullanıcının cihazında veya tarayıcısında yapılır. 
4. Tarayıcı gidecek http isteğini alır ve kutular yine aynı yollarla bu istek sunucuya gönderilir. 
5. Artık bu şifreyi kullanıcı dahi çözemez duruma gelmiştir 
6. Sunucu girişlerini yöneten Nginx teknolojisi elindeki anahtarla bu kutuyu açar ve içindeki isteği düz metin olarak API'ya iletir. 

Burda şu kısım önemlidir. Her sunucuda Nginx olmayabilir daha farklı araçalrda vardır. 


### Peki Bu Protokoller Nasıl Çalışır?
- Üstte kutulama vesaire dedik ama işin arkasında güzel bir matematik yatmaktadır.Arka planda RSA algoritmaları ve Eliptik Eğri algoritmaları çalışmaktadır.

- RSA algoritmaları aralarında asal sayılara dayalı Eliptik algoritmalar ise tamamen cebirsel grafiklere dayalıdır. 


### RSA ALGORİTMASI
Normal  şifrelemede tek bir anahtar hem şifreler hem çözer  bu anahtarı iki tarafın da gizlice paylaşması gerekir, ki bu güvenlik açığı yaratır. RSA'da ise iki anahtar var: biri herkese açık (public key), biri gizli (private key). Public key ile şifrelenen bir veri, sadece eşleşen private key ile çözülebilir. Bu sayede anahtar paylaşımı sorunu çözülür  herkes senin public key'ini bilebilir ama sadece sen private key'i bildiğin için sana gönderilen şifreli veriyi çözebilirsin.
RSA'nın güvenliği, çok büyük iki asal sayının çarpımını (binlerce basamaklı) geri asal çarpanlarına ayırmanın günümüz bilgisayarlarıyla pratik olarak imkansız denecek kadar uzun sürmesine dayanır.

Anahtar üretim süreci kabaca şöyle işler: iki büyük asal sayı seçilir (p ve q), bunlar çarpılarak bir n sayısı elde edilir (n = p × q). Bu n sayısı, hem public hem private anahtarın bir parçası olur. Ardından matematiksel olarak birbiriyle ilişkili iki üs değeri (e ve d) hesaplanır — e public key'in, d ise private key'in parçası olur. Public key (n, e) çiftinden oluşur, private key ise (n, d) çiftinden.

Şifreleme tarafında, gönderilecek mesaj sayısal bir değere çevrilir ve public key kullanılarak belirli bir matematiksel işlemden (üs alma ve mod alma) geçirilir, sonuç şifreli metin olur. Şifre çözme tarafında ise bu şifreli metin, private key kullanılarak benzer bir matematiksel işlemden geçirilir ve orijinal mesaj geri elde edilir. Bu işlemlerin birbirini "geri alabilmesi", e ve d sayılarının matematiksel olarak özel bir ilişkiyle (mod aritmetiği üzerinden) bağlı olmasından kaynaklanır.

**Neden kırılması zor**

Saldırgan public key'i (n ve e) görebilir, ama private key'i (d) hesaplayabilmesi için n sayısını p ve q'ya geri ayırmasıgerekir. n yeterince büyük olduğunda bu işlem günümüz bilgisayarlarıyla pratik olarak yıllar, hatta evrenin yaşından uzun sürebilecek kadar zaman alır.


ELİPTİK EĞRİ ALGORİTMASI 
- ECC, sonlu alanlar üzerindeki eliptik eğrilerin cebirsel yapısına dayanan bir açık anahtarlı şifreleme sistemidir.

- RSA'ya eşdeğer güvenliği çok daha kısa anahtar uzunluklarıyla sağlar, bu da daha hızlı hesaplamalar ve daha düşük kaynak kullanımıyla sonuçlanır.

- ECC, güvenli iletişim, dijital imzalar ve kripto para birimleri de dahil olmak üzere çeşitli uygulamalarda yaygın olarak kullanılmaktadır.

### Eliptik Eğri Nedir?
Eliptik eğri, aşağıdaki denklemle tanımlanan matematiksel bir eğridir:

y² = x³ + ax + b

Burada a ve b sabitlerdir. Kriptografide, sonlu alanlar üzerinde eliptik eğriler kullanırız, bu da x ve y koordinatlarının belirli bir tam sayı aralığıyla sınırlı olduğu anlamına gelir.

Matematiksel olarak belirli bir denklemle tanımlanan bir eğri türü: y² = x³ + ax + b. Bu eğri, koordinat düzleminde simetrik, kıvrımlı bir şekil oluşturur. Kriptografide kullanılan versiyonu, gerçek sayılar üzerinde değil, "sonlu bir alan"  üzerinde  yani belirli bir asal sayıya göre mod alınarak elde edilen, sınırlı sayıda nokta içeren bir versiyonda çalışır.

**Temel işlem: nokta toplama**

Eliptik eğri üzerindeki iki noktayı "toplama" diye tanımlanan özel bir matematiksel işlem var (geometrik olarak: iki noktadan geçen bir doğru çizilir, bu doğrunun eğriyi kestiği üçüncü nokta bulunur, sonra bu nokta x eksenine göre yansıtılır). Bu işlem tuhaf gelebilir ama önemli olan şu: bu toplama işlemi tutarlı matematiksel kurallara uyuyor ve "bir noktayı kendisiyle tekrar tekrar toplama" (buna nokta çarpımı denir) diye bir kavram oluşturuyor.

**Güvenliğin kaynağı**

RSA'nın güvenliği "büyük sayıyı asal çarpanlarına ayırmanın zorluğuna" dayanıyordu. ECC'de ise farklı bir zor problem var: eliptik eğri üzerinde bir başlangıç noktası (G) alıp, bunu k kere kendisiyle topladığında (yani k×G işlemini yaparak) bir sonuç noktası (P) elde etmek kolay — ama elindeki sadece G ve P noktalarıyla, k sayısının ne olduğunu bulmak inanılmaz zor. Buna "eliptik eğri ayrık logaritma problemi" deniyor.

Bu kısımda bu kadar detay yeterlidir. Daha fazlası için Kriptografi makalelerini inceleyebilirsiniz.

[[AĞ TEMELLERİ]]