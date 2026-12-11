# Mobil uygulama kurulumu

Bu klasörde sadece `lib/` var; Android/iOS proje dosyalarını Flutter kendisi üretir.

## 1. Flutter projesini oluştur

```bash
cd mobile
flutter create --org com.kombin --project-name kombin --platforms android,ios .
```
(Mevcut `lib/` dosyaları korunur; `lib/main.dart` üzerine yazılırsa git ile geri al:
`git checkout -- lib/main.dart`)

## 2. Paketleri ekle (güncel sürümler otomatik seçilir)

```bash
flutter pub add firebase_core firebase_auth cloud_firestore firebase_storage \
  image_picker http url_launcher cached_network_image
```

## 3. Firebase'i bağla

1. https://console.firebase.google.com adresinde proje oluştur.
2. *Authentication → Sign-in method* → **E-posta/Şifre** aç.
3. *Firestore Database* ve *Storage* oluştur (bölge: `europe-west`).
4. Bilgisayarda:
   ```bash
   npm install -g firebase-tools
   dart pub global activate flutterfire_cli
   firebase login
   flutterfire configure      # lib/firebase_options.dart dosyasını üretir
   ```
5. Kuralları yükle (repo kökünde `firebase/` klasöründen):
   ```bash
   cd ../firebase
   firebase use --add          # projeni seç
   firebase deploy --only firestore:rules,firestore:indexes,storage
   ```

## 4. İzinler

**Android** `android/app/src/main/AndroidManifest.xml` (`<manifest>` içine):
```xml
<uses-permission android:name="android.permission.INTERNET"/>
<uses-permission android:name="android.permission.CAMERA"/>
```
Geliştirmede yerel ML servisine `http://` ile bağlanmak için `<application>` etiketine
`android:usesCleartextTraffic="true"` ekle (yayın sürümünde kaldır).

**iOS** `ios/Runner/Info.plist`:
```xml
<key>NSCameraUsageDescription</key><string>Kombin fotoğrafı çekmek için</string>
<key>NSPhotoLibraryUsageDescription</key><string>Kombin fotoğrafı seçmek için</string>
```

## 5. Çalıştır

```bash
flutter run --dart-define=ML_API=http://10.0.2.2:8000   # Android emülatör
```

## Dosyalar

| Dosya | İçerik | Sorumlu |
|---|---|---|
| `theme/app_theme.dart` | Soft pembe/sarı tema | Zeynep |
| `screens/auth/` | Giriş/kayıt | Zeynep |
| `screens/upload/` | Kombin yükleme, parça + mağaza/link | Zeynep |
| `screens/collections/`, `screens/profile/` | Koleksiyonlar, profil, kaydedilenler | Zeynep |
| `screens/feed/`, `widgets/outfit_card.dart` | Akış | Zeynep |
| `screens/outfit/`, `widgets/half_star_rating.dart` | Detay, puan, yorum, AI paneli | Zeynep |
| `services/ai_service.dart` | ML servis çağrısı | Zeynep |
| `services/outfit_service.dart` | Firestore işlemleri | Zeynep |

## Veri şeması (Firestore)

Firebase'i seçme nedenimiz: Flutter ile resmi paketleri var, sunucu yazmadan
giriş (Auth), veritabanı (Firestore) ve fotoğraf depolama (Storage) hazır geliyor,
ücretsiz Spark planı ders projesi için yeterli. Firestore NoSQL (doküman tabanlı)
olduğu için tablo/ilişki yerine **koleksiyon → doküman → alt koleksiyon** yapısı kullanıyoruz.

```
users/{uid}
  displayName: string
  photoUrl: string | null
  createdAt: timestamp
  ├── saved/{outfitId}            savedAt: timestamp
  └── collections/{collectionId}  name, outfitIds: string[], coverUrl, createdAt

outfits/{outfitId}
  ownerId, ownerName: string
  imageUrl, imagePath: string           (Storage: outfits/{uid}/{outfitId}.jpg)
  description: string
  tags: string[]
  items: [                               (isteğe bağlı mağaza bilgisi)
    { category, name, storeName?, link?, source: 'user'|'ai', confidence? }
  ]
  ratingSum: number, ratingCount: int    (ortalama = ratingSum / ratingCount)
  commentCount: int, saveCount: int
  aiStatus: 'pending' | 'done' | 'error'
  ai: {                                  (ML servisi yazar)
    score: 0-5, colorHarmony: 0-1, trend: 0-1,
    palette: ['#E9A7B8', ...], notes: string[], modelVersion, analyzedAt
  } | null
  createdAt: timestamp
  ├── ratings/{uid}      value: 0.5..5 (0.5 adım), updatedAt
  └── comments/{id}      userId, userName, text, createdAt

catalog/{productId}      (mağaza eşleştirme için ürün kataloğu, ML ekibi doldurur)
  store, name, category, url, imageUrl, color
```

### Tasarım kararları

- **Puan alt koleksiyonda, toplam üst dokümanda.** Akışta her kart için tüm puanları
  okumak pahalı olur. Kişi başı tek puan `ratings/{uid}` ile garanti edilir; ortalama
  için `ratingSum` ve `ratingCount` transaction ile güncellenir.
- **Buçuklu puan** hem uygulamada (`HalfStarRating`) hem kurallarda (`value*2 % 1 == 0`)
  kontrol edilir.
- **Kişi kendi kombinine puan veremez** (kurallarda kontrol).
- **Parça listesi doküman içinde dizi**: bir kombinde 3-7 parça olur, ayrı koleksiyon gereksiz.
- **Kaydetme ve koleksiyon farklı şeyler**: kaydetme = başkasının kombinini yer imine
  eklemek; koleksiyon = kendi kategorilerin (Okul, Düğün...). Koleksiyona kaydedilmiş
  kombinler de eklenebilir.
