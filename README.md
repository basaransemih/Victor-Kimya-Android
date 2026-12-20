# Victor Kimya · Android

[![Android APK](https://github.com/basaransemih/Victor-Kimya-Android/actions/workflows/release-apk.yml/badge.svg)](https://github.com/basaransemih/Victor-Kimya-Android/actions/workflows/release-apk.yml)

**[Son APK sürümünü indir](https://github.com/basaransemih/Victor-Kimya-Android/releases/latest)** · [Web uygulaması](https://victorkimya.web.app) · [Web deposu](https://github.com/basaransemih/Victor-Kimya) · [APK derlemeleri](https://github.com/basaransemih/Victor-Kimya-Android/actions/workflows/release-apk.yml) · [İş akışı](.github/workflows/release-apk.yml)

Android uygulaması, web arayüzünü Capacitor ile paketler. Google ile giriş ve kamera için yerel Android eklentilerini kullanır.

| Ayar | Değer |
|---|---|
| Uygulama kimliği | `com.victorkimya.app` |
| Android SDK | Minimum 22, derleme ve hedef 34 |
| Derleme ortamı | JDK 17, Gradle Wrapper, Node.js 22 |
| Çıktı | Test amaçlı debug APK |

## 1.3 sürümünde

- **Havuz → Durumu değiştir** ile öğretmen ve yönetici soruyu üstlenebilir veya yazılı çözüm yayımlayabilir. Fotoğraf ve çizim için **Üstlen ve çöz** seçeneğini kullanın.
- Öğretmen kendi sorusunu havuza bırakabilir veya kendi tamamladığı çözümü yeniden açabilir. Yönetici diğer öğretmenlerin sorularını da havuza döndürebilir. Yeni çözüm yayımlanana kadar önceki yanıt görünür. Yeni yanıt öncekinin yerine geçer.
- Havuzda liste ve kart görünümü, eski veya yeni soru sırası ve daha fazla kayıt yükleme seçenekleri bulunur. Arama yüklü kayıtlarda öğrenci adını, konuyu ve soru metnini tarar.
- Sorularım ekranındaki filtreler son 30 sorunun durum sayılarını gösterir. Not okuyucudaki yazı boyutu ve havuzdaki görünüm seçimi cihazda saklanır.

## 1.2 sürümünde

- Notlar bölümünde PDF ve kimya tabloları için ayrı filtreler bulunur. Çok sayfalı PDF’leri sayfa düğmeleriyle gezebilir, dokunarak büyütebilirsiniz.
- Sohbette bir mesaja yanıt verebilir, yüklü mesajlarda arama yapabilir ve eski mesajları yükleyebilirsiniz.
- Yönetim panelinden tablo hazırlayabilir, kanal oluşturabilir ve içerikleri yönetebilirsiniz.

## Telefonda yükle

[Releases](https://github.com/basaransemih/Victor-Kimya-Android/releases/latest) sayfasında **Assets** altındaki `.apk` dosyasına dokun. Kaynak kod arşivleri Android'e kurulamaz. Daha önce başka bir imzayla kurulmuş bir test sürümü varsa üzerine güncelleme başarısız olabilir.

| Not kütüphanesi | Tam ekran okuyucu |
|---|---|
| <img src="https://raw.githubusercontent.com/basaransemih/Victor-Kimya/v1.3.0/docs/screens/sonra-liste.png" width="260" alt="Notlar"> | <img src="https://raw.githubusercontent.com/basaransemih/Victor-Kimya/v1.3.0/docs/screens/sonra-not.png" width="260" alt="Okuyucu"> |

## GitHub üzerinden APK oluştur

1. Depoda **Actions → Android APK → Run workflow** bölümüne gir.
2. Yapılandırılmış dalı seç ve çalıştır. Başarılı çalışmanın **Artifacts** bölümündeki **victor-kimya-android-debug** arşivini indir.
3. Arşivi aç. APK adındaki sekiz karakter, kaynak commit'in başıdır. PowerShell'de `Get-FileHash *.apk -Algorithm SHA256` sonucunu arşivdeki `SHA256SUMS` ile karşılaştır.

| Tetikleyici | Sonuç |
|---|---|
| Elle çalıştırma veya main dalına gönderim | 14 gün saklanan APK ve SHA-256 özeti |
| v ile başlayan yeni etiket gönderimi | Aynı dosyalar ayrıca GitHub Release olarak yayımlanır |

## İlk kurulum

Depo yöneticisi **Settings → Secrets and variables → Actions** bölümüne aşağıdaki değerleri ekler. Dosya içeriklerini ayrıca tırnak içine alma.

| Actions secret | İçerik |
|---|---|
| `GOOGLE_SERVICES_JSON` | Aynı Firebase projesindeki Android uygulamasına ait google-services.json dosyasının ham JSON içeriği. |
| `ANDROID_DEBUG_KEYSTORE_BASE64` | Yalnızca test için ayrılmış standart Android debug.keystore dosyasının Base64 biçimi. |

Google girişi için kullanılan debug sertifikasının SHA-1 parmak izini Firebase Android ayarlarına kaydet. Ardından güncel Google yapılandırmasını kullan. İş akışı aynı test anahtarını her derlemede kullanır. Üretim imzalama anahtarını bu iş akışına ekleme.

## Yerelde derle

[web-release.json](web-release.json) web sürümünü ve beklenen SHA-256 değerini belirler. Yeni bir sürüm için web deposunda yayımlanan paketin etiketini ve özetini bu dosyaya işle. Android sürüm kodunu ve adını [build.gradle](android/app/build.gradle) içinde güncelle. `npm run sync` paketi indirir, doğrular ve Capacitor ile eşitler.

Firebase yapılandırmasını `android/app/google-services.json` konumuna ekle. Android SDK yolu için Android Studio'nun oluşturduğu `android/local.properties` dosyasını veya `ANDROID_HOME` değişkenini kullan.

```powershell
npm ci
npm run sync
Set-Location android
.\gradlew.bat :app:testDebugUnitTest :app:assembleDebug
.\gradlew.bat :app:signingReport
```

macOS ve Linux üzerinde Gradle komutlarında `bash gradlew` kullan. APK, proje köküne göre `android/app/build/outputs/apk/debug/app-debug.apk` konumuna yazılır.

## Cihaz kontrol listesi

- Google ile giriş yap, kameradan bir soru ekle ve görseli büyüt.
- Ders notunda iki parmakla yakınlaştır. Büyütülmüş halde sürüklediğinde aynı notta kaldığını kontrol et.
- Sığdır düğmesine dokun, ardından sola kaydır. Sonraki not açılmalı.
- Android geri tuşuyla önce görseli, sonra okuyucuyu kapat. Sistem çubuklarının düğmeleri örtmediğini kontrol et.
- Telefonu yatay çevir, kalemle bir çizgi çiz ve geri al.

Play Store dağıtımı için ayrı sürüm imzası ve sürüm kodu yönetimi gerekir. Bu iş akışı mağazaya gönderim yapmaz.
