# Değişiklik Günlüğü (CHANGELOG)

Faceix (`yuzkoru`) sürümlerine ait resmî güncelleme ve sürüm notları bu dosyada tutulur. Biçim [Keep a Changelog](https://keepachangelog.com/) ve SemVer kurallarına uygundur.

---

## [1.0.1] - 2026-12-11

### Düzeltildi
- **Pardus / Linux Koyu Tema İzolasyonu:** Uygulama artık işletim sisteminin (Pardus GTK/XFCE, Windows, macOS) açık veya koyu temasından bağımsız olarak `Fusion` stili ve temaya özel tam `QPalette` uygular; sistem paleti uygulama içine sızmaz.
- **Kalite Denetçisi (QC) & Önizleme Kontrastı:** E-Okul Vesikalık modülündeki *Kalite Denetçisi (QC)* durum kartı, kural tablosu (`alternate-background-color`), kıyafet-fon kontrast uyarısı ve görsel önizleme tuvalleri yarı saydam `rgba(...)` ve inline renk ezmelerinden arındırılarak tüm temalarda (Koyu, Açık, Yüksek Kontrast) net ve opak yüzeye geçirildi.
- **Yardımcı Diyalog Uyumluluğu:** Baskı düzeni, sınıf listesi, yerel istatistikler, katı mod/izinli yüz ve KVKK diyalogları aktif tema renkleriyle uyumlu hâle getirildi.

---

## [1.0.0] - 2026-12-10

### Eklendi
- **İlk Genel Dağıtım (`v1.0.0`):** Okullar, öğretmenler ve idareciler için **%100 çevrimdışı** masaüstü uygulaması (GUI) ve toplu işlem aracı (`faceix` CLI).
- **Yüz Koru (Gizle) Modülü:** Otomatik yüz algılama (`YuNet`), insan onayı akışı (Katı Mod), geri döndürülemez bulanıklaştırma/mozaik/düz renk kapatma, %100 EXIF/GPS/küçük resim temizliği ve doğrulama geçişi.
- **E-Okul Vesikalık Modülü:** Biyometrik antropometrik kırpma, BiRefNet 512/768 & PP-HumanSeg arka plan kaldırma ve fon değişimi, 20–150 KB JPEG hedefi için ikili arama, 15 kurallı kalite kontrol (QC), kıyafet-fon kontrast uyarısı (EK-B), sınıf listesi (`CSV`/`.xlsx`) eşleştirme ve PDF baskı düzeni (EK-A).
- **Kurumsal Güvenlik & Tanılama:** Hash-zincirli denetim günlüğü (`faceix gunluk-dogrula`), kurumsal politika kilitleri (`policy.json`), donanım çalışma profili, PII-maskelenmiş çökme/sorun bildirme paketi (`.zip`), üç dil/tema desteği (Türkçe/İngilizce; Koyu/Açık/Yüksek Kontrast) ve SHA-256 model bütünlük doğrulaması (`faceix dogrula-kurulum`).
- **Çoklu Platform Paketleme:** Windows (`Setup.exe` & Portable `.zip`), Pardus / Debian (`amd64.deb` & Portable `.tar.gz`), macOS (`.dmg` & `.zip`) ve `SHA256SUMS.txt`.

### İyileştirildi
- Kurumsal politika ve rol kilidi sertleştirmeleri, eksik/hatalı girdi korumaları, kurulum belgeleri ve çoklu dil arayüz kapsamı tamamlandı.

---

## [0.3.1] - 2026-11-12

### Eklendi
- Sınıf listesi (`CSV`/`XLSX`) eşleştirme ve baskı düzeninde iki satırlı öğrenci etiketi desteği.
- Windows, Pardus/Debian ve macOS çapraz platform paketleme iş akışı temelleri.
