# Sonsuz Mahjong: Android APK kılavuzu

Bu klasör oyunu Android uygulamasına (Capacitor ile) çeviren projedir. APK'yı bilgisayarına Android Studio kurmadan, GitHub'ın ücretsiz bulut derlemesiyle üretebilirsin.

> Not: Bu paket hazırlanırken APK burada derlenemedi (ortamda Android SDK ve internet yok). Aşağıdaki akış denenmemiştir. Bir adım hata verirse hata mesajını Claude'a yapıştır, birlikte düzeltelim.

## Yol 1: Bulutta derle (Android Studio gerekmez)

1. github.com'da ücretsiz bir hesap aç ve **New repository** ile yeni bir depo oluştur (Private seçebilirsin).
2. Depo sayfasında **uploading an existing file** bağlantısına tıkla. Zip'i bilgisayarında aç ve içindeki **tüm dosya ve klasörleri** (`www`, `assets`, `.github`, `package.json`, `capacitor.config.json`, `.gitignore`) sürükleyip bırak, **Commit changes** de.
   - `.github` klasörü bazı sistemlerde gizli görünür. Sürükleyemezsen: **Add file > Create new file** de, dosya adı kutusuna `.github/workflows/apk.yml` yaz ve bu kılavuzun en altındaki YAML metnini yapıştır.
3. Yükleme bitince **Actions** sekmesinde **APK derle** çalışmaya başlar (yaklaşık 5-10 dakika). Başlamazsa soldan **APK derle**'yi seç, **Run workflow**'a bas.
4. Çalışma yeşil tik alınca sayfanın altındaki **Artifacts** bölümünden **sonsuz-mahjong-apk**'yı indir. Zip'in içinde `app-debug.apk` var.

## Yol 2: Kendi bilgisayarında derle

Gerekenler: Node.js 20+, Android Studio (içinde Java 17 ve Android SDK ile gelir).

```
npm install
npx cap add android
npx capacitor-assets generate --android
npx cap sync android
npx cap open android
```

Android Studio açılınca **Build > Build Bundle(s) / APK(s) > Build APK(s)** de. APK `android/app/build/outputs/apk/debug/app-debug.apk` yolunda oluşur.

## APK'yı telefona yükleme

1. `app-debug.apk` dosyasını telefona aktar (USB, Google Drive, Telegram vb.).
2. Dosyaya dokun. Android "Bilinmeyen uygulamaları yükle" izni isterse bu uygulamaya (Dosyalar, Chrome, Drive vb.) izin ver.
3. Play Protect uyarısı çıkarsa **Yine de yükle**'yi seç. Uygulama debug anahtarıyla imzalıdır, Play Store'dan gelmediği için bu uyarı normaldir.

## Bilmen gerekenler

- Bölüm ilerlemen ve puanın telefonda saklanır. Uygulama silinirse sıfırlanır.
- Ortak sıralama yalnızca Claude içindeki sürümde çalışır. Uygulamada Sıralama düğmesi senin toplam puanını ve en ileri bölümünü gösterir.
- Yazı tipleri internetten yüklenir. Çevrimdışıyken sistem yazı tipi kullanılır, oyun yine çalışır.
- Oyunu değiştirmek istersen `www/index.html` dosyasını düzenleyip derlemeyi yeniden çalıştır.
- Play Store'da yayınlamak için ayrı bir imza anahtarı ve `.aab` paketi gerekir. Bu paket onu kapsamaz.

## Yedek: `.github/workflows/apk.yml` içeriği

```yaml
name: APK derle
on:
  workflow_dispatch:
  push:
    branches: [main, master]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 17
      - name: Bağımlılıkları kur
        run: npm install
      - name: Android projesini oluştur
        run: npx cap add android
      - name: Simgeleri üret
        continue-on-error: true
        run: npx capacitor-assets generate --android
      - name: Web dosyalarını Android projesine aktar
        run: npx cap sync android
      - name: Debug APK derle
        working-directory: android
        run: ./gradlew assembleDebug
      - name: APK dosyasını yükle
        uses: actions/upload-artifact@v4
        with:
          name: sonsuz-mahjong-apk
          path: android/app/build/outputs/apk/debug/app-debug.apk
```
