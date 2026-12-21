# karadenizmatbaa.com degisiklik gunlugu

Her degisiklik: eski → yeni + neden. En yeni en ustte. (Repoda .claude/ altinda; siteye cikmaz.)

## 21 Ara 2026

### 130gr Eko brosur fiyatlari (82 sayfa)
- 1GA6 625->700, 1GA5 1.050->1.100, 1GA4 1.600->1.750. Kural (Semih): 130gr, ayni boy 115gr uzerine A6/A7/A5 +100, A4 +200, A3 +300 TL.
- 130gr Pro: 1HA5 1.150->1.250, 1HA4 1.950->2.100 (Semih istedi).

## 18 Ara 2026

### KL kartvizit 360 -> 460 TL (82 sayfa)
- Semih 100 TL zam istedi.

### NK kartvizit olcusu 90x50 -> 82x52 mm (82 sayfa)
- Semih: gercek olcu 82x52 mm.

### Google Ads tiklama siniri 5 -> 8 TL
- 5 TL ile 1 gunde 17 gosterim, 0 tik. Onceki tiklar 6,5-10 TL arasiydi. Ilk 2 gunde 63 TL ile 7 tik, 2 WhatsApp, 1 is.

## 17 Ara 2026

### Kartvizit, magnet, etiket 50 TL ucuzladi (82 sayfa + Google reklami)
- Uc kategoride her satir 50 TL dustu (NK 400->350, MAG2 750->700, E 450->400; MAG3 ozel fiyat ve KL 360 ayni). Semih istedi.
- Google Ads tiklama siniri 10 TL -> 5 TL (ilk tiklar 8,57 TL geldi, pahali bulundu).

## 16 Ara 2026

### Google Ads arama kampanyasi yayinlandi
- Neden: Semih siteye musteri getirmek istedi. Ayrintilar `CLAUDE.md` Google Ads bolumunde.

### Kargo suresi duzeltildi (82 sayfa, llms.txt)
- "Ertesi gun kargo" -> "ortalama 2-3 is gununde kargoda"; giris ve meta metinlerinde yalniz "81 ile kargo". Neden: Semih gercek surenin 2-3 is gunu oldugunu soyledi, one cikarilmasin istedi.

## 15 Ara 2026

### Etiket fiyatlari, "KDV dahil" ifadesi, brosur notu (82 sayfa)
- **Etiket eski -> yeni:** E 340->450, 8x10CM-E 630->800, 10x17CM-E 1.210->1.500, EO 550->650, EA5 2.350->2.700, EA4 4.500->5.500, EA3 8.850->9.500.
- **"KDV dahil" her yerden kaldirildi** (urun basligi, fiyat penceresi, meta, SSS, il metinleri, llms.txt). Neden: Semih yeni fiyatlarin KDV haric oldugunu soyledi, ifade yanlisti.
- **Brosur penceresine not:** "Adet arttikca birim fiyat duser." (`categories` icinde `not:` alani; baska urune de eklenebilir).

### Magnet fiyatlari guncellendi (82 sayfa)
- **Eski -> Yeni:** MAG2 660->750, 10MAG2 6.500->7.000, MAG1 740->850, 10MAG1 7.000->8.000. MAG3 25 TL -> "Ozel fiyat" (musteriye ozel fiyat veriliyor).
- Fiyati rakam olmayan satirlarda (MAG3, FASON) dugme "Siparis" yerine "Fiyat al", WhatsApp mesaji "fiyat almak istiyorum".

### Kartvizit fiyatlari guncellendi (82 sayfa)
- **Eski -> Yeni (1.000 adet):** NK 245->400, NKA 255->430, MN 280->460, CYP 340->500, CYM 350->500, O-COK 440->570, S-COK 500->700, O-SEK 640->800, S-SEK 730->900, CYML 460->650.
- **Degismeyen (kullanici soylemedi):** KL 360, O-NKA 1.700, SEFFAF 4.000. Semih'e soruldu, boyle kalsin dedi.
- "Kartvizit 245 TL" gecen her yer 400 TL: title, meta, og/twitter, SSS, JSON-LD, kartvizit yazisi, iller.json, llms.txt.
- **Neden:** site fiyatlari eskiydi; musteriye farkli fiyat soyleniyordu. Reklam oncesi duzeltiliyor (sirada etiket ve magnet).

## 11 Kas 2026

### 81 il sayfasi yeni tasarim + SEO
- **Eski:** her il ana sayfanin eski kopyasi (~140 KB); ilce aciklamalari ve ile ozel SSS yalniz JavaScript icinde; her sayfada sahte adresli "Il Temsilciligi" LocalBusiness semasi; "ayni gun teslimat" iddialari.
- **Yeni:** `_araclar/il-sayfalari-uret.js` + `_araclar/iller.json` ile 81 sayfa yeni tasarimda. Statik HTML: "Il matbaa fiyatlari" (16 urun), "Il'de matbaa hizmeti" (giris + tum ilceler ve aciklamalari), ile ozel SSS, ayni bolgedeki iller (ic link), kirinti (Ana Sayfa > Il Matbaa). Buyuk 10 il icin ozel giris metni. Sema: Service + areaServed, FAQPage gorunen SSS ile ayni. Title/meta/canonical korundu. "Ayni gun teslimat" -> "ertesi gun kargo".
- **Ek:** /llms.txt (yapay zeka araclari icin fiyat ve iletisim ozeti), sitemap lastmod 2026-11-11.
- **Neden:** kullanici tum illerde "il matbaa" aramasinda ust sira istiyor. Arastirma: sahte sube adresi Google kuralina aykiri; sablon sayfa doorway riski -> ile ozel icerik statik ve gorunur yapildi.
- **Dogrulama:** 81 sayfa 320 ve 1440 px'de tasma yok, capa linkleri, 17 urun dugmesi, ilce bolumu; JSON-LD parse; tekrar id yok; konsol temiz.

### Ana sayfa yeni tasarim (yalniz index.html; 81 il sayfasi henuz eski)
- **Eski:** makine fotografli koyu giris ustunde cok yazi + 2 sira etiket; urunler iki kez (hizmet kartlari + fiyat kartlari), cok satanlar kaydirmali serit, rakip kotuleyen tablo, iki "neden biz" bolumu, 81 il etiket yigini, tek kapali SSS kutusu, yesil/pembe yuzen dugmeler, Font Awesome (~250 KB), urun ve SSS metni yalniz JS ile ciziliyordu.
- **Yeni:** sade, iOS tarzi. Giris: lacivert + ofset makine fotografi (Unsplash, ticari serbest), H1 "Karadeniz Matbaa", 2 satir slogan, tek WhatsApp dugmesi. 16 urun fiyatli liste (telefonda tek sutun, PC 2 sutun), dokununca alttan acilan fiyat penceresi (varyant + Siparis + rehber yazisi). Fason ayri satir. SSS (12, details). Kisa Hakkimizda. Iletisim (banka bilgisi katli). 81 il alt bilgide (telefonda katli). Sag altta Instagram dugmesi. Tek font Inter (en fazla 700), lacivert + turuncu (#c0520a dugme).
- **Teknik:** urun listesi ve SSS statik HTML (Google gorur); fiyat degisince `node _araclar/listeleri-uret.js`. Font Awesome yerine SVG ikonlar. Urun gorselleri `img/urun/` (WebP 640 + 160). Sayfa 142 KB -> ~88 KB HTML.
- **Korunan:** title, meta, canonical, 5 JSON-LD, URL'ler, GA + whatsapp_tikla sayaci, fiyatlar, 81 il linki. Eski kok gorseller (kartvizit.webp vb.) silinmedi: il sayfalari ve JSON-LD kullaniyor.
- **Neden:** kullanici "PC'de daginik, markaya yakismiyor; sade, kolay, hizli, once mobil" istedi. 4 denetci (iOS tasarim, kod, SEO) + STOP82 onerileri; kullanici telefonda onayladi.
- **Dogrulama:** 320-1440 px 7 genislik, yazi %100 ve %130: tasma yok, dokunma alanlari >=44px (telefon); 17 urun penceresi, menu, KVKK/Gizlilik, capa linkleri, gorseller, konsol temiz; JSON-LD parse, JS `node --check`.

## 29 Eki 2026

### Instagram adresi (82 sayfa)
- **Eski:** https://www.instagram.com/toramanmatbaa (sag alttaki Instagram dugmesi + JSON-LD sameAs).
- **Yeni:** https://www.instagram.com/uzman.reklamm/
- **Neden:** kullanici istedi. Eski adres kalmadi (sayfa basina 2 yer, 164 degisiklik).

## 26 Eki 2026

### WhatsApp / telefon tiklama sayaci (82 sayfa)
- **Eski:** yalniz Google Analytics (G-ZLY5H5JPKR) ziyaretci sayiyordu; WhatsApp'a basan sayilmiyordu.
- **Yeni:** GA kodunun altina tek bir tiklama dinleyicisi eklendi. wa.me linki -> olay `whatsapp_tikla`, tel: linki -> `telefon_tikla`; parametreler: `sayfa` (hangi sayfa), `mesaj` (WhatsApp mesaj metni, orn. urun adi). Gorunum degismedi.
- **Nerede bakilir:** Analytics > Raporlar > Etkinlikler (gercek zamanli icin Gercek zamanli). Ozel parametreleri (sayfa, mesaj) raporda gormek icin Analytics'te ozel tanim gerekir (henuz yapilmadi). Analytics hesabinin kimde oldugu belirsiz (abi hesabi olabilir; kullanici Semih).
- **Dogrulama:** 82 dosyada 9'ar satir eklendi, baska degisiklik yok.

## 23 Eki 2026

### Etiket fiyatlari +50 TL, EA5/EA4/EA3 +100 TL (82 sayfa)
- **Eski -> Yeni (1.000 adet):** E 290->340, 8x10CM-E 580->630, 10x17CM-E 1.160->1.210, EO 500->550 (+50). EA5 2.250->2.350, EA4 4.400->4.500, EA3 8.750->8.850 (+100).
- Kart fiyati 290->340 TL; acilan etiket yazisi "E modeli ... 290 TL" -> 340 TL.
- **Dogrulama:** 82 dosyada 9'ar satir degisti (7 varyant + kart + yazi).

### 10.000 adet magnet fiyatlari (82 sayfa)
- **Eski -> Yeni:** 10MAG2 6.050->6.500, 10MAG1 6.550->7.000 (kullanici: ilk 6.000/6.500 fiyatina +500; onceki +50 zam bunun icinde eridi).
- **Dogrulama:** 82 dosyada 2'ser satir degisti.

### Magnet fiyatlari +50 TL, MAG3 21->25 TL (82 sayfa)
- **Eski -> Yeni:** MAG2 610->660, 10MAG2 6.000->6.050, MAG1 690->740, 10MAG1 6.500->6.550. MAG3 (1 cm kare) 21->25 TL (kullanici ozel istedi, +50 degil).
- Kart fiyati 610->660 TL; acilan magnet yazisi "MAG2 modeli 1.000 adet icin 610 TL" -> 660 TL.
- **Dogrulama:** 82 dosyada 7'ser satir degisti, kalan 610/21 TL yok.

### Kartvizit fiyatlari +50 TL (82 sayfa)
- **Eski -> Yeni (1.000 adet):** NK 195->245, NKA 205->255, MN 230->280, CYP 290->340, CYM 300->350, KL 310->360, O-COK 390->440, S-COK 450->500, O-SEK 590->640, S-SEK 680->730, O-NKA 1.650->1.700, CYML 410->460, SEFFAF 3.950->4.000.
- "Kartvizit 195 TL" gecen her yer 245 TL oldu: title/meta/og/twitter aciklamalari, hero yazisi, SSS (gorunen + JSON-LD), kartvizit yazisi, JSON-LD Product price "245".
- **Neden:** kullanici zam geldi, tum kartvizitlere +50 TL istedi.
- **Dogrulama:** 82 dosyada kalan "195" yok; 13 varyant + kart fiyati degisti.
- **Not:** Search Console baslangic olcumunde basliklar "Kartvizit 195 TL" idi; fiyat degisimi kiyasi etkileyebilir.

### Brosur fiyatlari +200 TL (82 sayfa)
- **Eski -> Yeni (1.000 adet, 2.000 adet olan tek yon dahil):** 1CA6 400->600, 1CA7 600->800, 1CA5 800->1.000, 1CA4 1.350->1.550, 1CA3 2.700->2.900, 1GA6 425->625, 1GA5 850->1.050, 1GA4 1.400->1.600, 1HA5 950->1.150, 1HA4 1.750->1.950, 2TA6 425->625, 2TA5 850->1.050, 2TA4 1.450->1.650.
- Kart fiyati (A6) 400->600 TL; acilan yazi "sadece 400 TL" -> "sadece 600 TL".
- **Neden:** kullanici zam geldi, tum brosurlere +200 TL istedi.
- **Dogrulama:** 82 dosyada 15'er satir (13 varyant + kart + yazi) degisti, baska yer degismedi.

### Brosur karti ve acilan yazi A5 -> A6 (82 sayfa)
- **Eski:** "Cok Satanlar" brosur kartinda "A5, 115gr..." ve 800 TL, ama etiket 1CA6 idi (celiski). Acilan brosur yazisinda "A5 115gr Eko Cift Yon brosurumuz 1.000 adet icin sadece 800 TL".
- **Yeni:** kart "A6, 115gr. Kuse, Cift Yon Parlak", ebat 90x135mm, 400 TL / 1.000 Adet. Acilan yazi "A6 115gr Eko Cift Yon brosurumuz 1.000 adet icin sadece 400 TL".
- **Neden:** kullanici A6 istedi. Fiyat listesinde 1CA6 (A6) = 400 TL, 800 TL A5'in fiyatiydi; A6 yazip 800 birakmak yanlis fiyat olurdu.
- **Dogrulama:** 82 dosyada 2'ser satir degisti, kalan "A5 ... broşürümüz" yok, BOM/satir sonlari korundu.

## 12 Eki 2026

### Laptop icin proje notu
- `.claude/CLAUDE.md` (proje notu) ve `.claude/degisiklik-gunlugu.md` repoya eklendi; baska bilgisayarda klonlayinca Claude kendiliginden okur. `.claude` yayina cikmaz (Pages nokta ile baslayan klasorleri atlar). Eski oturum alintilari yalniz ilk bilgisayarda `_claude-notlari/` altinda kaldi (public repoya konmadi).

## 8 Eki 2026

### Ana sayfa marka adi duzeni (commit 6feeb63)
- **Eski:** her yerde "Karadeniz Toraman Matbaa" (30 Tem 2026'dan beri; il sayfalari "Karadeniz Matbaa").
- **Yeni:** "Karadeniz Matbaa" bolunmeden onde, Toraman arkasinda.
  - title / og:title: `Karadeniz Matbaa | Toraman Matbaa Güvencesiyle Dijital Matbaa – Fiyatı Gör, WhatsApp'tan Yaz`; twitter:title `Karadeniz Matbaa | Toraman Matbaa Güvencesiyle Dijital Matbaa`
  - logo: Karadeniz Matbaa + kucuk "Toraman Matbaa güvencesiyle"; H1 ayni + alt satir "Toraman Matbaa & Uzman Reklam güvencesiyle" (yeni CSS `.logo-by`, `.hero-by`)
  - JSON-LD Organization/LocalBusiness/WebSite: name "Karadeniz Matbaa", alternateName "Karadeniz Toraman Matbaa"; Product brand "Karadeniz Matbaa"
  - govde metinleri, SSS, tablo, alt: "Karadeniz Matbaa"; © satiri ve KVKK metni tam ad "Karadeniz Toraman Matbaa"
  - `site.webmanifest`: name "Karadeniz Matbaa", description "Karadeniz Matbaa - Toraman Matbaa Güvencesiyle Profesyonel Baskı Çözümleri"
- **Neden:** kullanici ana sayfada Toraman gostermek zorunda ama "karadeniz matbaa" aramasi (en cok tiklama getiren sorgu) bozulmasin; il sayfalariyla ad tutarsizligi bitsin. Il sayfalarina dokunulmadi.
- **Dogrulama:** masaustu + 375px mobil ekran goruntusu, JSON-LD parse, inline JS `node --check`, 82 sayfa link/gorsel/canonical taramasi, canlida title + logo-by + hero-by + manifest goruldu.
- **Olcum:** ~5 Kas 2026 ve ~8 Oca 2027 Search Console karsilastirmasi (rakamlar memory `project_karadenizmatbaa_marka_seo`).

### Telefon degisikligi (commit 2d76153)
- **Eski:** 0 501 667 57 55 (`905016675755`) 82 sayfada; 80 il sayfasinin JSON-LD telephone'u yanlislikla `+905322204649` (samsuntabela'nin numarasi).
- **Yeni:** 0 532 139 46 59 (`905321394659`, `+905321394659`) hepsinde; JSON-LD telephone da yeni numara.
- **Bilerek kalan:** "samsuntabela.tr | 0532 220 46 49" (alt bolumde, diger isletmenin kendi numarasi).
- **Dogrulama:** eski numara 0 kalan; canli ana sayfa + Adana sayfasinda yeni numara goruldu.

### Notlarin toplanmasi
- stop82 hafizasindaki karadeniz notu `Claude projects\...karadenizmatbaa\memory` altina tasindi (stop82'den silindi); "commit'e claude yazma" kurali kopyalandi.
- Eski oturumlardan karadeniz konusma parcalari `eski-oturumlardan-alintilar.md` olarak cikarildi (kaynak oturumlar stop82 klasorunde duruyor, tasinmadi: karisik icerik + biri acik).
