<div dir=auto>

<div align=center>
  <a href="https://github.com/Seen-Arabic/Arabic-Services-JavaScript/wiki">
    <img src="https://user-images.githubusercontent.com/48678280/174651387-5b23ab0a-792f-421b-a5bc-73f74e8f36b5.png">
  </a>
</div>

<h1 align=center>خدمات اللغة العربية بلغة جافا سكريبت</h1>

<p align=center>
  مكتبة متنوعة تقدم وظائف مساعدة لمعالجة وتحويل النصوص العربية.
يمكن استخدامها في Node.js والمتصفح.
</p>


## 📋 الميزات

-   **إزالة التشكيل:** إزالة التشكيل من النص العربي.
-   **إزالة التطويل:** إزالة أحرف التطويل غير الضرورية من العبارات العربية.
-   **التحويل إلى العربية القديمة:** تحويل النص العربي إلى الخط العربي القديم.
-   **التحويل إلى العربية القديمة وتشفير الكلمات المحظورة:** تحويل النص العربي إلى الخط العربي القديم واستبدال النصوص العربية المحظورة بأحرف مشابهة بصريًا لأغراض الترميز. (الكلمات المحظورة هي الكلمات التي تعتبر كلمات مسيئة في وسائل التواصل الاجتماعي)
-   **التشفير:** استبدال النص العربي بأحرف مشابهة بصريًا لأغراض الترميز.
-   **تشفير الكلمات المحظورة:** استبدال النصوص العربية المحظورة بأحرف مشابهة بصريًا لأغراض الترميز. (الكلمات المحظورة هي الكلمات التي تعتبر كلمات مسيئة في وسائل التواصل الاجتماعي)
-   **إزالة اللواحق العربية:** إزالة اللواحق المحددة (البادئات واللاحقات) من كلمة عربية إذا بدأت أو انتهت بهذه اللواحق.
-   **الكلمة إلى حروفها:** تحويل الكلمة العربية إلى حروفها المنطوقة.
-   ...والمزيد!

<h3 align=center><a href="https://github.com/Seen-Arabic/Arabic-Services-JavaScript/wiki/Features-Documentation">➡️ شاهد استخدام كل ميزة من المكتبة وطريقة استخدامها في الكود ⬅️</a></h3>

## 🚀 التثبيت

تم تصميم خدمات العربية لتعمل في كل من المتصفح وتطبيقات NodeJS.

### المتصفح

نوفر حزم ESM و UMD للاستخدام في المتصفح. يمكن العثور عليها مع ملفات الإصدار الأخير.

<div dir=ltr>

```html
<script src="arabic-services.umd.js"></script>
<script>
	console.log(ArabicServices.removeTashkeel('الخَيْلُ وَاللّيْلُ وَالبَيْداءُ تَعرِفُني'));
	// Output: 'الخيل والليل والبيداء تعرفني'
</script>
```

</div>

### NodeJS

تم توفير مكتبات CommonJS و ES Module.

<div dir=ltr>

```bash
npm install arabic-services
```

</div>

**CommonJS:**

<div dir=ltr>

```javascript
const { ArabicServices } = require('arabic-services');
console.log(ArabicServices.removeTashkeel('الخَيْلُ وَاللّيْلُ وَالبَيْداءُ تَعرِفُني'));
// Output: 'الخيل والليل والبيداء تعرفني'
```

</div>

**ES Module:**

<div dir=ltr>

```javascript
import { ArabicServices } from 'arabic-services';
console.log(ArabicServices.removeTashkeel('الخَيْلُ وَاللّيْلُ وَالبَيْداءُ تَعرِفُني'));
// Output: 'الخيل والليل والبيداء تعرفني'
```

</div>

## 📜 الرخصة

هذا المشروع مرخص تحت رخصة GPL-3.0. انظر ملف [الرخصة](https://github.com/Seen-Arabic/Arabic-Services-JavaScript/blob/main/LICENSE) لمزيد من التفاصيل.

## 💬 تواصل معنا
إذا كان لديك أي أسئلة أو كنت بحاجة إلى مزيد من المساعدة، فلا تتردد في الاتصال بنا:
-   📩 البريد الإلكتروني: [SeenDevelopment@gmail.com](mailto:SeenDevelopment@gmail.com)
-   🌎 [الموقع الإلكتروني](https://seen-arabic.github.io/)


</div>
