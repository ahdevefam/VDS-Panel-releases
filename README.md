# VDS Panel Releases

VDS Panel V2 için **public kurulum paketleri** (`.run` self-extracting installer).

**Tek komutluk kurulum** — sunucuda PostgreSQL · nginx · K3s · CloudNativePG · BIND9 · Postfix · Dovecot · PHP-FPM · MariaDB · Docker · fail2ban · Prometheus · Nexus · SonarQube otomatik kurulur. Self-hosted Netlify/Vercel/Plesk/cPanel alternatifi.

Releases bu repo'ya **GitHub Actions ile otomatik publish** edilir — her yeni sürümde `.run` artifact + changelog burada yayınlanır.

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
- Lisans imza secret'i (HMAC — lisansla birlikte verilir; girilmezse lisans doğrulanamaz)
- vpAdmin panel portu (yönetim paneli, boş = `14002`)
- vpReseller portu (bayi paneli, boş = `15201`)
- vpHosting portu (hosting paneli, boş = `15301`)
- Ad sunucusu 1/2 (boş = `ns1.<domain>` / `ns2.<domain>` — BIND9 glue kayıtları)
- Sunucu adı / PTR hedefi (boş = `sunucu.<domain>` — mail rDNS için)
- Mod seçimi (Hosting / Full / Custom)
- Mevcut kurulum varsa: **Güncelle** / **Sıfırdan Kur (CLEAN)** / İptal

### Yöntem 2 — Tek Komut (otomasyon / CI)

```bash
sudo bash vdspanel-latest.run \
    --domain vdspanel.com \
    --mail info@vdspanel.com \
    --key XXXX-XXXX-XXXX-XXXX \
    --secret <hmac-imza-secreti> \
    --ns1 ns1.vdspanel.com \
    --ns2 ns2.vdspanel.com \
    --server-name sunucu.vdspanel.com \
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
| `--secret <hex>` | Lisans imza secret'i (HMAC) — lisansla birlikte verilir, verify yanıtının imzasını doğrular (alias: `--signing-secret`) |
| `--mode=hosting` | Web hosting modu (detay aşağıda) |
| `--mode=full` | Sunucu yöneticisi modu (detay aşağıda) |
| `--mode=custom` | Bileşen başına seçim (detay aşağıda) |
| `--clean` | Mevcut kurulumu sıfırla (18 kategori temizlenir) |
| `--update` | Sadece binary + frontend yenile (DB + tenant'lar korunur) |
| `--panel-port <port>` | vpAdmin (yönetim paneli) portu — boş = `14002` |
| `--reseller-port <port>` | vpReseller portu — boş = `15201` |
| `--hosting-port <port>` | vpHosting portu — boş = `15301` |
| `--ns1 <fqdn>` | Ad sunucusu 1 (boş = `ns1.<domain>`) — BIND9 zone + glue kaydı |
| `--ns2 <fqdn>` | Ad sunucusu 2 (boş = `ns2.<domain>`) |
| `--server-name <fqdn>` | Sunucu FQDN / PTR hedefi (boş = `sunucu.<domain>`) — mail rDNS |
| `--yes` | Onay sorularını atla |
| `--help` | Yardım |

**Env değişkenleri (opsiyonel):** `PANEL_PORT=14002` / `RESELLER_PUBLIC_PORT=15201` / `HOSTING_PUBLIC_PORT=15301` — vpReseller/vpHosting panel portlarını değiştirmek için (`sudo RESELLER_PUBLIC_PORT=16201 bash vdspanel-latest.run ...`).

Tüm flag'ler opsiyonel — eksik olanlar interaktif sorulur.

### Kurulum Modları

> Her modda **çekirdek** kurulur: PostgreSQL · nginx · Let's Encrypt (certbot) · fail2ban · BIND9 DNS · Mail stack (Postfix/Dovecot/Rspamd) · güvenlik tarayıcı.

| Mod | Ek bileşenler | Kime göre |
|---|---|---|
| **`hosting`** (önerilen) | PHP + Python + MariaDB (MySQL) | cPanel/Plesk muadili paylaşımlı hosting, WordPress/PHP siteleri — K3s/Docker yok, hafif |
| **`full`** | PHP + Node.js + Java + Python + MariaDB + Docker + K3s + Longhorn + MetalLB + CloudNativePG + MinIO + Prometheus + Nexus + SonarQube | Java/Node/Docker deploy'ları + tam DevOps altyapısı isteyen sunucu yöneticileri |
| **`custom`** | Çekirdek + Python ile başlar; kalan her bileşen tek tek seçilir (`COMPONENTS="php mariadb docker"` env'i ile scriptli seçim de mümkün) | İhtiyaca özel kurulum |

---

## 🖥️ Çok-Portlu Panel (vpAdmin / vpReseller / vpHosting)

Tek kurulum, üç ayrı giriş kapısı:

| Panel | Kim kullanır | Varsayılan adres |
|---|---|---|
| **vpAdmin** | Sunucu sahibi (operatör) | `https://vdspanel.<domain>` veya `:14002` |
| **vpReseller** | Bayiler (WHMCS/WiseCP bayilik paketi dahil) | `http://<SUNUCU_IP>:15201` |
| **vpHosting** | Hosting müşterileri (domain-bazlı giriş) | `http://<SUNUCU_IP>:15301` |

Portlar kurulumda sorulur, firewall'da otomatik açılır ve `.env`'e yazılır. Bayiler alt-bayi açabilir, askıya alma üst bayiden müşterilere zincirleme (cascade) uygulanır.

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
8. **DDoS Kalkanı** — nftables L3/L4 + nginx micro-cache + saldırı tespit/alarm katmanları hazır kurulur
9. **Hata Bildirimi** — panel header'ındaki 🐞 butonuyla ekran görüntülü destek bildirimi (merkezi destek sistemine iletilir)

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

## 🌐 Nameserver & PTR (Reverse DNS) Ayarları

Panel kendi DNS zone'unu **BIND9** ile yönetir. Domain'i panele bağlamak için domain registrar'ınızda ve sunucu sağlayıcınızın panelinde birkaç kayıt gerekir.

### 1. Glue Record (Child Nameserver)

Registrar'ınızın **"Child Nameservers / Glue Records"** bölümünde nameserver host'larını sunucu IP'sine işaretleyin:

| Nameserver | IP Adresi |
|---|---|
| `ns1.<domain>` | `<SUNUCU_IP>` |
| `ns2.<domain>` | `<SUNUCU_IP>` |

Ardından domain'in **NS kayıtlarını** `ns1.<domain>` ve `ns2.<domain>` olarak ayarlayın. (Tek sunucuda ns1 = ns2 aynı IP olabilir.)

### 2. PTR (Reverse DNS)

Mail teslimatı (rDNS / FCrDNS) için sunucu sağlayıcınızın (VDS/VPS) kontrol panelinden IP → panel domain eşlemesi yapın:

```
<SUNUCU_IP>  →  <panel-domain>        (örn: 193.25.218.133 → vdspanel.example.com)
```

> ⚠️ PTR kaydı **IP'nin sahibi hosting sağlayıcıdan** ayarlanır (registrar'dan DEĞİL). Mail gönderiminde spam'e düşmemek için A kaydı ile PTR'ın **birbirini işaret etmesi** (forward-confirmed rDNS) şarttır.

### 3. Panel içinden otomatik zone

**Ayarlar → Ad Sunucuları** sekmesinden nameserver'ları düzenleyip BIND9 zone dosyasını (SOA + NS glue + A/MX/mail kayıtları) tek tıkla oluşturabilirsiniz. Panel size registrar'a girilecek glue kayıtlarını gösterir.

---

## 📋 Sistem Gereksinimleri

| Bileşen | Minimum | Önerilen |
|---|---|---|
| **OS** | Ubuntu 22.04+ / Debian 12+ | Ubuntu 24.04 LTS |
| **CPU** | 2 core | 4+ core |
| **RAM** | 4 GB | 8+ GB |
| **Disk** | 20 GB | 50+ GB SSD |
| **Portlar** | 80, 443, 14002, 15201, 15301 açık | + 25/465/587/993 (mail) |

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

- **Web sitesi:** https://vdspanel.com
- **Lisans satın al:** https://vdspanel.com/lisans
- **Bug raporu / destek:** [GitHub Issues](https://github.com/ahdevefam/VDS-Panel-releases/issues)
- **Dokümantasyon:** Panel UI → **Dokümantasyon** sekmesi (kurulumdan sonra erişilir)
