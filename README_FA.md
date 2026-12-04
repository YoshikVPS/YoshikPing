<div align="center">

<img src="https://raw.githubusercontent.com/YoshikVPS/YoshikPing/main/photo_2026-02-07_07-40-29.jpg" width="220" style="border-radius: 20px; box-shadow: 0 10px 30px rgba(0,0,0,0.6);" alt="لوگوی رسمی یوشیک پینگ" />

<br/><br/>

# ⚡️ سامانه یوشیک پینگ نسخه ۵.۰ — Quantum Core

### پایش عمیق ترافیک مرزی، ارزیابی تاخیر و سلامت پروتکل‌های لایه ۴ و ۷ در لبه شبکه
**معماری یکپارچه سرورلس • رانرهای ابری مایکروسافت Azure • بدون وابستگی به فایل خارجی**

[![نسخه پایدار](https://img.shields.io/badge/نسخه-v5.0%20Quantum%20Core-blue?style=for-the-badge&logo=github)](https://github.com/YoshikVPS/YoshikPing/releases/latest)
[![معماری یکپارچه](https://img.shields.io/badge/معماری-تک--فایله%20Inline-success?style=for-the-badge&logo=yaml)](https://github.com/YoshikVPS/YoshikPing)
[![موتور پایتون](https://img.shields.io/badge/موتور-پایتون%203.10-yellow?style=for-the-badge&logo=python)](https://python.org)
[![زیرساخت ابری](https://img.shields.io/badge/ابر-رانرهای%20Azure-0078D4?style=for-the-badge&logo=microsoftazure)](https://github.com/YoshikVPS/YoshikPing/actions)
[![پشتیبانی HTTP/3](https://img.shields.io/badge/HTTP%2F3-پروتکل%20QUIC-8A2BE2?style=for-the-badge&logo=cloudflare)](#-ماتریس-فنی-تحلیل-پروتکل‌ها-و-سوکت‌ها)
[![کانال تلگرام](https://img.shields.io/badge/تلگرام-@YoshikVPS-2CA5E0?style=for-the-badge&logo=telegram)](https://t.me/YoshikVPS)

<br/>

[![فورک سریع](https://img.shields.io/badge/⚡️_فورک_سریع-Fork_Repo-orange?style=for-the-badge&logo=git&logoColor=white)](https://github.com/YoshikVPS/YoshikPing/fork)
[![اجرای پایش در ایشیو](https://img.shields.io/badge/💬_داشبورد_اجرایی-Open_Issue-blueviolet?style=for-the-badge&logo=github)](https://github.com/YoshikVPS/YoshikPing/issues/new)
[![دانلود فایل زیپ سورس](https://img.shields.io/badge/📦_دانلود_سورس-Latest_ZIP-2ea44f?style=for-the-badge&logo=files&logoColor=white)](https://github.com/YoshikVPS/YoshikPing/releases/latest)

<br/>

🌐 **انتخاب زبان:** **[🇬🇧 English Documentation (صفحه اصلی)](README.md)** &nbsp;|&nbsp; **فارسی (فعلی)**

</div>

---

## 🏗 دیاگرام مهندسی جریان داده سامانه (نگارش افقی Quantum Flow)

این دیاگرام ۵ مرحله‌ای، مسیر کامل دریافت دستور شما در ایران تا پایش لبه مرزی توسط سرورهای خارجی مایکروسافت Azure و ارسال به کانال تلگرام را نمایش می‌دهد:

```mermaid
flowchart LR
    subgraph Ingress ["۱. لایه دریافت دستور"]
        direction TB
        A["🧑‍💻 مدیر در ایران<br/><b>کامنت در Issue گیت‌هاب</b>"] -->|"وب‌هوک گیت‌هاب"| B["🛡 اعتبارسنجی سطح دسترسی<br/><b>سکرت‌ها و شناسه کاربری</b>"]
    end

    subgraph CloudRunner ["۲. زیرساخت ابری مایکروسافت Azure"]
        direction TB
        B -->|"اجرای تاییدشده"| C["☁️ رانر اوبونتو Azure<br/><b>مستقر در خارج از کشور</b>"]
        C --> D["⚙️ موتور پایش v5.0 Quantum<br/><b>هسته درون‌خطی پایتون</b>"]
    end

    subgraph Probing ["۳. کاوشگرهای لایه ۴ و ۷"]
        direction TB
        D --> P1["🔌 لایه ۴: TCP<br/><b>هندشیک ۳ مرحله‌ای</b>"]
        D --> P2["⚡️ لایه ۴: UDP<br/><b>پکت تعاملی فعال دیتگرام</b>"]
        D --> P3["🌐 لایه ۷: HTTP/1.1<br/><b>وب ساده و TLS 1.3</b>"]
        D --> P4["🚀 لایه ۷: HTTP/2<br/><b>مذاکره مالتی‌پلکس ALPN</b>"]
        D --> P5["🛡 لایه ۷: HTTP/3<br/><b>هندشیک اولیه پکت QUIC</b>"]
    end

    subgraph Destination ["۴. مقاصد و فایروال لبه مرزی"]
        direction TB
        P1 & P2 & P3 & P4 & P5 -->|"پایش به سمت مرزها"| E["🎯 سرورهای مقصد<br/><b>آی‌پی، CDN و پورت‌ها</b>"]
        E -->|"تحلیل پکت و تاخیر واقعی"| F["📊 تحلیل‌گر داده Quantum<br/><b>محاسبه پایداری و پینگ</b>"]
    end

    subgraph Egress ["۵. خروجی چندکاناله"]
        direction TB
        F --> O1["💬 کامنت همان Issue<br/><b>جدول تحلیلی جامع مارک‌داون</b>"]
        F --> O2["📁 آرشیو دائمی در مخزن<br/><b>پوشه ping/*.txt</b>"]
        F --> O3["📢 ارسال به کانال تلگرام<br/><b>کادر بازشونده + فایل کامل</b>"]
    end

    Ingress --> CloudRunner
    CloudRunner --> Probing
    Probing --> Destination
    Destination --> Egress

    style Ingress fill:#1e1e2e,stroke:#cba6f7,stroke-width:2px,color:#fff
    style CloudRunner fill:#181825,stroke:#89b4fa,stroke-width:2px,color:#fff
    style Probing fill:#11111b,stroke:#f9e2af,stroke-width:2px,color:#fff
    style Destination fill:#181825,stroke:#f38ba8,stroke-width:2px,color:#fff
    style Egress fill:#1e1e2e,stroke:#a6e3a1,stroke-width:2px,color:#fff
```

---

## 🚀 قابلیت‌های برجسته و بنیادین در نسخه ۵.۰

- **معماری یکپارچه تک‌فایله (Single-File Monolithic):** کل موتور پردازشی و محاسباتی شبکه مستقیماً در دل گردش‌کار اکشنز (`.github/workflows/yoshik_ping.yml`) به صورت درون‌خطی قرار دارد و هیچ فایل سرگردان پایتونی در مخزن وجود ندارد.
- **رفع قطعی باگ مثبت کاذب UDP (False-Positive Free):** خطای قدیمی پینگ ۲۲۰۰ میلی‌ثانیه‌ای سوکت برطرف گردید. پکت‌های مسدودشده در فایروال اکنون به طور دقیق به عنوان `TIMEOUT` ثبت می‌شوند نه پایداری ۱۰۰٪.
- **ثبت شفاف زمان‌بندی تهران:** در تمامی خروجی‌ها (تلگرام، کامنت ایشیو و لاگ مخزن) زمان شروع و پایان آزمون کاملاً تفکیک شده است:
  `🟢 زمان شروع: HH:MM:SS | 🔴 زمان پایان: HH:MM:SS (به وقت رسمی تهران)`.
- **سیستم هوشمند مدیریت بافر تلگرام:** جلوگیری کامل از ارور محدودیت ۴۰۹۶ کاراکتر تلگرام با دسته‌بندی تارگت‌ها در تگ `<blockquote expandable>` تا آستانه امن ۳۱۰۰ کاراکتر، برش ایمن تارگت‌های فوق‌سنگین و پیوست خودکار فایل متنی لاگ با متد `sendDocument`.
- **جلوگیری از نشت سوکت در سیستم‌عامل:** بستن قطعی سوکت‌ها در تمامی سناریوهای بروز خطا با ساختار `try ... finally` که مانع پر شدن منابع رانر (`Errno 24: Too many open files`) در پایش‌های ۵۹ دقیقه‌ای مداوم می‌شود.
- **مکانیزم ضدگلوله Push گیت:** پیاده‌سازی حلقه تلاش مجدد ۵ مرحله‌ای همراه با `git pull --rebase` برای رفع هرگونه ارور تداخل یا Race Condition.

---

## 🔬 ماتریس فنی تحلیل پروتکل‌ها و سوکت‌ها

| پروتکل و توکن | لایه شبکه | شیوه راستی‌آزمایی فنی و هندشیک سوکت | وضعیت سالم (UP) | ماهیت خطا و مسدودی (DOWN) |
| :---: | :---: | :--- | :--- | :--- |
| **`tcp`** | **لایه ۴** | هندشیک ۳ مرحله‌ای سیستم‌عامل (`SYN ➔ SYN/ACK ➔ ACK`) با تایمر یکنواخت | برقراری سوکت زیر ۲.۸ ثانیه | بسته بودن پورت / دراپ پکت در فایروال یا تزریق RST |
| **`udp`** | **لایه ۴** | ارسال پکت تعاملی فعال دیتگرام و راستی‌آزمایی پاسخ واقعی (DNS در پورت ۵۳) | دریافت پاسخ دیتگرام بازگشتی | **رفع مثبت کاذب:** عدم پاسخ به عنوان TIMEOUT ثبت می‌شود |
| **`http`** / **`http:h1`** | **لایه ۷** | درخواست وب خام استاندارد با متد GET به همراه هدرهای کلاینت | دریافت پاسخ وب استاندارد با کدهای HTTP | مسیر باز / وب‌سرور غیرفعال یا ریدایرکت‌های مسدود |
| **`https`** / **`https:h1`** | **لایه ۷** | هندشیک کامل TLS 1.3 رمزنگاری‌شده و درخواست متد GET | تایید نشست امن SSL و دریافت کد استاندارد | فیلترینگ SNI، خطای گواهی امنیتی یا تایم‌اوت هندشیک |
| **`https:h2`** | **لایه ۷** | مذاکره مالتی‌پلکسینگ لایه انتقال با پروتکل ALPN روی توکن `h2` | موفقیت‌آمیز بودن مذاکره ALPN امن | عدم پشتیبانی سرور از H2، مسدودی هندشیک یا اختلال صف |
| **`https:h3`** / **`http:h3`** | **لایه ۷** | تزریق باینری پکت اولیه QUIC Initial بر بستر دیتگرام UDP با سایز استاندارد | دریافت ریسپانس معتبر پروتکل QUIC | دراپ ترافیک UDP/H3 در دیواره آتش لبه مرزی کشور |

> **📌 راهنمای تعیین لایه پروتکل:** برای مشخص کردن زیرپروتکل‌ها از علامت دونقطه (`:`) استفاده کنید:
> ```text
> https:h1        -> بررسی لایه TLS + HTTP/1.1
> https:h2        -> بررسی مالتی‌پلکسینگ TLS + HTTP/2 ALPN
> https:h3        -> بررسی پکت‌های رمزنگاری UDP + QUIC Handshake
> https:h1,h2,h3  -> ارزیابی همزمان تمامی لایه‌های مدرن وب روی پورت
> ```

---

## 💬 راهنمای جامع دستورات کامنت (ChatOps)

تمامی عملیات به سادگی از طریق بخش کامنت‌های هر **Issue** در مخزن مدیریت می‌شوند:

### ۱. پایش عمیق ترافیک مرزی (`/ping`)

پایش همزمان تا بیش از ۱۰۰۰ تارگت روی پورت‌ها و پروتکل‌های متنوع:

```text
/ping 1.1.1.1:443(tcp),53(udp) cloudflare.com:443(https:h1,h2,h3) (تایم)-2 @YoshikVPSBOT
```

- **مدت‌زمان پایش پیوسته:** با استفاده از فلگ `(تایم)-<دقیقه>` (مثال: `(تایم)-5` برای ۵ دقیقه پایش مداوم).
- **خروجی خالص آی‌پی‌های سالم:** با افزودن پسوند `-txt` جهت تولید لیست تمیز IP برای اسکریپت‌های جانبی: `(تایم)-1-txt`.
- **انتشار در کانال تلگرام:** با قرار دادن عبارت `@YoshikVPSBOT` در متن دستور.

### ۲. بایگانی هوشمند سورس و ساخت Release (`بایگانی`)

فشرده‌سازی خودکار سورس سامانه و ثبت رسمی Release با جلوگیری از نسخه‌های تکراری:

```text
بایگانی @YoshikVPSBOT
```

### ۳. نگهداری و پاکسازی مخزن

| دستور کامنت | عملکرد سامانه |
| :--- | :--- |
| **`اکشنز-پاک`** | پاکسازی آنی کلیه سوابق و لاگ‌های اجراهای قدیمی در تب Actions جهت سبک‌سازی مخزن. |
| **`پاکسازی`** | ارسال تاییدیه دو مرحله‌ای (پاسخ با «بله» ظرف ۶۰ ثانیه) جهت حذف پوشه لاگ‌های `ping/`. |

---

## ⚙️ راهنمای راه‌اندازی سریع در ۱ دقیقه

1. **فورک کردن مخزن:** روی دکمه **Fork** در بالای سمت راست صفحه کلیک کنید.
2. **فعال‌سازی دسترسی‌های ورک‌فلو:** در مسیر **Settings ➔ Actions ➔ General** بخش **Workflow permissions** گزینه **Read and write permissions** را انتخاب و **Save** کنید.
3. **ثبت متغیرهای محرمانه (Secrets):** در مسیر **Settings ➔ Secrets and variables ➔ Actions** موارد زیر را تعریف نمایید:

   | نام سکرت (Secret) | الزام | کاربرد و توضیحات |
   | :--- | :---: | :--- |
   | `ADMIN_USERNAME` | اختیاری | نام کاربری گیت‌هاب شما جهت جلوگیری از اجرای دستورات توسط کاربران متفرقه. |
   | `TELEGRAM_BOT_TOKEN` | الزامی برای تلگرام | توکن ربات تلگرام دریافت شده از BotFather. |
   | `TELEGRAM_CHANNEL_ID` | الزامی برای تلگرام | آیدی یا شناسه کانال تلگرام همراه با علامت `@` (مثال: `@YoshikVPS`). |

4. **شروع کار:** یک **Issue** جدید باز کرده و دستور پایش دلخواه خود را ارسال کنید.

---

```text
================================================================================
           📡 YOSHIK VPS CLOUD NETWORK TELEMETRY SENTINEL
================================================================================
```

| 👨‍💻 System Architect | 🌐 Organization | 🛡 Core License | ⚡️ Engine Status |
| :---: | :---: | :---: | :---: |
| [**YoshikVPS**](https://github.com/YoshikVPS) | **Yoshik VPS Network Lab** | **MIT Open Source** | **v5.0 Quantum Ready** |
