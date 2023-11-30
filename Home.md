<div align=center>
	<a href="https://github.com/Seen-Arabic/Arabic-Services-JavaScript/wiki/Home_AR">
		<img  src="https://user-images.githubusercontent.com/48678280/174657158-9bc1a1d3-8d9c-4162-8d5b-71cc5d4c1fc6.png">
	</a>
</div>

<h1 align=center>Welcome to the Arabic Services JavaScript Wiki!</h1>

Arabic Services JavaScript is a versatile library offering utility functions for processing and transforming Arabic text. It is designed to be used in both Node.js and browser environments.


## 📋 Features
Here's a quick overview of what you can do with Arabic Services:

-   **Tashkeel Removal**: Easily remove Tashkeel from Arabic text.
-   **Tatweel Removal**: Remove Tatweel character from Arabic phrases.
-   **Convert To Old Arabic**: Transform Arabic text into old script.
-   **Convert To Old Arabic And Tashfeer Banned Words**: Transform Arabic text into old script and replace Banned Arabic text with visually similar characters for encoding purposes. (Banned words are words that considered as hate speech in social media)
-   **Tashfeer**: Replaces Arabic text with visually similar characters for encoding purposes.
-   **Tashfeer Banned Words**: Replaces Banned Arabic text with visually similar characters for encoding purposes. (Banned words are words that considered as hate speech in social media)
-   **Remove Arabic Affixes**: Removes predefined affixes (prefixes and suffixes) from an Arabic word if it starts or ends with those affixes.
-   **Word To Letters**: Convert Arabic word to its pronounced letters.
- ... and more!



<h3 align=center><a href="https://github.com/Seen-Arabic/Arabic-Services-JavaScript/wiki/Features-Documentation">➡️ Check out the usage and detailed documentation on each feature ⬅️</a></h3>

## 🚀 Getting Started


Arabic-Services was designed to work in both the browser and NodeJS applications.

### Browser

We provide both ESM and UMD bundles for use in the browser.
You can find it with the latest release files.

```html
<script src="arabic-services.umd.js"></script>
<script>
	console.log(ArabicServices.removeTashkeel('الخَيْلُ وَاللّيْلُ وَالبَيْداءُ تَعرِفُني'));
	// Output: 'الخيل والليل والبيداء تعرفني'
</script>
```

### NodeJS

Both CommonJS and ES Module libraries are provided.

```bash
npm install arabic-services
```

**CommonJS:**

```javascript
const { ArabicServices } = require('arabic-services');
console.log(ArabicServices.removeTashkeel('الخَيْلُ وَاللّيْلُ وَالبَيْداءُ تَعرِفُني'));
// Output: 'الخيل والليل والبيداء تعرفني'
```

**ES Module:**

```javascript
import { ArabicServices } from 'arabic-services';
console.log(ArabicServices.removeTashkeel('الخَيْلُ وَاللّيْلُ وَالبَيْداءُ تَعرِفُني'));
// Output: 'الخيل والليل والبيداء تعرفني'
```

## 📜 License

This project is licensed under the GPL-3.0 License. See the [LICENSE](https://github.com/Seen-Arabic/Arabic-Services-JavaScript/blob/main/LICENSE) file for more details.

## 💬 Need Help?

If you have any questions or need further assistance, please don't hesitate to contact us:
-   📩 Email: [SeenDevelopment@gmail.com](mailto:SeenDevelopment@gmail.com)
-   🌎 [Website](https://seen-arabic.github.io/)
