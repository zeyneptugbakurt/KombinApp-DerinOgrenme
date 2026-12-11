# Kombin Uyum Analizi

Derin Öğrenme dönem projesi: kombin fotoğrafından 1-5 arası uyum puanı veren, renk, desen ve trend
farkındalıklı bir CNN (EfficientNet-B0 + yardımcı özellik vektörü). Model, aynı ekibin Mobil Programlama
dersi için yazdığı Flutter uygulamasında da kullanılıyor.

Ekip: Zeynep Tuğba Kurt (24120205005), Rüya Taştan (24120205010).

## Teslim dosyaları

| Dosya | İçerik |
|---|---|
| [docs/derin-ogrenme/Teknik_Rapor.pdf](docs/derin-ogrenme/Teknik_Rapor.pdf) ([md](docs/derin-ogrenme/Teknik_Rapor.md)) | Teknik rapor |
| [docs/derin-ogrenme/Kombin_Uyum_Analizi_Sunum.pdf](docs/derin-ogrenme/Kombin_Uyum_Analizi_Sunum.pdf) | Sunum (10 slayt) |
| [ml/notebooks/kombin_colab.ipynb](ml/notebooks/kombin_colab.ipynb) | Colab eğitim defteri |
| [ml/results/](ml/results/) | Eğitim sonuçları ve grafikler |

## Klasörler

```
ml/        Model, eğitim kodu, FastAPI servisi, Gradio demo  (kurulum: ml/README.md)
mobile/    Flutter uygulaması ve Firestore şeması            (kurulum: mobile/README.md)
firebase/  Firestore kuralları ve indeksler
tools/     Test verisi yükleme/silme scriptleri
docs/      Rapor ve sunum
```
