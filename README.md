# AeroFuel: APK و iOS

المشروع جاهز لـ Capacitor: نفس ملف الـ HTML يتحول لتطبيق Android وiOS، ويشتغل بدون إنترنت لأن كل شي داخل التطبيق.

## الملفات
- `www/index.html`: تطبيقك الأصلي بدون أي تغيير
- `www/manifest.webmanifest` و `www/sw.js` والأيقونات: للعمل كـ PWA بدون إنترنت
- `capacitor.config.json` و `package.json`: إعدادات التحويل
- `.github/workflows/build-apk.yml`: بناء APK تلقائي على GitHub

## Android (APK)

### الطريقة 1: بدون تثبيت شي (GitHub)
1. ارفع مجلد المشروع كامل على مستودع GitHub جديد
2. روح Actions ثم Build Android APK ثم Run workflow
3. بعد دقائق نزّل `AeroFuel-debug-apk` من قسم Artifacts
4. افتح الـ APK على الجوال وفعّل "التثبيت من مصادر غير معروفة"

### الطريقة 2: على جهازك
المتطلبات: Node 20 وAndroid Studio
```
npm install
npx cap add android
npx cap sync android
npx cap open android
```
ثم في Android Studio: Build ثم Build APK(s).

## iOS
يحتاج Mac مع Xcode وحساب Apple Developer (للتثبيت على جوال حقيقي أو النشر).
```
npm install
npx cap add ios
npx cap sync ios
npx cap open ios
```
ثم في Xcode: اختر Team، وغيّر Bundle Identifier لو لزم، وشغّل على الجهاز.

## بدون Mac أو متجر (حل سريع لـ iOS)
ارفع مجلد `www` على استضافة HTTPS مجانية (GitHub Pages أو Netlify)، افتح الرابط في Safari، ثم Share ثم Add to Home Screen. يشتغل كتطبيق وبدون إنترنت بعد أول فتح.

## ملاحظات
- الـ APK الناتج debug، وللنشر في Google Play تحتاج release موقّع.
- معرّف التطبيق `com.shaker.aerofuel` تقدر تغيّره في `capacitor.config.json` قبل `cap add`.
- التطبيق نفسه يذكر "Not approved for operational use"، تأكد من اعتماده قبل أي استخدام تشغيلي.
