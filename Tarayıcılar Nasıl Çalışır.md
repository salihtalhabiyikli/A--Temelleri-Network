Tarayıcılar ağlara erişmemizi sağlayacan bağlam yazılımlarıdır 

### Tarayıcı tarihi 
| Yıl                               | Etkinlik                        | Tarayıcı                                                | Ana Özellik                                                                                           | Darbe                                                      |
| --------------------------------- | ------------------------------- | ------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | ---------------------------------------------------------- |
| 1990                              | İlk Web Tarayıcısı              | Dünya Çapında Ağ (Nexus)                                | Metin tabanlı arayüz                                                                                  | İnternetin temellerini attı.                               |
| 1991                              | Daha Geniş Erişilebilirlik      | Satır Modu Tarayıcısı                                   | Eski terminaller için metin tabanlı                                                                   | Özel bilgisayarların ötesinde erişime izin verildi.        |
| 1993                              | Grafik Devrimi                  | Mozaik                                                  | Görüntüler içeren ilk grafiksel tarayıcı                                                              | Web'i daha kullanıcı dostu ve çekici hale getirdi.         |
| 1994                              | Tarayıcı Savaşları Başlıyor     | Netscape Gezgini                                        | Yer imleri, geri/ileri düğmeleri içeren kullanıcı dostu arayüz.                                       | Gelecek nesil tarayıcılar için standart belirleyin.        |
| 1995                              | Rekabet Kızışıyor               | İnternet Explorer (Windows ile birlikte gelir)          | Stratejik paketleme yoluyla pazar payı kazandı.                                                       | Tarayıcı savaşlarında hızlı gelişmeyi tetikledi.           |
| 1990'ların sonu - 2000'lerin başı | Tarayıcı Savaşları Yoğunlaşıyor | Netscape Navigator ve Internet Explorer karşılaştırması | Hız, güvenlik, multimedya ve betikleme alanlarındaki gelişmeler                                       | Modern tarayıcıların temel işlevlerini şekillendirdi.      |
| 2004                              | Açık Kaynak Meydan Okuması      | Firefox                                                 | Açık kaynak kodlu geliştirmeye ve gizliliğe odaklanın.                                                | Internet Explorer'a güçlü bir alternatif sundu.            |
| 2008                              | Chrome Ortaya Çıkıyor           | Google Chrome                                           | Hız, sadelik ve Google hizmetleriyle entegrasyon                                                      | Hızla popülerlik kazandı ve pazar lideri oldu.             |
| Günümüz                           | Çeşitli Manzara                 | Chrome, Firefox, Safari, Edge, Opera                    | Sekmeli tarama, güvenli bağlantılar ve web uygulaması entegrasyonu gibi özelliklerde sürekli yenilik. | Kullanıcılara ihtiyaçlarına göre çeşitli seçenekler sunar. |

- Tarayıcılar aslında yarı yarıya bir kod editörüdür. 4 ana mimari katmanımız var hocam 

### 1. Network Katmanı 
Bu kısım dns çözümlemeleri yapar ve IP adresinin 443 portuna giderek adresle bir gizlilik sözleşmesi yapar. Ardından paketleri alıp getirir. 
Bu kısmı kendiniz yazabilmeniz için işletim sisteminizin ağ soketlerini doğrudan dinleyip yönetmeniz gerekmektedir. Gelen verileri şifrelemek ve çözmek içinse kriptografi kütüphaneleri kullanmalısınız. 


### 2. Görüntüleme Motoru 
Bu motorlar doğrudan html kodlarını haritalandırmak css ile renklendirmek için kullanılmaktadır. 
Bir görüntüleme motoru yazacak olursanız sisteme ne kadar yakın olursanız o kadar iyi bir iş çıkaracağınızı unutmayın. 


### 3. Javascript Motoru 
Üst kısımdaki motorumuz genel bir şablon oluşturmuştu ama bu siteye etkileşim vermek için Javascripte ihtiyaç vardır. Bunun için hazır motorlar kullanabilir yada ufak bir JS Compiler yazabilirsiniz.  Bu kısımda C veya CPP sektör standartıdır. 



### 4. Kullanıcı Arayüzü 
Bu kısım sekmelerin uzantıların görüntülendiği kısımdır. Çapraz platform desteği olan teknolojiler kullanılmalıdır. 


Unutmayın youtube gibi siteleri açacak bir tarayıcıyı sıfırdan yazmak için binlerce mühendis uzun yıllar ve bir kaç milyar dolar gerekmektedir. Ama neden sadece metin çekebilen blog okutabilen bir tarayıcı yazamayasınız ki....