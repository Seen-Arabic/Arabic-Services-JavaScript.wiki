# 💻 الاستخدام

### إزالة التشكيل

```javascript
const { ArabicServices } = require('arabic-services');
console.log(ArabicServices.removeTashkeel('الخَيْلُ وَاللّيْلُ وَالبَيْداءُ تَعرِفُني'));
// Output: 'الخيل والليل والبيداء تعرفني'
```

### إزالة التطويل

```javascript
const { ArabicServices } = require('arabic-services');
console.log(ArabicServices.removeTatweel('كن جميـــلا ترى الوجــود جميـــــلا'));
// Output: 'كن جميلا ترى الوجود جميلا'
```

### التحويل إلى العربية القديمة

```javascript
const { ArabicServices } = require('arabic-services');
console.log(ArabicServices.toOldArabic('الخَيْلُ وَاللّيْلُ وَالبَيْداءُ تَعرِفُني'));
// Output: 'الحىل واللىل والٮىدا ٮعرڡٮى'
```

### التحويل إلى العربية القديمة وتشفير الكلمات المحظورة
[تصفح قائمة الكلمات المحظورة](https://github.com/Seen-Arabic/Arabic-Services-JavaScript/blob/main/src/constants/banned-words.ts)

```javascript
const { ArabicServices } = require('arabic-services');
console.log(ArabicServices.toOldArabicAndTashfeerBannedWords('جيش العدو يقتل الأطفال'));
// Output: 'چـێـݭ !ڵعـݚۉ ی۪ـڨـټل الاطڡال'
```

### التشفير

```javascript
const { ArabicServices } = require('arabic-services');
console.log(ArabicServices.tashfeer('هذا النص مشفر'));
// Output: 'هـۮו اڵـݔص مـݭفـݛ'
```

### تشفير الكلمات المحظورة
[تصفح قائمة الكلمات المحظورة](https://github.com/Seen-Arabic/Arabic-Services-JavaScript/blob/main/src/constants/banned-words.ts)

```javascript
const { ArabicServices } = require('arabic-services');
console.log(ArabicServices.tashfeerBannedWords('جيش العدو يقتل الأطفال'));
// Output: 'چـێـݭ !ڵعـݚۉ ی۪ـڨـټل الأطفال'
```

### الكلمة إلى حروفها

```javascript
const { ArabicServices } = require('arabic-services');
console.log(ArabicServices.wordToLetters('شجرة'));
// Output: شين جيم راء تاء_مربوطة
```

### إزالة اللواحق

```javascript
const { ArabicServices } = require('arabic-services');
console.log(ArabicServices.removeArabicAffixes('المدرسة'));
// Output: مدرس
```