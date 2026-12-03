# PickRepo

Bağımsız, ücretsiz GitHub projesi keşif sitesi. [GitHub Pages](https://pages.github.com/) üzerinden statik olarak yayımlanır.

## Neler içerir

- **Keşfet** — Yükselenler, Popüler, Erken keşif ve kaynaklı rehber listeleri; ad/açıklama/konu arama, dil ve konu filtreleri, farklı sıralamalar.
- **Kişiselleştirilebilir keşif puanı** — Arama uyumu, son güncelleme, yıldız/fork topluluğu, proje yaşı ve GitHub bilgilerinin doluluğu ağırlıklandırılır. Puan tarayıcıda hesaplanır; kalite veya güvenlik garantisi değildir.
- **Görseller** — Önce GitHub repo sayfasındaki proje sahibinin seçtiği özel sosyal önizleme aranır; sonra README ve repo dosyaları taranır. Gerçek görsel bulunursa yerel olarak indirilir; uygun görsel yoksa temsili illüstrasyon gösterilir.
- **Türkçe/İngilizce arayüz** — Tarayıcı diline göre açılır ve kullanıcı elle değiştirebilir. Repo açıklaması kaynağın özgün dilinde etiketlenir; doğrulanmış iki dilli özet yalnızca rehber içeriği bulunan projelerde gösterilir.
- **Rehberler** — Seçilmiş projeler için "Nedir? · Ne işe yarar? · Nasıl kullanılır?" rehberleri. Her rehberin altına resmî kaynak bağlantılarının eklenmesi yapılmıştır.
- **Sponsor** — Şu anda ücretli sponsor etkin değil; ödeme ve aktivasyon akışı henüz kurulmadı.

## Siteyi yenileme

`site/data/catalog.json` ve `site/data/guides.json` dosyaları site içeriğidir.

Catalog'u GitHub API üzerinden yeniden oluşturmak için:

```bash
python scripts/update-catalog.py
```

Gerektirenler: Python 3 ve görselleri az sayıda atlas dosyasına paketlemek için Pillow (`python -m pip install Pillow`). İsteğe bağlı `GITHUB_TOKEN` katalog ve repo dosya ağacı isteklerinde oran sınırını artırır. GitHub Actions iş akışı Pillow’ı kurar ve belirteci otomatik sağlar.

Görsel eşlemesini yenileyip siteyi üretmek için:

```bash
python scripts/prepare-repo-media.py
python scripts/build-site.py
```

Görsel hazırlama sırası: GitHub sayfasındaki proje sahibinin ayarladığı özel sosyal önizleme (`og:image`), README görseli, ardından repo dosyalarındaki görseller. GitHub’ın otomatik oluşturduğu genel Open Graph kartları proje görseli sayılmaz. Statik görseller iki optimize WebP atlasına paketlenir; GIF ve SVG gibi dosyalar gerektiğinde ayrı kalır. Böylece `site/` içindeki dosya sayısı GitHub’ın web yükleme sınırının altında tutulur. Görseller yerel kopya olarak saklanır; ziyaretçinin tarayıcısı GitHub’a görsel isteği göndermez. Hiçbir kaynakta uygun görsel yoksa açıkça “temsili illüstrasyon” etiketi gösterilir.

Site klasörü `site/` içindir. `.github/workflows/pages.yml` dosyası GitHub Actions üzerinden yayımlar; listeleri, repo görsellerini ve siteyi her gün otomatik yeniler. İlk kurulumda depo ayarlarında **Settings → Pages → Source → GitHub Actions** seçilmelidir. Kullanıcı adımları `AUTOMASYON-KURULUMU.md` içindedir.

## Notlar

- Bu site sunucu tarafı veritabanı, hesap sistemi, kaydetme veya e-posta işlemi içermiyor. Arama ve puan tercihleri yalnızca açık sekmede çalışır; sunucuya gönderilmez ve saklanmaz.
- Keşif puanı herkese açık repo metaverilerinin ağırlıklı sıralamasıdır; kod, güvenlik veya kalite değerlendirmesi değildir. Geçmiş yıldız sayıları saklanmadığı için haftalık yıldız artışı ölçülmez.
- Rehberler editörel seçimleridir; kurulumlar bu sitede denenmemiştir. Resmî belgeler kaynak bağlantılarında verilmiştir.
- Marka/logolar, yazılar ve estil bu projeye aittir; GitHub ile bağlantılı değildir.
