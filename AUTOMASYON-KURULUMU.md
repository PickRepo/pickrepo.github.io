# PickRepo otomatik yayın — tek seferlik kurulum

Bu paket yüklendikten sonra GitHub Actions, her gün yaklaşık 10:15 (Türkiye saati) civarında:

1. GitHub’daki proje listelerini yeniler.
2. Her deponun GitHub sayfasındaki proje sahibinin seçtiği sosyal önizleme görselini arar; yoksa README’ye, ardından repo dosyalarına bakar.
3. Bu kaynakların hiçbirinde kullanılabilir gerçek görsel bulamazsa temsili illüstrasyon gösterir.
4. Görselleri yerel olarak indirip iki WebP atlas dosyasında toplar; GIF/SVG gibi özel türleri ayrı tutar. Böylece `site/` dosya sayısı web arayüzünden yüklenebilir düzeyde kalır. Ardından statik siteyi yeniden oluşturur ve GitHub Pages’e yayımlar.

Bundan sonra günlük liste ve görsel yenilemesi için sizin komut çalıştırmanız gerekmez. Yayımlama statik dosyalardır; web sunucusu, hesap, AI, veritabanı veya ücretli hizmet eklenmez.

## İlk kurulum

1. ZIP dosyasını bilgisayarınıza indirin ve içeriğini bir klasöre çıkarın.
2. GitHub’da `PickRepo/pickrepo.github.io` deposunu açın. `main` dalında **Add file → Upload files** seçin; çıkardığınız klasörlerdeki dosya ve klasörleri depo köküne sürükleyin. `.github/workflows/pages.yml` dosyasının da yüklendiğini kontrol edin. Ardından değişiklikleri **Commit changes** ile kaydedin.
3. Depoda **Settings → Pages → Build and deployment → Source** bölümünde **GitHub Actions** seçin.
4. **Actions** sekmesini açın. **Refresh and publish PickRepo** iş akışını seçin. İlk yüklemeden önce çalıştırılmışsa ve hata verdiyse, Pages kaynağını değiştirdikten sonra **Run workflow** ile bir kez daha başlatın.

İş akışının ilk tamamlanması birkaç dakika sürebilir. Sonraki çalıştırmalar zamanlanmış şekilde otomatik yapılır. İsterseniz bir listeyi beklemeden yenilemek için Actions sekmesinden aynı iş akışını elle de çalıştırabilirsiniz.

## Görseller hakkında

Görsel sırası şöyledir: GitHub repo sayfasında proje sahibinin ayarladığı özel sosyal önizleme (`og:image`), README’deki uygun görsel, ardından GitHub repo dosyalarındaki ekran görüntüsü veya demo. GitHub’ın otomatik ürettiği genel Open Graph kartı, projeye ait görsel sayılmaz ve kullanılmaz. Bulunan statik görseller iki yerel WebP atlasa paketlenir; GIF ve SVG dosyaları ayrı kalır. Karttaki kaynak bağlantısı GitHub sayfasına, README’ye veya ilgili dosyaya gider. Hiçbir kaynakta uygun gerçek görsel yoksa temsili illüstrasyon kalır. Ziyaretçinin tarayıcısı görsel almak için GitHub’a ya da başka bir üçüncü taraf sunucuya bağlanmaz.

Sponsor sunumu şu anda kapalıdır; ödeme/aktivasyon entegrasyonu henüz yoktur. Ana sayfada normal bir “Örnek proje” gösterilir ve sponsor alanı görünmez. İleride yalnızca ödeme manuel olarak doğrulandıktan sonra `site/data/sponsors.json` içinde `payment_verified: true` ve `featured` repo adı ayarlanır. Bu öne çıkarma organik keşif sıralamasını veya puanını değiştirmez.
