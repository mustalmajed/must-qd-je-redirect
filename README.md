# must-qd-je-redirect

مستودع صغير وظيفته تحويل `must.qd.je` (بدون www) إلى `https://www.must.qd.je/`، حتى يكون للموقع الشخصي عنوان واحد معتمد.

## كيف يشتغل

- `CNAME`: يربط النطاق `must.qd.je` بـ GitHub Pages.
- `index.html`: يحوّل الزائر لـ `www.must.qd.je` بثلاث طبقات: `<link rel="canonical">` لمحركات البحث، و`<meta http-equiv="refresh">`، وسكربت `location.replace` الذي يحافظ على المسار والـ query والـ hash.
- `404.html`: نفس التحويل لأي مسار غير موجود، حتى ما ينكسر أي رابط قديم.

## الارتباط بالمشاريع

الموقع نفسه (صفحة التعريف الشخصية) في مستودع [must.qd.je](https://github.com/mustalmajed/must.qd.je). هذا المستودع لا يحتوي محتوى، ولا يحتاج تعديل إلا إذا تغيّر النطاق المعتمد.

قرارات المشروع في `docs/decisions.md`.
