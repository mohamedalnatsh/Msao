# مساو | قالب صفحة هبوط متعددة الأقسام

<div dir="ltr">

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![Font Awesome](https://img.shields.io/badge/Font%20Awesome-528DD7?style=flat-square&logo=fontawesome&logoColor=white) ![Live Demo](https://img.shields.io/badge/Live%20Demo-2F855A?style=flat-square&logo=githubpages&logoColor=white)

</div>

🌐 [English](README.md)

قالب صفحة هبوط طويلة فيها مقالات ومعرض صور ومميزات وخدمات وخطوات عمل وفعاليات وفريق وشهادات وأسعار وإحصاءات وفيديوهات وقسم تواصل.

**[افتح النسخة الحية](https://mohamedalnatsh.github.io/Msao/)**

---

## نظرة عامة

مساو قالب لموقع يحتاج أقساماً كثيرة في صفحة واحدة. لكل قسم مرساته وتنسيقه، فتستطيع الإبقاء على ما تحتاجه وحذف الباقي. الملف `JS/main.js` يضيف عدّادات الإحصاءات المتحركة والعدّاد التنازلي.

## المميزات

- **ثلاثة عشر قسماً**: مقالات، معرض صور، مميزات، خدمات، خطوات العمل، فعاليات، فريق، شهادات، أسعار، مهارات، فيديوهات، إحصاءات، وبانر خصم.
- **عدّادات متحركة** في `JS/main.js` (الدالة `startCount()`) لشريط الإحصاءات.
- **عدّاد تنازلي** مربوط بتاريخ ثابت؛ غيّر التاريخ في `JS/main.js` قبل الاستخدام.
- **خط Cairo** للنصوص العربية، وأيقونات Font Awesome، و`normalize.css` لتوحيد العرض.
- **تخطيط متجاوب** مع رأس ثابت وروابط داخلية سلسة.

## التقنيات المستخدمة

| المجال | التقنيات |
| :--- | :--- |
| البنية | HTML5 |
| التنسيق | CSS3 (`normalize.css` و`Msao.css`) |
| المنطق | JavaScript عادي (`JS/main.js`) |
| الخطوط والأيقونات | Cairo وFont Awesome |
| الاستضافة | GitHub Pages |

## التشغيل والإعداد

لا خطوة بناء ولا مكتبات. استنسخ المستودع:

```bash
git clone https://github.com/mohamedalnatsh/Msao.git
cd Msao
```

افتح `index.html` مباشرة، أو شغّل سيرفراً محلياً:

```bash
python -m http.server 8000
```

ثم افتح <http://localhost:8000>.

## التخصيص

- **الألوان والتخطيط** في `css/Msao.css`، وخط الأيقونات `css/all.min.css`.
- **الأقسام**: كل قسم `<section>` في `index.html` وله مرساة في قائمة الرأس. احذف ما لا تحتاجه واحذف رابط القائمة المقابل.
- **الصور**: استبدل ملفات `images/` مع الحفاظ على الأسماء التي يتوقعها الترميز.
- **العدّاد التنازلي**: اضبط `countDownDate` في `JS/main.js` على تاريخك.
- **العدّادات**: أرقام شريط الإحصاءات تُحرّكها الدالة `startCount()`.

## حل المشاكل

**الأيقونات تظهر مربعات فارغة.** `css/all.min.css` مفقود أو مساره خطأ. كحل بديل، اربط Font Awesome من CDN.

**خط Cairo لا يظهر.** إن كانت `webfonts/` المحلية مفقودة، اربط الخط من Google Fonts.

**العدّاد التنازلي يعرض أصفاراً.** تاريخ الهدف في `JS/main.js` ماضٍ؛ اضبط تاريخاً جديداً.

## هيكل المشروع

```text
Msao/
├── index.html      # كل أقسام الصفحة
├── css/
│   ├── Msao.css
│   ├── normalize.css
│   └── all.min.css # خط الأيقونات
├── JS/
│   └── main.js     # العدّادات والعدّاد التنازلي
├── images/         # المقالات والمعرض وصور الفريق
└── webfonts/
```

## المؤلف

**محمد عبد النبي (النتشة)**، مطوّر واجهات أمامية وبرمجيات.

- GitHub: [@mohamedalnatsh](https://github.com/mohamedalnatsh)
- الموقع الشخصي: [mohamedalnatsh.github.io/portfolio](https://mohamedalnatsh.github.io/portfolio/)
- البريد: [mohamed.alnatsh@gmail.com](mailto:mohamed.alnatsh@gmail.com)

## الترخيص

المستودع لا يحتوي على ملف ترخيص. راجع المؤلف قبل إعادة استخدام الكود.
