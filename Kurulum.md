# Kurulum

## Kullanıcılar

Uygulama Google Play'de kapalı testtedir. Test erişimi için site üzerinden başvurulur (https://auth.veilo.tr).

Gereksinim: Android 11 (API 30) veya üzeri. Bu sınır, Keystore anahtarının "güçlü biyometri veya cihaz kilidi" isteyebildiği ilk sürüm olduğu için seçilmiştir. Cihazda ekran kilidi tanımlı olmalıdır.

## Kurumlar (yönetilen cihazlar)

1. Uygulamayı Managed Google Play'de onaylayın.
2. Yönetilen yapılandırmayı (MDM) ayarlayın: cihaza bağlı anahtarı zorunlu kılma, dışa/içe aktarma ve taşımayı kapatma, root'lu cihazı engelleme.
3. Kurumsal sürüm ayrıca Veilo Gateway ile eşleştirilir.

Ayrıntı: depodaki `docs/ADMIN-GUIDE.tr.md`.

## Derleme

> Not: uygulamanın kaynak kodu yeniden düzenleniyor ve herkese açık depoda yeniden yayımlanacak. Bu nedenle şu an depodan derleme adımları izlenemez. Tekrarlanabilir derleme yöntemi `docs/REPRODUCIBLE-BUILDS.md` içinde kayıt olarak duruyor.

Genel olarak: Gradle ve Kotlin sürümleri sabitlenmiş, JDK 17 gerekir.
