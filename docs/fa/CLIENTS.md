# راهنمای راه‌اندازی کلاینت

این راهنما توضیح می‌دهد چطور از دستگاه‌های مختلف به MoaV وصل شوید.

هر چیزی که در ادامه می‌آید داخل بسته‌ای است که برایتان فرستاده‌اند. معمولاً باز کردن **`README.html`** کافی است: چیزی را خودکار تشخیص نمی‌دهد و فرضی هم دربارهٔ دستگاهتان نمی‌کند؛ پلتفرم‌ها را یکی‌یکی، به انگلیسی و فارسی، قدم‌به‌قدم توضیح می‌دهد:

<video class="moav-demo" controls preload="none" poster="https://moav.sh/demos/user-bundles.jpg">
  <source src="https://moav.sh/demos/user-bundles.webm" type="video/webm">
  <a href="https://moav.sh/demos/user-bundles.webm">تماشای ویدیوی مرور یک بستهٔ کاربر</a>
</video>
<span class="moav-demo-caption">داخل یک بسته: راهنمای اتصال، کانفیگ هر پروتکل و کدهای QR، در ۱۴ ثانیه (۹۴۸ کیلوبایت).</span>

## مرور سریع { #quick-reference }
### پروتکل‌ها و پورت‌ها { #protocol-support-by-port }

| پروتکل | پورت | توضیح |
|----------|------|-------------|
| [Reality (VLESS)](https://github.com/XTLS/REALITY) | 443/tcp | استتار در قالب TLS؛ با روش‌های رایج به‌سختی شناسایی می‌شود |
| [Trojan](https://trojan-gfw.github.io/trojan/) | 8443/tcp | شبیه HTTPS؛ امتحانش را در عمل پس داده است |
| [AnyTLS](https://github.com/anytls/anytls-go) | 8445/tcp | در برابر شناسایی TLS-in-TLS از روی اثر انگشت مقاوم است؛ در برابر همان روش‌های فیلترینگی که هدف گرفته خیلی خوب پنهان می‌ماند |
| [Shadowsocks-2022](https://github.com/shadowsocks/shadowsocks-org/blob/main/docs/doc/sip022.md) | 8388/tcp+udp | مقاوم در برابر کاوش فعال (AEAD-2022)؛ همان پروتکلی که Outline VPN استفاده می‌کند |
| [Snell](https://manual.nssurge.com/others/snell.html) | 8389/tcp | پروکسی سبک TCP با مبهم‌سازی HTTP. کلاینت Snell **v5** لازم دارد (Surge 5 به بالا، Stash، نسخه‌های جدید Mihomo/Clash.Meta) |
| [Hysteria2](https://v2.hysteria.network/) | 443/udp | مبتنی بر QUIC؛ در شبکه‌هایی که افت بسته دارند سریع است |
| CDN (VLESS+WS) | 443 از طریق Cloudflare | برای وقتی که IP سرور مسدود شده است |
| [TrustTunnel](https://trusttunnel.org/) | 4443/tcp+udp | روی HTTP/2 و QUIC؛ شبیه HTTPS است |
| [WireGuard](https://www.wireguard.com/) (مستقیم) | 51820/udp | حالت VPN کامل، راه‌اندازی ساده |
| [AmneziaWG](https://github.com/amnezia-vpn/amneziawg-linux-kernel-module) | 51821/udp | نسخهٔ مبهم‌سازی‌شدهٔ WireGuard؛ برای مقاومت در برابر امضاهای رایج DPI طراحی شده است |
| [WireGuard](https://www.wireguard.com/) + [wstunnel](https://github.com/erebe/wstunnel) | 8080/tcp | تونل VPN که داخل WebSocket پیچیده شده |
| [DNS Tunnel (dnstt)](https://www.bamsoftware.com/software/dnstt/) | 53/udp | آخرین راه؛ کند است ولی مسدود کردنش سخت است |
| [Slipstream](https://github.com/Mygod/slipstream-rust) *(منسوخ)* | 53/udp | در MoaV 2.5.0 منسوخ شده: پیش‌فرض خاموش است و دیگر مسیردهی نمی‌شود. از MasterDNS یا dnstt استفاده کنید |
| [Telegram MTProxy](https://github.com/telemt/telemt) | 993/tcp | حالت Fake-TLS V2؛ دسترسی مستقیم به تلگرام |
| [XHTTP (VLESS+XHTTP+Reality)](https://github.com/XTLS/Xray-core) | 2096/tcp | ترنسپورت XHTTP با Reality TLS؛ آزمایشی |
| [Lantern](https://github.com/getlantern/lantern-box) | 8446-8450 | آزمایشی. پنج پروتکل Lantern در یک کانفیگ که خودش بین آن‌ها جابه‌جا می‌شود؛ کلاینت lantern-box لازم دارد (فقط لینوکس و macOS) |
| [Psiphon](https://psiphon.ca/) | متغیر | اپ مستقل؛ از شبکهٔ Psiphon استفاده می‌کند |
| [Tor](https://www.torproject.org/) (Snowflake) | متغیر | از شبکهٔ Tor استفاده می‌کند |

### اپلیکیشن‌های کلاینت { #client-apps }

#### iOS

| اپ | پروتکل‌ها | لینک |
|-----|-----------|------|
| [Shadowrocket](https://apps.apple.com/us/app/shadowrocket/id932747118) | VLESS, VMess, Trojan, Hysteria2, AnyTLS (2.2.65+), WireGuard | [App Store (۲٫۹۹ دلار)](https://apps.apple.com/us/app/shadowrocket/id932747118) |
| [Streisand](https://apps.apple.com/us/app/streisand/id6450534064) | VLESS/Reality, VMess, Trojan, Hysteria2, WireGuard | [App Store (رایگان)](https://apps.apple.com/us/app/streisand/id6450534064) |
| [Hiddify](https://apps.apple.com/us/app/hiddify-proxy-vpn/id6596777532) | VLESS, VMess, Hysteria2, Trojan, AnyTLS, Reality, SSH | [App Store (رایگان)](https://apps.apple.com/us/app/hiddify-proxy-vpn/id6596777532) |
| [V2Box](https://apps.apple.com/ca/app/v2box-v2ray-client/id6446814690) | VLESS, VMess, Trojan, Hysteria2, Reality | [App Store](https://apps.apple.com/ca/app/v2box-v2ray-client/id6446814690) |
| [sing-box](https://apps.apple.com/us/app/sing-box-vt/id6673731168) | VLESS, VMess, Trojan, Hysteria2, AnyTLS, WireGuard | [App Store (رایگان)](https://apps.apple.com/us/app/sing-box-vt/id6673731168) |
| [Loon](https://apps.apple.com/us/app/loon/id1373567447) | VLESS/Reality, Hysteria2, Trojan, WireGuard | [App Store](https://apps.apple.com/us/app/loon/id1373567447) |
| [Pharos Pro](https://apps.apple.com/us/app/pharos-pro/id1456610173) | VLESS, Hysteria2, Trojan, TUIC | [App Store (۲٫۹۹ دلار)](https://apps.apple.com/us/app/pharos-pro/id1456610173) |
| [Onion Browser](https://apps.apple.com/us/app/onion-browser/id519296448) | Tor | [App Store (رایگان)](https://apps.apple.com/us/app/onion-browser/id519296448) |
| [Psiphon](https://apps.apple.com/us/app/psiphon-vpn-freedom-online/id1276263909) | Psiphon | [App Store (رایگان)](https://apps.apple.com/us/app/psiphon-vpn-freedom-online/id1276263909) |
| [WireGuard](https://apps.apple.com/us/app/wireguard/id1441195209) | WireGuard | [App Store (رایگان)](https://apps.apple.com/us/app/wireguard/id1441195209) |
| [AmneziaWG](https://apps.apple.com/app/amneziawg/id6478942365) | AmneziaWG | [App Store (رایگان)](https://apps.apple.com/app/amneziawg/id6478942365) |
| [TrustTunnel](https://apps.apple.com/app/trusttunnel/id6478890498) | TrustTunnel | [App Store (رایگان)](https://apps.apple.com/app/trusttunnel/id6478890498) |

#### Android

| اپ | پروتکل‌ها | لینک |
|-----|-----------|------|
| [v2rayNG](https://github.com/2dust/v2rayNG) | VLESS, VMess, Trojan, Shadowsocks | [GitHub](https://github.com/2dust/v2rayNG/releases) |
| [Hiddify](https://hiddify.com/) | VLESS, VMess, Hysteria2, Trojan, AnyTLS, Reality, SSH | [GitHub](https://github.com/hiddify/hiddify-app/releases) |
| [NekoBox](https://github.com/MatsuriDayo/NekoBoxForAndroid) | VLESS, VMess, Trojan, Hysteria2, AnyTLS (sing-box) | [GitHub](https://github.com/MatsuriDayo/NekoBoxForAndroid/releases) |
| [V2Box](https://play.google.com/store/apps/details?id=dev.hexasoftware.v2box) | VLESS, VMess, Trojan, Hysteria2, Reality | [Play Store](https://play.google.com/store/apps/details?id=dev.hexasoftware.v2box) |
| [sing-box](https://github.com/SagerNet/sing-box) | VLESS, VMess, Trojan, Hysteria2, AnyTLS, WireGuard | [F-Droid](https://f-droid.org/packages/io.nekohasekai.sfa/) / [GitHub](https://github.com/SagerNet/sing-box/releases) |
| [HTTP Injector](https://play.google.com/store/apps/details?id=com.evozi.injector) | VLESS, Hysteria, DNS Tunnel, WireGuard, SSH | [Play Store](https://play.google.com/store/apps/details?id=com.evozi.injector) |
| [Clash Meta](https://github.com/MetaCubeX/ClashMetaForAndroid) | VLESS, VMess, Hysteria2, Trojan | [GitHub](https://github.com/MetaCubeX/ClashMetaForAndroid/releases) |
| [Tor Browser](https://www.torproject.org/download/) | Tor | [Play Store](https://play.google.com/store/apps/details?id=org.torproject.torbrowser) / [سایت رسمی](https://www.torproject.org/download/) |
| [Psiphon](https://psiphon.ca/) | Psiphon | [Play Store](https://play.google.com/store/apps/details?id=com.psiphon3) / [APK](https://psiphon.ca/en/download.html) |
| [WireGuard](https://www.wireguard.com/) | WireGuard | [Play Store](https://play.google.com/store/apps/details?id=com.wireguard.android) |
| [AmneziaWG](https://play.google.com/store/apps/details?id=org.amnezia.awg) | AmneziaWG | [Play Store](https://play.google.com/store/apps/details?id=org.amnezia.awg) |
| [TrustTunnel](https://trusttunnel.org/) | TrustTunnel | [Play Store](https://play.google.com/store/apps/details?id=org.trusttunnel.app) / [GitHub](https://github.com/TrustTunnel/TrustTunnelClient) |

#### Windows

| اپ | پروتکل‌ها | لینک |
|-----|-----------|------|
| [v2rayN](https://github.com/2dust/v2rayN) | VLESS, VMess, Trojan, Hysteria2, TUIC | [GitHub](https://github.com/2dust/v2rayN/releases) |
| [Hiddify](https://hiddify.com/) | VLESS, VMess, Hysteria2, Trojan, AnyTLS, Reality | [GitHub](https://github.com/hiddify/hiddify-app/releases) |
| [NekoRay](https://github.com/MatsuriDayo/nekoray) | VLESS, VMess, Trojan, Hysteria2, AnyTLS (sing-box) | [GitHub](https://github.com/MatsuriDayo/nekoray/releases) ¹ |
| [Mihomo Party](https://github.com/mihomo-party-org/mihomo-party) | VLESS, VMess, Hysteria2, Trojan, AnyTLS | [GitHub](https://github.com/mihomo-party-org/mihomo-party/releases) |
| [Clash Verge](https://github.com/clash-verge-rev/clash-verge-rev) | VLESS, VMess, Hysteria2, Trojan | [GitHub](https://github.com/clash-verge-rev/clash-verge-rev/releases) |
| [Tor Browser](https://www.torproject.org/download/) | Tor | [سایت رسمی](https://www.torproject.org/download/) |
| [Psiphon](https://psiphon.ca/) | Psiphon | [سایت رسمی](https://psiphon.ca/en/download.html) |
| [WireGuard](https://www.wireguard.com/) | WireGuard | [سایت رسمی](https://www.wireguard.com/install/) |
| [AmneziaWG](https://github.com/amnezia-vpn/amneziawg-windows-client/releases) | AmneziaWG | [GitHub](https://github.com/amnezia-vpn/amneziawg-windows-client/releases) |
| [TrustTunnel](https://trusttunnel.org/) | TrustTunnel | [GitHub](https://github.com/TrustTunnel/TrustTunnelClient/releases) |

#### macOS

| اپ | پروتکل‌ها | لینک |
|-----|-----------|------|
| [Streisand](https://apps.apple.com/us/app/streisand/id6450534064) | VLESS/Reality, VMess, Trojan, Hysteria2, WireGuard | [App Store (رایگان)](https://apps.apple.com/us/app/streisand/id6450534064) |
| [v2rayN](https://github.com/2dust/v2rayN) | VLESS, VMess, Trojan, Hysteria2 | [GitHub](https://github.com/2dust/v2rayN/releases) |
| [Hiddify](https://hiddify.com/) | VLESS, VMess, Hysteria2, Trojan, AnyTLS, Reality | [GitHub](https://github.com/hiddify/hiddify-app/releases) |
| [NekoRay](https://github.com/MatsuriDayo/nekoray) | VLESS, VMess, Trojan, Hysteria2, AnyTLS (sing-box) | [GitHub](https://github.com/MatsuriDayo/nekoray/releases) ¹ |
| [Clash Verge](https://github.com/clash-verge-rev/clash-verge-rev) | VLESS, VMess, Hysteria2, Trojan | [GitHub](https://github.com/clash-verge-rev/clash-verge-rev/releases) |
| [sing-box](https://sing-box.sagernet.org/) | VLESS, VMess, Trojan, Hysteria2, AnyTLS, WireGuard | [Homebrew](https://formulae.brew.sh/formula/sing-box) / [GitHub](https://github.com/SagerNet/sing-box) |
| [Tor Browser](https://www.torproject.org/download/) | Tor | [سایت رسمی](https://www.torproject.org/download/) |
| [Psiphon](https://psiphon.ca/) | Psiphon | [App Store (Apple Silicon)](https://apps.apple.com/us/app/psiphon/id1276263909) |
| [WireGuard](https://www.wireguard.com/) | WireGuard | [App Store](https://apps.apple.com/us/app/wireguard/id1451685025) |
| [AmneziaWG](https://apps.apple.com/app/amneziawg/id6478942365) | AmneziaWG | [App Store](https://apps.apple.com/app/amneziawg/id6478942365) |
| [TrustTunnel](https://trusttunnel.org/) | TrustTunnel | [GitHub](https://github.com/TrustTunnel/TrustTunnelClient/releases) |
| [lantern-box](https://github.com/getlantern/lantern-box) | Lantern (خط فرمان، با `lantern.json`) | [GitHub](https://github.com/getlantern/lantern-box/releases) |

#### Linux

| اپ | پروتکل‌ها | لینک |
|-----|-----------|------|
| [Hiddify](https://hiddify.com/) | VLESS, VMess, Hysteria2, Trojan, AnyTLS, Reality | [GitHub](https://github.com/hiddify/hiddify-app/releases) |
| [v2rayN](https://github.com/2dust/v2rayN) | VLESS, VMess, Trojan, Hysteria2 | [GitHub](https://github.com/2dust/v2rayN/releases) |
| [sing-box](https://sing-box.sagernet.org/) | VLESS, VMess, Trojan, Hysteria2, AnyTLS, WireGuard, DNS | [GitHub](https://github.com/SagerNet/sing-box) |
| [Clash Verge](https://github.com/clash-verge-rev/clash-verge-rev) | VLESS, VMess, Hysteria2, Trojan | [GitHub](https://github.com/clash-verge-rev/clash-verge-rev/releases) |
| [Mihomo Party](https://github.com/mihomo-party-org/mihomo-party) | VLESS, VMess, Hysteria2, Trojan, AnyTLS | [GitHub](https://github.com/mihomo-party-org/mihomo-party/releases) |
| [Tor Browser](https://www.torproject.org/download/) | Tor | [سایت رسمی](https://www.torproject.org/download/) |
| [WireGuard](https://www.wireguard.com/) | WireGuard | [سایت رسمی](https://www.wireguard.com/install/) |
| [AmneziaWG](https://github.com/amnezia-vpn/amneziawg-linux-kernel-module) | AmneziaWG | دستور `awg-quick` در خط فرمان (از awg-tools) |
| [TrustTunnel](https://trusttunnel.org/) | TrustTunnel | [GitHub](https://github.com/TrustTunnel/TrustTunnelClient/releases) |
| [lantern-box](https://github.com/getlantern/lantern-box) | Lantern (خط فرمان، با `lantern.json`) | [GitHub](https://github.com/getlantern/lantern-box/releases) |
| **MoaV Client** | همهٔ پروتکل‌های MoaV | داخلی (Docker) |

¹ دربارهٔ NekoRay: در مخزن پروژه نوشته‌اند که دیگر فعالانه نگهداری نمی‌شود. جایگزین‌هایی مثل Hiddify یا Clash Verge را در نظر بگیرید.

**نکته‌ها:**

- ابزار Psiphon از طریق کلاینت MoaV در دسترس نیست؛ از [اپ‌های رسمی Psiphon](https://psiphon.ca/download.html) استفاده کنید
- برای iOS مرورگر رسمی Tor Browser وجود ندارد؛ به‌جایش از [Onion Browser](https://apps.apple.com/us/app/onion-browser/id519296448) استفاده کنید (توصیهٔ Tor Project)
- نسخهٔ رسمی Psiphon برای لینوکس وجود ندارد
- Lantern کلاینت iOS، اندروید یا ویندوز ندارد: lantern-box فقط برای لینوکس و macOS منتشر می‌شود و اپ‌های دیگر نمی‌توانند `lantern.json` را باز کنند

## ترتیب امتحان کردن پروتکل‌ها { #protocol-priority }
این‌ها را به ترتیب امتحان کنید. اگر یکی کار نکرد، سراغ بعدی بروید:

1. **Reality (VLESS)**: انتخاب اصلی؛ در شبکه‌هایی که فعلاً در آن‌ها کار می‌کند بهترین گزینه برای شروع است (پورت 443/tcp)
2. **Hysteria2**: جایگزین سریع؛ روی QUIC/UDP کار می‌کند (پورت 443/udp)
3. **Trojan**: پشتیبان؛ از گواهی TLS دامنهٔ شما استفاده می‌کند (پورت 8443/tcp)
4. **CDN (VLESS+WS)**: برای وقتی که IP سرور مسدود شده؛ ترافیک از Cloudflare رد می‌شود (پورت 443 از طریق CDN)
5. **TrustTunnel**: روی HTTP/2 و QUIC؛ شبیه HTTPS معمولی است (پورت 4443)
6. **WireGuard (مستقیم)**: حالت VPN کامل، راه‌اندازی ساده (پورت 51820/udp)
7. **WireGuard (wstunnel)**: تونل VPN داخل WebSocket، برای شبکه‌های سخت‌گیر (پورت 8080/tcp)
8. **Tor (Snowflake)**: از شبکهٔ Tor استفاده می‌کند (سرور لازم ندارد)
9. **تونل DNS (dnstt)**: آخرین راه؛ خیلی کند است ولی مسدود کردنش سخت است (پورت 53/udp)
10. **Slipstream**: در MoaV 2.5.0 منسوخ شده و سرورها دیگر آن را مسیردهی نمی‌کنند؛ به‌جایش از MasterDNS یا dnstt استفاده کنید (پورت 53/udp)
11. **Psiphon**: فقط به شکل اپ مستقل؛ از شبکهٔ Psiphon استفاده می‌کند (از طریق کلاینت MoaV در دسترس نیست)

**مخصوص تلگرام:** لینک **Telegram MTProxy** (در فایل `telegram-proxy-link.txt`) را مستقیم در خود اپ تلگرام باز کنید. این لینک فقط برای ترافیک تلگرام کار می‌کند و پروکسی عمومی نیست.

---

## دستگاهتان را راه بیندازید { #set-up-your-device }

پلتفرمتان را انتخاب کنید. همهٔ مسیرها همان سه قدم‌اند: نصب یک اپ، وارد کردن بسته، اتصال.

=== "iOS"
    ### Shadowrocket (پیشنهادی، ۲٫۹۹ دلار) { #shadowrocket-recommended-299 }

    بهترین کلاینت همه‌کاره برای iOS.

    **دانلود:** App Store (اپل آی‌دی غیرایرانی لازم دارد)

    **وارد کردن با کد QR:**

    1. اپ Shadowrocket را باز کنید
    2. روی آیکون اسکنر (بالا، سمت چپ) بزنید
    3. کد QR داخل بسته‌تان (`reality-qr.png`) را اسکن کنید
    4. برای ذخیره روی «Add» بزنید

    **وارد کردن با لینک:**

    1. لینک را از `reality.txt` کپی کنید
    2. اپ Shadowrocket را باز کنید
    3. اپ خودش لینک را تشخیص می‌دهد و می‌پرسد اضافه شود یا نه؛ روی «Add» بزنید

    **وارد کردن با فایل کانفیگ:**

    1. فایل `reality-singbox.json` را با AirDrop یا هر راه دیگری به گوشی‌تان بفرستید
    2. آن را با Shadowrocket باز کنید
    3. وارد و ذخیره‌اش کنید

    **اتصال:**

    1. کلید اتصال را روشن کنید
    2. وقتی پرسید، اجازهٔ افزودن پیکربندی VPN را بدهید
    3. وصل شدید!

    ### Streisand (رایگان) { #streisand-free }

    جایگزین رایگان خوبی است.

    **دانلود:** App Store

    **راه‌اندازی:**

    1. اپ Streisand را باز کنید
    2. برای افزودن سرور روی «+» بزنید
    3. گزینهٔ «Import from clipboard» را انتخاب کنید
    4. لینک داخل `reality.txt` را بچسبانید

    ### Hiddify (رایگان، ویژهٔ ایران) { #hiddify-free-iran-focused }

    مخصوص ایران طراحی شده است.

    **دانلود:** App Store یا https://hiddify.com

    **راه‌اندازی:**

    1. اپ Hiddify را باز کنید
    2. روی «Add Profile» بزنید
    3. لینک Reality را بچسبانید یا کد QR آن را اسکن کنید

    ---

=== "Android"
    ### v2rayNG (پیشنهادی، رایگان) { #v2rayng-recommended-free }

    **دانلود:**

    - در Google Play: «v2rayNG»
    - از GitHub: https://github.com/2dust/v2rayNG/releases

    **وارد کردن با کد QR:**

    1. اپ v2rayNG را باز کنید
    2. روی دکمهٔ «+» بزنید
    3. گزینهٔ «Import config from QRcode» را انتخاب کنید
    4. فایل `reality-qr.png` را اسکن کنید

    **وارد کردن با لینک:**

    1. لینک را از `reality.txt` کپی کنید
    2. اپ v2rayNG را باز کنید
    3. روی «+» بزنید و «Import config from clipboard» را انتخاب کنید

    **اتصال:**

    1. روی سرور بزنید تا انتخاب شود
    2. برای اتصال روی دکمهٔ «V» در پایین صفحه بزنید
    3. دسترسی VPN را تأیید کنید

    ### NekoBox (رایگان، مبتنی بر sing-box) { #nekobox-free-sing-box-based }

    پیشرفته‌تر است و از هستهٔ sing-box استفاده می‌کند.

    **دانلود:** از GitHub: https://github.com/MatsuriDayo/NekoBoxForAndroid/releases

    **راه‌اندازی:**

    1. اپ NekoBox را باز کنید
    2. روی «+» بزنید و «Import from clipboard» را انتخاب کنید
    3. لینک Reality را بچسبانید
    4. یا فایل `reality-singbox.json` را مستقیم وارد کنید

    ### Hiddify (رایگان) { #hiddify-free }

    **دانلود:** https://hiddify.com یا GitHub

    **راه‌اندازی:**

    1. اپ Hiddify را باز کنید
    2. پروفایل را با لینک یا کد QR اضافه کنید

    ---

=== "macOS"
    ### V2rayU (رایگان) { #v2rayu-free }

    **دانلود:** https://github.com/yanue/V2rayU/releases

    **راه‌اندازی:**

    1. برنامهٔ V2rayU را نصب و باز کنید
    2. روی آیکون نوار منو کلیک کنید و «Import» را انتخاب کنید
    3. لینک Reality را بچسبانید
    4. روی «Turn v2ray-core On» کلیک کنید

    ### NekoRay (رایگان) { #nekoray-free }

    کلاینت گرافیکی چندسکویی.

    **دانلود:** https://github.com/MatsuriDayo/nekoray/releases

    **راه‌اندازی:**

    1. برنامهٔ NekoRay را نصب و باز کنید
    2. از منوی Server گزینهٔ «Add profile from clipboard» را انتخاب کنید
    3. لینک Reality را بچسبانید

    ### خط فرمان (sing-box) { #command-line-sing-box }

    برای کاربران حرفه‌ای:

    ```bash
    # نصب sing-box
    brew install sing-box

    # اجرا با کانفیگ
    sing-box run -c reality-singbox.json
    ```

    ---

=== "Windows"
    ### v2rayN (رایگان) { #v2rayn-free }

    **دانلود:** https://github.com/2dust/v2rayN/releases

    **راه‌اندازی:**

    1. فایل را از حالت فشرده خارج کنید و v2rayN.exe را اجرا کنید
    2. روی «Server» و بعد «Add [VLESS]» کلیک کنید
    3. یا لینک را بچسبانید: «Server» و بعد «Import from clipboard»
    4. روی «System Proxy» و بعد «Set Global Proxy» کلیک کنید

    ### NekoRay (رایگان) { #nekoray-free_1 }

    مثل نسخهٔ macOS است.

    **دانلود:** https://github.com/MatsuriDayo/nekoray/releases

    ---

## نکته‌های ویژهٔ هر پروتکل { #protocol-specific-notes }

بیشتر پروتکل‌ها بعد از وارد کردن اشتراک، بدون هیچ کار اضافه‌ای کار می‌کنند. این چند مورد ریزه‌کاری‌هایی دارند که دانستنشان به کار می‌آید.

??? note "Snell"
    پروتکل Snell **لینک اتصال یا اشتراک ندارد** و جزو اشتراک V2Ray نیست. در بسته‌تان فایل `snell.txt` هست که یک خط پروکسی برای **Surge** و یک بلوک YAML برای **Clash.Meta / Mihomo** دارد؛ هر کدام را که کلاینتتان می‌خواهد بچسبانید. کلید آن **مشترک** است: همه از یک PSK استفاده می‌کنند (برای هر کاربر جدا نیست).

    کلاینت **Snell v5** لازم دارد: **[Surge 5](https://apps.apple.com/us/app/surge-5/id1442620678)** یا **Stash** (iOS)، **[Clash Mi](https://apps.apple.com/us/app/clash-mi/id6744321968)** یا **Mihomo** (iOS)، یا **Clash Meta for Android / FlClash** (اندروید). **اپ‌های v2rayNG، Hiddify، NekoBox و sing-box از Snell پشتیبانی نمی‌کنند.** پیش‌فرض خاموش است و گردانندهٔ سرور آن را با `ENABLE_SNELL=true` روشن می‌کند.

    - **Surge (iOS/macOS):** کانفیگ را باز کنید، خط `MoaV-Snell` را زیر `[Proxy]` اضافه کنید و بعد همان پروکسی را انتخاب کنید.
    - **Clash Mi / Stash / Mihomo / Clash.Meta:** بلوک YAML را زیر `proxies:` اضافه کنید و `MoaV-Snell` را انتخاب کنید.

??? note "WireGuard"
    در MoaV دو روش برای اتصال با WireGuard هست:

    - **حالت مستقیم** (`wireguard.conf`): ساده و سریع؛ روی پورت UDP 51820
    - **حالت wstunnel** (`wireguard-wstunnel.conf`): داخل WebSocket پیچیده می‌شود و روی پورت TCP 8080 کار می‌کند؛ برای شبکه‌هایی که UDP را مسدود می‌کنند

    ### حالت مستقیم (پیشنهادی) { #direct-mode-recommended }

    وقتی ترافیک UDP مجاز است از این حالت استفاده کنید. ساده و سریع است.

    **فایل کانفیگ شما:** `wireguard.conf`

    #### iOS / Android

    1. اپ «WireGuard» را از App Store یا Play Store نصب کنید
    2. روی «+» بزنید و «Create from QR code» را انتخاب کنید
    3. فایل `wireguard-qr.png` را اسکن کنید
    4. اسمی برایش بگذارید (مثلاً «MoaV WG»)
    5. برای اتصال، کلید را روشن کنید

    #### macOS / Windows / Linux

    1. برنامهٔ WireGuard را از https://wireguard.com/install/ نصب کنید
    2. روی «Import tunnel(s) from file» کلیک کنید
    3. فایل `wireguard.conf` را انتخاب کنید
    4. روی «Activate» کلیک کنید

    ### حالت wstunnel (برای شبکه‌های سخت‌گیر) { #wstunnel-mode-for-restrictive-networks }

    وقتی UDP مسدود است یا به‌شدت کند می‌شود از این حالت استفاده کنید. در این حالت WireGuard از داخل یک تونل WebSocket رد می‌شود.

    **فایل کانفیگ شما:** `wireguard-wstunnel.conf`

    #### پیش‌نیازها { #requirements }

    هم WireGuard لازم دارید و هم کلاینت wstunnel:

    - برنامهٔ WireGuard: https://wireguard.com/install/
    - برنامهٔ wstunnel: https://github.com/erebe/wstunnel/releases

    #### راه‌اندازی در macOS / Linux { #macos-linux-setup }

    > **دقیقاً همان دستوری را اجرا کنید که در بسته‌تان آمده.** فایل `wireguard-instructions.txt` در
    > بستهٔ کاربری‌تان دستور آمادهٔ کپی را دارد: اگر سرور دامنه داشته باشد از `wss://YOUR_DOMAIN:8080`
    > (با TLS) استفاده می‌کند، به‌علاوهٔ یک مقدار محرمانهٔ `--http-upgrade-path-prefix` که برای هر نصب
    > جداست. مثال‌های زیر شکل عمومی (بدون دامنه) هستند.

    ```bash
    # 1. دانلود wstunnel از صفحهٔ انتشارهای GitHub
    # https://github.com/erebe/wstunnel/releases

    # 2. اجرای کلاینت wstunnel (اتصال به پورت 8080 سرور)
    #    سرور دامنه‌دار: wss://YOUR_DOMAIN:8080 --http-upgrade-path-prefix <مقدار محرمانهٔ داخل بسته>
    wstunnel client -L udp://127.0.0.1:51820:moav-wireguard:51820 ws://YOUR_SERVER_IP:8080

    # 3. در ترمینالی دیگر، کانفیگ WireGuard را وارد کنید
    # کانفیگ به 127.0.0.1:51820 اشاره می‌کند (wstunnel محلی)
    sudo wg-quick up ./wireguard-wstunnel.conf
    ```

    #### راه‌اندازی در ویندوز { #windows-setup }

    1. فایل wstunnel.exe را از صفحهٔ انتشارهای GitHub دانلود کنید
    2. در PowerShell یا CMD این دستور را اجرا کنید:
       ```
       wstunnel.exe client -L udp://127.0.0.1:51820:moav-wireguard:51820 ws://YOUR_SERVER_IP:8080
       ```
    3. بگذارید همین‌طور در حال اجرا بماند
    4. فایل `wireguard-wstunnel.conf` را در اپ WireGuard وارد کنید
    5. تونل را فعال کنید

    #### iOS / Android (پیشرفته) { #ios-android-advanced }

    اجرای wstunnel روی موبایل به اپ‌های اضافه یا دستگاه روت‌شده نیاز دارد. اگر WireGuard مستقیم مسدود است، بیشتر کاربران بهتر است سراغ پروتکل‌های دیگر (Reality، Hysteria2) بروند.

    **نکته:** به‌جای `YOUR_SERVER_IP` نشانی IP واقعی سرورتان را بگذارید.

    ---

??? note "AmneziaWG"
    پروتکل AmneziaWG فورکی از WireGuard و مقاوم در برابر DPI است: هدر و اندازهٔ بسته‌ها را مبهم‌سازی می‌کند تا از بازرسی عمیق بسته‌ها رد شود.

    **فایل کانفیگ شما:**

    - `amneziawg.conf`: کانفیگ کلاینت AmneziaWG (با پارامترهای مبهم‌سازی)

    ### اپ‌های موبایل (iOS/Android) { #mobile-apps-iosandroid }

    1. اپ **AmneziaWG** را نصب کنید ([iOS](https://apps.apple.com/app/amneziawg/id6478942365) / [Android](https://play.google.com/store/apps/details?id=org.amnezia.awg))
    2. روی «+» بزنید و کد QR را اسکن کنید یا فایل `amneziawg.conf` را وارد کنید
    3. اتصال را روشن کنید

    ### دسکتاپ { #desktop }

    - **ویندوز:** برنامهٔ [AmneziaWG Client](https://github.com/amnezia-vpn/amneziawg-windows-client/releases) را دانلود کنید و `amneziawg.conf` را وارد کنید
    - **macOS:** اپ [AmneziaWG](https://apps.apple.com/app/amneziawg/id6478942365) را نصب کنید یا دستور `awg-quick up amneziawg.conf` را اجرا کنید
    - **لینوکس:** دستور `awg-quick up amneziawg.conf` را اجرا کنید (جزو awg-tools است)

    ---

??? note "Hysteria2"
    ### با Shadowrocket / v2rayNG { #using-shadowrocket-v2rayng }

    هر دو از لینک‌های Hysteria2 پشتیبانی می‌کنند. فایل `hysteria2.txt` را مثل Reality وارد کنید.

    ### با خط فرمان Hysteria2 { #using-hysteria2-cli }

    برای دسکتاپ:

    ```bash
    # دانلود از https://github.com/apernet/hysteria/releases

    # اجرا با کانفیگ
    ./hysteria -c hysteria2.yaml
    ```

    این دستور یک پروکسی محلی روی این نشانی‌ها بالا می‌آورد:

    - پروکسی SOCKS5: `127.0.0.1:1080`
    - پروکسی HTTP: `127.0.0.1:8080`

    مرورگر و اپ‌هایتان را روی همین پروکسی تنظیم کنید.

    ---

??? note "AnyTLS"
    پروتکل AnyTLS یک پروکسی TLS با احراز هویت رمز عبور است که برای مقاومت در برابر **شناسایی TLS-in-TLS از روی اثر انگشت** طراحی شده و در برابر همان روش‌های فیلترینگی که هدف گرفته خیلی خوب پنهان می‌ماند. روی همان موتور sing-box اجرا می‌شود که Trojan هم روی آن است و از گواهی TLS دامنهٔ شما دوباره استفاده می‌کند. **اختیاری** است (روی سرور با `ENABLE_ANYTLS=true` روشن می‌شود) و همان رمز عبور اختصاصی‌ای را به کار می‌برد که در کانفیگ‌های Trojan و Hysteria2 دارید.

    **فایل کانفیگ شما:** `anytls.txt`

    **مهم:** AnyTLS پروتکل تازه‌تری است و **کلاینت‌های کمتری** نسبت به VLESS/Trojan از آن پشتیبانی می‌کنند. از نسخهٔ جدید یکی از این اپ‌ها استفاده کنید:

    - **Hiddify** (iOS، اندروید، macOS، ویندوز)
    - **sing-box** (SFA در اندروید، SFI در iOS، خط فرمان در دسکتاپ)
    - **NekoBox** (اندروید) / **NekoRay** (دسکتاپ)
    - **Mihomo Party** (macOS، ویندوز)
    - **Shadowrocket** نسخهٔ 2.2.65 یا جدیدتر (iOS)

    کلاینت‌هایی که از AnyTLS پشتیبانی نمی‌کنند (مثل v2rayNG، Streisand، V2Box و Clash Verge) نمی‌توانند لینک را وارد کنند؛ یکی از اپ‌های بالا را به کار ببرید.

    ### وارد کردن لینک { #import-the-link }

    لینک داخل `anytls.txt` در همهٔ اپ‌های پشتیبانی‌شده کار می‌کند:

    1. لینک را از `anytls.txt` کپی کنید
    2. آن را در اپ کلاینتتان وارد کنید (از کلیپ‌بورد بچسبانید، یا اگر `anytls-qr.png` در بسته هست اسکنش کنید)
    3. وصل شوید

    **قالب لینک:**
    ```
    anytls://password@yourdomain.com:8445?sni=yourdomain.com&insecure=0#MoaV-AnyTLS-username
    ```

    ### iOS (Shadowrocket 2.2.65+ / Hiddify)

    1. اپ Shadowrocket یا Hiddify را باز کنید
    2. روی آیکون اسکنر بزنید و `anytls-qr.png` را اسکن کنید، یا لینک داخل `anytls.txt` را بچسبانید
    3. برای اتصال، کلید را روشن کنید

    ### Android (NekoBox / Hiddify / sing-box)

    1. اپ NekoBox، Hiddify یا sing-box (SFA) را باز کنید
    2. روی «+» بزنید و «Import from clipboard» را انتخاب کنید
    3. لینک داخل `anytls.txt` را بچسبانید
    4. وصل شوید

    ### دسکتاپ (NekoRay / Mihomo Party / sing-box) { #desktop-nekoray-mihomo-party-sing-box }

    1. برنامهٔ NekoRay، Mihomo Party یا خط فرمان sing-box را باز کنید
    2. لینک داخل `anytls.txt` را وارد کنید
    3. وصل شوید

    **نکته:** AnyTLS به دامنه (TLS) نیاز دارد و از همان گواهی Trojan استفاده می‌کند. اگر لینک وارد نشد، مطمئن شوید کلاینتتان واقعاً از AnyTLS پشتیبانی می‌کند (فهرست بالا را ببینید) و به‌روز است.

    ---

??? note "CDN VLESS+WS (وقتی IP مسدود است)"
    وقتی اتصال مستقیم به سرورتان مسدود است ولی IP‌های Cloudflare در دسترس‌اند، از این روش استفاده کنید.

    **فایل کانفیگ شما:** `cdn-vless.txt`

    در حالت CDN ترافیک شما از CDN شرکت Cloudflare رد می‌شود و شبیه ترافیک HTTPS معمولی به وب‌سایتی به نظر می‌رسد که روی CDN میزبانی شده است.

    ### با هر کلاینت VLESS { #using-any-vless-client }

    لینک CDN در هر اپی که از VLESS با ترنسپورت WebSocket پشتیبانی کند کار می‌کند:

    1. لینک را از `cdn-vless.txt` کپی کنید
    2. آن را در اپ کلاینتتان وارد کنید (Shadowrocket، v2rayNG، Hiddify و…)
    3. وصل شوید

    **قالب لینک:**
    ```
    vless://UUID@cdn.yourdomain.com:443?security=tls&type=httpupgrade&path=/auto-generated-path&sni=yourdomain.com&host=cdn.yourdomain.com&fp=random&alpn=http/1.1#MoaV-CDN-username
    ```

    ### iOS (Shadowrocket)

    1. اپ Shadowrocket را باز کنید
    2. روی آیکون اسکنر بزنید و `cdn-vless-qr.png` را اسکن کنید
    3. یا لینک داخل `cdn-vless.txt` را بچسبانید
    4. برای اتصال، کلید را روشن کنید

    ### Android (v2rayNG / Hiddify)

    1. اپ v2rayNG یا Hiddify را باز کنید
    2. روی «+» بزنید و «Import from clipboard» را انتخاب کنید
    3. لینک داخل `cdn-vless.txt` را بچسبانید
    4. وصل شوید

    **نکته:** حالت CDN از اتصال مستقیم کندتر است، ولی وقتی IP سرورتان مسدود شده کار می‌کند.

    ---

??? note "TrustTunnel"
    پروتکل TrustTunnel از HTTP/2 و HTTP/3 (QUIC) استفاده می‌کند و ترافیکش شبیه HTTPS معمولی است.

    **فایل‌های کانفیگ شما:**

    - `trusttunnel.txt`: اطلاعات ورود و راهنما
    - `trusttunnel.toml`: کانفیگ کلاینت خط فرمان
    - `trusttunnel.json`: قالب JSON برای اپ‌ها

    ### اپ‌های موبایل (iOS/Android) { #mobile-apps-iosandroid_1 }

    1. اپ TrustTunnel را از App Store یا Play Store دانلود کنید
    2. برای افزودن VPN جدید روی «+» بزنید
    3. تنظیمات را از روی `trusttunnel.txt` وارد کنید:
       - فیلد Server: `yourdomain.com:4443`
       - فیلد Username: (از بسته)
       - فیلد Password: (از بسته)
    4. وصل شوید

    ### دسکتاپ (کلاینت خط فرمان) { #desktop-cli-client }

    ```bash
    # دانلود از https://github.com/TrustTunnel/TrustTunnelClient/releases

    # اجرا با فایل کانفیگ
    trusttunnel_client --config trusttunnel.toml
    ```

    کلاینت خط فرمان یک رابط TUN می‌سازد تا مثل یک VPN کامل کار کند.

    ---

??? note "تونل DNS (آخرین راه)"
    فقط وقتی سراغ این روش بروید که همهٔ راه‌های دیگر مسدود شده‌اند. تونل DNS کند است، ولی اغلب وقتی هیچ‌چیز دیگری کار نمی‌کند هنوز جواب می‌دهد.

    ### dnstt

    مراحل کامل در فایل `dnstt-instructions.txt` داخل بسته‌تان آمده است.

    **خلاصه:**

    1. برنامهٔ dnstt-client را از https://www.bamsoftware.com/software/dnstt/ دانلود کنید
    2. این دستور را اجرا کنید: `dnstt-client -doh https://1.1.1.1/dns-query -pubkey YOUR_KEY t.yourdomain.com 127.0.0.1:1080`
    3. اپ‌ها را روی پروکسی SOCKS5 با نشانی `127.0.0.1:1080` تنظیم کنید

    ### Slipstream (تونل DNS سریع‌تر) { #slipstream-faster-dns-tunnel }

    !!! warning "در MoaV 2.5.0 منسوخ شده است"
        سرورهایی که MoaV 2.5.0 یا جدیدتر دارند دیگر Slipstream را مسیردهی نمی‌کنند؛ پس این کلاینت فقط به سرورهایی وصل می‌شود که هنوز به‌روزرسانی نشده‌اند. از گردانندهٔ سرورتان بستهٔ جدید بخواهید و به‌جایش از MasterDNS یا dnstt استفاده کنید.

    تونل Slipstream از نوع QUIC-over-DNS است و ۱٫۵ تا ۵ برابر از dnstt سریع‌تر است. فایل `slipstream-instructions.txt` را در بسته‌تان ببینید.

    **خلاصه:**

    1. برنامهٔ slipstream-client را از https://github.com/net2share/slipstream-rust-build/releases دانلود کنید
    2. فایل گواهی `slipstream-cert.pem` را از بسته‌تان کپی کنید
    3. این دستور را اجرا کنید: `slipstream-client --domain s.yourdomain.com --cert slipstream-cert.pem --resolver 1.1.1.1:53 --tcp-listen-host 127.0.0.1 --tcp-listen-port 1080`
    4. اپ‌ها را روی پروکسی SOCKS5 با نشانی `127.0.0.1:1080` تنظیم کنید

    **حالت‌ها:**

    - **حالت Resolver** (پیش‌فرض، پنهان‌تر): از resolver‌های عمومی DNS استفاده می‌کند (حدود ۶۰ کیلوبایت بر ثانیه)
    - **حالت Authoritative** (سریع‌تر، کمتر پنهان): مستقیم به سرور وصل می‌شود (حدود ۳ تا ۴ مگابایت بر ثانیه)

    ### XDNS (تونل DNS با Xray mKCP) { #xdns-xray-mkcp-dns-tunnel }

    تونل XDNS ترافیک VPN را با ترنسپورت mKCP و FinalMask در Xray-core داخل بسته‌هایی شبیه DNS می‌گذارد. وقتی بیشتر پروتکل‌ها مسدودند کار می‌کند. کند است، ولی در قطعی‌های سنگین اینترنت می‌شود رویش حساب کرد؛ برای تلگرام و اپ‌های پیام‌رسان مناسب است، نه وب‌گردی.

    **مهم:** XDNS به اپ کلاینتی نیاز دارد که از FinalMask پشتیبانی کند. نسخهٔ معمولی v2rayNG هنوز از آن پشتیبانی نمی‌کند. از Happ (نسخهٔ بتای اندروید) یا خط فرمان Xray استفاده کنید.

    **راه‌اندازی:**

    1. فایل `xdns-config.json` را در بستهٔ کاربری‌تان پیدا کنید
    2. آن را در یک کلاینت سازگار با Xray که از FinalMask پشتیبانی می‌کند وارد کنید
    3. کانفیگ مستقیم به IP سرور روی پورت 53 وصل می‌شود
    4. به شکل پروکسی SOCKS5 از آن استفاده کنید: `127.0.0.1:7891`
    5. **برای تلگرام:** مسیر Settings > Proxy > SOCKS5 و نشانی `127.0.0.1:7891`

    **نکته‌ها:**

    - **فقط برای تلگرام** مناسب است؛ برای وب‌گردی زیادی کند است
    - مقدار MTU 35 (پیش‌فرض) مطمئن‌ترین است. اگر شبکه‌تان اجازه می‌دهد، برای سرعت بیشتر 67 یا 130 را امتحان کنید
    - مقدار MTU باید در سرور و کلاینت یکی باشد
    - تونل‌های DNS (dnstt، MasterDNS، XDNS) هم‌زمان روی پورت 53 کار می‌کنند؛ `dns-router` پرس‌وجوها را بر اساس زیردامنه بینشان پخش می‌کند، پس تداخلی پیش نمی‌آید
    - **انتخاب resolver مهم است.** فایل پیش‌فرض `xdns-config.json` به‌نوبت بین چند resolver عمومی DNS می‌چرخد (که `XDNS_RESOLVERS` در `.env` سرور تعیینشان می‌کند)؛ اگر اتصال مدام قطع می‌شود، resolver‌هایی بگذارید که واقعاً از شبکهٔ شما جواب می‌دهند. ابزارهای اسکن ([findns](https://github.com/SamNet-dev/findns)، [dns-mns](https://gitlab.com/E-Gurl/dns-mns)) در [پروتکل‌ها ← resolver‌های DNS در دسترس](protocols.md#reachable-dns-resolvers) معرفی شده‌اند.

    ---

??? note "Psiphon"
    ابزار Psiphon راهی مستقل برای عبور از فیلترینگ است و به سرور خودتان نیاز ندارد. به شبکهٔ Psiphon وصل می‌شود: سامانه‌ای بزرگ و توزیع‌شده که برای عبور از سانسور طراحی شده است.

    **چه وقت سراغ Psiphon بروید:**

    - به سرور MoaV دسترسی ندارید
    - سرور MoaV شما مسدود شده است
    - راهی سریع و بدون راه‌اندازی می‌خواهید

    ### iOS

    1. اپ «Psiphon» را از App Store دانلود کنید (اپل آی‌دی غیرایرانی لازم دارد)
    2. اپ را باز کنید
    3. برای اتصال روی «Start» بزنید
    4. اپ خودش سرورهای فعال را پیدا می‌کند

    ### Android

    1. از یکی از این دو دانلود کنید:
       - در Google Play: «Psiphon»
       - فایل APK مستقیم: https://psiphon.ca/en/download.html
    2. اپ را باز کنید
    3. برای اتصال روی «Start» بزنید

    ### Windows

    1. از https://psiphon.ca/en/download.html دانلود کنید
    2. فایل اجرایی را باز کنید (نصب لازم ندارد)
    3. روی «Connect» کلیک کنید
    4. مرورگر را روی پروکسی محلی‌ای که اپ نشان می‌دهد تنظیم کنید

    ### macOS

    1. از https://psiphon.ca/en/download.html دانلود کنید
    2. اپ را باز کنید
    3. روی «Connect» کلیک کنید
    4. پروکسی را در تنظیمات سیستم یا مرورگر وارد کنید

    **نکته:** Psiphon در داخل از چند پروتکل (SSH، OSSH و…) استفاده می‌کند و برای پیدا کردن اتصالی که کار کند، خودکار بینشان جابه‌جا می‌شود.

    ---

??? note "XHTTP"
    پروتکل XHTTP از VLESS با ترنسپورت XHTTP و استتار Reality TLS استفاده می‌کند و بر پایهٔ Xray-core است. به دامنه نیاز ندارد.

    **فایل کانفیگ شما:** `xhttp.txt`

    ### اپ‌های کلاینت سازگار { #compatible-client-apps }

    پروتکل XHTTP به کلاینت‌های مبتنی بر Xray نیاز دارد که از ترنسپورت XHTTP پشتیبانی کنند:

    | پلتفرم | اپ | لینک |
    |----------|-----|------|
    | اندروید | [V2rayNG](https://github.com/2dust/v2rayNG) | [GitHub](https://github.com/2dust/v2rayNG/releases) |
    | اندروید | [Hiddify](https://hiddify.com/) | [GitHub](https://github.com/hiddify/hiddify-app/releases) |
    | اندروید | [NekoBox](https://github.com/MatsuriDayo/NekoBoxForAndroid) | [GitHub](https://github.com/MatsuriDayo/NekoBoxForAndroid/releases) |
    | iOS | [Streisand](https://apps.apple.com/us/app/streisand/id6450534064) | [App Store (رایگان)](https://apps.apple.com/us/app/streisand/id6450534064) |
    | iOS | [Hiddify](https://apps.apple.com/us/app/hiddify-proxy-vpn/id6596777532) | [App Store (رایگان)](https://apps.apple.com/us/app/hiddify-proxy-vpn/id6596777532) |
    | iOS | [V2Box](https://apps.apple.com/ca/app/v2box-v2ray-client/id6446814690) | [App Store](https://apps.apple.com/ca/app/v2box-v2ray-client/id6446814690) |
    | ویندوز | [V2rayN](https://github.com/2dust/v2rayN) | [GitHub](https://github.com/2dust/v2rayN/releases) |
    | macOS | [V2rayU](https://github.com/yanue/V2rayU) | [GitHub](https://github.com/yanue/V2rayU/releases) |

    ### وارد کردن { #import }

    1. لینک را از `xhttp.txt` کپی کنید
    2. آن را در اپ کلاینتتان وارد کنید (V2rayNG، Hiddify، Streisand و…)
    3. وصل شوید

    **نکته:** XHTTP پیش‌فرض روشن است. اگر لازمش ندارید، با `ENABLE_XHTTP=false` در `.env` خاموشش کنید.

    ---

??? note "Lantern (فقط لینوکس و macOS)"
    Lantern یک پروتکل آزمایشی است که گردانندهٔ سرور آن را با `ENABLE_LANTERN=true` روشن می‌کند. اگر در بسته‌تان فایل `lantern.json` هست، یعنی روشن است. همین یک فایل پنج پروتکل Lantern را در خود دارد (Shadowsocks-2022، Samizdat، Reflex، Hysteria2X و ALGeneva). کلاینت هر پنج پروتکل را امتحان می‌کند، با آنکه جواب می‌دهد وصل می‌ماند و اگر مسدود شد، خودش سراغ یکی دیگر می‌رود.

    !!! warning "فقط روی کامپیوتر لینوکس یا macOS اجرا می‌شود"
        Lantern کلاینت **lantern-box** را لازم دارد و سازنده‌اش آن را **فقط برای لینوکس و macOS** منتشر می‌کند. اپ iOS، اندروید یا ویندوز ندارد و کد QR و لینک اتصال هم در کار نیست. **اپ‌های sing-box، Hiddify و v2rayNG نمی‌توانند `lantern.json` را باز کنند**، چون این فایل از پروتکل‌هایی استفاده می‌کند که آن اپ‌ها ندارند (Samizdat، Reflex و ALGeneva فقط در lantern-box هستند). روی گوشی یا ویندوز، از پروتکل دیگری در بسته‌تان استفاده کنید.

        اپ همه‌سکویی روی [lantern.io/download](https://lantern.io/download) **وی‌پی‌ان مدیریت‌شدهٔ خودِ Lantern** است؛ محصولی جداگانه که سرورهایش را خودش از Lantern می‌گیرد و **نمی‌تواند `lantern.json` مربوط به MoaV را باز کند**. نصب آن شما را به این سرور وصل نمی‌کند؛ به‌جایش از کلاینت خط‌فرمانی `lantern-box` زیر استفاده کنید.

    **فایل کانفیگ شما:** `lantern.json` (اگر سرور نشانی IPv6 داشته باشد، فایل `lantern-ipv6.json` هم در بسته هست؛ همان کانفیگ است که به آن نشانی وصل می‌شود)

    ### نصب lantern-box { #install-lantern-box }

    نسخهٔ مناسب دستگاهتان را از صفحهٔ [انتشارهای lantern-box](https://github.com/getlantern/lantern-box/releases) دانلود کنید:

    | پلتفرم | فایل |
    |----------|------|
    | macOS (Apple Silicon) | `lantern-box_<version>_darwin_arm64.tar.gz` |
    | macOS (Intel) | `lantern-box_<version>_darwin_amd64.tar.gz` |
    | لینوکس (x64) | `lantern-box_<version>_linux_amd64.tar.gz` یا بستهٔ `.deb` / `.rpm` |
    | لینوکس (ARM64) | `lantern-box_<version>_linux_arm64.tar.gz` یا بستهٔ `.deb` / `.rpm` |

    فایل اجرایی `lantern-box` داخل همین فایل `.tar.gz` است:

    ```bash
    tar -xzf lantern-box_*.tar.gz
    ./lantern-box --help
    ```

    ### اتصال با lantern.json { #connect-with-lanternjson }

    ```bash
    # اختیاری: مطمئن شوید فایل برای نسخهٔ lantern-box شما معتبر است
    ./lantern-box check --config lantern.json

    # اتصال (بگذارید باز بماند؛ با Ctrl+C قطع می‌شود)
    ./lantern-box run --config lantern.json
    ```

    ### اپ‌ها را به پروکسی محلی وصل کنید { #point-your-apps-at-the-local-proxy }

    کلاینت lantern-box برای کل سیستم VPN نمی‌سازد. یک **پروکسی محلی SOCKS5/HTTP روی `127.0.0.1:1080`** باز می‌کند و فقط اپ‌هایی که روی این پروکسی تنظیمشان کنید از Lantern رد می‌شوند:

    - **مرورگر یا تنظیمات سیستم:** پروکسی SOCKS5 (یا HTTP) را روی نشانی `127.0.0.1` و پورت `1080` بگذارید
    - **خط فرمان:**
      ```bash
      curl -x socks5h://127.0.0.1:1080 https://ifconfig.me
      # باید IP سرور را نشان بدهد، نه IP خودتان را
      ```

    **خوب است بدانید:**

    - با `lantern.json` مثل رمز عبور رفتار کنید. اطلاعات ورود شخصی شما برای هر پنج پروتکل داخل آن است.
    - وقتی گردانندهٔ سرور کاربری اضافه یا حذف می‌کند، سرویس Lantern روی سرور ری‌استارت می‌شود و اتصال‌های باز چند لحظه قطع می‌شوند. lantern-box را نبندید؛ سرور که برگردد، اتصال‌های تازه دوباره برقرار می‌شوند.
    - کلاینت lantern-box موقع شروع، دو پایگاه‌داده GeoIP (کشور و ISP) را از `lanterngeo.lantern.io` دانلود می‌کند که سروری متعلق به Lantern است. روی شبکه‌ای که زیر نظر است، همین درخواست می‌تواند نشان بدهد که نرم‌افزار Lantern اجرا می‌کنید. این دانلود برای وصل شدن لازم نیست؛ اگر هر دو `--geo-city-url ""` و `--geo-isp-url ""` را به دستور `run` اضافه کنید، انجام نمی‌شود (هرکدام به‌تنهایی باز هم برای پایگاه‌داده دیگر به این سرور وصل می‌شود).
    - وصل نمی‌شود؟ بخش [Lantern وصل نمی‌شود](TROUBLESHOOTING.md#lantern-not-connecting) را ببینید.

    ---

## تست از روی سرور یا در CI { #testing-from-a-server-or-ci }
در MoaV یک **کانتینر کلاینت** چندپروتکلی داخلی هست که کار اصلی‌اش **بررسی این است که پروتکل‌های یک سرور واقعاً کار می‌کنند**؛ مستقیم از روی خود سرور یا در CI اجرا می‌شود و لازم نیست به گوشی یا دسکتاپ دست بزنید. کاربردهای معمول:

- **تست اتصال**: روی سرور `moav test <user>` را اجرا کنید تا همهٔ پروتکل‌های بستهٔ یک کاربر بررسی شود
- **CI و تست خودکار**: مجموعهٔ تست سرتاسری MoaV (`tests/client-test.sh`) هم روی همین کانتینر اجرا می‌شود
- **اتصال‌های موردی**: دستور `moav client connect <user>` برای یک بررسی سریع، پروکسی محلی SOCKS5/HTTP بالا می‌آورد

!!! tip "کلاینت کاملی برای استفادهٔ روزمره می‌خواهید؟"
    این کانتینر برای تست بهینه شده است. اگر کلاینت مستقلی می‌خواهید که **پنل وب**، **توزیع بار بین همهٔ endpoint‌های سالم**، **جابه‌جایی خودکار هنگام خرابی** و **قواعد مسیریابی زنده** داشته باشد (از همان‌ها که روی سرور خانگی یا دسکتاپ لینوکسی همیشه روشن می‌گذارید)، صفحهٔ **[کلاینت MoaV](client.md)** را ببینید.

### تست اتصال { #testing-connectivity }

برای اطمینان از سالم بودن سرور، همهٔ پروتکل‌های یک کاربر را تست کنید:

```bash
# تست همهٔ پروتکل‌ها برای user1
moav test user1

# خروجی به شکل JSON (برای اسکریپت و خودکارسازی)
moav test user1 --json
```

این تست این‌ها را بررسی می‌کند: Reality، Trojan، Hysteria2، WireGuard (اعتبارسنجی کانفیگ)، dnstt و Slipstream.

**نمونهٔ خروجی:**
```
═══════════════════════════════════════════════════════════════
  MoaV Connection Test Results
═══════════════════════════════════════════════════════════════

  Config: /bundles/user1
  Time:   Wed Jan 28 10:30:00 UTC 2026

───────────────────────────────────────────────────────────────
  ✓ reality      Connected via VLESS/Reality
  ✓ trojan       Connected via Trojan
  ✓ hysteria2    Connected via Hysteria2
  ✓ wireguard    Config valid, endpoint reachable
  ○ dnstt        No dnstt config found in bundle

═══════════════════════════════════════════════════════════════
```

### حالت کلاینت (اتصال از طریق سرور) { #client-mode-connect-through-server }

!!! tip "برای استفادهٔ روزمره، کلاینت MoaV را ترجیح دهید"
    دستور `moav client connect` بیشتر برای این است که سرور را از سمت خود سرور بیازمایید. اگر
    کلاینتی می‌خواهید که واقعاً **با آن کار کنید** (سنجش endpoint‌ها، توزیع بار بین endpoint‌های
    سالم، جابه‌جایی خودکار هنگام خرابی، قواعد مسیریابی و پنل)، آن کلاینت
    **[کلاینت MoaV](client.md)** است؛ پروژه‌ای جدا و تواناتر. حالت کلاینت داخلی
    اینجا عمداً حداقلی است و شاید در آینده فقط به تست محدود شود.

برای اجرای MoaV به شکل کلاینت پروکسی محلی:

```bash
# تشخیص خودکار بهترین پروتکلی که کار می‌کند
moav client connect user1

# اجبار به یک پروتکل مشخص
moav client connect user1 --protocol reality
moav client connect user1 --protocol hysteria2
moav client connect user1 --protocol trojan
moav client connect user1 --protocol wireguard
moav client connect user1 --protocol dnstt
moav client connect user1 --protocol tor
```

**نشانی‌های پروکسی محلی:**

- پروکسی SOCKS5: `127.0.0.1:1080`
- پروکسی HTTP: `127.0.0.1:8080`

این پورت‌ها را در `.env` تنظیم کنید:
```bash
CLIENT_SOCKS_PORT=1080
CLIENT_HTTP_PORT=8080
```

**ترتیب امتحان پروتکل‌ها (حالت خودکار):**

1. Reality (VLESS): در شبکه‌هایی که فعلاً در آن‌ها کار می‌کند بهترین گزینه برای شروع است
2. Hysteria2: سریع، مبتنی بر UDP
3. Trojan: پشتیبان مبتنی بر TLS
4. WireGuard: حالت VPN کامل
5. Tor (Snowflake): از شبکهٔ Tor استفاده می‌کند (سرور لازم ندارد)
6. dnstt: آخرین راه؛ کند است ولی مسدود کردنش سخت است

> **نکته:** Psiphon از طریق کلاینت MoaV در دسترس نیست. به‌جایش از [اپ‌های رسمی Psiphon](https://psiphon.ca/en/download.html) استفاده کنید.

### ساختن ایمیج کلاینت { #building-the-client-image }

ایمیج کلاینت هنگام اجرای `moav test` یا `moav client` خودکار ساخته می‌شود. برای ساختن دستی:

```bash
moav client build
```

### جزئیات فنی { #technical-details }

کانتینر کلاینت این‌ها را دارد:

- **sing-box**: برای Reality، Trojan و Hysteria2
- **wireguard-go**: پیاده‌سازی WireGuard در فضای کاربر (userspace)
- **wstunnel**: تونل WebSocket برای WireGuard
- **dnstt-client**: کلاینت تونل DNS
- **snowflake-client**: ترنسپورت pluggable مربوط به Tor Snowflake
- **tor**: سرویس (daemon) Tor

**قابلیت‌های کانتینر:**

- برای بیشتر پروتکل‌ها بدون حالت privileged اجرا می‌شود
- برای کارکرد کامل WireGuard، گزینهٔ `--cap-add NET_ADMIN` لازم است
- برای کوچک ماندن حجم ایمیج از Alpine Linux استفاده می‌کند

---

## شبکه‌های به‌شدت سانسورشده { #highly-censored-networks }
1. **چند کانفیگ داشته باشید**: Reality، Hysteria2، WireGuard، XDNS و تونل DNS را آماده نگه دارید
2. **اپ‌های کلاینت را از قبل دانلود کنید**: فایل‌های APK، باینری‌های wstunnel و Psiphon را آفلاین نگه دارید
3. **اینترنت همراه را پشتیبان بگذارید**: گاهی کمتر از اینترنت خانگی فیلتر می‌شود
4. **از ساعت‌های اوج پرهیز کنید**: فیلترینگ ممکن است هنگام اعتراض‌ها و رویدادها سنگین‌تر شود
5. **کانفیگ‌ها را سریع عوض کنید**: اگر سرور مسدود شد، سراغ پشتیبان بروید
6. **اگر UDP مسدود است wstunnel را امتحان کنید**: بعضی ISP‌ها UDP را مسدود می‌کنند؛ wstunnel پروتکل WireGuard را داخل TCP/WebSocket می‌برد
7. **پروتکل Reality اغلب بهترین است**: ترافیکش شبیه HTTPS واقعی به سایت‌های پرمخاطب است
8. **ابزار Psiphon را پشتیبان نگه دارید**: سرور نمی‌خواهد و مستقل از MoaV شما کار می‌کند
9. **قابلیت‌های TLS Fragment و MUX را روشن کنید**: بهینه‌سازی‌های سمت کلاینت را در ادامه ببینید

---

## بهینه‌سازی اتصال (Fragment و MUX) { #connection-optimization-fragment-mux }
کانفیگ‌های sing-box که MoaV می‌سازد از قبل تنظیمات بهینهٔ Fragment و MUX را دارند. اگر از اپ‌های دیگر (Hiddify، v2rayNG، NekoBox و…) استفاده می‌کنید یا کانفیگ را با لینک اتصال وارد می‌کنید، می‌توانید این‌ها را دستی روشن کنید تا در شبکه‌های سانسورشده بهتر کار کند.

### TLS Fragment

قابلیت TLS Fragment پیام ClientHello را در TLS به تکه‌های کوچک‌تر می‌شکند تا سامانه‌های DPI (بازرسی عمیق بسته‌ها) سخت‌تر بتوانند SNI (نام سرور در هندشیک) را تشخیص دهند و اتصال را مسدود کنند. این قابلیت **فقط سمت کلاینت** است و هیچ تغییری روی سرور لازم ندارد.

**چه وقت استفاده کنید:** وقتی اتصال‌ها هنگام هندشیک TLS مسدود یا ریست می‌شوند؛ چیزی که در ایران و محیط‌های مشابه رایج است.

**کدام پروتکل‌ها سود می‌برند:**

| پروتکل | Fragment | دلیل |
|----------|----------|-----|
| Reality (VLESS) | بله | هنگام هندشیک TLS، مقدار SNI را از DPI پنهان می‌کند |
| Trojan | بله | همین‌طور؛ مبتنی بر TLS است و Fragment به کارش می‌آید |
| CDN (VLESS+WS) | خیر | اتصال TLS در Cloudflare تمام می‌شود، نه در سرور شما |
| Hysteria2 | خیر | از QUIC/UDP استفاده می‌کند، نه TLS روی TCP |
| WireGuard / AmneziaWG | خیر | مبتنی بر TLS نیست |

#### کانفیگ JSON در sing-box { #sing-box-json-config }

کانفیگ‌هایی که MoaV می‌سازد این را دارند. اگر کانفیگ خودتان را می‌نویسید:

```json
{
  "outbounds": [
    {
      "type": "vless",
      "tls": {
        "enabled": true,
        "server_name": "example.com",
        "record_fragment": true
      }
    }
  ]
}
```

گزینهٔ `record_fragment` (از sing-box 1.12 به بعد) رکوردهای TLS را خودکار تکه می‌کند. از تنظیمات ریزبه‌ریز Xray-core ساده‌تر است و در بیشتر موارد خوب جواب می‌دهد.

#### Hiddify

1. به **Settings** و بعد **Config Options** بروید
2. بخش **TLS Fragment** را پیدا کنید
3. روشنش کنید و این مقدارها را بگذارید:
   - **Size**: `10-100` (بایت در هر تکه)
   - **Sleep**: `10-50` (تأخیر بین تکه‌ها به میلی‌ثانیه)

#### v2rayNG

1. به **Settings** و بعد **TLS/Reality** بروید
2. گزینهٔ **TLS Fragment** را روشن کنید
3. مقدارهای پیشنهادی:
   - **Length**: `50-200`
   - **Interval**: `10-50`
   - **Packets**: `1-3`

#### Shadowrocket

اپ Shadowrocket فعلاً از TLS Fragment پشتیبانی نمی‌کند. اگر در iOS به این قابلیت نیاز دارید از اپ sing-box یا Hiddify استفاده کنید.

### MUX (مالتی‌پلکس) { #mux-multiplexing }

قابلیت MUX چند اتصال را روی یک اتصال TCP سوار می‌کند؛ تعداد هندشیک‌های TLS کم می‌شود و شناسایی الگوی ترافیک از روی اثر انگشت سخت‌تر.

**چه وقت استفاده کنید:** وقتی اتصال زیاد قطع می‌شود یا برقراری اولیه‌اش کند است. برای کم کردن تعداد اتصال‌هایی که به سرور دیده می‌شود هم به کار می‌آید.

**کدام پروتکل‌ها سود می‌برند:**

| پروتکل | MUX | دلیل |
|----------|-----|-----|
| Reality (VLESS) | خیر | با جریان VLESS Vision (`xtls-rprx-vision`) ناسازگار است |
| Trojan | بله | هندشیک‌ها کمتر و اتصال پایدارتر می‌شود |
| CDN (VLESS+WS) | بله | اتصال‌های WebSocket کمتری از CDN رد می‌شود |
| Hysteria2 | خیر | خود QUIC ذاتاً مالتی‌پلکس می‌کند |
| WireGuard / AmneziaWG | خیر | کاربردی ندارد |

> **مهم:** MUX با Reality (VLESS Vision) **سازگار نیست**. روشن کردن MUX روی اتصال Reality آن را از کار می‌اندازد. کانفیگ‌هایی که MoaV می‌سازد این را درست رعایت می‌کنند.

#### کانفیگ JSON در sing-box { #sing-box-json-config_1 }

کانفیگ‌های Trojan و CDN که MoaV می‌سازد این را دارند:

```json
{
  "outbounds": [
    {
      "type": "trojan",
      "multiplex": {
        "enabled": true,
        "protocol": "h2mux",
        "max_connections": 2,
        "padding": true
      }
    }
  ]
}
```

- گزینهٔ `protocol`: مقدار `h2mux` پیشنهاد می‌شود (مالتی‌پلکس HTTP/2)
- گزینهٔ `max_connections`: مقدار `2` تعادل خوبی میان سرعت و پنهان ماندن است
- گزینهٔ `padding`: مقدار `true` پدینگ تصادفی اضافه می‌کند تا الگوی ترافیک پنهان بماند

#### Hiddify

1. به **Settings** و بعد **Config Options** بروید
2. بخش **MUX** را پیدا کنید
3. روشنش کنید و این مقدارها را بگذارید:
   - **Protocol**: `h2mux`
   - **Max Connections**: `2`
   - **Padding**: روشن

#### v2rayNG

1. به **Settings** و بعد **MUX** بروید
2. گزینهٔ **MUX** را روشن کنید
3. مقدار **Concurrency** را `2-4` بگذارید

### خلاصه: برای هر پروتکل چه چیزی را روشن کنید { #summary-what-to-enable-per-protocol }

| پروتکل | Fragment | MUX | توضیح |
|----------|----------|-----|-------|
| Reality (VLESS) | بله | **خیر** | جریان Vision با MUX ناسازگار است |
| Trojan | بله | بله | با هر دو بهترین نتیجه را می‌دهد |
| CDN (VLESS+WS) | خیر | بله | قابلیت Fragment کمکی نمی‌کند (TLS در CDN تمام می‌شود) |
| Hysteria2 | خیر | خیر | خود QUIC هر دو را ذاتاً پوشش می‌دهد |
| WireGuard | خیر | خیر | لایهٔ پروتکل متفاوتی است |
| AmneziaWG | خیر | خیر | مبهم‌سازی خودش را دارد |

> **نکته:** MoaV از نسخهٔ v1.3.7 به بعد این بهینه‌سازی‌ها را خودکار در کانفیگ‌های JSON مربوط به sing-box می‌گذارد. اگر کانفیگ را با لینک اتصال (vless://، trojan://، hy2://) وارد می‌کنید، شاید لازم باشد Fragment و MUX را دستی در تنظیمات اپ روشن کنید.

## اهدای پهنای باند (گردانندگان سرور) { #donating-bandwidth-server-operators }

دو قابلیت Psiphon Conduit و Tor Snowflake مربوط به **سرور**اند، نه چیزی که کاربر
نصب کند: پهنای باند اضافهٔ شما را به کاربران Psiphon و Tor در سراسر جهان اهدا می‌کنند.
بخش [پروتکل‌ها ← Psiphon Conduit / Tor Snowflake](protocols.md#psiphon-conduit) را ببینید
و با `moav start conduit` / `moav start snowflake` روشنشان کنید.

## وقتی وصل نمی‌شود { #when-it-wont-connect }

نشانه‌های سمت کلاینت (اصلاً وصل نشدن، تایم‌اوت در هندشیک TLS، اتصال کند یا پرقطعی، خطای «invalid config») در [عیب‌یابی](TROUBLESHOOTING.md#nothing-connects) آمده‌اند.

### خطای «Connection failed» یا «Timeout» { #connection-failed-or-timeout }

1. اتصال اینترنتتان را بررسی کنید
2. پروتکل دیگری امتحان کنید (Reality → Hysteria2 → Trojan)
3. سرور DNS دیگری امتحان کنید (1.1.1.1 یا 8.8.8.8)
4. اپ را ببندید و دوباره باز کنید

### خطای «TLS handshake failed» { #tls-handshake-failed }

- شاید ISP شما اتصال را مسدود می‌کند
- پروتکل Hysteria2 را امتحان کنید (به‌جای TCP روی UDP کار می‌کند)
- در آخرین قدم، تونل DNS را امتحان کنید

### خطای «Certificate error» { #certificate-error }

- مطمئن شوید تاریخ و ساعت دستگاهتان درست است
- پروتکل Reality را امتحان کنید (از گواهی دامنهٔ شما استفاده نمی‌کند)

### اتصال خیلی کند است { #very-slow-connection }

- پروتکل Hysteria2 را امتحان کنید (برای شبکه‌هایی که افت بسته دارند بهینه شده است)
- ببینید ISP سرعتتان را عمداً کم کرده یا نه
- تونل DNS ذاتاً کند است؛ فقط برای مواقع اضطراری

### هیچ‌چیز کار نمی‌کند { #nothing-works }

- شاید IP سرور مسدود شده باشد
- از گردانندهٔ سرور، سرور یا کانفیگ جدید بخواهید
- شبکهٔ دیگری امتحان کنید (اینترنت همراه به‌جای WiFi)

---
