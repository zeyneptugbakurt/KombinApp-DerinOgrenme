# Kombin: Fotoğraftan Kombin Uyum Puanı

## Proje tanımı

Bu projede bir kombin fotoğrafına bakıp parçaların birbirine ne kadar uyduğunu 1-5 arası puanlayan bir derin öğrenme modeli geliştirdik. Sistem puanın yanında nedenini de gösteriyor: renk paleti, renk uyumu, trend uyumu ve desenler.

Model, Flutter ile yazdığımız Kombin uygulamasında kullanılıyor. Kullanıcı kombinini paylaşınca fotoğraf AI servisine gidiyor, sonuç kombin sayfasında görünüyor.

Derin Öğrenme ve Mobil Programlama derslerinin ortak projesidir.
Ekip: Zeynep Tuğba Kurt (24120205005), Rüya Taştan (24120205010)

### Rapor ve sunum dosyaları

| Dosya | İçerik |
|---|---|
| [Teknik_Rapor.pdf](docs/derin-ogrenme/Teknik_Rapor.pdf) | Teknik rapor |
| [Kombin_Uyum_Analizi_Sunum.pdf](docs/derin-ogrenme/Kombin_Uyum_Analizi_Sunum.pdf) | Sunum |
| [kombin_colab.ipynb](ml/notebooks/kombin_colab.ipynb) | Colab eğitim defteri |
| [ml/results/](ml/results/) | Eğitim sonuçları ve grafikler |

### Klasör yapısı

```
ml/app/        Analiz adımları ve FastAPI servisi
ml/models/     Modeller, renk, trend ve desen hesapları
ml/training/   Veri hazırlama, eğitim ve ölçüm kodları
ml/notebooks/  Colab eğitim defteri
ml/weights/    Eğitilmiş modeller
ml/results/    Deney sonuçları ve grafikler
docs/          Teknik rapor ve sunum
mobile/        Flutter uygulaması
firebase/      Firestore kuralları, indeksler ve veri şeması
tools/         Test verisi yükleme ve silme scriptleri
```

## Yapay zekâ nasıl çalışıyor?

### Analiz adımları

Bir fotoğraf geldiğinde sırayla şunlar yapılır (`ml/app/pipeline.py`):

1. Kişi arka plandan ayrılır (hazır eğitilmiş DeepLabV3 modeli).
2. Kıyafet üst, alt ve ayakkabı bölgelerine ayrılır, her bölgenin deseni tahmin edilir.
3. Kıyafet piksellerinden 5 renkli palet çıkarılır (K-means). Renk uyumu renk çemberine göre, trend uyumu sezon renklerine (`ml/data/trends.json`) yakınlığa göre hesaplanır.
4. Fotoğraf ve bu özellikler puan modeline verilir, 1-5 arası puan çıkar.

### Veri seti

Polyvore veri setini kullandık (21.889 kombin). Her kombinden en fazla 4 parça tek bir görselde birleştirildi.

Veri setinde uyum puanı olmadığı için etiketleri biz oluşturduk:

- Gerçek kombinler beğeni sayısına göre 3-5 arası puan aldı.
- Uyumsuz örnekler için parçalar aynı türden başka parçalarla değiştirildi ve 1 puan verildi.

| Küme | Görsel | Uyumlu | Uyumsuz |
|---|---|---|---|
| Eğitim | 32.226 | 16.113 | 16.113 |
| Doğrulama | 2.952 | 1.476 | 1.476 |
| Test | 6.050 | 3.025 | 3.025 |

Desen etiketleri ürün adlarındaki kelimelerden çıkarıldı. 7 sınıf var: düz, çizgili, kareli, çiçekli, puantiyeli, hayvan deseni, geometrik.

### Modeller

İki model de ImageNet ile ön eğitilmiş EfficientNet-B0 üzerine kuruldu (transfer öğrenme).

- `OutfitScorer`: Uyum puanını verir. Görselden gelen 1280 özellik ile renk, trend ve desenden oluşan 30 değerlik vektörü birleştirir. Yaklaşık 4,35 milyon parametresi var.
- `PatternClassifier`: Kıyafet bölgesinin desenini 7 sınıftan biri olarak tahmin eder.

EfficientNet-B0'ı seçtik çünkü renk, doku ve desen görseldeki yerel örüntülerdir, CNN'ler bunları iyi öğrenir. Model küçük olduğu için servis ekran kartı olmadan da çalışır.

### Eğitim

Eğitim Google Colab'da T4 GPU ile yapıldı. Defter: `ml/notebooks/kombin_colab.ipynb`. Colab'da Dosya > Defteri aç > GitHub bölümünden `zeyneptugbakurt/KombinApp-DerinOgrenme` deposunun `main` dalı seçilerek açılır. Veriyi kendisi indirir, tam eğitim yaklaşık 3 saat sürer. Çıkan `results` klasörü projede `ml/results/` içine konur.

İlk 2 epoch'ta sadece yeni eklenen katmanlar, sonra bütün ağ eğitildi. Kayıp fonksiyonu puan hatası (Smooth L1) ile uyumlu/uyumsuz ayrımının (ikili çapraz entropi) toplamıdır. Doğrulama AUC değeri 4 epoch iyileşmeyince eğitim durduruldu.

Defterin çalıştırdığı kodlar `ml/training/` klasöründe:

- `prepare_polyvore.py` ve `prepare_patterns.py`: veriyi hazırlar
- `eval_baseline.py`: D1 deneyi
- `train_scorer.py`: D2, D3 ve D4 deneyleri
- `train_pattern.py`: desen modeli
- `report.py`: tablo ve grafikler

### Deneyler ve sonuçlar

Test kümesindeki sonuçlar (`ml/results/summary.csv`):

| Deney | MAE | Spearman | Doğruluk | F1 | AUC |
|---|---|---|---|---|---|
| D1: Kural tabanlı, eğitimsiz | 1,819 | 0,055 | 0,500 | 0,667 | 0,527 |
| D2: Omurga donuk | 1,279 | 0,364 | 0,601 | 0,688 | 0,708 |
| D3: İnce ayar, sadece görsel | 1,122 | 0,506 | 0,676 | 0,731 | 0,794 |
| D4: İnce ayar + renk, trend, desen | 1,134 | 0,499 | 0,675 | 0,731 | 0,791 |

MAE'de düşük, diğerlerinde yüksek değer daha iyidir.

- Sadece renk kurallarına bakmak neredeyse rastgele sonuç veriyor (AUC 0,53).
- En büyük kazanç bütün ağı moda görselleriyle eğitmekten geldi.
- D3 ve D4 neredeyse aynı. Renk ve trend bilgisi puanı iyileştirmedi ama sonucu açıklamamızı sağlıyor. Uygulamada D4 kullanılıyor.

Desen modelinin test doğruluğu %78,7, makro F1 değeri 0,718. En zayıf sınıf, en az örneği olan geometrik desen.

### Gerçek fotoğraflarda ölçüm

Uygulamada kullanıcıların puanladığı kombinler test verisine çevrilip model bunlarla da ölçülebilir. Yeterli sayıda puanlanmış kombin olmadığı için bu sonucu raporlamadık. Firebase anahtarı tanımlıyken `ml` klasöründe:

```bash
python -m training.export_app_ratings --min-ratings 2
python -m training.evaluate --csv data/app_real.csv --name gercek_foto
```

### Sınırlılıklar

- Model ürün görselleriyle eğitildi, kullanıcılar ise üzerinde kıyafet olan fotoğraflar yüklüyor. Arka planı silmek bu farkı azaltıyor ama tamamen kapatmıyor.
- Puanlar beğeni sayısından üretildiği için popülerlikten de etkileniyor.
- Çok açık pastel renkler paletten kaçabiliyor.

### AI servisi

Servis FastAPI ile yazıldı (`ml/app/main.py`):

- `/analyze`: Uygulamanın kullandığı adres. Kombini Firebase'den okur, analiz eder ve sonucu kombine yazar.
- `/analyze-image`: Fotoğraf yükleyip sonucu doğrudan görmek için. Firebase gerekmez.
- `/health`: Servisin ve modelin hazır olup olmadığını gösterir.

Servis açıkken http://localhost:8000/docs adresinden denenebilir.

### Mobil uygulama

Kullanıcılar kombin paylaşıyor, yarım yıldızlı puan veriyor, yorum yapıyor, birbirini takip ediyor ve mesajlaşıyor. Kombin yüklerken "AI ile analiz et" açıksa yukarıdaki analiz çalışıyor ve sonuç kombin sayfasında görünüyor.

## Kurulum

Bu adımlar her bilgisayarda bir kez yapılır.

### 1. Gerekli programlar

- Flutter SDK 3.50 veya üzeri: https://docs.flutter.dev/get-started/install
- Python 3.11 veya üzeri: https://www.python.org/downloads/
- Google Chrome

### 2. Paketlerin kurulması

Mac'te `kurulum_mac.command`, Windows'ta `kurulum_windows.bat` dosyasını açın. Python ortamını ve Flutter paketlerini kurar, internet hızına göre 5-15 dakika sürebilir. Mac dosyayı açmazsa sağ tıklayıp Aç deyin.

Elle kurmak için:

```bash
cd ml
python3 -m venv .venv              # Windows: python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt

cd ../mobile
flutter pub get
```

### 3. Model ağırlıkları

Eğitilmiş modeller (`outfit_scorer.pt` ve `pattern_classifier.pt`) `ml/weights/` klasöründe hazır, ayrıca indirmek gerekmez. Bu dosyalar silinirse servis yine çalışır ama puanı basit bir formülle hesaplar.

### 4. Firebase anahtarı

Uygulamanın Firebase ayarları projede hazır. AI servisinin sonuçları uygulamaya yazabilmesi için ayrıca bir hizmet hesabı anahtarı gerekir. Sadece Gradio demosu kullanılacaksa bu adım gerekmez. Herkes kendi anahtarını oluşturur:

1. Proje sahibi (Zeynep) sizi Firebase projesine Düzenleyici olarak ekler.
2. https://console.firebase.google.com adresinde projeyi açın.
3. Proje ayarları > Hizmet hesapları > Yeni özel anahtar oluştur deyin.
4. İnen `.json` dosyasını Masaüstü'nde `gizli` adlı bir klasöre koyun. Başlatma dosyaları anahtarı orada bulur.

Bu dosyayı proje klasörüne koymayın, GitHub'a yüklemeyin ve kimseyle paylaşmayın.

## Çalıştırma

Mac'te `baslat_mac.command`, Windows'ta `baslat_windows.bat` dosyasını açın. Önce AI servisi, sonra derin öğrenme demosu ve Chrome'da uygulama açılır. İlk açılış 1-2 dakika sürebilir.

### Derin öğrenme demosu (Gradio)

Modeli denemenin en kolay yolu budur; Firebase ve giriş gerektirmez. Fotoğraf yüklenir, "Analiz et" denince uyum puanı, renk paleti, renk uyumu, trend uyumu ve desen gösterilir. Başlatma dosyası bunu da http://localhost:7860 adresinde açar. Elle açmak için:

```bash
cd ml
source .venv/bin/activate          # Windows: .venv\Scripts\activate
python demo_gradio.py
```

### Servis ve uygulamayı elle çalıştırma

Her parçaya ayrı bir terminal açın.

AI servisi:

```bash
cd ml
source .venv/bin/activate
export GOOGLE_APPLICATION_CREDENTIALS=~/Desktop/gizli/ANAHTAR.json
uvicorn app.main:app --host 0.0.0.0 --port 8000
```

Windows'ta ikinci ve üçüncü satırın yerine:

```bat
.venv\Scripts\activate
set GOOGLE_APPLICATION_CREDENTIALS=%USERPROFILE%\Desktop\gizli\ANAHTAR.json
```

Uygulama:

```bash
cd mobile
flutter run -d chrome --web-port 5050
```

http://localhost:8000/health adresinde `firebase` ve `scorer` değerleri `true` ise AI servisi hazırdır. `detector` değerinin `false` olması normaldir.

### Telefondan açma

Telefon ve bilgisayar aynı Wi-Fi'ye bağlı olmalı. AI servisi açıkken uygulamayı şu komutla başlatın:

```bash
cd mobile
flutter run -d web-server --web-hostname 0.0.0.0 --web-port 5050 --release
```

Sonra telefonun tarayıcısında `http://BILGISAYAR_IP:5050` adresini açın. IP adresini Mac'te `ipconfig getifaddr en0`, Windows'ta `ipconfig` komutuyla öğrenebilirsiniz.

### Testler

```bash
cd mobile
flutter test
```

### Sık karşılaşılan sorunlar

- AI puanı gelmiyor: `/health` sayfasında `firebase` değeri `false` ise anahtar bulunamamıştır, kurulumun 4. adımına bakın.
- `/health` açılmıyor: AI servisi kapalıdır, yeniden başlatın.
- `address already in use`: Eski servis açık kalmıştır, eski terminali kapatın.
- `flutter: command not found`: Flutter kurulu değildir ya da PATH'e eklenmemiştir.

## Test hesapları

Bu hesaplar sadece deneme içindir.

| Kullanıcı adı | Şifre |
|---|---|
| test_ayse | test1234 |
| test_elif | test1234 |
| test_deniz | test1234 |

Kodların yazımında Claude'dan destek alınmıştır.
