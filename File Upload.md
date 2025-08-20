# File Upload Sömürü Raporu - DVWA (Damn Vulnerable Web Application)

# Hedef
- IP: `http://10.0.2.15`
- Uygulama: DVWA
- Modül: File Upload
- Güvenlik Seviyeleri: Low, Medium, High

# Kullanılan Araçlar
- Kali Linux
- Burp Suite Community Edition
- Web Browser (Firefox / Chromium)
- Terminal (Linux Komut Satırı)

-------------------

# 1. Low Seviye Sömürü

## Amaç:
Uygulama herhangi bir kontrol yapmadığı için doğrudan `.php` uzantılı dosya yüklenerek RCE (Remote Command Execution) sağlanmıştır.

## Yapılandırma:
- Dosya adı: `shell.php`
- Kod: [PHP kodu burada]
- Yükleme dizini: `/dvwa/hackable/uploads/`

## Sonuç:
- Yükleme başarılı oldu.

-------------------

# 2. Medium Seviye Sömürü

## Amaç:
Sunucu sadece MIME tipini kontrol etmektedir. Burp Suite ile Content-Type `image/jpeg` olarak değiştirilerek `.php` dosyası yüklenmiştir.

## Yapılandırma:
- Dosya adı: `shell.php`
- Burp Suite üzerinde multipart isteği yakalandı, MIME tipi değiştirildi.

## Sonuç:
- Yükleme başarılı oldu.
-------------------

# 3. High Seviye Sömürü

## Amaç:
Sunucu `getimagesize()` ve uzantı kontrolü yapmaktadır. Bir PNG dosyasına PHP kodu eklenerek polyglot dosya oluşturulmuş ve yüklenmiştir.

## Yapılandırma:
- Komut ile PNG dosyasına kod eklendi (örnek terminal komutu kullanıldı)
- Dosya adı: `shell.php.png`

## Sonuç:
- Yükleme başarılı oldu:  
  `../../hackable/uploads/shell.php.png succesfully uploaded!`

-------------------

# Önerilen Güvenlik Önlemleri
- Dosya yüklemelerinde MIME + uzantı + içerik (magic byte) doğrulaması yapılmalı.
- Yüklenen dosyalar **web root dışında** tutulmalı.
- Çalıştırılabilir dosya yüklemeleri engellenmeli.
- Yüklenen dosyalar antivirüs yazılımları ile taranmalı.
- Dosya isimleri rastgele atanmalı.

-------------------

# Hazırlayan
**Ad Soyad:** Ahmet Yasin YILMAZ  
**Tarih:** 18.08.2025  
**Araçlar:** Burp Suite – DVWA – Kali Linux
