# راهنمای راه‌اندازی MoaV

راهنمای کامل استقرار MoaV روی VPS یا سرور خانگی.

## پیش‌نیازها { #prerequisites }

**مشخصات لازم برای سرور:**

- سیستم‌عامل Debian 12، Ubuntu 22.04 یا Ubuntu 24.04 (روی Raspberry Pi OS هم کار می‌کند)
- معماری: x64 (AMD64) یا ARM64 (Raspberry Pi 4، Apple Silicon)
- حداقل: ۱ vCPU، ۱ گیگابایت رم و ۱۰ گیگابایت دیسک
- نشانی IPv4 عمومی
- نشانی IPv6 عمومی (اختیاری؛ [پشتیبانی از IPv6](#ipv6-support) را ببینید)

**دامنه (اختیاری، ولی توصیه می‌شود):**

- لازم است برای: Trojan، AnyTLS، Hysteria2، TrustTunnel، حالت CDN و تونل‌های DNS (dnstt، MasterDNS، XDNS)
- لازم نیست برای: Reality، XHTTP، Shadowsocks-2022، Snell، WireGuard، AmneziaWG، Telegram MTProxy، Lantern، پنل مدیریت، Conduit و Snowflake
- فهرست پروتکل‌به‌پروتکل: [آیا به دامنه نیاز دارم؟](DNS.md#do-i-need-a-domain)
- اگر دامنه ندارید، [حالت بدون دامنه](#domainless-mode) را ببینید

**پورت‌هایی که باید باز باشند:**

| پورت | پروتکل | سرویس | به دامنه نیاز دارد؟ |
|------|----------|---------|-----------------|
| 443/tcp | TCP | Reality (VLESS) | نه؛ با `REALITY_TARGET` یک SNI عمومی قرض می‌گیرد |
| 443/udp | UDP | Hysteria2 | بله |
| 8443/tcp | TCP | Trojan | بله |
| 8445/tcp | TCP | AnyTLS | بله |
| 8388/tcp+udp | TCP+UDP | Shadowsocks-2022 | نه |
| 8389/tcp | TCP | Snell (به‌طور پیش‌فرض خاموش) | نه |
| 4443/tcp+udp | TCP+UDP | TrustTunnel | بله |
| 2082/tcp | TCP | CDN WebSocket | بله (Cloudflare) یا نه (CloudFront) |
| 51820/udp | UDP | WireGuard | نه |
| 51821/udp | UDP | AmneziaWG | نه |
| 8080/tcp | TCP | wstunnel | نه |
| 9443/tcp | TCP | پنل مدیریت | نه |
| 9444/tcp | TCP | Grafana (مانیتورینگ) | نه |
| 993/tcp | TCP | Telegram MTProxy (telemt) | نه |
| 2096/tcp | TCP | XHTTP (VLESS+XHTTP+Reality) | نه |
| 53/udp | UDP | تونل‌های DNS: dnstt، MasterDNS و XDNS (همه از طریق dns-router روی پورت 53 مشترک‌اند) | بله |
| 8444/tcp | TCP | GooseRelay (وقتی `ENABLE_GOOSERELAY=true` باشد) | نه |
| 8446/tcp+udp | TCP+UDP | Lantern: Shadowsocks-2022 (وقتی `ENABLE_LANTERN=true` باشد) | نه |
| 8447/tcp | TCP | Lantern: Samizdat (وقتی `ENABLE_LANTERN=true` باشد) | نه |
| 8448/tcp | TCP | Lantern: Reflex (وقتی `ENABLE_LANTERN=true` باشد) | نه |
| 8449/udp | UDP | Lantern: Hysteria2 برای کلاینت‌های Hysteria2X (وقتی `ENABLE_LANTERN=true` باشد) | نه |
| 8450/tcp | TCP | Lantern: ALGeneva (وقتی `ENABLE_LANTERN=true` باشد) | نه |
| 80/tcp | TCP | Let's Encrypt | بله (هنگام راه‌اندازی) |

---

## شروع سریع { #quick-start }

!!! tip "کل نصب یک دستور است"

    ```bash
    curl -fsSL moav.sh/install.sh | bash
    ```

    این دستور Docker را نصب می‌کند، MoaV را clone می‌کند و سه چیز از شما می‌پرسد: **دامنه** (برای حالت بدون دامنه خالی بگذارید)، یک **ایمیل** برای Let's Encrypt و یک **رمز عبور مدیریت**. در پایان، نشانی پنل‌ها و رکوردهای DNS که باید اضافه کنید نمایش داده می‌شود.

اگر همین برایتان کافی است، ادامهٔ کار تا ساختن اولین کاربر را در [**شروع سریع**](quick-start.md) دنبال کنید؛ کل مسیر حدود ده دقیقه طول می‌کشد.

با ترمینال راحت نیستید؟ اپ [MoaV Deploy](deploy/index.md) همین نصب را از روی گوشی انجام می‌دهد و یک [ایجنت هوش مصنوعی](ai-agent.md) هم می‌تواند راه‌اندازی را قدم‌به‌قدم با شما پیش ببرد.

بقیهٔ این صفحه مرجع است: همهٔ گزینه‌ها، و اینکه وقتی پیش‌فرض‌ها به کارتان نمی‌آیند چه کنید.

## راه‌اندازی قدم‌به‌قدم { #step-by-step-setup }

### مرحلهٔ ۱: تهیهٔ سرور { #step-1-get-a-server }

یک ارائه‌دهندهٔ VPS انتخاب کنید و سرور بسازید:

| ارائه‌دهنده | کمترین پلن | قیمت | راهنمای استقرار |
|----------|--------------|-------|--------------|
| Hetzner | CX22 (۲ vCPU، ۴ گیگابایت) | ۵٫۳۹ یورو در ماه | [راهنمای Hetzner](DEPLOY.md#hetzner) |
| DigitalOcean | Basic (۱ vCPU، ۱ گیگابایت) | ۶ دلار در ماه | [راهنمای DigitalOcean](DEPLOY.md#digitalocean) |
| Vultr | 25GB SSD (۱ vCPU، ۱ گیگابایت) | ۵ دلار در ماه | [راهنمای Vultr](DEPLOY.md#vultr) |
| Linode | Nanode 1GB | ۵ دلار در ماه | [راهنمای Linode](DEPLOY.md#linode) |

- سایت‌های مقایسهٔ قیمت VPS: [VPS-PRICES](https://vps-prices.com/)، [VPS Price Tracker](https://vpspricetracker.com/)، [Cheap VPS Price Cheat Sheet](https://docs.google.com/spreadsheets/d/e/2PACX-1vTOC_THbM2RZzfRUhFCNp3SDXKdYDkfmccis4vxr7WtVIcPmXM-2lGKuZTBr8o_MIJ4XgIUYz1BmcqM/pubhtml)
- سرویس [Time4VPS](https://www.time4vps.com/?affid=8471): ۱ vCPU، ۱ گیگابایت رم، IPv4، ماهی ۳٫۹۹ یورو


**سرور خانگی:** یک Raspberry Pi 4 (با حداقل ۲ گیگابایت رم) یا هر لینوکس ARM64/x64 جواب می‌دهد. برای راه‌اندازی DNS پویا (dynamic DNS)، [تنظیمات DNS](DNS.md#home-server-raspberry-pi) را ببینید.


### مرحلهٔ ۲: تنظیم DNS { #step-2-configure-dns }

**قبل از** شروع راه‌اندازی، دامنه را روی IP سرورتان تنظیم کنید.

**حداقل رکوردهای DNS:**

| نوع | نام | مقدار | توضیح |
|------|------|-------|-------|
| A | @ | YOUR_SERVER_IP | دامنهٔ اصلی |

**رکوردهای تکمیلی (برای همهٔ قابلیت‌ها):**

| نوع | نام | مقدار | توضیح |
|------|------|-------|-------|
| A | dns | YOUR_SERVER_IP | برای واگذاری NS تونل‌های DNS |
| NS | t | dns.yourdomain.com | زیردامنهٔ تونل dnstt |
| NS | s | dns.yourdomain.com | زیردامنهٔ تونل Slipstream. **در نسخهٔ 2.5.0 منسوخ شده** و دیگر مسیردهی نمی‌شود: در نصب‌های جدید آن را نسازید |
| NS | m | dns.yourdomain.com | زیردامنهٔ تونل MasterDNS |
| NS | x | dns.yourdomain.com | زیردامنهٔ تونل XDNS |
| A | cdn | YOUR_SERVER_IP | حالت CDN (در Cloudflare: **Proxied**، ابر نارنجی) |

**مهم:** در Cloudflare، رکورد اصلی `@` باید روی **DNS only** (ابر خاکستری) باشد. فقط رکورد `cdn` باید **Proxied** (ابر نارنجی) باشد.

**حالت CDN** (قرار دادن VLESS+WebSocket پشت Cloudflare یا AWS CloudFront) راهنمای کامل خودش را دارد، از جمله ساخت distribution در CloudFront: [تنظیمات DNS ← حالت CDN](DNS.md#cdn-mode). این حالت به‌طور پیش‌فرض خاموش است (`ENABLE_CDN=false`).

دستورالعمل هر ارائه‌دهنده در [تنظیمات DNS](DNS.md) آمده است.

**بررسی درستی DNS:**
```bash
dig +short yourdomain.com
# باید IP سرورتان را برگرداند

# یا از بررسی DNS داخلی MoaV استفاده کنید (بعد از نصب):
moav doctor dns
```

### مرحلهٔ ۳: نصب MoaV { #step-3-install-moav }

با SSH وارد سرور شوید و این دستور را اجرا کنید:

```bash
curl -fsSL moav.sh/install.sh | bash
```

این دستور این‌ها را نصب می‌کند:

- Docker و Docker Compose
- Git و qrencode
- خود MoaV در مسیر `/opt/moav`
- دستور `moav` (در کل سیستم در دسترس است)

**نصب دستی** (اگر ترجیح می‌دهید):
```bash
# نصب Docker
curl -fsSL https://get.docker.com | sh

# نصب وابستگی‌ها
apt install -y git qrencode

# دریافت (clone) مخزن MoaV
git clone https://github.com/MotherofallVPNs/moav.git /opt/moav
cd /opt/moav
```

### مرحلهٔ ۴: پیکربندی محیط { #step-4-configure-environment }

```bash
cd /opt/moav
cp .env.example .env
nano .env
```

**تنظیمات الزامی:**

```bash
# دامنهٔ شما (باید با DNS مرحلهٔ ۲ یکی باشد)
DOMAIN=yourdomain.com

# ایمیل برای گواهی‌های Let's Encrypt
ACME_EMAIL=you@example.com

# رمز عبور پنل مدیریت (حتماً عوضش کنید!)
ADMIN_PASSWORD=your-secure-password
```

**تنظیمات اختیاری:**

```bash
# IP سرور (اگر خالی باشد خودکار تشخیص داده می‌شود)
SERVER_IP=

# تعداد کاربران اولیه‌ای که هنگام bootstrap ساخته می‌شوند
INITIAL_USERS=1

# هدف Reality (سایتی که سرور خودش را جای آن جا می‌زند)
# گزینه‌های خوب: dl.google.com، www.apple.com، www.doi.org
REALITY_TARGET=dl.google.com:443

# حالت CDN. به‌طور پیش‌فرض خاموش است: لینک CDN فقط وقتی کار می‌کند که رکورد پروکسی شده و
# پورتش بازنویسی شده باشد؛ پس وقتی این‌ها آماده شد ENABLE_CDN=true بگذارید. متغیر CDN_SUBDOMAIN
# رکوردی است که پروکسی می‌کنید (Cloudflare)؛ متغیرهای CDN_ADDRESS و CDN_SNI میزبانی را که
# کلاینت‌ها به آن وصل می‌شوند عوض می‌کنند و CloudFront هم همین‌طور پیکربندی می‌شود.
ENABLE_CDN=true
CDN_SUBDOMAIN=cdn
CDN_ADDRESS=
CDN_SNI=
CDN_TRANSPORT=ws

# فعال یا غیرفعال کردن سرویس‌ها
ENABLE_REALITY=true
ENABLE_TROJAN=true
ENABLE_HYSTERIA2=true
ENABLE_ANYTLS=false
ENABLE_SS=true
ENABLE_XHTTP=true
ENABLE_WIREGUARD=true
ENABLE_AMNEZIAWG=true
ENABLE_TELEMT=true
ENABLE_DNSTT=true
ENABLE_SLIPSTREAM=false        # در 2.5.0 منسوخ شده: دیگر مسیردهی نمی‌شود؛ از MasterDNS یا dnstt استفاده کنید
ENABLE_MASTERDNS=true
ENABLE_XDNS=true
ENABLE_TRUSTTUNNEL=true
ENABLE_GOOSERELAY=false
ENABLE_LANTERN=false           # آزمایشی و اختیاری: کلاینت lantern-box لازم دارد (لینوکس/macOS)
ENABLE_CONDUIT=true
ENABLE_ADMIN_UI=true
```

### مرحلهٔ ۵: اجرای bootstrap { #step-5-run-bootstrap }

با این دستور MoaV مقداردهی اولیه می‌شود (کلیدها ساخته، گواهی‌ها گرفته و کاربران ایجاد می‌شوند):

```bash
moav bootstrap
# یا به‌صورت دستی:
docker compose --profile setup run --rm bootstrap
```

در این مرحله:

1. جفت‌کلیدهای Reality و dnstt ساخته می‌شوند
2. گواهی TLS از Let's Encrypt گرفته می‌شود
3. کلیدهای سرور WireGuard ساخته می‌شوند
4. کاربران اولیه ایجاد می‌شوند (پیش‌فرض: ۵)
5. بستهٔ هر کاربر با کانفیگ‌ها و کدهای QR ساخته می‌شود

> وقتی دامنه پرسیده می‌شود، هر شکلی از آن قبول است (`example.com`، `https://example.com/` و `example.com:443` همه کار می‌کنند). اگر وسط کار متوقف شدید، با اجرای دوبارهٔ `moav bootstrap` کار از همان‌جا ادامه پیدا می‌کند.

<video class="moav-demo" controls preload="none" poster="https://moav.sh/demos/setup.jpg">
  <source src="https://moav.sh/demos/setup.webm" type="video/webm">
  <a href="https://moav.sh/demos/setup.webm">تماشای ویدیوی bootstrap</a>
</video>
<span class="moav-demo-caption">مراحل bootstrap: پرسیدن دامنه، ساخت کلیدها، صدور گواهی و اولین کاربران، در ۲۴ ثانیه (۱٫۷ مگابایت).</span>

**آماده‌سازی برای تونل DNS** (اختیاری):

اگر می‌خواهید از تونل DNS استفاده کنید، اول پورت 53 را آزاد کنید:
```bash
# توقف systemd-resolved (پورت 53 را اشغال می‌کند)
systemctl stop systemd-resolved
systemctl disable systemd-resolved

# تنظیم مستقیم DNS
echo -e "nameserver 1.1.1.1\nnameserver 8.8.8.8" > /etc/resolv.conf
```

### مرحلهٔ ۶: راه‌اندازی سرویس‌ها { #step-6-start-services }

<video class="moav-demo" controls preload="none" poster="https://moav.sh/demos/services.jpg">
  <source src="https://moav.sh/demos/services.webm" type="video/webm">
  <a href="https://moav.sh/demos/services.webm">تماشای ویدیوی مدیریت سرویس‌ها</a>
</video>
<span class="moav-demo-caption">راه‌اندازی سرویس‌ها و خواندن جدول وضعیت، در ۲۶ ثانیه (۱٫۳ مگابایت).</span>

```bash
# راه‌اندازی همهٔ سرویس‌ها
moav start

# یا فقط پروفایل‌های مشخص
moav start proxy admin          # پروکسی اصلی + پنل
moav start proxy admin wireguard # به‌اضافهٔ WireGuard
moav start all                   # همه‌چیز
```

جدول کامل پروفایل‌ها، سرویس‌ها و متغیرهای `ENABLE_*` در [مرجع خط فرمان ← پروفایل‌ها](CLI.md#profiles) آمده است. پروفایل‌های رایج: `proxy`، `xhttp`، `wireguard`، `amneziawg`، `dnstunnel`، `trusttunnel`، `telegram`، `admin`، `conduit`، `snowflake`، `gooserelay`، `lantern` و `monitoring`. از نسخهٔ 1.8.2 به بعد، `moav start` پروفایل‌هایی را که `ENABLE_*` آن‌ها در `.env` برابر `false` است کنار می‌گذارد؛ سرویس غیرفعال هیچ‌وقت اشتباهی بالا نمی‌آید.

**باز کردن پورت‌ها در فایروال:**
```bash
# سرویس‌های پروکسی
ufw allow 443/tcp    # Reality
ufw allow 443/udp    # Hysteria2
ufw allow 8443/tcp   # Trojan
ufw allow 8445/tcp   # AnyTLS
ufw allow 8388       # Shadowsocks-2022
ufw allow 8389/tcp   # Snell (فقط اگر ENABLE_SNELL=true باشد)

# TrustTunnel
ufw allow 4443/tcp   # HTTP/2
ufw allow 4443/udp   # HTTP/3 (QUIC)

# CDN (در صورت استفاده)
ufw allow 2082/tcp   # CDN WebSocket

# WireGuard
ufw allow 51820/udp  # مستقیم
ufw allow 8080/tcp   # wstunnel

# AmneziaWG
ufw allow 51821/udp   # WireGuard مبهم‌سازی‌شده

# XHTTP
ufw allow 2096/tcp   # VLESS+XHTTP+Reality

# Lantern (فقط اگر ENABLE_LANTERN=true باشد)
ufw allow 8446       # Shadowsocks-2022 (TCP+UDP)
ufw allow 8447/tcp   # Samizdat
ufw allow 8448/tcp   # Reflex
ufw allow 8449/udp   # Hysteria2 (کلاینت‌های Hysteria2X)
ufw allow 8450/tcp   # ALGeneva

# تونل DNS
ufw allow 53/udp

# پنل مدیریت
ufw allow 9443/tcp

# مانیتورینگ (Grafana)
ufw allow 9444/tcp
```

**بررسی سرویس‌ها:**
```bash
moav status
moav doctor              # اجرای همهٔ بررسی‌های عیب‌یابی
```

### مرحلهٔ ۷: دانلود بسته‌های کاربران { #step-7-download-user-bundles }

<video class="moav-demo" controls preload="none" poster="https://moav.sh/demos/user-bundles.jpg">
  <source src="https://moav.sh/demos/user-bundles.webm" type="video/webm">
  <a href="https://moav.sh/demos/user-bundles.webm">تماشای ویدیوی بستهٔ کاربر</a>
</video>
<span class="moav-demo-caption">محتوای یک بسته: راهنمای اتصال، کانفیگ‌های هر پروتکل و کدهای QR، در ۱۴ ثانیه (۹۴۸ کیلوبایت).</span>

بسته‌های کاربران در `outputs/bundles/` آماده‌اند:

```bash
ls outputs/bundles/
# user01/ user02/ user03/ user04/ user05/
```

**محتوای هر بسته:**

- `README.html`: راهنمای کاربر (انگلیسی و فارسی)
- `reality.txt`: لینک اتصال Reality و کد QR
- `trojan.txt`: لینک اتصال Trojan
- `anytls.txt`: لینک اتصال AnyTLS (اگر `ENABLE_ANYTLS=false`)
- `shadowsocks.txt` / `shadowsocks-qr.png`: نشانی `ss://` برای Shadowsocks-2022 و کد QR
- `snell.txt` / `snell-qr.png`: کانفیگ Snell (برای Surge و Clash.Meta؛ فقط اگر `ENABLE_SNELL=true` باشد)
- `hysteria2.txt`: لینک اتصال Hysteria2
- `cdn-vless.txt`: لینک اتصال CDN (اگر CDN_DOMAIN تنظیم شده باشد)
- `wireguard.conf`: کانفیگ WireGuard و کد QR
- `wireguard-wstunnel.conf`: کانفیگ WireGuard روی WebSocket
- `amneziawg.conf`: کانفیگ AmneziaWG (اگر فعال باشد)
- `trusttunnel.txt`: اطلاعات ورود TrustTunnel (اگر فعال باشد)
- `xhttp.txt`: لینک اتصال XHTTP (اگر فعال باشد)
- `lantern.json`: کانفیگ Lantern برای کلاینت lantern-box؛ فقط روی لینوکس و macOS کار می‌کند و کد QR یا لینک اتصال ندارد (فقط اگر `ENABLE_LANTERN=true` باشد)
- `dnstt-instructions.txt`: راهنمای تونل DNS

**راه‌های دانلود:**

**۱. پنل مدیریت (ساده‌ترین راه):**

1. نشانی `https://your-server:9443` را در مرورگر باز کنید
2. با **هر نام کاربری** و مقدار `ADMIN_PASSWORD` وارد شوید؛ فقط رمز عبور بررسی می‌شود
3. در بخش «User Bundles»، کنار هر کاربری که می‌خواهید روی **Download** بزنید

**ساختن کاربر از داخل پنل:**

1. در بخش User Bundles روی **+ Create User** بزنید
2. یک نام کاربری وارد کنید (مثلاً `alice`)
3. برای ساختن چند کاربر، تیک **Batch** را بزنید و تعداد را وارد کنید؛ کاربرانی مثل `alice_01` و `alice_02` ساخته می‌شوند
4. روی **Create** بزنید و صبر کنید تا کار تمام شود

**۲. ساختن فایل zip:**
```bash
moav user package user01
# خروجی: outputs/bundles/user01.zip
```

**۳. دانلود با SCP:**
```bash
# از کامپیوتر خودتان
scp root@YOUR_SERVER:/opt/moav/outputs/bundles/user01.zip ./
# یا کل پوشه
scp -r root@YOUR_SERVER:/opt/moav/outputs/bundles/user01 ./user01-bundle/
```

### مرحلهٔ ۸: رساندن بسته به کاربران { #step-8-distribute-to-users }

بسته را (یا فقط README.html و فایل‌های پروتکل‌های لازم را) برای کاربران بفرستید.

**راه‌های امن ارسال:**

- **حضوری**: امن‌ترین راه. کد QR را نشان دهید یا با AirDrop بفرستید
- **Signal**: فایل‌ها را با پیام‌های محوشونده بفرستید
- **ایمیل رمزنگاری‌شده**: با PGP یا از ProtonMail به ProtonMail

**از این‌ها پرهیز کنید:**

- ایمیل رمزنگاری‌نشده
- لینک‌های عمومی اشتراک فایل
- پیامک و چت‌های معمولی تلگرام

کاربران برای دیدن راهنما و کدهای QR، فایل `README.html` را در مرورگرشان باز می‌کنند.

---

## حالت بدون دامنه { #domainless-mode }

اگر `DOMAIN=` را در `.env` خالی بگذارید، MoaV فقط پروتکل‌هایی را راه می‌اندازد که به گواهی نیاز ندارند.
اینکه کدام پروتکل‌ها هستند، چه پورت‌هایی باید فوروارد شوند و سرور خانگی یا IP پویا چه ملاحظاتی دارد، همه در
**[تنظیمات DNS ← بدون دامنه](DNS.md#without-a-domain)** آمده است.

افزودن دامنه در آینده چیزی را خراب نمی‌کند: به `DOMAIN=` مقدار بدهید و `moav bootstrap` را اجرا کنید. کاربران فعلی همچنان
وصل می‌مانند و پروتکل‌های جدید را با بستهٔ بعدی‌شان می‌گیرند.

## حالت پشت CDN (Cloudflare) { #cdn-fronted-mode-cloudflare }

در حالت CDN، ترافیک VLESS+WebSocket پشت یک CDN قرار می‌گیرد تا به نظر برسد کلاینت با Cloudflare یا AWS حرف می‌زند.

رکوردهای DNS، دو تنظیم اجباری Cloudflare (یعنی Origin Rule به پورت 2082 و SSL/TLS در حالت
Flexible)، جایگزین AWS CloudFront که به دامنه نیاز ندارد و جدول تشخیص خطاهای `521`/`525`
همه در **[تنظیمات DNS ← حالت CDN](DNS.md#cdn-mode)** و تب‌های ارائه‌دهنده‌ها در کنار آن آمده‌اند.

آنچه اینجا می‌ماند سمت MoaV است، یعنی متغیرهای `.env`:

| متغیر | کاربرد |
|---|---|
| `ENABLE_CDN` | کلید اصلی لینک‌های CDN که **به‌طور پیش‌فرض `false` است**. وقتی رکورد پروکسی شد و به `PORT_CDN` بازنویسی شد روشنش کنید؛ با `moav doctor dns` بررسی کنید |
| `CDN_SUBDOMAIN` | زیردامنه‌ای در Cloudflare که پشت CDN قرار می‌گیرد (پیش‌فرض `cdn`)؛ هنگام استفاده از CloudFront خالی بگذارید |
| `CDN_DOMAIN` | مقدار اختیاری برای جایگزین کردن نام میزبانی که CDN سرویس می‌دهد. اگر تنظیم نشود از `CDN_SUBDOMAIN` + `DOMAIN` ساخته می‌شود و به همین دلیل در `.env.example` نیست؛ برای CloudFront آن را صریح تنظیم کنید (`d123.cloudfront.net`) |
| `CDN_ADDRESS` | نشانی‌ای که کلاینت‌ها واقعاً به آن وصل می‌شوند؛ برای پنهان ماندن بیشتر روی `www.yourdomain.com` بگذارید |
| `CDN_SNI` | مقدار SNI که کلاینت ارائه می‌کند |
| `CDN_TRANSPORT` | مقدار `ws` (پیش‌فرض، و برای CloudFront **الزامی**) یا `httpupgrade` |
| `CDN_WS_PATH` | خودکار با ۴۸ بیت آنتروپی ساخته می‌شود؛ آن را مثل یک مقدار محرمانه نگه دارید |

بعد از تغییر هر کدام از این‌ها، `moav bootstrap` را اجرا کنید تا پیکربندی دوباره ساخته شود و بعد `moav regenerate-users` را، تا
بسته‌های فعلی لینک CDN جدید را داشته باشند.

## انتخاب هدف Reality (SNI) { #choosing-a-reality-target-sni }

پروتکل‌های Reality (یعنی VLESS+Reality و XHTTP+Reality) هنگام هندشیک TLS خودشان را جای یک وب‌سایت معتبر جا می‌زنند. **هدف Reality** (Reality target، که به آن SNI هم می‌گویند) دامنه‌ای است که پروکسی شما وانمود می‌کند همان است. آنچه DPI می‌بیند یک اتصال TLS عادی به آن دامنه است، نه یک پروکسی.

### الزامات { #requirements }

دامنهٔ هدف **باید** از این‌ها پشتیبانی کند:

- **TLS 1.3**: برای هندشیک Reality لازم است
- **HTTP/2 (h2)**: برای مذاکرهٔ ALPN لازم است

### بررسی یک هدف { #how-to-verify-a-target }

هر دامنه را **از روی سرورتان** امتحان کنید (نه از کامپیوتر خودتان؛ بعضی دامنه‌ها محدودیت جغرافیایی دارند):

```bash
curl -vsI --tlsv1.3 --http2 https://TARGET_DOMAIN 2>&1 | grep -iE "SSL|ALPN|TLSv1.3"
```

**خروجی مطلوب** (هم TLS 1.3 و هم h2؛ متن دقیق در نسخه‌های مختلف curl فرق می‌کند):
```
* SSL connection using TLSv1.3 / TLS_AES_256_GCM_SHA384
* ALPN: server accepted h2
```

اگر هیچ خروجی‌ای نگرفتید یا اتصال بلافاصله بسته شد، آن دامنه یا از TLS 1.3/H2 پشتیبانی نمی‌کند یا از سرور شما در دسترس نیست؛ از آن استفاده نکنید.

### انتخاب هدف مناسب { #choosing-a-good-target }

**برای مناطق زیر سانسور (ایران، چین، روسیه و مانند این‌ها):**

سراغ هدف‌های شناخته‌شده‌ای مثل `google.com` یا `microsoft.com` نروید: سانسورگرها این‌ها را به‌شدت زیر نظر دارند و می‌توانند با مقایسهٔ هندشیک شما با سایت واقعی، Reality را تشخیص دهند.

به‌جایش دامنه‌ای انتخاب کنید که:

1. **در داخل کشور پرکاربرد باشد**: مسدود کردنش خسارت جانبی داشته باشد (بانک‌ها، فین‌تک، فروشگاه‌های اینترنتی)
2. **ترافیک TLS سنگینی داشته باشد**: اتصال شما میان میلیون‌ها کاربر واقعی گم شود
3. **هدف رایجی برای پروکسی نباشد**: شناسایی هدف‌های تازه از روی اثر انگشت سخت‌تر است

**نمونه‌هایی برای ایران:**

| دامنه | دلیل |
|--------|-----|
| `blubank.com` | اپ بزرگ فین‌تک با ترافیک بالا که به‌راحتی نمی‌شود مسدودش کرد |
| `divar.ir` | سایت پرطرفدار آگهی و نیازمندی‌ها |
| `snapp.ir` | اپ تاکسی اینترنتی (مثل Uber) |

**عمومی (نه چندان بهینه، ولی تقریباً همه‌جا سازگار):**

| دامنه | توضیح |
|--------|-------|
| `dl.google.com` | پیش‌فرض؛ همه‌جا کار می‌کند ولی شناخته‌شده است |
| `www.doi.org` | دانشگاهی و کم‌سروصدا |
| `gateway.icloud.com` | سرویس‌های اپل |

> **نکته:** بهترین هدف دامنه‌ای است که مسدود کردنش برای ISP شما بیش از حد گران تمام شود. مسدود کردن سایت یک بانک داخلی سخت‌تر از مسدود کردن یک شرکت فناوری خارجی است.

### پیکربندی { #configuration }

```bash
# در .env؛ برای sing-box (Reality VLESS)
REALITY_TARGET=blubank.com:443

# برای Xray-core (XHTTP)؛ می‌تواند با sing-box فرق داشته باشد
XHTTP_REALITY_TARGET=blubank.com:443
```

بعد از تغییر هدف، bootstrap را دوباره اجرا کنید و بسته‌های کاربران را از نو بسازید:
```bash
moav bootstrap
moav user regenerate
```

> **توجه:** دو متغیر `REALITY_TARGET` و `XHTTP_REALITY_TARGET` از هم مستقل‌اند؛ می‌توانید برای هر پروتکل هدف جداگانه‌ای بگذارید تا اثر انگشتتان متنوع‌تر شود.

---

## مدیریت کاربران { #managing-users }

=== "خط فرمان"
    ```bash
    moav user add alice              # ساختن کاربر (کلیدها، کانفیگ‌ها، کدهای QR)
    moav user add alice --package    # ...و ساختن فایل zip آمادهٔ ارسال
    moav user add --batch 10         # ساختن گروهی
    moav user list                   # فهرست کاربران
    moav user base64 alice           # رشتهٔ اشتراک (subscription) همان کاربر
    moav user revoke alice           # قطع دسترسی (برگشت‌ناپذیر)
    moav regenerate-users            # بازسازی همهٔ بسته‌ها از روی state؛ کلیدها عوض نمی‌شوند
    ```

    بسته‌ها در مسیر `outputs/bundles/<user>/` ساخته می‌شوند. همهٔ گزینه‌ها و زیردستورها: **[مرجع خط فرمان](CLI.md)**.

=== "با گوشی"
    در [MoaV Deploy](deploy/index.md) سرورتان را باز کنید و به **Users** بروید.

    - گزینهٔ **Add user** کاربر را می‌سازد؛ وقتی سرور بسته‌اش را ساخت، در فهرست عبارت **Bundle ready** را می‌بینید.
    - کاربر را باز کنید و روی **Download connection bundle** بزنید تا هر لینک اتصال به شکل کد QR نمایش داده شود، یا با **Share .zip** کل بسته را از گوشی بفرستید.
    - گزینهٔ **Regenerate users** در بخش **Services** همهٔ بسته‌ها را از نو می‌سازد.

## مدیریت سرویس‌ها { #service-management }

=== "خط فرمان"
    ```bash
    moav status                      # وضعیت سلامت هر کانتینر و پروفایل‌هایی که بالا هستند
    moav start [service|profile]     # دستور 'moav start all' همه‌چیز را بالا می‌آورد
    moav stop  [service]
    moav restart [service]
    moav logs [service]              # وقتی چیزی درست کار نمی‌کند، اول اینجا را نگاه کنید
    moav doctor                      # عیب‌یابی: DNS، پورت‌ها، گواهی‌ها، منابع
    ```

    پروفایل‌ها سرویس‌ها را دسته‌بندی می‌کنند (`proxy`، `wireguard`، `amneziawg`، `dnstunnel`، `trusttunnel`، `xhttp`،
    `telegram`، `admin`، `conduit`، `snowflake` و `monitoring`). جزئیات کامل: **[مرجع خط فرمان](CLI.md)**.

=== "با گوشی"
    در [MoaV Deploy](deploy/index.md)، بخش **Services** نشان می‌دهد چند سرویس در حال اجراست و گزینه‌های **Start all**، **Restart all** و **Stop all** را دارد؛ همین کارها برای تک‌تک سرویس‌ها هم ممکن است. بخش **Health** دستور `moav doctor` را اجرا می‌کند و نتیجهٔ هر بررسی را با یکی از سه وضعیت pass، warn یا fail نشان می‌دهد.

## انتقال به سرور جدید { #server-migration }

از پیکربندی MoaV خروجی بگیرید و آن را به سرور جدید منتقل کنید.

**خروجی گرفتن (export):**
```bash
moav export
# خروجی: moav-backup-YYYYMMDD_HHMMSS.tar.gz
```

شامل: `.env`، کلیدها، اطلاعات ورود کاربران و بسته‌ها.

**وارد کردن روی سرور جدید (import):**
```bash
# ۱. نصب MoaV روی سرور جدید (مرحله‌های ۱ تا ۳)

# ۲. کپی نسخهٔ پشتیبان به سرور جدید
scp moav-backup-*.tar.gz root@NEW_SERVER:/opt/moav/

# ۳. وارد کردن
cd /opt/moav
moav import moav-backup-*.tar.gz

# ۴. به‌روزرسانی به IP جدید
moav migrate-ip $(curl -s https://api.ipify.org)

# ۵. به‌روزرسانی DNS تا به سرور جدید اشاره کند

# ۶. راه‌اندازی سرویس‌ها
moav start
```

---

## پشتیبانی از IPv6 { #ipv6-support }

در MoaV می‌توان IPv4 و IPv6 را هم‌زمان داشت (dual-stack). وقتی این حالت فعال باشد، بسته‌های کاربران هر دو گزینهٔ اتصال IPv4 و IPv6 را دارند.

**فعال کردن:**

1. روی VPS خود IPv6 را فعال کنید (معمولاً در پنل کنترل ارائه‌دهنده)
2. بررسی کنید: `curl -6 -s https://api6.ipify.org`
3. اگر MoaV از قبل راه‌اندازی شده، بسته‌ها را از نو بسازید: `moav regenerate-users`

**غیرفعال کردن:**
```bash
# در .env
SERVER_IPV6=disabled
```

**توجه:** IPv6 اختیاری است. در بیشتر مناطق زیر سانسور IPv6 چندان رایج نیست؛ داشتنش خوب است، ولی برای عبور از فیلترینگ حیاتی نیست.

---

## اهدای پهنای باند (Conduit و Snowflake) { #bandwidth-donation-conduit-snowflake }

با اهدای پهنای باند به دیگران کمک کنید از سانسور عبور کنند. هر دو سرویس می‌توانند هم‌زمان اجرا شوند.

**Psiphon Conduit**: اهدای پهنای باند به شبکهٔ رلهٔ Psiphon (با میلیون‌ها کاربر در سراسر جهان):
```bash
# شروع
moav start conduit

# تنظیم پهنای باند و حداکثر تعداد کلاینت (تعاملی)
moav donate setup    # گزینهٔ 2 را انتخاب کنید: Conduit

# نمایش دیپ‌لینک و کد QR برای Ryve (برای ثبت در اپ Ryve)
moav donate info

# دیدن آمار (کلاینت‌های متصل، پهنای باند اهداشده)
moav donate status
```

**Tor Snowflake**: اهدای پهنای باند در نقش پروکسی Snowflake برای Tor:
```bash
# شروع
moav start snowflake

# تنظیم پهنای باند و ظرفیت (تعاملی)
moav donate setup    # گزینهٔ 3 را انتخاب کنید: Snowflake

# دیدن آمار (تعداد کسانی که سرویس گرفته‌اند، پهنای باند عبورداده‌شده)
moav donate status
```

**پیکربندی در `.env`:**
```bash
CONDUIT_BANDWIDTH=100              # سقف به مگابیت بر ثانیه (پیش‌فرض: 100)
CONDUIT_MAX_COMMON_CLIENTS=200     # حداکثر کلاینت هم‌زمان (پیش‌فرض: 200)
SNOWFLAKE_BANDWIDTH=5              # سقف به مگابیت بر ثانیه (پیش‌فرض: 5)
SNOWFLAKE_CAPACITY=50              # حداکثر کلاینت هم‌زمان (پیش‌فرض: 50)
```

تغییراتی که با `moav donate setup` می‌دهید در `.env` نوشته می‌شود و سرویس خودکار ری‌استارت می‌شود.

---

## اهدای کانفیگ به MahsaNet { #mahsanet-config-donation }

> اهدای کانفیگ راهی برای حمایت از شبکه است، نه یکی از مراحل راه‌اندازی؛ این بخش بعداً به یک صفحهٔ جداگانهٔ «حمایت» منتقل می‌شود. فعلاً اینجا مانده چون آن صفحه هنوز وجود ندارد.

کانفیگ‌های VPN سرورتان را به [MahsaServer.com](https://www.mahsaserver.com/) اهدا کنید؛ سکویی غیرمتمرکز برای اشتراک کانفیگ که پشتوانهٔ اپ Mahsa VPN است (با بیش از ۱۲ میلیون کاربر در ایران). کاربران Mahsa VPN مستقیم به کانفیگ‌های اهدایی شما وصل می‌شوند.

### پیش‌نیازها { #prerequisites_1 }

1. در [mahsaserver.com](https://www.mahsaserver.com/) **ثبت‌نام کنید** و ایمیلتان را تأیید کنید
2. **اهداکنندهٔ تأییدشده شوید**: فرم اهداکنندهٔ تأییدشده را در وب‌سایت پر کنید
3. در [mahsaserver.com/user/api](https://www.mahsaserver.com/user/api) **یک کلید API بسازید**

### راه‌اندازی { #setup }

```bash
# تنظیم کلید API (تعاملی؛ کلید را اعتبارسنجی می‌کند)
moav donate setup    # گزینهٔ 1 را انتخاب کنید: MahsaNet
```

یا دستی به `.env` اضافه کنید:
```bash
MAHSANET_API_KEY=your_api_key_here
```

### پیکربندی { #configuration_1 }

در `.env` تنظیم کنید:

```bash
# پروتکل‌هایی که اهدا می‌شوند (با فاصله از هم جدا کنید)
# پشتیبانی‌شده: reality, hysteria2, trojan, cdn, xhttp, telegram
MAHSANET_PROTOCOLS="reality hysteria2"

# مقدار pool مشخص می‌کند کانفیگ‌ها کجای اپ Mahsa VPN نمایش داده شوند
# گزینه‌ها: mahsa (پیش‌فرض)، warp، popup، telegram
# توجه: کانفیگ‌های پروتکل telegram، مستقل از این تنظیم، همیشه به pool «telegram» فرستاده می‌شوند
MAHSANET_POOL=mahsa
```

**نکته‌هایی دربارهٔ پروتکل‌ها:**

- `reality`: همان VLESS+Reality؛ بدون دامنه کار می‌کند و توصیه می‌شود
- `hysteria2`: مبتنی بر QUIC و سریع؛ دامنه و UDP لازم دارد
- `trojan`: مبتنی بر TLS؛ دامنه لازم دارد
- `cdn`: همان VLESS+WS از طریق Cloudflare؛ به راه‌اندازی CDN نیاز دارد
- `xhttp`: همان VLESS+XHTTP+Reality با Xray-core؛ به پروفایل xhttp نیاز دارد
- `telegram`: لینک Telegram MTProxy؛ خودکار به pool «telegram» می‌رود

### اهدای کانفیگ‌ها { #donating-configs }

```bash
# ساختن کاربران جدید و اهدای کانفیگ‌هایشان
moav donate

# این‌ها از شما پرسیده می‌شود:
#   - تعداد کاربرانی که ساخته می‌شوند (پیش‌فرض: 1)
#   - پیشوند نام کاربری (پیش‌فرض: mahsa)
```

این دستور کاربران اختصاصی می‌سازد (مثلاً `mahsa01` و `mahsa02`) و لینک‌های اتصال کانفیگ‌هایشان را به MahsaNet می‌فرستد.

### مدیریت اهداها { #managing-donations }

```bash
# نمایش وضعیت همهٔ سرویس‌های اهدا (آمار MahsaNet + Conduit + Snowflake)
moav donate status

# فهرست کانفیگ‌هایی که به MahsaNet اهدا کرده‌اید
moav donate list

# انتخاب و حذف کانفیگ‌های مشخص
moav donate delete

# حذف همهٔ کانفیگ‌های اهدایی از MahsaNet
moav donate remove
```

### پنل مدیریت { #admin-dashboard }

وقتی `MAHSANET_API_KEY` تنظیم شده باشد، پنل مدیریت بخشی به نام **MahsaNet** نشان می‌دهد که در آن می‌توانید:

- آمار اهدا را ببینید (کل کانفیگ‌ها، فعال‌ها و غیرفعال‌ها)
- کانفیگ جدید اهدا کنید (با انتخاب تعداد، پیشوند و پروتکل)
- همهٔ کانفیگ‌های اهدایی را با وضعیت سلامت و تعداد دفعات استفاده ببینید
- بخش را جمع کنید تا فقط یک خط خلاصه بماند

### سازوکار { #how-it-works }

1. دستور `moav donate` با همان روال استاندارد ساخت کاربر، کاربران جدید MoaV می‌سازد
2. برای هر کاربر، فایل‌های لینک اتصال را می‌خواند (مثلاً `reality.txt` و `hysteria2.txt`)
3. هر لینک اعتبارسنجی می‌شود (پیشوند، ساختار و طول درست)
4. لینک‌ها به‌عنوان کانفیگ اهدایی به API شبکهٔ MahsaNet فرستاده می‌شوند
5. از آن پس کاربران Mahsa VPN در سراسر جهان می‌توانند از طریق سرور شما وصل شوند

---

## مانیتورینگ (Grafana + Prometheus) { #monitoring-grafana-prometheus }

مجموعهٔ اختیاری Grafana + Prometheus. با `ENABLE_MONITORING=true` فعالش کنید (نصب‌کننده روی سرورهایی که بیش از
حدود ۱ گیگابایت رم دارند آن را پیش‌فرض روشن می‌کند) و با `moav start monitoring` راهش بیندازید.

داشبوردها، exporter‌ها، راه دسترسی به Grafana و گزینهٔ شتاب‌گرفته با CDN در
**[مانیتورینگ](MONITORING.md)** توضیح داده شده‌اند.

## به‌روزرسانی MoaV { #updating-moav }

```bash
moav update                   # نسخهٔ جدید را می‌گیرد؛ هنوز چیزی ساخته یا ری‌استارت نمی‌شود
moav apply                    # اعمال تغییرات: ساخت ایمیج‌ها، تازه کردن بسته‌ها، بازسازی کانتینرها
moav update --apply           # یا هر دو با هم
```

دستورهای `moav apply` و `moav update --apply` **از نسخهٔ 2.5.1 در دسترس‌اند**. دستور `moav apply` هیچ سؤالی نمی‌پرسد و اجرای دوباره‌اش بی‌خطر است؛ `moav update` هم در پایان به همین دستور اشاره می‌کند. سروری که روی 2.5.0 یا قدیمی‌تر است هنوز `--apply` را نمی‌شناسد: اول `moav update` و بعد `moav apply` را اجرا کنید. همهٔ گزینه‌ها و کدهای خروج: [مرجع خط فرمان](CLI.md#moav-apply).

**بعد از به‌روزرسانی، کانتینرها پشت‌سرهم ری‌استارت می‌شوند** (admin، Prometheus یا dns-router با خطای «Permission denied»)؟ با `moav doctor perms` بررسی کنید، با `moav doctor perms --fix` نسخهٔ محلی مخزن (checkout) را تعمیر کنید و بعد `moav apply` را اجرا کنید. جزئیات: [عیب‌یابی](TROUBLESHOOTING.md#containers-restart-in-a-loop-with-permission-denied-after-an-update).

??? warning "قدیمی (پیش از 2.5.1): مراحل دستی به‌روزرسانی. در نسخه‌های بعدی حذف می‌شود."
    فقط برای نصبی که روی 2.5.0 یا قدیمی‌تر مانده (مثلاً روی یک تگ قدیمی ثابت شده) و `moav apply` ندارد. بعد از `moav update`، مراحلی را که خودش چاپ می‌کند به‌ترتیب اجرا کنید:

    ```bash
    moav build                    # ساخت ایمیج‌های جدید (به آنچه در حال اجراست دست نمی‌زند)
    moav bootstrap                # فقط اگر به‌روزرسانی بگوید قالب‌های کانفیگ تغییر کرده‌اند
    moav regenerate-users         # فقط اگر به‌روزرسانی بگوید بسته‌های کاربران را تازه کنید
    moav start                    # بازسازی کانتینرها روی ایمیج‌های جدید
    ```

    یا اصلاً بدون استفاده از `moav`:

    ```bash
    cd /opt/moav
    git pull
    docker compose --profile all build
    moav restart
    ```

    از 2.5.1 به بعد، `moav apply` همهٔ این‌ها را با یک دستور انجام می‌دهد.

<!-- LEGACY-PRE-2.5.1: remove together with the other legacy update guidance (MoaV CHANGELOG 2.5.1, Deprecated) -->

### تغییرات ناسازگار (breaking changes) { #breaking-changes }

بعضی به‌روزرسانی‌ها تغییرات ناسازگاری دارند که بازسازی کانفیگ‌ها را لازم می‌کند. برای اطلاع از این تغییرات، [CHANGELOG](https://github.com/MotherofallVPNs/moav/blob/main/CHANGELOG.md) را ببینید.

**اگر به‌روزرسانی تغییر ناسازگار داشت:**
```bash
# راه ۱: بازسازی کانفیگ‌ها (کاربران می‌مانند، پیکربندی سرور از نو ساخته می‌شود)
moav config rebuild
moav restart

# راه ۲: شروع از صفر (کلیدهای جدید، کاربران جدید)
moav uninstall --wipe
cp .env.example .env
nano .env  # دامنه، ایمیل و رمز عبور را تنظیم کنید
./moav.sh bootstrap
```

بعد از تغییرات ناسازگار، باید بسته‌های کانفیگ جدید را دوباره به همهٔ کاربران برسانید.

### تست یک شاخهٔ توسعه { #testing-a-development-branch }

```bash
moav update -b dev      # رفتن به شاخهٔ dev
moav apply              # اعمال تغییرات (2.5.1 به بعد)

# برگشت به نسخهٔ پایدار:
moav update -b main
moav apply
```

---

## حذف MoaV { #uninstalling-moav }

### حذف با حفظ داده‌ها (برای نصب دوباره) { #keep-data-reinstall-later }

کانتینرها حذف می‌شوند، ولی پیکربندی برای بعد می‌ماند:

```bash
moav uninstall
```

این دستور این‌ها را حذف می‌کند:

- همهٔ کانتینرهای Docker
- دستور سراسری `moav`

این‌ها می‌مانند: `.env`، کلیدها، گواهی‌ها، بسته‌های کاربران و volume‌های Docker

برای نصب دوباره:
```bash
./moav.sh install
moav start
```

### حذف کامل (شروع از صفر) { #complete-removal-fresh-start }

برای یک نصب کاملاً تازه، همه‌چیز را حذف کنید:

```bash
moav uninstall --wipe
```

این دستور این‌ها را حذف می‌کند:

- همهٔ کانتینرها و volume‌های Docker
- فایل `.env` و همهٔ کانفیگ‌های ساخته‌شده
- همهٔ کلیدها و گواهی‌ها
- همهٔ بسته‌های کاربران

برای شروع از صفر:
```bash
cp .env.example .env
nano .env  # دامنه، ایمیل و رمز عبور را تنظیم کنید
./moav.sh
```

---

## اجرای دوبارهٔ bootstrap { #re-bootstrapping }

اگر لازم است کلیدها را بدون پاک‌سازی کامل از نو بسازید:

```bash
# فقط نشانهٔ bootstrap را حذف کنید
docker run --rm -v moav_moav_state:/state alpine rm /state/.bootstrapped

# اجرای دوبارهٔ bootstrap
moav bootstrap
```

---

## مرجع خط فرمان { #cli-reference }

فهرست کامل دستورها در [مرجع خط فرمان](CLI.md) آمده است.

## عیب‌یابی { #troubleshooting }

مشکلات رایج و راه‌حل‌هایشان در [عیب‌یابی](TROUBLESHOOTING.md) آمده است.

## امنیت { #security }

توصیه‌های امنیتی را در [راهنمای OPSEC](OPSEC.md) ببینید.
