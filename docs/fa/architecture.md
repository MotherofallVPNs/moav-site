# معماری

اجزای MoaV چطور به هم وصل می‌شوند. جزئیات هر پروتکل در [پروتکل‌های پشتیبانی‌شده](protocols.md)، رفتار خط فرمان در [مرجع خط فرمان](CLI.md) و سازوکار تونل‌های DNS در [تنظیمات DNS](DNS.md) آمده است.

## مسیر ترافیک { #how-traffic-flows }

نمای سرور MoaV از بیرون به درون چنین است: کلاینت‌ها با هر پروتکلی که هنوز کار می‌کند به سرور می‌رسند، همهٔ ترافیک از خود سرور به اینترنت خارج می‌شود و دو پروفایل هم پهنای باند را برای شبکه‌های دیگران رله می‌کنند.

```
                                                              ┌───────────────┐  ┌───────────────┐
       ┌───────────────┐                                      │ Psiphon Users │  │   Tor Users   │
       │  Your Clients │                                      │  (worldwide)  │  │  (worldwide)  │
       │   (private)   │                                      └───────┬───────┘  └───────┬───────┘
       └───────┬───────┘                                              │                  │
               │                                                      │                  │
               ├─────────────────┐                                    │                  │
               │                 │ (when IP blocked)                  │                  │
               │          ┌──────┴───────┐                            │                  │
               │          │  CDN (VLESS) │                            │                  │
               │          └──────┬───────┘                            │                  │
┌──────────────╪─────────────────╪────────────────────────────────────╪──────────────────╪─────────┐
│              │                 │          Restricted Internet       │                  │         │
└──────────────╪─────────────────╪────────────────────────────────────╪──────────────────╪─────────┘
╔══════════════╪═════════════════╪════════════════════════════════════╪══════════════════╪═════════╗
║     ┌────────┼─────────────────┼───────┼──────┐                     │                  │         ║
║     ▼        ▼                 ▼       ▼      ▼                     ▼                  ▼         ║
║ ┌─────────┐┌─────────┐┌───────┐┌─────────┐┌────────┐          ┌───────────┐      ┌───────────┐   ║
║ │ Reality ││WireGuard││ Trust ││   DNS   ││Telegram│          │  Conduit  │      │ Snowflake │   ║
║ │ Trojan  ││AmneziaWG││Tunnel ││ tunnels ││MTProxy │          │  (donate  │      │  (donate  │   ║
║ │Hysteria2││wstunnel ││       ││ (4, on  ││        │          │ bandwidth)│      │ bandwidth)│   ║
║ │ AnyTLS  ││         ││       ││ port 53)││        │          │           │      │           │   ║
║ │  SS2022 ││         ││       ││         ││        │          │           │      │           │   ║
║ │ CDN WS  ││         ││       ││         ││        │          │           │      │           │   ║
║ ├─────────┤└────┬────┘└───┬───┘└────┬────┘└───┬────┘          └─────┬─────┘      └─────┬─────┘   ║
║ │ sing-box│     │         │         │         │  ┌────────────────┐ │                  │   MoaV  ║
║ └────┬────┘     │         │         │         │  │ Grafana  :9444 │ │                  │  server ║
║      │          │         │         │         │  │ Admin    :9443 │ │                  │         ║
╚══════╪══════════╪═════════╪═════════╪═════════╪══╪════════════════╪═╪══════════════════╪═════════╝
       │          │         │         │         │                     │                  │
       ▼          ▼         ▼         ▼         ▼                     ▼                  ▼
┌─────────────────────────────────────────────────────────────────────────────────────────────────┐
│                                        Open Internet                                            │
└─────────────────────────────────────────────────────────────────────────────────────────────────┘
```

## چیدمان کانتینرها { #container-topology }

هر پروتکل یک یا چند کانتینر است که در یک **پروفایل** docker-compose کنار هم قرار گرفته‌اند. دستور `moav start` فلگ‌های `ENABLE_*` را از فایل `.env` می‌خواند و فقط پروفایل‌هایی را بالا می‌آورد که فلگشان روشن است ([مرجع خط فرمان ← moav start](CLI.md#moav-start) را ببینید).

| پروفایل | کانتینرها | پروتکل‌هایی که ارائه می‌کند |
|---|---|---|
| `proxy` | `sing-box` | Reality (VLESS)، Trojan، AnyTLS *(فقط با فعال‌سازی دستی)*، Hysteria2، Shadowsocks-2022، CDN VLESS+WS |
| `xhttp` | `xray` | VLESS + XHTTP + Reality |
| `wireguard` | `wireguard`, `wstunnel` | اتصال مستقیم WireGuard روی UDP، به‌علاوهٔ یک مسیر جایگزین WebSocket با `wss://` برای شبکه‌هایی که UDP را مسدود می‌کنند |
| `amneziawg` | `amneziawg` | AmneziaWG (نسخهٔ مبهم‌سازی‌شدهٔ WireGuard) |
| `dnstunnel` | `dns-router`, `dnstt`, `masterdns`, `xray` | همهٔ [تونل‌های DNS](protocols.md#dns-tunnels) که پورت 53 را شریک‌اند. سرویس `slipstream` از نسخهٔ 2.5.0 منسوخ شده و فقط با `ENABLE_SLIPSTREAM=true` بالا می‌آید |
| `trusttunnel` | `trusttunnel` | TrustTunnel (HTTP/2 و QUIC روی TLS) |
| `telegram` | `telemt` | Telegram MTProxy (با fake-TLS) |
| `admin` | `admin`, `docker-proxy` | پنل مدیریت روی `:9443` |
| `monitoring` | `grafana`, `prometheus`, exporter‌ها, `cadvisor` | متریک‌ها و داشبوردها روی `:9444` |
| `conduit` | `psiphon-conduit` | پهنای باند اهدایی به Psiphon |
| `snowflake` | `snowflake` + exporter | پهنای باند اهدایی به Tor |
| `client` | `client` | تست محلی (`moav test`) |

پروتکل AnyTLS پیش‌فرض خاموش است: در برابر شناسایی TLS-in-TLS از روی اثر انگشت مقاوم است، ولی کلاینت‌های کمتری از آن پشتیبانی می‌کنند. گزینهٔ `all` همهٔ پروفایل‌هایی را که فلگشان روشن است اجرا می‌کند.

## توزیع درخواست‌ها در dns-router { #dns-router-fan-out }

تونل‌های DNS از طریق یک سرویس کوچک نوشته‌شده با Go به نام `dns-router` **پورت 53** را شریک می‌شوند. این سرویس پیشوند زیردامنهٔ هر درخواست را نگاه می‌کند و آن را به بک‌اند مربوط می‌فرستد. هر کانتینر تونل روی پورت داخلی خودش گوش می‌دهد؛ پورت عمومی فقط در اختیار `dns-router` است.

```
              Public 53/udp
                   │
            ┌──────▼──────┐
            │ dns-router  │
            └──────┬──────┘
                   │
   subdomain routing:
       t.*  ─────►  dnstt
       m.*  ─────►  masterdns
       x.*  ─────►  xray   (XDNS via FinalMask)
```

برای واگذاری (delegate) یک تونل کافی است رکورد NS آن را اضافه کنید (`t.` / `m.` / `x.`)؛ [تنظیمات DNS ← واگذاری‌های NS](DNS.md#with-a-domain-the-records) را ببینید. اگر تونلی را با `ENABLE_*=false` غیرفعال کنید، کانتینرش حذف می‌شود و `dns-router` دیگر بک‌اندی ندارد که درخواست را به آن بفرستد.

## روند ساخت بسته { #bundle-generation-flow }

اطلاعات ورود کاربر و کانفیگ هر پروتکل داخل کانتینر `bootstrap` ساخته می‌شود و بعد روی میزبان به بستهٔ همان کاربر تبدیل می‌شود. دلیل این دومرحله‌ای بودن آن است که ساخت بسته از داخل کانتینر، ساختار mount پوشهٔ `outputs/` روی میزبان را نمی‌بیند.

```
   moav user add alice
            │
            ▼
   ┌─────────────────────────────────────────────────────────┐
   │ bootstrap container (sing-box-user-add.sh)              │
   │   - generates UUID + per-protocol keys                  │
   │   - writes state/users/alice/credentials.env (volume)   │
   └────────────────────┬────────────────────────────────────┘
                        │  HOST sees state/users/ via volume
                        ▼
   ┌─────────────────────────────────────────────────────────┐
   │ host: generate-single-user.sh                           │
   │   - reads credentials.env + .env                        │
   │   - writes outputs/bundles/alice/{*.txt, *.json, *.png, │
   │     subscription.txt, README.html, ...}                 │
   └─────────────────────────────────────────────────────────┘
```

محتوای بسته‌ها سه دسته است:

- **سازگار با V2Ray** (Reality، Trojan، AnyTLS، Hysteria2، SS-2022، CDN، XHTTP): لینک‌های اتصال در فایل‌های `.txt`، کدهای QR در فایل‌های `.png` و یک فایل base64 به نام `subscription.txt` که می‌شود آن را در MahsaNG / v2rayNG / Hiddify / Streisand وارد کرد.
- **VPN‌های لایهٔ ۳** (WireGuard، AmneziaWG، TrustTunnel): کانفیگ‌های `.conf` / `.toml` به‌همراه کد QR.
- **تونل‌های DNS** (dnstt، MasterDNS، XDNS) و **مسیرهای اهدایی** (GooseRelay): فایل‌های متنی راهنما به‌همراه فایل‌های کانفیگ مخصوص هر پروتکل (`xdns-config.json`، `gooserelay-AppsScript.gs` + `gooserelay-client_config.json` و مانند این‌ها).

فایل `README.html` نمایشگر دوزبانهٔ (انگلیسی/فارسی) بسته است، با بخش‌های بازشونده، تصویرهای QR درون خود فایل و امکان وارد کردن لینک اشتراک با یک کلیک.

## مجموعهٔ مانیتورینگ { #monitoring-stack }

پروفایل `monitoring` اختیاری است. با فعال شدنش Prometheus و Grafana به‌همراه چند exporter اضافه می‌شود، برای هر پروتکل یکی. هر exporter در همان پروفایل Compose سرویس هدفش قرار دارد (نه در `monitoring`)؛ پس با غیرفعال کردن یک پروتکل، متریک‌هایش هم از دسترس خارج می‌شود.

```
   Exporters (each in its target's profile)
     ├── clash-exporter      (sing-box Clash API)
     ├── singbox-exporter    (log parser)
     ├── xray-exporter
     ├── telemt-exporter     (REST /v1/health)
     ├── wireguard-exporter
     ├── amneziawg-exporter
     ├── snowflake-exporter  (snowflake profile)
     ├── node-exporter       (host metrics)
     └── cAdvisor            (container metrics)
                │
                │ scraped by
                ▼
         ┌──────────────┐
         │  Prometheus  │  + recording rules (e.g. Conduit lifetime)
         └──────┬───────┘
                │
                ▼
         ┌──────────────┐
         │   Grafana    │  (+ optional grafana-proxy → Cloudflare CDN)
         │  dashboards  │
         └──────────────┘
```

داشبوردهای آماده در مسیر `configs/monitoring/grafana/dashboards/` قرار دارند. پنل‌های «Conduit lifetime» به یک recording rule و یک ناظر offset وابسته‌اند؛ [مانیتورینگ ← پهنای باند کل عمر Conduit](MONITORING.md#conduit-lifetime-bandwidth) را ببینید.

## مدل امنیت و ایزوله‌سازی { #security-isolation-model }

هر سرویس در کانتینر خودش اجرا می‌شود و تنظیمات پیش‌فرض آن در `docker-compose.yml` بر پایهٔ کمترین دسترسی لازم است:

- **حذف همهٔ capability‌ها و برگرداندن گزینشی**: سرویس‌ها با `cap_drop: ALL` شروع می‌کنند و فقط چیزی را که لازم دارند پس می‌گیرند (مثلاً `NET_ADMIN` برای WireGuard و `NET_BIND_SERVICE` برای پورت‌های ممتاز). بیشترشان `read_only: true` با یک `tmpfs` کوچک برای `/tmp`، گزینهٔ `no-new-privileges: true` و سقف‌های `mem_limit`/`cpus` را هم دارند.
- **اجرا بدون root**: سرویس‌هایی که باید گواهی Let's Encrypt متعلق به root را بخوانند (sing-box و wstunnel) entrypoint خود را فقط تا وقتی با root اجرا می‌کنند که گواهی را در یک tmpfs کپی کنند؛ بعد با `setpriv` به کاربری بدون امتیاز تغییر می‌کنند و تازه آن‌وقت daemon را اجرا می‌کنند.
- **بدون دسترسی مستقیم به سوکت Docker**: پنل مدیریت وضعیت کانتینرها را از طریق یک [docker-socket-proxy](https://github.com/Tecnativa/docker-socket-proxy) فقط‌خواندنی می‌خواند که دامنهٔ دسترسی‌اش به `CONTAINERS`/`NETWORKS` محدود است، و مسیر `/var/run/docker.sock` هیچ‌وقت داخل اپ mount نمی‌شود.
- **احراز هویت پنل در حالت خطا بسته می‌ماند**: اگر `ADMIN_PASSWORD` خالی یا یکی از مقدارهای پیش‌فرض ناامنِ شناخته‌شده باشد، پنل اصلاً سرویس نمی‌دهد (HTTP 503). مقایسهٔ رمز هم با زمان ثابت (constant-time) انجام می‌شود و یک فهرست مجاز IP اختیاری دسترسی را محدودتر می‌کند. [راهنمای OPSEC](OPSEC.md) را ببینید.
- **مقدارهای محرمانه (secret)** زیر volume داکری `moav_state` نگه‌داری می‌شوند (`state/keys/` و `state/users/<user>/`)، با `openssl rand` / `wg genkey` / `x25519` ساخته می‌شوند و به‌صورت فقط‌خواندنی داخل سرویس admin قرار می‌گیرند.

## چرخهٔ عمر و سلامت سرویس‌ها { #service-lifecycle-health }

فلگ‌های `ENABLE_*` در `.env` مشخص می‌کنند که `moav start` کدام پروفایل‌ها را بالا بیاورد. سرویس `certbot` فقط یک بار اجرا می‌شود و گواهی TLS را پیش از شروع سرویس‌هایی که به گواهی نیاز دارند می‌گیرد؛ تمدیدهای بعدی را `moav cert install` زمان‌بندی می‌کند ([مرجع خط فرمان ← گواهی‌ها](CLI.md#certificates) را ببینید). تنظیم `restart: unless-stopped` سرویس‌ها را بعد از کرش و ری‌استارت سرور دوباره بالا می‌آورد. موتورهای اصلی (sing-box، xray و telemt) healthcheck تعریف‌شده در Compose دارند تا `moav doctor` و ترتیب وابستگی‌ها بتوانند «در حال اجرا» را از «واقعاً در حال سرویس‌دهی» تشخیص دهند. افزودن healthcheck به بقیهٔ سرویس‌های همیشه‌فعال در دست انجام است.

## بیشتر بخوانید { #see-also }

- [راهنمای راه‌اندازی](SETUP.md): راهنمای قدم‌به‌قدم استقرار
- [تنظیمات DNS](DNS.md): رکوردهای NS، حالت resolver و حالت مستقیم در XDNS، پورت 53
- [مرجع خط فرمان](CLI.md): همهٔ دستورهای `moav`، از جمله پرسشی که برای پروفایل غیرفعال نمایش داده می‌شود
- [پروتکل‌های پشتیبانی‌شده](protocols.md): جزئیات هر پروتکل شامل رمزنگاری، پورت و سازگاری با کلاینت‌ها
- [مانیتورینگ](MONITORING.md): داشبوردها، آمار کل عمر Conduit و راه‌اندازی GeoIP
