# تنظیمات DNS

اینجا می‌بینید MoaV به چه رکوردهای DNS نیاز دارد و چطور باید اضافه‌شان کنید. بیشتر نصب‌ها به **یک تا شش رکورد** نیاز دارند؛ بقیهٔ این صفحه ریزه‌کاری‌های هر ارائه‌دهنده و حالت‌های خاص است که تا لازمتان نشده، جمع‌شده می‌ماند.

## آیا به دامنه نیاز دارم؟ { #do-i-need-a-domain }

**الزامی نیست، ولی بگیرید.** خود MoaV روی IP خالی هم بی‌مشکل کار می‌کند و اگر نمی‌توانید دامنه ثبت کنید، مستقیم به بخش [بدون دامنه](#without-a-domain) بروید. ولی دامنه **چند پروتکل دیگر را هم فعال می‌کند** و تنها راه اجرای **تونل‌های DNS** است؛ تونل‌هایی که وقتی ترافیک عادی مسدود است ولی DNS بازگشتی هنوز جواب می‌دهد، ممکن است همچنان کار کنند. هزینهٔ دامنه سالی چند دلار است؛ بخش [تهیهٔ دامنه](#getting-a-domain) را ببینید.

| پروتکل | فقط IP | با دامنه |
|---|:-:|:-:|
| Reality (VLESS) | ✅ | ✅ |
| XHTTP (VLESS+XHTTP+Reality) | ✅ | ✅ |
| WireGuard *(مستقیم + wstunnel)* | ✅ | ✅ |
| AmneziaWG | ✅ | ✅ |
| Telegram MTProxy | ✅ | ✅ |
| Shadowsocks-2022 | ✅ | ✅ |
| VLESS پشت CDN *(از طریق AWS CloudFront)* | ✅ | ✅ |
| پنل مدیریت · Conduit · Snowflake | ✅ | ✅ |
| **Trojan** | ❌ | ✅ |
| **AnyTLS** | ❌ | ✅ |
| **Hysteria2** | ❌ | ✅ |
| **TrustTunnel** | ❌ | ✅ |
| **VLESS پشت CDN** *(از طریق Cloudflare)* | ❌ | ✅ |
| **dnstt · MasterDNS · XDNS** *(تونل‌های DNS)* | ❌ | ✅ |

پروتکل‌هایی که فقط با دامنه کار می‌کنند یا گواهی Let's Encrypt می‌خواهند یا واگذاری NS (delegation)، و هر دو دامنهٔ واقعی لازم دارند. اگر دامنه را بعداً اضافه کنید چیزی از دست نمی‌رود: `DOMAIN=` را مقداردهی کنید و `moav bootstrap` را دوباره اجرا کنید.

## با دامنه: رکوردها { #with-a-domain-the-records }

فقط ردیف‌های مربوط به قابلیت‌هایی را اضافه کنید که فعال کرده‌اید. کل ماجرا همین جدول است؛ هر چه بعد از آن آمده جزئیات مخصوص هر ارائه‌دهنده است.

| رکورد | نام | مقدار | پروکسی Cloudflare | برای چه لازم است |
|---|---|---|:-:|---|
| A | `@` | IP سرور | DNS only | **همیشه**: Trojan، Hysteria2، Reality و TLS |
| A | `dns` | IP سرور | DNS only | هر تونل DNS (این رکورد، nameserver واگذاری‌های ردیف بعدی است) |
| NS | `t`, `m`, `x` | `dns.yourdomain.com` | ندارد | یکی به ازای هر [تونل DNS](protocols.md#dns-tunnels) که راه می‌اندازید |
| A | `cdn` | IP سرور | **Proxied** | [حالت CDN](#cdn-mode) |
| A | `www` | IP سرور | **Proxied** | نشانی اتصال کم‌جلب‌توجه‌تر برای [حالت CDN](#cdn-mode) (`CDN_ADDRESS=www.…`) |
| A | `grafana` | IP سرور | **Proxied** | دسترسی سریع‌تر به Grafana از طریق CDN *(اختیاری)* |

**حداقل** (بدون تونل DNS): فقط رکورد A با نام `@`. همین یک رکورد Reality، Trojan، Hysteria2 و TrustTunnel را فعال می‌کند.

هر ردیف `NS` یک واگذاری جداگانه است که آن زیردامنه را به سرور خودتان می‌سپارد:

```
t.yourdomain.com    NS    dns.yourdomain.com      # dnstt
m.yourdomain.com    NS    dns.yourdomain.com      # MasterDNS
x.yourdomain.com    NS    dns.yourdomain.com      # XDNS
```

فقط تونل‌هایی را اضافه کنید که می‌خواهید؛ اینکه هر کدام چیست و کدام را انتخاب کنید در [تونل‌های DNS](protocols.md#dns-tunnels) آمده است. واگذاری قدیمی `s` برای [Slipstream](protocols.md#slipstream) بود که از MoaV 2.5.0 منسوخ شده و دیگر ترافیکی به آن مسیردهی نمی‌شود؛ نصب‌های جدید به آن نیازی ندارند. بعضی ثبت‌کننده‌های دامنه (registrar) برای مقدار NS یک **نقطهٔ پایانی** می‌خواهند (`dns.yourdomain.com.`)؛ Cloudflare و بیشتر پنل‌های امروزی نمی‌خواهند.

!!! tip "فایل zone را خود MoaV برایتان می‌نویسد"
    دستور `moav doctor dns` فایل **`outputs/dns-records.txt`** را می‌سازد: یک فایل zone به سبک BIND که دقیقاً همان رکوردهایی را دارد که پیکربندی شما لازم دارد و فعال یا غیرفعال بودن هر تونل هم در کامنت‌هایش آمده است. در Cloudflare می‌توانید به‌جای اضافه کردن دستی رکوردها، همین فایل را مستقیم از مسیر **DNS → Records → Import and Upload** بارگذاری کنید.

## حالت CDN { #cdn-mode }

در حالت CDN، ترافیک VLESS+WebSocket پشت یک CDN قرار می‌گیرد؛ در ظاهر، کلاینت با Cloudflare یا AWS حرف می‌زند، نه با سرور شما. **هر** CDN که جلوی MoaV بگذارید، این دو نکته درباره‌اش صادق است:

- **پورت مبدأ (origin) عدد `2082` است.** شنوندهٔ (listener) CDN در MoaV روی 80 یا 443 گوش نمی‌دهد؛ پس باید به CDN بگویید از پورت 2082 به سرور شما وصل شود.
- **اتصال TLS در خود CDN تمام می‌شود.** آن ورودی (inbound) عمداً HTTP ساده است؛ رمزنگاری‌ای که به کاربر می‌رسد رمزنگاری خود VLESS است، داخل WebSocket.

شیوهٔ اعمال این دو نکته در هر ارائه‌دهنده فرق دارد و موضوع بخش بعدی است. راه اطمینان از درست کار کردنش همه‌جا یکی است: [CDN کد 521 یا 525 برمی‌گرداند](#troubleshooting) را ببینید.

!!! note "لینک‌های CDN تا وقتی خودتان روشنشان نکنید خاموش‌اند"
    مقدار پیش‌فرض `ENABLE_CDN=false` است، چون لینک CDN‌ای که قبل از قرار گرفتن واقعی CDN جلوی ترافیک ساخته شود، به چشم کاربر سالم است ولی وصل نمی‌شود. وقتی مراحل زیر تمام شد، در `.env` مقدار `ENABLE_CDN=true` را بگذارید. در Cloudflare، دستور `moav doctor dns` تأیید می‌کند که رکورد واقعاً *پروکسی‌شده* (Proxied) است و فقط resolve نمی‌شود؛ در CloudFront به‌جایش از بررسی با `curl` در همان تب استفاده کنید (`moav doctor dns` هنوز CloudFront را نمی‌شناسد).

## تنظیم در هر ارائه‌دهنده { #provider-setup }

رکوردها همه‌جا یکی است؛ فقط رابط کاربری فرق می‌کند. در Cloudflare برای حالت CDN دو تنظیم دیگر هم لازم است.

=== "Cloudflare"
    مسیر DNS → Records. همهٔ رکوردها را روی **DNS only** (ابر خاکستری) بگذارید، **به‌جز** `cdn` / `www` / `grafana` که باید **Proxied** (ابر نارنجی) باشند.

    **حالت CDN دو تنظیم اضافه لازم دارد** (هر دو الزامی است):

    1. **Origin Rule** (مسیر Rules → Origin Rules): وقتی hostname برابر `cdn.yourdomain.com` است، **Destination Port → 2082** را بازنویسی (rewrite) کنید. شنوندهٔ CDN در MoaV روی 80/443 گوش نمی‌دهد.
    2. **SSL/TLS → Overview → Flexible**: ورودی CDN در MoaV، HTTP ساده است و TLS سمت کلاینت در Cloudflare تمام می‌شود. اگر زیردامنه‌های دیگر به Full (Strict) نیاز دارند، یک **Configuration Rule** فقط برای `cdn.` تعریف کنید.

    برای بررسی هر دو تنظیم: `curl -so /dev/null -w "%{http_code}" https://cdn.yourdomain.com/x`. کد `400`/`404` یعنی sing-box جواب می‌دهد و حالت CDN کار می‌کند. هر کد دیگری هم قابل‌تشخیص است: [CDN کد 521 یا 525 برمی‌گرداند](#troubleshooting) را ببینید.

=== "AWS CloudFront"
    یک CDN جایگزین که **دامنه لازم ندارد**: یک نام `*.cloudfront.net` خودکار به شما داده می‌شود. CloudFront مبدأ با IP خالی را قبول نمی‌کند؛ پس از DNS رایگان wildcard استفاده کنید: `YOUR_IP.sslip.io` (فقط DNS است و هیچ ترافیکی از آن رد نمی‌شود).

    **اول مطمئن شوید مبدأ در دسترس است.** CloudFront از اینترنت عمومی و روی پورت 2082 به سرور شما وصل می‌شود؛ پس قبل از اینکه پای AWS وسط بیاید، همین اتصال باید کار کند:
    ```bash
    curl -so /dev/null -w "%{http_code}\n" http://YOUR_IP:2082/x
    ```
    کد `400` یا `404` یعنی sing-box جواب می‌دهد؛ ادامه دهید. اگر timeout شد یا اتصال رد شد (refused)، یعنی فایروال یا security group سرویس ابری پورت 2082 را بسته است. اول همین را درست کنید، وگرنه CloudFront فقط گزارش می‌دهد که مبدأ از دسترس خارج است.

    ??? example "ساختن distribution (کنسول یا CLI)"
        **Origin:** `YOUR_IP.sslip.io`، HTTP only، پورت **2082**.
        **Behavior:** مقدار viewer protocol روی **HTTPS only**؛ متدها **GET,HEAD,OPTIONS,PUT,POST,PATCH,DELETE**؛ **CachePolicy = CachingDisabled** و **OriginRequestPolicy = AllViewer** (این دو، هدرهای upgrade مربوط به WebSocket را عبور می‌دهند؛ بدون آن‌ها خطای `bad "Sec-WebSocket-Key" header` می‌گیرید). کلاس `PriceClass_200` و بالاتر، edge‌های خاورمیانه و آسیا را هم شامل می‌شود.

        !!! warning "صفحهٔ Review کنسول، پورت مبدأ را نشان نمی‌دهد"
            رایج‌ترین اشتباه همین است. صفحهٔ **Review and create** دامنهٔ مبدأ را نشان می‌دهد ولی پروتکل و پورتش را **نه**، و کنسول برای مبدأ سفارشی به‌طور پیش‌فرض **HTTPS / 443** می‌گذارد. مبدأ شما **HTTP ساده روی 2082** است. قبل از ساختن (یا بعداً از طریق **Edit** مبدأ) مطمئن شوید **Protocol: HTTP only** و **HTTP port: 2082** تنظیم شده است. اگر روی 443 بماند، اتصال CloudFront رد می‌شود (connection refused) و همهٔ درخواست‌ها `502` برمی‌گردانند.

        ساختن با CLI (IP را عوض کنید)؛ همین دو شناسهٔ policy، distribution موجودی را هم که آن‌ها را ندارد درست می‌کند:
        ```bash
        aws cloudfront create-distribution --distribution-config '{
          "CallerReference":"moav-'$(date +%s)'","Comment":"MoaV CDN","Enabled":true,
          "Origins":{"Quantity":1,"Items":[{"Id":"moav","DomainName":"YOUR_IP.sslip.io",
            "CustomOriginConfig":{"HTTPPort":2082,"HTTPSPort":443,"OriginProtocolPolicy":"http-only"}}]},
          "DefaultCacheBehavior":{"TargetOriginId":"moav","ViewerProtocolPolicy":"https-only",
            "AllowedMethods":{"Quantity":7,"Items":["GET","HEAD","OPTIONS","PUT","POST","PATCH","DELETE"],
              "CachedMethods":{"Quantity":2,"Items":["GET","HEAD"]}},
            "CachePolicyId":"4135ea2d-6df8-44a3-9df3-4b5a84be39ad",
            "OriginRequestPolicyId":"216adef6-5c7f-47e4-b989-5492eafa07d3","Compress":false},
          "PriceClass":"PriceClass_200"}'
        ```

    بعد در `.env` (مقدار پیش‌فرض `CDN_TRANSPORT=ws` است و CloudFront همین را لازم دارد؛ `httpupgrade` کار نمی‌کند):
    ```bash
    ENABLE_CDN=true
    CDN_SUBDOMAIN=
    CDN_DOMAIN=d123.cloudfront.net
    CDN_ADDRESS=d123.cloudfront.net
    CDN_SNI=d123.cloudfront.net
    CDN_TRANSPORT=ws
    ```
    دستور `moav bootstrap` را اجرا کنید، بعد صبر کنید تا استقرار distribution تمام شود (حدود ۱۰ تا ۱۵ دقیقه؛ کنسول به‌جای *Deploying* یک زمان نشان می‌دهد و اگر زودتر تست کنید خطاهای گمراه‌کننده می‌گیرید) و بررسی کنید:
    ```bash
    curl -so /dev/null -w "%{http_code}\n" https://d123.cloudfront.net/x
    ```
    کد `400` **یا** `404` یعنی کل مسیر کار می‌کند (CloudFront → origin:2082 → sing-box؛ فقط `/x` مسیر مخفی نیست). کد `502`/`504` یعنی CloudFront به مبدأ نمی‌رسد؛ پورت مبدأ (هشدار بالا را ببینید) و فایروال را دوباره بررسی کنید. کد `403` یعنی SNI با distribution نمی‌خواند: AWS در سال ۲۰۱۸ جلوی domain fronting را گرفت؛ پس `CDN_SNI` باید نام `*.cloudfront.net` خودتان باشد (یا CNAME‌ای که به آن وصل کرده‌اید)، نه دامنهٔ اصلی.

    !!! note "دستور `moav doctor dns` هنوز CloudFront را نمی‌شناسد"
        بررسی CDN در این دستور فقط هدر `cf-ray` مخصوص Cloudflare را جست‌وجو می‌کند و برای هر چیز دیگری **NOT proxied** گزارش می‌دهد؛ یعنی CloudFront سالم را هم به‌اشتباه ناموفق اعلام می‌کند. برای CloudFront همان یک خط را نادیده بگیرید و به `curl` بالا اعتماد کنید؛ بقیهٔ خروجی `moav doctor dns` همچنان دقیق است. ([issue پیگیری](https://github.com/MotherofallVPNs/MoaV/issues))

    برای داشتن مسیر پشتیبان می‌توانید Cloudflare **و** CloudFront را هم‌زمان اجرا کنید.

    !!! info "در معرض دید بودن مبدأ"
        با CloudFront، پورت `2082` مبدأ مستقیم از اینترنت عمومی در دسترس است و مسیر CloudFront تا مبدأ هم HTTP ساده است. ترافیک کاربر امن می‌ماند (VLESS داخل WebSocket رمزنگاری می‌کند)، ولی *وجود* یک endpoint از نوع WS روی `2082` برای اسکنرها قابل‌دیدن است. برای پنهان کردنش، در security group سرویس ابری‌تان ورودی `2082` را به [بازه‌های IP سمت مبدأ CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/LocationsOfEdgeServers.html) محدود کنید.

## بررسی { #verify }

```bash
moav doctor dns                     # بررسی خود MoaV
dig +short yourdomain.com           # → IP سرور شما
dig NS t.yourdomain.com             # → dns.yourdomain.com در بخش AUTHORITY
```

انتشار رکوردها معمولاً ۵ تا ۳۰ دقیقه طول می‌کشد (به‌ندرت تا ۴۸ ساعت). وضعیت را در سراسر دنیا با [dnschecker.org](https://dnschecker.org) بررسی کنید.

## بدون دامنه { #without-a-domain }

در `.env` مقدار `DOMAIN=` را خالی بگذارید. MoaV این را تشخیص می‌دهد و فقط پروتکل‌هایی را راه می‌اندازد که روی IP خالی کار می‌کنند (Reality برای استتار TLS به‌جای دامنهٔ شما از `REALITY_TARGET` استفاده می‌کند، مثلاً `dl.google.com`). نه رکورد DNS لازم است، نه گواهی، نه پورت 80.

هر وقت بخواهید می‌توانید دامنه اضافه کنید: `DOMAIN=` را مقداردهی کنید و `moav bootstrap` را اجرا کنید. کاربران فعلی بدون وقفه به کارشان ادامه می‌دهند و پروتکل‌های جدید را با بستهٔ بعدی‌شان می‌گیرند.

### پورت‌هایی که باید فوروارد شوند { #ports-to-forward }

فقط وقتی لازم است که سرور پشت روتر باشد (خانه، محل کار، NAT).

| پورت | سرویس | چه زمانی لازم است |
|---|---|:-:|
| `443/tcp` | Reality (VLESS) | همیشه |
| `2096/tcp` | XHTTP | همیشه |
| `51820/udp` | WireGuard | همیشه |
| `8080/tcp` | wstunnel *(WireGuard روی WebSocket، برای شبکه‌هایی که UDP در آن‌ها مسدود است)* | همیشه |
| `51821/udp` | AmneziaWG | همیشه |
| `993/tcp` | Telegram MTProxy | همیشه |
| `9443/tcp` | پنل مدیریت | همیشه |
| `80/tcp` | Let's Encrypt (ACME) | **فقط با دامنه**، هنگام صدور یا تمدید گواهی |
| `443/udp` | Hysteria2 | **فقط با دامنه** |
| `8443/tcp` | Trojan | **فقط با دامنه** |
| `4443/tcp` + `4443/udp` | TrustTunnel (HTTP/2 + QUIC) | **فقط با دامنه** |
| `53/udp` | [تونل‌های DNS](protocols.md#dns-tunnels) *(همه از طریق `dns-router`)* | **فقط با دامنه** |
| `2082/tcp` | مبدأ CDN | فقط اگر CDN مستقیم به مبدأ شما وصل می‌شود |

### سرور خانگی / Raspberry Pi { #home-server-raspberry-pi }

روی Pi 4+ (با حداقل ۲ گیگابایت رم) یا هر دستگاه لینوکسی ARM64/x64 هم می‌شود MoaV را اجرا کرد. سه چیز با VPS فرق دارد:

**اول CGNAT را بررسی کنید.** خروجی `curl ifconfig.me` باید با IP سمت WAN روترتان یکی باشد. اگر نیست، یعنی ISP آن نشانی را بین چند مشترک تقسیم کرده و **فوروارد کردن پورت به هیچ شکلی جواب نمی‌دهد**؛ در این حالت به VPS، راه‌اندازی فقط با IPv6 یا تونلی از یک میزبان دارای IP عمومی نیاز دارید.

**پورت‌های جدول بالا را به نشانی LAN سرور فوروارد کنید** و در DHCP برایش یک نشانی ثابت (static lease) تعریف کنید تا این نشانی دیگر عوض نشود.

**IP پویا دارید؟** اگر از دامنه استفاده می‌کنید، IP خانگی‌ای که عوض می‌شود بی‌سروصدا همهٔ رکوردهایی را که به آن اشاره می‌کنند از کار می‌اندازد. یک به‌روزرسان DDNS را با cron هر ۵ دقیقه یک‌بار اجرا کنید:

- **[DuckDNS](https://www.duckdns.org)**: زیردامنهٔ رایگان؛ بدون داشتن دامنهٔ شخصی هم کار می‌کند
- **دامنهٔ خودتان**: یک اسکریپت کوچک که با API ارائه‌دهندهٔ DNS شما کار می‌کند (معمولاً از توکن‌های Cloudflare استفاده می‌شود)

بعد از عوض شدن IP، اگر گواهی برای نشانی قبلی صادر شده بود `moav cert renew` را دوباره اجرا کنید. یادتان باشد واگذاری‌های NS تونل‌های DNS به `dns.yourdomain.com` اشاره می‌کنند؛ پس آن رکورد هم باید با DDNS به‌روز شود.

## عیب‌یابی { #troubleshooting }

**رکورد هنوز منتشر نشده**: صبر کنید و با ریزالورهای دیگر هم امتحان کنید: `dig @8.8.8.8 yourdomain.com`، `dig @1.1.1.1 …`.

**رکورد NS کار نمی‌کند**: مطمئن شوید رکورد A با نام `dns` وجود دارد، اگر ثبت‌کنندهٔ دامنه‌تان لازم دارد نقطهٔ پایانی را اضافه کنید و برای انتشار واگذاری‌ها بیشتر صبر کنید.

**صدور گواهی ناموفق بود**: رکورد A با نام `@` را بررسی کنید، مطمئن شوید پورت 80 هنگام ACME باز و آزاد است و یادتان باشد در حالت بدون دامنه اصلاً گواهی صادر نمی‌شود.

**از بیرون شبکهٔ خانگی نمی‌شود وصل شد**: فوروارد پورت‌ها را بررسی کنید، مطمئن شوید پشت CGNAT نیستید (خروجی `curl ifconfig.me` را با IP سمت WAN روتر مقایسه کنید) و به‌جای همان Wi-Fi با اینترنت موبایل تست کنید.

**CDN کد 521 یا 525 برمی‌گرداند**: با این دستور امتحانش کنید
`curl -so /dev/null -w "%{http_code}" https://cdn.yourdomain.com/x`:

| کد | معنی | راه‌حل |
|---|---|---|
| `400` / `404` | sing-box جواب می‌دهد و حالت CDN کار می‌کند | لازم نیست |
| `521` | CDN روی پورت 2082 به مبدأ شما نمی‌رسد | در Cloudflare: **Origin Rule** تعریف نشده یا اشتباه است. در CloudFront: **HTTP port** مبدأ 2082 نیست |
| `525` | هندشیک TLS با مبدأ ناموفق بود | در Cloudflare، **SSL/TLS باید روی Flexible باشد**؛ ورودی CDN عمداً HTTP ساده است |
| `1016` / `NXDOMAIN` | رکورد A با نام `cdn` وجود ندارد یا **Proxied** نیست | اضافه‌اش کنید و ابر نارنجی را روشن کنید |

**CDN وصل می‌شود ولی کلاینت نه**: در CloudFront مطمئن شوید `CDN_TRANSPORT=ws` تنظیم شده است؛ `httpupgrade` مخصوص sing-box است و آنجا با خطای `bad "Sec-WebSocket-Key" header` شکست می‌خورد.

## تهیهٔ دامنه { #getting-a-domain }

هر ثبت‌کنندهٔ دامنه‌ای که WHOIS privacy (پنهان ماندن مشخصات مالک) دارد مناسب است؛ [Namecheap، Porkbun و Njalla](https://njal.la) رمزارز هم قبول می‌کنند. نام دامنه را معمولی انتخاب کنید: این نام اولین چیزی است که DPI در SNI اتصال TLS می‌بیند. پس سراغ `vpn`/`proxy`/`tunnel` و رشته‌های تصادفی نروید و نام‌های بی‌هیجانی انتخاب کنید که شبیه نام زیرساخت باشند. راهبرد کامل نام‌گذاری و SNI فقط در [راهنمای OPSEC](OPSEC.md) آمده است تا همه‌اش یک‌جا بماند.
