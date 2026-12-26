# karadenizmatbaa.com - Claude icin proje notu

Her oturumda oku. Tek dogru kaynak bu dosya; bilgi degisince eskisini sil, yenisini yaz. Gecmis degisiklikler: `.claude/degisiklik-gunlugu.md` (eski -> yeni + neden).

## Genel
- Site **karadenizmatbaa.com**: ana sayfa + 81 il sayfasi. Repo `github.com/lumoparfum/karadenizmatbaa` (PUBLIC: sifre/kisisel bilgi yazma).
- Yayin: GitHub Pages. **main'e push = 1-2 dk icinde canli.** Tasarim isleri once `tasarim` dalinda; kullanici "top sende" dediyse dogrulayip yayinla.
- Commit mesaji ASCII, **Co-Authored-By/Claude imzasi YOK**.
- Yalniz bu klasorde calis; samsuntabela.tr, stop82, mucash projelerine dokunma.
- Kullanici (Mucahit): kisa, sade Turkce; ara mesaj yok, sonda kisa rapor. Dogrulamadan "hazir" deme. Is bitince gecici dosya, ekran goruntusu, sunucu, tarayici kapat/sil.

## Sabit bilgiler
- Telefon/WhatsApp: **0532 139 46 59** (`wa.me/905321394659`). "samsuntabela.tr | 0532 220 46 49" baska isletmenin, dokunma.
- Marka: title/H1'de "Karadeniz Matbaa"; logo altinda kucuk "Toraman Matbaa guvencesiyle" (tum sayfalarda). JSON-LD `alternateName` Karadeniz Toraman Matbaa; tam ad yalniz © ve KVKK'da.
- Adresler: uretim Toraman Matbaa, Topkapi/Istanbul; Uzman Reklam, Bafra/Samsun. Illerde sube YOK; sahte adres/sube yazma.
- Kargo: siparis **ortalama 2-3 is gununde** kargoya verilir (Semih, 16 Ara 2026). "Ertesi gun" YAZMA, sureyi one cikarma.
- Fiyatlar **KDV haric** (Semih, 15 Ara 2026). Sitede "KDV dahil" YAZMA. Fiyatlari Semih guncelliyor; urun penceresindeki kucuk not `categories` icindeki `not:` alani.
- Gorsellerdeki "Organize Matbaa" logosu da bizim, sorun degil.
- `/xinwenzixun/87.html` 404'u Cin spam agindan, dokunma.

## Tasarim kurallari (11 Kas 2026, yayinda)
- Ilke: **sade, kolay, hizli; once mobil** (390 px), iOS kalitesi. Sablon gorunumu, kutu kutu kart, ikonlu kart, numarali sus yok.
- Tek font Inter (en fazla 700). Lacivert #0a1e3a; turuncu yalniz ana dugme (#c0520a, beyazla 4,7:1). Istisna: sag alttaki Instagram dugmesi Instagram renginde (kullanici istedi).
- Ikonlar sayfa basindaki SVG `<symbol>`ler (#i-wa, #i-tel, #i-mail, #i-ig, #i-chev); Font Awesome yok.
- Ana sayfa: giris (lacivert + makine fotografi, H1, 2 satir slogan, tek WhatsApp dugmesi) > urunler ve fiyatlar (16 urun liste + fason satiri; dokununca alttan fiyat penceresi) > SSS > Hakkimizda > Iletisim (banka bilgisi katli) > alt bilgi (81 il, telefonda katli).
- Il sayfasi: giris (kirinti, "Il Matbaa", ilce sayisi) > "Il matbaa fiyatlari" > "Il'de matbaa hizmeti" (giris metni + tum ilceler ve aciklamalari) > ile ozel SSS > ayni bolgedeki iller > iletisim > alt bilgi.
- Gorseller: `img/urun/<id>.webp` (640 + `-160` kucuk), `img/giris-makine.webp` (Unsplash, ticari serbest; kendi fotografi gelirse degistir), `img/makina-parkuru.webp`. Kokte yalniz ikonlar, `og-image.jpg`, `kartvizit.webp` (JSON-LD), `makinaparkuru.png` (il og:image).

## Uretim araclari (`_araclar/`, yayina cikmaz; Node: `C:/Program Files/nodejs`)
- **Fiyat degisince:** `index.html` icindeki `const categories` guncelle -> `node _araclar/listeleri-uret.js` (ana sayfa listesi + `/llms.txt`) -> `node _araclar/il-sayfalari-uret.js` (81 il). NK kartvizit fiyati degisirse ayrica: `iller.json` ve il sayfalarinin head bolumu (title, meta, JSON-LD `price`) eski kalir, toplu degistir.
- **Il sayfalarina elle dokunma.** Icerik `_araclar/iller.json` (ilceler, ilce aciklamalari, SSS, buyuk 10 il icin `giris`); tasarim ana sayfadan kopyalanir. Ana sayfa tasarimi degisince ureticiyi tekrar calistir.
- Ana sayfa SSS metni dogrudan `index.html`de. Ikon: `_araclar/ikon-uret.py`.
- Dosyalar CRLF, BOM'suz. `Set-Content` kullanma (Turkce bozar).
- Kontrol (her degisiklikte): JSON-LD parse, JS `node --check`, tekrar id, eksik gorsel/capa; 320-1440 px tasma ve 44 px dokunma; push sonrasi canlida 82 sayfa 200.

## SEO
- Korunur: title, meta, canonical, URL'ler, GA (`G-ZLY5H5JPKR`) + `whatsapp_tikla` sayaci.
- Sema: ana sayfa Organization/LocalBusiness/FAQPage/Product/WebSite; il sayfasi Service + areaServed, FAQPage (gorunen SSS ile ayni), Breadcrumb.
- `/llms.txt` yapay zeka araclari icin (otomatik). robots.txt herkese acik. Sitemap 82 URL.
- Search Console `sc-domain:karadenizmatbaa.com` ve Bing Webmaster: Playwright tarayicisinda Google hesabiyla girisli. Google'da gunluk ~10 "dizine eklenmesini iste" hakki.
- Google Isletme Profili: hesapta yalniz "Uzman Reklam Tabela" (Bafra, samsuntabela isi) var, ona dokunma.

## Olcum
- 11 Kas 2026 (son 28 gun): 60 tik, 2.660 gosterim, ort. konum 12,9; 81/82 sayfa dizinde. Il+matbaa konumlari: Denizli 9,6, Tekirdag 10,3, Sivas/Tokat 11, Konya 34, Antalya 42, Ankara 57, Adana 58, Gaziantep 64, Bursa/Mersin 73. "toraman matbaa" 918 gosterim / 1 tik.
- Kiyas: ~25 Kas ve ~11 Ara 2026. Dusus varsa nedenini bul, kullaniciya sade anlat.

## Google Ads (16 Ara 2026 yayinlandi)
- Hesap adi "Karadeniz Matbaa" (hesaptaki Uzman Reklam Ads hesabina dokunma). Kampanya: Arama, tum Turkiye, 115 TL/gun, TBM en fazla 8 TL (5 TL denendi: 17-18 Ara hic tik gelmedi), 17 sirali kelime, 27 negatif kelime, bitis 15 Oca 2027. AI Max, otomatik oneriler ve otomatik para yukleme KAPALI kalsin.
- Odeme: 500 TL on odeme, havale; 1 gunde gecti (Google 3-10 gun diyor). Yeni para yalniz Semih/Mucahit onayiyla.
- Olcum: GA4 `whatsapp_tikla` donusum olarak bagli.
- Reklam metninde fiyat yaziyor: **kartvizit 350, etiket 400, brosur 600, magnet 700 TL + KDV. Sitede bu fiyatlar degisirse reklami da guncelle.**
- Odemeler: 16 Ara 500 TL, 23 Ara 1.000 TL (havale, 1 gunde gecti). Ilk 500 TL: 5 gunde 67 tik, 21 WhatsApp. 24 Ara: bakiye 895 TL, reklam yeniden yayinda.
- Butce kurallari (Araclar > Toplu islemler > Kurallar): Cumartesi 00:00 gunluk 300 TL, Pazartesi 00:00 gunluk 115 TL. Cuma Semih "bosum" derse elle 300 yap (Pazartesi kurali 115'e dondurur).
- Rakip "turmatsan" aramasini negatife EKLEME: Semih ondan ucuz satiyor, o aramadan musteri gelebilir.
- **Reklamveren dogrulamasi 19 Oca 2027'ye kadar sart, yoksa hesap durur.** Remzi kendi kimligiyle yapacak (Yonetici > Politika > Hesap): kurulus sorulari, belge yukleme, AB siyasi reklam sorusu (Hayir). Inceleme 1-10 gun.
- Siradaki: arama terimlerine bak, bosa giden kelimeyi kapat.

## Siradaki isler
1. Karadeniz Matbaa icin Topkapi adresiyle Google Isletme Profili + musteri yorumlari (kullanici dogrulamasi gerekir; en buyuk eksik).
2. 16 urun icin ayri sayfa (ornek /kartvizit-baski), il sayfalarindan link.
3. Kullanicidan gercek makine/is fotograflari gelirse giris ve urun gorsellerini degistir.
