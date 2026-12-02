# رفع المشروع على Codemagic

## الخطوات (كله على ويندوز، مجاني، من غير Mac ولا Linux)
1. ارفع كل محتويات هذا المجلد على مستودع GitHub.
2. من تبويب **Actions** في المستودع شغّل (Run workflow):
   - `Windows Installer (32 + 64 bit)` ← ملفات ويندوز:
     - `Sahl-ERP-Setup-<version>-x64.exe` و `Sahl-ERP-Setup-<version>-ia32.exe` (مثبّت)
     - `Sahl-ERP-Portable-<version>-x64.exe` و `Sahl-ERP-Portable-<version>-ia32.exe` (بدون تثبيت)
   - `Android APK (Windows runner)` ← ملف `app-release.apk`
   الملفات تنزل من Artifacts أسفل صفحة التشغيل.
3. Codemagic: الخطة المجانية فيها Mac فقط، فـ workflow ويندوز (`windows_x2`) في `codemagic.yaml` يشتغل فقط لو الحساب مدفوع.

## ازاي الموبايل يشتغل؟
برنامج الكمبيوتر فيه خادم مدمج (يحفظ البيانات في ملف). تطبيق الأندرويد بيفتح نفس البرنامج من خلال الواي فاي:
1. شغّل برنامج الويندوز. هتلاقي في عنوان النافذة: `عنوان الموبايل: http://192.168.x.x:43120`.
2. افتح تطبيق الأندرويد واكتب العنوان ده مرة واحدة.
3. أول مرة ويندوز هيسأل عن Firewall → اضغط "السماح" للشبكة الخاصة.

لإيقاف الدخول من الشبكة: افتح `%APPDATA%\ابو عمر لإدارة الأعمال\config.json` وغيّر `"lan"` إلى `false`.

## ملاحظات
- النسخ غير موقّعة، فويندوز ممكن يعرض تحذير SmartScreen (More info → Run anyway).
- APK موقّع بمفتاح debug (مناسب للتثبيت المباشر). للنشر على Google Play محتاج keystore.
