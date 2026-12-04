<div align="center">

<img src="https://raw.githubusercontent.com/YoshikVPS/YoshikPing/main/photo_2026-02-07_07-40-29.jpg" width="220" style="border-radius: 20px; box-shadow: 0 10px 30px rgba(0,0,0,0.6);" alt="لوگوی رسمی یوشیک پینگ" />

<br/><br/>

# ⚡️ سامانه یوشیک پینگ نسخه ۵.۰ — Quantum Core

### پایش عمیق ترافیک مرزی، ارزیابی تاخیر و سلامت پروتکل‌های لایه ۴ و ۷ در لبه شبکه
**معماری یکپارچه سرورلس • رانرهای ابری مایکروسافت Azure • بدون فایل خارجی**

[![English Docs](https://img.shields.io/badge/Language-English%20Documentation-blue?style=for-the-badge&logo=github)](README.md)
[![Telegram Channel](https://img.shields.io/badge/کانال_تلگرام-@YoshikVPS-2CA5E0?style=for-the-badge&logo=telegram)](https://t.me/YoshikVPS)

<br/>

🌐 **تغییر زبان:** **[🇬🇧 مشاهده مستندات به زبان انگلیسی (صفحه اصلی)](README.md)** &nbsp;|&nbsp; **فارسی (فعلی)**

</div>

---

## 🏗 دیاگرام مهندسی جریان داده سامانه (از چپ به راست)

این دیاگرام ۵ مرحله‌ای، مسیر کامل دریافت دستور شما در ایران تا پایش لبه مرزی توسط سرورهای خارجی و ارسال به کانال تلگرام را نمایش می‌دهد:

```mermaid
flowchart LR
    subgraph Ingress ["۱. لایه دریافت دستور"]
        direction TB
        A["🧑‍💻 شما در ایران<br/><b>کامنت در Issue گیت‌هاب</b>"] -->|"وب‌هوک گیت‌هاب"| B["🛡 اعتبارسنجی مدیر<br/><b>بررسی ADMIN_USERNAME</b>"]
    end

    subgraph CloudRunner ["۲. زیرساخت ابری Azure"]
        direction TB
        B -->|"تأیید دسترسی"| C["☁️ رانر ابری مایکروسافت<br/><b>مستقر در خارج از کشور</b>"]
        C --> D["⚙️ موتور پایش v5.0<br/><b>اجرای اسکریپت درون‌خطی</b>"]
    end

    subgraph Probing ["۳. کاوشگرهای لایه ۴ و ۷"]
        direction TB
        D --> P1["🔌 لایه ۴: TCP<br/><b>هندشیک ۳ مرحله‌ای</b>"]
        D --> P2["⚡️ لایه ۴: UDP<br/><b>پکت تعاملی فعال</b>"]
        D --> P3["🌐 لایه ۷: HTTP/1.1<br/><b>وب ساده و SSL</b>"]
        D --> P4["🚀 لایه ۷: HTTP/2<br/><b>مذاکره ALPN</b>"]
        D --> P5["🛡 لایه ۷: HTTP/3<br/><b>پکت اولیه QUIC</b>"]
    end

    subgraph Destination ["۴. مقاصد و فایروال مرزی"]
        direction TB
        P1 & P2 & P3 & P4 & P5 -->|"پایش به سمت مرز"| E["🎯 سرورهای مقصد<br/><b>آی‌پی، دامنه و پورت‌ها</b>"]
        E -->|"تحلیل پکت و تاخیر"| F["📊 تحلیل‌گر داده Quantum<br/><b>محاسبه پایداری و پینگ</b>"]
    end

    subgraph Egress ["۵. اطلاع‌رسانی چندگانه"]
        direction TB
        F --> O1["💬 کامنت همان Issue<br/><b>جدول تحلیلی کامل</b>"]
        F --> O2["📁 آرشیو در مخزن<br/><b>پوشه ping/*.txt</b>"]
        F --> O3["📢 کانال تلگرام<br/><b>کوت بازشونده + فایل لاگ</b>"]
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

## 🚀 قابلیت‌های برجسته در نسخه ۵.۰

1. **معماری یکپارچه تک‌فایله (Single-File):** فایل پایتون جداگانه کاملاً حذف شده و کل موتور درون گردش‌کار اکشنز قرار دارد.
2. **رفع قطعی باگ مثبت کاذب UDP:** پکت‌های دراپ‌شده در فایروال دیگر به اشتباه پینگ ۲۲۰۰ میلی‌ثانیه‌ای ثبت نمی‌کنند و به درستی `TIMEOUT` اعلام می‌شوند.
3. **شفافیت زمان‌بندی تهران:** در تلگرام و لاگ‌ها، زمان شروع و پایان به طور مجزا ثبت می‌شود:  
   `🟢 زمان شروع: 14:10:00 | 🔴 زمان پایان: 14:20:00 (به وقت رسمی تهران)`
4. **مدیریت هوشمند تلگرام:** قرارگیری در کادر بازشونده و ارسال خودکار فایل `.txt` در گزارش‌های طولانی.
5. **جلوگیری از نشت سوکت:** ساختار `try ... finally` مانع از پر شدن منابع رانر در پایش‌های سنگین می‌شود.

---

## 💬 راهنمای دستورات در Issues (ChatOps)

- **پایش عمیق شبکه:**
  ```text
  /ping 1.1.1.1:443(tcp),53(udp) cloudflare.com:443(https:h1,h2,h3) (تایم)-2 @YoshikVPSBOT
  ```
- **بایگانی و ساخت Release جدید:**
  ```text
  بایگانی @YoshikVPSBOT
  ```
- **پاکسازی تاریخچه تب Actions:**
  ```text
  اکشنز-پاک
  ```
- **حذف دو مرحله‌ای لاگ‌های ذخیره‌شده:**
  ```text
  پاکسازی
  ```

---

## ⚙️ راه‌اندازی سریع در ۳ مرحله

1. مخزن را **Fork** کنید.
2. در مسیر **Settings ➔ Actions ➔ General** دسترسی **Read and write permissions** را فعال و ذخیره کنید.
3. در مسیر **Settings ➔ Secrets and variables ➔ Actions** مقادیر `ADMIN_USERNAME`، `TELEGRAM_BOT_TOKEN` و `TELEGRAM_CHANNEL_ID` را وارد کنید.
