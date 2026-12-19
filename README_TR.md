# RotaTR Android • 0.2.0

Bu sürüm, önceki boş harita iskeletinden gerçek bir Türkiye çevrimdışı harita görüntüleyicisine geçiştir.

## Bu sürümde bulunanlar
- Android uygulama arayüzü.
- GPS son konumunu alıp harita merkezini konuma taşıma.
- İlk kurulumda Türkiye Mapsforge harita arşivini indirme.
- ZIP arşivinden `.map` dosyasını uygulamanın özel depolama alanına çıkarma.
- Mapsforge ile yerel haritayı internet olmadan görüntüleme.
- İndirme ilerlemesini yüzde olarak gösterme.

## İlk harita indirmesi
Uygulama ilk açıldığında **Türkiye haritasını indir** düğmesine bas. Kaynak dosya yaklaşık 420 MB olarak listelenmektedir; cihazda ZIP ve çıkarılmış harita aynı anda bulunacağı için geçici olarak daha fazla boş alan gerekir. Wi-Fi kullanılması önerilir.

Harita kaynağı:
https://data.bbbike.org/osm/mapsforge/region/europe/turkey/turkey.osm.mapsforge-osm.zip

Veri: © OpenStreetMap contributors. OSM verileri ODbL lisanslıdır. Harita ekranında OpenStreetMap katkıcılarına atıf gösterilir.

## Henüz tamamlanmayanlar
Bu sürüm **tam navigasyon uygulaması değildir**:
- Çevrimdışı adres/mahalle/sokak arama dizini yok.
- Çevrimdışı yaya rota motoru ve Türkiye rota grafiği henüz entegre değil.
- Rota çizimi, dönüş talimatları, sesli yönlendirme ve rota dışına çıkınca yeniden hesaplama henüz yok.
- GPS düğmesi son bilinen konumu merkeze alır; sürekli canlı konum takibi ve harita üzerinde konum işareti sonraki adımdır.

Harita verisi ile rota verisi farklı paketlerdir. Sadece harita dosyası indirmek çevrimdışı yol tarifi sağlamaz.

## Derleme
- Android Studio, JDK 17 ve Android SDK 35 gerekir.
- Projeyi Android Studio'da açıp Gradle senkronizasyonunu tamamla.
- Build > Build APK(s) ile debug APK oluştur.

Bu çalışma alanında Android SDK/Gradle derleme ortamı bulunmadığı için APK derlenmiş değildir. Kaynak kodu derlenebilir proje olarak teslim edilmiştir; gerçek cihazda test edilmesi gerekir.


## Sadece telefonla APK oluşturma (GitHub Actions)

Bu projede GitHub Actions iş akışı hazırdır. Android Studio kurmadan, derlemeyi GitHub'ın bulut bilgisayarında yaptırabilirsin.

1. ZIP dosyasını telefona indir ve dosya yöneticisinden çıkar.
2. GitHub'da yeni, boş bir repository oluştur. Örneğin adı `RotaTR` olsun.
3. Çıkardığın klasörün **içindeki dosya ve klasörleri** repository'ye yükle. `app`, `.github`, `build.gradle.kts`, `settings.gradle.kts`, `gradle.properties` ve `README_TR.md` aynı ana seviyede görünmeli. ZIP dosyasının kendisini yüklemek yeterli değildir.
4. GitHub repository sayfasında **Actions** sekmesine gir. `RotaTR Android APK` iş akışını seç.
5. **Run workflow** düğmesine bas. İlk yüklemede `main` dalına dosyaları gönderdiğinde de otomatik derleme başlar.
6. İşlem tamamlanınca başarılı çalıştırmayı aç. Sayfanın altındaki **Artifacts** bölümünden `RotaTR-debug-apk` dosyasını indir.
7. İnen ZIP'i telefonda çıkar. İçindeki `app-debug.apk` dosyasına dokunarak kur.

Notlar:
- Derleme GitHub sunucularında yapılır; telefonda Android Studio gerekmez.
- Bu iş akışı APK üretmeyi dener. Proje bu teslimatta Android SDK ile derlenip doğrulanmış değildir; derleme hatası çıkarsa Actions sayfasındaki hata günlüğüne göre kaynak kodu düzeltmek gerekir.
- Android, APK kurulumu sırasında tarayıcıya veya dosya yöneticisine bu kaynaktan uygulama yükleme izni isteyebilir. Yalnızca kendi oluşturduğun APK'yı kur.
- Bu APK debug sürümüdür, Play Store yayını için imzalı release paketi değildir.

