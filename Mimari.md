# Mimari

Genel bakış (kaynak kod şu an yeniden düzenlendiği için ayrıntı verilmez).

## Teknoloji

| Alan | Teknoloji |
|---|---|
| Dil / arayüz | Kotlin, Jetpack Compose, Material 3 |
| Anahtar deposu | Android Keystore (StrongBox, TEE) |
| OTP çekirdeği | Saf Kotlin/JVM modülü; RFC 4226 / 6238 test vektörleriyle sınanır |
| Yedek | Argon2id + AES-256-GCM |
| Aktarım | QR zinciri üzerinden P-256 ECDH + HKDF-SHA-256 + AES-256-GCM |
| Android | En düşük 11 (API 30), hedef API 36 |

## Yapı

- `core` modülü: OTP algoritmaları, Base32, otpauth ayrıştırma, yedek kabı
- `app` modülü: Android uygulaması (güvenlik, veri, arayüz; kurumsal sürümde Gateway ve politika)
- İki ürün çeşidi: herkese açık (ağ erişimsiz) ve Kurumsal

```mermaid
flowchart TB
  QR[QR / anahtar girişi] --> CH{Saklama biçimi}
  CH -->|Cihaza bağlı| HW[Keystore: dışa aktarılamaz anahtar]
  CH -->|Yedeklenebilir| ENC[AES-256-GCM ile şifreli]
  HW --> OTP[Kod hesabı]
  ENC --> OTP
```

## Yol haritası

v0.1-v0.2 yayımlandı; v0.3-v0.5 test aşamasında; v0.6 (passkey/FIDO2, iOS, masaüstü görüntüleyici) planlı.
