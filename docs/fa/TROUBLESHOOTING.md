# عیب‌یابی

نشانهٔ مشکلتان را در همین صفحه پیدا کنید. تقریباً همه‌چیز با یک دستور شروع می‌شود؛ اول همان را اجرا کنید. این دستور چیزهایی را بررسی می‌کند که بیشتر از همه خراب می‌شوند و معمولاً مشکل را به اسم می‌گوید.

## از اینجا شروع کنید: `moav doctor` { #start-here-moav-doctor }

قبل از اینکه سراغ مشکل خاصی بروید، ابزار عیب‌یابی داخلی را اجرا کنید:

```bash
moav doctor
```

این دستور همهٔ بررسی‌ها را خودکار انجام می‌دهد و دقیق می‌گوید مشکل کجاست. ترمینال دم دستتان نیست؟ تب **Health** در [MoaV Deploy](deploy/index.md) همین بررسی‌ها را از روی گوشی اجرا می‌کند.

- **docker**: اجرا بودن Docker daemon، نصب بودن Compose، مصرف دیسک
- **memory**: رم آزاد؛ اگر برای پیکربندی شما کم باشد هشدار می‌دهد
- **disk**: فضای خالی دیسک؛ قبل از پر شدن هشدار می‌دهد
- **logs**: حجم لاگ‌های `json-file` کانتینرها؛ برای هر لاگ بالای ۱۰۰ مگابایت پیشنهاد کوتاه‌سازی می‌دهد (برای پاک کردن لاگ‌های بدون سقفِ قبل از نسخهٔ 1.7.6 به کار می‌آید)
- **dns**: رکوردهای DNS دامنه و پروتکل‌های فعال
- **services**: مقایسهٔ کانتینرهای در حال اجرا با پیکربندی فعال، و تشخیص کانتینرهایی که مدام کرش و ری‌استارت می‌کنند
- **config**: وضعیت bootstrap و وجود فایل‌های پیکربندی برای پروتکل‌های فعال
- **perms**: اینکه کانتینرهای غیر root بتوانند پوشهٔ checkout و ایمیج‌های ساخته‌شده روی سرور را بخوانند (از 2.5.1 به بعد؛ دستور `moav doctor perms --fix` دسترسی‌های checkout را درست می‌کند)
- **ports**: باز بودن پورت‌های لازم و تداخل با systemd-resolved
- **conflicts**: تداخل گروه پورت تونل‌های DNS روی پورت 53
- **env**: متغیرهایی که در `.env.example` هستند ولی در `.env` نیستند
- **updates**: موجود بودن نسخهٔ جدید MoaV

می‌توانید هر بررسی را جداگانه هم اجرا کنید:
```bash
moav doctor dns          # فقط DNS
moav doctor services     # فقط وضعیت سرویس‌ها
moav doctor config       # فقط فایل‌های پیکربندی
```

اگر `moav doctor` مشکل را پیدا کرد، راهنمایی‌هایش را دنبال کنید. اگر نه، ادامهٔ صفحه را بخوانید.

---

## هیچ‌چیز وصل نمی‌شود { #nothing-connects }

اگر هیچ پروتکلی کار نمی‌کند از اینجا شروع کنید. از الگوی خرابی می‌شود فهمید مشکل کجاست: سرور، شبکه یا کلاینت.

### اصلاً وصل نمی‌شود { #cant-connect-at-all }

1. **مطمئن شوید سرور در دسترس است:**
   ```bash
   ping YOUR_SERVER_IP
   curl -I https://yourdomain.com
   ```

2. **ببینید IP مسدود شده یا نه:**
   - از شبکهٔ دیگری امتحان کنید (اینترنت همراه)
   - با ابزارهای آنلاین بررسی کنید که IP از داخل ایران در دسترس است یا نه

3. **پروتکل‌های دیگر را امتحان کنید:**
   Reality → Hysteria2 → Trojan → WireGuard → تونل DNS

### تایم‌اوت در هندشیک TLS { #tls-handshake-timeout }

**علت‌ها:**

- مشکل در گواهی سرور
- مسدودسازی با بازرسی عمیق بسته‌ها (DPI)
- بار بیش از حد روی سرور

**راه‌حل‌ها:**

1. پروتکل Reality را امتحان کنید (از گواهی شما استفاده نمی‌کند)
2. پروتکل Hysteria2 را امتحان کنید (روی UDP کار می‌کند)
3. مطمئن شوید گواهی سرور معتبر است

### همهٔ پروتکل‌ها مسدود شده‌اند { #all-protocols-blocked }

وقتی ISP همه‌چیز را مسدود می‌کند:

1. **تونل DNS**: اغلب هنوز کار می‌کند، چون مسدود کردن کل DNS سخت است
2. **مقصدهای دیگر برای Reality**: دامنه‌ای انتخاب کنید که ISP نتواند راحت مسدودش کند (مثلاً سایت بانک‌ها یا فین‌تک‌های داخلی). روش انتخاب و آزمودن مقصد در [انتخاب مقصد Reality](SETUP.md#choosing-a-reality-target-sni) آمده است.

3. **سرور جدید بگیرید**: شاید مشخصاً IP شما مسدود شده باشد

### پروتکل شناسایی و مسدود شده است { #protocol-detected-and-blocked }

نشانه‌های شناسایی شدن پروتکل:

- چند دقیقه کار می‌کند و بعد قطع می‌شود
- اولش کار می‌کند و بعد از کار می‌افتد
- یک پروتکل مشخص کار نمی‌کند ولی بقیه کار می‌کنند

**راه‌حل‌ها:**

1. بلافاصله پروتکل را عوض کنید
2. دامنهٔ مقصد Reality را تغییر دهید
3. به آخرین نسخهٔ sing-box به‌روزرسانی کنید (در برابر شناسایی مقاوم‌تر است)

### قطعی کامل اینترنت { #total-internet-shutdown }

در رویدادهای بزرگ، حکومت‌ها گاهی اینترنت را کامل قطع می‌کنند:

1. تونل DNS شاید هنوز کار کند (به شرطی که DNS هنوز کار کند)
2. اینترنت ماهواره‌ای (Starlink)، اگر در دسترس باشد
3. منتظر برقراری دوبارهٔ اینترنت بمانید

---

### با WiFi کار می‌کند ولی با اینترنت همراه نه { #works-on-wifi-but-not-mobile-data }

فیلترینگ اپراتورهای موبایل ممکن است فرق داشته باشد:

- پروتکل Hysteria2 را امتحان کنید (مبتنی بر UDP)
- تونل DNS را امتحان کنید
- بعضی اپراتورها هر چیزی را که ردپای VPN داشته باشد مسدود می‌کنند

### با اینترنت همراه کار می‌کند ولی با WiFi نه { #works-on-mobile-data-but-not-wifi }

فیلترینگ اینترنت خانگی اغلب سخت‌گیرانه‌تر است:

- پروتکل Reality را امتحان کنید
- سایت‌های مقصد دیگری برای Reality امتحان کنید
- پورت 80 یا پورت‌های دیگر را امتحان کنید (اگر پیکربندی شده باشند)


## وصل می‌شود، ولی درست کار نمی‌کند { #connected-but-something-is-wrong }

تونل برقرار می‌شود، ولی ترافیک رد نمی‌شود یا بد رد می‌شود.

### WireGuard وصل است ولی ترافیکی رد نمی‌شود { #wireguard-connected-but-no-traffic }

**ببینید همتا (peer) بارگذاری شده یا نه:**
```bash
docker compose exec wireguard wg show
```

دنبال کلید عمومی همتای خودتان بگردید. باید این‌ها را نشان بدهد:

- `latest handshake: X seconds ago`
- `transfer: X received, X sent`

اگر هندشیکی در کار نیست، احتمال **ناهمخوانی کلیدها** را بررسی کنید:

```bash
# چیزی که کانفیگ کلاینت انتظار دارد (کلید عمومی سرور)
cat configs/wireguard/server.pub

# چیزی که واقعاً در حال اجراست
docker compose exec wireguard wg show wg0 public-key
```

**اگر کلیدها یکی نیستند**، بسته‌ها را از نو بسازید؛ همگام‌سازی خودکار انجام می‌شود:

```bash
moav regenerate-users
```

از v2 به بعد، هر بار که همتایی اضافه می‌شود کلید عمومی کانتینرِ در حال اجرا خوانده و همان لحظه در `server.pub` نوشته می‌شود؛ پس این ناهمخوانی با اولین افزودن کاربر یا بازسازی بسته‌ها خودبه‌خود برطرف می‌شود. (اسکریپت قدیمی `scripts/wg-sync-keys.sh` که قبلاً اینجا لازم بود در v2 حذف شد: دیگر جایی فراخوانی نمی‌شد و ناهمخوانی‌ای که وصله‌اش می‌کرد دیگر پیش نمی‌آید.)

**وضعیت NAT/masquerade را بررسی کنید:**
```bash
docker compose exec wireguard iptables -t nat -L -n | grep MASQUERADE
```

**وضعیت IP forwarding را بررسی کنید:**
```bash
docker compose exec wireguard cat /proc/sys/net/ipv4/ip_forward
# باید 1 برگرداند
```

**مطمئن شوید فایروال پورت WireGuard را باز گذاشته است:**
```bash
ufw allow 51820/udp
```

**اگر مشکل پابرجاست، MoaV را به‌روزرسانی کنید:**

در نسخه‌های قدیمی‌تر چند قاعدهٔ iptables برای ترافیک برگشتی جا افتاده بود. به‌روزرسانی کنید و ایمیج را از نو بسازید:
```bash
moav update
moav apply wireguard --no-cache
```

!!! warning "روش قدیمی (قبل از 2.5.1): در یکی از نسخه‌های بعدی حذف می‌شود"
    دستور `moav apply` از نسخهٔ 2.5.1 در دسترس است. اگر checkout شما روی 2.5.0 یا قدیمی‌تر مانده، ساخت دوباره و ری‌استارت را دستی انجام دهید:

    ```bash
    cd /opt/moav
    moav update
    docker compose --profile wireguard build --no-cache wireguard
    moav restart wireguard
    ```

<!-- LEGACY-PRE-2.5.1: remove together with the other legacy update guidance (MoaV CHANGELOG 2.5.1, Deprecated) -->

### AmneziaWG وصل می‌شود ولی ترافیکی رد نمی‌شود { #amneziawg-connects-but-no-traffic }

اپ **Connected** را نشان می‌دهد ولی هیچ‌چیز باز نمی‌شود. این با [وصل نشدن AmneziaWG](#amneziawg-not-connecting) فرق دارد: تونل در سمت کلاینت بالا آمده، ولی **هندشیک با سرور هیچ‌وقت کامل نشده** و برای همین داده‌ای منتقل نمی‌شود. علت تقریباً همیشه **ناهمخوانی پارامترهای مبهم‌سازی** بین کلاینت و سرور است.

**از سمت سرور هم مطمئن شوید** که هیچ همتایی هندشیک را کامل نمی‌کند:
```bash
docker compose exec amneziawg awg show awg0 latest-handshakes
# اگر همهٔ مقدارها 0 (یا "never") باشد، یعنی هیچ کلاینتی هندشیک نمی‌کند
```

**رایج‌ترین علت: کلاینت پارامترهای لایهٔ ۲ را دور ریخته است.** تنظیمات [محافظت از هدر در AmneziaWG](protocols.md#amneziawg) (`HeaderProtectionKey`، `ContentPaddingAddition`، `RandomTrailers`) باید در هر دو سمت یکی باشد. **بخش import فایل `.conf` در اپ AmneziaVPN این کلیدها را بی‌سروصدا حذف می‌کند**؛ در نتیجه اگر این تنظیمات روی سرور فعال باشد، اپ وصل می‌شود ولی هیچ ترافیکی رد نمی‌کند. از لاگ کلاینت هم می‌شود مطمئن شد: مدام `Handshake did not complete after 5 seconds, retrying` چاپ می‌کند.

راه‌حل، به ترتیب اولویت:

1. **از [اپ اختصاصی AmneziaWG](https://docs.amnezia.org/documentation/amnezia-wg/) استفاده کنید**: همهٔ پارامترها را پشتیبانی می‌کند. (پروفایل پیش‌فرض MoaV در اپ AmneziaVPN هم کار می‌کند؛ محافظت از هدر خاموش است مگر اینکه خودتان فعالش کرده باشید.)
2. **پروفایلی بدهید که با بیشتر اپ‌ها سازگار است.** در `.env` مقدار `AMNEZIAWG_HEADER_PROTECTION=false` را بگذارید و بعد بسته‌ها را از نو صادر کنید تا کلاینت و سرور یکی شوند:
   ```bash
   moav regenerate-users
   ```
   هر اینترفیس فقط یک پروفایل مبهم‌سازی دارد؛ پس کلاینتی که کانفیگش هنوز پارامترهای قدیمی را دارد باید بعد از این کار **بسته‌اش را دوباره دانلود کند**.

اینکه هر لایه چه می‌کند و لایهٔ ۲ را کی باید فعال کرد در [مبهم‌سازی AmneziaWG](protocols.md#amneziawg) آمده است.

### اتصال کند است { #slow-connection }

**پروتکل Hysteria2 اغلب کمک می‌کند**: برای شبکه‌هایی که افت بسته (packet loss) زیاد دارند بهینه شده است.

**برای کلاینت‌های sing-box:**

- قابلیت multiplexing را فعال کنید
- الگوریتم کنترل ازدحام (congestion control) دیگری را امتحان کنید

**منابع سرور را بررسی کنید:**
```bash
docker stats
htop
```

### اتصال برقرار است ولی خیلی کند { #very-slow-despite-connection-working }

1. **ببینید سرعتتان عمداً کم شده (throttling) یا نه:**
   - بدون VPN تست سرعت بگیرید
   - با VPN تست سرعت بگیرید
   - اگر با VPN خیلی کندتر است، سرعتتان را عمداً کم کرده‌اند

2. **پروتکل Hysteria2 را امتحان کنید:**
   - روی UDP کار می‌کند که گاهی کمتر کند می‌شود
   - کنترل ازدحام داخلی دارد

3. **ساعت‌های دیگر را امتحان کنید:**
   - فیلترینگ در ساعت‌های اوج مصرف ممکن است شدیدتر باشد

---

### قطع و وصل شدن مکرر { #frequent-disconnections }

1. **قابلیت keep-alive را فعال کنید:**
   - در اپلیکیشن کلاینت دنبال گزینهٔ «persistent connection» یا «keep-alive» بگردید

2. **ببینید سرور بی‌وقفه بالا بوده یا نه:**
   ```bash
   docker compose ps
   uptime
   ```

3. **احتمال مسدود شدن IP را بررسی کنید:**
   - شاید ISP فعالانه اتصال‌ها را مختل می‌کند
   - IP سرور را عوض کنید و با IP جدید امتحان کنید

### خطای «Invalid config» { #invalid-config-errors }

1. مطمئن شوید لینک مناسب اپ خودتان را استفاده می‌کنید
2. ببینید در لینک فاصله یا خط اضافه نیفتاده باشد
3. به‌جای لینک، فایل JSON را وارد کنید

---


## فقط یک پروتکل وصل نمی‌شود { #one-protocol-wont-connect }

بقیه کار می‌کنند و فقط یک پروتکل مشکل دارد. در هر بخش زیر، علت معمول خرابی همان پروتکل آمده است.

### sing-box کرش می‌کند { #sing-box-crashes }

**لاگ‌ها را ببینید:**
```bash
docker compose logs -f sing-box
```

**راه‌حل‌های رایج:**
```bash
# ساخت دوبارهٔ کانتینر
docker compose build --no-cache sing-box
docker compose up -d sing-box

# بازنشانی پیکربندی
docker compose --profile setup run --rm bootstrap
```

### Shadowsocks کار نمی‌کند { #shadowsocks-not-working }

- **ورودی (inbound) در پیکربندی sing-box نیست**: مطمئن شوید در `.env` مقدار `ENABLE_SS=true` تنظیم شده، بعد `moav restart sing-box` را اجرا کنید (inbound هنگام bootstrap در قالب پیکربندی قرار می‌گیرد؛ اگر فقط فلگ را عوض کنید و bootstrap را دوباره اجرا نکنید، اضافه نمی‌شود):
  ```bash
  jq '.inbounds[] | select(.tag == "shadowsocks-in")' configs/sing-box/config.json
  # اگر خروجی خالی است، موقع اجرای bootstrap فلگ خاموش بوده
  moav bootstrap   # یا bootstrap را دوباره اجرا کنید تا اضافه شود
  ```

- **کلید PSK سرور وجود ندارد**: دستور `moav doctor config` نبودِ کلیدهای state را گزارش می‌کند. PSK سرور در `state/keys/shadowsocks-server.psk` است و PSK هر کاربر در `state/users/<user>/shadowsocks.env`.
- **اپ Outline می‌گوید «invalid key»**: اپ Outline در iOS و اندروید URI استاندارد `ss://` را با کدگذاری چندکاربرهٔ SS-2022 می‌خواهد (`method:server_psk:user_psk` به‌صورت base64). فایل `shadowsocks.txt` بسته همین قالب را دارد. اپ‌های NekoBox، Hiddify و Streisand هم همین URI را می‌پذیرند.
- **پورت 8388 را ISP مسدود کرده است**: مقدار `PORT_SS` را در `.env` روی پورتی بگذارید که کمتر شناسایی می‌شود (مثلاً 4443، یا 8443 اگر Trojan خاموش است) و `moav restart sing-box` را دوباره اجرا کنید.

### تایم‌اوت هندشیک WireGuard { #wireguard-handshake-timeout }

اگر این پیام را می‌بینید:
```
Handshake for peer 1 (SERVER:51820) did not complete after 5 seconds, retrying
```

یعنی بسته‌های UDP به سرور نمی‌رسند. علت‌های رایج:

1. **پورت UDP 51820 مسدود است**: در شبکه‌های محدود رایج‌ترین حالت است
   - به‌جایش حالت WireGuard-wstunnel را امتحان کنید (تونل روی TCP/WebSocket)

2. **فایروال سرور:**
   ```bash
   ufw allow 51820/udp
   ```

3. **سرویس WireGuard روی سرور اجرا نمی‌شود:**
   ```bash
   docker compose --profile wireguard ps
   # باید wireguard را در وضعیت "running" نشان بدهد
   ```

### WireGuard-wstunnel وصل نمی‌شود { #wireguard-wstunnel-not-connecting }

اگر خطایی شبیه این می‌بینید:
```
Cannot connect to tcp endpoint SERVER:8080 due to timeout
```

1. **پورت 8080 را در فایروال سرور باز کنید:**
   ```bash
   ufw allow 8080/tcp
   ```

2. **مطمئن شوید wstunnel در حال اجراست:**
   ```bash
   docker compose --profile wireguard ps
   # هم wireguard و هم wstunnel باید در حال اجرا باشند
   ```

3. **لاگ‌های wstunnel را ببینید:**
   ```bash
   docker compose logs wstunnel
   ```

4. **به‌روزرسانی را اعمال کنید** (اگر `moav update` را اجرا کرده‌اید ولی هیچ‌وقت اعمالش نکرده‌اید، wstunnel هنوز با ایمیج قدیمی کار می‌کند):
   ```bash
   moav apply wireguard    # از 2.5.1 به بعد: پروفایل wireguard را از نو می‌سازد و بالا می‌آورد، همراه با wstunnel
   # روش قدیمی (قبل از 2.5.1): docker compose --profile wireguard build wstunnel
   #                     docker compose --profile wireguard up -d
   ```

<!-- LEGACY-PRE-2.5.1: remove together with the other legacy update guidance (MoaV CHANGELOG 2.5.1, Deprecated) -->

### AmneziaWG وصل نمی‌شود { #amneziawg-not-connecting }

> **کدام نشانه؟** اگر اپ **Connected** را نشان می‌دهد ولی چیزی باز نمی‌شود، مشکل از هندشیک یا ناهمخوانی پارامترهاست؛ [AmneziaWG وصل می‌شود ولی ترافیکی رد نمی‌شود](#amneziawg-connects-but-no-traffic) را ببینید. این بخش برای وقتی است که تونل **اصلاً بالا نمی‌آید**: معمولاً پورت مسدود است، سرور اجرا نمی‌شود، یا (در شبکهٔ سانسورشده) WireGuard زیرین از روی اثر انگشتش شناسایی می‌شود، پیش از آنکه مبهم‌سازی AmneziaWG کاری از پیش ببرد. [سازوکار مبهم‌سازی](protocols.md#amneziawg) را ببینید.

**ببینید کانتینر در حال اجراست یا نه:**
```bash
docker compose --profile amneziawg ps
docker compose logs amneziawg
```

**مشکلات رایج:**

1. **پورت باز نیست:**
   ```bash
   ufw allow 51821/udp
   ```

2. **ناهمخوانی کانفیگ:**
   - پارامترهای مبهم‌سازی (`Jc`، `S1`-`S4`، `H1`-`H4` و هر کلیدی از لایهٔ ۲) باید بین سرور و کلاینت یکی باشد؛ [سازوکار مبهم‌سازی](protocols.md#amneziawg) را ببینید
   - اگر پارامترها غلط است، بستهٔ کاربر را دوباره دانلود کنید (بعد از `moav regenerate-users` همیشه دوباره دانلود کنید)

3. **اپلیکیشن کلاینت و ابزارها:**
   - توصیه می‌شود: **[اپ اختصاصی AmneziaWG](https://docs.amnezia.org/documentation/amnezia-wg/)** (پشتیبانی کامل از پارامترها). اپ AmneziaVPN هم با پروفایل پیش‌فرض MoaV کار می‌کند
   - خط فرمان: ابزار awg-tools را از https://github.com/amnezia-vpn/amneziawg-tools/releases نصب کنید

### Hysteria2 کار نمی‌کند { #hysteria2-not-working }

پروتکل Hysteria2 از **پورت UDP 443** استفاده می‌کند. اگر کار نمی‌کند ولی Reality و Trojan کار می‌کنند:

1. **به احتمال زیاد شبکهٔ شما UDP را مسدود کرده است**؛ در شبکه‌های محدود رایج است
2. پروتکل Hysteria2 برای شبکه‌هایی طراحی شده که TCP را کند می‌کنند ولی UDP در آن‌ها کار می‌کند
3. **پروتکل‌های دیگر را امتحان کنید**: Reality و Trojan روی TCP هستند و احتمال کار کردنشان بیشتر است

**بررسی از سمت سرور:**
```bash
# ببینید Hysteria2 در حال گوش دادن است یا نه
docker compose logs sing-box | grep -i hysteria

# تست اتصال UDP (از یک دستگاه دیگر)
nc -vuz YOUR_SERVER_IP 443
```

### AnyTLS وصل نمی‌شود { #anytls-not-connecting }

پروتکل AnyTLS داخل همان کانتینر **sing-box** و روی **پورت TCP 8445** اجرا می‌شود و از همان گواهی TLS که Trojan برای `DOMAIN` شما دارد استفاده می‌کند. این پروتکل به‌طور پیش‌فرض خاموش است؛ مطمئن شوید `ENABLE_ANYTLS=true` در `.env` تنظیم شده و بعد از آن `moav restart sing-box` (یا `moav bootstrap`) را دوباره اجرا کرده‌اید.

**ببینید کانتینر در حال اجراست یا نه:**
```bash
docker compose ps sing-box
```

**لاگ‌ها را برای inbound مربوط به AnyTLS بگردید:**
```bash
docker compose logs sing-box | grep -i anytls
# باید ببینید inbound با نام "anytls-in" بدون خطا بالا آمده است
```

**مشکلات رایج:**

1. **پورت باز نیست:**
   ```bash
   ufw allow 8445/tcp
   ```
   از یک دستگاه دیگر امتحان کنید: `nc -vz YOUR_SERVER_IP 8445`

2. **مشکل گواهی:**
   - پروتکل AnyTLS از همان گواهی Let's Encrypt استفاده می‌کند که Trojan دارد (برای `DOMAIN` شما)
   - اگر گواهی وجود ندارد یا منقضی شده، [مشکلات گواهی](#certificate-issues) را ببینید و `moav bootstrap` را دوباره اجرا کنید

3. **خطا در کانفیگ کلاینت:**
   - مطمئن شوید رمز با `anytls.txt` در بستهٔ کاربر یکی است (همان رمز Trojan/Hysteria2)
   - مطمئن شوید لینک به دامنهٔ شما روی پورت 8445 اشاره می‌کند و `sni=<DOMAIN>` و `insecure=0` دارد

4. **کلاینت از AnyTLS پشتیبانی نمی‌کند (رایج‌ترین حالت):**
   - کلاینت‌های کمتری از AnyTLS پشتیبانی می‌کنند تا از VLESS/Trojan. از نسخه‌های جدید **Hiddify**، **sing-box (SFA/SFI)**، **NekoBox/NekoRay**، **Mihomo Party** یا **Shadowrocket 2.2.65+** استفاده کنید
   - کلاینت‌هایی مثل v2rayNG، Streisand، V2Box و Clash Verge از AnyTLS پشتیبانی **نمی‌کنند** و لینک را وارد نمی‌کنند؛ یا کلاینت سازگار نصب کنید یا پروتکل دیگری به کار ببرید (Reality، Trojan، Hysteria2)

### TrustTunnel وصل نمی‌شود { #trusttunnel-not-connecting }

**ببینید کانتینر در حال اجراست یا نه:**
```bash
docker compose --profile trusttunnel ps
docker compose logs trusttunnel
```

**مشکلات رایج:**

1. **پورت باز نیست:**
   ```bash
   ufw allow 4443/tcp
   ufw allow 4443/udp
   ```

2. **مشکل گواهی:**
   - سرویس TrustTunnel از همان گواهی Let's Encrypt استفاده می‌کند که بقیهٔ سرویس‌ها دارند
   - اگر گواهی وجود ندارد، `moav bootstrap` را دوباره اجرا کنید

3. **خطا در کانفیگ کلاینت:**
   - مطمئن شوید نام کاربری و رمز با `trusttunnel.txt` در بستهٔ کاربر یکی است
   - ببینید دامنه یا IP در `trusttunnel.toml` درست باشد

### XHTTP وصل نمی‌شود { #xhttp-not-connecting }

**ببینید کانتینر در حال اجراست یا نه:**
```bash
docker compose --profile xhttp ps
docker compose logs xray   # پروفایل xhttp سرویس xray را اجرا می‌کند
```

**مشکلات رایج:**

1. **پورت باز نیست:**
   ```bash
   ufw allow 2096/tcp
   ```

2. **سرویس فعال نیست:**
   - پروتکل XHTTP آزمایشی است ولی به‌طور پیش‌فرض فعال است. مطمئن شوید `ENABLE_XHTTP=true` در `.env` هست
   - بعد از فعال کردن ری‌استارت کنید: `moav restart`

3. **مطمئن شوید پورت در حال گوش دادن است:**
   ```bash
   ss -tlnp | grep 2096
   ```

4. **سازگاری کلاینت:**
   - پروتکل XHTTP کلاینت سازگار با Xray می‌خواهد: V2rayNG، Hiddify، Streisand، V2Box، V2rayN، V2rayU، NekoBox
   - مطمئن شوید اپلیکیشن کلاینت به نسخه‌ای به‌روز شده که از XHTTP پشتیبانی می‌کند

### Lantern وصل نمی‌شود { #lantern-not-connecting }

Lantern در کانتینر جداگانهٔ **`lantern`** اجرا می‌شود (همان lantern-box رسمی) و پنج پروتکل را روی پنج پورت ارائه می‌دهد: Shadowsocks-2022 روی 8446/tcp+udp، Samizdat روی 8447/tcp، Reflex روی 8448/tcp، Hysteria2 روی 8449/udp و ALGeneva روی 8450/tcp. این سرویس آزمایشی است و به‌طور پیش‌فرض خاموش؛ مطمئن شوید `ENABLE_LANTERN=true` در `.env` تنظیم شده و پروفایل `lantern` بالا آمده است (`moav start lantern`).

**ببینید کانتینر در حال اجراست یا نه:**
```bash
docker compose --profile lantern ps
moav logs lantern
```

**مشکلات رایج:**

1. **سرویس فعال نیست:**
   - Lantern به‌طور پیش‌فرض خاموش است. مطمئن شوید `ENABLE_LANTERN=true` در `.env` هست و بعد `moav start lantern` را اجرا کنید
   - اگر `LANTERN_PROTOCOLS` مقدار داشته باشد، فقط پروتکل‌هایی که در آن آمده ارائه می‌شوند (`shadowsocks samizdat reflex hysteria2 algeneva`)؛ ببینید غلط تایپی نداشته باشد. برای هر پنج پروتکل خالی‌اش بگذارید
   - بسته‌ای که قبل از روشن کردن Lantern ساخته شده `lantern.json` ندارد: `moav regenerate-users` را اجرا کنید و بسته‌های تازه را به کاربران بدهید

2. **پورت‌ها باز نیستند:**
   ```bash
   ufw allow 8446       # Shadowsocks-2022 (TCP+UDP)
   ufw allow 8447/tcp   # Samizdat
   ufw allow 8448/tcp   # Reflex
   ufw allow 8449/udp   # Hysteria2 (کلاینت‌های Hysteria2X)
   ufw allow 8450/tcp   # ALGeneva
   ```
   در فایروال ارائه‌دهندهٔ VPS هم بازشان کنید. یک پورت TCP را از دستگاه دیگری امتحان کنید: `nc -vz YOUR_SERVER_IP 8447`. کلاینت فقط به یکی از این پنج مسیر نیاز دارد، پس بسته بودن یک پورت اتصال را از کار نمی‌اندازد.

3. **کلاینت اشتباه (رایج‌ترین حالت):**
   - فایل `lantern.json` فقط در کلاینت **lantern-box** باز می‌شود که برای **لینوکس و macOS** منتشر شده است. sing-box، Hiddify و v2rayNG آن را قبول نمی‌کنند و اپ iOS، اندروید یا ویندوز، کد QR و لینک اتصال هم وجود ندارد
   - مراحل راه‌اندازی: [راهنمای راه‌اندازی کلاینت ← نکته‌های ویژهٔ هر پروتکل](CLIENTS.md#protocol-specific-notes)

4. **خطا در کانفیگ کلاینت:**
   ```bash
   lantern-box check --config lantern.json
   # اگر کانفیگ معتبر باشد، بدون خطا تمام می‌شود
   ```
   - اگر خطا داد، lantern-box را به آخرین نسخه به‌روز کنید و `lantern.json` را دوباره از بسته بردارید؛ دستی ویرایشش نکنید
   - بعد از تغییر `LANTERN_PROTOCOLS`، یکی از پورت‌های `PORT_LANTERN*` یا `LANTERN_MASQUERADE_HOST`، ممکن است کانفیگ‌های قبلی کلاینت دیگر با سرور نخوانند: `moav regenerate-users` را اجرا کنید و بسته‌های تازه را به کاربران بدهید

5. **وصل است، ولی اپ‌ها از آن استفاده نمی‌کنند:**
   - lantern-box یک پروکسی محلی است، نه VPN برای کل سیستم. اپ را روی پروکسی SOCKS5/HTTP در `127.0.0.1:1080` تنظیم کنید
   - امتحانش کنید: `curl -x socks5h://127.0.0.1:1080 https://ifconfig.me` باید IP سرور را نشان بدهد
   - اگر lantern-box با خطای «address already in use» بالا نیامد، برنامهٔ دیگری پورت 1080 را گرفته است. آن را ببندید و lantern-box را دوباره اجرا کنید

6. **همه هم‌زمان قطع شدند:**
   - افزودن یا لغو یک کاربر کانتینر `lantern` را ری‌استارت می‌کند، چون lantern-box بدون ری‌استارت کانفیگ تازه را نمی‌خواند. اتصال‌های باز چند لحظه قطع می‌شوند و کلاینت‌ها دوباره وصل می‌شوند. اگر این قطعی آزاردهنده است، تغییر کاربران را یکجا انجام دهید

### CDN VLESS+WS کار نمی‌کند { #cdn-vlessws-not-working }

> تشخیص کدهای پاسخ `521` / `525` / `1016` در [DNS ← عیب‌یابی](DNS.md#troubleshooting) آمده است و تنظیمات Cloudflare که آنجا به آن‌ها اشاره می‌شود در [DNS ← حالت CDN](DNS.md#cdn-mode).

!!! tip "پاسخ `404` در مرورگر یا با یک `curl` ساده یعنی همه‌چیز سالم است"

    مسیر WebSocket در CDN یک مقدار محرمانهٔ تصادفی است، چیزی مثل `/api/v3/storage/download/update-bundle-9f2a1c.bin`. پس هر مسیر دیگری (`/`، `/x`، `/test`) هیچ‌وقت با آن جور نمی‌شود و sing-box به‌درستی `404` برمی‌گرداند. گرفتن `404` یعنی Cloudflare، Origin Rule شما، پورت 2082 و sing-box **همه درست کار می‌کنند**. فقط `521`، `522`، `525` یا تایم‌اوت نشان می‌دهد مسیر تا origin خراب است.

    برای آزمودن endpoint واقعی، مسیری را به کار ببرید که در کانفیگ خودتان هست: `404` یعنی مسیر اشتباه است و `400` یعنی بدون هدرهای WebSocket به endpoint درست رسیده‌اید و این یعنی تست موفق بوده است.

**کانفیگ قبلاً کار می‌کرد و حالا نمی‌کند؟** هنگام bootstrap مسیر WebSocket از مقدار پیش‌فرض قدیمی `/ws` به مقدار دیگری تغییر می‌کند و CDN تنها پروتکلی است که لینکش مسیر دارد. برای همین بقیهٔ پروتکل‌ها به کارشان ادامه می‌دهند، ولی کانفیگ‌های CDN که قبلاً پخش کرده‌اید `404` می‌گیرند. مقدار `path=` در کانفیگ کلاینت را با مقدار سرور مقایسه کنید:

```bash
docker run --rm -v moav_moav_state:/state alpine cat /state/keys/cdn.env
```

اگر فرق دارند، بسته را دوباره صادر کنید: `moav user package <username>`.

**در بسته اصلاً کانفیگ CDN نیست؟** مقدار `ENABLE_CDN` را در `.env` ببینید: پیش‌فرض `false` است و تا `true` نشود هیچ لینک CDN ساخته نمی‌شود. دستور `moav doctor dns` گزارش می‌دهد که CDN فعال است یا نه، رکورد resolve می‌شود یا نه، و واقعاً از پروکسی Cloudflare رد می‌شود یا نه.

**خطای DNS lookup:**
اگر `lookup cdn.yourdomain.com: operation was canceled` را می‌بینید:

1. مطمئن شوید زیردامنهٔ `cdn` در DNS روی Cloudflare وجود دارد
2. ببینید روی **Proxied** (ابر نارنجی) تنظیم شده باشد
3. صبر کنید تا تغییر DNS منتشر شود (تا ۵ دقیقه)

**خطای Connection refused:**

1. مطمئن شوید پورت 2082 باز است: `ufw allow 2082/tcp`
2. ببینید sing-box در حال گوش دادن است یا نه: `docker compose logs sing-box | grep vless-ws`

**خطای 521 در Cloudflare با پیام «Web server is down»:**

این خطا معمولاً یعنی Cloudflare نمی‌تواند روی پورت درست به origin شما برسد.

1. **ببینید Origin Rule وجود دارد یا نه** (رایج‌ترین علت):
   - در Cloudflare به Rules ← Origin Rules بروید
   - قاعده‌ای لازم دارید که `cdn.yourdomain.com` را به پورت 2082 بفرستد
   - بدون این قاعده، Cloudflare به پورت 80 وصل می‌شود (پورت اشتباه)
   - مراحل تنظیم در [بخش Cloudflare در DNS.md](DNS.md#provider-setup) آمده است

2. **مطمئن شوید پورت 2082 در دسترس است:**
   ```bash
   # از یک دستگاه دیگر، دسترسی مستقیم به سرورتان را تست کنید
   curl -s -o /dev/null -w "%{http_code}" http://YOUR_SERVER_IP:2082/test
   # باید 400 یا 404 برگرداند (یعنی sing-box جواب می‌دهد)
   ```

3. **فایروال را بررسی کنید:**
   ```bash
   ufw allow 2082/tcp
   ```

4. **مطمئن شوید sing-box در حال گوش دادن است:**
   ```bash
   docker compose logs sing-box | grep -i "vless-ws"
   ```

**خطای 525 در Cloudflare با پیام «SSL Handshake Failed»:**

این خطا یعنی Cloudflare می‌خواهد با HTTPS به origin شما وصل شود، ولی inbound مربوط به CDN در MoaV روی پورت 2082 فقط HTTP ساده است.

1. **حالت SSL/TLS را در داشبورد Cloudflare روی Flexible بگذارید**:
   - به **SSL/TLS** ← **Overview** بروید و **Flexible** را انتخاب کنید
   - حالت‌های **Full** و **Full (Strict)** کار نمی‌کنند: با این دو حالت Cloudflare با HTTPS وصل می‌شود، ولی پورت 2082 اصلاً TLS ندارد
2. **اگر برای زیردامنه‌های دیگر Full SSL لازم دارید**، یک Configuration Rule بسازید:
   - به **Rules** ← **Configuration Rules** ← **Create rule** بروید
   - شرط: **Hostname** برابر با `cdn.yourdomain.com`
   - تنظیم: **SSL** ← **Flexible**
   - این قاعده حالت SSL کل zone را فقط برای زیردامنهٔ CDN عوض می‌کند

**خطای 520 در Cloudflare با پیام «Unknown error»:**

1. حالت SSL/TLS را در داشبورد Cloudflare روی **Flexible** بگذارید (بخش 525 در بالا را ببینید)
2. مطمئن شوید کانتینر sing-box در حال اجراست
3. ببینید پیکربندی sing-box روی پورت 2082 یک inbound به نام `vless-ws-in` داشته باشد

### CloudFront CDN: `bad "Sec-WebSocket-Key" header` { #cloudfront-cdn-bad-sec-websocket-key-header }

```
inbound/vless[vless-ws-in]: process connection from 15.158.x.x: upgrade websocket connection: handshake error: bad "Sec-WebSocket-Key" header
```

سرویس CloudFront هدرهای WebSocket upgrade را پیش از فرستادن درخواست به سرور شما حذف می‌کند. دو چیز را باید درست کنید:

**۱. مقدار CDN_TRANSPORT باید `ws` باشد** (نه `httpupgrade`):

```bash
# پیکربندی فعلی sing-box را ببینید
docker exec moav-sing-box cat /etc/sing-box/config.json | jq '.inbounds[] | select(.tag == "vless-ws-in") | .transport.type'
# باید "ws" برگرداند. اگر "httpupgrade" برگرداند، .env را اصلاح و bootstrap را دوباره اجرا کنید:
# در .env بگذارید CDN_TRANSPORT=ws و بعد اجرا کنید: moav bootstrap && moav restart sing-box
```

**۲. توزیع CloudFront باید Origin Request Policy از نوع `AllViewer` داشته باشد:**

```bash
# سیاست‌های فعلی (policy) را ببینید
aws cloudfront get-distribution --id YOUR_DIST_ID \
  --query 'Distribution.DistributionConfig.DefaultCacheBehavior.{Cache: CachePolicyId, OriginRequest: OriginRequestPolicyId}' \
  --output table
```

مقدارهای مورد انتظار:

- CachePolicyId: `4135ea2d-6df8-44a3-9df3-4b5a84be39ad` (CachingDisabled)
- OriginRequestPolicyId: `216adef6-5c7f-47e4-b989-5492eafa07d3` (AllViewer)

اگر `OriginRequestPolicy` برابر `None` باشد، CloudFront هدرهای `Sec-WebSocket-Key`، `Upgrade` و `Connection` را دور می‌ریزد. راه‌حل:

```bash
aws cloudfront get-distribution-config --id YOUR_DIST_ID > /tmp/cf-config.json

jq '.DistributionConfig.DefaultCacheBehavior.OriginRequestPolicyId = "216adef6-5c7f-47e4-b989-5492eafa07d3" | .DistributionConfig.DefaultCacheBehavior.CachePolicyId = "4135ea2d-6df8-44a3-9df3-4b5a84be39ad" | .DistributionConfig' /tmp/cf-config.json > /tmp/cf-update.json

ETAG=$(jq -r '.ETag' /tmp/cf-config.json)
aws cloudfront update-distribution --id YOUR_DIST_ID --if-match "$ETAG" --distribution-config file:///tmp/cf-update.json
```

۵ تا ۱۰ دقیقه صبر کنید تا تغییر در CloudFront اعمال شود، بعد تست کنید:
```bash
curl -s -o /dev/null -w "%{http_code}" https://d1234abcd.cloudfront.net/test
# باید 400 برگرداند (یعنی sing-box به درخواست غیر WebSocket جواب می‌دهد)
```

### تونل DNS کار نمی‌کند { #dns-tunnel-not-working }

> تنظیم رکوردها و چهار واگذاری NS (delegation) در [تنظیمات DNS](DNS.md#with-a-domain-the-records) آمده است؛ اینکه هر تونل چیست و کدام را انتخاب کنید در [پروتکل‌ها ← تونل‌های DNS](protocols.md#dns-tunnels).

> **بررسی سریع:** با `moav doctor dns` واگذاری NS زیردامنه‌های تونل DNS را بررسی کنید و با `moav doctor ports` تداخل روی پورت 53 را.

**فعال و غیرفعال کردن جداگانهٔ تونل‌ها:** تونل‌های DNS پورت 53 را از طریق `dns-router` مشترک استفاده می‌کنند (کوئری‌ها بر اساس پسوند زیردامنه بینشان پخش می‌شود). هر کدام را مستقل در `.env` فعال یا غیرفعال کنید:
```bash
# تونل‌های dnstt و MasterDNS و XDNS به‌طور پیش‌فرض روشن هستند:
ENABLE_DNSTT=true
ENABLE_SLIPSTREAM=false # از 2.5.0 منسوخ شده: دیگر dns-router آن را مسیریابی نمی‌کند
ENABLE_MASTERDNS=true
ENABLE_XDNS=true       # کلاینت سازگار با FinalMask می‌خواهد؛ برای غیرفعال کردن false بگذارید
PORT_DNS=53            # پورت عمومی dns-router (صاحب پورت 53)
PORT_XDNS=5356         # پورت ثانویهٔ XDNS روی میزبان (در xray)
```
یا برای مدیریت سرویس‌های تونل از `moav switch-dns` استفاده کنید: `moav switch-dns dnstt+masterdns+xdns` (هر سه) یا `moav switch-dns off`.

**لاگ‌ها را برای مشکل دامنه بگردید:**
```bash
docker compose logs dnstt        # dnstt
docker compose logs xray         # XDNS (داخل کانتینر xray اجرا می‌شود)
docker compose logs dns-router   # مسیریابی DNS (همهٔ تونل‌ها)
```

اگر `NXDOMAIN: not authoritative for example.com` را می‌بینید، دامنه هنگام bootstrap درست تنظیم نشده است:

```bash
# فایل پیکربندی را ببینید
cat configs/dnstt/server.conf
# باید این را نشان بدهد: DNSTT_DOMAIN=t.yourdomain.com (نه example.com)

# اگر غلط است، اصلاحش کنید
sed -i 's/example.com/yourdomain.com/g' configs/dnstt/server.conf

# ساخت دوباره و ری‌استارت dnstt
docker compose build dnstt
docker compose --profile dnstunnel up -d dnstt
```

**واگذاری NS را بررسی کنید:**
```bash
dig NS t.yourdomain.com
# باید dns.yourdomain.com (یا سرور شما) را برگرداند
```

**سرور dnstt را تست کنید:**
```bash
docker compose logs dnstt
# باید "listening on :5353" و دامنهٔ درست شما را نشان بدهد
```

**فایروال را بررسی کنید:**
```bash
# مطمئن شوید UDP 53 باز است
ufw allow 53/udp
# یا
iptables -A INPUT -p udp --dport 53 -j ACCEPT
```

#### dnstt وصل می‌شود ولی ترافیکی رد نمی‌شود (`begin session` هست ولی `begin stream` نه) { #dnstt-connects-but-no-traffic-flows-begin-session-but-no-begin-stream }

**نشانه:** کلاینت (به‌خصوص **MahsaNG v16**) خطای `TLS handshake timeout` یا «failed to detect internet» می‌دهد و هیچ‌وقت واقعاً ترافیک رد نمی‌کند. در خروجی `docker compose logs dnstt` مدام `begin session <id>` تکرار می‌شود، **هر بار با id جدید**، و **هیچ** `begin stream` دیده نمی‌شود.

**علت:** تقریباً همیشه **MTU سمت کلاینت زیادی بزرگ است** و مشکل از سرور نیست. بسته‌های کوچک هندشیک session رد می‌شوند (برای همین session باز می‌شود)، ولی بسته‌های بزرگ‌ترِ باز کردن stream از ظرفیت مسیر DNS یا ریزالور بیشترند و دور ریخته می‌شوند. در نتیجه stream باز نمی‌شود و کلاینت مدام با session تازه دوباره تلاش می‌کند.

**اول مطمئن شوید سرور سالم است**: یک `dnstt-client` استاندارد را مستقیم روی سرور خودتان اجرا کنید و اپ را کاملاً کنار بگذارید. اگر IP سرورتان را برگرداند، کل زنجیرهٔ سرور (NS ← ریزالور ← dns-router ← dnstt ← خروجی sing-box) درست است و مشکل فقط از کلاینت است:

```bash
# مقدار PUBKEY (از outputs/dnstt/server.pub) و t.yourdomain.com را جایگزین کنید
docker run --rm --network host \
  -e GOPROXY='https://proxy.golang.org|https://goproxy.cn|direct' -e GOSUMDB=off \
  golang:1.27-alpine sh -c '
  apk add --no-cache git curl >/dev/null
  git clone https://www.bamsoftware.com/git/dnstt.git /src >/dev/null 2>&1 || git clone https://repo.or.cz/dnstt.git /src >/dev/null 2>&1
  cd /src/dnstt-client && go build -o /usr/local/bin/dnstt-client .
  dnstt-client -udp 8.8.8.8:53 -pubkey PUBKEY t.yourdomain.com 127.0.0.1:7000 &
  sleep 8
  curl -s --socks5-hostname 127.0.0.1:7000 -m 40 https://api.ipify.org; echo
'
```
هم‌زمان `moav logs -f dnstt` را هم تماشا کنید: اگر `begin stream` را دیدید (نه فقط `begin session`) و curl هم IP سرورتان را برگرداند، سرور **قطعاً سالم است**. کلاینت مستقل کار می‌کند چون `effective MTU` کوچکی (حدود ۱۳۲) را توافق می‌کند.

**راه‌حل (سمت کلاینت):** مقدار MTU تونل dnstt را در کلاینت کم کنید.

- **کلاینت مستقل dnstt-client** خودش MTU امن را انتخاب می‌کند و بدون هیچ تنظیمی کار می‌کند.
- **در MahsaNG v16 تنظیمی برای MTU تونل dnstt وجود ندارد**؛ برای همین dnstt در آن اغلب session باز می‌کند ولی stream نه. در MahsaNG بهتر است سراغ **MasterDNS** بروید (تونل DNS داخلی خودِ v16 که MTU کوچک خودش را مدیریت می‌کند، مثلاً آپلود ۱۰۹ و دانلود ۵۰۰، و بدون تنظیم کار می‌کند) یا **Slipstream**. کلاینت مستقل dnstt-client را وقتی به کار ببرید که مشخصاً dnstt با MTU قابل‌تنظیم لازم دارید.

> همین منطقِ «session باز می‌شود ولی چیزی رد نمی‌شود» برای هر تونل DNS صادق است: اگر تست جداسازی بالا موفق باشد، تقریباً هیچ‌وقت سرور مقصر نیست. تنظیمات MTU و transport کلاینت (UDP یا DoH) را بررسی کنید.

#### در dnstt، stream باز می‌شود ولی بلافاصله ریست می‌شود (`connection reset by peer` روی `:1080`) { #dnstt-stream-opens-but-resets-immediately-connection-reset-by-peer-on-1080 }

**نشانه:** در لاگ dnstt بلافاصله بعد از `begin stream` خط `copy stream←upstream: … ->…:1080: read: connection reset by peer` و بعد `end stream` می‌آید و همین تکرار می‌شود. اپلیکیشن کلاینت چیزی مثل `SSH Tunnel established` و بعد `Handshake timeout` نشان می‌دهد.

**علت، ناسازگاری نوع کلاینت است و این رفتار عمدی است (باگ نیست):** کلاینت یک **اپ SSH-over-DNS** است (از نوع HTTP Injector / Dark Tunnel / «SSH + DNSTT») که انتظار دارد آن سر تونل یک **سرور SSH** باشد. تونل‌های DNS در MoaV ترافیک را به **inbound نوع SOCKS5 در sing-box** (`sing-box:1080`) می‌فرستند، *نه* به یک میزبان SSH. پس sing-box بایت‌های هندشیک SSH را می‌گیرد، نمی‌تواند تجزیه‌شان کند و اتصال را ریست می‌کند.

**تونل‌های DNS در MoaV (dnstt، Slipstream، MasterDNS) یک transport برای SOCKS5 هستند، نه میزبان SSH.** کلاینتی به کار ببرید که با سر تونل به زبان SOCKS5 حرف بزند:

- کلاینت مستقل **dnstt-client**، به‌طوری که اپ شما SOCKS5 را روی listener محلی آن تنظیم کند؛
- اپ **MahsaNG v16** (از تونل داخلی **MasterDNS** آن استفاده کنید)؛
- کلاینت‌های **v2ray / sing-box / Xray** که پورت محلی dnstt را به‌عنوان پروکسی SOCKS به کار می‌برند.

اپ‌های تونل SSH که پشت dnstt حساب SSH می‌خواهند **پشتیبانی نمی‌شوند**: پشت تونل‌های DNS در MoaV هیچ سرور SSH وجود ندارد.

---


## سرور و سرویس‌ها { #server-and-services }

خود مجموعه: کانتینرها، گواهی‌ها، دیسک و پنل.

### لغو دسترسی تعداد زیادی کاربر کند است یا تونل‌های فعال را قطع می‌کند { #revoking-many-users-is-slow-drops-live-tunnels }

با لغو دسترسی هر کاربر، sing-box دوباره بارگذاری و xray/trusttunnel ری‌استارت می‌شود و
اتصال‌های موجود لحظه‌ای قطع می‌شوند. اگر چند نام کاربری را یک‌جا بدهید یا از
`--all` استفاده کنید، MoaV لغوها را دسته می‌کند و سرویس‌های پروکسی را **فقط یک بار در
پایان** ریست می‌کند، نه برای هر کاربر یک بار. پس لغو گروهی یعنی فقط یک ریست:

```bash
moav user revoke alice bob carol   # یک ریست در پایان
moav user revoke --all             # لغو همه، با تأیید، یک ریست
moav user revoke --all --yes       # همان، بدون پرسیدن تأیید (برای اسکریپت)
```

این روش را به حلقه‌ای در شل که برای هر کاربر `moav user revoke <name>` را صدا می‌زند ترجیح بدهید؛
آن حلقه هزینهٔ کامل بارگذاری دوباره و ری‌استارت را برای تک‌تک کاربران می‌پردازد.

### سرویس‌ها بالا نمی‌آیند { #services-wont-start }

> **بررسی سریع:** دستور `moav doctor services` را اجرا کنید تا ببینید کدام سرویس‌ها فعال شده‌اند و کدام واقعاً در حال اجرا هستند.

**درست بعد از به‌روزرسانی شروع شد؟** اگر admin، Prometheus یا dns-router مدام ری‌استارت می‌شوند و در لاگشان «Permission denied» می‌بینید، مستقیم به [کانتینرها بعد از به‌روزرسانی با خطای «Permission denied» مدام ری‌استارت می‌شوند](#containers-restart-in-a-loop-with-permission-denied-after-an-update) بروید.

**لاگ‌ها را ببینید:**
```bash
docker compose logs sing-box
docker compose logs certbot
```

**علت‌های رایج:**

1. **گواهی گرفته نشده است:**
   ```bash
   # ببینید گواهی وجود دارد یا نه
   docker compose exec sing-box ls -la /certs/live/

   # اجرای دوبارهٔ certbot
   docker compose run --rm certbot certonly --standalone \
     --non-interactive --agree-tos \
     --email YOUR_EMAIL --domains YOUR_DOMAIN
   ```

2. **پورت از قبل اشغال است:**
   ```bash
   # ببینید چه چیزی پورت 443 را گرفته است
   ss -tlnp | grep 443

   # سرویس مزاحم را متوقف کنید
   systemctl stop nginx  # یا apache2
   ```

3. **پورت 53 از قبل اشغال است (برای dnstt):**

   معمولاً کار systemd-resolved است:
   ```bash
   # ببینید چه چیزی پورت 53 را گرفته است
   ss -ulnp | grep 53

   # توقف و غیرفعال کردن systemd-resolved
   systemctl stop systemd-resolved
   systemctl disable systemd-resolved

   # تنظیم مستقیم DNS
   echo -e "nameserver 1.1.1.1\nnameserver 8.8.8.8" > /etc/resolv.conf
   ```

4. **خطای پیکربندی:**
   ```bash
   # اعتبارسنجی پیکربندی sing-box
   docker compose exec sing-box sing-box check -c /etc/sing-box/config.json
   ```

5. **خطای شبکهٔ Docker («network not found»):**

   وقتی پیش می‌آید که شبکه‌های Docker بعد از اجراهای ناموفق خراب شده باشند:
   ```bash
   # توقف همهٔ کانتینرها و حذف شبکه‌ها
   docker compose down
   docker network prune -f

   # شروع از نو
   docker compose --profile all up -d
   ```

6. **فقط بعضی ایمیج‌ها ساخته شده‌اند:**

   برای همهٔ سرویس‌ها باید `--profile` را مشخص کنید:
   ```bash
   # ساخت همهٔ ایمیج‌ها، از جمله سرویس‌های اختیاری
   docker compose --profile all build --no-cache

   # ساخت فقط سرویس‌های پروکسی
   docker compose --profile proxy build

   # پروفایل‌های موجود: proxy, wireguard, dnstt, trusttunnel, admin, conduit, snowflake, monitoring, all
   ```

7. **پورت از قبل اشغال است (8443 برای Trojan):**

   پورت Trojan را در فایل .env عوض کنید:
   ```bash
   # در .env
   PORT_TROJAN=9443  # یا هر پورت آزاد دیگر
   ```

### دیسک پر شده است { #disk-space-full }

اگر فضای دیسک سرور تمام شود، ممکن است سرویس‌ها بالا نیایند یا رفتار عجیبی نشان بدهند.

**بررسی سریع:**
```bash
df -h /
```

**با `ncdu` ببینید چه چیزی فضا را گرفته است** (ابزار تعاملی تحلیل مصرف دیسک):
```bash
# نصب ncdu
apt install -y ncdu

# اسکن از ریشه (بزرگ‌ترین پوشه‌ها اول می‌آیند؛ با کلیدهای جهت‌دار جابه‌جا شوید)
ncdu /

# اسکن فقط داده‌های Docker
ncdu /var/lib/docker
```

**چیزهایی که معمولاً فضا را می‌خورند:**
```bash
# Docker: حذف ایمیج‌ها، کانتینرها و volume‌های بی‌استفاده
docker system prune -a --volumes

# کش build (جدا از کش ایمیج؛ بعد از build‌های ناموفق ممکن است چندین گیگابایت شود)
docker builder prune -af

# داده‌های Prometheus (اگر مانیتورینگ فعال است، حدود ۵۰ مگابایت در روز)
# مدت نگهداری را در docker-compose.yml کم کنید: --storage.tsdb.retention.time=7d

# فایل‌های لاگ قدیمی
journalctl --vacuum-size=100M

# لاگ کانتینرهای Docker (ممکن است خیلی بزرگ شود)
docker system df -v
```

**لاگ‌های حجیم کانتینرها را کوتاه کنید (فضا فوری آزاد می‌شود و ری‌استارت لازم نیست):**

از MoaV 1.7.6 به بعد، لاگ `json-file` هر کانتینر با anchor به نام
`x-logging` در `docker-compose.yml` به ۳ فایل ۱۰ مگابایتی محدود می‌شود. این سقف *هنگام ساخته شدن
کانتینر* اعمال می‌شود؛ کانتینرهایی که قبل از ارتقا ساخته شده‌اند با همان سیاست
قدیمی (بدون سقف) بزرگ می‌شوند تا وقتی که از نو ساخته شوند.

برای دیدن حجم‌ها و کوتاه کردن لاگ‌ها در همان‌جا:

```bash
# ده تا از بزرگ‌ترین فایل‌های لاگ کانتینرها
sudo du -sh /var/lib/docker/containers/*/*-json.log 2>/dev/null | sort -h | tail

# فایل‌ها را در جا خالی کنید: Docker روی همان FD می‌نویسد و ری‌استارت سرویس
# لازم نیست. کرنل صفحه‌های دیسک را فوری آزاد می‌کند.
sudo truncate -s 0 /var/lib/docker/containers/*/*-json.log

# مطمئن شوید از این به بعد چرخش لاگ اعمال می‌شود
docker inspect moav-sing-box --format '{{json .HostConfig.LogConfig}}'
# خروجی مورد انتظار: {"Type":"json-file","Config":{"max-file":"3","max-size":"10m"}}

# اگر inspect پیکربندی خالی یا پیش‌فرض نشان داد، کانتینرها را به‌اجبار از نو بسازید
# تا سیاست جدید چرخش لاگ اعمال شود:
docker compose up -d --force-recreate
```

دستور `moav doctor logs` (که بخشی از `moav doctor` هم هست) فایل‌های حجیم را
خودکار پیدا می‌کند و به‌صورت تعاملی می‌پرسد که کوتاهشان کند یا نه.

### مشکلات گواهی { #certificate-issues }

> **بررسی سریع:** با `moav doctor dns` مطمئن شوید رکوردهای DNS به سرور شما اشاره می‌کنند و با `moav doctor config` مطمئن شوید فایل‌های گواهی وجود دارند.

**گواهی تمدید نمی‌شود:**
```bash
# تاریخ انقضا را ببینید و اینکه تایمر تمدید خودکار نصب شده یا نه
moav cert status

# همین حالا تمدید را بررسی کنید (اگر گواهی عوض شود سرویس‌های TLS ری‌استارت می‌شوند)
moav cert renew

# نصب (یا نصب دوبارهٔ) تایمر تمدید خودکار روزانه؛ از v1.8.5 با
# `moav start` خودکار نصب می‌شود و نصب‌های قبل از v1.8.5 یک بار به این دستور نیاز دارند
moav cert install
```

> **توجه:** اجرای سادهٔ `docker compose run --rm certbot renew` کار نمی‌کند: سرویس
> compose مقدار entrypoint را برای صدور یک‌باره عوض کرده و به‌جای certbot دستور
> `/bin/sh renew` اجرا می‌شود. از `moav cert renew` استفاده کنید که
> `--entrypoint certbot` را اجبار می‌کند و سرویس‌هایی را که گواهی را هنگام بالا آمدن می‌خوانند ری‌استارت می‌کند.

**دریافت گواهی ناموفق بود:**

- مطمئن شوید رکورد A در DNS به همین سرور اشاره می‌کند
- مطمئن شوید پورت 80 باز است (موقتاً)
- محدودیت‌های نرخ را بررسی کنید: https://letsencrypt.org/docs/rate-limits/

### پنل مدیریت در دسترس نیست { #admin-dashboard-not-accessible }

**ببینید کانتینر در حال اجراست یا نه:**
```bash
docker compose --profile admin ps
docker compose --profile admin logs admin
```

**مطمئن شوید پورت در حال گوش دادن است:**
```bash
# داخل کانتینر
docker exec moav-admin ss -tlnp

# روی میزبان
ss -tlnp | grep 9443
```

**اول روی خود سرور تست کنید:**
```bash
curl -k https://localhost:9443/api/health
# باید این را برگرداند: {"status":"ok","timestamp":"..."}
```

**فایروال را باز کنید:**
```bash
ufw allow 9443/tcp
# یا
iptables -A INPUT -p tcp --dport 9443 -j ACCEPT
```

**مرورگر هشدار امنیتی می‌دهد (حالت بدون دامنه):**

در حالت بدون دامنه، پنل از گواهی خودامضا استفاده می‌کند و این هشدار طبیعی است:

1. روی «Advanced» یا «Show Details» کلیک کنید
2. روی «Proceed to site» یا «Accept the Risk» کلیک کنید

**نشانی‌های دسترسی:**

- با دامنه: `https://yourdomain.com:9443/`
- حالت بدون دامنه: `https://YOUR_SERVER_IP:9443/`

**پنل مدیریت به‌طور پیش‌فرض روی پورت 9443 اجرا می‌شود** (نه 8443). پورت داخلی کانتینر 8443 است، ولی از بیرون به 9443 نگاشت شده است.

### حذف کانفیگ خطای 404 می‌دهد { #delete-config-returns-404 }

**نشانه:** وقتی در پنل مدیریت روی «del» کنار یک کانفیگ اهداشده کلیک می‌کنید، این پیام می‌آید:
```
MahsaNet API returned 404: {"detail":"No Config matches the given query."}
```

**علت:** شناسهٔ حذف در API شبکهٔ MahsaNet مقدار `id` است، نه `hash`. endpoint فهرست کانفیگ‌ها `hash` را برمی‌گرداند، ولی بعضی نسخه‌های API ممکن است `id` را ندهند. حالا MoaV در این حالت خودکار کانفیگ را با hash جست‌وجو می‌کند تا `id` لازم برای حذف را پیدا کند.

**راه‌حل‌ها:**

1. به آخرین نسخهٔ MoaV به‌روزرسانی کنید (این منطق جایگزین را دارد)
2. اگر خطا ادامه داشت، شاید کانفیگ قبلاً در سمت MahsaNet حذف شده باشد؛ روی «Refresh» کلیک کنید تا فهرست دوباره بارگذاری شود

**مرجع API شبکهٔ MahsaNet:** [https://www.mahsaserver.com/backend/api/schema/redoc/](https://www.mahsaserver.com/backend/api/schema/redoc/)

مهم‌ترین endpoint‌ها:

| متد | Endpoint | توضیح |
|--------|----------|-------------|
| GET | `/backend/api/v1/config/` | فهرست کانفیگ‌ها (فیلترهای `?hash=`، `?alias=` و `?is_active=` را پشتیبانی می‌کند) |
| POST | `/backend/api/v1/config/` | ساختن (اهدای) یک کانفیگ |
| DELETE | `/backend/api/v1/config/{id}/` | حذف یک کانفیگ با `id` |

احراز هویت: هدر `Authorization: Token <your-api-key>` در همهٔ درخواست‌ها.

---


## نصب، به‌روزرسانی و ساخت ایمیج { #install-update-and-build }

آوردن MoaV روی سرور و جابه‌جایی بین نسخه‌ها.

### به‌روزرسانی تمام شده، اما سرور هنوز نسخهٔ قدیمی را اجرا می‌کند { #update-finished-but-the-server-still-runs-the-old-version }

دستور `moav update` فقط کد را می‌گیرد. تا وقتی به‌روزرسانی اعمال نشود، چیزی دوباره ساخته یا ری‌استارت نمی‌شود و کانتینرها روی همان ایمیج‌های قدیمی می‌مانند.

**راه‌حل:** با یک دستور اعمالش کنید.

```bash
moav apply                    # ساخت ایمیج‌ها، تازه‌کردن بسته‌ها، بازسازی کانتینرها
```

دفعهٔ بعد هر دو کار را یک‌جا انجام دهید:

```bash
moav update --apply
```

دستورهای `moav apply` و `moav update --apply` **از نسخهٔ 2.5.1 در دسترس‌اند**. دستور `moav apply` هیچ سؤالی نمی‌پرسد و اجرای دوباره‌اش بی‌خطر است. سروری که روی 2.5.0 یا قدیمی‌تر است هنوز `--apply` را نمی‌شناسد: اول `moav update` را اجرا کنید، بعد `moav apply`. اگر در بررسی پیش از اجرا (preflight) متوقف شد (کد خروج 2، بدون هیچ تغییری)، خودش می‌گوید چه چیزی کم است؛ معمولاً انتخاب سرویس‌ها ذخیره نشده است: `moav profiles` را اجرا کنید و دوباره امتحان کنید. همهٔ گزینه‌ها و کدهای خروج در [مرجع خط فرمان](CLI.md#moav-apply) آمده است.

??? warning "قدیمی (پیش از 2.5.1): مراحل دستی به‌روزرسانی. در یکی از نسخه‌های بعدی حذف می‌شود."
    فقط برای نصبی که روی 2.5.0 یا قدیمی‌تر می‌ماند (مثلاً چون روی یک تگ قدیمی‌تر ثابت نگه داشته شده) و `moav apply` ندارد. بعد از `moav update`، مراحلی را که خودش چاپ می‌کند به‌ترتیب اجرا کنید:

    ```bash
    moav build                    # ساخت ایمیج‌های جدید (به چیزی که در حال اجراست دست نمی‌زند)
    moav bootstrap                # فقط اگر به‌روزرسانی بگوید قالب‌های کانفیگ عوض شده‌اند
    moav regenerate-users         # فقط اگر به‌روزرسانی بگوید بسته‌های کاربران را تازه کنید
    moav start                    # بازسازی کانتینرها روی ایمیج‌های جدید
    ```

    از 2.5.1 به بعد، `moav apply` همهٔ این‌ها را با یک دستور انجام می‌دهد.

<!-- LEGACY-PRE-2.5.1: remove together with the other legacy update guidance (MoaV CHANGELOG 2.5.1, Deprecated) -->

### بعد از به‌روزرسانی، کانتینرها با خطای «Permission denied» پشت سر هم ری‌استارت می‌شوند { #containers-restart-in-a-loop-with-permission-denied-after-an-update }

**نشانه:** بعد از به‌روزرسانی، کانتینرهایی که با کاربر root اجرا نمی‌شوند بی‌وقفه ری‌استارت می‌شوند و `moav status` یا `docker ps` آن‌ها را در وضعیت `Restarting` نشان می‌دهد. لاگ‌هایشان (`moav logs admin`، `moav logs prometheus`، `moav logs dns-router`) به «Permission denied» ختم می‌شود:

- کانتینر **admin** نمی‌تواند `/project/VERSION` را بخواند
- کانتینر **Prometheus** نمی‌تواند `prometheus.yml` را بخواند
- کانتینر **dns-router** نمی‌تواند `/app/entrypoint.sh` را اجرا کند

این مشکل معمولاً بعد از به‌روزرسانی از طریق [اپ MoaV Deploy](deploy/index.md) پیش می‌آید. همان به‌روزرسانی از یک نشست shell معمولی مشکلی ایجاد نمی‌کند.

**علت:** به‌روزرسانی در نشستی اجرا شده که umask سخت‌گیرانه دارد (`umask 077`، همان که نشست SSH اپ به کار می‌برد). در نتیجه git فایل‌ها را طوری نوشته که فقط مالکشان به آن‌ها دسترسی دارد و `docker build` همین مجوزها را به داخل ایمیج‌ها برده است؛ برای همین هر کانتینر غیر root روی اولین فایلی که باز می‌کند از کار می‌افتد. این باگ در MoaV 2.5.1 رفع شده است: حالا `moav update`، `moav build` و `moav apply` خودشان umask را تنظیم می‌کنند و مجوز فایل‌هایی را که اجرای قبلی فقط برای مالک گذاشته بود دوباره باز می‌کنند.

**راه‌حل (2.5.1 یا جدیدتر):**

```bash
moav doctor perms             # گزارش می‌دهد کانتینرها چه چیزهایی را نمی‌توانند بخوانند
moav doctor perms --fix       # مجوزهای فایل‌های پروژه را درست می‌کند
moav apply                    # ایمیج‌ها را دوباره می‌سازد و کانتینرها را بازسازی می‌کند
```

دستور `moav doctor perms` برای هر موردی که پیدا کند راه رفعش را هم چاپ می‌کند. اگر بعد از این کار هنوز از یک ایمیج ایراد می‌گیرد، همان خط `moav apply <service> --no-cache` را که برای آن ایمیج چاپ کرده اجرا کنید. به کلیدها، کاربران و گواهی‌ها دست نمی‌خورد و لازم نیست دستی `chmod` بزنید یا مخزن را دوباره clone کنید.

!!! note "هنوز روی 2.5.0 یا قدیمی‌تر هستید؟"
    دستورهای `moav doctor perms` و `moav apply` **از نسخهٔ 2.5.1 در دسترس‌اند** و رفع این باگ هم در همان نسخه آمده است. اول `moav update` را اجرا کنید تا آن را بگیرید، بعد `moav apply`.

### به‌روزرسانی با خطای «local changes would be overwritten» شکست می‌خورد { #update-fails-with-local-changes-would-be-overwritten }

هنگام اجرای `moav update` یا نصب‌کننده ممکن است این را ببینید:

```
error: Your local changes to the following files would be overwritten by merge:
    scripts/client-test.sh
Please commit your changes or stash them before you merge.
Aborting
```

**چرا پیش می‌آید:**

- موقع امتحان‌کردن یک رفع باگ یا قابلیت، فایل‌ها را ویرایش کرده‌اید
- اسکریپت‌های پیکربندی را دستی تغییر داده‌اید
- یک شاخهٔ توسعه را امتحان کرده‌اید و بعد برگشته‌اید

**راه‌حل ۱: از سؤال تعاملی استفاده کنید (توصیه می‌شود)**

نسخه‌های جدید MoaV این وضعیت را تشخیص می‌دهند و چند گزینه پیش رویتان می‌گذارند:
```bash
moav update
# این را نشان می‌دهد:
# ⚠ Local changes detected:
#     M scripts/client-test.sh
# Options:
#   1) Stash changes (save temporarily, can restore later)
#   2) Discard changes (reset to clean state)
#   3) Abort
```

برای نگه‌داشتن تغییراتتان گزینهٔ ۱ را انتخاب کنید و برای دور ریختنشان گزینهٔ ۲ را.

**راه‌حل ۲: stash دستی**

```bash
cd /opt/moav

# تغییراتتان را موقتاً کنار بگذارید
git stash

# حالا به‌روزرسانی کنید
moav update
# یا: git pull

# تغییراتتان را برگردانید (ممکن است conflict پیش بیاید)
git stash pop
```

**راه‌حل ۳: دور ریختن تغییرات**

اگر به تغییرات محلی‌تان نیازی ندارید:
```bash
cd /opt/moav

# همهٔ تغییرات محلی را دور بریزید، چه staged و چه unstaged
git reset --hard

# فایل‌های untracked را پاک کنید
git clean -fd

# حالا به‌روزرسانی کنید
moav update
```

!!! warning "اگر با گزینهٔ «Discard» خود ابزار هم merge شکست خورد"
    انتخاب **2) Discard changes** در سؤال `moav update` (و همین‌طور یک
    `git checkout -- .` ساده) فقط تغییرات **unstaged** را پاک می‌کند، نه تغییرات
    **staged** را. فایل‌هایی که git با `MM` (هم staged و هم unstaged) یا `A` نشان می‌دهد
    (فایل تازه‌ای که stage شده؛ مثلاً یک `docker-compose.yml` ویرایش‌شده یا فایل‌های exporter
    که موقع تست اضافه کرده‌اید) سر جایشان می‌مانند و pull باز هم با این خطا قطع می‌شود:

    ```
    error: Your local changes to the following files would be overwritten by merge:
        docker-compose.yml
    Aborting
    ```

    این بار index را هم ریست کنید و بعد به‌روزرسانی کنید:

    ```bash
    cd /opt/moav
    git reset --hard        # هر دو دسته را پاک می‌کند: staged و unstaged
    git clean -fd           # فایل‌های untracked باقی‌مانده را پاک می‌کند
    moav update
    ```

با هر راهی که `moav update` را به نتیجه برسانید، تا اینجا فقط کد گرفته شده است. کار را با `moav apply` (از 2.5.1 به بعد) تمام کنید تا ایمیج‌ها دوباره ساخته و کانتینرها بازسازی شوند. بخش [به‌روزرسانی تمام شده، اما سرور هنوز نسخهٔ قدیمی را اجرا می‌کند](#update-finished-but-the-server-still-runs-the-old-version) را ببینید.

### بازیابی بعد از به‌روزرسانی ناموفق { #recovering-from-failed-updates }

اگر به‌روزرسانی وسط کار شکست خورد:

```bash
cd /opt/moav

# وضعیت فعلی را ببینید
git status

# اگر merge conflict وجود دارد
git merge --abort

# برگشتن به آخرین وضعیت سالم
git reset --hard HEAD

# دوباره به‌روزرسانی کنید و بعد اعمالش کنید
moav update
moav apply        # از 2.5.1 به بعد؛ نسخه‌های قدیمی‌تر: مراحل دستی قدیمی در بالا
```

**اگر لازم شد همه‌چیز را کامل ریست کنید:**

```bash
cd /opt/moav

# گرفتن آخرین نسخه از remote
git fetch origin

# ریست کامل به شاخهٔ main روی remote
git reset --hard origin/main

# بررسی نتیجه
git status
```

### تغییرات ناسازگار بعد از به‌روزرسانی { #breaking-changes-after-update }

بعضی به‌روزرسانی‌ها تغییرات ناسازگار (breaking changes) دارند که در [CHANGELOG](https://github.com/MotherofallVPNs/moav/blob/main/CHANGELOG.md) علامت خورده‌اند و بعد از آن‌ها باید کانفیگ‌ها را از نو ساخت. نشانه‌هایش:

- کلاینت‌ها بعد از به‌روزرسانی وصل نمی‌شوند
- سرویس‌ها موقع بالا آمدن کرش می‌کنند
- خطاهای مخصوص یک پروتکل (مثلاً «invalid obfuscation password»)

اول دو علت ساده‌تر را کنار بگذارید: به‌روزرسانی‌ای که گرفته شده ولی [هنوز اعمال نشده](#update-finished-but-the-server-still-runs-the-old-version) (`moav apply`)، و کانتینرهایی که با [«Permission denied»](#containers-restart-in-a-loop-with-permission-denied-after-an-update) پشت سر هم ری‌استارت می‌شوند (`moav doctor perms --fix` و بعد `moav apply`). هیچ‌کدام به بازسازی کانفیگ نیاز ندارند.

**گزینهٔ ۱: بازسازی کانفیگ‌ها (کاربران حفظ می‌شوند)**

```bash
moav config rebuild
moav restart
```

این کار کانفیگ سرور را از نو می‌سازد و اطلاعات ورود کاربران را نگه می‌دارد. باید بسته‌های جدید را دوباره به دست همهٔ کاربران برسانید.

**گزینهٔ ۲: شروع از صفر (کلیدهای جدید، کاربران جدید)**

اگر گزینهٔ ۱ جواب نداد یا می‌خواهید همه‌چیز را از نو شروع کنید:

```bash
# پاک‌سازی کامل و نصب از نو
moav uninstall --wipe

# پیکربندی دوباره
cp .env.example .env
nano .env  # مقدارهای DOMAIN، ACME_EMAIL و ADMIN_PASSWORD را تنظیم کنید

# راه‌اندازی از نو
./moav.sh
```

**بعد از هر به‌روزرسانی با تغییر ناسازگار:**

1. بسته‌های جدید کاربران را از پنل مدیریت یا از `outputs/bundles/` دانلود کنید
2. بسته‌ها را به همهٔ کاربران برسانید
3. کاربران باید کانفیگ‌های قدیمی را پاک و کانفیگ‌های جدید را وارد کنند

### خطای «unknown UUID»: کاربران قبلی بعد از به‌روزرسانی وصل نمی‌شوند { #unknown-uuid-existing-users-cant-connect-after-an-update }

**نشانه:** بعد از `moav update` یا `moav bootstrap`، کاربرانی که با `moav user add` ساخته شده‌اند دیگر با پروتکل‌های پروکسی (Reality، Trojan، AnyTLS، Hysteria2، CDN، XHTTP) وصل نمی‌شوند. هندشیک TLS موفق است، اما بعد اتصال رد می‌شود و `moav logs sing-box` این را نشان می‌دهد:

```
inbound/vless[vless-reality-in]: ... unknown UUID: <uuid>
```

**علت:** دستور bootstrap کانفیگ‌های sing-box و xray را از روی قالب‌ها از نو می‌سازد و در این کار، ورودی‌های هر کاربر که `moav user add` یکی‌یکی اضافه می‌کند حذف می‌شد. بسته‌ها و اطلاعات ورود هیچ‌وقت از بین نرفته بودند؛ فقط کانفیگ سرور کاربران را فراموش کرده بود.

**راه‌حل:** کانفیگ سرور را از روی state دوباره هماهنگ کنید. اطلاعات ورود همان می‌ماند، پس بسته‌هایی که قبلاً پخش کرده‌اید همچنان کار می‌کنند:

```bash
moav regenerate-users
```

از نسخهٔ **1.9.1 به بعد** این هماهنگ‌سازی در پایان هر bootstrap خودکار انجام می‌شود و دیگر هیچ به‌روزرسانی‌ای کاربران را از کانفیگ سرور جا نمی‌اندازد.

همین نشانه یک علت دوم و بی‌ربط هم دارد: sing-box از روی نسخه‌ای از کانفیگش اجرا می‌شود که موقع بالا آمدن کانتینر برداشته شده است؛ پس **کاربر تازه‌اضافه‌شده** فقط بعد از ری‌استارت برای پروسهٔ در حال اجرا وجود دارد. نسخهٔ v2.0.0 خودش ری‌استارت می‌کند و بعد نتیجه را بررسی می‌کند و اگر کاربر فعال نشده باشد هشدار می‌دهد. اگر برای کاربری که همین حالا ساخته‌اید `unknown UUID` می‌بینید، `moav restart sing-box` او را فعال می‌کند.

### جابه‌جایی بین شاخه‌ها { #switching-branches }

**رفتن به یک شاخهٔ feature یا تست (یا یک تگ):**
```bash
moav update -b feature-branch-name
moav apply                    # ساخت ایمیج‌ها، تازه‌کردن بسته‌ها، بازسازی کانتینرها
```

**برگشتن به نسخهٔ پایدار (main):**
```bash
moav update -b main
moav apply
```

دستور `moav apply` **از نسخهٔ 2.5.1 در دسترس است**.

??? warning "قدیمی (پیش از 2.5.1): جابه‌جایی دستی با git. در یکی از نسخه‌های بعدی حذف می‌شود."
    فقط برای نصبی که روی 2.5.0 یا قدیمی‌تر می‌ماند و `moav apply` ندارد.

    رفتن به یک شاخهٔ feature یا تست:

    ```bash
    cd /opt/moav
    git fetch origin
    git checkout feature-branch-name
    git pull
    moav build  # در صورت نیاز کانتینرها را دوباره می‌سازد
    ```

    برگشتن به نسخهٔ پایدار (main):

    ```bash
    cd /opt/moav
    git checkout main
    git pull
    moav build
    ```

    دستور `moav build` به‌تنهایی به چیزی که در حال اجراست دست نمی‌زند: بعدش `moav start` را اجرا کنید تا کانتینرها روی ایمیج‌های جدید بازسازی شوند.

<!-- LEGACY-PRE-2.5.1: remove together with the other legacy update guidance (MoaV CHANGELOG 2.5.1, Deprecated) -->

**اگر جابه‌جایی به‌خاطر تغییرات محلی شکست خورد:**
```bash
# اول تغییرات را stash کنید
git stash
git checkout main
git pull

# اگر خواستید، تغییرات را برگردانید
git stash pop
```

### سناریوهای رایج { #common-scenarios }

**امتحان‌کردن یک رفع باگ از گیت‌هاب:**
```bash
# وضعیت فعلی را نگه دارید
cd /opt/moav
git stash

# رفع باگ را بگیرید
git fetch origin
git checkout fix-branch-name
moav apply        # از 2.5.1 به بعد. قدیمی (پیش از 2.5.1): moav build و بعد moav restart

# بعد از تست، به main برگردید
git checkout main
git stash pop  # اگر لازم بود، تغییراتتان را برگردانید
```

<!-- LEGACY-PRE-2.5.1: remove together with the other legacy update guidance (MoaV CHANGELOG 2.5.1, Deprecated) -->

**فایل‌ها را اشتباهی ویرایش کرده‌اید:**
```bash
# ببینید چه چیزی عوض شده
git diff

# اگر می‌خواهید تغییرات بماند، stash کنید
git stash

# اگر می‌خواهید دور بریزید
git checkout -- filename.sh

# یا همهٔ تغییرات را دور بریزید
git checkout -- .
```

**دیدن تغییرات stash‌شده:**
```bash
# فهرست همهٔ stash‌ها
git stash list

# نمایش محتوای آخرین stash
git stash show -p

# اعمال یک stash مشخص
git stash apply stash@{0}

# حذف یک stash
git stash drop stash@{0}
```

---

### ساخت ایمیج روی VPS کم‌حافظه (≤ ۱ گیگابایت رم) شکست می‌خورد { #build-fails-on-low-memory-vps-1-gb-ram }

**نشانه‌ها:** هنگام اجرای `moav start` یا `moav build --profile all` روی یک VPS کوچک، ساخت موازی با یکی از این خطاها از کار می‌افتد (ریشهٔ همه یکی است):

```
target amneziawg-exporter: NotFound: forwarding Ping: no such job mxjreqi1urjzqlsbvdw622pdk
```
یا:
```
target xray: failed to solve: process "/bin/sh -c apk add --no-cache bash ca-certificates tzdata"
did not complete successfully: failed to create endpoint fs4tn8... on network bridge:
failed to find host side interface vethf6f8751: resource temporarily unavailable
```
یا: ساخت حدود ۱۲۰۰ ثانیه (۲۰ دقیقه) معطل می‌ماند و بعد شکست می‌خورد.

**علت:** نسخه‌های جدید Docker Compose (از v2.22 به بعد) به‌طور پیش‌فرض در حالت «bake» کار می‌کنند که همهٔ ایمیج‌ها را با BuildKit موازی می‌سازد. وقتی بیش از ۱۹ ایمیج MoaV هم‌زمان روی یک VPS کم‌منبع ساخته شوند:

- **کمبود حافظه (OOM) در سرویس BuildKit** → `NotFound: no such job ...` (وقتی فشار حافظه goroutine‌های داخلی را می‌کشد، فهرست jobها خراب می‌شود)
- **تمام‌شدن منابع کرنل یا شبکه** → `failed to find host side interface vethN: resource temporarily unavailable` (وقتی کانتینرهای زیادی هم‌زمان بالا می‌آیند، شبکهٔ bridge نمی‌تواند جفت‌های veth را به‌موقع بسازد)
- **swap سنگین** → ساخت ۱۵ تا ۲۰ دقیقه یا بیشتر گیرکرده به نظر می‌رسد و آخرش شکست می‌خورد

هر سه یک مشکل‌اند: عملیات موازی زیاد روی ماشینی که رم کافی برایشان ندارد.

**راه‌حل: ریست‌کردن وضعیت buildx و ساخت ترتیبی ایمیج‌ها:**

> ⚠️ در Compose v2 گزینهٔ `--parallel N` حذف شده است و به‌جای گزینه، نام یک سرویس حساب می‌شود. به‌جایش یکی از روش‌های زیر را به کار ببرید.

```bash
# 1. وضعیت خراب buildx را پاک کنید
docker buildx prune -af
docker buildx rm --force default 2>/dev/null || true

cd /opt/moav

# 2a. روش توصیه‌شده: سرویس‌ها را یکی‌یکی در حلقه بسازید (مطمئن‌ترین روش روی ≤ ۱ گیگابایت رم)
for svc in $(COMPOSE_BAKE=false docker compose --profile all config --services); do
    echo "=== Building $svc ==="
    COMPOSE_BAKE=false docker compose build "$svc" || { echo "FAILED: $svc"; break; }
done

# 2b. روش جایگزین: ترتیبی‌کردن با متغیر محیطی (Compose v2.30 به بعد)
# COMPOSE_BAKE=false COMPOSE_PARALLEL_LIMIT=1 docker compose --profile all build

# 2c. آخرین راه: خاموش‌کردن کامل BuildKit (builder کلاسیک، همیشه ترتیبی)
#     اگر یکی از Dockerfileها از سینتکس مخصوص BuildKit استفاده کند، ممکن است شکست بخورد
# DOCKER_BUILDKIT=0 COMPOSE_DOCKER_CLI_BUILD=0 COMPOSE_BAKE=false \
#     docker compose --profile all build

# 3. وقتی ساخت موفق شد، مثل همیشه استارت کنید
moav start
```

**برای اینکه روی سرورهای کم‌رم تکرار نشود:** این دو خط را به فایل تنظیمات shell خود (`~/.bashrc` یا `~/.zshrc`) اضافه کنید:

```bash
export COMPOSE_BAKE=false
export COMPOSE_PARALLEL_LIMIT=1
```

با خاموش‌بودن bake و محدودشدن موازی‌سازی به 1، ابزار Compose ایمیج‌ها را یکی پس از دیگری می‌سازد. همهٔ ساخت‌ها همچنان موفق می‌شوند؛ فقط به‌جای ۱۹ تا هم‌زمان، یکی‌یکی انجام می‌شوند.

**کِی باید نگران این مشکل باشید:**

| رم | ساخت موازی | ساخت ترتیبی |
|-----|----------------|------------------|
| ≥ ۲ گیگابایت | معمولاً مشکلی ندارد | همیشه مشکلی ندارد |
| ۱ گیگابایت  | زیاد کرش می‌کند (همین مشکل) | مشکلی ندارد ولی کند است (حدود ۱۵ تا ۲۰ دقیقه) |
| < ۱ گیگابایت | پشتیبانی نمی‌شود | امتحان کنید، ولی باز هم ممکن است حافظه کم بیاید |

### رجیستری کانتینر مسدود است (gcr.io، ghcr.io) { #container-registry-blocked-gcrio-ghcrio }

در بعضی کشورها (ایران، روسیه، چین) برخی رجیستری‌های کانتینر مسدودند:

| رجیستری | ایمیج‌های درگیر | وضعیت |
|----------|-----------------|--------|
| `gcr.io` | cAdvisor | اغلب مسدود |
| `ghcr.io` | clash-exporter | اغلب مسدود |
| `docker.io` | بیشتر ایمیج‌های پایه | معمولاً کار می‌کند (mirror هم دارد) |

**نشانه‌ها:**

- دستور `docker pull` گیر می‌کند یا timeout می‌شود
- ساخت با «connection refused» یا «timeout» شکست می‌خورد
- مجموعهٔ مانیتورینگ بالا نمی‌آید

**راه‌حل:** ایمیج‌های مسدود را با `moav build --local` روی خود سرور بسازید:

```bash
# ساخت ایمیج‌هایی که معمولاً مسدودند (gcr.io، ghcr.io)
moav build --local

# ساخت یک ایمیج مشخص
moav build --local cadvisor
moav build --local clash-exporter

# ساخت محلی همهٔ ایمیج‌های خارجی
moav build --local all
```

### ساخت محلی ایمیج‌ها { #building-images-locally }

وقتی رجیستری‌ها مسدودند، MoaV می‌تواند ایمیج‌های مجموعهٔ مانیتورینگ را از سورس بسازد.

**ایمیج‌هایی که می‌شود محلی ساخت:**

| ایمیج | رجیستری | دستور ساخت |
|-------|----------|---------------|
| cAdvisor | gcr.io | `moav build --local cadvisor` |
| clash-exporter | ghcr.io | `moav build --local clash-exporter` |
| Prometheus | docker.io | `moav build --local prometheus` |
| Grafana | docker.io | `moav build --local grafana` |
| Node Exporter | docker.io | `moav build --local node-exporter` |
| Nginx | docker.io | `moav build --local nginx` |
| Certbot | docker.io | `moav build --local certbot` |

**چطور کار می‌کند:**

1. باینری‌های آماده را از بخش releases گیت‌هاب دانلود می‌کند (که مسدود نیست)
2. یک ایمیج Docker محلی می‌سازد
3. فایل `.env` را به‌روز می‌کند تا از ایمیج محلی استفاده شود

**تعیین نسخه‌ها:**

پیش از ساخت، نسخه‌ها را در `.env` مشخص کنید:
```bash
# در .env
PROMETHEUS_VERSION=3.16.0
GRAFANA_VERSION=13.3.1
NODE_EXPORTER_VERSION=1.13.1
CADVISOR_VERSION=0.61.1
```

**ساخت دوباره به‌اجبار:**
```bash
moav build --local --no-cache cadvisor
```

**ساخت محلی همه‌چیز (بدون هیچ pull از رجیستری):**
```bash
moav build --local all
```

این دستور هم سرویس‌های MoaV و هم همهٔ ایمیج‌های خارجی مانیتورینگ را می‌سازد.

---


## مانیتورینگ { #monitoring }

این بخش دربارهٔ Grafana، Prometheus و exporterهاست. هیچ‌کدام از این مشکلات جلوی اتصال کاربران را نمی‌گیرد.

### سیستم بعد از روشن‌کردن مانیتورینگ هنگ می‌کند { #system-hangs-after-starting-monitoring }

اگر سرور بعد از روشن‌کردن مانیتورینگ (به‌خصوص بار اول) هنگ می‌کند یا جواب نمی‌دهد، به احتمال زیاد رم کم آورده است.

**نشانه‌ها:**

- اتصال SSH فریز می‌شود
- دستورها دیگر جواب نمی‌دهند
- سرور از دسترس خارج می‌شود

**راه‌حل ۱: سرور را به حالت عادی برگردانید و مانیتورینگ را غیرفعال کنید**

اگر هنوز می‌توانید با SSH وصل شوید (چند دقیقه صبر کنید):
```bash
# همهٔ سرویس‌های مانیتورینگ را متوقف کنید
docker compose --profile monitoring stop

# یا فقط سرویس‌های سنگین را متوقف کنید
docker stop moav-prometheus moav-grafana moav-cadvisor
```

اگر SSH فریز شده، سرور را از پنل مدیریت VPS ری‌بوت کنید و بعد:
```bash
cd /opt/moav
# مانیتورینگ را موقع بالا آمدن استارت نکنید
moav start proxy admin  # بدون مانیتورینگ
```

**راه‌حل ۲: سرور را ارتقا دهید**

مانیتورینگ دست‌کم ۲ گیگابایت رم می‌خواهد. پیش از فعال‌کردنش، VPS را به ۲ گیگابایت رم یا بیشتر ارتقا دهید.

**راه‌حل ۳: مانیتورینگ سبک‌تر اجرا کنید**

اگر با ۱ گیگابایت رم حتماً متریک لازم دارید، سنگین‌ترین اجزا را خاموش کنید:
```bash
# فقط مانیتورینگ ضروری را استارت کنید (بدون cAdvisor)
docker compose --profile monitoring up -d prometheus grafana node-exporter clash-exporter

# اگر cAdvisor در حال اجراست متوقفش کنید (حدود 150MB مصرف می‌کند)
docker stop moav-cadvisor
```

### داشبورد Grafana عبارت «No Data» را نشان می‌دهد { #grafana-shows-no-data }

> **بررسی سریع:** با `moav doctor services` مطمئن شوید سرویس‌های مانیتورینگ در حال اجرا هستند.

1. ببینید Prometheus در حال اجراست یا نه:
   ```bash
   docker logs moav-prometheus
   ```

2. مطمئن شوید targetها بالا هستند؛ از داخل شبکه به Prometheus وصل شوید:
   ```bash
   docker exec moav-grafana wget -qO- http://prometheus:9091/api/v1/query?query=up
   ```

3. مطمئن شوید سرویس‌ها روی یک شبکهٔ Docker هستند (`moav_net`)

### خطای احراز هویت clash-exporter (401) { #clash-exporter-authentication-error-401 }

**نشانه‌ها:**
```
failed to dial: failed to WebSocket dial: expected handshake response status code 101 but got 401
```

یعنی مقدار `CLASH_API_SECRET` در `.env` با secret داخل کانفیگ sing-box یکی نیست. این معمولاً بعد از bootstrap دوباره پیش می‌آید، وقتی secret داخل volume مربوط به state با `.env` فرق دارد.

**تشخیص مشکل:**
```bash
# مقداری که در .env هست (clash-exporter از این استفاده می‌کند)
grep CLASH_API_SECRET .env

# مقداری که sing-box واقعاً به کار می‌برد (مرجع اصلی)
docker compose exec sing-box cat /etc/sing-box/config.json | python3 -m json.tool | grep -A2 clash_api
```

**راه‌حل:**
```bash
# فایل .env را با secret واقعی sing-box هماهنگ کنید
SECRET=$(docker compose exec sing-box cat /etc/sing-box/config.json | python3 -c "import sys,json; print(json.load(sys.stdin)['experimental']['clash_api']['secret'])")
sed -i "s/^CLASH_API_SECRET=.*/CLASH_API_SECRET=$SECRET/" .env
docker compose restart clash-exporter
```

یا `moav restart monitoring` را اجرا کنید: تابع `ensure_clash_api_secret()` حالا موقع استارت، secretهای کهنه را خودکار از روی volume مربوط به state هماهنگ می‌کند.

### مصرف بالای حافظه توسط cAdvisor { #high-memory-usage-from-cadvisor }

منابع cAdvisor را در `docker-compose.yml` محدود کنید:
```yaml
cadvisor:
  deploy:
    resources:
      limits:
        memory: 256M
```

### متریک‌های Snowflake صفر نشان می‌دهند { #snowflake-metrics-showing-zeros }

آمار Snowflake را exporter از خلاصه‌هایی می‌خواند که در فایل لاگ نوشته می‌شوند. این خلاصه‌ها هر چند وقت یک بار ثبت می‌شوند. اگر Snowflake را تازه استارت کرده‌اید، صبر کنید تا اولین خلاصه ثبت شود:

```bash
# ببینید خلاصه‌ای ثبت شده یا نه
docker exec moav-snowflake cat /var/log/snowflake/snowflake.log | grep "In the"
```

### سرویس exporter برای WireGuard بالا نمی‌آید { #wireguard-exporter-not-starting }

این exporter باید بتواند کانفیگ WireGuard را بخواند. این‌ها را بررسی کنید:
```bash
docker logs moav-wireguard-exporter
ls -la configs/wireguard/wg0.conf
```

### پنل «Geographic Distribution» در GeoIP عبارت No Data را نشان می‌دهد { #geoip-geographic-distribution-shows-no-data }

قابلیت GeoIP لازم دارد که اول پایگاه‌دادهٔ DB-IP Lite دانلود شده باشد.

**قدم ۱: پایگاه‌دادهٔ GeoIP را دانلود کنید**
```bash
docker compose --profile setup run --rm geoip-updater
```

**قدم ۲: مطمئن شوید پایگاه‌داده داخل volume هست**
```bash
docker run --rm -v moav_geoip:/geoip alpine ls -la /geoip/
# باید این را نشان دهد: dbip-country-lite.mmdb (~5MB)
```

**قدم ۳: سرویس‌های exporter را ری‌استارت کنید**
```bash
docker compose restart singbox-exporter xray-exporter wireguard-exporter amneziawg-exporter
```

**قدم ۴: مطمئن شوید GeoIP بارگذاری شده است**
```bash
docker logs moav-singbox-exporter 2>&1 | grep GeoIP
# باید این را نشان دهد: GeoIP: loaded database from /geoip/dbip-country-lite.mmdb
```

**قدم ۵: ببینید متریک‌ها تولید می‌شوند یا نه**
```bash
# برای sing-box:
docker exec moav-grafana wget -qO- http://singbox-exporter:9102/metrics | grep country
# برای xray:
docker exec moav-grafana wget -qO- http://xray-exporter:9103/metrics | grep country
```

**مشکلات رایج:**

| نشانه | علت | راه‌حل |
|---------|-------|-----|
| `GeoIP: could not load ...` | پایگاه‌داده دانلود نشده | سرویس `geoip-updater` را اجرا کنید (قدم ۱ را ببینید) |
| `GeoIP: maxminddb not installed` | ایمیج exporter قدیمی است | ایمیج را دوباره بسازید و کانتینرش را از نو ایجاد کنید: `moav apply singbox-exporter` (از 2.5.1 به بعد؛ نسخه‌های قدیمی‌تر: `moav build singbox-exporter` و بعد `moav start monitoring`) |
| متریک‌ها فقط `country="XX"` نشان می‌دهند | پایگاه‌داده بارگذاری شده ولی IP‌ها به کشور تبدیل نمی‌شوند | شاید پایگاه‌داده خراب باشد؛ `geoip-updater` را دوباره اجرا کنید |
| موقعیت جغرافیایی برای sing-box کار می‌کند ولی برای xray نه | مشکل در قالب لاگ Xray | در `docker logs moav-xray` دنبال خط‌های `accepted` همراه با IP بگردید |
| موقعیت جغرافیایی برای WireGuard هست ولی برای sing-box نه | رابط Clash API در دسترس نیست | در `docker logs moav-singbox-exporter` دنبال خطاهای API بگردید |

مستندات کامل مانیتورینگ در [MONITORING.md](MONITORING.md) است.

---


## دستور moav test و کلاینت داخلی { #moav-test-and-the-built-in-client }

دستور `moav test` کلاینت واقعی را روی سرور خودتان اجرا می‌کند؛ برای همین خطاهایش معمولاً به محیط تست برمی‌گردد، نه به پروتکل‌ها.

### دستور `moav test` در مرحلهٔ ساخت شکست می‌خورد { #moav-test-fails-to-build }

**خطاهای ساخت Docker:**
```bash
# ساخت دوباره بدون cache
moav client build --no-cache

# یا دستی:
docker build --no-cache -t moav-client -f Dockerfile.client .
```

**مشکل شبکه هنگام ساخت:**

- باینری‌های آماده از GitHub/GitLab دانلود می‌شوند
- اگر دانلود شکست بخورد، ساخت به کامپایل از سورس برمی‌گردد (کندتر است)
- مطمئن شوید سرور به اینترنت دسترسی دارد

### دستور `moav test` همهٔ پروتکل‌ها را «skip» نشان می‌دهد { #moav-test-shows-all-protocols-as-skip }

**بستهٔ کاربر پیدا نشده:**
```bash
# ببینید بسته وجود دارد یا نه
ls -la outputs/bundles/user1/

# بستهٔ کاربر را دوباره بسازید
moav user add user1
```

**مشکل در مسیر بسته:**
```bash
# مطمئن شوید بسته فایل‌های کانفیگ را دارد
ls outputs/bundles/user1/
# باید این‌ها را داشته باشد: reality.txt، trojan.txt، hysteria2.yaml و بقیه
```

### دستور `moav test` پیام «sing-box failed to start» می‌دهد { #moav-test-shows-sing-box-failed-to-start }

**مشکل در قالب کانفیگ:**

- نسخهٔ 1.12 و بالاتر sing-box به‌جای outboundهای ویژهٔ منسوخ، `route.final` می‌خواهد
- نسخهٔ sing-box را ببینید: `docker run --rm moav-client sing-box version`

**دیباگ با خروجی مفصل:**
```bash
# کانتینر تست را تعاملی اجرا کنید
docker run --rm -it \
  -v "$(pwd)/outputs/bundles/user1:/config:ro" \
  moav-client /bin/bash

# داخل کانتینر، تست را دستی اجرا کنید
VERBOSE=true CONFIG_DIR=/config /app/client-test.sh
```

### دستور `moav client connect` نمی‌تواند وصل شود { #moav-client-connect-cant-establish-connection }

**ببینید سرور در حال اجراست:**
```bash
moav status
# مطمئن شوید sing-box و بقیهٔ سرویس‌ها "running" هستند
```

**پروتکل‌های دیگر را امتحان کنید:**
```bash
moav client connect user1 --protocol hysteria2
moav client connect user1 --protocol trojan
```

**فایروال سرور را بررسی کنید:**
```bash
# روی سرور
ufw status
ss -tlnp  # پورت‌های TCP
ss -ulnp  # پورت‌های UDP
```

### پورت‌های پروکسی کلاینت از قبل اشغال‌اند { #client-proxy-ports-already-in-use }

**پورت‌ها را در `.env` عوض کنید:**
```bash
# در .env
CLIENT_SOCKS_PORT=10800
CLIENT_HTTP_PORT=18080
```

**یا سرویسی را که پورت را اشغال کرده متوقف کنید:**
```bash
# ببینید چه چیزی از پورت 1080 استفاده می‌کند
ss -tlnp | grep 1080
```

### تست WireGuard پیام «endpoint not reachable» می‌دهد { #wireguard-test-shows-endpoint-not-reachable }

این وضعیت در دو حالت طبیعی است:

- فایروال پورت 51820 (UDP) را مسدود کرده است
- کانتینر WireGuard روی سرور در حال اجرا نیست

**ببینید WireGuard در حال اجراست:**
```bash
docker compose --profile wireguard ps
```

**ببینید UDP مسدود نیست:**
```bash
# از دستگاه کلاینت
nc -vuz YOUR_SERVER_IP 51820
```

### مسیر جایگزین Tor/Snowflake کار نمی‌کند { #torsnowflake-fallback-not-working }

**اتصال Tor مستقل است و به سرور شما نیازی ندارد:**
```bash
# Snowflake را جداگانه تست کنید
docker run --rm moav-client snowflake-client --help
```

**اگر باینری‌ها موجود نیستند:**

- ممکن است دانلود بعضی باینری‌های اختیاری هنگام ساخت شکست بخورد
- در لاگ ساخت دنبال پیام‌های «not available (optional)» بگردید

**دربارهٔ Psiphon:**

- کلاینت MoaV از Psiphon پشتیبانی نمی‌کند
- به‌جایش از [اپ‌های رسمی Psiphon](https://psiphon.ca/en/download.html) استفاده کنید

---


## ریست و بازیابی { #reset-and-recovery }

از محتاطانه‌ترین راه شروع کنید و پله‌پله جلو بروید. **کلیدها و کاربران در همهٔ این روش‌ها سر جایشان می‌مانند**، مگر اینکه خودتان صراحتاً ریست کامل را انتخاب کنید.

### ریست کامل (شروع از صفر) { #full-reset-start-fresh }

اگر اوضاع آن‌قدر خراب است که درست‌شدنی نیست، همه‌چیز را ریست کنید:

```bash
# پاک‌سازی کامل: همهٔ کانتینرها، volumeها، کانفیگ‌ها، کلیدها و بسته‌ها حذف می‌شوند
moav uninstall --wipe

# پیکربندی دوباره
cp .env.example .env
nano .env  # مقدارهای DOMAIN، ACME_EMAIL و ADMIN_PASSWORD را تنظیم کنید

# راه‌اندازی از نو
./moav.sh
```

نتیجه یک نصب کاملاً تمیز است، با کلیدها و گواهی‌های جدید.

### ریست جزئی (داده‌ها می‌مانند) { #partial-reset-keep-data }

کانتینرها را حذف کنید ولی پیکربندی را نگه دارید تا نصب دوباره سریع انجام شود:

```bash
# فقط کانتینرها حذف می‌شوند؛ .env، کلیدها و بسته‌ها می‌مانند
moav uninstall

# نصب دوباره و استارت
./moav.sh install
moav start
```

### فقط bootstrap دوباره { #re-bootstrap-only }

برای ساختن دوبارهٔ کانفیگ سرور، بدون حذف هیچ چیز:

```bash
# فقط فلگ bootstrap را حذف کنید
docker run --rm -v moav_moav_state:/state alpine rm /state/.bootstrapped

# دستور bootstrap را دوباره اجرا کنید
moav bootstrap

# سرویس‌ها را ری‌استارت کنید
moav restart
```

### ریست فقط WireGuard { #reset-only-wireguard }

```bash
# کانفیگ WireGuard را حذف کنید
rm configs/wireguard/wg0.conf configs/wireguard/server.pub

# کلیدهای WireGuard را از state حذف کنید
docker run --rm -v moav_moav_state:/state alpine rm -f /state/keys/wg-server.key /state/keys/wg-server.pub

# فلگ bootstrap را حذف و دوباره اجرایش کنید
docker run --rm -v moav_moav_state:/state alpine rm /state/.bootstrapped
docker compose --profile setup run --rm bootstrap

# سرویس WireGuard را ری‌استارت کنید
docker compose --profile wireguard up -d wireguard
```

### ریست فقط dnstt { #reset-only-dnstt }

```bash
# کانفیگ و کلیدهای dnstt را حذف کنید
rm configs/dnstt/server.conf configs/dnstt/server.pub
docker run --rm -v moav_moav_state:/state alpine rm -f /state/keys/dnstt-*

# فلگ bootstrap را حذف و دوباره اجرایش کنید
docker run --rm -v moav_moav_state:/state alpine rm /state/.bootstrapped
docker compose --profile setup run --rm bootstrap

# سرویس dnstt را ری‌استارت کنید
docker compose --profile dnstunnel up -d dnstt
```

---


## دستورهای کاربردی { #useful-commands }

### دیدن لاگ‌ها { #view-logs }

```bash
# همهٔ سرویس‌ها
docker compose logs

# یک سرویس مشخص
docker compose logs sing-box
docker compose logs -f sing-box  # دنبال‌کردن زنده

# صد خط آخر
docker compose logs --tail=100 sing-box
```

### ری‌استارت سرویس‌ها { #restart-services }

```bash
# ری‌استارت همه (پروفایلی را که استفاده می‌کنید بنویسید)
docker compose --profile all restart

# ری‌استارت یک سرویس مشخص
docker compose --profile proxy restart sing-box

# ساخت کامل از نو
docker compose --profile all down
docker compose --profile all up -d --build
```

### اعمال تغییرات `.env` { #apply-env-changes }

**مهم:** ابزار Docker متغیرهای محیطی را در لحظهٔ ساخته‌شدن کانتینر ثبت می‌کند. با ری‌استارت سادهٔ سرویس، تغییرات `.env` اعمال نمی‌شود.

```bash
# غلط: تغییرات .env را اعمال نمی‌کند
docker compose restart snowflake

# درست: کانتینر را با مقدارهای جدید .env از نو می‌سازد
docker compose up -d --force-recreate snowflake

# یا از moav استفاده کنید (خودش این کار را می‌کند)
moav apply snowflake                          # از 2.5.1 به بعد
moav stop snowflake && moav start snowflake   # همهٔ نسخه‌ها
```

### بررسی مصرف منابع { #check-resource-usage }

```bash
docker stats
```

### تست اتصال { #test-connectivity }

```bash
# تست از روی سرور
curl -I https://google.com

# تست TLS
openssl s_client -connect yourdomain.com:443

# تست یک پروتکل مشخص
# (از کلاینتی اجرا کنید که کار می‌کند)
```

### بارگذاری دوبارهٔ پیکربندی { #reload-configuration }

```bash
# بارگذاری دوبارهٔ sing-box بدون توقف
docker compose exec sing-box sing-box reload

# یا کانتینر را ری‌استارت کنید
docker compose restart sing-box
```

---


## کمک گرفتن { #getting-help }

اگر مشکل همچنان پابرجاست:

1. **لاگ‌ها را جمع کنید:**
   ```bash
   docker compose logs > logs.txt
   ```

2. **پیکربندی را بررسی کنید:**
   ```bash
   docker compose exec sing-box sing-box check -c /etc/sing-box/config.json
   ```

3. **شبکه را بررسی کنید:**
   ```bash
   curl -I https://yourdomain.com
   dig yourdomain.com
   ```

4. **این‌ها را یادداشت کنید:**
   - کدام پروتکل را امتحان می‌کنید
   - کدام اپلیکیشن کلاینت و چه نسخه‌ای
   - پیام‌های خطا
   - مشکل از کِی شروع شد
