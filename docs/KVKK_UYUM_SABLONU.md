# Faceix — KVKK ve Kişisel Veri Güvenliği Uyum Paketi (KVKK_UYUM_SABLONU.md)

> **YASAL HATIRLATMA:**
> Bu doküman ve ekindeki metinler teknik bir rehber ve **ŞABLON** niteliğinde olup hukuki tavsiye değildir. Kurumunuzun veri sorumlusu ve hukuk müşaviri tarafından kurumunuzun özel şartlarına göre gözden geçirilmelidir.

---

## 1. Faceix Teknik Veri Güvenliği Garantileri

6698 sayılı Kişisel Verilerin Korunması Kanunu (KVKK) uyarınca, öğrencilerin ve bireylerin fotoğrafları kişisel veridir. Faceix bu verileri korumak için tasarımdan itibaren gizlilik (Privacy by Design) prensibiyle geliştirilmiştir:

1. **%100 Çevrimdışı (Offline):** Yazılım hiçbir sunucuya, bulut servisine veya analitik platformuna bağlanmaz. Bilgisayarınızın internet bağlantısı kapalıyken bile tam işlevsel çalışır.
2. **Kontrollü Biyometrik Veri Yönetimi:** Vesikalık modülü kimlik tanıma yapmaz, yalnızca geometrik biyometrik oran kontrolleri uygular. Yüz Koru modülündeki isteğe bağlı *"İzinli / İzinsiz Yüzler"* eşleştirmesinde ise üretilen yüz şablonları varsayılan olarak yalnızca çalışma oturumu boyunca bellekte (RAM) tutulur; kullanıcı açıkça *"Açılışta Otomatik Hatırla"* seçeneğini işaretlerse şablonlar yalnızca yerel kullanıcı dizininde işletim sistemi korumalı önbellek dosyasında (`face_list_cache.bin`) saklanır ve *"Temizle"* butonuyla anında silinebilir.
3. **Geri Döndürülemez Yüz Kapatma (Yüz Koru):** Bulanıklaştırma ve mozaikleme yapay zekayla geri çevrilemeyecek sert asgari matematiksel parametrelerle uygulanır.
4. **Tam Metadata Temizliği:** Çıktı dosyalarından EXIF çekim tarihi, kamera seri no, coğrafi GPS konumu ve özellikle gömülü orijinal küçük resimler (thumbnail) %100 silinir.
5. **Denetim Günlüğünde Veri Minimizasyonu:** Hash-zincirli denetim günlüklerinde öğrenci adı, numarası veya fotoğrafı yer almaz; yalnızca toplulaştırılmış işlem adetleri tutulur.

---

## 2. Okul Fotoğraf Çekimi İçin Örnek Aydınlatma ve Açık Rıza Şablonu

*(İlgili kısımları okulunuzun bilgileriyle doldurunuz)*

### ÖRNEK AYDINLATMA METNİ
**[OKUL ADI] MÜDÜRLÜĞÜ ÖĞRENCİ FOTOĞRAFLARININ İŞLENMESİNE İLİŞKİN AYDINLATMA METNİ**

6698 sayılı Kişisel Verilerin Korunması Kanunu (“KVKK”) uyarınca, [Okul Adı] tarafından yürütülen eğitim ve öğretim faaliyetleri kapsamında, Millî Eğitim Bakanlığı Bilişim Sistemleri (e-Okul) kayıtlarının güncellenmesi, öğrenci kimlik kartlarının basımı ve okul içi eğitim arşivinin oluşturulması amacıyla öğrencilerimizin fotoğrafları veri sorumlusu sıfatıyla işlenmektedir.

Söz konusu fotoğraflar;
1. Güvenli okul ortamında öğretmen ve okul idaresi gözetiminde çekilmektedir.
2. Fotoğrafların işlenmesi, e-Okul biyometrik ölçülerine uyarlanması ve güvenli biçimde saklanması işlemleri %100 çevrimdışı (internet bağlantısı olmayan) yerel yazılımlar aracılığıyla yürütülmektedir.
3. Fotoğraflar hiçbir ticari amaçla üçüncü kişilere, reklam ajanslarına veya yurt dışı sunucularına aktarılmamaktadır.

KVKK’nın 11. maddesi kapsamındaki haklarınızı kullanmak için okul idaremize yazılı olarak başvurabilirsiniz.

---

### ÖRNEK AÇIK RIZA ONAY FORMU
**ÖĞRENCİ VELİSİ AÇIK RIZA BEYANI**

Yukarıdaki Aydınlatma Metni'ni okudum ve anladım. Velisi bulunduğum [Sınıfı / Şubesi] sınıfı, [Okul No] numaralı öğrencim [Öğrencinin Adı Soyadı]'nın e-Okul sistemine yüklenmek ve öğrenci kimlik kartında kullanılmak üzere vesikalık fotoğrafının çekilmesine ve işlenmesine:

`[  ]` **AÇIK RIZA VERİYORUM**  
`[  ]` **AÇIK RIZA VERMİYORUM**

**Veli Adı Soyadı:** ....................................................  
**Tarih / İmza:** ....................................................

