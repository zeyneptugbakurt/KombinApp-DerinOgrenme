# Kombin Fotoğrafından Uyum Puanı: Renk, Desen ve Trend Farkındalıklı CNN

**Derin Öğrenme Dersi · Dönem Projesi Teknik Raporu**

| Ad Soyad | Öğrenci No | Görev |
|---|---|---|
| Zeynep Tuğba Kurt | 24120205005 | Veri hazırlama, uyum puanı ve desen modellerinin eğitimi, deneyler ve testler, canlı demo |
| Rüya Taştan | 24120205010 | Problem ve literatür araştırması, FastAPI servisi, mobil uygulama entegrasyonu, sunum ve rapor |

Kod: bu repo (`ml/` derin öğrenme, `mobile/` Flutter uygulaması). Tüm sonuç dosyaları `ml/results/` altında,
eğitim defteri `ml/notebooks/kombin_colab.ipynb`.

---

## 1. Problem Tanımı

**Problem.** Kullanıcı mobil uygulamaya bir kombin fotoğrafı yükler. Sistem parçaların birbirine ve sezon
trendlerine ne kadar uyduğunu **1-5 arasında puanlar** ve nedenini açıklar (renk düzeni, trend renkler,
desenler).

**Önemi.** Stil kararı öznel ve zaman alıcıdır. Çevrim içi moda alışverişinde "bu parçalar birbirine uyar mı?"
sorusu kararsızlığın ve iadelerin başlıca nedenlerinden biridir. Otomatik ve açıklanabilir bir uyum puanı,
uygulamadaki sosyal puanlamaya (kullanıcıların birbirine verdiği yıldızlar) nesnel bir ikinci görüş ekler.

**Görev yapısı.** Girdi tek bir RGB görüntü, çıktı sürekli bir değer (regresyon) ve yardımcı bir
çok sınıflı sınıflandırma (7 desen sınıfı). Veride zaman ekseni ya da sıra yoktur; bilgi uzamsal
örüntülerdedir (renk geçişleri, doku, desen).

**Hedef çıktı.** 1-5 uyum puanı + 5 renkli palet + renk uyumu (%) + trend uyumu (%) + tespit edilen
desenler + açıklama notları. Çıktı Firestore'a yazılır ve uygulamada kombin detayında gösterilir.

## 2. Veri Seti

### 2.1 Kaynak

| Bileşen | Kaynak | Boyut |
|---|---|---|
| Kombin listeleri, beğeni sayıları, ürün adları | Maryland Polyvore (Han vd., 2017), `github.com/xthan/polyvore-dataset`, Apache-2.0 | 21.889 kombin: 17.316 train / 1.497 val / 3.076 test |
| Uyumluluk testi | Aynı kaynak, `fashion_compatibility_prediction.txt` | 7.076 kombin (3.076 uyumlu, 4.000 uyumsuz) |
| Ürün görselleri | Hugging Face `Marqo/polyvore`, Apache-2.0 | 94.096 ürün görseli |

İlk planlanan Kaggle görsel kopyası (`dnepozitek/maryland-polyvore-images`) yayından kaldırıldığı için
görseller Hugging Face kopyasından alındı. Bu kopyadaki `item_ID` alanı Maryland biçimindedir
(`<set_id>_<index>`) ve JSON'larla birebir eşleşir. Kapsama: test kombinlerinin %96'sı (2.959/3.076),
uyumluluk testinin %97'si (6.877/7.076) ve train kombinlerinin %82'si için en az 2 parça görseli vardır.

### 2.2 Ön işleme ve etiketleme

* **Temizleme:** Görseli olmayan parçalar atılır; 2'den az parçası kalan kombinler çıkarılır. Böylece uyumlu
  ve uyumsuz kolajlar aynı sayıda parça içerir ve model "az parçalı = uyumsuz" kısayolunu öğrenemez.
* **Kolaj:** Her kombinden en fazla 4 parça, 2×2 ızgara, 448×448, beyaz zemin.
* **Uyumlu (gerçek) kombin puanı:** Polyvore'da puan yoktur, beğeni sayısından türetilir:
  `puan = 3 + 2 · yüzdelik(log(1 + beğeni))` → 3-5 arası.
* **Uyumsuz kombin:** Her parça, aynı kategoriden (üst yerine üst) başka bir kombinin parçasıyla
  değiştirilir → puan 1. Aynı kategoriden seçmek, Vasileva vd.'nin (2018) Han vd. negatifleri için
  gösterdiği "kategori bilgisiyle kolay ayırt etme" sorununu önler; model renk ve stile bakmak zorundadır.
* **Desen etiketi (zayıf etiket):** Ürün adındaki anahtar kelimeler (`striped`, `floral`, `plaid`,
  `leopard` …) ile 7 sınıf: düz, çizgili, kareli, çiçekli, puantiyeli, hayvan deseni, geometrik. Düz sınıfı
  için desen kelimesi içermeyen giyilebilir ürünler eklenir.
* **Ayrım:** Polyvore'un kendi train/val/test bölümü kullanıldı; aynı kombin iki kümede bulunmaz (sızıntı yok).

### 2.3 Eğitimde kullanılan veri (tam eğitim)

En az 2 parça görseli olan tüm train kombinleri kullanıldı. Her gerçek kombin için bir uyumsuz kombin üretildiğinden
kümeler dengelidir.

| Küme | Görsel | Uyumlu | Uyumsuz |
|---|---|---|---|
| train | 32.226 | 16.113 | 16.113 |
| val | 2.952 | 1.476 | 1.476 |
| test | 6.050 | 3.025 | 3.025 |
| Han uyumluluk testi | 6.877 | — | — |

Desen modeli verisi (ürün görseli):

| Sınıf | train | val | test |
|---|---|---|---|
| düz | 1.871 | 191 | 411 |
| çizgili | 1.004 | 110 | 195 |
| kareli | 639 | 55 | 105 |
| çiçekli | 1.134 | 106 | 253 |
| puantiyeli | 153 | 20 | 36 |
| hayvan deseni | 393 | 60 | 91 |
| geometrik | 130 | 10 | 33 |

Sınıflar dengesizdir (puantiyeli ve geometrik az); eğitimde sınıf ağırlıklı kayıp kullanıldı.

![Desen sınıf dağılımı](../../ml/results/figures/desen_dagilimi.png)
![Puan dağılımı](../../ml/results/figures/puan_dagilimi.png)
![Örnek kolajlar](../../ml/results/figures/ornek_kolajlar.png)

## 3. Literatür

| Çalışma | Yaklaşım | Polyvore sonucu | Güçlü yön | Zayıf yön |
|---|---|---|---|---|
| Renk teorisi kuralları (klasik) | Renk çemberi: analog, tamamlayıcı, triadik | Öğrenme yok (bizim D1) | Açıklanabilir, veri gerektirmez | Stil, desen, bağlam yok |
| SiameseNet (Veit vd., 2015) | Parça çiftleri için CNN metrik öğrenme | AUC 0,85 · FITB %52,0 | Basit, ikili uyum | Kombini bütün olarak görmez |
| Han vd. (2017) | Bi-LSTM: kombin = parça dizisi + görsel-anlamsal gömme | AUC 0,90 · FITB %68,6 | Bütün kombin, metinle destek | Yapay sıra varsayımı |
| Vasileva vd. (2018) | Tür-farkında gömme, kategori çiftine özel uzay | AUC 0,98 · FITB %86,1 (zor negatiflerle 0,93 / %65,0) | Kategoriye duyarlı | Ürün kategorisi etiketi gerekir |
| Cucurull vd. (2019) | Graf sinir ağı, komşu ürün bağlamı | AUC 0,99 · FITB %96,9 (k=15) | En yüksek sonuç | Bağlamsız (k=0) AUC 0,86; büyük ürün grafiği |

Sonuçlar makalelerin kendi tablolarından alınmıştır (Han vd. Tablo 1; Vasileva vd. Tablo 2-3;
Cucurull vd. Tablo 1). SiameseNet değerleri Han vd.'nin karşılaştırma tablosundandır.

**Bizim ihtiyacımızla karşılaştırma.** Bu yöntemlerin hepsi ayrı ayrı çekilmiş ürün görsellerinden oluşan
bir set alır ve ikili (uyumlu/uyumsuz) karar verir. Bizim kullanıcımız ise tek bir giyilmiş fotoğraf yükler,
1-5 puan ve gerekçe bekler, ürün kategorisi etiketi vermez ve servis mobil uygulama için hafif olmalıdır.

| Kriter | Bi-LSTM | Tür-farkında | GNN | Bizim model |
|---|---|---|---|---|
| Tek fotoğraftan çalışır | – | – | – | ✓ |
| 1-5 arası puan verir | – | – | – | ✓ |
| Neden açıklar (renk, desen, trend) | – | – | – | ✓ |
| Ürün kategorisi etiketi istemez | ✓ | – | ✓ | ✓ |
| Mobil servis için hafif | – | ✓ | – | ✓ |

## 4. Yöntem

### 4.1 Mimari seçimi ve gerekçesi

* **Neden CNN?** Desen, doku ve renk geçişleri yerel piksel örüntüleridir. Evrişim ve ağırlık paylaşımı bu
  örüntüleri konumdan bağımsız öğrenir. Veride zaman ekseni olmadığı için RNN/LSTM/GRU'nun ardışıklık
  varsayımı gereksizdir (Han vd. kombine yapay bir sıra dayatmak zorunda kalmıştır). Yaklaşık 32 bin
  görselle sıfırdan Transformer (ViT) eğitmek veri açısından verimsizdir; ImageNet ön-eğitimli bir CNN ile
  transfer öğrenme daha uygundur.
* **Neden EfficientNet-B0?** ResNet-50'nin (~25 M parametre) beşte biri parametreyle benzer ImageNet
  doğruluğu (Tan ve Le, 2019). Colab T4'te hızlı eğitilir, sunucuda CPU ile çalışır.
* **Neden geç birleştirme (late fusion)?** CNN görsel stili öğrenirken, renk teorisi ve trend bilgisi açıkça
  hesaplanıp modele eklenir. Aynı özellikler kullanıcıya gösterilen açıklama notlarını da üretir.

### 4.2 Uyum puanı modeli (OutfitScorer)

```
Görüntü 224×224 ─► EfficientNet-B0 (ImageNet, 16 MBConv) ─► global ort. havuzlama ─► 1280
Yardımcı vektör (30) ─► Linear(30→64) + ReLU ───────────────────────────────────────► 64
                     birleştir (1344) ─► Dropout 0,3 ─► Linear(1344→256) + ReLU ─► Dropout 0,2 ─► Linear(256→1)
Çıkış: puan = 1 + 4 · sigmoid(z)      Toplam parametre: 4.354.109
```

Yardımcı vektör (30 boyut): K-means ile 5 renkli palet (her renk için ton, doygunluk, parlaklık, oran = 20),
renk uyumu, trend uyumu (2), 7 sınıflı desen histogramı (7) ve desen çatışması (1).

* **Renk uyumu:** paletteki renklerin renk çemberi ilişkisi (nötr, monokrom, analog, tamamlayıcı, triadik).
* **Trend uyumu:** palet renklerinin `ml/data/trends.json` içindeki sezon renklerine Lab uzayında ΔE
  uzaklığı. Liste Pantone yılın renklerini içerir: Cloud Dancer (2026, 11-4201) ve Aqua Splash (2027, 14-4812).
* **Desen çatışması:** birden fazla belirgin desenin aynı kombinde bulunması.

### 4.3 Desen modeli (PatternClassifier)

EfficientNet-B0 + Dropout 0,3 + Linear(1280→7). Toplam 4.016.515 parametre. Uygulamada her kıyafet bölgesi
(üst, alt, ayakkabı) için çalışır; en yüksek olasılık %50'nin altındaysa bölge desensiz sayılır.

### 4.4 Eğitim ayarları

| Ayar | Uyum puanı modeli | Desen modeli |
|---|---|---|
| Kayıp | Smooth L1 + ikili çapraz entropi (hibrit) | Sınıf ağırlıklı çapraz entropi + etiket yumuşatma 0,1 |
| Optimizasyon | AdamW, ağırlık azaltma 1e-4 | AdamW, ağırlık azaltma 1e-4 |
| Öğrenme oranı | Baş 1e-3; ince ayarda omurga 1e-4, baş 5e-4 (kosinüs) | Baş 1e-3, ince ayar 1e-4 |
| Aşamalar | İlk 2 epoch omurga donuk, sonra ince ayar | İlk 2 epoch omurga donuk, sonra ince ayar |
| Epoch | En fazla 12 (D4 10. epoch'ta erken durdu) | 12 |
| Batch | 32 | 64 |
| Model seçimi / erken durdurma | val AUC, 4 epoch iyileşmezse dur | val makro F1, 3 epoch iyileşmezse dur |
| Veri artırma | Rastgele kırpma, yatay çevirme, parlaklık/kontrast (ton değişmez) | Aynı |
| Donanım | Google Colab T4 GPU, karışık hassasiyet (AMP) | Aynı |
| Tohum | 42 | 42 |

**Hızlı moddan sonraki iyileştirmeler.** İlk deneme (hızlı mod: 1.600 görsel, 3 epoch, yalnız Smooth L1, val MAE
ile seçim) test AUC 0,59'da kaldı; hata analizi tahminlerin ortalamaya (≈2,5) sıkıştığını gösterdi. Bunun
üzerine: (1) kayba uyumlu/uyumsuz ikili çapraz entropi terimi eklendi; puan yine `1 + 4·sigmoid(z)` olarak
okunur, ikili terim aynı `z` çıktısını iki sınıfı ayırmaya zorlar. (2) En iyi ağırlık val MAE yerine val AUC ile
seçildi, çünkü MAE ortalamaya yakın temkinli modeli ödüllendiriyordu. (3) İnce ayarda yeni katmanlara omurgadan
5 kat yüksek öğrenme oranı verildi (ayrık öğrenme oranı). (4) Tüm train verisi ve 12 epoch kullanıldı.
(5) Renk/trend/desen özellikleri her epoch yerine bir kez hesaplanıp önbelleğe alındı (CPU darboğazı).

**Eğitim kaydı.** Aşağıdaki ekran görüntüsü tam eğitim sırasında Colab'dan (T4 GPU) alındı: üstte kural tabanlı D1'in
ölçümü, altta D2 deneyinin epoch kayıtları.

![Colab eğitim kaydı](colab_egitim.png)

### 4.5 Deneyler (ablasyon)

| Deney | Açıklama |
|---|---|
| D1 | Kural tabanlı, eğitimsiz: `1 + 4·(0,6·renk uyumu + 0,4·trend) − 0,5·desen çatışması` |
| D2 | EfficientNet-B0, omurga hep donuk, + yardımcı vektör |
| D3 | EfficientNet-B0, ince ayar, sadece görsel (yardımcı vektör yok) |
| D4 | EfficientNet-B0, ince ayar, + renk/trend/desen yardımcı vektörü (ana model) |

## 5. Sonuçlar

### 5.1 Uyum puanı (Polyvore test kümesi, 6.050 görsel; Han testi, 6.877 kombin)

| Deney | MAE ↓ | Spearman ↑ | Doğruluk | F1 | AUC | Han AUC |
|---|---|---|---|---|---|---|
| D1 Kural tabanlı | 1,819 | 0,055 | 0,500 | 0,667 | 0,527 | 0,521 |
| D2 Donuk omurga + özellikler | 1,279 | 0,364 | 0,601 | 0,688 | 0,708 | 0,689 |
| D3 İnce ayar, sadece görsel | **1,122** | **0,506** | **0,676** | 0,731 | **0,794** | **0,769** |
| D4 İnce ayar + özellikler | 1,134 | 0,499 | 0,675 | 0,731 | 0,791 | 0,767 |

Doğruluk ve F1 için puan 2'nin üstündeyse "uyumlu" sayıldı. AUC eşikten bağımsızdır. Hızlı moddaki ilk denemede
D4 test AUC'si 0,590, MAE'si 1,431 idi.

![Deney karşılaştırması](../../ml/results/figures/deney_karsilastirma.png)

**Yorum.**

* **Öğrenmenin katkısı:** D1 → D4 ile MAE 1,82 → 1,13, test AUC 0,53 → 0,79, Spearman 0,06 → 0,50. Kural tabanlı
  yöntem neredeyse rastgele (AUC 0,53); uyumlu ve uyumsuz kombinlere ortalama 4,14 ve 4,08 veriyor.
* **İnce ayarın katkısı (D2 → D3/D4):** En büyük kazanç burada: test AUC 0,71 → 0,79, MAE 1,28 → 1,13.
  ImageNet özellikleri tek başına yeterli değil; omurganın moda görsellerine uyarlanması gerekiyor.
* **Yardımcı özelliklerin katkısı (D3 → D4):** Fark ölçüm gürültüsü düzeyinde (AUC 0,794 / 0,791). CNN, renk ve
  desen bilgisini görselden zaten öğreniyor. Özellik vektörünün asıl değeri uygulamada açıklama notları
  (renk düzeni, trend renkler, desen çatışması) üretmesidir. Uygulamada D4 kullanılır.
* **Hızlı moddan iyileşme:** D4 test AUC 0,59 → 0,79, MAE 1,43 → 1,13 (bkz. 4.4).
* **Literatürle karşılaştırma:** Han testinde AUC 0,77; Han vd. Bi-LSTM 0,90, Cucurull vd. 0,99. Fark sürüyor.
  Nedenleri: (1) tek kolaj görüntüsünden bütüncül tahmin, parça başına ayrı gömme ve parçalar arası ilişki
  modellemesi yok; (2) kombin başına en fazla 4 parça; (3) aynı kategoriden üretilen daha zor negatifler.

**Kayıp eğrileri (D4).** İlk 2 donuk epoch'ta val AUC 0,66 → 0,67; ince ayar başlayınca 0,77'ye sıçradı ve
6. epoch'ta 0,792 ile en yüksek değere ulaştı. Sonrasında eğitim kaybı düşmeye devam ederken (1,19 → 0,82)
doğrulama kaybı yükseldi (1,30 → 1,41): aşırı öğrenme başladı. Erken durdurma 10. epoch'ta eğitimi kesti,
6. epoch'un ağırlıkları kullanıldı.

![D4 kayıp eğrileri](../../ml/results/d4_finetune_aux/loss.png)

### 5.2 Desen modeli (test, 1.124 görsel)

| Metrik | Değer |
|---|---|
| Doğruluk | **%78,7** (7 sınıfta şans düzeyi %14,3) |
| Makro F1 | **0,718** |

| Sınıf | F1 |
|---|---|
| çiçekli | 0,847 |
| çizgili | 0,833 |
| kareli | 0,811 |
| düz | 0,803 |
| puantiyeli | 0,706 |
| hayvan deseni | 0,685 |
| geometrik | 0,345 |

![Desen karışıklık matrisi](../../ml/results/pattern_effb0/confusion_test.png)
![Desen kayıp eğrisi](../../ml/results/pattern_effb0/loss.png)

Tam eğitimle doğruluk %69,8'den %78,7'ye, makro F1 0,631'den 0,718'e çıktı. En zayıf sınıf, en az örneği olan
geometrik (130 eğitim, 33 test örneği); puantiyeli de az örnekli (153) olmasına rağmen 0,51'den 0,71'e yükseldi. Karışmalar çoğunlukla düz ve geometrik sınıflarına doğrudur;
"geometrik" kelimesi ürün adlarında hem desen hem kesim için kullanıldığından etiketleri en gürültülü sınıftır.

### 5.3 Hata analizi

![En büyük hatalı test örnekleri](../../ml/results/figures/hata_analizi.png)

* **Tahminler artık ayrışıyor:** Hızlı modda uyumlu ve uyumsuz kombinlerin ortalama tahmini 2,62 ve 2,47 idi.
  Tam eğitimde 3,50 ve 2,33; tahminler 1,0-4,9 aralığının tamamını kullanıyor.
* **En büyük hatalar sahte kombinlere yüksek puan:** En büyük 8 hatanın 7'si, uyumsuz (hedef 1) olup 4,8-4,9
  alan kombinlerdir. Rastgele seçilen parçalar tek renk ailesinde (beyaz-krem, sarı) kaldığında görsel olarak
  gerçekten uyumlu görünüyor; yani negatif üretimi bazen uyumlu kombin üretiyor (etiket gürültüsü).
* **Veri gürültüsü:** Bazı kombinlerde kıyafet yok; ruj, ataç, masa lambası gibi aksesuar ve ev eşyaları var.
  Tek ters büyük hata, uyumlu bir kot gömlek + beyaz etek kombinine verilen 1,2'dir.
* **Etiket gürültüsü:** Puan beğeni sayısından türetildiği için popülerliği de ölçer; az beğenili ama
  uyumlu kombinler düşük hedef alır.

## 6. Uygulama ve Demo

Çıkarım hattı (`ml/app/pipeline.py`):

1. **Kişi segmentasyonu:** torchvision DeepLabV3-MobileNetV3 ile kişi maskesi. Renk paleti sadece kıyafet
   piksellerinden hesaplanır (baş ve ten rengi YCrCb filtresiyle çıkarılır). CNN'e arka planı beyaza boyanmış
   görüntü verilir; bu, eğitimdeki beyaz zeminli ürün görsellerine benzer ve alan farkını azaltır.
2. **Kıyafet bölgeleri** (üst, alt, ayakkabı) ve her bölge için desen modeli.
3. **Özellikler:** palet, renk uyumu, trend uyumu, desen çatışması.
4. **CNN puanı** (OutfitScorer) ve açıklama notları.

Servis FastAPI ile çalışır (`ml/app/main.py`). Uygulama kombin eklendiğinde `/analyze` çağırır; servis
fotoğrafı Firestore'dan okur, analiz eder ve sonucu kombine yazar. Uygulama kombini dinlediği için puan
ekrana kendiliğinden düşer. Servis ayrıca 15 saniyede bir bekleyen kombinleri tarar. Yedek demo arayüzü:
`python demo_gradio.py`.

**Colab'da demo.** Eğitim defterinin son hücresi eğitilen modeli yükler ve Gradio arayüzünü açar (T4 çalışma zamanı):

![Colab'da Gradio demosunun başlatılması](colab_demo.png)

**Mobil uygulama.** Aynı model Flutter uygulamasında da kullanılır. Solda akıştaki kartlarda AI puanı, ortada
"AI ile analiz et" seçeneğiyle kombin yükleme, sağda kombin detayında puan, renk ve trend uyumu, palet ve
açıklama notları görülür. Puanlar eğitilmiş D4 modelinin bu fotoğraflar için ürettiği çıktılardır; ekranlar
örnek kullanıcı hesaplarıyla hazırlanmıştır.

![Mobil uygulama: akış, yükleme ve kombin detayı](mobil_arayuz.png)

**Gerçek fotoğraf örnekleri.** Tam eğitimli modelle Gradio demosunda denenen 6 giyilmiş kombin fotoğrafı:

![Gradio demosunda 6 gerçek kombin](demo_ornekler.png)

Puanlar 3,32-4,44 aralığında; sade nötr kombinler (1, 2) daha düşük, renk ve desen olarak bütünlüklü kombinler
(3-6) daha yüksek puan aldı. Desen modeli kareli, puantiyeli ve çiçekli etekleri doğru tanıdı; 6. kombindeki ekose
(argyle) kazağı "kareli" saydı (7 sınıfta argyle yok, en yakın sınıf) ve 2. kombindeki çizgili atkıyı kaçırdı.
Görsel, aşağıdaki renk düzeltmesinden sonraki sonuçları gösterir. İlk denemede renk çıkarımında tekrarlayan bir sorun görüldü: paletlerde 3. kombinin bordo kazak ve ayakkabısı, 4. kombinin
bebek mavisi hırkası, 5. kombinin pembe hırkası ve 6. kombinin kırmızı çantası yok. İlk tahminimiz şuydu: palet, kişi
maskesindeki pikseller üzerinde K-means ile çıkarıldığı için geniş alan kaplayan nötr ve açık tonlar (etek, şal,
iç giyim, maske sınırındaki arka plan) kümeleri dolduruyor, daha küçük alanlı ama baskın renkli parça kaçıyor.

**Renk paleti düzeltmesi.** İnceleme sonucunda asıl nedenin ten filtresi olduğu görüldü: baş ve elleri paletten
çıkarmak için kullanılan YCbCr ten aralığı bordo, pembe ve kırmızı giysileri de ten sayıp siliyordu. Ten filtresi
turuncuya yakın tonlarla (yaklaşık 2-45°) sınırlandı ve doygun renkli pikseller kişi maskesinin en az %3'ünü
kapladığında ayrıca kümelenip paletteki en küçük nötr rengin yerine konur hâle getirildi (sadece uygulama ve demoda;
eğitim özellikleri değişmedi). Sonuç: 3. kombinde bordo, 4'te bebek mavisi, 6'da kırmızı çanta artık palette;
puanlar en fazla ±0,1 değişti. 5. kombindeki çok açık pembe çiçekler (doygunluk ≈0,1, beyaza çok yakın) hâlâ
yakalanamıyor.

![Renk paleti: düzeltme öncesi ve sonrası](renk_once_sonra.png)

Gerçek uygulama fotoğraflarında ölçüm için `training/export_app_ratings.py` kullanıcı puanlarını test
kümesine çevirir, `training/evaluate.py` aynı çıkarım hattını bu kümede ölçer. Şu an uygulamada yeterli
sayıda puanlanmış kombin olmadığı için bu ölçüm raporlanmadı.

## 7. Sınırlılıklar ve Gelecek Çalışmalar

**Sınırlılıklar**

* Renk/trend/desen özellikleri CNN'e ölçülebilir doğruluk katmadı (D3 ≈ D4); katkıları açıklanabilirlikte.
* Literatürle (Han AUC 0,90) 0,13'lük fark sürüyor; model parçalar arası ilişkiyi ayrıca modellemiyor.
* Rastgele negatif üretimi bazen gerçekten uyumlu kombin üretiyor (etiket gürültüsü).
* Alan farkı: eğitim beyaz zeminli ürün kolajı, kullanıcı giyilmiş fotoğraf yüklüyor (segmentasyonla azaltıldı).
* Renk paleti çok açık pastel tonları (uçuk pembe) hâlâ kaçırabiliyor; bordo/kırmızı/mavi sorunu düzeltildi (bkz. 6. bölüm).
* Puan etiketi beğeniden türetildi; beğeni popülerliği de ölçer.
* Desen etiketleri ürün adından, gürültülü; az örnekli sınıflar zayıf.
* Polyvore kombinleri 2010'ların modası; trend listesi elle güncelleniyor.

**Gelecek çalışmalar**

* Negatifleri renk ailesi farklı olacak şekilde seçmek (daha temiz etiket).
* Renk paletini parça bazında (üst, alt, ayakkabı ayrı) çıkarmak ve doygun renklere ağırlık vermek.
* Uygulamadan 30-50 gerçek fotoğrafın ekip tarafından puanlanması ve gerçek fotoğraf MAE'sinin raporlanması.
* DeepFashion2 ile kıyafet tespiti (YOLO) ve parça bazlı puanlama.
* Parçalar arası dikkat (Transformer) ile bütün kombin modellemesi.
* Kullanıcı geri bildirimiyle kişiselleştirilmiş ince ayar.

## 8. Tekrar Üretme

1. Colab'da `ml/notebooks/kombin_colab.ipynb` defterini açın, T4 GPU seçin.
2. İlk hücrede `HIZLI = False` (bu rapordaki tam eğitim, T4'te ~3 saat) veya `HIZLI = True` (~20 dk deneme) seçin ve tüm hücreleri
   çalıştırın. Veri hesap gerektirmeden GitHub ve Hugging Face'ten iner.
3. Çıktılar Drive'da `kombin/results` ve `kombin/weights` altına kaydedilir. `results` klasörü bu repoda
   `ml/results/` olarak bulunur.
4. Eğitilmiş ağırlıklar `ml/weights/` altındadır. Demo: `cd ml && pip install -r requirements.txt && python demo_gradio.py`
   (http://localhost:7860). Servis: `uvicorn app.main:app --port 8000` (ayrıntı `ml/README.md`).

## 9. Yapay Zekâ Aracı Kullanım Beyanı

Bu projede kod yazımında Anthropic'in Claude yapay zekâ asistanından (Claude Code) yardım alınmıştır. Claude;
veri hazırlama, model, eğitim, servis ve Gradio demosu kodlarının (`ml/`) yazılmasında, hata ayıklanmasında ve
düzenlenmesinde kullanılmıştır. İsteklerin belirlenmesi, kodun çalıştırılması ve denenmesi ekip tarafından
yapılmıştır. Rapordaki ölçümler `ml/results/` altındaki eğitim çıktılarından alınmıştır.

## Kaynaklar

* Han, X., Wu, Z., Jiang, Y.-G., Davis, L. S. (2017). Learning Fashion Compatibility with Bidirectional LSTMs. ACM Multimedia. arXiv:1707.05691
* Veit, A., Kovacs, B., Bell, S., McAuley, J., Bala, K., Belongie, S. (2015). Learning Visual Clothing Style with Heterogeneous Dyadic Co-occurrences. ICCV.
* Vasileva, M. I., Plummer, B. A., Dusad, K., Rajpal, S., Kumar, R., Forsyth, D. (2018). Learning Type-Aware Embeddings for Fashion Compatibility. ECCV. arXiv:1803.09196
* Cucurull, G., Taslakian, P., Vazquez, D. (2019). Context-Aware Visual Compatibility Prediction. CVPR. arXiv:1902.03646
* Tan, M., Le, Q. V. (2019). EfficientNet: Rethinking Model Scaling for Convolutional Neural Networks. ICML. arXiv:1905.11946
* Chen, L.-C., Papandreou, G., Schroff, F., Adam, H. (2017). Rethinking Atrous Convolution for Semantic Image Segmentation (DeepLabV3). arXiv:1706.05587
* Pantone Color of the Year 2026: Cloud Dancer (PANTONE 11-4201); 2027: Aqua Splash (PANTONE 14-4812).
* Veri: github.com/xthan/polyvore-dataset (Apache-2.0); huggingface.co/datasets/Marqo/polyvore (Apache-2.0).
