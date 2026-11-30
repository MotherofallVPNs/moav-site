# حمایت از MoaV

MoaV نرم‌افزاری آزاد است برای کسانی که نمی‌توانند روی باز بودن اینترنت حساب کنند. چهار راه برای کمک هست و اولی از بقیه بیشتر می‌ارزد.

## یک سرور راه بیندازید { #run-a-server }

**هیچ کاری به اندازهٔ این اثر ندارد.** هر سرور MoaV ظرفیتی است که قبلاً وجود نداشت: برای خانواده‌تان، همکارانتان یا کسانی که هیچ‌وقت نخواهید دید. پروژه به نیابت از کسی زیرساخت اداره نمی‌کند؛ شبکه *همان* کسانی‌اند که سرور می‌گردانند.

یک VPS با ماهی ۵ دلار یا یک Raspberry Pi در گوشهٔ خانه کافی است. [شروع سریع](quick-start.md) حدود ده دقیقه وقت می‌گیرد.

اگر از قبل سرور دارید، مفیدترین قدم بعدی **رساندن بسته به کسانی است که لازمش دارند**. قبلش [اشتراک‌گذاری امن](OPSEC.md#sharing-bundles-safely) را بخوانید؛ اینکه بسته‌ها را چطور پخش می‌کنید به اندازهٔ خود پخش کردنشان مهم است.

### به‌جای کاربر، پهنای باند اهدا کنید { #donate-bandwidth-instead-of-users }

حتی اگر خودتان کاربری ندارید می‌توانید کمک کنید: ترافیک شبکه‌های موجودِ عبور از فیلترینگ را رله کنید. هر دو گزینه اختیاری‌اند، سقف مصرف دارند و کنار بقیهٔ سرویس‌ها اجرا می‌شوند:

```bash
moav start conduit      # رله برای کاربران Psiphon در سراسر جهان
moav start snowflake    # رله برای کاربران Tor
```

- **[Psiphon Conduit](protocols.md#psiphon-conduit)**: پهنای باند اضافه‌تان ترافیک Psiphon را برای مردم مناطق سانسورشده جابه‌جا می‌کند.
- **[Tor Snowflake](protocols.md#tor-snowflake)**: سرورتان یک پروکسی Snowflake می‌شود و به مردم کمک می‌کند به Tor برسند.

می‌توانید **کانفیگ هم به [MahsaNet](mahsanet.md) اهدا کنید**. این شبکه کانفیگ‌ها را به کاربرانی در ایران می‌رساند که خودشان سرور ندارند. به این ترتیب ظرفیت خالی سرورتان به دسترسی برای کسی تبدیل می‌شود که نمی‌تواند خودش سرور راه بیندازد.

## کد بنویسید { #contribute-code }

رفع باگ، پروتکل، مستندات، بسته‌بندی؛ هر کدام به کار می‌آید. صفحهٔ [توسعه و تست](development.md) توضیح می‌دهد چطور از روی سورس اجرا کنید، CI و تست‌های سرتاسری چطور کار می‌کنند و تنها قاعده‌ای که به پروژه شکل می‌دهد چیست: **هر باگی که رفع می‌شود، در همان PR یک تست رگرسیون هم می‌گیرد**.

**گزارش باگ هم مشارکت است.** تهیهٔ یک گزارش تکرارپذیر با خروجی `moav doctor` اغلب از خود اصلاح بیشتر کار می‌برد. همین گزارش است که «برای من خراب است» را به چیزی تبدیل می‌کند که برای همه درست می‌ماند.

> هیچ‌وقت بسته، محتوای `.env` یا لینک اتصال را در issue نگذارید؛ این‌ها کلیدهای فعال دارند.

## ترجمه کنید { #translate }

مستنداتی که فقط به انگلیسی باشد، درست برای همان کسانی که MoaV به خاطرشان ساخته شده مانعی واقعی است. یک راهنمای راه‌اندازی به فارسی از یک پروتکل تازه بیشتر می‌ارزد.

**باارزش‌ترین هدف، راهنمای داخل بستهٔ کاربر است**: قالب `README.html` که همراه هر بسته می‌آید. این تنها سندی است که آدم وقتی می‌خواهد وصل شود می‌خواند؛ اغلب روی گوشی و اغلب با عجله. این راهنما همین حالا به انگلیسی و فارسی عرضه می‌شود و هر زبان تازه‌ای که به آن اضافه شود به کسانی می‌رسد که هیچ‌وقت گذرشان به این سایت نمی‌افتد.

بعد از آن، به ترتیب:

- **قالب راهنمای بسته** (`scripts/lib/bundle-readme.sh` / قالب آن در مخزن MoaV)
- **فایل‌های README پروژه**: [MoaV](https://github.com/MotherofallVPNs/MoaV) و [moav-client](https://github.com/MotherofallVPNs/moav-client). در مخزن MoaV فایل `README-fa.md` از قبل هست و می‌شود از آن الگو گرفت.
- **صفحه‌هایی از مستندات که زیر فشار خوانده می‌شوند**: [شروع سریع](quick-start.md)، [راهنمای راه‌اندازی](SETUP.md)، [تنظیمات DNS](DNS.md)، [اپلیکیشن‌های کاربر](CLIENTS.md)، [عیب‌یابی](TROUBLESHOOTING.md) و [OPSEC](OPSEC.md)

مستندات تخصصی توسعه‌دهندگان می‌تواند انگلیسی بماند.

**ترجمهٔ ناقص هم پذیرفته می‌شود**؛ ترجمهٔ شروع سریع به‌تنهایی مفید است. فقط دو خواسته داریم:

- **فقط ترجمه‌ای که یک انسان بازبینی کرده باشد.** یک دستورالعمل DNS یا OPSEC که ماشین ترجمه کرده و اشتباه ظریفی دارد، از نسخهٔ انگلیسیِ درست بدتر است. پیش‌نویس‌های بازبینی‌نشده با برچسب پیش‌نویس مشخص می‌شوند.
- **مرجع اصلی همان نسخهٔ انگلیسی می‌ماند** تا هر وقت چیزی عوض شد، بشود صفحهٔ ترجمه‌شده را با آن تطبیق داد.

!!! abstract "زیرساخت ترجمه آماده است؛ از اینجا شروع کنید"
    صفحهٔ **[ترجمهٔ مستندات](TRANSLATING.md)** راهنمای کامل کار است: کدام صفحه را بردارید، فایل کجا می‌رود، چه چیزهایی نباید ترجمه شود و چطور پیش از باز کردن pull request کارتان را پیش‌نمایش کنید.

    فارسی و روسی همین حالا باز است. یک صفحهٔ انگلیسی را در `docs/fa/` یا `docs/ru/` کپی کنید، ترجمه‌اش کنید و یک PR باز کنید. صفحه‌های ترجمه‌نشده خودکار به انگلیسی نمایش داده می‌شوند؛ پس **یک صفحه به‌تنهایی یک مشارکت کامل است.** برای زبان دیگر یک issue باز کنید تا اضافه‌اش کنیم.

## کمک مالی کنید { #donate-money }

کمک‌ها صرف زیرساختی می‌شود که پروژه واقعاً لازم دارد: سرورهای تست برای تست‌های سرتاسری، دامنه‌ها و ظرفیت بیلد. حقوقی از آن پرداخت نمی‌شود.

<!-- FUNDING:START -->
!!! tip "Cards, PayPal, recurring"

    | Platform | Link |
    |---|---|
    | **GitHub Sponsors** | [github.com/sponsors/shayanb](https://github.com/sponsors/shayanb) |
    | **Buy Me a Coffee** | [buymeacoffee.com/pangana](https://buymeacoffee.com/pangana) |

!!! abstract "Crypto — click an address to copy it"

    **Bitcoin (BTC)**

    ```text
    bc1p6rpwzkgrlvpkre0n94fqayafpw47kl2j5lmvhvl0rfrtzm94wvvsmd3w5s
    ```

    **Ethereum (ETH)** — works on **all EVM chains** at this same address: Ethereum mainnet and every L2 (Arbitrum, Optimism, Base, Polygon, Gnosis, zkSync, and so on), plus **any ERC-20 token** such as USDC, USDT or DAI.

    ```text
    0xB4D06BDb0C2f1D81E0b0b805Ed813F4ffe960aE2
    ```

    **Monero (XMR)**

    ```text
    8BmduJgZLok9xiaX8FboSWBBbzYAugqLxUts7eZNsF2x9QDhk3Ua7iwQufBBNB8VFzcMEMAE1Uo6PjQvAYNYHmXsBRbqQqG
    ```

    **Zcash (ZEC)**

    ```text
    u1pclheucppc87qlffh9m8wjfw87w2nka40w9nxjuqnyppj0kx9xp7z9rg6wx556662y5f8dtfyeynmm2lnz5aqvaqzmnpajlq0mnmkntdqzqqegk8lwv09cnudf3ttzm3878p3030j3lwupj257rmmv9p3ea32hgwsuf3jdh8ycv7q587
    ```

    **Lightning**

    ```text
    lno1zrxq8pjw7qjlm68mtp7e3yvxee4y5xrgjhhyf2fxhlphpckrvevh50u0q0zdgjjahpdv7tnd9vstumyrw43snsmfmlzv0pgkqrjkgy48tsne6qsr0k64d8rz4k394pmre2rgnmstdxqsfj0w4dsmq2ec73ssek5wzqtqqv7argu9ptk09h9vfvvvham5xnwe306zjw6lptxx0d2yfk5rlvznjwefmsrmmpu8qnkqmghe0v96c8qy3m3nqgm977ay8f5p6k2d2ll2j3knnc8c4s6haufe203jx4ufy8z25tsscqqseg8jzh2qykejnc9sp2v4qm3z2q
    ```

    **Lightning Address**

    ```text
    shayan@bitrefill.me
    ```

    **Tron** — accepts TRX and **TRC-20 tokens** (USDT, USDC). Tron has its own address format, so this one is not interchangeable with the EVM address above.

    ```text
    TBSCbnTZCELrMnioobZMkah5r9qS6B1tC6
    ```
<!-- FUNDING:END -->

!!! warning "نشانی را بررسی کنید"
    نشانی‌ها طولانی‌اند و جعلشان آسان است. آن‌ها را از همین صفحه یا از مخزن و روی HTTPS بردارید و بعد از چسباندن، چند نویسهٔ اول و آخر را مقایسه کنید. **ما هیچ‌وقت در پیام خصوصی برایتان نشانی نمی‌فرستیم.**

    نشانی‌های بالا هنگام بیلد از فایل [`.github/FUNDING.yml`](https://github.com/MotherofallVPNs/MoaV/blob/main/.github/FUNDING.yml) در مخزن MoaV ساخته می‌شوند که تنها مرجع معتبر است. پس آنچه اینجا می‌بینید همان است که در آن فایل آمده و نمی‌تواند با مخزن فرق داشته باشد.

---

## فقط می‌خواهید از آن استفاده کنید؟ { #just-here-to-use-it }

اشکالی ندارد؛ اصلاً هدف همین است. اگر می‌خواهید بدون اجرای چیزی کمک کنید، مفیدترین کارها این‌هاست: به کسی که لازمش دارد خبر بدهید، هر خرابی را گزارش کنید و بسته‌ها را در کانال‌های عمومی نگذارید؛ آنجا جمع‌آوری و مسدود می‌شوند.
