# موقع صرفك

صفحة تعريفية ثابتة لتطبيق صرفك، تُنشر على **Render** كـStatic Site. لا خادم، ولا قاعدة بيانات، ولا لوحة إدارة، ولا سجل أخطاء، ولا ملف APK: التطبيق سيُنشر عبر Google Play، والموقع يعرض «قريباً على Google Play» فقط.

## البنية

كل ما يُنشر موجود داخل `dist/` فقط:

| المسار | الوظيفة |
|---|---|
| `dist/index.html` | صفحة الهبوط |
| `dist/app.js`, `dist/theme.js`, `dist/style.css` | سلوك الصفحة، والمظهر المشترك بين كل الصفحات، والتنسيق |
| `dist/privacy.html`, `dist/terms.html`, `dist/404.html` | الصفحات القانونية وصفحة الخطأ (`legal.css`, `theme.js`) |
| `dist/assets/` | الشعار وخط Tajawal المحلي، وصورة المشاركة `og-image.png` |
| `dist/robots.txt`, `dist/sitemap.xml` | ملفات الزحف والفهرسة |

لا توجد أي مسارات خادم، ولا طلبات إلى `/api/`، ولا قراءة لملفات إصدار: الصفحة تعمل كملفات ثابتة بالكامل.

## النشر على Render

الطريقة الأسرع من لوحة Render:

1. **New → Static Site** واختر المستودع `amar-eisa/sarfk-new-website` والفرع الإنتاجي.
2. **Build Command**: `true` (لا يوجد بناء؛ الملفات جاهزة).
3. **Publish Directory**: `dist`.
4. Auto-Deploy مفعّل: كل push على الفرع ينشر الموقع تلقائياً على `<service>.onrender.com`.

أو عبر Blueprint: الملف `render.yaml` في الجذر يعرّف الخدمة بنفس الإعدادات (Render ← New → Blueprint).

### الدومين

Render ← الخدمة ← Settings ← Custom Domains ← أضف `sarfk.connectsys.cloud`، ثم أضف في منطقة DNS سجل `CNAME` باسم `sarfk` يشير إلى الاسم الذي يعطيه Render. شهادة TLS تُصدر تلقائياً.

إلى أن يُربط الدومين، تشير `canonical` و`og:url` في الصفحات و`robots.txt` و`sitemap.xml` إلى `https://sarfk-new-website.onrender.com`. بعد ربط الدومين استبدل هذا الرابط في الملفات الخمسة كلها.

## تحديث المحتوى

لا لوحة إدارة ولا إصدارات: عدّل الملفات داخل `dist/` ثم:

```bash
git add -A && git commit -m "وصف التغيير" && git push
```

## عند نشر التطبيق على Google Play

استبدل عنصر الشارة `<span class="button primary soon">` (وفي قسم التواصل `<span class="button white soon">`) برابط:

```html
<a class="button primary" href="https://play.google.com/store/apps/details?id=…" target="_blank" rel="noopener">احصل عليه من Google Play</a>
```

## ملاحظات

- لا متغيرات بيئة ولا أسرار في هذا المستودع.
- تطبيق الأندرويد كان يرسل أعطاله إلى `POST /api/app-log`؛ هذا المسار أُزيل، والطلب يعيد 404 ولا يؤثر على التطبيق. أزل الإرسال من التطبيق عند أول تحديث قادم.
- ملفات `_headers` و`_redirects` الخاصة بـNetlify/Cloudflare وملف `netlify.toml` أُزيلت؛ لم يعد للمشروع أي ارتباط بمنصة نشر أخرى.
