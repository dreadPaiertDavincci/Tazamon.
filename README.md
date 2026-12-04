<div dir="rtl" align="right">

# تزامن (Tazamon) — الإصدار 1.0.0

**منسّق اجتماعات الفرق العالمية الذكي — يعمل بدون إنترنت بالكامل (100% Offline) وبخصوصية تامة.**

تطبيق سطح مكتب أصلي مبني بتقنيات **.NET 10** و**Avalonia UI** و**ML.NET**، يساعدك على جدولة اجتماعات فريقك الموزّع عبر مختلف المناطق الزمنية من خلال شريط زمني مرئي على مدار 24 ساعة، مع حماية صارمة لساعات النوم، ونظام عدالة لتوزيع المواعيد خارج الدوام، وترتيب ذكي لأفضل الأوقات على جهازك مباشرة.

> **ملاحظة:** هذا المستودع العام مخصّص لنشر **الإصدارات الرسمية (Releases)** ودليل الاستخدام والتثبيت فقط.

---

## المزايا الرئيسية في الإصدار `v1.0.0`

- **مؤشر زمني مرئي 24 ساعة:** استعراض يوم كل عضو في الفريق مرتبطاً بتوقيتك المحلي في شاشة واحدة مع تحديث لحظي.
- **حماية صارمة لأوقات النوم (Strict Sleep Shield):** يمنع المحرك جدولة أي اجتماع خلال ساعات نوم أي عضو وينبّهك فوراً باسمه.
- **محرك توصيات ذكي على جهازك (`SmartSchedulerML`):** يقيّم أوقات التداخل باستخدام **FastTree ML** بناءً على راحة ساعات العمل والعدالة الدورية (100% لذروة الدوام).
- **دقة التوقيت الصيفي (IANA):** حساب ديناميكي لفروق التوقيت والتوقيت الصيفي والشتوي لأي تاريخ مستقبلي وفق قواعد IANA الرسمية.
- **تصدير بنقرة واحدة:** تصدير ملفات `.ics`، فتح حجز **Google Calendar** مباشرة، أو نسخ ملخص منسق لـ **Slack** و**Microsoft Teams**.
- **خصوصية كاملة (Zero Telemetry):** جميع البيانات محفوظة محلياً في قاعدة بيانات SQLite على جهازك ولا يتم إرسال أي بيانات للخارج.

---

## تحميل الإصدار الرسمي (`v1.0.0`)

جميع الحزم **مستقلة تماماً (Self-Contained)** وتحتوي على بيئة `.NET 10` ولا تتطلب تثبيت أي متطلبات مسبقة.

| النظام | المعمارية | الصيغة | الحجم | رابط التحميل المباشر |
| :--- | :--- | :--- | :---: | :--- |
| **Windows** | `x64` (Intel / AMD) | مثبّت قياسي (`Setup.exe`) | `44.35 MB` | [تحميل Windows x64](https://github.com/dreadPaiertDavincci/Tazamon./releases/download/v1.0.0/Tazamon-1.0.0-win-x64-Setup.exe) |
| **Windows** | `ARM64` (Snapdragon / ARM) | مثبّت قياسي (`Setup.exe`) | `41.88 MB` | [تحميل Windows ARM64](https://github.com/dreadPaiertDavincci/Tazamon./releases/download/v1.0.0/Tazamon-1.0.0-win-arm64-Setup.exe) |
| **macOS** | `Apple Silicon` (`M1–M4 / ARM64`) | حزمة مضغوطة (`.zip`) | `48.96 MB` | [تحميل macOS Apple Silicon](https://github.com/dreadPaiertDavincci/Tazamon./releases/download/v1.0.0/Tazamon-1.0.0-macos-arm64.zip) |
| **macOS** | `Intel` (`x64`) | حزمة مضغوطة (`.zip`) | `50.86 MB` | [تحميل macOS Intel x64](https://github.com/dreadPaiertDavincci/Tazamon./releases/download/v1.0.0/Tazamon-1.0.0-macos-x64.zip) |
| **Linux** | `x64` (`glibc 2.31+`) | حزمة مضغوطة (`.zip`) | `47.37 MB` | [تحميل Linux x64](https://github.com/dreadPaiertDavincci/Tazamon./releases/download/v1.0.0/Tazamon-1.0.0-linux-x64.zip) |
| **Linux** | `ARM64` (`AArch64`) | حزمة مضغوطة (`.zip`) | `45.36 MB` | [تحميل Linux ARM64](https://github.com/dreadPaiertDavincci/Tazamon./releases/download/v1.0.0/Tazamon-1.0.0-linux-arm64.zip) |

---

## طريقة التثبيت والتشغيل

### 1. Windows (10 / 11)
1. حمّل ملف المثبّت المناسب لمعالج جهازك (`x64` أو `ARM64`).
2. شغّل ملف `Setup.exe` واتبع خطوات معالج التثبيت (**Next ← Next ← Install**).
3. سيتم تثبيت التطبيق وإنشاء اختصار على **سطح المكتب** و**قائمة ابدأ** تلقائياً، مع دعم إلغاء التثبيت من إعدادات Windows.

### 2. macOS (12.0 Monterey وما فوق)
1. حمّل نسخة `Apple Silicon` (لمعالجات M1–M4) أو `Intel` (x64).
2. فك ضغط ملف `.zip` ثم افتح الطرفية (**Terminal**) في مجلد التحميل ونفّذ:
   ```bash
   chmod +x Tazamon && ./Tazamon
   ```
   *(في حال ظهور تنبيه Gatekeeper في المرة الأولى: افتح System Settings ← Privacy & Security واضغط Allow Anyway).*

### 3. Linux (Ubuntu / Debian / Fedora / Arch)
1. حمّل الحزمة المناسبة لمعمارية جهازك (`x64` أو `ARM64`).
2. فك الضغط وأعطِ صلاحية التشغيل ثم شغّل التطبيق:
   ```bash
   unzip Tazamon-1.0.0-linux-x64.zip && chmod +x Tazamon && ./Tazamon
   ```

---

## بصمات التحقق الأمني (`SHA-256 Checksums`)

يمكنك التحقق من سلامة الملفات المحمّلة ومطابقتها للأصل عبر بصمات `SHA-256` التالية:

| الملف | البصمة (`SHA-256`) |
| :--- | :--- |
| `Tazamon-1.0.0-win-x64-Setup.exe` | `C8D5B31DFEB6DB1E760BA404A997D2513C21231CCE47802CAF8CFF98F11ADE42` |
| `Tazamon-1.0.0-win-arm64-Setup.exe` | `95FB6FCC7E2200789717ABC2E3FEA8AAC3116EC376A3E23B2C6B4B332E46AABB` |
| `Tazamon-1.0.0-macos-arm64.zip` | `34B77BDCCE17578E49C3420A8625B9D3C641C2E90A5045F59141A13DB3C45C77` |
| `Tazamon-1.0.0-macos-x64.zip` | `D6C71D897314A00A29758A36BFF67854A0C1173D8FB0798734D384740D31E919` |
| `Tazamon-1.0.0-linux-x64.zip` | `9B34E14663A4A74438F089D102FAC13664E32B45AA9E95438A7BDBC1784D3488` |
| `Tazamon-1.0.0-linux-arm64.zip` | `5CDEBE93E895771FFB726EB777214F9C8A7F69AC934755EE1C63D5FF23065BCE` |

---

## ملاحظات الإصدار (`v1.0.0 Final`)

- **حماية صارمة لأوقات النوم:** منع الجدولة تلقائياً أثناء ساعات نوم أي عضو مع تنبيه فوري.
- **محرك `SmartSchedulerML`:** ترتيب ذكي لأفضل الفترات المشتركة مع مراعاة العدالة الدورية.
- **إعداد أولي سريع:** شاشة ترحيب أنيقة وإعداد سريع في ثوانٍ لضبط مدينتك ومنطقتك الزمنية عند التشغيل الأول.
- **تصدير التقويم والدعوات:** دعم `.ics` وGoogle Calendar وSlack وTeams بنقرة واحدة.
- **بحث ثنائي اللغة:** بحث فوري عن الدول والمدن بالعربية والإنجليزية مع ضبط تلقائي لـ IANA Timezone.

</div>
