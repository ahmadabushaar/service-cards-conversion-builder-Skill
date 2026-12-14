---
name: click-system-cards
description: |
  بناء كروت خدمات احترافية بنظام الكليك (Click System) لمواقع شركات الكهرباء والطاقة الشمسية والحرف.
  يبحث عن المنافسين، يحلل ما يعرضونه، يبني محتوى الكرت الكامل (شرح الخدمة، ماذا تحصل،
  المتطلبات، الخطوات، التوقيت، FAQ، CTA)، ثم يخرج HTML component جاهز + JSON data.
  استخدم هذه الماهرة دائماً عند أي طلب لـ: "ابني كرت لخدمة X"، "كليك سستم"،
  "service cards"، "service page"، "Leistungskarten"، "اعرض خدمة X على الموقع"،
  "اكتب محتوى صفحة الخدمات"، "وضّح للعميل ما هي الخدمة"، أو أي طلب
  لعرض خدمة واحدة أو أكثر بطريقة منظمة على الموقع.
---

# Click System Cards

كل خدمة = كرت كامل يفهمه العميل من أول نظرة ويدفعه للتواصل.

---

## الأساس العلمي (مختصر)

هذا السكل مبني على ثلاثة علوم مجمّعة:
- **CRO** (Conversion Rate Optimization): نص الـ CTA + Microcopy + ترتيب المعلومات
- **UI Card Design Patterns**: كرت = وحدة مستقلة تقلل cognitive load
- **Service Page Architecture for Trades**: بنية صفحات الحرف (FAQ + Ablauf + Voraussetzungen)

النتيجة الإحصائية: close rate على leads من موقع خاص = 30-50% مقابل 10-15% من منصات خارجية.

---

## الخطوات (نفّذها بالترتيب)

### الخطوة 1 — استيعاب الطلب

اجمع هذه المعلومات من السياق أو اسأل:

| المعلومة | مصدرها |
|----------|---------|
| اسم الخدمة | من الطلب |
| الجمهور (Privat / Gewerbe) | من السياق أو اسأل |
| أي تفاصيل تقنية خاصة | من الطلب أو `example-services-brief.md` |
| رقم WhatsApp للـ CTA | من سياق المشروع أو اسأل |

**إذا كان السياق واضحاً → تابع مباشرة. قاعدة: سؤال واحد فقط عند نقص حقيقي.**

---

### الخطوة 2 — بحث المنافسين

**اقرأ أولاً:** `references/example-services-brief.md` للمعلومات التقنية.

ثم ابحث:
```
web_search: "[اسم الخدمة] Elektriker Ruhrgebiet service page 2024 2025"
web_search: "[اسم الخدمة] Ablauf Voraussetzungen Elektriker wie funktioniert"
```

**ما تبحث عنه تحديداً:**
- كيف يشرح المنافسون الخدمة للعميل العادي
- أي متطلبات يذكرون
- كيف يصيغون الـ FAQ
- ما إشارات الأسعار التي يستخدمون
- ما CTAs يستخدمون

**مصادر ممتازة للفحص المباشر:**
- zarske-elektro.de / eprofi.at / henke-solar.de

**الحد الأدنى:** بحثان + فحص صفحة واحدة — لا تكتب بدون بحث.

---

### الخطوة 3 — بناء محتوى الكرت

**اقرأ:** `references/card-anatomy.md` للهيكل الكامل مع الأمثلة.

اكتب كل قسم بالترتيب:

```
1. Header      → الاسم + الأيقونة + tagline (≤8 كلمات، فائدة + طمأنة)
2. Hook        → جملتان: موقف العميل + وعد الحل الكامل
3. Was ist das → 2-3 جمل بلغة بسيطة، مصطلح تقني واحد مع شرح
4. Was bekommst du → 5-8 بنود بـ ✓، فعل + شيء ملموس
5. Voraussetzungen → 3-6 بنود، دائماً "prüfen wir vor Ort"
6. Ablauf → 4-7 خطوات، أولها "Anfragen"، آخرها "Übergabe"
7. Dauer + Preis → مدة واضحة + إشارة سعر (لا تخترع أرقاماً)
8. Trust Signals → 2-4 عناصر موثوقية
9. FAQ → 3-5 أسئلة تقتل الاعتراضات الحقيقية
10. CTA → فعل + فائدة + microcopy أسفله
```

**قواعد الكتابة الإلزامية:**
- Sie-Form دائماً
- لا مدح فارغ ("Qualitätsarbeit") — استبدله بحقيقة قابلة للقياس
- الـ Hook لا يبدأ بـ "Wir" — يبدأ بموقف العميل
- "Kostenlose Vor-Ort-Besichtigung" هي أول بند في كل قائمة خدمات
- اذكر "Westnetz" بالاسم في Wallbox + PV في منطقة Ruhrgebiet
- CTA مزدوج: أحدهما بعد "Was bekommen Sie" والثاني في النهاية

---

### الخطوة 4 — توليد HTML Component

**اقرأ:** `references/html-output-guide.md` للمواصفات الكاملة والـ CSS.

أنتج:
1. **HTML component** كامل مع CSS inline أو داخل `<style>` tag
2. **JSON object** على الـ Schema الموضح

**مواصفات HTML الإلزامية:**
- CSS variables من `--vs-*`
- CTA رئيسي: WhatsApp link مع prefilled text
- `<details>/<summary>` للـ FAQ (بدون JavaScript)
- Mobile-first: أزرار ≥44px height
- Semantic HTML: `<section>`, `<h2>`, `<h3>`, `<ul>`

---

### الخطوة 5 — مراجعة الجودة

**المحتوى:**
- [ ] العنوان يفهمه شخص لا يعرف الكهرباء
- [ ] كل بند في "Was bekommen Sie" ملموس وقابل للقياس
- [ ] المتطلبات واقعية ومحددة
- [ ] الخطوات تبدأ بـ "Anfragen" وتنتهي بـ "Übergabe"
- [ ] FAQ يجيب على الاعتراضات الحقيقية
- [ ] لا أرقام أسعار مخترعة

**HTML:**
- [ ] CSS variables مستخدمة
- [ ] CTA مزدوج موجود
- [ ] WhatsApp link بـ prefilled text
- [ ] FAQ يعمل بـ `<details>/<summary>`
- [ ] Responsive على الموبايل

---

## سياق المشروع (عبّيه قبل الشغل)

```
الشركة:        [اسم الشركة] ([domain.de])
المنطقة:       [المدينة + الرمز البريدي + نصف القطر]
Netzbetreiber: [مشغّل الشبكة بالمنطقة]
القطاعان:      Privatkunde + Gewerbekunde (منفصلان)
الخدمات:       [مثلاً: PV-Anlage، Wallbox، Elektroinstallation، Notdienst]
CTA:           WhatsApp أولاً، ثم Kontaktformular
النبرة:        Sie-Form، مباشر، بدون تهريج تسويقي
```

إذا هالمعلومات مو موجودة بالمحادثة أو بذاكرة المشروع، اسأل المستخدم عنها مرة وحدة.

---

## مراجع السكل

| الملف | متى تقرأه |
|-------|-----------|
| `references/card-anatomy.md` | قبل كتابة المحتوى — هيكل كامل مع أمثلة |
| `references/html-output-guide.md` | قبل توليد HTML — مواصفات + CSS + JSON schema |
| `references/example-services-brief.md` | للمعلومات التقنية والأسعار لكل خدمة |
