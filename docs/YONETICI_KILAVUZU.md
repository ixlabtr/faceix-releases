# Faceix — BT ve Kurum Yöneticisi Kılavuzu (YONETICI_KILAVUZU.md)

Bu belge, **Faceix** uygulamasının okul, ilçe/il millî eğitim müdürlükleri ve kamu kurumlarında güvenli biçimde dağıtımı, kurumsal politika yönetimi, yerel yetkilendirme ve denetim mekanizmalarını açıklar.

---

## 1. Dağıtım ve Kurulum Seçenekleri

### Windows 10 / 11 (64-bit)
1. **Taşınabilir Sürüm (Portable ZIP):** Kurulum ve yönetici yetkisi gerektirmez. ZIP arşivini klasöre çıkarıp `Faceix.exe` dosyasını çalıştırmak yeterlidir.
2. **Inno Setup Kurulum Paketi (`.exe`):** Sessiz kurulum desteği:
   ```cmd
   Faceix_Setup.exe /VERYSILENT /NORESTART /ALLUSERS
   ```

### Pardus (Masaüstü & ETAP) / Debian / Ubuntu Linux (64-bit)
1. **.deb Kurulum Paketi:**
   ```bash
   sudo dpkg -i faceix_1.0.0_amd64.deb
   sudo apt-get install -f
   ```
2. **Taşınabilir (.tar.gz):** `/opt/faceix` veya kullanıcı ev dizininde bağımsız çalışabilir.

---

## 2. Merkezi Kurumsal Politika Yönetimi (`policy.json`)

Faceix, merkezi yönetim için katmanlı politika mimarisine sahiptir:
- **Windows:** `%ProgramData%\Faceix\policy.json`
- **Linux / Pardus:** `/etc/faceix/policy.json`

### Politika Şeması ve Örnek Yapılandırma
```json
{
  "policy_schema_version": 1,
  "strict_mode_forced": true,
  "allowed_modules": ["yuzkoru", "vesikalik"],
  "allowed_profiles": ["eokul", "ogrenci_karti", "baski_35x45"],
  "force_audit_report": true,
  "lock_export_folder": null
}
```

- `strict_mode_forced`: `true` yapıldığında Katı Mod kilitlenir; öğretmen/operatör riskli fotoğrafları onaylamadan dışa aktaramaz.
- `allowed_modules`: Sadece izin verilen özellikleri arayüz ve CLI üzerinde etkin bırakır (`policy.json` bozuksa tüm modüller fail-closed olarak kapatılır).
- **Yerel Sayaç Paneli (`LocalStatsDialog`):** Her iki modülün araç çubuğu/menüsünden erişilebilir; yalnızca sınıf bazlı toplulaştırılmış tamsayı sayaçları tutar (`StatsManager`).

---

## 3. Yerel Roller ve PIN Korumalı Yönetici Modülü (`RoleSecurityManager`)

| Rol | Yetkiler |
|---|---|
| **Yönetici (Admin)** | Politika yönetimi, profil içe/dışa aktarma, sayaç sıfırlama, denetim günlüğü dışa aktarma |
| **Operatör** | Fotoğrafları tarama, önizleme, biyometrik onaylama, dışa aktarma ve baskı düzeni üretimi |
| **Denetçi (Auditor)** | Salt okunur rapor inceleme, denetim günlüğü matematiksel doğrulaması |

Çekirdek `yuzkoru.core.roles.RoleSecurityManager` katmanı PBKDF2-HMAC-SHA256 ile hashlenmiş yönetici PIN'ini sabit zamanlı doğrulamayla denetler, PIN tanımlı değilken ayrıcalıklı rollere geçişe izin vermez (fail-closed) ve art arda 5 hatalı denemede 60 saniye süreyle kilitlenir (masaüstü arayüzde ayrı rol değiştirme diyalogu bulunmadığından kurumsal kilitler birincil olarak `policy.json` üzerinden uygulanır).

---

## 4. Hash-Zincirli Denetim Günlüğü Doğrulaması

Faceix'teki her toplu dışa aktarma, politika değişikliği ve onay işlemi yerel bir SHA-256 hash zinciriyle kaydedilir:
```bash
faceix gunluk-dogrula
```
Herhangi bir satır veya karakter tahrif edilirse veya silinirse, komut kırılmanın yaşandığı satır numarasını ve nedenini derhal raporlar.

---

## 5. Model Bütünlüğü ve Ağ İzolasyonu

1. **Model Doğrulama:**
   ```bash
   faceix dogrula-kurulum
   ```
2. **İsteğe Bağlı Windows Güvenlik Duvarı Giden Trafik Kuralı (Tam İzolasyon):**
   ```powershell
   New-NetFirewallRule -DisplayName "Faceix Offline Enforce" -Direction Outbound -Program "C:\Program Files\Faceix\Faceix.exe" -Action Block
   ```
   *(Faceix zaten sıfır ağ çağrısı ile çalışır; testlerde socket seviyesinde engellidir).*
3. **Yerel Önbellek ve PIN Koruması:** İsteğe bağlı yüz listesi önbelleği (`face_list_cache.bin`), ayarlar (`settings.json`) ve yönetici PIN dosyası Windows'ta işletim sistemi DPAPI ile, Linux/Pardus ve macOS'ta POSIX `0o600` izinli yerel kullanıcı korumasıyla saklanır; paylaşımlı okul bilgisayarlarında her öğretmen/yönetici için ayrı işletim sistemi kullanıcı hesabı kullanılması önerilir.

