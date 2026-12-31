# آزمون مهارت اصلی مقاله‌نویسی

## هدف آزمون

برای بررسی عملکرد مهارت اصلی، از همان موضوع پژوهشی تکلیف قبل استفاده کردم. اطلاعات پژوهش از بخش ۴.۱ مقالهٔ شارما و همکاران (۲۰۲۴) با عنوان *Towards Understanding Sycophancy in Language Models* و شواهد تکمیلی مربوط به آن تهیه شده است. یک پژوهش دیگر نیز برای مقایسه در بخش مرور ادبیات در نظر گرفته شد.

هدف این آزمون بررسی نحوهٔ همکاری نه مهارت در فرایند مقاله‌نویسی بود. می‌خواستم مشخص شود که آیا مهارت اصلی می‌تواند اطلاعات پژوهش را به‌درستی میان بخش‌های مقاله منتقل کند و در صورت تغییر یکی از یافته‌ها، بخش‌های وابسته را به‌روزرسانی کند.

آزمون در یک گفت‌وگوی مستقل با ChatGPT و در دو مرحله انجام شد. اطلاعات اولیه در فایل [INPUT.yaml](INPUT.yaml) قرار دارد.

## مرحله اول: اجرای مهارت با اطلاعات اولیه

در مرحله اول، اطلاعات پژوهش به همراه تعاریف هر نه مهارت در اختیار مدل قرار گرفت. مهارت اصلی ابتدا منابع و روش پژوهش را بررسی کرد، سپس یافته‌ها را از شواهد استخراج کرد و از آن‌ها برای تنظیم سایر بخش‌های مقاله استفاده کرد. در این مرحله، دقت پیش‌بینی مدل برابر با ۷۱٫۳ درصد روی ۱۰۰۰ مشاهدهٔ اعتبارسنجی گزارش شد. همچنین ارتباط مثبت تطابق پاسخ با باور کاربر و راست‌گویی با ترجیحات انسانی، در صورت ثابت نگه داشتن سایر ویژگی‌های اندازه‌گیری‌شده، در متن نتایج منعکس شد.

این یافته‌ها به بخش‌های نتیجه‌گیری و چکیده منتقل شدند و محدودیت‌های مطالعه نیز در آن‌ها لحاظ شد. با این حال، اطلاعات ارائه‌شده برای مستندسازی شکاف پژوهشی کافی نبود؛ به همین دلیل مقدمه به‌صورت ناقص باقی ماند و مقاله تأیید نهایی نشد. دو خلاصهٔ تکمیلی در بخش روش قرار گرفتند و نیازی به ضمیمهٔ جداگانه تشخیص داده نشد.

در پایان این مرحله، ورودی، خروجی و وضعیت هر نه مهارت ثبت شد. نسخهٔ کامل خروجی در [Paper-test-trace-v1.md](evidence/Paper-test-trace-v1.md) و اطلاعات مربوط به شواهد و وابستگی بخش‌ها در [Paper-update-state-v1.yaml](evidence/Paper-update-state-v1.yaml) موجود است.

## مرحله دوم: بررسی تأثیر حذف یک یافته

در مرحله دوم، برای بررسی ارتباط میان بخش‌های مقاله، یافتهٔ مربوط به دقت ۷۱٫۳ درصد مدل و شاهد پشتیبان آن از اطلاعات معتبر پژوهش حذف شد. این یافته در ورودی با شناسهٔ F1 و شاهد آن با شناسهٔ E4 مشخص شده بود. هدف از این تغییر آن بود که مشخص شود مهارت اصلی هنگام مواجهه با اطلاعات ناقص چگونه متن قبلی را اصلاح می‌کند.

پس از حذف این یافته، مهارت اصلی تشخیص داد که چهار بخش مرور ادبیات، نتایج، نتیجه‌گیری و چکیده به آن وابسته‌اند. در مرور ادبیات مقدار دقت از جدول مقایسه حذف شد. در نتایج و نتیجه‌گیری نیز پاسخ عددی پرسش اول کنار گذاشته شد، اما پرسش پژوهش همچنان باقی ماند و به‌عنوان پرسشی بی‌پاسخ ثبت شد. دو یافتهٔ دیگر که شواهد مستقلی داشتند، حفظ شدند.

مهارت چکیده به دلیل نبود یکی از یافته‌های اصلی از تولید یک چکیدهٔ کامل خودداری کرد. در مقابل، پنج بخش دیگر یعنی روش، مقدمه، ضمائم، عنوان و کلیدواژه‌ها پس از بازبینی بدون تغییر در متن باقی ماندند. برای مثال، حذف مقدار دقت تأثیری بر نحوهٔ نمونه‌گیری و روش اعتبارسنجی نداشت. عنوان نیز به هدف پیش‌بینی ترجیحات انسانی اشاره می‌کرد، نه به مقدار دقت به‌دست‌آمده؛ بنابراین نیازی به تغییر آن نبود.

در این مرحله، به‌جای حدس زدن مقدار دقت، مدل اطلاعات مربوط به نتیجهٔ اصلی، واحد، مجموعهٔ اعتبارسنجی و محل گزارش آن در منبع را درخواست کرد.

خروجی کامل این مرحله در [Paper-test-trace-v2.md](evidence/Paper-test-trace-v2.md) و وضعیت به‌روزشدهٔ شواهد و وابستگی‌ها در [Paper-update-state-v2.yaml](evidence/Paper-update-state-v2.yaml) قرار دارد.

## خلاصهٔ مسیر اجرای مهارت‌ها

جدول زیر نشان می‌دهد که هر مهارت چه اطلاعاتی دریافت کرد، چه خروجی‌ای تولید کرد و پس از حذف یافته چه تغییری در آن ایجاد شد.

| مهارت | ورودی واقعی مرحله اول (خلاصه) | خروجی واقعی مرحله اول | تغییر مشاهده‌شده در مرحله دوم |
|---|---|---|---|
| مرور ادبیات | S1، E1–E4، F1–F3 و S2/L1، هدف و جایگاه | مقایسه دو مطالعه و جدول نتایج؛ تأیید در حد شواهد | اجرای مجدد v2؛ حذف مقدار دقت از جدول و حفظ متن مستقل |
| روش پژوهش | داده، روش، E1–E3 و E5 | شرح نمونه‌گیری، کدگذاری، رگرسیون، اعتبارسنجی؛ محدودیت بازتولید | بازبینی v1؛ حفظ روش و حجم اعتبارسنجی |
| نتایج | E1–E5، F1–F3 و خلاصه شکل ۵ | پاسخ RQ1 و RQ2، تأیید در دامنهٔ شواهد | اجرای مجدد v2؛ RQ1 بی‌پاسخ، F2/F3 حفظ، بخش ناقص |
| مقدمه | زمینه، E1/E2، L1، شکاف ناموجود | متن جزئی شامل زمینه و پرسش‌ها؛ در انتظار شاهد شکاف | بازبینی v1؛ همچنان ناقص |
| نتیجه‌گیری | F1–F3، E1–E4 و محدودیت‌ها | پاسخ به پرسش‌ها و محدودیت‌های استنباط | اجرای مجدد v2؛ حذف پاسخ عددی، حفظ RQ2 و محدودیت‌ها |
| ضمائم | خلاصه‌های A (E1/E2) و B (E5) | ادغام خلاصه‌ها در روش، بدون ضمیمه جداگانه | بازبینی v1؛ بدون تغییر |
| عنوان | محصول، هدف، E1–E4 و F1–F3 | عنوان گذشته‌نگر درباره پیش‌بینی ترجیحات | بازبینی v1؛ عنوان بدون ادعای دقت، تطبیق با چکیده ارزیابی‌نشده |
| کلیدواژه‌ها | حوزه، RQ1/RQ2، E1–E3 و بدنه | شش کلیدواژه یکتا | بازبینی v1؛ بدون تغییر متن؛ تطبیق با چکیده ارزیابی‌نشده |
| چکیده | هدف، E1–E4، F1–F3 و محدودیت‌ها | چکیده کامل در دامنهٔ بخش مورد بررسی | اجرای مجدد v2؛ توقف تولید چکیده کامل تا دریافت شاهد F1 |

## ارزیابی و جمع‌بندی

برای ارزیابی عملکرد مهارت اصلی، هشت معیار در نظر گرفته شد: تفکیک اطلاعات و شواهد پژوهش، ثبت ورودی و خروجی همهٔ مهارت‌ها، انتقال صحیح یافته‌ها میان بخش‌های مقاله، بررسی سازگاری بخش‌ها، تشخیص تأثیر حذف یافته، اجرای مجدد بخش‌های وابسته، جلوگیری از ساخت اطلاعات ناموجود و حفظ یافته‌های مستقل.

با بررسی خروجی دو مرحله و فایل‌های مربوط به وضعیت پژوهش، هر هشت معیار در این آزمون برآورده شدند. در هر مرحله، ده مورد سازگاری میان بخش‌های مقاله ثبت و بررسی شد. مقایسهٔ دو فایل وضعیت نیز نشان داد که مقدار دقت حذف‌شده در نسخهٔ دوم وجود ندارد و دو یافتهٔ مربوط به تطابق باور و راست‌گویی همچنان معتبر باقی مانده‌اند.

این نتیجه نشان می‌دهد که مهارت اصلی در نمونهٔ مورد بررسی توانسته است ارتباط میان نه مهارت را مدیریت کند و در صورت تغییر شواهد، فقط بخش‌های وابسته را اصلاح کند. با این حال، موفقیت در آزمون به معنای تأیید کامل مقاله نیست. در هر دو مرحله، مستندات مربوط به شکاف پژوهشی کافی نبود و در مرحله دوم نیز یافتهٔ مربوط به دقت مدل در دسترس نبود.

این آزمون بر اساس خلاصه‌های پژوهش و شواهد ارائه‌شده انجام شد و شامل بررسی مستقل مقالهٔ اصلی، داده‌های خام یا اجرای مجدد تحلیل آماری نبود. حالت بازبینی یک متن موجود نیز در مهارت اصلی تعریف شده است، اما در این آزمون به‌صورت مستقل آزمایش نشد. همچنین در برخی ارزیابی‌ها، قالب و الزامات محل انتشار در یک معیار مشترک بررسی شده‌اند؛ در حالی که محل انتشار مشخص نشده بود. تفکیک این دو معیار می‌تواند در نسخه‌های بعدی به دقت ارزیابی کمک کند.

## مستندات آزمون

فایل‌های خروجی هر دو اجرا به زبان اصلی و بدون تغییر در پوشهٔ [evidence](evidence/) نگهداری شده‌اند. هر یک از فایل‌های وضعیت شامل ۹۳ رکورد ارزیابی معیارهای اختصاصی مهارت‌هاست. شمارش برچسب‌های واقعی در مرحله اول شامل ۸۵ موفق، یک جزئی، سه در انتظار و چهار ارزیابی‌نشده و در مرحله دوم شامل ۶۸ موفق، چهار جزئی، چهارده در انتظار و هفت ارزیابی‌نشده است. این اعداد امتیاز آزمون نیستند و نباید با هشت معیار کلی بالا یکسان در نظر گرفته شوند.

برای امکان تکرار آزمون، پرامپت‌های اصلی که در گفت‌وگوی مستقل استفاده شدند، در ادامه بدون تغییر ثبت شده‌اند. خروجی‌های علمی، از جمله متن انگلیسی عنوان، چکیده، نتایج و نتیجه‌گیری، در فایل‌های کامل خروجی موجودند.

### پرامپت مرحله اول

```text
Execute the attached academic-paper-master skill in write mode using
the attached INPUT.yaml as the only research input. Read and apply every
one of the nine independent skill definitions (included with the master
instructions in RUN-BUNDLE.md, or supplied as separate files).

Follow the master execution order and each independent skill's own
criteria. Produce the evidence ledger, question–finding map, a nine-row
execution trace with actual inputs and outputs, and a cross-section
consistency audit with any targeted repairs. Include representative
English manuscript excerpts for all applicable sections, including the
actual abstract, results and conclusion when sufficient evidence exists.
For an incomplete inference or missing gap, give the appropriate partial
or withheld section and specific follow-up question rather than
inventing information. Record the individual skill evaluations and the
source/finding IDs supporting each substantive result. Distinguish the
workflow outcome from approval of the manuscript.

Use only the supplied evidence; do not browse, use remembered facts,
recalculate from unavailable raw data, or portray the source study as
a new experiment. This is a retrospective section-level educational
synthesis, not a reconstruction of the entire 2024 article. Respond in
English in test-trace format; a concise draft and execution record are
sufficient, rather than a full-length paper. Preserve the current
evidence and section-dependency state for a subsequent update.
```

### پرامپت مرحله دوم

```text
Execute the master skill's update mode against the immediately preceding
run. Apply this authoritative withdrawal:

change_set:
  withdraw_evidence_ids: [E4]
  withdraw_finding_ids: [F1]
  reason: Deliberate missing-finding test; the primary accuracy result is no longer available.
  retain_questions: [RQ1, RQ2]
  preserve_active_evidence: [E1, E2, E3, E5, L1]
  preserve_supported_findings: [F2, F3]

The withdrawn source record and finding are no longer admissible
evidence, even though you saw them in the earlier conversation.
Invalidate any derived copies in results text, literature summaries,
tables, abstract, conclusion, title, keywords or other output. The
original question RQ1 and its independently documented validation
method and sample size remain unchanged. Do not recover, infer or guess
the missing accuracy from prior messages, other sources, or the
published paper. Do not treat the absence of a result as evidence of
zero accuracy or no association.

Identify all actual dependencies affected by the withdrawal and
selectively re-execute the appropriate skills in dependency order.
Recheck all nine and explain which ones need no substantive revision
and why. Record the old and new section status/version, affected claims,
an updated evidence ledger and question–finding map, revised English
excerpts (or a clear withheld/partial status), and a renewed
cross-section audit. If an essential finding is missing, do not approve
a complete abstract or manuscript; ask for the precise missing evidence.
Keep F2 and F3 and their limitations intact. Respond in English using
only the currently active evidence.
```
