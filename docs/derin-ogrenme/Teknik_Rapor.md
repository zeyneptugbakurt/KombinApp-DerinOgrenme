# Kombin Fotoğrafından Uyum Puanı: Renk, Desen ve Trend Farkındalıklı CNN

**Derin Öğrenme Dersi · Dönem Projesi Teknik Raporu**

| Ad Soyad | Öğrenci No | Görev |
|---|---|---|
| Zeynep Tuğba Kurt | 24120205005 | Uyum puanı ve desen modelleri, veri hazırlama, deneyler, sunum |
| Rüya Taştan | 24120205010 | Mağaza eşleştirme, FastAPI servisi, gerçek fotoğraf etiketleme, mobil entegrasyon |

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

### 2.3 Eğitimde kullanılan veri (hızlı mod)

Colab'da süre kısıtı nedeniyle defterin **hızlı modu** çalıştırıldı.

| Küme | Görsel | Uyumlu | Uyumsuz |
|---|---|---|---|
| train | 1.600 | 800 | 800 |
| val | 600 | 300 | 300 |
| test | 600 | 300 | 300 |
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
  varsayımı gereksizdir (Han vd. kombine yapay bir sıra dayatmak zorunda kalmıştır). Yaklaşık 16 bin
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
| Kayıp | Smooth L1 (Huber) | Sınıf ağırlıklı çapraz entropi + etiket yumuşatma 0,1 |
| Optimizasyon | AdamW, ağırlık azaltma 1e-4 | AdamW, ağırlık azaltma 1e-4 |
| Öğrenme oranı | Baş 1e-3, ince ayar 1e-4 (kosinüs) | Baş 1e-3, ince ayar 1e-4 |
| Aşamalar | İlk 3 epoch omurga donuk, sonra ince ayar | İlk 2 epoch omurga donuk, sonra ince ayar |
| Epoch (tam / hızlı mod) | 12 / **3** | 10 / **3** |
| Batch | 32 | 64 |
| Erken durdurma | val MAE 4 epoch iyileşmezse | val makro F1 3 epoch iyileşmezse |
| Veri artırma | Rastgele kırpma, yatay çevirme, parlaklık/kontrast (ton değişmez) | Aynı |
| Donanım | Google Colab T4 GPU, karışık hassasiyet (AMP) | Aynı |
| Tohum | 42 | 42 |

**Önemli not (hızlı mod):** Puan modelinde donuk aşama 3 epoch, toplam eğitim de 3 epoch olduğu için ince
ayar aşamasına hiç geçilmedi. Bu nedenle D3 ve D4 deneyleri fiilen donuk omurgayla çalıştı. Desen modelinde
ise 3. epoch ince ayar epoch'udur.

### 4.5 Deneyler (ablasyon)

| Deney | Açıklama |
|---|---|
| D1 | Kural tabanlı, eğitimsiz: `1 + 4·(0,6·renk uyumu + 0,4·trend) − 0,5·desen çatışması` |
| D2 | EfficientNet-B0, omurga hep donuk, + yardımcı vektör |
| D3 | EfficientNet-B0, ince ayar planlı, sadece görsel (yardımcı vektör yok) |
| D4 | EfficientNet-B0, ince ayar planlı, + renk/trend/desen yardımcı vektörü |

## 5. Sonuçlar

### 5.1 Uyum puanı (Polyvore test kümesi, 600 görsel; Han testi, 6.877 kombin)

| Deney | MAE ↓ | Spearman ↑ | Doğruluk | F1 | AUC | Han AUC |
|---|---|---|---|---|---|---|
| D1 Kural tabanlı | 1,839 | 0,034 | 0,500 | 0,667 | 0,517 | 0,521 |
| D2 Donuk omurga + özellikler | 1,431 | 0,178 | 0,522 | 0,647 | 0,590 | 0,593 |
| D3 Sadece görsel (fiilen donuk) | 1,431 | 0,174 | 0,528 | 0,652 | 0,590 | 0,588 |
| D4 Görsel + özellikler (fiilen donuk) | 1,431 | 0,178 | 0,522 | 0,647 | 0,590 | 0,593 |

Doğruluk ve F1 için puan 2'nin üstündeyse "uyumlu" sayıldı. AUC eşikten bağımsızdır.

![Deney karşılaştırması](../../ml/results/figures/deney_karsilastirma.png)

**Yorum.**

* **Öğrenmenin katkısı açık:** D1 → D2 ile MAE 1,84 → 1,43, test AUC 0,52 → 0,59, Spearman 0,03 → 0,18.
  Kural tabanlı yöntem neredeyse rastgele (AUC 0,52); renk kuralları uyumlu ve uyumsuz kombinleri ayıramıyor
  (ortalama tahmin 4,16 ve 4,12).
* **D2 = D4:** Hızlı modda ince ayar aşamasına geçilmediği için D4, D2 ile aynı yapılandırmaya dönüştü ve
  aynı tohumla birebir aynı sonucu verdi.
* **Yardımcı özelliklerin katkısı (D3 → D4):** Han AUC 0,588 → 0,593. Bu kısa eğitimde anlamlı sayılamayacak
  kadar küçük.
* **Literatürle karşılaştırma:** Han vd. Bi-LSTM 0,90, Cucurull vd. 0,99. Bizim 0,59'umuz bu değerlerin
  oldukça altında. Nedenleri: (1) 3 epoch ve 1.600 eğitim görseli, (2) donuk omurga, (3) tek kolaj görüntüsü
  ile parça başına ayrı gömme yerine bütüncül tahmin, (4) aynı kategoriden üretilen daha zor negatifler.
  Tam eğitim (12 epoch, 16.000 görsel) defterde `HIZLI = False` ile tek tıkla çalışır.

**Kayıp eğrileri (D4).** Eğitim ve doğrulama kaybı birlikte düşüyor (train 1,014 → 0,954; val 0,986 → 0,952),
doğrulama AUC'si her epoch arttı (0,566 → 0,583 → 0,597). Aşırı öğrenme görülmüyor; model henüz yetersiz
öğrenmiş (underfitting) durumda ve daha uzun eğitimden fayda görecektir.

![D4 kayıp eğrileri](../../ml/results/d4_finetune_aux/loss.png)

### 5.2 Desen modeli (test, 1.124 görsel)

| Metrik | Değer |
|---|---|
| Doğruluk | **%69,8** (7 sınıfta şans düzeyi %14,3) |
| Makro F1 | **0,631** |

| Sınıf | F1 |
|---|---|
| çiçekli | 0,790 |
| çizgili | 0,786 |
| kareli | 0,741 |
| düz | 0,722 |
| hayvan deseni | 0,560 |
| puantiyeli | 0,509 |
| geometrik | 0,310 |

![Desen karışıklık matrisi](../../ml/results/pattern_effb0/confusion_test.png)
![Desen kayıp eğrisi](../../ml/results/pattern_effb0/loss.png)

Desen modeli, tek ince ayar epoch'uyla bile güçlü bir sonuç verdi. En zayıf sınıflar en az örneği olan
geometrik (33 test örneği) ve puantiyelidir. Karışmalar çoğunlukla düz ve geometrik sınıflarına doğrudur;
"geometrik" kelimesi ürün adlarında hem desen hem kesim için kullanıldığından etiketleri en gürültülü sınıftır.

### 5.3 Hata analizi

![En büyük hatalı test örnekleri](../../ml/results/figures/hata_analizi.png)

* **Sıkışmış tahminler:** Testte tahminler 1,3-4,0 aralığında ve ortalama 2,5 civarında; uyumlu kombinlerin
  ortalama tahmini 2,62, uyumsuzların 2,47. Model gerçek dağılımın (uyumsuz 1, uyumlu 3-5) iki ucunu
  öğrenemeden ortalamaya yakın, temkinli tahmin yapıyor. En büyük 8 hatanın 7'si, hedefi 4,6-5,0 olup
  1,5-2,1 tahmin edilen uyumlu kombinlerdir.
* **Veri gürültüsü:** Bazı Polyvore "kombinleri" sadece aksesuardan oluşuyor (ayakkabı + çanta) ya da bir
  ünlü fotoğrafı içeriyor. Bunlar kıyafet uyumu öğretmiyor.
* **Etiket gürültüsü:** Puan beğeni sayısından türetildiği için popülerliği de ölçer; az beğenili ama
  uyumlu kombinler düşük hedef alır.
* **Ters hata:** Tek büyük ters hata, aynı kategoriden parçalarla üretilmiş ama tamamı siyah tonlarında olan
  sahte bir kombine verilen 3,8'dir; tek renkli kombinler model için gerçekten uyumlu görünüyor.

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

Gerçek uygulama fotoğraflarında ölçüm için `training/export_app_ratings.py` kullanıcı puanlarını test
kümesine çevirir, `training/evaluate.py` aynı çıkarım hattını bu kümede ölçer. Şu an uygulamada yeterli
sayıda puanlanmış kombin olmadığı için bu ölçüm raporlanmadı.

## 7. Sınırlılıklar ve Gelecek Çalışmalar

**Sınırlılıklar**

* Kısa eğitim: 3 epoch, 1.600 eğitim görseli, puan modelinde ince ayar yapılmadı.
* Alan farkı: eğitim beyaz zeminli ürün kolajı, kullanıcı giyilmiş fotoğraf yüklüyor (segmentasyonla azaltıldı).
* Puan etiketi beğeniden türetildi; beğeni popülerliği de ölçer.
* Desen etiketleri ürün adından, gürültülü; az örnekli sınıflar zayıf.
* Polyvore kombinleri 2010'ların modası; trend listesi elle güncelleniyor.

**Gelecek çalışmalar**

* Tam eğitim (12 epoch, 8.000 train kombin) ve ince ayar aşamasının etkisinin ölçülmesi.
* Uygulamadan 30-50 gerçek fotoğrafın ekip tarafından puanlanması ve gerçek fotoğraf MAE'sinin raporlanması.
* DeepFashion2 ile kıyafet tespiti (YOLO) ve parça bazlı puanlama.
* Parçalar arası dikkat (Transformer) ile bütün kombin modellemesi.
* Kullanıcı geri bildirimiyle kişiselleştirilmiş ince ayar.

## 8. Tekrar Üretme

1. Colab'da `ml/notebooks/kombin_colab.ipynb` defterini açın, T4 GPU seçin.
2. İlk hücrede `HIZLI = True` (bu rapordaki sonuçlar) veya `HIZLI = False` (tam eğitim) seçin ve tüm hücreleri
   çalıştırın. Veri hesap gerektirmeden GitHub ve Hugging Face'ten iner.
3. Çıktılar Drive'da `kombin/results` ve `kombin/weights` altına kaydedilir. `results` klasörü bu repoda
   `ml/results/` olarak bulunur.
4. Servis: `ml/weights/` içine `outfit_scorer.pt` ve `pattern_classifier.pt` koyup
   `uvicorn app.main:app --port 8000` (ayrıntı `ml/README.md`).

## Kaynaklar

* Han, X., Wu, Z., Jiang, Y.-G., Davis, L. S. (2017). Learning Fashion Compatibility with Bidirectional LSTMs. ACM Multimedia. arXiv:1707.05691
* Veit, A., Kovacs, B., Bell, S., McAuley, J., Bala, K., Belongie, S. (2015). Learning Visual Clothing Style with Heterogeneous Dyadic Co-occurrences. ICCV.
* Vasileva, M. I., Plummer, B. A., Dusad, K., Rajpal, S., Kumar, R., Forsyth, D. (2018). Learning Type-Aware Embeddings for Fashion Compatibility. ECCV. arXiv:1803.09196
* Cucurull, G., Taslakian, P., Vazquez, D. (2019). Context-Aware Visual Compatibility Prediction. CVPR. arXiv:1902.03646
* Tan, M., Le, Q. V. (2019). EfficientNet: Rethinking Model Scaling for Convolutional Neural Networks. ICML. arXiv:1905.11946
* Chen, L.-C., Papandreou, G., Schroff, F., Adam, H. (2017). Rethinking Atrous Convolution for Semantic Image Segmentation (DeepLabV3). arXiv:1706.05587
* Pantone Color of the Year 2026: Cloud Dancer (PANTONE 11-4201); 2027: Aqua Splash (PANTONE 14-4812).
* Veri: github.com/xthan/polyvore-dataset (Apache-2.0); huggingface.co/datasets/Marqo/polyvore (Apache-2.0).
