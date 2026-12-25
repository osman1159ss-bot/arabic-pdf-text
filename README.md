# arabic-pdf-text

Fix Arabic text that comes out of a PDF backwards. **[Use it in your browser](https://osman1159ss-bot.github.io/pdf/)**

<p dir="rtl">يصلح النص العربي المنسوخ من PDF إذا طلع مقلوب أو بحروف ما يلقاها البحث. <a href="https://osman1159ss-bot.github.io/pdf/">جرّبها في المتصفح</a>.</p>

Turns `ةسردملا يف باتكلا` back into `الكتاب في المدرسة`. Each line is checked on its own, so lines that are already right stay as they are. It also turns joined-letter characters back into normal letters and repairs swapped lam-alef.

One JavaScript file with no dependencies. It works in Node and in browsers.

## In code

```js
const PdfText = require('./pdftext.js');

PdfText.fix('ةسردملا يف باتكلا');       // 'الكتاب في المدرسة'
PdfText.analyze(text);                  // one entry per line: what was decided, and why
```

In a page, load `pdftext.js` with a script tag and use `window.PdfText`.

## On the command line

```sh
pdftotext book.pdf - | node pdftext.js
node pdftext.js --order visual copied.txt
```

## Limits

- A short line on its own, such as one or two words, may not carry enough evidence. It is left as it is and you are told. If it is backwards, use `--order visual`.
- Some programs swap lam and alef inside a word, as in األوالد. When both spellings are real words, such as السالم and السلام, the more common one is chosen or the word is left alone. Check those yourself.
- Check the position of numbers next to English words. Dates keep the order you see in the PDF, so 2024-12-25 may come out as 25-12-2024.
- It can't put back words that the extractor scattered around the line, or word gaps that were lost.
- If you get odd symbols instead of letters, or the PDF is a scan, you need OCR software instead.

## Background

Public reports of this problem:

- https://github.com/mpcabd/python-arabic-reshaper/issues/69
- https://bugs.kde.org/show_bug.cgi?id=457448

## Tests

```sh
npm test
```

## License

[MIT](LICENSE)
