<div align="center">

<img src="assets/logo.png" alt="Tazamon Logo" width="84" height="84" />

# تزامن — Tazamon

**منسّق اجتماعات الفرق العالمية الذكي — يعمل بدون إنترنت بالكامل وبخصوصية تامة**

[![Version](https://img.shields.io/badge/Version-v1.0.0_Final-EA580C?style=for-the-badge)](https://github.com/dreadPaiertDavincci/Tazamon./tree/main/downloads)
[![.NET 10](https://img.shields.io/badge/.NET-10.0-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)
[![Avalonia UI](https://img.shields.io/badge/Avalonia_UI-12.1-8B44AC?style=for-the-badge)](https://avaloniaui.net/)
[![ML.NET](https://img.shields.io/badge/ML.NET-FastTree-16A34A?style=for-the-badge)](https://dotnet.microsoft.com/apps/machinelearning-ai/ml-dotnet)
[![Platforms](https://img.shields.io/badge/OS-Windows_%7C_macOS_%7C_Linux-18181B?style=for-the-badge)](#تحميل-الحزم-التنفيذية-حسب-النظام-والمعمارية)
[![Offline](https://img.shields.io/badge/Privacy-100%25_Offline_%C2%B7_Zero_Telemetry-0EA5E9?style=for-the-badge)](#المزايا-والمعمارية)

<p>
  <a href="#تحميل-الحزم-التنفيذية-حسب-النظام-والمعمارية">التحميل المباشر</a> •
  <a href="#المزايا-والمعمارية">المزايا والمعمارية</a> •
  <a href="#دليل-التثبيت-والتشغيل">دليل التثبيت</a> •
  <a href="#التحقق-الأمني-sha-256-checksums">بصمات SHA-256</a> •
  <a href="#ملاحظات-الإصدار-v100-final">ملاحظات الإصدار</a>
</p>

<br />

<img src="assets/image.png" alt="واجهة تطبيق تزامن" width="920" />

</div>

---

<div dir="rtl" align="right">

> **ملاحظة:** هذا المستودع العام مخصّص لنشر **الإصدارات الرسمية (Releases)**، ملفات التثبيت، وبصمات الأمان **`SHA-256`** لجميع الأنظمة والمعماريات.

---

## تحميل الحزم التنفيذية حسب النظام والمعمارية

جميع الحزم **مستقلة بالكامل (Self-Contained)** وتضم بيئة تشغيل `.NET 10` ومكتبات `Avalonia` و`SQLite` و`ML.NET` بداخلها — **لا تحتاج لتثبيت أي برامج إضافية**.

### 1. نظام Windows (`Windows 10 / 11`)

| المعمارية | المعالجات المدعومة | الصيغة | التحميل المباشر |
| :--- | :--- | :---: | :---: |
| <code dir="ltr">win-x64</code> | معالجات **Intel** و**AMD** (64-bit) | <code dir="ltr">Setup.exe</code> | [![Download Windows x64](https://img.shields.io/badge/Download-Windows_x64_(.exe)-EA580C?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/dreadPaiertDavincci/Tazamon./raw/main/downloads/Tazamon-1.0.0-win-x64-Setup.exe) |
| <code dir="ltr">win-arm64</code> | أجهزة **Snapdragon / Copilot+ PC** | <code dir="ltr">Setup.exe</code> | [![Download Windows ARM64](https://img.shields.io/badge/Download-Windows_ARM64_(.exe)-1D4ED8?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/dreadPaiertDavincci/Tazamon./raw/main/downloads/Tazamon-1.0.0-win-arm64-Setup.exe) |

### 2. نظام macOS (`macOS 12.0 Monterey+`)

| المعمارية | المعالجات المدعومة | الصيغة | التحميل المباشر |
| :--- | :--- | :---: | :---: |
| <code dir="ltr">osx-arm64</code> | شرائح **Apple Silicon (M1–M4)** | <code dir="ltr">.zip</code> | [![Download macOS ARM64](https://img.shields.io/badge/Download-macOS_Apple_Silicon_(.zip)-EA580C?style=for-the-badge&logo=apple&logoColor=white)](https://github.com/dreadPaiertDavincci/Tazamon./raw/main/downloads/Tazamon-1.0.0-macos-arm64.zip) |
| <code dir="ltr">osx-x64</code> | معالجات **Intel Mac (64-bit)** | <code dir="ltr">.zip</code> | [![Download macOS x64](https://img.shields.io/badge/Download-macOS_Intel_x64_(.zip)-1D4ED8?style=for-the-badge&logo=apple&logoColor=white)](https://github.com/dreadPaiertDavincci/Tazamon./raw/main/downloads/Tazamon-1.0.0-macos-x64.zip) |

### 3. نظام Linux (`Ubuntu / Debian / Fedora / Arch`)

| المعمارية | الأجهزة والتوزيعات المدعومة | الصيغة | التحميل المباشر |
| :--- | :--- | :---: | :---: |
| <code dir="ltr">linux-x64</code> | أجهزة سطح المكتب والخوادم (<code dir="ltr">x86_64</code>) | <code dir="ltr">.zip</code> | [![Download Linux x64](https://img.shields.io/badge/Download-Linux_x64_(.zip)-EA580C?style=for-the-badge&logo=linux&logoColor=white)](https://github.com/dreadPaiertDavincci/Tazamon./raw/main/downloads/Tazamon-1.0.0-linux-x64.zip) |
| <code dir="ltr">linux-arm64</code> | أجهزة **ARM64 / AArch64** | <code dir="ltr">.zip</code> | [![Download Linux ARM64](https://img.shields.io/badge/Download-Linux_ARM64_(.zip)-1D4ED8?style=for-the-badge&logo=linux&logoColor=white)](https://github.com/dreadPaiertDavincci/Tazamon./raw/main/downloads/Tazamon-1.0.0-linux-arm64.zip) |

<details>
<summary>عرض الروابط المباشرة للتحميل عبر سطر الأوامر (Direct URLs)</summary>

```text
Windows x64   : https://github.com/dreadPaiertDavincci/Tazamon./raw/main/downloads/Tazamon-1.0.0-win-x64-Setup.exe
Windows ARM64 : https://github.com/dreadPaiertDavincci/Tazamon./raw/main/downloads/Tazamon-1.0.0-win-arm64-Setup.exe
macOS ARM64   : https://github.com/dreadPaiertDavincci/Tazamon./raw/main/downloads/Tazamon-1.0.0-macos-arm64.zip
macOS Intel   : https://github.com/dreadPaiertDavincci/Tazamon./raw/main/downloads/Tazamon-1.0.0-macos-x64.zip
Linux x64     : https://github.com/dreadPaiertDavincci/Tazamon./raw/main/downloads/Tazamon-1.0.0-linux-x64.zip
Linux ARM64   : https://github.com/dreadPaiertDavincci/Tazamon./raw/main/downloads/Tazamon-1.0.0-linux-arm64.zip
```

</details>

> **مجلد الملفات التنفيذية الكامل:** [downloads/](https://github.com/dreadPaiertDavincci/Tazamon./tree/main/downloads)

---

## المزايا والمعمارية

```mermaid
flowchart LR
    A["أعضاء الفريق والمدن\n(بحث ثنائي اللغة)"] --> B["محرك IANA للتوقيت\n+ درع حماية النوم"]
    B --> C["نموذج SmartSchedulerML\n(FastTree على جهازك)"]
    C --> D["الجدولة والتصدير\n(.ics / Google Calendar / Slack)"]
```

- **شريط زمني مرئي 24 ساعة:** عرض متزامن لأوقات العمل، خارج الدوام، والنوم لجميع أعضاء الفريق على شاشة واحدة.
- **حماية صارمة لأوقات النوم:** يمنع المحرك الحجز أثناء ساعات نوم أي مشارك مع تنبيه فوري باسمه.
- **ذكاء اصطناعي محلي (<code dir="ltr">SmartSchedulerML</code>):** يقيّم أوقات التداخل حسب الراحة الحيوية والعدالة الدورية (100% لذروة الدوام).
- **دقة التوقيت الصيفي (DST):** حساب ديناميكي حسب قواعد IANA الرسمية لأي تاريخ مستقبلي.
- **تخزين محلي آمن:** قاعدة بيانات SQLite خاصة على جهازك (<code dir="ltr">Zero Telemetry</code> و<code dir="ltr">100% Offline</code>).

---

## دليل التثبيت والتشغيل

### Windows
1. حمّل ملف المثبّت (<code dir="ltr">Setup.exe</code>) المطابق لمعالج جهازك.
2. شغّل الملف واتبع المعالج (**Next ← Next ← Install**).
3. يُثبّت التطبيق مع اختصار على **سطح المكتب** و**قائمة ابدأ** ومزيل تثبيت رسمي.

### macOS
```bash
unzip Tazamon-1.0.0-macos-arm64.zip   # أو نسخه x64 لـ Intel
chmod +x Tazamon && ./Tazamon
```
> إذا ظهر تنبيه Gatekeeper في المرة الأولى، افتح **System Settings ← Privacy & Security** واختر **Allow Anyway**.

### Linux
```bash
unzip Tazamon-1.0.0-linux-x64.zip     # أو نسخة arm64
chmod +x Tazamon && ./Tazamon
```

---

## التحقق الأمني (`SHA-256 Checksums`)

تُرفق بصمات <code dir="ltr">SHA-256</code> في ملف [SHA256SUMS.txt](https://github.com/dreadPaiertDavincci/Tazamon./blob/main/downloads/SHA256SUMS.txt) للتحقق من سلامة الملفات بعد التحميل:

<details>
<summary>أوامر فحص البصمات محلياً (Windows / macOS / Linux)</summary>

**Windows (PowerShell):**
```powershell
Get-FileHash .\Tazamon-1.0.0-win-x64-Setup.exe -Algorithm SHA256
```

**Linux / macOS:**
```bash
sha256sum -c SHA256SUMS.txt
# أو على macOS:
shasum -a 256 -c SHA256SUMS.txt
```

</details>

---

## ملاحظات الإصدار (`v1.0.0 Final`)

<details open>
<summary>تفاصيل ما يتضمنه الإصدار الأول النهائي</summary>

- **حماية صارمة لأوقات النوم:** منع الجدولة تلقائياً أثناء ساعات نوم أي عضو مع تنبيه فوري.
- **محرك <code dir="ltr">SmartSchedulerML</code>:** ترتيب ذكي لأفضل الفترات المشتركة مع مراعاة العدالة الدورية.
- **إعداد أولي سريع:** شاشة ترحيب أنيقة وإعداد سريع في ثوانٍ عند التشغيل الأول.
- **تصدير التقويم والدعوات:** دعم <code dir="ltr">.ics</code> وGoogle Calendar وSlack وTeams بنقرة واحدة.
- **بحث ثنائي اللغة:** بحث فوري عن الدول والمدن بالعربية والإنجليزية مع ضبط تلقائي لـ IANA Timezone.

</details>

</div>
