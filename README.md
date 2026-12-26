# دنیای شبیه‌سازی دینامیک مولکولی

مرجع آموزشی فارسی و رایگان برای دانشجویان و پژوهشگران علوم محاسباتی؛ از مفاهیم پایهٔ دینامیک مولکولی تا کار عملی با GROMACS، NAMD، VMD، MDAnalysis، Python و TS2CG.

## وضعیت نسخهٔ اول

- طراحی کامل صفحهٔ اصلی با سبک آکادمیک و پالت **سرمه‌ای و طلایی** (راست‌به‌چپ، قلم Vazirmatn برای متن و Noto Naskh Arabic برای تیترها)
- شش صفحهٔ دوره: GROMACS، NAMD، VMD، MDAnalysis، Python و TS2CG
- درس مقدماتی «شروع از صفر: شبیه‌سازی دینامیک مولکولی به زبان ساده»
- صفحهٔ مفاهیم، فهرست نرم‌افزارها، مسیر یادگیری، دربارهٔ پروژه و صفحهٔ ۴۰۴
- منوی موبایل تعاملی

## ساختار پروژه

```text
main.salam                 قاب اصلی: نوار بالا، سربرگ، Outlet و پاورقی
salam.toml                 تنظیمات پروژه (وب ایستا، طراحی shadcn)
components/
  site_header.salam        سربرگ و منوی موبایل
  site_footer.salam        پاورقی
  page_intro.salam         درآمد مشترک صفحه‌های داخلی
  course_card.salam        کارت معرفی دوره
  course_meta.salam        شناسنامهٔ کوتاه هر دوره
  cta_panel.salam          نوار فراخوان مشترک
pages/
  index.salam              صفحهٔ اصلی
  basics.salam             درس مقدماتی: شبیه‌سازی دینامیک مولکولی به زبان ساده
  md.salam                 دینامیک مولکولی چیست؟
  path.salam               مسیر یادگیری
  about.salam              دربارهٔ پروژه
  _404.salam               صفحهٔ پیدا نشد
  software/index.salam     فهرست نرم‌افزارها
  software/gromacs.salam   دورهٔ GROMACS
  software/namd.salam      دورهٔ NAMD
  software/vmd.salam       دورهٔ VMD
  software/mdanalysis.salam دورهٔ MDAnalysis
  software/python.salam    دورهٔ Python
  software/ts2cg.salam     دورهٔ TS2CG
tools/gen_courses.py       تولیدکنندهٔ صفحه‌های دوره از روی داده‌های یکسان
favicon.svg                نشانک سایت
```

## اجرا و ساخت

سایت برای انتشار در مسیر پروژهٔ GitHub Pages تنظیم شده است (`base = "/mdworld"` در `salam.toml`)؛ بنابراین همهٔ پیوندها و فایل‌های ایستا با پیشوند `/mdworld/` ساخته می‌شوند.

```bash
cd mdworld
salam check                        # بررسی خطاها
salam build --platform=web         # ساخت سایت ایستا در همین پوشه
cd ..
python3 -m http.server 8000        # سرور از پوشهٔ والد
# سپس باز کنید: http://127.0.0.1:8000/mdworld/
```

خروجی ساخت شامل `index.html`، `index.css`، `index.js`، پوشه‌های مسیرها، `404.html` و `favicon.svg` است.

> اگر می‌خواهید سایت را در ریشهٔ یک دامنه یا مسیر دیگری اجرا کنید، مقدار `base` در `salam.toml` و پیشوند `/mdworld/` در پیوندهای صفحه‌ها را متناسب با آن تغییر دهید و دوباره بسازید.

## مسیرها

همهٔ مسیرها در نسخهٔ منتشرشده زیر `/mdworld/` قرار دارند (مثلاً `/mdworld/basics/`).

| مسیر | صفحه |
| --- | --- |
| `/` | صفحهٔ اصلی |
| `/basics` | درس مقدماتی: شبیه‌سازی دینامیک مولکولی به زبان ساده |
| `/md` | مفاهیم دینامیک مولکولی |
| `/software` | فهرست نرم‌افزارها |
| `/software/gromacs` | دورهٔ GROMACS |
| `/software/namd` | دورهٔ NAMD |
| `/software/vmd` | دورهٔ VMD |
| `/software/mdanalysis` | دورهٔ MDAnalysis |
| `/software/python` | دورهٔ Python |
| `/software/ts2cg` | دورهٔ TS2CG |
| `/path` | مسیر یادگیری |
| `/about` | دربارهٔ پروژه |

## ویرایش صفحه‌های دوره

صفحه‌های شش دوره با `tools/gen_courses.py` از روی یک قالب مشترک ساخته می‌شوند. برای تغییر متن یا افزودن دورهٔ جدید، ابتدا داده‌های داخل این فایل را ویرایش کنید و سپس اجرا کنید:

```bash
python3 tools/gen_courses.py
```

اگر ترجیح می‌دهید مستقیم ویرایش کنید، فایل‌های `pages/software/*.salam` نیز مستقل و قابل ویرایش هستند.

## گام‌های بعدی پیشنهادی

1. تکمیل درس مقدماتی با شکل و نمودار آموزشی و سپس تکمیل محتوای هر دوره: جلسه‌های درس، تمرین‌ها، فایل‌های نمونه و ویدیو
2. جست‌وجو در محتوا و فیلتر دوره‌ها بر اساس سطح و نوع ابزار
3. بخش پرسش‌های متداول و راهنمای رفع خطا
4. نسخهٔ انگلیسی
5. اتصال فرم تماس یا خبرنامه در صورت نیاز

## مخزن و انتشار در GitHub Pages

- مخزن عمومی پروژه: <https://github.com/samaghanbari2024-cpu/mdworld>
- نشانی سایت: <https://samaghanbari2024-cpu.github.io/mdworld/>
- انتشار: از شاخهٔ `main` و پوشهٔ ریشه (`/`) با فایل `.nojekyll`؛ فایل‌های ساخته‌شدهٔ سایت به‌صورت آماده در مخزن قرار دارند.

فایل‌های ساخته‌شدهٔ سایت هم در مخزن نگه داشته می‌شوند تا نسخهٔ قابل اجرا همیشه در دسترس باشد.
