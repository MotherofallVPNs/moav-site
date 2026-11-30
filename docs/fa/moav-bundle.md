# بستهٔ `moav://`

در فایل `subscription.txt` هر بستهٔ کاربر MoaV یک خط **`moav://`** هم هست:
یک URL فشرده که همهٔ پروتکل‌های پروکسی فعال آن کاربر را یکجا در خود دارد
و کنار لینک‌های اتصال معمول هر پروتکل (`vless://`، `trojan://` و…) می‌آید.

خط `moav://` فقط **اضافه می‌شود**: کنار URI‌های قدیمی می‌آید،
نه به‌جای آن‌ها:

- **[کلاینت MoaV](client.md)** این خط را می‌شناسد، آن را دوباره به یک endpoint
  برای هر پروتکل باز می‌کند و موارد تکراری با URI‌های قدیمی را (بر اساس
  پروتکل + نشانی) کنار می‌گذارد؛ پس با وارد کردن اشتراک، هر سرور فقط یک بار می‌آید.
- بقیهٔ کلاینت‌ها scheme ناشناختهٔ `moav://` را نادیده می‌گیرند و از همان URI‌های
  قدیمی استفاده می‌کنند. چیزی خراب نمی‌شود.

## چرا

اشتراک MoaV از N تا URI جدا تشکیل شده که host، UUID، جفت‌کلید Reality
و رمزها را برای هر پروتکل تکرار می‌کنند. قالب `moav://` بخش‌های مشترک را
فقط یک بار می‌آورد؛ در نتیجه بسته خیلی کوچک‌تر می‌شود و برای عوض کردن یک
مقدار مشترک، به‌جای ویرایش تک‌تک URI‌ها فقط یک خط تغییر می‌کند.

## نحوهٔ استفاده

چیزی برای تنظیم کردن نیست. وقتی کاربری را می‌سازید یا دوباره تولید می‌کنید،
سرور خط `moav://` را در `subscription.txt` همان کاربر می‌نویسد (و این خط
خودکار وارد اشتراک base64 هم می‌شود). برای استفاده، اشتراکتان را مثل همیشه
در کلاینت MoaV وارد کنید: متن اشتراک یا URL آن را بچسبانید،
یا فایل `.zip` سرور را در کلاینت بیندازید. بخش
[نصب در صفحهٔ کلاینت MoaV](client.md#install) را ببینید.

## قالب

```text
moav://<uuid>@<server-host>?<shared>&p=<record>&p=<record>…#<label>
```

- **`<uuid>`** (بخش userinfo): همان UUID پروتکل VLESS؛ برای همهٔ رکوردهای `vless-*` به کار می‌رود.
- **`<shared>`**: پارامترهای query ساده که بین چند پروتکل مشترک‌اند و مقدار هر کدام
  percent-encode شده است: `pw`، `pbk`، `sid`، `sni_default`، `fp`، `ss_method`،
  `ss_pw`، `obfs_pw`.
- **`p=<record>`**: برای هر پروتکل فعال یکی، به این شکل: `p=<name>,<port>[,k=v…]`.
  کاماها و `=` داخل رکورد جزو ساختارند؛ مقدارهای داخلی percent-encode می‌شوند.

### رکوردها به تفکیک پروتکل

| پروتکل | رکورد `p=` | کلیدهای مشترکی که استفاده می‌شود |
|---|---|---|
| Reality | `p=reality,443,sni=…,flow=xtls-rprx-vision` | `pbk`, `sid` |
| XHTTP | `p=vless-xhttp,<port>,sni=…,fp=chrome` | `pbk`, `sid` |
| CDN | `p=vless-ws` یا `p=vless-httpupgrade` `,443,host=…,path=…,sni=…,alpn=http/1.1` | ندارد |
| Trojan | `p=trojan,8443` | `pw`, `sni_default` |
| AnyTLS | `p=anytls,<port>` | `pw`, `sni_default` |
| Hysteria2 | `p=hy2,443,obfs=salamander` | `pw`, `sni_default`, `obfs_pw` |
| Shadowsocks-2022 | `p=ss,<port>` | `ss_method`, `ss_pw` |

نوع transport رکورد CDN (`vless-ws` یا `vless-httpupgrade`) از مقدار
`CDN_TRANSPORT` سرور پیروی می‌کند.

## مرجع

مشخصات کامل این قالب در مخزن‌ها آمده است:
[سرور](https://github.com/MotherofallVPNs/moav/blob/main/docs/MOAV_BUNDLE.md)
(تولیدکننده) و
[moav-client](https://github.com/MotherofallVPNs/moav-client/blob/main/docs/MOAV_BUNDLE.md)
(تجزیه‌کننده).
