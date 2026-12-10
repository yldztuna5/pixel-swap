# Piksel Takas Makinesi

Bir kaynak resmin piksellerini yer değiştirerek hedef resme dönüştüren, tamamen tarayıcıda çalışan tek dosyalık bir görsel dönüştürme aracı.

**Canlı Demo:** https://yldztuna5.github.io/piksel-takas/

## Özellikler

- **Piksel Eşleştirme & Fizik Animasyonu:** Kaynak resimdeki her pikseli hedef resme en uygun konuma eşleştirir ve pikselleri sıvı benzeri bir fizik simülasyonuyla yeni yerlerine taşır.
- **Voronoi (JFA) ile Boşluksuz Çizim:** WebGL2 üzerinde Jump Flooding Algorithm (JFA) kullanarak hareket halindeki pikselleri boşluksuz Voronoi hücreleri olarak çizer (WebGL2 desteklenmiyorsa Canvas 2D yedeğine geçer).
- **Tamamen Yerel & Gizli:** Yüklenen resimler tarayıcı içinde işlenir, hiçbir sunucuya gönderilmez.
- **Sürükle-Bırak & Özelleştirme:**
  - Kaynak ve hedef kartlarına tıklayarak veya dosya sürükleyip bırakarak resim seçilebilir.
  - Çözünürlük (`64 × 64` – `192 × 192`) ve **Yakınlık önemi** ayarlanabilir.
- **Oynatma & Dışa Aktarma:**
  - Animasyonu **Tekrar oynat** veya **Geri oynat** seçenekleriyle izleyebilirsiniz.
  - Sonucu **PNG** olarak, dönüşüm animasyonunu ise **GIF** olarak indirebilirsiniz.

## Kullanım

Hiçbir kurulum veya bağımlılık gerektirmez:

1. Repoyu klonlayın veya indirin:
   ```bash
   git clone https://github.com/yldztuna5/piksel-takas.git
   ```
2. `index.html` dosyasını tarayıcınızda açın (veya canlı demo bağlantısını kullanın).
3. **Kaynak** ve **Hedef** kartlarına iki resim yükleyip **Dönüştür** butonuna basın.

## Teknik Detaylar

- **Tek Dosya, Sıfır Bağımlılık:** Tüm arayüz, simülasyon ve çizim mantığı `index.html` içinde yer alır.
- **Web Worker:** Piksel eşleştirme optimizasyonu ve parçacık fizik simülasyonu arayüzü kilitlememek için arka planda bir Web Worker içinde çalışır.
- **WebGL2 + JFA:** Gerçek zamanlı Voronoi diyagramı üretimi için GPU üzerinde Jump Flooding Algorithm kullanılır.
- **Dahili GIF89a Kodlayıcı:** Harici kütüphane kullanmadan median-cut renk paleti ve LZW sıkıştırma ile doğrudan tarayıcıda GIF üretir.

## Lisans

Bu proje [MIT Lisansı](LICENSE) ile lisanslanmıştır.
