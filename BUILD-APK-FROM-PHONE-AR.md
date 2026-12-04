# بناء APK من الموبايل باستخدام GitHub Actions

> تنبيه: هذا يبني نسخة تجريبية لا تحتوي على AI أو تحليل شاشة Monkey Hop. النسخة الحالية تختبر ضغطات لمس متكررة فقط.

1. أنشئ حساباً على https://github.com إن لم يكن لديك حساب.
2. من GitHub اختر New repository، وسمّه `AI-Game-Player` واجعله Private أو Public.
3. ارفع محتويات هذا المجلد إلى المستودع (Repository) مع الحفاظ على المجلد `.github/workflows`.
4. افتح تبويب Actions داخل المستودع.
5. اختر `Build Android APK` ثم `Run workflow`.
6. انتظر انتهاء المهمة وظهور علامة نجاح خضراء.
7. افتح تشغيل المهمة (workflow run)، وانزل إلى Artifacts، ثم نزّل `AI-Game-Player-debug-apk`.
8. فك ضغط ملف Artifact؛ ستجد `app-debug.apk`، ثم ثبّته على هاتف Android.

إذا فشل البناء، افتح سجل المهمة (Build debug APK) وانسخ رسالة الخطأ لإصلاحها.
