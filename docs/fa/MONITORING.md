# مجموعهٔ مانیتورینگ MoaV

!!! info "چه چیزهایی ثبت می‌شود"

    مانیتورینگ برای هر کاربر فقط **حجم مصرف و فعال بودن** را نگه می‌دارد، نه اینکه چه کسی به کدام سایت سر زده است. آمار سایت‌ها کلید جداگانه‌ای دارد که خودتان باید روشنش کنید و آستانهٔ k-anonymity هم دارد. قبل از فعال کردن مانیتورینگ روی سروری که کاربر واقعی دارد، [آنچه MoaV ثبت می‌کند](OPSEC.md#what-moav-records) را بخوانید. دلیل وجود این کلیدها [MoaV#297](https://github.com/MotherofallVPNs/MoaV/issues/297) است: ممیزی‌ای که نشان داد مجموعهٔ مانیتورینگ، IP کلاینت را در کنار نام میزبان مقصد ذخیره می‌کرد.


با داشبوردهای Grafana وضعیت سرور MoaV خود را لحظه‌به‌لحظه ببینید.

<video class="moav-demo" controls preload="none" poster="https://moav.sh/demos/grafana-dashboards.jpg">
  <source src="https://moav.sh/demos/grafana-dashboards.webm" type="video/webm">
  <a href="https://moav.sh/demos/grafana-dashboards.webm">تماشای ویدیوی Grafana</a>
</video>
<span class="moav-demo-caption">مروری بر ده داشبورد، در ۲۲ ثانیه (۶۶۸ کیلوبایت).</span>

## نمای کلی { #overview }

پروفایل مانیتورینگ این اجزا را راه می‌اندازد:

- **Prometheus**: پایگاه‌دادهٔ سری زمانی برای ذخیرهٔ متریک‌ها (داده‌ها ۱۵ روز نگه داشته می‌شوند)
- **Grafana**: داشبوردهای زیبا برای نمایش داده‌ها
- **Node Exporter**: متریک‌های سیستم (CPU، رم، دیسک و شبکه)
- **cAdvisor**: متریک‌های کانتینر به تفکیک سرویس
- **Clash Exporter**: متریک‌های پروکسی sing-box از طریق Clash API
- **sing-box Exporter**: اتصال‌های هر کاربر، سهم هر پروتکل و آمار کشورها با GeoIP
- **Xray Exporter**: اتصال‌ها و ترافیک هر کاربر (آپلود/دانلود) و آمار کشورها با GeoIP
- **WireGuard Exporter**: متریک‌های همتاها (peer) و ترافیک VPN، با برچسب کشور از GeoIP
- **AmneziaWG Exporter**: متریک‌های ترافیک هر همتا، با برچسب کشور از GeoIP
- **Telemt Exporter**: سلامت pool اتصال‌های MTProxy، در دسترس بودن DC‌ها و کیفیت اتصال بالادستی (upstream)
- **Lantern Exporter**: ترافیک، اتصال‌ها و کلاینت‌های متصل Lantern به تفکیک پروتکل، که از Clash API در lantern-box خوانده می‌شود
- **Snowflake Exporter**: متریک‌های اهدا به Tor (تعداد افرادی که سرویس گرفته‌اند و پهنای باند اهداشده)
- **پایگاه‌دادهٔ GeoIP**: پایگاه‌دادهٔ کشورها از [DB-IP Lite](https://db-ip.com/db/lite.php) برای تبدیل آفلاین IP به کشور

## شروع سریع { #quick-start }

```bash
# اجرا همراه با پروفایل مانیتورینگ
moav start monitoring proxy admin

# یا اضافه کردن به سروری که از قبل در حال اجراست
moav start monitoring
```

## دسترسی { #access }

سرویس Grafana با HTTPS روی **پورت 9444** در دسترس است: `https://your-domain:9444` (یا IP سرور). با نام کاربری **`admin`** و مقدار `ADMIN_PASSWORD` وارد شوید؛ همان رمز پنل مدیریت است.

برای مسیری سریع‌تر از طریق CDN، بخش [استفاده از CDN Cloudflare برای Grafana](#cloudflare-cdn-for-faster-grafana-recommended) را در ادامه ببینید.

روی گوشی، [MoaV Deploy](deploy/index.md) همین داشبوردها را داخل اپ نشان می‌دهد؛ کافی است در صفحهٔ سرور روی کاشی **Grafana** بزنید. تب **Health** هم `moav doctor` را اجرا می‌کند.

## داشبوردهای آماده { #pre-built-dashboards }

یازده داشبورد خودکار آماده می‌شود و لازم نیست چیزی وارد کنید یا بسازید. در Grafana همه در پوشهٔ **MoaV** قرار دارند.

| داشبورد | چه چیزی نشان می‌دهد |
|---|---|
| **System** | CPU، حافظه، دیسک و نرخ انتقال شبکهٔ میزبان |
| **Containers** | CPU، حافظه و تعداد ری‌استارت هر کانتینر (از طریق cAdvisor) |
| **sing-box** | اتصال‌ها و ترافیک هر کاربر برای Reality، Trojan، AnyTLS، Hysteria2، Shadowsocks و CDN |
| **WireGuard** | هندشیک همتاها (peer)، حجم انتقال هر همتا و آخرین زمانی که دیده شده |
| **AmneziaWG** | همان موارد، برای رابط مبهم‌سازی‌شده |
| **Xray (XHTTP)** | اتصال‌ها و نرخ انتقال XHTTP / XDNS |
| **Telegram MTProxy** | اتصال‌های telemt، سلامت pool و تغییرات کانفیگ |
| **DNS Tunnels & GooseRelay** | ترافیک dnstt، Slipstream، MasterDNS، XDNS و GooseRelay. برای dnstt در سطح پروتکل API متریک وجود ندارد؛ پنل‌هایش فقط داده‌های کانتینر و شبکه را نشان می‌دهند |
| **Lantern** | ترافیک، اتصال‌ها و کلاینت‌های متصل به تفکیک پنج پروتکل Lantern (Shadowsocks-2022، Samizdat، Reflex، Hysteria2 و ALGeneva). این داده‌ها را `lantern-exporter` از Clash API در lantern-box می‌خواند؛ این API فقط روی شبکهٔ Docker گوش می‌دهد و هیچ‌وقت بیرون منتشر نمی‌شود. نمودار به تفکیک کاربر ندارد، چون lantern-box گزارش نمی‌دهد هر اتصال مال کدام کاربر است؛ برای اینکه ببینید کدام کاربران Lantern دارند، پنل مدیریت را نگاه کنید |
| **Conduit** | پهنای باند اهداشده به کاربران Psiphon و مجموع آن از ابتدا |
| **Snowflake** | پهنای باند اهداشده به کاربران Tor و اتصال‌های کلاینت‌ها |

سری‌های مربوط به هر کاربر از Clash API و از طریق `clash-exporter` می‌آیند. برای WireGuard و AmneziaWG وضعیت رابط شبکه‌ای خوانده می‌شود که کانتینرهای خودشان منتشر می‌کنند؛ بنابراین exporter‌ها هیچ‌وقت به سوکت Docker نیاز ندارند.

## مجموع پهنای باند Conduit از ابتدا { #conduit-lifetime-bandwidth }

شمارنده‌های زندهٔ پهنای باند Conduit با هر ری‌استارت کانتینر صفر می‌شوند. پنل‌های **Lifetime Download / Lifetime Upload** این مشکل را با افزودن یک offset ماندگار جبران می‌کنند؛ به این ترتیب مجموع اهدای شما با ری‌استارت از بین نمی‌رود و همچنان بالا می‌رود.

وقتی مانیتورینگ و Conduit هر دو در حال اجرا باشند، این کار خودکار انجام می‌شود. یک ناظر systemd مجموعِ پیش از ری‌استارت را ذخیره می‌کند و همین که Conduit دوباره بالا آمد، Prometheus را reload می‌کند. مدیریتش با [`moav conduit-offsets`](CLI.md#moav-conduit-offsets) است؛ اگر این قابلیت را نمی‌خواهید، در `.env` مقدار `CONDUIT_OFFSETS_AUTOUPDATE=false` را بگذارید. روی میزبان‌های بدون systemd می‌توانید `scripts/update-conduit-offsets.sh` را با cron اجرا کنید.

## توزیع کشورها با GeoIP { #geoip-country-distribution }

هر چهار داشبورد پروتکل‌ها (sing-box، Xray، WireGuard و AmneziaWG) ردیفی به نام «Geographic Distribution» دارند که اتصال کاربران را به تفکیک کشور نشان می‌دهد.

### چطور کار می‌کند { #how-it-works }

- یک پایگاه‌دادهٔ مشترک [DB-IP Lite Country](https://db-ip.com/db/lite.php) (حدود ۵ مگابایت) تبدیل IP به کشور را آفلاین انجام می‌دهد؛ هنگام اجرا هیچ API بیرونی صدا زده نمی‌شود
- **sing-box**: به‌طور دوره‌ای از Clash API (`/connections`) می‌پرسد و IP مبدأ اتصال‌های فعال را می‌گیرد
- **Xray**: IP مبدأ را از لاگ‌های دسترسی Xray استخراج می‌کند
- **WireGuard / AmneziaWG**: IP نقطهٔ پایانی (endpoint) را از خروجی `wg show` / `awg show` می‌خواند
- کد کشورها مطابق ISO 3166-1 alpha-2 است (مثلاً `IR`، `DE`، `US`)

### راه‌اندازی { #setup }

برای اینکه متریک‌های کشور نمایش داده شوند، پایگاه‌دادهٔ GeoIP باید یک بار دانلود شود:

```bash
# دانلود پایگاه‌دادهٔ GeoIP (یک بار اجرا کنید، یا ماهانه برای به‌روزرسانی)
docker compose --profile setup run --rm geoip-updater
```

این پایگاه‌داده در یک volume از Docker (`moav_geoip`) ذخیره می‌شود و همهٔ exporter‌ها فقط‌خواندنی به آن دسترسی دارند.

### به‌روزرسانی پایگاه‌داده { #refreshing-the-database }

پایگاه‌دادهٔ DB-IP Lite هر ماه به‌روز می‌شود. برای گرفتن نسخهٔ تازه:

```bash
docker compose --profile setup run --rm geoip-updater
docker compose restart singbox-exporter xray-exporter wireguard-exporter amneziawg-exporter
```

### استفاده از MaxMind GeoLite2 به‌جای آن { #using-maxmind-geolite2-instead }

قالب پایگاه‌داده MMDB است و هم با DB-IP سازگار است هم با MaxMind. برای استفاده از MaxMind GeoLite2-Country:

```bash
# فایل GeoLite2-Country.mmdb را از maxmind.com دانلود کنید (حساب رایگان لازم دارد)
# کپی کردن در volume:
docker run --rm -v moav_geoip:/geoip -v /path/to/GeoLite2-Country.mmdb:/src/db.mmdb alpine \
  cp /src/db.mmdb /geoip/dbip-country-lite.mmdb
```

### وقتی پایگاه‌داده در دسترس نیست { #graceful-degradation }

اگر پایگاه‌دادهٔ GeoIP دانلود نشده باشد، نتیجهٔ همهٔ جست‌وجوهای کشور `"XX"` (نامشخص) است و بقیهٔ متریک‌ها عادی کار می‌کنند. هنگام بالا آمدن، exporter‌ها یک هشدار در لاگ می‌نویسند:

```
GeoIP: could not load /geoip/dbip-country-lite.mmdb: [Errno 2] No such file or directory
```

## پیکربندی { #configuration }

### تنظیم پورت { #port-configuration }

```bash
# .env
PORT_GRAFANA=9444    # پورت بیرونی Grafana (پیش‌فرض: 9444)
```

### استفاده از CDN Cloudflare برای Grafana سریع‌تر (توصیه می‌شود) { #cloudflare-cdn-for-faster-grafana-recommended }

فایل‌های JS/CSS در Grafana حجیم‌اند و روی اتصال‌های پرتأخیر ممکن است دیر بارگذاری شود. با CDN Cloudflare می‌توانید فایل‌های ثابت را کش کنید تا خیلی سریع‌تر باز شود.

**قدم ۱: رکورد DNS را اضافه کنید**

در داشبورد Cloudflare این رکورد را اضافه کنید:

| نوع | نام | محتوا | پروکسی |
|------|------|---------|-------|
| A | grafana | YOUR_SERVER_IP | **Proxied** (ابر نارنجی) |

**قدم ۲: متغیر محیطی را تنظیم کنید**

این خط را به فایل `.env` اضافه کنید:
```bash
GRAFANA_ROOT_URL=https://grafana.yourdomain.xyz:2083
```

**قدم ۳: سرویس‌ها را ری‌استارت کنید**

```bash
moav restart grafana grafana-proxy
```

**قدم ۴: Grafana را باز کنید**

به‌جای `:9444` از نشانی `https://grafana.yourdomain.xyz:2083` وارد شوید.

> **توجه:** پورت 2083 به این دلیل انتخاب شده که Cloudflare فقط چند پورت مشخص HTTPS را پروکسی می‌کند (443، 2053، 2083، 2087، 2096 و 8443). سرویس `grafana-proxy` اتصال SSL را خاتمه می‌دهد و هدرهای کش را تنظیم می‌کند.

**مزایا:**

- فایل‌های ثابت (JS، CSS و تصاویر) در edge شبکهٔ Cloudflare کش می‌شوند
- فشرده‌سازی Gzip
- دسترسی سریع‌تر از هر جای دنیا
- پشتیبانی از WebSocket برای به‌روزرسانی زندهٔ داشبوردها

### مدت نگهداری داده‌ها { #retention }

به‌طور پیش‌فرض Prometheus داده‌ها را **۱۵ روز** نگه می‌دارد. برای تغییر این مدت، فلگ `--storage.tsdb.retention.time` را در `docker-compose.yml` عوض کنید:

```yaml
prometheus:
  command:
    - '--storage.tsdb.retention.time=30d'  # ۳۰ روز
```

### فعال یا غیرفعال کردن { #enablingdisabling }

```bash
# .env
ENABLE_MONITORING=true   # برای غیرفعال کردن، false بگذارید
```

## مصرف منابع { #resource-usage }

> **هشدار**: مجموعهٔ مانیتورینگ منابع موردنیاز MoaV را تقریباً دو برابر می‌کند. خود MoaV با ۱ vCPU و ۱ گیگابایت رم اجرا می‌شود، ولی با مانیتورینگ برای کارکرد پایدار دست‌کم **۲ vCPU و ۲ گیگابایت رم** لازم است.

منابع اضافهٔ تقریبی وقتی مانیتورینگ فعال است:

| جزء | CPU | رم | دیسک |
|-----------|-----|-----|------|
| Prometheus | ۰٫۱ تا ۰٫۳ هسته | ۲۰۰ تا ۵۰۰ مگابایت | حدود ۵۰ مگابایت در روز |
| Grafana | ۰٫۱ تا ۰٫۲ هسته | ۱۰۰ تا ۲۰۰ مگابایت | حدود ۵۰ مگابایت |
| Node Exporter | کمتر از ۰٫۱ هسته | حدود ۲۰ مگابایت | - |
| cAdvisor | ۰٫۱ تا ۰٫۳ هسته | ۵۰ تا ۱۵۰ مگابایت | - |
| Clash Exporter | کمتر از ۰٫۱ هسته | حدود ۳۰ مگابایت | - |
| WireGuard Exporter | کمتر از ۰٫۱ هسته | حدود ۱۰ مگابایت | - |
| Snowflake Exporter | کمتر از ۰٫۱ هسته | حدود ۱۰ مگابایت | - |
| **مجموع** | **حدود ۰٫۵ تا ۱ هسته** | **حدود ۴۰۰ تا ۹۰۰ مگابایت** | **حدود ۱ گیگابایت در ۱۵ روز** |

### حداقل منابع لازم { #minimum-requirements }

| پیکربندی | vCPU | رم | توضیح |
|---------------|------|-----|-------|
| فقط MoaV | ۱ | ۱ گیگابایت | کمترین حد ممکن |
| MoaV + مانیتورینگ | ۲ | ۲ گیگابایت | توصیه‌شده (برای آمار و مانیتورینگ) |
| MoaV + مانیتورینگ + همهٔ پروفایل‌ها | ۲ | ۴ گیگابایت | توصیه‌شده برای استفادهٔ واقعی |

**اگر فقط ۱ گیگابایت رم دارید**، مانیتورینگ را فعال نکنید؛ ممکن است سرور هنگ کند یا سرویس‌ها از کار بیفتند.

## امنیت { #security }

- **Prometheus** فقط داخلی است (هیچ پورتی از آن به بیرون باز نیست)
- **Grafana** با `ADMIN_PASSWORD` احراز هویت می‌خواهد
- همهٔ exporter‌ها متریک‌ها را فقط در شبکهٔ داخلی Docker در دسترس می‌گذارند

## چه چیزهایی پوشش داده نمی‌شود { #whats-not-included }

این سرویس‌ها فعلاً متریکی ارائه نمی‌دهند:

| سرویس | دلیل |
|---------|--------|
| **TrustTunnel** | API متریک ندارد |
| **dnstt** | API متریک ندارد |

متریک‌های سطح کانتینر (CPU، حافظه و شبکه) برای این سرویس‌ها هم از طریق cAdvisor در دسترس است.

## عیب‌یابی { #troubleshooting }

با `moav doctor services` سریع بررسی کنید که سرویس‌های مانیتورینگ در حال اجرا هستند یا نه. برای جزئیات مشکلات، بخش مانیتورینگ در [عیب‌یابی](TROUBLESHOOTING.md#monitoring) را ببینید.

مشکلات رایجی که آنجا بررسی شده‌اند:

- هنگ کردن سیستم بعد از اجرای مانیتورینگ (کمبود رم)
- نمایش «No Data» در Grafana
- مصرف زیاد حافظه در cAdvisor
- صفر بودن متریک‌های Snowflake
- بالا نیامدن exporter مربوط به WireGuard

## رجیستری‌های مسدودشده (ایران، روسیه و غیره) { #blocked-registries-iran-russia-etc }

اگر در منطقه‌ای هستید که رجیستری‌های کانتینر (gcr.io، ghcr.io و Docker Hub) مسدودند، می‌توانید ایمیج‌ها را روی خود سرور بسازید:

```bash
# ساختن ایمیج‌هایی که معمولاً مسدودند (cAdvisor از gcr.io و clash-exporter از ghcr.io)
moav build --local

# ساختن یک ایمیج مشخص
moav build --local prometheus

# ساختن همه‌چیز به‌صورت محلی (همهٔ سرویس‌ها + همهٔ ایمیج‌های بیرونی، بدون pull از رجیستری)
moav build --local all
```

ایمیج‌هایی که می‌توانید محلی بسازید:

- `cadvisor`: متریک‌های کانتینر (gcr.io) **(معمولاً مسدود است)**
- `clash-exporter`: ابزار exporter برای Clash API (ghcr.io) **(معمولاً مسدود است)**
- `prometheus`: پایگاه‌دادهٔ سری زمانی (Docker Hub)
- `grafana`: داشبوردهای نمایش داده‌ها (Docker Hub)
- `node-exporter`: متریک‌های سیستم (Docker Hub)
- `nginx`: وب‌سرور (Docker Hub)
- `certbot`: کلاینت Let's Encrypt (Docker Hub)

دستور build فایل `.env` را خودکار به‌روز می‌کند تا از ایمیج‌های محلی استفاده شود.

راه دیگر این است که رجیستری‌های mirror را دستی در `.env` تنظیم کنید:
```bash
IMAGE_CADVISOR=mirror.example.com/cadvisor/cadvisor:latest
IMAGE_PROMETHEUS=mirror.example.com/prom/prometheus:latest
```

## دستورهای CLI { #cli-commands }

```bash
# اجرای فقط مانیتورینگ
moav start monitoring

# اجرا همراه با پروفایل‌های دیگر
moav start monitoring proxy admin

# ساختن محلی ایمیج‌ها (برای رجیستری‌های مسدود)
moav build --local

# دیدن لاگ‌های مانیتورینگ
moav logs prometheus
moav logs grafana

# متوقف کردن مانیتورینگ
moav stop prometheus grafana node-exporter cadvisor clash-exporter
```

## سفارشی‌سازی { #customization }

### افزودن داشبورد سفارشی { #adding-custom-dashboards }

فایل‌های JSON داشبورد را در این مسیر بگذارید:
```
configs/monitoring/grafana/provisioning/dashboards/
```

داشبوردهای جدید ظرف ۳۰ ثانیه خودکار در Grafana بارگذاری می‌شوند.

### افزودن scrape target سفارشی به Prometheus { #custom-prometheus-scrape-targets }

برای افزودن target جدید، فایل `configs/monitoring/prometheus.yml` را ویرایش کنید:
```yaml
scrape_configs:
  - job_name: 'my-custom-exporter'
    static_configs:
      - targets: ['my-service:9999']
```

بعد Prometheus را reload کنید:
```bash
docker exec moav-prometheus wget -qO- --post-data='' http://localhost:9091/-/reload
```

## معماری { #architecture }

```
 ┌─────────────────┐
 │  Cloudflare CDN │ (optional, for faster loading)
 └────────┬────────┘
          │                  
          ▼                         
 ┌─────────────┐  ┌─────────────┐       
 │grafana-proxy│  │   Grafana   │
 │ :2083 (CDN) │  │ :9444 direct│
 └──────┬──────┘  └──────┬──────┘
        │                │
        └───────┬────────┘
                │
         ┌──────▼──────┐
         │  Prometheus │ :9091 (internal)
         │ (time-series│
         │   storage)  │
         └──────┬──────┘
   ┌─────────┬──┴─────┬─────────┬─────────┐
   │         │        │         │         │
┌──▼────┐ ┌──▼───┐ ┌──▼────┐ ┌──▼────┐ ┌──▼──────┐
│ node  │ │cAdvsr│ │ clash │ │  wg   │ │snowflke │
│export │ │(cntr)│ │(sngbx)│ │(vpn)  │ │ (tor)   │
└───────┘ └──────┘ └───────┘ └───────┘ └─────────┘
```
