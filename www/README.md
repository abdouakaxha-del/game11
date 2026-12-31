# 🌲 أبطال البرية — حزمة APK (GitHub Actions + Capacitor)

## 📱 بناء الـ APK من الهاتف (بدون حاسوب)
1. أنشئ مستودعاً جديداً على GitHub ثم ارفع محتويات هذا الملف المضغوط إلى جذر المستودع (مجلدات `www/` و`.github/` وملفات `package.json` و`capacitor.config.json`).
2. افتح تبويب **Actions** وانتظر سير العمل "Build APK" (~5–8 دقائق، علامة ✅).
3. حمّل الـ APK من **Releases** (الشريط الجانبي) أو من **Actions ← آخر تشغيل ← Artifacts** باسم `WildHeroes-APK`.
4. ثبّته على الهاتف (فعّل "السماح من مصادر غير معروفة").

## 🧩 نموذج الرامي (GLTF يعمل دون اتصال)
- ضع النموذج في `www/models/archer.glb` (ملف GLB ثنائي مع الحركات). اللعبة تحمّله محلياً — لا تحتاج إنترنت إطلاقاً.
- الحركات تُختار تلقائياً بالاسم: **Idle/Stand** (وقوف)، **Run/Jog/Walk** (جري)، **Shoot/Throw/Attack** (رمي).
- إن لم يوجد الملف، تبقى شخصية اللعبة الأصلية (لا انقطاع).

## 🕹️ التشغيل في المتصفح
افتح `www/index.html` مباشرة، أو فعّل GitHub Pages من مجلد `www`.

## 🛠️ بناء محلي (اختياري)
```
npm install
npx cap add android
npx cap sync
cd android && ./gradlew assembleDebug
```
