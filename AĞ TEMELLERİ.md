## AĞ MEDYA TÜRLERİ 
**METAL WİRES** : Kablolardaki elektiriksel darbeler
**Glass or Plastic fibers**: Veriler ışık darbelerine kodlanır 
**Wireless Transmission** : Veriler elektromanyetik dalgaların belirli frekanslarının modülasyonu yoluyla kodlanır.

### BAĞLANTIYI DOĞRULAMAK 
**PİNG KOMUTUNU KULLANMAK**
- Test mesajlarının kaynaktan hedefe gidiş dönüş yapması için geçen süreyi ve iletimin başarılı olup olmadığını ölçer
- Ping komutunun biçimi ping.x.x.x.xtir burada x.x.x.x, hedef ana bilgisayarın IP adresi veya etki alanı adıdır.


**TRACEROUTE KOMUTU**: 
- **`traceroute` (Windows’ta `tracert`)** komutu, **bir bilgisayardan diğerine giden veri paketlerinin geçtiği yolu** (yani ağ üzerindeki yönlendiricileri / “hop”ları) adım adım gösterir.
- ### ⚙️ **Nasıl çalışır?**

`traceroute`, küçük **ICMP (veya UDP/TCP)** paketleri gönderir.  
Her paket gönderildiğinde, “Time To Live (TTL)” yani **yaşam süresi** sayacı 1, 2, 3... şeklinde artırılır.  
Her yönlendirici bu TTL sayacını bir azaltır ve sıfıra geldiğinde geri yanıt verir.  
Bu yanıtlar sayesinde paketlerin geçtiği **tüm ara yönlendiriciler (router’lar)** ve **gecikme süreleri** listelenir.
```
tracert google.com

C:\>tracert google.com
 ms 
  1   <1 ms   <1 ms   <1     192.168.1.1        ← modem
  2   10 ms    9 ms   11 ms  81.212.0.1         ← ISS yönlendiricisi
  3   15 ms   13 ms   14 ms  72.14.213.14       ← Google ağına giriş
  4   17 ms   16 ms   18 ms  google.com [142.250.190.14]
  
  Tracing route to google.com [142.250.185.78]
over a maximum of 30 hops:

  1    <1 ms    <1 ms    <1 ms  192.168.1.1 //satırların her biri bir hoptur bu sunucuya göre değişir
  2    10 ms     9 ms    11 ms  81.212.0.1
  3    14 ms    13 ms    15 ms  212.156.107.65
  4    17 ms    16 ms    18 ms  72.14.223.118
  5    19 ms    18 ms    20 ms  142.250.185.78
Trace complete.


```
### 🧩 **Satır Satır Açıklama:**


| Sütun                             | Açıklama                                                                                                                                   |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| **1. Sütun (Hop numarası)**       | Paketin geçtiği sıralı yönlendiriciler (router’lar). Her satır bir “atlama noktasıdır”.                                                    |
| **2-4. Sütun (Gecikme süreleri)** | Paketlerin 3 defa gönderilmesiyle ölçülen **milisaniye (ms)** cinsinden gecikme süreleri. Ortalama ne kadar ping süresi olduğunu gösterir. |
| **Son sütun (Adres veya IP)**     | Paketin geçtiği cihazın IP adresi veya alan adı (DNS çözümü yapılabiliyorsa adını gösterir).                                               |
### **Satırların anlamı:**

1️⃣ **192.168.1.1** → Modeminiz veya yerel ağ geçidiniz.  
2️⃣ **81.212.0.1** → İnternet servis sağlayıcınızın (örneğin Türk Telekom, TurkNet) ilk yönlendiricisi.  
3️⃣ **212.156.107.65** → Servis sağlayıcının omurga hattındaki başka bir yönlendirici.  
4️⃣ **72.14.223.118** → Artık Google ağına yakın bir router.  
5️⃣ **142.250.185.78** → Google’ın ana sunucusuna ulaşıldı.  
➡️ “Trace complete” → Paket hedefe başarıyla ulaştı.


- Hop geçişleri windows ve linuxta sınırlandırılabilir 8 bit lerde bit katsayısına 64 bitlerde her 8 bitlik gruba bakılarak en fazla 255 router geçişi bulunur. 
- Hope geçişi ve sayısı arttıkça çıktı süresi uzar 


---

### ⚠️ **Bazı Özel Durumlar:**

- `* * * Request timed out.` → O yönlendirici ICMP yanıtlarını engelliyor ama bu bir hata değil.
    
- `Destination unreachable` → Paket hedefe ulaşamadı (ağda kopukluk var).
    
- `Over a maximum of 30 hops:` → Varsayılan olarak maksimum 30 yönlendirici test edilir, istersen bunu değiştirebilirsin:
    
    `tracert -h 50 google.com`
    

---

### 💡 **Kullanışlı Parametreler:**

| Komut                        | Açıklama                                                              |
| ---------------------------- | --------------------------------------------------------------------- |
| `tracert -d google.com`      | DNS çözümlemesi yapmaz, sadece IP adresleri gösterir (daha hızlıdır). |
| `tracert -h 20 google.com`   | Maksimum 20 “hop” dene.                                               |
| `tracert -w 1000 google.com` | Her yanıt için 1000 ms (1 saniye) bekle.                              |

---
### OKUL AĞINA GEÇİŞ TESTİ
```
Tracing route to google.com [142.251.38.238]
over a maximum of 30 hops:

  1     5 ms     3 ms    19 ms  10.200.160.1
  2     5 ms     4 ms     3 ms  10.200.0.4
  3     7 ms     6 ms     4 ms  95.183.224.3
  4    15 ms    15 ms    16 ms  193.140.10.245
  5    14 ms    13 ms    13 ms  69.96.154.212.static.turk.net [212.154.96.69]
  6     *        *        *     Request timed out.
  7   137 ms     *        *     198.119.192.193.static.turk.net [193.192.119.198]
  8    30 ms    33 ms    33 ms  72.14.210.191
  9    87 ms    33 ms    37 ms  72.14.210.190
 10    30 ms    32 ms    31 ms  142.251.244.109
 11    32 ms    31 ms    28 ms  172.253.73.21
 12    33 ms    32 ms    34 ms  lcsofb-ab-in-f14.1e100.net [142.251.38.238]

Trace complete.

```

### 🧩 **Satır Satır Açıklama**

| #         | Gecikme (ms)               | IP / Alan Adı                                       | Açıklama                                                                                                                       |
| --------- | -------------------------- | --------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| **1**     | 3–19 ms                    | **10.200.160.1**                                    | Modemine en yakın ağ geçidi (genellikle ISS’nin yerel ağındaki ilk router).                                                    |
| **2**     | 3–5 ms                     | **10.200.0.4**                                      | Servis sağlayıcının (örneğin TürkNet) yerel yönlendiricisi.                                                                    |
| **3**     | 4–7 ms                     | **95.183.224.3**                                    | TürkNet’in omurga (core) hattındaki ilk halka.                                                                                 |
| **4**     | 15–16 ms                   | **193.140.10.245**                                  | Türkiye içi bir akademik veya ulusal ağ (bu IP TÜBİTAK/ULAKNET veya peering hattı olabilir).                                   |
| **5**     | 13–14 ms                   | **212.154.96.69** → `69.96.154.212.static.turk.net` | TürkNet’in Google’a çıkış yaptığı ana omurga hattı.                                                                            |
| **6**     | `* * * Request timed out.` | –                                                   | Bu yönlendirici **ICMP yanıtlarını engelliyor**, ama bağlantı akmaya devam ediyor. Bu bir hata değil.                          |
| **7**     | 137 ms                     | **193.192.119.198**                                 | TürkNet’in **uluslararası çıkış (gateway)** noktası. 137 ms’lik gecikme muhtemelen bu noktada yurtdışına geçtiğini gösteriyor. |
| **8**     | 30–33 ms                   | **72.14.210.191**                                   | Google’ın Avrupa’daki giriş router’larından biri (muhtemelen Frankfurt veya Amsterdam veri merkezi).                           |
| **9**     | 33–37 ms                   | **72.14.210.190**                                   | Google’ın iç ağına geçti (datacenter içi yönlendirme).                                                                         |
| **10–11** | 28–32 ms                   | **142.251.244.109 → 172.253.73.21**                 | Google’ın ağ içinde nihai yönlendirme katmanları.                                                                              |
| **12**    | 32–34 ms                   | **142.251.38.238** → `lcsofb-ab-in-f14.1e100.net`   | ✅ Google’ın hedef sunucusu. Bağlantı tamamlandı!                                                                               |

---

### ⚙️ **Ne Öğrendik?**

- **İlk 3-5 satır:** TürkNet ağı içinde.
    
- **6. satır:** Yanıt engellenmiş ama sorun yok.
    
- **7. satır:** Uluslararası çıkış noktası → yurtdışına geçtiğin an.
    
- **8. satırdan sonrası:** Google’ın Avrupa veri merkezine ulaşmışsın.
    
- **Toplam gecikme:** Ortalama **30–35 ms**, bu da oldukça iyi bir bağlantı demek.
- **.**

---

### 🗺️ **Genel Rota Özeti:**

|Aşama|Ülke/Bölge|Açıklama|
|---|---|---|
|1–2|🇹🇷 Türkiye|Yerel ağ (modem → ISS girişi)|
|3–5|🇹🇷 Türkiye|TürkNet omurga ve ulusal ağ geçişi|
|6|🇹🇷 Türkiye|Yurt dışı çıkış öncesi router|
|7|🇩🇪 Almanya (veya 🇳🇱 Hollanda)|Uluslararası çıkış noktası|
|8–12|🇩🇪 / 🇳🇱 / 🇮🇪|Google Avrupa veri merkezi (Frankfurt / Amsterdam / Dublin)|
## 🌍 **1️⃣ `https://gsuite.tools/traceroute`**

🔹 Web tabanlı, kurulum gerekmez.  
🔹 Siteye gidip hedef alan adını (örneğin `google.com`) yaz → rota harita üzerinde çizilir.  
🔹 Her “hop” için IP konumunu, ülkeyi, gecikme süresini ve ISP’yi gösterir.  
📌 _Kendi `tracert` çıktını da yapıştırıp IP’leri inceleyebilirsin._