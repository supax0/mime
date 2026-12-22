<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# أنواع وسائط

**أنواع الوسائط لأسماء الملفات**

<img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT">

**العربية** · [English](docs/en/README.md)

</div>

<div dir="rtl">

تجد الحزمة نوع الوسائط، مثل `text/html`، لاسم ملف أو امتداد، لتقديم الملفات ووسم المرفوعات.

## الميزات

- أنواع النصوص والويب والصور والخطوط والصوت والفيديو والأرشيفات
- البحث بالامتداد أو بالمسار كله، دون اعتبار حالة الأحرف
- قيمة افتراضية آمنة، `application/octet-stream`، للملفات المجهولة

## التثبيت

باستعمال [سوباكس](https://github.com/sultan-language/supax)، من دليل المشروع:

<div dir="ltr">

```sh
supax add mime
```

</div>

## الوحدات

| الوحدة | الاسم الإنجليزي | المحتوى |
|---|---|---|
| `أنواع_وسائط` | `mime` | أنواع الوسائط والبحث عنها |

## ملاحظات

- الجواب من الاسم وحده، ولا يفحص محتوى الملف.

## الترخيص

[MIT](LICENSE)

</div>
