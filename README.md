# Newera Digital web sitesi

Tek sayfalık, sunucu tarafı kodu olmayan (statik) web sitesi. Her türlü statik barındırmada çalışır.

## Klasör yapısı
- `index.html` – sitenin tamamı (tasarım, yazılar, 4 dil, asistan, araçlar)
- `img/` – logo, ikonlar, blog görselleri
- `v/` – videolar ve kapak görselleri

## GitHub Pages ile yayınlama
1. GitHub'da yeni bir depo oluşturun (örnek: `newera-digital`, herkese açık).
2. Bu klasördeki tüm dosyaları depoya yükleyin (`index.html` deponun en üstünde olmalı).
3. Depoda **Settings → Pages** bölümüne gidin.
4. **Source**: "Deploy from a branch", **Branch**: `main`, klasör `/ (root)` seçip kaydedin.
5. 1–2 dakika sonra site `https://KULLANICI-ADI.github.io/newera-digital/` adresinde yayında olur.

## Kendi alan adınızı bağlamak (ör. neweradijital.com)
1. **Settings → Pages → Custom domain** alanına alan adınızı yazın ve kaydedin.
2. Alan adını aldığınız firmanın DNS panelinde şu kayıtları ekleyin:
   - `A` kayıtları (@): `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - `CNAME` kaydı (www): `KULLANICI-ADI.github.io`
3. DNS yayıldıktan sonra **Enforce HTTPS** kutusunu işaretleyin.

## Bilinmesi gerekenler
- Sağ alttaki yapay zeka asistanı Claude içinde gerçek yapay zeka ile çalışır; kendi sunucunuzda hazır cevaplarla (anahtar kelime eşleşmesi) çalışır.
- İletişim formu ve proje başlatma formu mesajları WhatsApp veya e-posta ile iletir; sunucu gerekmez.
