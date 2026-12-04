<div align="center">

<img src="assets/logo.png" alt="Tazamon Logo" width="84" height="84" />

# تزامن — Tazamon

**منسّق اجتماعات الفرق العالمية الذكي — يعمل بدون إنترنت بالكامل وبخصوصية تامة**

[![Version](https://img.shields.io/badge/Version-v1.0.0_Final-EA580C?style=for-the-badge)](https://github.com/dreadPaiertDavincci/Tazamon./releases/tag/v1.0.0)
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

| المعمارية التفصيلية | المعالجات المدعومة | الصيغة | الحجم | التحميل المباشر |
| :--- | :--- | :---: | :---: | :---: |
| **`win-x64`** (64-bit) | معالجات **Intel** و**AMD** القياسية | `Setup.exe` | `44.35 MB` | [![تحميل Windows x64](https://img.shields.io/badge/⬇_تحميل_مباشر-Windows_x64_(Setup.exe)-EA580C?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/dreadPaiertDavincci/Tazamon./releases/download/v1.0.0/Tazamon-1.0.0-win-x64-Setup.exe) |
| **`win-arm64`** (ARM 64-bit) | أجهزة **Snapdragon / Copilot+ PC** | `Setup.exe` | `41.88 MB` | [![تحميل Windows ARM64](https://img.shields.io/badge/⬇_تحميل_مباشر-Windows_ARM64_(Setup.exe)-1D4ED8?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/dreadPaiertDavincci/Tazamon./releases/download/v1.0.0/Tazamon-1.0.0-win-arm64-Setup.exe) |

- **رابط `win-x64` المباشر:** `https://github.com/dreadPaiertDavincci/Tazamon./releases/download/v1.0.0/Tazamon-1.0.0-win-x64-Setup.exe`
- **رابط `win-arm64` المباشر:** `https://github.com/dreadPaiertDavincci/Tazamon./releases/download/v1.0.0/Tazamon-1.0.0-win-arm64-Setup.exe`

---

### 2. نظام macOS (`macOS 12.0 Monterey+`)

| المعمارية التفصيلية | المعالجات المدعومة | الصيغة | الحجم | التحميل المباشر |
| :--- | :--- | :---: | :---: | :---: |
| **`osx-arm64`** (Apple Silicon) | شرائح **M1 / M2 / M3 / M4** | `.dmg` | `~49 MB` | [![تحميل macOS Apple Silicon](https://img.shields.io/badge/⬇_تحميل_مباشر-macOS_Apple_Silicon_(.dmg)-EA580C?style=for-the-badge&logo=apple&logoColor=white)](https://github.com/dreadPaiertDavincci/Tazamon./releases/download/v1.0.0/Tazamon-1.0.0-macos-arm64.dmg) |
| **`osx-x64`** (Intel Mac) | معالجات **Intel 64-bit** | `.dmg` | `~51 MB` | [![تحميل macOS Intel x64](https://img.shields.io/badge/⬇_تحميل_مباشر-macOS_Intel_x64_(.dmg)-1D4ED8?style=for-the-badge&logo=apple&logoColor=white)](https://github.com/dreadPaiertDavincci/Tazamon./releases/download/v1.0.0/Tazamon-1.0.0-macos-x64.dmg) |

- **رابط `osx-arm64` المباشر:** `https://github.com/dreadPaiertDavincci/Tazamon./releases/download/v1.0.0/Tazamon-1.0.0-macos-arm64.dmg`
- **رابط `osx-x64` المباشر:** `https://github.com/dreadPaiertDavincci/Tazamon./releases/download/v1.0.0/Tazamon-1.0.0-macos-x64.dmg`

---

### 3. نظام Linux (`Ubuntu / Debian · .deb`)

| المعمارية التفصيلية | الأجهزة والتوزيعات المدعومة | الصيغة | الحجم | التحميل المباشر |
| :--- | :--- | :---: | :---: | :---: |
| **`linux-amd64`** (x86_64) | أجهزة سطح المكتب والخوادم القياسية | `.deb` | `~47 MB` | [![تحميل Linux amd64](https://img.shields.io/badge/⬇_تحميل_مباشر-Linux_amd64_(.deb)-EA580C?style=for-the-badge&logo=linux&logoColor=white)](https://github.com/dreadPaiertDavincci/Tazamon./releases/download/v1.0.0/Tazamon-1.0.0-linux-amd64.deb) |
| **`linux-arm64`** (AArch64) | أجهزة ARM64 (مثل Raspberry Pi وAsahi/ARM) | `.deb` | `~45 MB` | [![تحميل Linux ARM64](https://img.shields.io/badge/⬇_تحميل_مباشر-Linux_ARM64_(.deb)-1D4ED8?style=for-the-badge&logo=linux&logoColor=white)](https://github.com/dreadPaiertDavincci/Tazamon./releases/download/v1.0.0/Tazamon-1.0.0-linux-arm64.deb) |

- **رابط `linux-amd64` المباشر:** `https://github.com/dreadPaiertDavincci/Tazamon./releases/download/v1.0.0/Tazamon-1.0.0-linux-amd64.deb`
- **رابط `linux-arm64` المباشر:** `https://github.com/dreadPaiertDavincci/Tazamon./releases/download/v1.0.0/Tazamon-1.0.0-linux-arm64.deb`

> **أو تصفّح جميع ملفات الإصدار وبصمات `SHA256SUMS.txt` مباشرة من:** [صفحة الإصدارات الرسمية (Releases v1.0.0)](https://github.com/dreadPaiertDavincci/Tazamon./releases/tag/v1.0.0)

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
- **ذكاء اصطناعي محلي (`SmartSchedulerML`):** يقيّم أوقات التداخل حسب الراحة الحيوية والعدالة الدورية (100% لذروة الدوام).
- **دقة التوقيت الصيفي (DST):** حساب ديناميكي حسب قواعد IANA الرسمية لأي تاريخ مستقبلي.
- **تخزين محلي آمن:** قاعدة بيانات SQLite خاصة على جهازك (`Zero Telemetry` و`100% Offline`).

---

## دليل التثبيت والتشغيل

### Windows
1. حمّل ملف المثبّت (`Setup.exe`) المطابق لمعالج جهازك.
2. شغّل الملف واتبع المعالج (**Next ← Next ← Install**).
3. يُثبّت التطبيق مع اختصار على **سطح المكتب** و**قائمة ابدأ** ومزيل تثبيت رسمي.

### macOS
1. حمّل ملف `.dmg` المطابق لمعالج جهازك (`Apple Silicon` أو `Intel`).
2. افتح ملف `.dmg` واسحب أيقونة **Tazamon** إلى مجلد **Applications**.
> إذا ظهر تنبيه Gatekeeper في المرة الأولى، افتح **System Settings ← Privacy & Security** واختر **Allow Anyway**.

### Linux (Ubuntu / Debian)
```bash
sudo apt install ./Tazamon-1.0.0-linux-amd64.deb
tazamon
```

---

## التحقق الأمني (`SHA-256 Checksums`)

| الملف | البصمة (`SHA-256`) |
| :--- | :--- |
| `Tazamon-1.0.0-win-x64-Setup.exe` | `C8D5B31DFEB6DB1E760BA404A997D2513C21231CCE47802CAF8CFF98F11ADE42` |
| `Tazamon-1.0.0-win-arm64-Setup.exe` | `95FB6FCC7E2200789717ABC2E3FEA8AAC3116EC376A3E23B2C6B4B332E46AABB` |
| `Tazamon-1.0.0-macos-arm64.zip` | `34B77BDCCE17578E49C3420A8625B9D3C641C2E90A5045F59141A13DB3C45C77` |
| `Tazamon-1.0.0-macos-x64.zip` | `D6C71D897314A00A29758A36BFF67854A0C1173D8FB0798734D384740D31E919` |
| `Tazamon-1.0.0-linux-x64.zip` | `9B34E14663A4A74438F089D102FAC13664E32B45AA9E95438A7BDBC1784D3488` |
| `Tazamon-1.0.0-linux-arm64.zip` | `5CDEBE93E895771FFB726EB777214F9C8A7F69AC934755EE1C63D5FF23065BCE` |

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
- **محرك `SmartSchedulerML`:** ترتيب ذكي لأفضل الفترات المشتركة مع مراعاة العدالة الدورية.
- **إعداد أولي سريع:** شاشة ترحيب أنيقة وإعداد سريع في ثوانٍ عند التشغيل الأول.
- **تصدير التقويم والدعوات:** دعم `.ics` وGoogle Calendar وSlack وTeams بنقرة واحدة.
- **بحث ثنائي اللغة:** بحث فوري عن الدول والمدن بالعربية والإنجليزية مع ضبط تلقائي لـ IANA Timezone.

</details>

</div>
