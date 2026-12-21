# SC Studio — suleymanckr07.github.io

Süleyman Çakır'ın mobil uygulama ve web stüdyosu **SC Studio**'nun web sitesi (Google Play geliştirici adı: SC Mobile Studio). GitHub Pages ile yayınlanır: https://suleymanckr07.github.io

## Yapı

- `index.html` — ana sayfa (uygulamalar, hizmetler, hakkımda, iletişim)
- `daily-information.html`, `watched.html`, `football-team.html`, `confess.html`, `woo.html` — App Store / Google Play'deki uygulamaların sayfaları
- `kira-takip.html` — Android projesi, `tikir.html` — Tıkır web projesi (çok yakında)
- `blog.html`, `blog/` — blog yazıları
- `gizlilik-politikasi.html` — web sitesinin kendi gizlilik politikası
- `hizmetler.html`, `flutter-mobil-uygulama-gelistirme.html`, `web-sitesi-gelistirme.html`, `about.html`, `contact.html` — hizmet, hakkımda ve iletişim sayfaları
- `en/` — İngilizce sürüm (ana sayfa ve yayındaki uygulamalar)
- `*-privacy.html`, `privacy-policy.html`, `terms-of-service.html`, `child-safety.html` — uygulamaların politika sayfaları. App Store / Google Play kayıtları bu adreslere (ve aynı dosyaları sunan scmobilestudio.netlify.app adreslerine) bağlı: dosya adlarını değiştirmeyin.
- `assets/css/site.css`, `assets/js/site.js` — tüm sayfaların ortak stili ve küçük betikleri (framework yok)
- `assets/img/` — optimize edilmiş WebP görseller, paylaşım (Open Graph) görselleri ve simgeler
- `images/` — orijinal görseller (`data/other_apps.json` buradaki logoları kullanır)
- `sitemap.xml`, `robots.txt`, `site.webmanifest`, `404.html` — SEO ve PWA dosyaları
- `data/other_apps.json`, `iq_questions.json`, `app-ads.txt` — uygulamaların kullandığı dosyalar, olduğu gibi kalmalı

## Yeni uygulama eklerken

1. İkon ve ekran görüntülerini `assets/img/apps/` ve `assets/img/shots/<uygulama>/` altına WebP olarak ekleyin.
2. Var olan bir uygulama sayfasını kopyalayıp metinleri, mağaza bağlantılarını ve JSON-LD bilgisini güncelleyin.
3. Ana sayfadaki uygulama kartlarına ve `sitemap.xml`'e yeni sayfayı ekleyin.
