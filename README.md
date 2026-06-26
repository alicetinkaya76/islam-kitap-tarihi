# İslam Dünyasında Kitabın Tarihi — İnteraktif

Johannes Pedersen'in klasik eseri **"İslam Dünyasında Kitabın Tarihi"** (*Den Arabiske Bog*, 1946) temel alınarak hazırlanmış, tek dosyalık interaktif bir web deneyimi. Sözden yazıya, parşömenden matbaaya bir medeniyetin kitap sevgisini; haritalar, grafikler ve etkileşimli şemalarla anlatır.

## 🔗 Canlı site

GitHub Pages açtıktan sonra: `https://<kullanıcı-adınız>.github.io/kitabin-tarihi/`

> Suluboya haritalar ve Fenike/Aramî harfleri ancak site gerçek bir tarayıcıda açıldığında tam görünür — dolayısıyla canlı sürüm, sohbet önizlemesinden çok daha zengindir.

## ✨ İçindekiler

- **Dijital tezhip estetiği:** koyu "vitrin" teması (altın yaprak + lapis) ve tek tıkla parşömen modu
- Animasyonlu hatim yıldızı, tezhipli sinitial harfler, kaydırmaya duyarlı geçişler
- **Her bölümden sonra etkileşimli bir modül:**
  - I — Harflerin Evrimi (Fenike → doğuda Arap, batıda Yunan-Latin kolu, gerçek tarihî glifler)
  - II — Gökten Yere (Kur'an'ın iniş katmanları + halku'l-Kur'an tartışması)
  - III — İsnad Zinciri (semâ, kırâat, icâzet, münâvele)
  - IV — Rakamlarla Üretkenlik (grafikler)
  - V — Kağıdın Serüveni (gerçek Leaflet suluboya haritası + adımlayıcı imalathane)
  - VI — Dört Kalem (Arapça hat fontlarıyla Kûfî/Nesih/Sülüs/Mağribî + İbn Mukle ölçüsü)
  - VII — Minyatürün Okulları
  - VIII — Bir Cildin Anatomisi (etkileşimli cilt şeması)
  - IX — İlim Şehirleri (Leaflet kütüphane haritası)
  - X — Matbaaya Giden Yol
- İnteraktif zaman çizelgesi ve "Sözden Sese" sonuç bölümü
- Mobil uyumlu, klavye erişimli, "hareketi azalt" tercihine saygılı

## 📁 Dosyalar

- `index.html` — sitenin tamamı (tek dosya)
- `Kitabin_Tarihi_Sesli_Ozet.md` — sesli dinlemeye uygun genişletilmiş özet (opsiyonel)

## 🛠️ Teknik

Saf HTML/CSS/JavaScript; çerçeve yok. Harita için [Leaflet](https://leafletjs.com) + Stamen Watercolor (Stadia Maps) döşemeleri, tipografi için Google Fonts kullanılır. Hepsi CDN üzerinden yüklenir; ek kurulum gerekmez.

## 📚 Kaynak

Johannes Pedersen, *İslam Dünyasında Kitabın Tarihi*, çev. Mustafa Macit Karagözoğlu, Klasik Yayınları. "Modern Not" etiketli kısımlar ve sonsöz, esere ait olmayıp günümüzün bilgisiyle eklenmiştir.
