# English 6th Prep 2027 — إنشاء ملف APK عبر GitHub

## ملاحظة مهمة جداً عند الرفع
ارفع **محتويات هذا المجلد مباشرةً** إلى المستودع (ولا تضع مجلداً إضافياً فوقها).
إذا ظهر لك في تبويب **Actions** اسم **Build Android APK** فهذا هو المسار الصحيح لبناء ملف الـ APK (وليس Jekyll).

## خطوات الحصول على ملف APK بسهولة:
1. أنشئ مستودعاً جديداً في GitHub.
2. ارفع كل الملفات والمجلدات الموجودة داخل الحزمة إلى المستودع عبر **Add file -> Upload files**.
3. ادخل إلى تبويب **Actions** في المستودع واختر **Build Android APK** ثم اضغط **Run workflow** (أو انتظر البدء التلقائي بعد الرفع).
4. بعد انتهاء العملية بنجاح (علامة خضراء)، اضغط عليها وانزل إلى **Artifacts** لتحميل ملف الـ APK باسم `English-6th-Prep-2027-APK`.

## أمر إنشاء ملف APK محلياً:
```bash
./gradlew assembleDebug
```

## بناء APK وإصداره (GitHub Actions)
- يوجد workflow جاهز `.github/workflows/build-apk.yml` يبني `app-debug.apk` عند كل push إلى `main` ويرفعه كـ Artifact باسم `English-6th-Prep-2027-APK`.
- التشغيل اليدوي: تبويب Actions ← Build Android APK ← Run workflow.
- البناء محلياً: `./gradlew assembleDebug` (يتطلب JDK 17 وAndroid SDK).
- APK موقّع بإصدار (Release): فعّل أسرار التوقيع في `Settings > Secrets and variables > Actions` بهذه الأسماء: `KEYSTORE_BASE64` (ملف الـ keystore بصيغة base64) و`KEYSTORE_PASSWORD` و`KEY_ALIAS` و`KEY_PASSWORD`. لا تُرفع ملفات `*.jks` أو كلمات المرور إلى المستودع أبداً (مستثناة في `.gitignore`).
- `preview.html` في هذا المستودع نسخة معاينة بملف واحد للاطّلاع دون تثبيت.
