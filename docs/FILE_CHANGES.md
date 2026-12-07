# FILE_CHANGES v0.17.3 (نسبت به 0.17.2)
- **جدید:** js/effects/particles-legacy.js (رندر قدیمی، دست‌نخورده)، js/ui/ticker.js، css/ticker.css، js/ui/articles.js، css/articles.css، views/articles.view.js، content/ (banners، articles، examples، content.js)، tools/build-content.py، tools/e2e.py، .github/workflows/content-index.yml، docs/CONTENT.md، android/resources/icon-background.png و icon-foreground.png.
- **بازنویسی:** js/effects/particles.js، js/effects/splash.js، js/ui/hero-banner.js، css/hero.css، css/splash.css، views/calc.view.js.
- **ویرایش:** config/app.config.js (نسخه، FP.mode، features، hero3d=false)، config/fox.config.js (loadTimeoutMs)، js/core/boot.js، js/core/router.js، js/core/storage.js، js/core/fp.js، js/effects/menu-cubes.js، js/ui/look.js، js/ui/look-controls.js، views/settings.view.js، index.html، css/theme.css، css/components.css، css/brand.css، css/base.css، css/hero3d.css، lang.fa/en/ar، sw.js، tools/check.py، tools/bundle.py، tools/prepare-www.js، android-apk.yml، zip-import.yml.
- **حذف:** تم روشن (CSS/JS/تنظیمات/کلید ترجمه)، icons/logo-header-fill.png، دکمه‌های قبلی/بعدی بنر، دکمهٔ تم هدر.

---

# FILE_CHANGES v0.17.2 (نسبت به 0.17.1)
## ایجاد
- views/lab.view.js — صفحهٔ Trading Lab
- js/effects/page-fox.js — روباه داخل صفحه (آموزش/ژورنال)
## اصلاح
- views/calc.view.js (حذف المان‌های معامله از خانه) · index.html (اسکریپت‌ها، منو، فونت، theme-color)
- js/core/router.js · js/ui/hero-banner.js · js/pages/settings.js · js/effects/menu-cubes.js · config/fox.config.js
- js/i18n/lang.{fa,en,ar}.js (nav_lab) · css/brand.css · css/menu-effects.css
- icons/icon-192, icon-512, icon-maskable-512, apple-touch-icon, favicon-32/64 · android/resources/icon.png, splash.png
- manifest.webmanifest · android/capacitor.config.json (رنگ پس‌زمینه) · نسخه‌ها (0.17.2)
## حذف
- هیچ‌چیز.

---- تاریخچهٔ 0.17.1 ----
## ایجاد
- css/aurora.css — پس‌زمینهٔ Aurora
- js/effects/particles.js — شبکهٔ ذرات ۳D
- icons/logo-header-fill.png — سیلوئت مشکی (حفره‌های لوگو در تم روشن)
- .github/workflows/zip-import.yml، incoming/README.md — بارگذاری ZIP
- docs/*.md (مستندات این نسخه)
## اصلاح
- index.html (اسکریپت تشخیص app/dev، لایهٔ aurora، لینک css/js)
- config/app.config.js (نسخه، فلگ aurora/particles) · config/fox.config.js (حذف effect-2، reaction)
- css/theme.css (پالت B) · components.css (.btn.gold = آبی) · base.css (main z-index) · brand.css (اندازه/تراز/لوگوی روشن)
- css/hero.css (ارتفاع بنر) · hero3d.css (شیشه‌ای) · splash.css (وب: مخفی) · drawer.css (آیتم‌های تست) · menu-effects.css (slot واکنش)
- js/core/boot.js (initParticles) · js/effects/splash.js (فقط اپ) · js/pages/dev-pages.js (کلیپ واکنش)
- sw.js، android/package.json، README.md، js/i18n/lang.ar.js (نسخه)
- dist/FOXPIPO.single.html و MANIFEST.json (بازتولید با ابزار)
## حذف
- fox/menu/effect-2.mp4 — انیمیشن دوم (به درخواست مالک)؛ در بکاپ 0.17.0 موجود است.
