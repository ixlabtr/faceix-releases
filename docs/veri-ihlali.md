# Faceix — Kişisel Veri İhlali Müdahale ve Bildirim Planı (docs/veri-ihlali.md)

Bu plan, Faceix yazılımının kurulu olduğu okul/kurum bilgisayarlarında meydana gelebilecek olası bir veri güvenliği ihlali (cihazın çalınması, zararlı yazılım bulaşması veya yetkisiz fiziksel erişim) durumunda 6698 sayılı KVKK Madde 12 uyarınca veri sorumlusu (Okul Müdürlüğü) tarafından izlenecek teknik müdahale adımlarını tanımlar.

---

## 1. Olası İhlal Senaryoları
1. Öğrenci fotoğraflarının tutulduğu okul bilgisayarının veya harici diskin fiziksel olarak çalınması ya da kaybolması.
2. Bilgisayara fidye yazılımı (ransomware) veya casus yazılım (spyware) bulaşması.
3. Yetkisiz bir kullanıcının yerel fotoğrafları veya denetim günlüklerini kopyalaması.

---

## 2. İlk Müdahale (İlk 12 Saat)
- **Ağ İzolasyonu:** İlgili bilgisayarın kablolu/kablosuz yerel ağ (LAN/Wi-Fi) bağlantısı derhal kesilir.
- **Bütünlük Denetimi:** Komut satırından `faceix gunluk-dogrula` komutu çalıştırılarak yerel denetim günlüğünde geçmişe dönük tahrifat yapılıp yapılmadığı tespit edilir.
- **Teknik Tanılama Paketi:** Sistem durumunu ve anonim hata günlüklerini belgelemek için:
  - **Uygulama arayüzünden (kurulu `Faceix.exe` / masaüstü sürüm):** Açılış veya ana araç çubuğundaki **"Sorun Bildir"** düğmesine tıklayıp **"Tanılama Paketi (.zip) Kaydet"** seçeneğiyle `faceix_tanilama.zip` dosyasını dışa aktarın.
  - **Geliştirici / Python ortamında alternatif:**
    ```bash
    python -c "from yuzkoru.core.diagnostics import export_diagnostics_zip; export_diagnostics_zip('ihlal_tanilama.zip')"
    ```

---

## 3. İnceleme ve Etki Analizi (12 – 48 Saat)
- **Kapsam Tespiti:** Etkilenen öğrenci sayısı ve sınıflar belirlenir.
- **Veri Türü Analizi:** Sızıntının yalnızca işlenmiş vesikalıkları mı (EXIF, konum ve kamera metadatasından arındırılmış) yoksa orijinal ham çekimleri mi kapsadığı ayrıştırılır.
- **Risk Değerlendirmesi:** Fotoğrafların kimlik avı veya kötüye kullanım riski değerlendirilir.

---

## 4. 72 Saat İçinde KVKK Kuruluna Bildirim (48 – 72 Saat)
- **Kurul Bildirimi:** 6698 sayılı Kanun'un 12. maddesinin 5. fıkrası uyarınca, veri sorumlusu (Okul Müdürü / Kurum Temsilcisi), [Kişisel Verileri Koruma Kurulu İhlal Bildirim Formu](https://www.kvkk.gov.tr)'nu doldurarak ihlali öğrendiği tarihten itibaren **en geç 72 saat içinde** Kurul'a iletir.
- **İlgili Kişilerin (Velilerin) Bilgilendirilmesi:** İhlalden etkilenen öğrenci velilerine okul idaresinin resmî iletişim kanalları (SMS, e-posta, resmî yazı) üzerinden gecikmeksizin açık ve anlaşılır bir bildirim yapılır.

