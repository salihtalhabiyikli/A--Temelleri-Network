Bu katman, kullanıcıya **doğrudan dokunan** katmandır. Diğer tüm katmanlar (Taşıma, Ağ, vb.) arka planda verinin _nasıl_ taşınacağıyla ilgilenirken, Uygulama Katmanı verinin _ne_ olduğuyla ve _neden_ taşındığıyla ilgilenir.

**Temel Amacı:** Kullanıcının (veya kullanıcının kullandığı yazılımların) ağ hizmetlerine erişebilmesi için gerekli **protokolleri** ve **servisleri** sağlamaktır.

### 1. DNS (Domain Name System - Alan Adı Sistemi)

- **Servisi:** İnsanların anlayabileceği web sitesi isimlerini (örn: `google.com`), bilgisayarların anlayabileceği IP adreslerine (örn: `142.250.181.78`) çeviren servistir.
    
- **Analoji:** Ağın "telefon rehberidir".
    
- **Port:** Genellikle **53** (hem TCP hem UDP kullanır).
### 2. HTTP / HTTPS (Hypertext Transfer Protocol / Secure)

- **Servisi:** Web sayfalarının (HTML, resimler, CSS) sunuculardan alınıp web tarayıcınıza (Chrome, Firefox) getirilmesini sağlayan protokoldür.
    
- **HTTPS:** Bunun "Secure" (Güvenli) halidir; veriyi şifreleyerek taşır.
    
- **Port:** HTTP için **80**, HTTPS için **443**.

- ### 3. SMTP (Simple Mail Transfer Protocol)

- **Servisi:** E-posta **göndermek** için kullanılan ana protokoldür. (Outlook veya Gmail'den "Gönder" tuşuna bastığınızda çalışır).
    
- **Port:** Genellikle **25** (veya daha güvenli olan **587**, **465**).

### 4. POP3 / IMAP (Post Office Protocol / Internet Message Access Protocol)

- **Servisi:** E-posta **almak** (sunucudan çekmek) için kullanılan protokollerdir.
    
- **Farkları:**
    
    - **POP3:** E-postaları sunucudan indirir ve genellikle siler (eski sistem).
        
    - **IMAP:** E-postaları sunucuda tutar ve senkronize eder (modern sistem, telefonunuzdaki ve bilgisayarınızdaki e-postaların aynı olmasını sağlar).
        
- **Port:** POP3 için **110**, IMAP için **143**.
### 5. FTP (File Transfer Protocol)

- **Servisi:** İki bilgisayar arasında (genellikle bir sunucuya) dosya yüklemek veya sunucudan dosya indirmek için kullanılan protokoldür.
    
- **Port:** **20** (veri aktarımı) ve **21** (komut).
### 6. DHCP (Dynamic Host Configuration Protocol)

- **Servisi:** Bir ağa (örn: evdeki Wi-Fi) bağlandığınızda cihazınıza otomatik olarak bir **IP adresi** atayan servistir. Sizin manuel olarak IP girmenize gerek kalmaz.
    
- **Analoji:** Ağa giren her cihaza geçici bir "ziyaretçi kartı" (IP) verir.
    
- **Port:** **67** (Sunucu), **68** (İstemci).[[AĞ TEMELLERİ]]