# Veilo Authenticator

> Veilo Authenticator, anahtarları telefonun güvenli donanımında duran, internetsiz çalışan, hesapsız Android iki adımlı doğrulama uygulamasıdır.

Slogan: "Kod ekranda. Anahtar asla."

## Özellikler

- TOTP (RFC 6238) ve HOTP (RFC 4226); SHA-1/256/512, 6-8 hane
- QR ile veya elle anahtar girişi; arama, gruplar, favoriler
- Anahtarlar StrongBox veya TEE içinde; "bu cihaza bağlı" hesaplarda anahtar telefondan çıkarılamaz
- Her anahtar için biyometri veya cihaz kilidi
- Bulutsuz taşıma: iki telefon arasında şifreli QR zinciri
- Şifreli yedek dosyası ve yazdırılabilir PDF yedek
- Google Authenticator, Microsoft Authenticator ve Aegis'ten içe aktarma
- Türkçe, İngilizce, Arapça
- Kurumsal sürüm: MDM yönetilen yapılandırma, Veilo Gateway kaydı, sayı eşleştirmeli onay

## Durum

Google Play'de kapalı test. Güncel sürüm 0.5.14 (README rozetine göre). Lisans: Apache 2.0.

## Bağlantılar

- Site: https://auth.veilo.tr
- Gizlilik politikası: https://auth.veilo.tr/privacy.html
- Veilo ekosistemi: https://veilo.tr

## İçindekiler

- [[Kurulum]] — Kurulum ve yönetilen cihazlar
- [[Kullanim]] — Kullanıcı akışları
- [[Mimari]] — Teknoloji ve yapı
- [[Guvenlik-ve-Gizlilik]] — Anahtar koruma ve izinler
- [[SSS]] — Sık sorulanlar
