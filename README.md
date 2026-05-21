# VDS Panel Releases

VDS Panel V2 için **public kurulum paketleri** (`.run` self-extracting installer).

**Tek komutluk kurulum** — sunucuda PostgreSQL · nginx · K3s · CloudNativePG · BIND9 · Postfix · Dovecot · PHP-FPM · MariaDB · Docker · fail2ban · Prometheus · Nexus · SonarQube otomatik kurulur. Self-hosted Netlify/Vercel/Plesk/cPanel alternatifi.

Releases bu repo'ya **GitHub Actions ile otomatik publish** edilir — VDS-Panel-V2 main branch'ine her merge sonrası yeni `.run` artifact + changelog burada yayınlanır.

---

## 🚀 Hızlı Kurulum

### Yöntem 1 — İnteraktif Sihirbaz (önerilen)

```bash
# En son sürümü indir
curl -fsSLO https://github.com/ahdevefam/VDS-Panel-releases/releases/latest/download/vdspanel-latest.run
sudo bash vdspanel-latest.run
```

Sihirbaz şunları sorar:
- Panel domain (örn: `vdspanel.com`)
- Admin e-mail
- Lisans anahtarı (`XXXX-XXXX-XXXX-XXXX`)
- Mod seçimi (Hosting / Full / Custom)
- Mevcut kurulum varsa: **Güncelle** / **Sıfırdan Kur (CLEAN)** / İptal

### Yöntem 2 — Tek Komut (otomasyon / CI)

```bash
sudo bash vdspanel-latest.run \
    --domain vdspanel.com \
    --mail info@vdspanel.com \
    --key XXXX-XXXX-XXXX-XXXX \
    --mode=full \
    --clean \
    --yes
```

---

## 📋 Tüm CLI Flag'leri

| Flag | Açıklama |
|---|---|
| `--domain <ad>` | Panel ana domain. Subdomain yoksa **otomatik `vdspanel.<ad>`** eklenir (örn: `vdspanel.com` → `vdspanel.vdspanel.com`) |
| `--mail <e-mail>` | Admin e-mail (Let's Encrypt + uyarılar) |
| `--key XXXX-...` | Lisans anahtarı — `lisans.vdspanel.com`'a **domain-bind** doğrulama |
| `--mode=full` | K3s + CNPG + monitoring + tüm runtime'lar (22 component) |
| `--mode=hosting` | cPanel/Plesk muadili (PHP + MySQL + Mail + DNS) |
| `--mode=custom` | Bileşen başına seçim |
| `--clean` | Mevcut kurulumu sıfırla (18 kategori temizlenir) |
| `--update` | Sadece binary + frontend yenile (DB + tenant'lar korunur) |
| `--yes` | Onay sorularını atla |
| `--help` | Yardım |

Tüm flag'ler opsiyonel — eksik olanlar interaktif sorulur.

---

## 📊 Kurulum Sırasında Ne Olur?

1. **Mevcut Kurulum Tespit** — binary, DB, nginx, K3s, BIND, mail, tenant dizinleri taranır
2. **CLEAN seçildiyse** — 18 kategori temizlenir (system DB hariç tüm DB, `vdsp_*`/`hosting_*` user'lar, `/opt/projects`, nginx vhost'lar, SSL cert'leri). **Lokal CA cert (`/etc/ssl/vdspanel/ca.crt`) KORUNUR** — bir kez tarayıcı trust ettiyse tekrar import gerek yok
3. **Lisans Doğrulama** — `lisans.vdspanel.com/api/verify` ile domain-bind kontrol
4. **22 Component Kurulumu** — TUI progress bar ile her component için spinner + `[%100]` veya `[uyarı]`
5. **Subdomain Auto-Routing** — ana domain verilince `vdspanel.<base>`'e kurulur
6. **SSL Otomatik:**
   - Public TLD (`.com`/`.net`/`.io`...) → Let's Encrypt
   - Dev TLD (`.test`/`.local`) → Lokal CA + wildcard cert auto-gen
7. **Random 16 Char Admin Şifre** — 4 büyük + 4 küçük + 4 rakam + 4 özel karakter garantili

### Kurulum Çıktısı (örnek)

```
╔══════════════════════════════════════════════════════════╗
             ✓ VDS PANEL - KURULUM TAMAMLANDI
╚══════════════════════════════════════════════════════════╝

  ▸ Panel Adresi  : https://panel.example.com
  ▸ Yedek Erişim  : http://<SUNUCU_IP>:14002

  ▸ Kullanıcı Adı : username
  ▸ Şifre         : password

  ▸ SSL           : ✓ Aktif (Let's Encrypt)

  ▸ Kurulum Dizini: /opt/vdspanel

  ℹ Güvenlik: Panele giriş yaptıktan sonra şifrenizi değiştirin!
```

---

## 🔄 Güncelleme

Aynı `.run` ile **veri kaybı olmadan** güncelleme:

```bash
sudo bash vdspanel-latest.run --update --yes
```

**Korunan veriler:**
- `/opt/vdspanel/.env` (config + admin şifre)
- `/opt/projects/*` (tenant projeler)
- PostgreSQL + MariaDB DB'leri
- `/etc/ssl/vdspanel/ca.{crt,key}` (lokal CA)
- nginx vhost'ları + Let's Encrypt cert'leri

**Yenilenen:**
- `vdspanel-go` binary
- `/opt/vdspanel/frontend/dist`
- systemd unit + wrapper script

Veya panel UI'dan: **Ayarlar → Sistem → Güncelle**.

---

## 🧹 CLEAN (Sıfırdan Kur)

Installer mevcut kurulum görürse:

| Seçenek | Davranış |
|---|---|
| **1) Güncelle** | Binary + frontend yenilenir, her şey korunur |
| **2) Sıfırdan Kur** | 18 kategori silinir, sunucu fabrika ayarına döner |
| **3) İptal** | Hiçbir şey yapma |

CLEAN onayı: **`evet`** veya **`EVET`** kabul (küçük harf de geçer).

**CLEAN'in sildiği:** system DB hariç tüm PostgreSQL+MariaDB DB · `vdsp_*`/`hosting_*` Linux user · `/opt/projects/*` · nginx tüm vhost (default hariç) · PHP-FPM tenant pool · Let's Encrypt cert · K3s+Docker container/volume · BIND9 zone · mail config · cron · fail2ban panel jail · PM2 process · systemd `vds-*` service.

**KORUDUĞU:** lokal CA cert, system paketleri (postgres/nginx/mariadb apt), temel Linux yapı.

---

## 🆕 Bu Sürümdeki Başlıca İyileştirmeler

- **Installer UX** — temiz banner, tek satır progress bar, hızlı kurulum akışı
- **Kurulum stabilitesi** — yarım kalan paket toparlama, daha sağlam CLEAN/UPDATE akışı
- **Backend performans** — tek dosya derlenmiş binary, daha düşük bellek tüketimi, hızlanmış API yanıtları
- **Veritabanı altyapısı** — yönetilen PostgreSQL cluster + DB Console iyileştirmeleri
- **Sertifika yönetimi** — Let's Encrypt otomasyonu + lokal CA desteği iyileştirildi
- **Frontend sadeleştirme** — gereksiz harici araçlar kaldırıldı, panel içi muadilleri kullanılıyor
- **Genel güvenlik** — admin şifre üretimi, env dosyası güvenli yazımı, varsayılan reddetme nginx davranışı

> Tam değişiklik listesi için [release notes](https://github.com/ahdevefam/VDS-Panel-releases/releases) sayfasına bakın.

---

## 📋 Sistem Gereksinimleri

| Bileşen | Minimum | Önerilen |
|---|---|---|
| **OS** | Ubuntu 22.04+ / Debian 12+ | Ubuntu 24.04 LTS |
| **CPU** | 2 core | 4+ core |
| **RAM** | 4 GB | 8+ GB |
| **Disk** | 20 GB | 50+ GB SSD |
| **Portlar** | 80, 443, 14002 açık | + 25/465/587/993 (mail) |

**Sunucu kuruluyken internet erişimi gerekli** — apt paketleri + Let's Encrypt + Docker image'ları için.

---

## 📦 Sürümler

[**Releases**](https://github.com/ahdevefam/VDS-Panel-releases/releases) sayfasında tüm sürümler + changelog.

**Latest link:** [`vdspanel-latest.run`](https://github.com/ahdevefam/VDS-Panel-releases/releases/latest/download/vdspanel-latest.run)

**`.run` içeriği** (~17 MB):
- Derlenmiş Go binary (statik, stripped — 49 MB)
- Vite frontend bundle (no source map — 7.4 MB)
- Install script + nginx/fail2ban/pgbouncer config
- Pentest scanner (.pyc only)

**Kaynak kod (.go/.ts/.py) içermez** — saldırı yüzeyi minimum.

---

## 📚 Destek

- **Kaynak kod + docs:** https://github.com/ahdevefam/VDS-Panel-V2
- **Lisans satın al:** https://vdspanel.com/lisans
- **Bug raporu:** [GitHub Issues](https://github.com/ahdevefam/VDS-Panel-V2/issues)
- **Dokümantasyon:** Panel UI → Dokümantasyon sekmesi (kurulduktan sonra)
