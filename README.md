<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/branding/faceix-logo-dark-bg.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/branding/faceix-logo-light-bg.png">
    <img alt="Faceix — YüzKoru" src="assets/branding/faceix-logo-light-bg.png" height="72">
  </picture>
</p>

<h1 align="center">Faceix — Çevrimdışı Okul Fotoğraf Güvenliği ve E-Okul Vesikalık</h1>

<p align="center">
  Okul öğretmenleri, idareciler ve kurumlar için <strong>ixlab.tr</strong> tarafından <strong>ücretsiz</strong> sunulan <strong>%100 çevrimdışı</strong> masaüstü aracı.
</p>

---

## Faceix Nedir?

Faceix iki temel modülü tek masaüstü uygulamasında birleştirir:

1. **Yüz Koru (Gizle):** Sosyal medya, okul web sitesi ve bülten paylaşımlarında öğrenci yüzlerini otomatik algılar, öğretmen/idareci onayından geçirir, piksel düzeyinde geri döndürülemez biçimde kapatır ve tüm **EXIF / GPS / gömülü küçük resim** verilerini temizler.
2. **E-Okul Vesikalık:** Sınıf veya portre fotoğraflarından arka planı kaldırır, biyometrik oranlara göre kırpar, e-Okul standartlarına (133×171 px, 20–150 KB JPEG) getirir, kıyafet-fon kontrastı dâhil kalite kontrol (QC) denetiminden geçirir ve kesim kılavuzlu PDF baskı sayfası üretir.

- **%100 Çevrimdışı Garanti:** İnternet bağlantısı gerektirmez; fotoğraflar, biyometrik veriler ve günlükler bilgisayarınızdan asla çıkmaz.
- **Ücretsiz ve Hesapsız:** Üyelik, lisans anahtarı, reklam veya analitik içermez.

---

## Resmî İndirme Kanalları

Güncel kurulum dosyalarını her iki resmî kanaldan da edinebilirsiniz:

- **Resmî Web / Cloudflare R2:** [https://ixlab.tr](https://ixlab.tr)
- **GitHub Sürümleri (Releases):** [https://github.com/ixlabtr/faceix-releases/releases](https://github.com/ixlabtr/faceix-releases/releases)

| İşletim Sistemi | Paket Adı | Açıklama |
|---|---|---|
| **Windows (Kurulum)** | `Faceix_Setup_v*.exe` | Standart Windows 10/11 (64-bit) kurulum sihirbazı |
| **Windows (Taşınabilir)** | `Faceix_v*_Windows_Portable.zip` | Kurulum gerektirmeyen taşınabilir arşiv |
| **Pardus / Debian (64-bit)** | `faceix_*_amd64.deb` | Pardus 21/23 (Masaüstü & ETAP) / Debian / Ubuntu `.deb` paketi |
| **Linux (Taşınabilir)** | `Faceix_v*_Linux_Pardus_Portable.tar.gz` | Kurulumsuz taşınabilir Linux arşivi |
| **macOS (Apple Silicon)** | `Faceix_v*_macOS_*.dmg` / `.zip` | macOS kurulum diski ve `.app` arşivi |
| **Bütünlük Dosyası** | `SHA256SUMS.txt` | Tüm kurulum paketlerinin SHA-256 doğrulama özetleri |

> Güncellemeler ve sürüm geçmişi için [CHANGELOG.md](CHANGELOG.md) dosyasına bakın.

---

## Kurulum ve Bütünlük Doğrulama

Kurulum öncesinde indirdiğiniz dosyanın SHA-256 özetini aynı sürümdeki `SHA256SUMS.txt` ile doğrulamanız önerilir:

```powershell
# Windows (PowerShell)
Get-FileHash -Algorithm SHA256 .\Faceix_Setup_v1.0.1.exe
Get-Content .\SHA256SUMS.txt
```

```bash
# Pardus / Debian / Linux
sha256sum -c SHA256SUMS.txt --ignore-missing
sudo apt install ./faceix_*_amd64.deb
```

```bash
# macOS
shasum -a 256 Faceix_v*_macOS_*.dmg
```

### SmartScreen ve Gatekeeper Notu (İmzasız İlk Sürümler)
- **Windows SmartScreen:** *"Windows kişisel bilgisayarınızı korudu"* uyarısı çıkarsa SHA-256 özetini doğruladıktan sonra **Ek bilgi → Yine de çalıştır** adımını izleyin.
- **macOS Gatekeeper:** Uygulamayı ilk açılışta **Sağ tık → Aç** ile başlatın.

---

## Kurumsal ve Kullanıcı Belgeleri

- [Değişiklik Günlüğü (CHANGELOG)](CHANGELOG.md)
- [Kullanıcı Çekim Rehberi](docs/KULLANICI_CEKIM_REHBERI.md)
- [Kurum İçi Yönetici Kılavuzu](docs/YONETICI_KILAVUZU.md)
- [KVKK Uyum Şablonu (Aydınlatma ve Açık Rıza Örneği)](docs/KVKK_UYUM_SABLONU.md)
- [Kişisel Veri İhlali Müdahale Planı](docs/veri-ihlali.md)

---

## Sistem Gereksinimleri

- **İşletim Sistemi:** Windows 10/11 (64-bit), Pardus 21/23 / Debian / Ubuntu (64-bit) veya macOS (Apple Silicon)
- **RAM:** En az 4 GB
- **İşlemci:** 4 çekirdekli standart CPU (harici GPU gerekmez)
- **Ağ:** Kurulum sonrası kullanım **%100 çevrimdışıdır**

---

## Destek ve Hata Bildirimi

- **E-posta:** `destek@ixlab.tr` / `iletisim@ixlab.tr`
- **Hata & Öneri:** [GitHub Issues](https://github.com/ixlabtr/faceix-releases/issues/new)

> [!CAUTION]
> Hata bildirirken veya destek e-postası gönderirken lütfen **asla gerçek öğrenci/kişi fotoğrafı veya kişisel veri eklemeyin**. Uygulama içindeki *Sorun Bildir* ekranından kişisel verilerden arındırılmış `.zip` tanılama özetini güvenle dışa aktarabilirsiniz.

---

## Lisans

- **Faceix Uygulaması:** Tüm hakları saklıdır ([LICENSE](LICENSE)). Ücretsiz dağıtılır.
- **Açık Kaynak Bileşenler ve Modeller:** Dahil edilen açık kaynak kütüphane ve modellerin lisansları için [LICENSES.md](LICENSES.md) dosyasına bakın.
