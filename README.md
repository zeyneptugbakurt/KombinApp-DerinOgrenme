# Kombin

Kullanıcıların kombinlerini paylaştığı, başkalarının kombinlerini buçuklu 5 yıldızla
puanlayıp kaydettiği ve yorum yaptığı bir Flutter uygulaması. Yapay zekâ servisi (CNN) kombinin
uyumunu 1-5 arası puanlar; renk paletini, renk uyumunu, deseni ve trend uyumunu açıklar.

Mobil Programlama + Derin Öğrenme ortak projesi. Ekip: Zeynep Tuğba Kurt, Rüya Taştan.

**Derin Öğrenme dersi teslimi**

| Ne | Nerede |
|---|---|
| Teknik rapor ve sunum | [`docs/derin-ogrenme/`](docs/derin-ogrenme/) |
| Model, eğitim ve servis kodu | [`ml/`](ml/) |
| Colab eğitim defteri | [`ml/notebooks/kombin_colab.ipynb`](ml/notebooks/kombin_colab.ipynb) |
| Deney sonuçları ve grafikler | [`ml/results/`](ml/results/) |
| Canlı demo | `cd ml && pip install -r requirements.txt && python demo_gradio.py` |

- Veri şeması: [`firebase/SCHEMA.md`](firebase/SCHEMA.md)
- Mobil kurulum: [`mobile/README.md`](mobile/README.md)
- ML servisi: [`ml/README.md`](ml/README.md)

**Uygulamanın özellikleri:** kullanıcı adıyla giriş, kombin yükleme (parça, mağaza, link),
akış (Keşfet / Takip) ve arama, buçuklu 5 yıldız puan, yorum + yoruma yanıt + yorum beğenme,
kaydetme ve koleksiyonlar (oluşturma / silme), profil fotoğrafı ve biyografi, takip etme ve
takipçi / takip listeleri, mesajlaşma (arkadaşa kombin gönderme, özelden parça linki sorma),
kombin paylaşma ve AI analizi (uyum puanı, renk paleti, renk ve trend uyumu). Arayüz soft
pembe/sarı, cam (glass) görünümlü bir temadır.

**Yeni bir bilgisayarda çalıştırmak için:** [`KURULUM.md`](KURULUM.md)
(Mac: `kurulum_mac.command` + `baslat_mac.command`, Windows: `kurulum_windows.bat` + `baslat_windows.bat`)

```
mobile/    Flutter uygulaması (lib/ klasörü)
ml/        FastAPI servisi, PyTorch modelleri, eğitim kodları
firebase/  Firestore kuralları ve indeksler
tools/     Test verisi yükleme/silme scriptleri
docs/      Teknik rapor ve sunum
```
