# گزارش تست — 0.17.3 (Patch)

## ابزار: `python3 tools/e2e.py` — Chromium headless (390×800، موبایل) — نتیجه: **59/59 موفق**
| | تست |
|---|---|
| ✅ | tools/check.py |
| ✅ | boot: no JS errors, version 0.17.3 |
| ✅ | all modules registered (no red banner) |
| ✅ | formula tests (previous 29) |
| ✅ | all 12 pages open without JS error |
| ✅ | trade forms only in Lab, none on home |
| ✅ | Lab calculation produces output |
| ✅ | menu cubes built (Lab + Journal + 5 dev pages, doubled) |
| ✅ | dev menu items visible with ?dev |
| ✅ | dev menu items hidden without ?dev |
| ✅ | web: no splash |
| ✅ | light theme removed (no switch, no data-theme, no css rule) |
| ✅ | old saved theme=light is ignored (stays dark) |
| ✅ | ticker shows XAU/USD + BTC (mocked live sources) with green dots |
| ✅ | ticker is the topmost thin bar |
| ✅ | ticker free message area works |
| ✅ | ticker with failing sources: shows dash + red dot, no crash |
| ✅ | 3D scene removed by default (no stage3d, flag hero3d kept = false) |
| ✅ | ?fx=old: legacy particles + 3D scene + hero blur back |
| ✅ | new mode: no backdrop-filter on hero |
| ✅ | particles ramp up gradually at start (not all at once) |
| ✅ | strong device stays on quality level 0, no changes |
| ✅ | lines per frame stay under the level-0 cap while touching |
| ✅ | particle canvas ignores clicks, no JS errors |
| ✅ | forced quality level 1: fewer particles, lines under cap |
| ✅ | forced quality level 2: fewer particles, lines under cap |
| ✅ | forced quality level 3: fewer particles, lines under cap |
| ✅ | auto quality steps down when frames are slow (20x CPU slowdown) |
| ✅ | hysteresis: no step-up right after recovery (needs a long calm period) |
| ✅ | ?dev&fps30=1: particles draw ~30 fps (screen runs 60) |
| ✅ | fps30 is ignored without ?dev (not default) |
| ✅ | banners: 3 slides from content/, no prev/next buttons, scroll-snap |
| ✅ | banner button: gradient + blue and red halo |
| ✅ | mouse wheel moves to next banner, dots follow |
| ✅ | wheel back goes to previous banner |
| ✅ | scroll / swipe position is followed by dots |
| ✅ | banner 3 button opens the journal |
| ✅ | banner 1 button opens Trading Lab |
| ✅ | build-content.py adds new banner + article |
| ✅ | new banner appears with default button «ورود به سشن» |
| ✅ | session banner button opens the sessions page |
| ✅ | new article becomes the latest; the Bitcoin article moves to the archive |
| ✅ | article reader renders heading + bullets |
| ✅ | home: shipped featured article = «ریزش بیت‌کوین و دلایل آن», archive section present |
| ✅ | article opens: image, headings, bullets, back button |
| ✅ | article back button returns home |
| ✅ | language en: banners + articles re-render |
| ✅ | language ar: banners + articles re-render |
| ✅ | logo + PIPO centred and close at 360px |
| ✅ | logo + PIPO centred and close at 390px |
| ✅ | logo + PIPO centred and close at 430px |
| ✅ | logo + PIPO centred and close at 768px |
| ✅ | app: splash shows poster on black first, heavy work waits |
| ✅ | app: clip starts only after it is fully loaded |
| ✅ | app: after the splash, particles + cubes + ticker start |
| ✅ | app: unreachable video -> app is not stuck, enters directly |
| ✅ | app: very slow video -> falls back after ~8 s and enters the app |
| ✅ | single file under file://: boots, banners + article image inlined, no JS error |
| ✅ | install icons + manifest + capacitor background = site background #0A0E1A |

تست‌های قبلی (0.17.2) که دوباره اجرا شدند و موفق بودند: check.py، ۲۹ تست فرمول، باز شدن همهٔ صفحه‌ها بدون خطای JS، فرم‌ها فقط در Lab Trading و خروجی محاسبه، منو/مکعب Lab Trading، منوی تست فقط با `?dev`، وب بدون اسپلش و اپ (شبیه‌سازی Capacitor) با اسپلش، فایل تکی با `file://`، آیکن‌ها.

## سنجش نسبی عملکرد (Chromium headless نرم‌افزاری، بدون GPU — نه گوشی واقعی)
شرایط: ۶ ثانیه اندازه‌گیری بعد از ۷ ثانیه گرم‌شدن، پروفایل «دستگاه قوی». fps = فریم‌های rAF در ثانیه.
| رندر | CPU عادی | CPU کند ۴× |
|---|---|---|
| 0.17.2 (`?fx=old`) | 6.5 fps | 1.4 fps |
| 0.17.3 سطح ۰ (همان ظاهر) | 43.7 fps | 7.4 fps |
| 0.17.3 سطح ۱ | 52.7 fps | 9.9 fps |
| 0.17.3 سطح ۲ | 60.1 fps | 30.8 fps |
| 0.17.3 سطح ۳ | 60.0 fps | 44.2 fps |
نکته: اعداد مطلق روی گوشی فرق دارند (رسترایز GPU)؛ فقط **نسبت** قدیم/جدید معنی دارد. خط‌ها در سطح ۰ زیر سقف می‌مانند (بی‌کاری ≈1050 از 1100).

## هنوز آزمایش نشده (نیاز به دستگاه واقعی)
FPS واقعی گوشی/APK، Safari/Firefox، شکل ظاهری نهایی آیکن روی لانچر اندروید، workflowهای `content-index.yml` و `zip-import.yml` روی GitHub واقعی، منابع قیمت زنده با اینترنت واقعی (در تست با پاسخ ساختگی اجرا شد؛ منبع واقعی XAU همان منبع قبلی است)، نمایش واقعی فونت Exo 2 (آفلاین).

---

# TEST_REPORT v0.17.1 (محیط: Chromium headless 158، Node، 390×780 و 1280×800؛ بدون دستگاه واقعی)
| تست | نتیجه |
|---|---|
| tools/check.py (۴۲ اسکریپت، ۱۵ CSS، MANIFEST) | PASS |
| ۲۹ تست فرمول (Node با DOM ساختگی) | PASS 29/29 |
| وب: اسپلش وجود ندارد | PASS |
| اپ (شبیه‌سازی Capacitor): اسپلش وجود دارد | PASS (شبیه‌سازی) |
| منو: تست‌ها بدون ?dev پنهان، با ?dev نمایان | PASS |
| باز شدن ۷ صفحه، بدون خطای JS | PASS |
| کلیپ واکنش با کلیپ جایگزین (journal.mp4) بالای دکمه | PASS (با کلیپ جایگزین؛ با کلیپ واقعی تنظیم لازم) |
| فایل تکی dist (file://)، نسخه 0.17.1، بدون خطا | PASS |
| لوگو تیره/روشن (بصری، اسکرین‌شات) | PASS با ذره‌های کوچک لبه‌ای |
| Console: خطاهای 404 فایل‌های کلیپ ناموجود و فونت Google در sandbox | مورد انتظار |
| سرعت/FPS روی گوشی واقعی | NOT TESTED |
| Firefox/Safari، WebView اندروید، نصب PWA/APK واقعی | NOT TESTED |
| کلیپ‌های مکعب روی منو (رفتار قدیمی) | NOT TESTED پس از تغییر تم |

## افزوده در 0.17.2 (Chromium headless، 390×780)
| تست | نتیجه |
|---|---|
| فرم‌ها فقط در Trading Lab، نه در خانه | PASS |
| Trading Lab: خروجی محاسبه تولید می‌شود | PASS |
| مکعب Trading Lab اول منو؛ گزینهٔ منوی کشویی | PASS |
| CTA بنر → Trading Lab | PASS |
| روباه ژورنال و آموزش داخل صفحه (canvas ساخته شد) | PASS |
| بدون خطای JS | PASS |
| ۲۹ تست فرمول، check.py | PASS |
| نمایش Exo 2 (فونت از Google Fonts؛ در محیط تست اینترنت نبود) | NOT TESTED |
| آیکن روی لانچر واقعی اندروید / APK جدید | NOT TESTED |
| ذخیره‌سازی/مهاجرت داده‌های قبلی روی گوشی | NOT TESTED (ساختار ذخیره‌سازی تغییر نکرد) |
