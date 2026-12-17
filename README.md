# TravelGo – Ülke Rehberi PWA

Web Tabanlı Mobil Programlama dersi TravelGo laboratuvar föyüne göre hazırlandı.

## Çalıştırma
1. Klasörü VS Code ile aç.
2. `index.html` dosyasını **Live Server** ile aç ya da terminalde:
   ```
   python -m http.server 8000
   ```
   sonra Chrome/Edge'de `http://localhost:8000` adresine git.
3. Dosyaya çift tıklayarak (file://) açma; PWA kurulumu ve Service Worker çalışmaz.
4. İlk açılışı internete bağlıyken yap.

## Klasör yapısı
```
TravelGo/
├── index.html
├── style.css
├── app.js
├── manifest.webmanifest
├── sw.js
├── vendor/bootstrap.min.css
└── icons/icon-192.png, icon-512.png
```

## Föyden tek fark: API adresi
Föydeki `https://www.apicountries.com/countries` adresi artık
`https://countries.dev/countries` adresine yönleniyor ve tarayıcıdan `fetch` ile
çağrıldığında CORS hatası veriyor (17 Aralık 2026'da denendi). Aynı veriyi
(250 kayıt, aynı alanlar) doğrudan veren `https://countries.dev/countries` adresi
`app.js` ve `sw.js` içindeki `API` sabitine yazıldı. Başka hiçbir kod değişmedi.

## Test listesi
- [ ] API ülkeleri listeliyor (250 kayıt).
- [ ] "Japonya" ve "Japan" araması aynı ülkeyi buluyor; bölge filtresi çalışıyor.
- [ ] DevTools → Application → Manifest ve Service Workers hatasız.
- [ ] Masaüstüne yükle düğmesi tarayıcı kurulum penceresini açıyor.
- [ ] Kurulan uygulama ayrı pencerede açılıyor.
- [ ] Network → Offline + normal yenilemede ülke verileri görünüyor.
- [ ] Mobil genişlikte yatay taşma yok.

## Teslim
ZIP klasörü + DevTools Manifest/Service Worker ekran görüntüsü + kurulan uygulamanın
ayrı pencere ekran görüntüsü.
