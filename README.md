# Seda DEREKÖY — Kişisel Web Sitesi

Ordu Aybastı Öğretmen Lisesi ve Ankara Üniversitesi BÖTE mezunu, **Ağrı Merkez Şehit Uzman Çavuş Tuncer Doğan İmam Hatip Ortaokulu** bünyesinde Robotik Kodlama, Yapay Zeka Uygulamaları ve Bilişim Teknolojileri dersleri veren **Seda DEREKÖY** için hazırlanmış, **GitHub Pages** üzerinde doğrudan yayınlanabilir statik kişisel portfolyo web sitesi.

## Dosya Yapısı

- `index.html` — Sayfanın tüm içeriği ve bölümleri (Hakkımda, Eğitim & Görev, Dersler & Araçlar, Kodla Ağrı & Atölye, İletişim).
- `styles.css` — Açık/Koyu tema destekli, mobil uyumlu modern tasarım.
- `script.js` — Tema değiştirici, mobil menü, kategori filtresi ve e-posta kopyalama işlevleri.
- `assets/avatar.svg` — Profil kartı avatarı.
- `assets/favicon.svg` — Tarayıcı sekme ikonu.
- `robots.txt` ve `sitemap.xml` — Google ve arama motorlarının siteyi tarayıp dizine eklemesi için SEO dosyaları.
- `.nojekyll` — GitHub Pages'in dosyaları ek işleme sokmadan doğrudan yayınlamasını sağlar.

## Google'da İlk Sayfada Çıkmak İçin SEO Adımları

1. **En Etkili Alan Adı:** Mümkünse GitHub kullanıcı adınızı `sedaderekoy` (veya benzeri) alıp depo adını `sedaderekoy.github.io` yapın. URL içinde ad-soyad geçmesi Google sıralamasında güçlü bir sinyal sağlar.
2. **Canlı URL'yi Güncelleyin:** Site yayına girdikten sonra kendi canlı adresinizi:
   - `index.html` içindeki `<head>` bölümüne `<link rel="canonical" href="https://CANLI_ADRESINIZ/" />` ve `<meta property="og:url" content="https://CANLI_ADRESINIZ/" />` etiketlerini ekleyerek,
   - `sitemap.xml` içindeki `<loc>...</loc>` alanına yazarak güncelleyin.
3. **Google Search Console Kaydı:** Site yayınlandıktan sonra [Google Search Console](https://search.google.com/search-console) üzerinden sitenizi ekleyin, doğrulayın ve **Site Haritaları** bölümünden `sitemap.xml` adresini gönderin. Ardından **URL Denetimi → Dizine Eklenmesini İste** adımını uygulayın.

## İsteğe Bağlı Düzenlemeler

1. **GitHub Profil Bağlantısı:** GitHub kullanıcı adınızı oluşturduktan sonra `index.html` içindeki `https://github.com/` adresini kendi profil adresinizle güncelleyebilirsiniz.
2. **Özel Görsel:** İsterseniz `assets/avatar.svg` yerine başka bir görsel dosyasını `assets/` klasörüne ekleyip `index.html` içindeki `<img src="assets/avatar.svg" ...>` satırından değiştirebilirsiniz.

## GitHub'da Yayınlama (GitHub Pages)

Hiçbir kurulum veya derleme aracı gerekmez; dosyalar saf HTML/CSS/JS olarak çalışır.

### Yöntem 1: GitHub Web Arayüzü ile (Kod Aracı Gerektirmez)

1. GitHub hesabınıza giriş yapın ve **New repository** butonuna tıklayın.
2. Depo adını örneğin `kullaniciadiniz.github.io` (veya `portfolyo`) olarak belirleyin, görünürlüğü **Public** seçin ve depoyu oluşturun.
3. **uploading an existing file** bağlantısına tıklayıp bu klasördeki tüm dosya ve klasörleri (`index.html`, `styles.css`, `script.js`, `.nojekyll`, `assets/`) sürükleyip **Commit changes** ile yükleyin.
4. Depo içinde **Settings → Pages** sekmesine gidin.
5. **Source** altında **Deploy from a branch** seçin, dal olarak `main` (veya `master`) ve klasör olarak `/ (root)` seçip **Save** butonuna tıklayın.
6. 1-2 dakika içinde siteniz `https://kullaniciadiniz.github.io/` (veya `https://kullaniciadiniz.github.io/depo-adi/`) adresinde yayına girecektir.

### Yöntem 2: Git Komut Satırı ile

```bash
git init
git add .
git commit -m "Kişisel öğretmen portfolyo sitesi eklendi"
git branch -M main
git remote add origin https://github.com/KULLANICI_ADINIZ/DEPO_ADINIZ.git
git push -u origin main
```

Ardından GitHub deposunda **Settings → Pages → Branch: main / (root)** adımlarını uygulayın.
