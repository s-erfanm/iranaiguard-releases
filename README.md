# IranAIGuard

**AI services open only while your VPN is on.** IranAIGuard blocks Claude, ChatGPT, Gemini and others whenever your
address is not one you approved, so a dropped VPN does not show them your real location. Windows 10 and 11. Free, MIT.

## [⬇ Download the latest version](../../releases/latest)

![IranAIGuard](panel.jpg)

## Install

1. On the download page, get the file named `IranAIGuard-Setup-<version>.exe`.
2. Run it and answer **Yes** when Windows asks for permission.
3. If you see "Windows protected your PC": press **More info**, then **Run anyway**.

## Use

1. **Connect your VPN.**
2. Press **Allow this connection**.
3. Done. Protection starts with Windows from now on.

Icon next to the clock: **green** open · **amber** blocked · **red** protection off.

**Updates:** the program tells you; press **Update now**. **Remove:** Windows Settings → Apps → IranAIGuard → Uninstall.

<div dir="rtl">

## فارسی

**سرویس‌های هوش مصنوعی فقط وقتی باز می‌شوند که VPN شما روشن و تأییدشده باشد.** اگر VPN قطع شود، Claude، ChatGPT، Gemini و بقیه بسته می‌شوند تا آدرس واقعی شما را نبینند. برای ویندوز ۱۰ و ۱۱، رایگان.

### [⬇ دانلود آخرین نسخه](../../releases/latest)

**نصب**

۱. از صفحهٔ دانلود، فایل `IranAIGuard-Setup-<version>.exe` را بگیرید.

۲. اجرایش کنید و وقتی ویندوز اجازه خواست **Yes** بزنید.

۳. اگر «Windows protected your PC» دیدید: **More info** و بعد **Run anyway**.

**استفاده**

۱. **VPN را وصل کنید.**

۲. **«اجازه به همین اتصال»** را بزنید.

۳. تمام. از این به بعد محافظت با ویندوز روشن می‌شود.

آیکون کنار ساعت: **سبز** باز · **نارنجی** بسته · **قرمز** محافظت خاموش.

زبان فارسی برنامه: **Settings** ← **Language**.

</div>

## Is the file genuine?

Each release lists the file's SHA-256. Compare it in PowerShell:

```powershell
Get-FileHash .\IranAIGuard-Setup-*.exe
```

From 4.2.3 the file is also signed by the author (`CN=erfan produck.team`, thumbprint
`003CF7B3D8D030EFA47CBAFB6B181B6EA6AC4636`). The certificate is self-made, not from a certificate authority, which is
why Windows still warns.

---

MIT license · erfan | produck.team
