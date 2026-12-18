# تطبيق نقطة البيع (أندرويد + آيفون)

## 1) إعداد Firebase (مجاني، مرة واحدة)
1. ادخل console.firebase.google.com بحساب Google وأنشئ مشروعًا.
2. من Build > **Firestore Database** اضغط Create (وضع Production)، ثم تبويب Rules والصق محتوى `firestore.rules` وانشر.
3. من Build > **Authentication** فعّل **Email/Password**، ثم Add user لكل كاشير: في خانة البريد اكتب **رقم الهاتف متبوعًا بـ @pos.local** (مثال: 07701234567@pos.local)، وكلمة المرور أرقام فقط (6 أرقام أو أكثر). الكاشير يدخل بالتطبيق برقم الهاتف والرمز فقط، ولا يحتاج بريدًا حقيقيًا.
4. من Project settings > Your apps أضف تطبيق **Web** وانسخ الإعدادات داخل `src/firebase-config.js`.

## 2) تجربة على الكمبيوتر
ثبّت Node.js ثم:
    npm install
    npm run dev
افتح العنوان الظاهر وجرّب الدخول والبيع.

## 3) بناء تطبيق أندرويد
    npm run build
    npx cap add android
    npx cap sync
افتح `android/app/src/main/AndroidManifest.xml` وأضف داخل <manifest> قبل <application>:
    <uses-permission android:name="android.permission.CAMERA" />
ثم `npx cap open android` وفي Android Studio: Build > Build APK(s). انسخ ملف APK للموبايلات وثبّته مباشرة (بدون Google Play).

## 4) بناء تطبيق آيفون (يحتاج جهاز Mac و Xcode)
    npx cap add ios
    npx cap sync
افتح `ios/App/App/Info.plist` وأضف المفتاح NSCameraUsageDescription مع نص مثل "نستخدم الكاميرا لمسح الباركود".
ثم `npx cap open ios` وشغّله على الجهاز من Xcode. لتوزيعه على عدة أجهزة بدون App Store استخدم TestFlight (يحتاج حساب Apple Developer بـ 99$ سنويًا).

## ملاحظات
- التطبيق يعمل بدون إنترنت ويزامن عند رجوعه.
- نشره على Google Play اختياري (رسوم 25$ مرة واحدة).
