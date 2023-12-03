# 💻 Usage

### Tashkeel Removal

```javascript
const { ArabicServices } = require('arabic-services');
console.log(ArabicServices.removeTashkeel('الخَيْلُ وَاللّيْلُ وَالبَيْداءُ تَعرِفُني'));
// Output: 'الخيل والليل والبيداء تعرفني'
```

### Tatweel Removal

```javascript
const { ArabicServices } = require('arabic-services');
console.log(ArabicServices.removeTatweel('كن جميـــلا ترى الوجــود جميـــــلا'));
// Output: 'كن جميلا ترى الوجود جميلا'
```

### Convert To Old Arabic

```javascript
const { ArabicServices } = require('arabic-services');
console.log(ArabicServices.toOldArabic('الخَيْلُ وَاللّيْلُ وَالبَيْداءُ تَعرِفُني'));
// Output: 'الحىل واللىل والٮىدا ٮعرڡٮى'
```

### Convert To Old Arabic And Tashfeer Banned Words
[checkout our banned words list](https://github.com/Seen-Arabic/Arabic-Services-JavaScript/blob/main/src/constants/banned-words.ts)

```javascript
const { ArabicServices } = require('arabic-services');
console.log(ArabicServices.toOldArabicAndTashfeerBannedWords('جيش العدو يقتل الأطفال'));
// Output: 'چـێـݭ !ڵعـݚۉ ی۪ـڨـټل الاطڡال'
```

### Tashfeer

```javascript
const { ArabicServices } = require('arabic-services');
console.log(ArabicServices.tashfeer('هذا النص مشفر'));
// Output: 'هـۮו اڵـݔص مـݭفـݛ'
```

### Tashfeer Banned Words

[checkout our banned words list](https://github.com/Seen-Arabic/Arabic-Services-JavaScript/blob/main/src/constants/banned-words.ts)

```javascript
const { ArabicServices } = require('arabic-services');
console.log(ArabicServices.tashfeerBannedWords('جيش العدو يقتل الأطفال'));
// Output: 'چـێـݭ !ڵعـݚۉ ی۪ـڨـټل الأطفال'
```

### Word To Letters

```javascript
const { ArabicServices } = require('arabic-services');
console.log(ArabicServices.wordToLetters('شجرة'));
// Output: شين جيم راء تاء_مربوطة
```

### Remove Arabic Affixes

```javascript
const { ArabicServices } = require('arabic-services');
console.log(ArabicServices.removeArabicAffixes('المدرسة'));
// Output: مدرس
```