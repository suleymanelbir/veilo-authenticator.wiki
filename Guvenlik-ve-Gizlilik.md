# Güvenlik ve Gizlilik

## Veri

Veri toplanmaz; hiçbir şey telefondan çıkmaz. Hesap veya üyelik yoktur. Herkese açık sürümde `INTERNET` izni manifestten çıkarılmıştır; Android bulut yedeği ve cihazdan cihaza aktarım kapalıdır.

## İzinler

| İzin | Neden |
|---|---|
| `CAMERA` | QR kodu taramak |

Ağ erişimi yalnız ayrı Kurumsal sürümde vardır ve yalnız kurumun kendi Gateway sunucusuyla konuşmak içindir.

## Koruma katmanları

- Anahtarlar StrongBox/TEE içinde; her hesapta hangisi olduğu görünür
- Keystore'un zorladığı biyometri veya cihaz PIN'i
- Ekran görüntüsü ve kayıt engeli; ekrandan çıkınca kilit
- Pano 30 saniye sonra temizlenir
- Root, değiştirilmiş sistem veya hata ayıklayıcıda uyarı

## Koruma sağlamadığı durumlar

Kodu kendi elinizle yazdığınız oltalama siteleri, tamamen ele geçirilmiş işletim sistemi, doğrulayan sunucudaki anahtar kopyası ve zayıf yedek parolası.

## Açık bildirimi

Güvenlik açığı ayrıntısını herkese açık issue'ya yazmayın; teknik ayrıntısız "Güvenlik iletişim talebi" başlıklı issue açın.

Belgeler: `docs/SECURITY-ASSESSMENT.md`, gizlilik politikası (auth.veilo.tr/privacy.html).
