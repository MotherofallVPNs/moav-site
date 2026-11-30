# مرجع خط فرمان MoaV

مرجع کامل رابط خط فرمان `moav`.

!!! tip "نسخهٔ خلاصه: `moav help`"
    همهٔ دستورهای این صفحه را `moav help` هم با همین دسته‌بندی فهرست می‌کند. این صفحه
    گزینه‌ها، رفتار هر دستور و مثال‌های کاربردی را به آن اضافه می‌کند. اگر `moav` را بدون آرگومان اجرا کنید،
    منویی تعاملی روی همین دستورها باز می‌شود؛ پس لازم نیست چیزی از این صفحه را حفظ کنید.

!!! tip "ترجیح می‌دهید با گوشی کار کنید؟"
    اپ [MoaV Deploy](deploy/index.md) برای اندروید و iOS همین CLI را از طریق SSH اجرا می‌کند.
    کارهای هفتگی را پوشش می‌دهد: نصب MoaV، افزودن کاربر، دادن بسته به شکل کد QR،
    ری‌استارت کردن یک سرویس و اجرای `moav doctor`.

## نصب { #installation }

```bash
# نصب سراسری دستور moav (از داخل /opt/moav اجرا کنید)
./moav.sh install

# یا اجرای مستقیم اسکریپت
./moav.sh [command]

# حذف دستور سراسری
moav uninstall
```

بعد از نصب، دستور `moav` از هر پوشه‌ای در دسترس است.

---

## مرور سریع { #quick-reference }

```bash
moav                      # منوی تعاملی
moav help                 # نمایش راهنما
moav start                # اجرای همهٔ سرویس‌ها
moav stop                 # توقف همهٔ سرویس‌ها
moav status               # نمایش وضعیت سرویس‌ها
moav logs                 # دیدن لاگ‌ها (حالت دنبال‌کردن)
moav doctor               # اجرای عیب‌یابی
moav update               # گرفتن آخرین نسخه (هنوز چیزی ری‌استارت نمی‌شود)
moav apply                # اعمال به‌روزرسانی روی سرویس‌های در حال اجرا (از 2.5.1)
moav user add NAME        # افزودن کاربر جدید
moav user add --batch 5   # ساختن ۵ کاربر یک‌جا
moav user revoke NAME     # لغو دسترسی کاربر
moav test USERNAME        # تست اتصال
moav cert status          # تاریخ انقضای گواهی TLS و وضعیت تمدید
moav admin password       # بازنشانی رمز عبور مدیریت
moav donate               # اهدای کانفیگ به MahsaNet
```

---

## دستورها { #commands }

### عمومی { #general }

#### `moav` (بدون دستور) { #moav-no-command }
منوی تعاملی (TUI) را باز می‌کند: راهی قدم‌به‌قدم برای انجام همهٔ کارها، بدون اینکه چیزی را حفظ کنید. وضعیت فعلی (سرویس‌های در حال اجرا و، اگر بالا باشند، نشانی پنل مدیریت و Grafana) و این گزینه‌ها را نشان می‌دهد:

```bash
moav
```

```
  Services
  1) Start services        # moav start: انتخاب پروفایل‌ها یا "all"
  2) Stop services         # moav stop
  3) Restart services      # moav restart
  4) View status           # moav status
  5) View logs             # moav logs

  Users & donations
  6) User management       # افزودن / فهرست / لغو دسترسی / بسته‌بندی کاربران ← بستهٔ کاربر
  7) Donate configs        # اهدای کانفیگ به MahsaNet / Psiphon / Snowflake

  System
  8)  Doctor               # moav doctor: عیب‌یابی DNS، پورت‌ها، گواهی‌ها و سرویس‌ها
  9)  Admin password reset # moav admin password
  10) Update MoaV          # moav update
  11) Build/rebuild        # moav build
  12) Export / Import      # پشتیبان‌گیری یا انتقال به سرور دیگر

  0)  Exit
```

هر گزینه معادل یکی از زیردستورهای `moav` است که پایین‌تر توضیح داده شده؛ منو فقط ورودی راحت‌تری به همان‌هاست.

#### `moav help` { #moav-help }
پیام راهنما را با همهٔ دستورهای موجود نمایش می‌دهد.

```bash
moav help
moav --help
moav -h
```

#### `moav version` { #moav-version }
نسخهٔ MoaV را نشان می‌دهد.

```bash
moav version
moav --version
```

#### `moav install` { #moav-install }
دستور `moav` را به‌صورت سراسری در `/usr/local/bin` نصب می‌کند.

```bash
./moav.sh install
```

#### `moav uninstall` { #moav-uninstall }
کانتینرهای MoaV و دستور سراسری را حذف می‌کند.

```bash
moav uninstall           # حذف کانتینرها، نگه‌داشتن داده‌ها (.env، کلیدها، بسته‌ها)
moav uninstall --wipe    # حذف همه‌چیز (آماده برای نصب از صفر)
```

**بدون `--wipe` (پیش‌فرض):**

- همهٔ کانتینرهای Docker را متوقف و حذف می‌کند
- دستور سراسری `moav` را حذف می‌کند
- این‌ها را نگه می‌دارد: `.env`، کلیدها، گواهی‌ها، بسته‌های کاربران و volume‌های Docker

**با `--wipe`:**

- همهٔ کانتینرهای Docker و volume‌هایشان را حذف می‌کند
- فایل `.env` و همهٔ کانفیگ‌های ساخته‌شده را حذف می‌کند
- همهٔ کلیدها و گواهی‌ها را حذف می‌کند
- همهٔ بسته‌های کاربران را حذف می‌کند
- دستور سراسری `moav` را حذف می‌کند

بعد از `--wipe`، برای راه‌اندازی از صفر `cp .env.example .env` و سپس `./moav.sh` را اجرا کنید.

---

### راه‌اندازی و پیکربندی { #setup-configuration }

#### `moav check` { #moav-check }
پیش‌نیازها را بررسی می‌کند (Docker، وابستگی‌ها، پورت‌ها).

```bash
moav check
```

#### `moav doctor` { #moav-doctor }
مشکلات رایج MoaV را عیب‌یابی می‌کند.

```bash
moav doctor              # اجرای همهٔ بررسی‌ها
moav doctor docker       # Docker و پیش‌نیازها
moav doctor memory       # رم در دسترس
moav doctor disk         # فضای دیسک
moav doctor logs         # حجم فایل لاگ کانتینرها (پیشنهاد می‌دهد فایل‌های حجیم را خالی کند)
moav doctor dns          # رکوردهای DNS
moav doctor services     # سرویس‌های فعال در برابر سرویس‌های در حال اجرا
moav doctor config       # فایل‌های کانفیگ و کلیدها
moav doctor perms        # مجوزهای checkout و ایمیج‌ها (از 2.5.1)
moav doctor perms --fix  # ...و ترمیم checkout (از 2.5.1)
moav doctor ports        # در دسترس بودن پورت‌ها
moav doctor conflicts    # سلامت تونل‌های DNS (همه از طریق dns-router روی پورت 53 هستند)
moav doctor env          # مقایسهٔ .env با .env.example
moav doctor updates      # بررسی به‌روزرسانی‌های MoaV
```

**بررسی‌های موجود:**

- `docker`: اجرا بودن Docker daemon، در دسترس بودن Compose و خلاصهٔ مصرف دیسک Docker
- `memory`: کل رم و حافظهٔ آزاد؛ اگر کمتر از ۱ گیگابایت باشد، یا با مانیتورینگ فعال کمتر از ۲ گیگابایت، هشدار می‌دهد
- `disk`: فضای دیسک روی پارتیشن ریشه و پارتیشن Docker؛ اگر فضای آزاد کمتر از ۲ گیگابایت باشد هشدار می‌دهد
- `logs`: در مسیر `/var/lib/docker/containers/*/*-json.log` فایل‌های بزرگ‌تر از ۱۰۰ مگابایت را پیدا می‌کند، فایل‌های حجیم را با نام کانتینرشان فهرست می‌کند و می‌پرسد که درجا خالی‌شان کند یا نه. دستور `truncate -s 0` توصیف‌گر فایل (FD) را باز نگه می‌دارد و Docker به نوشتن ادامه می‌دهد، پس ری‌استارت سرویس لازم نیست. در نشست‌های غیرتعاملی (cron یا اجرای pipe‌شده) سؤالی نمی‌پرسد و به‌جایش دستور دستی را چاپ می‌کند. لاگ کانتینرهایی که پیش از نسخهٔ 1.7.6 ساخته شده‌اند با پیش‌فرض بی‌سقف Docker بزرگ و بزرگ‌تر می‌شود تا وقتی که کانتینر از نو ساخته شود؛ این بررسی سریع‌ترین راه پس گرفتن آن فضا بدون ری‌استارت کامل است
- `dns`: رکوردهای DNS پروتکل‌های فعال را بررسی می‌کند (رکوردهای A، واگذاری NS و CDN)
- `services`: سرویس‌های فعال در `.env` را با کانتینرهای در حال اجرا مقایسه می‌کند و سرویس‌هایی را که مدام کرش و ری‌استارت می‌کنند مشخص می‌کند
- `config`: بررسی می‌کند که bootstrap اجرا شده باشد و فایل کانفیگ پروتکل‌های فعال وجود داشته باشد
- `perms`: **از نسخهٔ 2.5.1 در دسترس است.** وقتی فایل‌های checkout برای کانتینرهایی که آن‌ها را mount می‌کنند خواندنی نباشد، یا کاربر غیر root یک ایمیجِ محلی‌ساخته‌شده نتواند entrypoint همان ایمیج را بخواند یا اجرا کند، این بررسی ناموفق می‌شود. همین مشکل است که باعث می‌شود بعد از به‌روزرسانی با umask سخت‌گیرانه، سرویس‌های admin، Prometheus یا dns-router با خطای «Permission denied» در حلقهٔ ری‌استارت بیفتند. دستور `moav doctor perms --fix` فایل‌های checkout را ترمیم می‌کند؛ بعد از آن `moav apply` را اجرا کنید تا ایمیج‌ها دوباره build و کانتینرها از نو ساخته شوند. [عیب‌یابی](TROUBLESHOOTING.md#containers-restart-in-a-loop-with-permission-denied-after-an-update) را ببینید
- `ports`: بررسی می‌کند که پورت‌های لازم در حال گوش‌دادن باشند و وجود systemd-resolved روی پورت 53 را تشخیص می‌دهد
- `conflicts`: سلامت تونل‌های DNS را بررسی می‌کند. تونل‌ها (dnstt، MasterDNS و XDNS) از طریق `dns-router` پورت 53 را به اشتراک می‌گذارند و بر اساس زیردامنه (`t.`/`m.`/`x.`) از هم جدا می‌شوند، پس کنار هم کار می‌کنند. این بررسی وضعیت فعال در برابر در حال اجرا را می‌سنجد و مطمئن می‌شود `dns-router` در حلقهٔ کرش نیفتاده باشد. هر تونل را می‌توانید جداگانه با `ENABLE_*` یا `moav switch-dns` روشن و خاموش کنید
- `env`: فایل `.env` را با `.env.example` مقایسه می‌کند تا متغیرهای جاافتاده پیدا شوند و متغیرهای حیاتیِ جاافتاده را مشخص می‌کند
- `updates`: نسخهٔ فعلی را با آخرین انتشار در گیت‌هاب مقایسه می‌کند

#### `moav bootstrap` { #moav-bootstrap }
راه‌اندازی اولیه را انجام می‌دهد: کلیدها را می‌سازد، گواهی TLS می‌گیرد و کاربران اولیه را ایجاد می‌کند.

```bash
moav bootstrap
```

این دستور:

1. پیش‌نیازها را بررسی می‌کند
2. دامنه، ایمیل و رمز عبور مدیریت را می‌پرسد (اگر در `.env` نباشند)
3. جفت‌کلیدهای Reality و dnstt را می‌سازد
4. گواهی Let's Encrypt می‌گیرد
5. کاربران اولیه را ایجاد می‌کند
6. بسته‌های کاربران را می‌سازد

#### `moav domainless` { #moav-domainless }
حالت بدون دامنه را برای سرورهایی که دامنه ندارند فعال می‌کند.

```bash
moav domainless
```

سرویس‌های در دسترس در حالت بدون دامنه:

- Reality (VLESS+Reality)
- XHTTP (VLESS+XHTTP+Reality)
- WireGuard (مستقیم + wstunnel)
- AmneziaWG (نسخهٔ مبهم‌سازی‌شدهٔ WireGuard)
- Telegram MTProxy (fake-TLS)
- پنل مدیریت (با گواهی خودامضا)
- Conduit (اهدای پهنای باند به Psiphon)
- Snowflake (اهدای پهنای باند به Tor)

#### `moav profiles` { #moav-profiles }
سرویس‌های پیش‌فرض `moav start` را به‌صورت تعاملی تغییر می‌دهد.

```bash
moav profiles
```

انتخابتان در متغیر `DEFAULT_PROFILES` در فایل `.env` ذخیره می‌شود.

#### `moav update` { #moav-update }
MoaV را از مخزن git به‌روزرسانی می‌کند.

```bash
moav update              # به‌روزرسانی از شاخهٔ فعلی؛ بعدش moav apply را اجرا کنید
moav update --apply      # به‌روزرسانی و اعمال با یک دستور (از 2.5.1)
moav update -b dev       # رفتن به شاخهٔ dev و به‌روزرسانی
moav update -b main      # برگشتن به شاخهٔ main
moav update --yes        # بدون پرسش (cron، یا SSH بدون TTY)
moav update --yes --apply  # بدون پرسش، و در پایان روی ایمیج‌های جدید (از 2.5.1)
```

**گزینه‌ها:**

- `-b BRANCH`: پیش از به‌روزرسانی به شاخه (یا تگ) مشخص‌شده می‌رود
- `-y`، `--yes`: هیچ‌وقت سؤالی نمی‌پرسد (معادل `MOAV_NONINTERACTIVE=1`). تغییرات محلی stash می‌شوند و پین‌های نسخه و متغیرهای جدید `.env` اعمال می‌شوند
- `--apply`: **از نسخهٔ 2.5.1 در دسترس است.** اگر بعد از به‌روزرسانی چیزی برای اعمال مانده باشد، [`moav apply`](#moav-apply) را اجرا می‌کند و با کد خروج همان دستور خارج می‌شود

اگر تغییرات محلی پیدا شود، می‌پرسد که stash شوند یا دور ریخته شوند.

**به‌روزرسانی فقط کد را می‌گیرد.** تا وقتی [`moav apply`](#moav-apply) را اجرا نکنید (یا `--apply` نداده باشید)، چیزی دوباره build یا ری‌استارت نمی‌شود. خود `moav update` در پایان به همین دستور اشاره می‌کند، و اگر بعداً `moav update` چیز تازه‌ای پیدا نکند ولی به‌روزرسانی قبلی هنوز اعمال نشده باشد، یادآوری می‌کند.

!!! note "از نسخهٔ 2.5.1 در دسترس است"
    دستورهای `moav apply` و `moav update --apply` با MoaV 2.5.1 آمده‌اند. سروری که روی 2.5.0 یا قدیمی‌تر است هنوز `--apply` را نمی‌شناسد: اول `moav update` و بعد `moav apply` را اجرا کنید.

??? warning "قدیمی (پیش از 2.5.1): مراحل دستی به‌روزرسانی. در یکی از نسخه‌های آینده حذف می‌شود."
    فقط برای سروری که کدش (checkout) روی 2.5.0 یا قدیمی‌تر می‌ماند (مثلاً روی یک تگ قدیمی پین شده) و `moav apply` ندارد. بعد از `moav update`، مراحلی را که چاپ می‌کند به‌ترتیب اجرا کنید:

    ```bash
    moav build                    # ساخت ایمیج‌های جدید (به چیزی که در حال اجراست دست نمی‌زند)
    moav bootstrap                # فقط اگر به‌روزرسانی بگوید قالب‌های کانفیگ تغییر کرده‌اند
    moav regenerate-users         # فقط اگر به‌روزرسانی بگوید بسته‌های کاربران را تازه کنید
    moav start                    # ساخت دوبارهٔ کانتینرها روی ایمیج‌های جدید
    ```

    از 2.5.1 به بعد، `moav apply` همهٔ این‌ها را با یک دستور انجام می‌دهد. خود این دستورها حذف نمی‌شوند.

<!-- LEGACY-PRE-2.5.1: remove together with the other legacy update guidance (MoaV CHANGELOG 2.5.1, Deprecated) -->

#### `moav apply` { #moav-apply }
کد فعلی (checkout) را با یک دستور و بدون هیچ پرسشی روی سرویس‌های در حال اجرا اعمال می‌کند. **از نسخهٔ 2.5.1 در دسترس است.**

```bash
moav apply                    # ساخت ایمیج‌ها، تازه‌کردن بسته‌ها، ساخت دوبارهٔ کانتینرها
moav apply xray               # اعمال فقط برای یک سرویس یا پروفایل
moav apply --no-cache         # ساخت بدون cache لایه‌های Docker
moav apply --status           # وضعیت apply جاری یا آخرین apply
moav apply --status --json    # همان، در قالب یک سند JSON
```

این همان دستوری است که بعد از `moav update` یا بعد از ویرایش `.env` اجرا می‌کنید. جای اجرای دستی `moav build`، `moav bootstrap`، `moav regenerate-users` و `moav start` را می‌گیرد. هیچ‌وقت سؤالی نمی‌پرسد و اجرای دوباره‌اش بی‌خطر است: ایمیجی که تغییر نکرده از cache می‌آید، و کانتینری که ایمیج و کانفیگش عوض نشده به کارش ادامه می‌دهد.

**مراحل** که هر کدام با `[moav-apply] step N/6: NAME` اعلام می‌شود:

1. `preflight`: فایل `.env`، Docker، انجام‌شدن bootstrap و اینکه چه چیزی باید اعمال شود. فایل‌هایی از checkout را هم که به‌روزرسانی قبلی فقط برای مالکشان خواندنی گذاشته دوباره باز می‌کند
2. `build`: پروفایل‌های پیش‌فرض ذخیره‌شده، یا سرویس‌هایی که نام برده‌اید
3. `bootstrap`: فقط وقتی آخرین به‌روزرسانی قالب‌های کانفیگ را تغییر داده باشد (کلیدها و کاربران حفظ می‌شوند)
4. `regenerate-users`: بسته‌های کاربران را تازه می‌کند (کلیدها همان می‌مانند)
5. `start`: کانتینرها را روی ایمیج‌های جدید از نو می‌سازد
6. `cleanup`: ایمیج‌های dangling را حذف می‌کند (ایمیج‌های تگ‌دار و در حال استفاده می‌مانند)

**آرگومان‌ها:**

- `SERVICE|PROFILE`: فقط همین‌ها را اعمال می‌کند (همان نام‌هایی که `moav build` می‌پذیرد). مرحلهٔ bootstrap را رد می‌کند و `regenerate-users` را هم، مگر اینکه `--regenerate` داده باشید

**گزینه‌ها:**

- `--no-cache`: ساخت بدون cache لایه‌های Docker
- `--regenerate`: اجرای `regenerate-users` (در apply کامل، پیش‌فرض همین است)
- `--no-regenerate`: رد کردن `regenerate-users`
- `--no-bootstrap`: هیچ‌وقت دوباره bootstrap نمی‌کند، حتی اگر قالب‌های کانفیگ تغییر کرده باشند
- `--status`: وضعیت apply جاری یا آخرین apply را چاپ می‌کند و با کد 0 خارج می‌شود
- `--json`: همراه با `--status`: خروجی در قالب یک سند JSON

**کدهای خروج:**

| کد | معنی |
|---|---|
| `0` | اعمال شد |
| `1` | خطا در نحوهٔ استفاده |
| `2` | مرحلهٔ preflight ناموفق بود؛ چیزی تغییر نکرد |
| `3` | یک apply دیگر در حال اجراست؛ چیزی تغییر نکرد |
| `10` | مرحلهٔ build ناموفق بود؛ چیزی ری‌استارت نشد |
| `11` | مرحلهٔ bootstrap ناموفق بود؛ چیزی ری‌استارت نشد |
| `12` | دستور `regenerate-users` ناموفق بود؛ با این حال سرویس‌ها روی ایمیج‌های جدید اجرا شدند |
| `13` | مرحلهٔ start ناموفق بود |
| `130` / `143` | اجرا قطع شد (SIGINT / SIGTERM) |

اگر preflight با کد خروج 2 متوقف شود، می‌گوید چه چیزی کم است. معمولاً مشکل این است که انتخاب سرویس‌ها ذخیره نشده: یک بار `moav profiles` را اجرا کنید و بعد دوباره `moav apply`.

**اجرای مستقل از نشست** (با بسته‌شدن نشست SSH هم ادامه پیدا می‌کند):

```bash
nohup moav apply > apply.log 2>&1 < /dev/null &
moav apply --status --json      # state: running|ok|failed|interrupted|idle
```

خط آخر خروجی همیشه `[moav-apply] exit=CODE result=...` است.

#### `moav setup-dns` { #moav-setup-dns }
با غیرفعال کردن systemd-resolved، پورت 53 را برای dnstt آزاد می‌کند.

```bash
moav setup-dns
```

این دستور:

1. سرویس systemd-resolved را متوقف می‌کند
2. اجرای خودکارش هنگام بوت را غیرفعال می‌کند
3. فایل `/etc/resolv.conf` را با سرورهای DNS عمومی تنظیم می‌کند

---

### مدیریت سرویس‌ها { #service-management }

#### `moav start` { #moav-start }
سرویس‌ها را اجرا می‌کند.

```bash
moav start                    # اجرای DEFAULT_PROFILES از .env
moav start all                # اجرای همهٔ سرویس‌هایی که ENABLE_* آن‌ها true است
moav start proxy              # اجرای فقط پروفایل proxy
moav start proxy admin        # اجرای چند پروفایل
moav start proxy wireguard admin  # اجرای سه پروفایل
```

**آرگومان‌ها:**

- بدون آرگومان: از `DEFAULT_PROFILES` در `.env` استفاده می‌کند
- نام پروفایل‌ها: پروفایل‌های مشخصی را اجرا می‌کند (با فاصله از هم جدا کنید)
- `--force` / `-f`: پرسش مربوط به فیلتر پروفایل‌ها را رد می‌کند (پایین را ببینید)

##### پروفایل‌های غیرفعال { #disabled-profiles }

دستور `moav start` به فلگ‌های `ENABLE_*` در `.env` پایبند است:

- **بدون آرگومان** یا **`moav start all`**: فقط پروفایل‌هایی را اجرا می‌کند که `ENABLE_*` آن‌ها `true` است. هر چه غیرفعال باشد رد می‌شود (پیام `Skipping disabled profiles: <list>` را می‌بینید).
- **`moav start <name>`** برای پروفایلی که در `.env` غیرفعال است: سه گزینه پیش رویتان می‌گذارد:
  1. **Enable + start**: مقدار `ENABLE_*=true` را در `.env` می‌گذارد و بعد اجرا می‌کند (برای دفعه‌های بعد هم می‌ماند).
  2. **Skip**: اجرا نمی‌کند؛ `.env` دست‌نخورده می‌ماند.
  3. **Start once**: همین حالا اجرا می‌کند بدون اینکه `.env` را تغییر دهد (دفعهٔ بعد خودکار اجرا نمی‌شود).

  برای پروفایل‌هایی که چند فلگ پشتشان است (`proxy`، `dnstunnel`)، گزینهٔ ۱ نشان می‌دهد کدام فلگ‌ها را باید دستی تنظیم کنید. با `--force` این پرسش رد می‌شود. در شِل‌های غیرتعاملی، پیش‌فرض رد کردن (Skip) است.

#### `moav stop` { #moav-stop }
سرویس‌ها را متوقف می‌کند.

```bash
moav stop                     # توقف همهٔ سرویس‌های در حال اجرا
moav stop sing-box            # توقف یک سرویس مشخص
moav stop conduit snowflake   # توقف چند سرویس
moav stop -r                  # توقف و حذف کانتینرها
moav stop sing-box -r         # توقف یک سرویس مشخص و حذف کانتینرش
```

**گزینه‌ها:**

- `-r`: بعد از توقف، کانتینرها را حذف هم می‌کند (نه فقط توقف)

#### `moav restart` { #moav-restart }
سرویس‌ها را ری‌استارت می‌کند.

```bash
moav restart                  # ری‌استارت همهٔ سرویس‌های در حال اجرا
moav restart sing-box         # ری‌استارت یک سرویس مشخص
moav restart sing-box admin   # ری‌استارت چند سرویس
```

#### `moav status` { #moav-status }
وضعیت همهٔ سرویس‌ها را نشان می‌دهد.

```bash
moav status
```

این موارد را نمایش می‌دهد:

- وضعیت کانتینرها (در حال اجرا/متوقف)
- وضعیت سلامت
- نگاشت پورت‌ها
- مدت زمان اجرا (uptime)

#### `moav logs` { #moav-logs }
لاگ سرویس‌ها را نشان می‌دهد.

```bash
moav logs                     # همهٔ لاگ‌ها، حالت دنبال‌کردن (برای خروج Ctrl+C)
moav logs sing-box            # لاگ یک سرویس مشخص
moav logs sing-box conduit    # چند سرویس
moav logs -n                  # ۱۰۰ خط آخر، بدون دنبال‌کردن
moav logs sing-box -n         # یک سرویس مشخص، بدون دنبال‌کردن
moav logs -f conduit          # حالت دنبال‌کردن به‌صورت صریح
```

**گزینه‌ها:**

- `-n`، `--no-follow`: ۱۰۰ خط آخر را بدون دنبال‌کردن نشان می‌دهد
- `-f`، `--follow`: حالت دنبال‌کردن (پیش‌فرض)

#### `moav build` { #moav-build }
ایمیج‌های Docker را می‌سازد.

```bash
moav build                    # ساخت همهٔ ایمیج‌ها
moav build sing-box           # ساخت یک ایمیج مشخص
moav build conduit snowflake  # ساخت چند ایمیج
```

---

### تنظیم شبکه { #network-tuning }

#### `moav net [status|apply|revert]` { #moav-net-statusapplyrevert }

تنظیم شبکه در سطح کرنل: کنترل ازدحام BBR به‌همراه بافرهای سوکت بزرگ‌تر. ترافیک عبور از فیلترینگ
برای بیرون‌آمدن از شبکه‌های سانسورشده مسیرهای طولانی و اغلب پر از packet loss را طی می‌کند؛ درست همان‌جایی که
الگوریتم پیش‌فرض (`cubic`) از نفس می‌افتد و BBR نرخ انتقال را نگه می‌دارد. بافرهای UDP بزرگ‌تر هم نمی‌گذارند
پروتکل‌های QUIC/UDP (یعنی Hysteria2 و WireGuard) زیر بار، بسته دور بریزند.

```bash
moav net            # status: مقدارهای فعلی sysctl در برابر مقدارهای پیشنهادی (پیش‌فرض)
moav net status
moav net apply      # نوشتن مجموعهٔ تنظیمات و بارگذاری دوبارهٔ sysctl
moav net revert     # حذف آن و بارگذاری دوباره
```

همه‌چیز در یک فایل sysctl اختصاصی نوشته می‌شود؛ برای همین `revert` تمیز انجام می‌شود و ردی
در بقیهٔ تنظیمات sysctl شما نمی‌گذارد. نصب‌کننده هنگام راه‌اندازی پیشنهاد می‌دهد این تنظیمات را اعمال کند.

### گواهی‌ها { #certificates }

گواهی‌های TLS برای Trojan، Hysteria2، CDN VLESS، AnyTLS و پنل مدیریت، وقتی `DOMAIN` تنظیم شده باشد، از Let's Encrypt گرفته می‌شوند (با سرویس `certbot` که همراه MoaV است). این گواهی‌ها بعد از ۹۰ روز منقضی می‌شوند و MoaV تمدیدشان را خودش مدیریت می‌کند.

#### `moav cert status` { #moav-cert-status }
تاریخ انقضای گواهی را نشان می‌دهد و می‌گوید زمان‌بندی تمدید خودکار نصب شده یا نه.

```bash
moav cert status
```

در حالت بدون دامنه گزارش می‌دهد که هیچ گواهی Let's Encrypt در کار نیست و بدون خطا خارج می‌شود.

#### `moav cert renew` { #moav-cert-renew }
همین حالا بررسی تمدید را اجرا می‌کند. فقط وقتی تمدید می‌کند که گواهی در بازهٔ تمدید Let's Encrypt باشد، و سرویس‌هایی را که گواهی را هنگام شروع بارگذاری می‌کنند (sing-box، wstunnel، trusttunnel، admin، grafana، grafana-proxy) **فقط وقتی گواهی واقعاً عوض شده باشد** ری‌استارت می‌کند.

```bash
moav cert renew
```

> دستور `docker compose run --rm certbot renew` را مستقیم اجرا **نکنید**: سرویس `certbot` در compose برای صدور یک‌باره، entrypoint خودش را بازنویسی کرده است؛ در نتیجه آن دستور `/bin/sh renew` را اجرا می‌کند و اصلاً certbot را صدا نمی‌زند. دستور `moav cert renew` entrypoint درست را به کار می‌گیرد.

#### `moav cert install` { #moav-cert-install }
زمان‌بندی روزانهٔ تمدید خودکار را نصب می‌کند. هر جا systemd باشد از یک **systemd timer** (`moav-cert-renew.timer`) استفاده می‌کند و روی میزبان‌های بدون systemd سراغ `/etc/cron.d/moav-cert-renew` می‌رود. تایمر هر روز با تأخیری تصادفی اجرا می‌شود که با خیال راحت در بازهٔ تمدید جا می‌گیرد.

```bash
moav cert install
```

این زمان‌بندی اولین باری که `moav start` با `DOMAIN` تنظیم‌شده اجرا شود **خودکار** نصب می‌شود. اگر نمی‌خواهید، در `.env` مقدار `CERT_AUTORENEW=false` را بگذارید.

#### `moav cert uninstall` { #moav-cert-uninstall }
تایمر یا cron job تمدید خودکار را حذف می‌کند (در این صورت گواهی‌ها حداکثر تا ۹۰ روز دیگر منقضی می‌شوند، مگر اینکه دستی تمدید شوند).

```bash
moav cert uninstall
```

**بازیابی گواهی‌ای که منقضی شده:** اول `moav update` و بعد `moav cert renew`. ابزار certbot گواهی را درجا دوباره صادر می‌کند (چالش webroot روی پورت 80 همچنان کار می‌کند) و تایمر در `moav start` بعدی خودش نصب می‌شود.

---

### مدیریت کاربران { #user-management }

#### `moav users` { #moav-users }
همهٔ کاربران را فهرست می‌کند.

```bash
moav users
moav user list    # همان دستور بالا
```

#### `moav user add` { #moav-user-add }
یک یا چند کاربر را به همهٔ سرویس‌ها اضافه می‌کند. کاربر را از **پنل مدیریت** هم می‌توانید بسازید (User Bundles → + Create User).

```bash
# یک کاربر
moav user add john            # افزودن کاربر 'john'
moav user add john --package  # افزودن کاربر و ساختن بستهٔ zip
moav user add john -p         # شکل کوتاه

# چند کاربر
moav user add alice bob charlie           # افزودن سه کاربر
moav user add alice bob charlie -p        # افزودن سه کاربر همراه با بستهٔ zip

# حالت دسته‌ای (شماره‌گذاری خودکار)
moav user add --batch 5                   # ساختن user01، user02، ... تا user05
moav user add --batch 10 --prefix team    # ساختن team01، team02، ... تا team10
moav user add --batch 5 --prefix dev -p   # ساختن dev01 تا dev05 همراه با بسته
```

**گزینه‌ها:**

- `--package`، `-p`: فایل zip قابل‌توزیع همراه با راهنمای HTML می‌سازد
- `--batch N`، `-b N`: تعداد N کاربر با نام‌های خودکار می‌سازد
- `--prefix NAME`: پیشوند نام‌های کاربری در حالت دسته‌ای (پیش‌فرض: «user»)

**ویژگی‌های حالت دسته‌ای:**

- شماره‌گذاری هوشمند: اگر user01 تا user03 وجود داشته باشند، `--batch 2` کاربرهای user04 و user05 را می‌سازد
- سرویس‌ها فقط یک بار در پایان reload می‌شوند (نه بعد از هر کاربر)
- پیشرفت کار را برای هر کاربر نشان می‌دهد و در پایان یک خلاصه می‌دهد

بسته را در `outputs/bundles/USERNAME/` می‌سازد که این‌ها را دارد:

- فایل‌های کانفیگ همهٔ پروتکل‌ها
- کدهای QR برای وارد کردن در گوشی
- فایل README.html همراه با راهنما

#### `moav user revoke` { #moav-user-revoke }
دسترسی یک کاربر، چند کاربر یا همهٔ کاربران را از همهٔ سرویس‌ها لغو می‌کند.

```bash
moav user revoke john              # لغو دسترسی کاربر 'john'
moav user revoke john jane bob     # لغو دسترسی چند کاربر یک‌جا
moav user revoke --all             # لغو دسترسی همهٔ کاربران (تأیید می‌خواهد)
moav user revoke --all --yes       # لغو دسترسی همهٔ کاربران، بدون پرسش
```

هر کاربر را از این‌ها حذف می‌کند:

- کانفیگ sing-box (Reality، Trojan، Hysteria2، CDN)
- کانفیگ WireGuard
- اطلاعات ورود TrustTunnel
- بستهٔ کاربر را هم پاک می‌کند

وقتی دسترسی بیش از یک کاربر را لغو می‌کنید (یا `--all` می‌دهید)، سرویس‌های پروکسی
به‌جای هر کاربر یک بار، فقط **یک بار در پایان** ریست می‌شوند؛ پس لغو گروهی سریع است و
تونل‌های زنده را بارها قطع نمی‌کند. گزینهٔ `--all` کاربران را از روی
`outputs/bundles/` پیدا می‌کند و اگر `--yes` نداده باشید تأیید می‌خواهد.

لغو دسترسی برگشت‌ناپذیر است: کاربر لغوشده را باید دوباره با `moav user add`
اضافه کنید و بستهٔ تازه‌ای به او بدهید.

#### `moav user package` { #moav-user-package }
برای کاربری که از قبل وجود دارد فایل zip قابل‌توزیع می‌سازد.

```bash
moav user package john        # فایل outputs/bundles/john.zip را می‌سازد
```

#### اشتراک V2Ray (در همهٔ بسته‌ها) { #v2ray-subscription-in-every-bundle }
هر بستهٔ کاربر یک **اشتراک V2Ray (subscription)** استاندارد با کدگذاری base64 دارد: هم در فایل
`outputs/bundles/<user>/subscription.txt` و هم به شکل بلوکی که با یک کلیک کپی می‌شود، در
بالای `README.html` بسته. کافی است یک بار آن را در
[MahsaNG](https://github.com/GFW-knocker/MahsaNG)، v2rayNG، Hiddify، Streisand
یا هر اپ V2Ray دیگری بچسبانید تا همهٔ پروتکل‌های پروکسی یک‌جا وارد شوند: Reality، CDN، XHTTP،
Trojan، Shadowsocks-2022 و Hysteria2 (با URI‌های استاندارد `vless://`/`trojan://`/`ss://`/
`hysteria2://`، روی IPv4 و IPv6).

پروتکل‌های WireGuard/AmneziaWG/TrustTunnel/DNS-tunnel/GooseRelay/Telegram عمداً
در آن نیستند (از راه اشتراک قابل وارد کردن نیستند؛ تونل‌های DNS و GooseRelay در تب‌های
مخصوص خودشان در اپ تنظیم می‌شوند). راهنمای کامل: [docs/mahsanet.md](mahsanet.md).

#### `moav user gooserelay` { #moav-user-gooserelay }
راهنمای راه‌اندازی GooseRelay را برای یک کاربر چاپ می‌کند (از بسته‌اش استخراج می‌شود).

```bash
moav user gooserelay john     # چاپ tunnel_key و راهنمای راه‌اندازی Apps Script
```

پروتکل GooseRelay به‌طور پیش‌فرض خاموش است و باید خودتان فعالش کنید (`ENABLE_GOOSERELAY=true` در `.env`). وقتی فعال باشد،
بستهٔ هر کاربر فایل `gooserelay-instructions.txt` را دارد که `tunnel_key` مشترک
و راهنمای قدم‌به‌قدم استقرار forwarder روی Google Apps Script در آن آمده است. برای جزئیات کامل
[docs/protocols.md → GooseRelay](protocols.md#gooserelay) را ببینید.

---

### تست و کلاینت { #testing-client }

#### `moav test` { #moav-test }
اتصال یک کاربر را روی همهٔ پروتکل‌ها تست می‌کند.

```bash
moav test john                # تست همهٔ پروتکل‌ها
moav test john --json         # خروجی نتایج در قالب JSON
moav test john -v             # خروجی مفصل برای دیباگ
moav test john --verbose      # همان دستور بالا
```

**گزینه‌ها:**

- `--json`: نتایج را در قالب JSON می‌دهد
- `-v`، `--verbose`: خروجی مفصل دیباگ را نشان می‌دهد

پروتکل‌هایی که تست می‌شوند: Reality، Trojan، Hysteria2، TrustTunnel، WireGuard، dnstt، Slipstream، MasterDNS

**نمونهٔ خروجی:**
```
═══════════════════════════════════════════════════════════════
  MoaV Connection Test Results
═══════════════════════════════════════════════════════════════

  Config: /bundles/john
  Time:   Wed Jan 28 10:30:00 UTC 2026

───────────────────────────────────────────────────────────────
  ✓ reality      Connected via VLESS/Reality
  ✓ trojan       Connected via Trojan
  ✓ hysteria2    Connected via Hysteria2
  ✓ wireguard    Config valid, endpoint reachable
  ○ dnstt        No dnstt config found in bundle
  ○ slipstream   No slipstream config found in bundle
  ○ masterdns    No masterdns config found in bundle

═══════════════════════════════════════════════════════════════
```

#### `moav client` { #moav-client }
دستورهای حالت کلاینت.

```bash
moav client                   # نمایش راهنمای کلاینت
moav client build             # ساخت ایمیج Docker کلاینت
moav client test john         # همان 'moav test john'
moav client connect john      # اتصال به‌عنوان کاربر (یک پروکسی در اختیارتان می‌گذارد)
```

#### `moav client connect` { #moav-client-connect }
از طریق سرور MoaV خودتان وصل می‌شود و یک پروکسی محلی در اختیارتان می‌گذارد.

```bash
moav client connect john                    # تشخیص خودکار بهترین پروتکل
moav client connect john --protocol reality # استفاده از یک پروتکل مشخص
moav client connect john -p hysteria2       # شکل کوتاه
```

**گزینه‌ها:**

- `--protocol`، `-p`: پروتکل را مشخص می‌کند (پیش‌فرض: auto)

**پروتکل‌ها:** `auto`، `reality`، `trojan`، `hysteria2`، `wireguard`، `tor`، `dnstt`، `slipstream`، `masterdns`

**نشانی‌های پروکسی (قابل تنظیم در `.env`):**

- SOCKS5: `localhost:10800` (CLIENT_SOCKS_PORT)
- HTTP: `localhost:18080` (CLIENT_HTTP_PORT)

#### `moav client build` { #moav-client-build }
ایمیج Docker کلاینت را می‌سازد.

```bash
moav client build
```

---

### پنل مدیریت { #admin }

#### `moav admin password` { #moav-admin-password }
رمز عبور پنل مدیریت را بازنشانی می‌کند.

```bash
moav admin password          # رمز جدید را می‌پرسد (یا یک رمز تصادفی می‌سازد)
```

---

### اهدای کانفیگ { #config-donation }

#### `moav donate` { #moav-donate }
کانفیگ VPN و پهنای باند اهدا می‌کند تا دیگران بتوانند از سانسور عبور کنند. از سه سرویس اهدا پشتیبانی می‌کند:

- **MahsaNet**: اهدای لینک کانفیگ VPN به Mahsa VPN (بیش از ۱۲ میلیون کاربر در ایران)
- **Psiphon Conduit**: اهدای پهنای باند به شبکهٔ رلهٔ Psiphon (میلیون‌ها کاربر در سراسر جهان)
- **Tor Snowflake**: اهدای پهنای باند در نقش پروکسی Snowflake برای Tor

```bash
# راهنمای تعاملی اهدا (همهٔ سرویس‌ها را نشان می‌دهد و کانفیگ‌ها را به MahsaNet اهدا می‌کند)
moav donate

# پیکربندی سرویس‌های اهدا (کلید API برای MahsaNet، پهنای باند Conduit/Snowflake)
moav donate setup

# نمایش وضعیت همهٔ سرویس‌های اهدا با آمار زنده
moav donate status

# فهرست کانفیگ‌های اهداشده به MahsaNet
moav donate list

# انتخاب و حذف کانفیگ‌های مشخصی از MahsaNet
moav donate delete

# حذف همهٔ کانفیگ‌های اهداشده به MahsaNet
moav donate remove

# نمایش deep link و کد QR مربوط به Conduit در Ryve
moav donate info
```

**زیردستورها:**

- `setup`: هر کدام از سرویس‌های اهدا را پیکربندی می‌کند (منو: MahsaNet / Conduit / Snowflake)
- `status`: هر سه سرویس را نشان می‌دهد: آمار کانفیگ‌های MahsaNet، کلاینت‌های متصل و پهنای باند Conduit، و تعداد افرادی که Snowflake به آن‌ها سرویس داده به‌همراه پهنای باندش
- `list`: همهٔ کانفیگ‌های اهداشده به MahsaNet را با وضعیت و سلامتشان فهرست می‌کند
- `delete`: کانفیگ‌های مشخصی از MahsaNet را به‌صورت تعاملی انتخاب و حذف می‌کند
- `remove`: همهٔ کانفیگ‌های اهداشده به MahsaNet را حذف می‌کند (با تأیید)
- `info`: deep link و کد QR مربوط به Psiphon Conduit را نشان می‌دهد تا در اپ Ryve آن را claim کنید

**پیکربندی در `.env`:**
```bash
# MahsaNet
MAHSANET_API_KEY=                    # کلید API از mahsaserver.com/user/api
MAHSANET_PROTOCOLS="reality hysteria2"  # پروتکل‌هایی که اهدا می‌شوند
MAHSANET_POOL=mahsa                  # استخر (pool): mahsa, warp, popup, telegram

# Psiphon Conduit
CONDUIT_BANDWIDTH=100                # سقف پهنای باند بر حسب Mbps
CONDUIT_MAX_COMMON_CLIENTS=200       # حداکثر کلاینت هم‌زمان

# Tor Snowflake
SNOWFLAKE_BANDWIDTH=5                # سقف پهنای باند بر حسب Mbps
SNOWFLAKE_CAPACITY=50                # حداکثر کلاینت هم‌زمان
```

#### `moav conduit` { #moav-conduit }
لینک claim، کد QR و راهنمای اشتراک‌گذاری Psiphon Conduit را نشان می‌دهد.

```bash
moav conduit              # همان 'moav conduit link'
moav conduit link         # لینک claim برای Ryve + کد QR + راهنمای اشتراک‌گذاری
moav conduit status       # وضعیت اجرا + کلاینت‌های متصل / پهنای باند
moav conduit help         # راهنمای استفاده
```

همین که Conduit در حال اجرا باشد، به کاربران Psiphon (از جمله در ایران) از طریق
**استخر عمومی (public pool)** سرویس می‌دهد؛ برای این کار لازم نیست چیزی را به اشتراک بگذارید. برای اینکه به افراد
مشخصی یک مسیر خصوصی بدهید، از **Personal Pairing** استفاده کنید: ایستگاه (station) را با لینک claim که
این دستور چاپ می‌کند وارد اپ Ryve کنید و بعد داخل Ryve یک لینک pairing
بسازید.

> **⚠ امنیت:** لینک و کد QR مربوط به claim، **کلید خصوصی** همین Conduit را در خود دارد (برای
> اپ Ryve روی گوشی خودتان). با آن مثل رمز عبور رفتار کنید و در جای عمومی منتشرش **نکنید**.
> لینکی که به کاربران می‌دهید لینک Personal Pairing است که
> داخل Ryve ساخته می‌شود، نه لینک claim. دستور `moav donate info` نام دیگر همین دستور است.

#### `moav conduit-offsets` { #moav-conduit-offsets }
ناظری (watcher) را مدیریت می‌کند که پنل‌های **پهنای باند کل (lifetime)** مربوط به Conduit در Grafana را با وجود ری‌استارت کانتینرها دقیق نگه می‌دارد.

```bash
moav conduit-offsets install    # نصب watcher روی systemd
moav conduit-offsets status     # نمایش وضعیت watcher (فعال/غیرفعال، آخرین اجرا)
moav conduit-offsets uninstall  # حذف watcher
```

اولین باری که Conduit و مانیتورینگ با هم اجرا شوند، watcher خودش نصب می‌شود؛ معمولاً لازم نیست به آن دست بزنید. اگر نمی‌خواهید، در `.env` مقدار `CONDUIT_OFFSETS_AUTOUPDATE=false` را بگذارید. روی میزبان‌های بدون systemd، watcher نصب نمی‌شود؛ به‌جایش `scripts/update-conduit-offsets.sh` را با cron اجرا کنید. [مانیتورینگ ← پهنای باند کل Conduit](MONITORING.md#conduit-lifetime-bandwidth) را ببینید.

---

### انتقال { #migration }

#### `moav export` { #moav-export }
از کل پیکربندی نسخهٔ پشتیبان می‌گیرد.

```bash
moav export                   # فایل moav-backup-TIMESTAMP.tar.gz را می‌سازد
moav export mybackup.tar.gz   # نام فایل دلخواه
```

**نسخهٔ پشتیبان این‌ها را دارد:**

- پیکربندی `.env`
- همهٔ کلیدهای رمزنگاری (Reality، WireGuard، dnstt)
- اطلاعات ورود کاربران
- بسته‌های ساخته‌شدهٔ کاربران
- گواهی‌های TLS

**امنیت:** نسخهٔ پشتیبان کلیدهای خصوصی را در خود دارد. آن را از راهی امن منتقل کنید و بعد از import پاکش کنید.

#### `moav import` { #moav-import }
پیکربندی را از نسخهٔ پشتیبان بازیابی می‌کند.

```bash
moav import moav-backup-20240128.tar.gz
moav import /path/to/backup.tar.gz
```

این‌ها را برمی‌گرداند:

- فایل `.env`
- کلیدها و گواهی‌ها
- اطلاعات ورود کاربران
- بسته‌های کاربران

#### `moav migrate-ip` { #moav-migrate-ip }
مقدار SERVER_IP را به‌روز می‌کند و کانفیگ همهٔ کاربران را از نو می‌سازد.

```bash
moav migrate-ip 203.0.113.50              # تنظیم IP جدید
moav migrate-ip $(curl -s api.ipify.org)  # تشخیص خودکار IP فعلی
```

این دستور:

1. مقدار `SERVER_IP` را در `.env` به‌روز می‌کند
2. کانفیگ‌های بستهٔ همهٔ کاربران را از نو می‌سازد
3. کدهای QR را به‌روز می‌کند (اگر qrencode نصب باشد)

#### `moav regenerate-users` { #moav-regenerate-users }
بستهٔ همهٔ کاربران را با تنظیمات فعلی فایل `.env` از نو می‌سازد.

```bash
moav regenerate-users
```

بعد از این کارها اجرایش کنید:

- تغییر دامنه
- فعال یا غیرفعال کردن پروتکل‌ها
- اضافه کردن CDN_DOMAIN
- تغییر هر تنظیمی که روی کانفیگ کلاینت‌ها اثر دارد

دستور [`moav apply`](#moav-apply) (از 2.5.1) در apply کامل خودش این کار را انجام می‌دهد؛ پس بعد از به‌روزرسانی فقط وقتی لازم است این دستور را جداگانه اجرا کنید که به‌روزرسانی را با مراحل دستی قدیمی اعمال کرده باشید.

---

## نام‌های مستعار دستورها { #command-aliases }

برای هر دستور چند شکل نوشتاری پذیرفته می‌شود. هر کدام را که یادتان مانده
استفاده کنید؛ هیچ فرقی با هم ندارند.

| نام اصلی | شکل‌های دیگر |
|---|---|
| `cert` | `certificate`، `certs` |
| `switch-dns` | `dns-switch`، `dnsswitch`، `switch_dns` |
| `setup-dns` | `dns-setup`، `setup_dns` |
| `migrate-ip` | `migrateip`، `migrate_ip` |
| `regenerate-users` | `regen-users`، `regenerate_users` |
| `domainless` | `domain-less`، `no-domain` |
| `uninstall` | `remove` |
| `net` | `net-tuning` |
| `conduit-offsets` | `conduit_offsets`، `conduit-lifetime` |
| `users` | `user list` |
| `help` | `-h`، `--help` |
| `version` | `-v`، `--version` |

نام سرویس‌ها هم شکل کوتاه خودشان را دارند: `wg` → wireguard، `awg` → amneziawg،
`tg` → telegram.

## پروفایل‌ها { #profiles }

پروفایل‌ها سرویس‌های مرتبط را کنار هم می‌گذارند. هر پروفایل به یک یا چند فلگ `ENABLE_*` در `.env` وصل است و `moav start` پروفایل‌های غیرفعال را خودکار کنار می‌گذارد ([فیلتر پروفایل‌ها](#moav-start) را ببینید).

| پروفایل | سرویس‌ها | کنترل با |
|---------|----------|---------------|
| `proxy` | sing-box, decoy, certbot | `ENABLE_REALITY` / `ENABLE_TROJAN` / `ENABLE_HYSTERIA2` / `ENABLE_SS` (هر کدام) |
| `xhttp` | xray | `ENABLE_XHTTP` |
| `wireguard` | wireguard, wstunnel, decoy, certbot | `ENABLE_WIREGUARD` |
| `amneziawg` | amneziawg | `ENABLE_AMNEZIAWG` |
| `dnstunnel` | dns-router, dnstt, masterdns, xray (XDNS). سرویس slipstream از 2.5.0 منسوخ شده و فقط با `ENABLE_SLIPSTREAM=true` اجرا می‌شود | `ENABLE_DNSTT` / `ENABLE_MASTERDNS` / `ENABLE_XDNS` (هر کدام) |
| `trusttunnel` | trusttunnel | `ENABLE_TRUSTTUNNEL` |
| `telegram` | telemt | `ENABLE_TELEMT` |
| `admin` | admin, docker-proxy | `ENABLE_ADMIN_UI` |
| `conduit` | psiphon-conduit | `ENABLE_CONDUIT` |
| `snowflake` | snowflake, snowflake-exporter | `ENABLE_SNOWFLAKE` |
| `gooserelay` | gooserelay | `ENABLE_GOOSERELAY` (پیش‌فرض خاموش) |
| `monitoring` | prometheus, grafana, grafana-proxy, node-exporter, cadvisor + exporter‌های هر پروتکل | `ENABLE_MONITORING` (پیش‌فرض خاموش) |
| `setup` | bootstrap, geoip-updater | (بخشی از چرخهٔ راه‌اندازی؛ کاربر روشن و خاموشش نمی‌کند) |
| `client` | client | (برای تست محلی) |
| `all` | همهٔ سرویس‌های بالا | (در `moav start all`، `moav build`، `moav logs` و مانند این‌ها به کار می‌رود) |

**نحوهٔ استفاده:**
```bash
moav start proxy admin        # اجرای پروفایل‌های proxy و admin
moav start all                # یعنی همهٔ پروفایل‌هایی که ENABLE_* آن‌ها true است
```

---

## نام سرویس‌ها و نام‌های مستعار { #service-names-aliases }

| سرویس | نام‌های مستعار |
|---------|---------|
| sing-box | `proxy`، `singbox`، `reality` |
| wireguard | `wg` |
| dnstt | `dns` |
| slipstream | `slip` |
| masterdns | `mdns` |
| psiphon-conduit | `conduit` |

**نحوهٔ استفاده:**
```bash
moav logs singbox             # همان 'moav logs sing-box'
moav restart wg               # همان 'moav restart wireguard'
moav stop conduit             # همان 'moav stop psiphon-conduit'
```

---

## متغیرهای محیطی { #environment-variables }

متغیرهای مهم `.env` که روی رفتار CLI اثر دارند:

| متغیر | توضیح | پیش‌فرض |
|----------|-------------|---------|
| `DEFAULT_PROFILES` | پروفایل‌هایی که `moav start` اجرا می‌کند | خالی؛ `moav start` می‌پرسد و `moav profiles` انتخابتان را اینجا ذخیره می‌کند |
| `CLIENT_SOCKS_PORT` | پورت SOCKS5 در حالت کلاینت | `10800` |
| `CLIENT_HTTP_PORT` | پورت HTTP در حالت کلاینت | `18080` |
| `INITIAL_USERS` | تعداد کاربرانی که هنگام bootstrap ساخته می‌شوند | `1` |
| `MAHSANET_API_KEY` | کلید API سرویس MahsaNet برای اهدای کانفیگ | (خالی) |
| `MAHSANET_PROTOCOLS` | پروتکل‌هایی که به MahsaNet اهدا می‌شوند | `reality hysteria2` |
| `MAHSANET_POOL` | استخر (pool) MahsaNet برای کانفیگ‌های اهدایی | `mahsa` |

---

## مثال‌ها { #examples }

### مراحل کامل راه‌اندازی { #complete-setup-flow }

```bash
# ۱. نصب MoaV
curl -fsSL moav.sh/install.sh | bash

# ۲. پیکربندی محیط
cd /opt/moav
cp .env.example .env
nano .env    # مقدارهای DOMAIN، ACME_EMAIL و ADMIN_PASSWORD را تنظیم کنید

# ۳. اجرای bootstrap
moav bootstrap

# ۴. اجرای سرویس‌ها
moav start

# ۵. افزودن یک کاربر
moav user add john --package

# ۶. دانلود بسته
# نشانی https://your-server:9443 را باز کنید یا از SCP استفاده کنید
```

### کارهای روزمره { #daily-operations }

```bash
# بررسی وضعیت
moav status

# دیدن لاگ‌ها
moav logs sing-box

# افزودن کاربر جدید
moav user add alice

# افزودن چند کاربر یک‌جا
moav user add alice bob charlie

# ساخت دسته‌ای کاربران (شماره‌گذاری خودکار)
moav user add --batch 10 --prefix team --package

# تست اتصال کاربر
moav test alice

# به‌روزرسانی MoaV (از 2.5.1؛ یا هر دو با یک دستور: moav update --apply)
moav update
moav apply
```

### انتقال به سرور جدید { #server-migration }

```bash
# روی سرور قدیمی
moav export

# کپی نسخهٔ پشتیبان به سرور جدید
scp moav-backup-*.tar.gz root@new-server:/opt/moav/

# روی سرور جدید
cd /opt/moav
moav import moav-backup-*.tar.gz
moav migrate-ip $(curl -s api.ipify.org)
moav start
```

### تست شاخهٔ توسعه { #testing-development-branch }

```bash
# رفتن به شاخهٔ dev
moav update -b dev

# اعمال: ساخت ایمیج‌ها، تازه‌کردن بسته‌ها، ساخت دوبارهٔ کانتینرها
moav apply

# برگشتن به نسخهٔ پایدار
moav update -b main
moav apply
```

!!! warning "قدیمی (پیش از 2.5.1): در یکی از نسخه‌های آینده حذف می‌شود"
    روی سروری که کدش (checkout) روی 2.5.0 یا قدیمی‌تر می‌ماند `moav apply` وجود ندارد. به‌جای آن `moav build` و بعد `moav start` را اجرا کنید. ترتیب کامل مراحل دستی زیر [`moav update`](#moav-update) آمده است.

<!-- LEGACY-PRE-2.5.1: remove together with the other legacy update guidance (MoaV CHANGELOG 2.5.1, Deprecated) -->

### اهدای پهنای باند و کانفیگ { #bandwidth-config-donation }

```bash
# راه‌اندازی سرویس‌های اهدا (کلید API برای MahsaNet، پهنای باند Conduit/Snowflake)
moav donate setup

# اهدای ۵ کانفیگ VPN به MahsaNet
moav donate
# وارد کنید: 5 برای تعداد و "mahsa" برای پیشوند

# دیدن همهٔ آمار اهدا (کانفیگ‌های MahsaNet + کلاینت‌های Conduit + افرادی که Snowflake به آن‌ها سرویس داده)
moav donate status

# تنظیم سقف پهنای باند Conduit
moav donate setup  # گزینهٔ 2 را انتخاب کنید

# گرفتن deep link مربوط به Conduit در Ryve (برای claim در اپ Ryve)
moav donate info

# فهرست/حذف کانفیگ‌های MahsaNet
moav donate list
moav donate delete
```

### راه‌اندازی سریع بدون دامنه { #domain-less-quick-setup }

```bash
# برای سرورهای بدون دامنه
moav domainless
moav start wireguard admin conduit
moav user add john
```
