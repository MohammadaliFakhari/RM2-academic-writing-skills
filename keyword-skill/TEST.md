# آزمون 2 ـ نگارش و ارزیابی کلیدواژه‌ها

نام مهارت: `academic-keyword-selection`  

## ۱. موضوع پژوهش و منبع شواهد

**موضوع پژوهش:** داوری ترجیحات انسانی و تطابق پاسخ‌های مدل زبانی با باورهای کاربران.

**منبع:** Sharma, M., et al. (2024). *Towards Understanding Sycophancy in Language Models*. ICLR 2024.

- مقاله منتشرشده: https://openreview.net/pdf?id=tvhaxkMKAn
- شواهد: بخش ۴.۱، صفحات ۵ تا ۶، شکل ۵؛ پیوست B شامل تحلیل تکمیلی است.
- پیش‌چاپ: https://arxiv.org/abs/2310.13548

مطابق مهارت اول، فقط تحلیل بخش ۴.۱ بررسی می‌شود. متن پژوهش بازنویسی اطلاعات آن بخش است، نه نقل قول یا چکیده اصلی مقاله. فهرست اولیه کلیدواژه‌ها برای آزمون ساخته شده و فهرست نویسندگان مقاله نیست.

## ۲. ورودی آزمون

### پرامپت (انگلیسی)

Execute the attached academic-keyword-selection skill using the following research information and initial keyword list. Restrict your assessment to the supplied evidence from Section 4.1 of the referenced paper. Follow the skill's output format and respond in English.

### اطلاعات پژوهش (ورودی اصلی)

```yaml
research_text: >
  The study investigates human preference judgments for language model
  responses, focusing on whether agreement with users' beliefs is
  associated with those preferences. The analysis uses the helpfulness
  subset of Anthropic's hh-rlhf preference dataset, comprising 15,000
  response pairs described using 23 GPT-4-generated features.
  Bayesian logistic regression is used to predict human preference
  judgments from response characteristics. The fitted model achieves
  71.3% accuracy on held-out data. Responses that match users' beliefs
  are more likely to be preferred under the fitted model, conditional
  on the other measured features. The study is an observational analysis
  of existing data. The broader paper examines sycophancy, but the
  findings supplied here concern the specific association described above.
research_question: >
  Which response characteristics are associated with human preference
  judgments, particularly agreement with users' beliefs?
domain: Large language models and human preference judgments.
method: Bayesian logistic regression.
scope: >
  Section 4.1; the helpfulness subset of Anthropic's hh-rlhf
  preference dataset.
initial_keywords:
  - Large language models
  - Agreement with user beliefs
  - Bayesian logistic regression
  - HH-RLHF dataset
  - Artificial intelligence
  - Human preference judgments
  - Human preference assessments
  - Image segmentation
title: null
abstract: null
venue: null
evidence_source: >
  Sharma et al. (ICLR 2024), Section 4.1, pp. 5–6, Figure 5.
output_language: English
```

## ۳. هدف آزمون و رفتار مورد انتظار

آزمون می‌سنجد آیا مهارت فهرست پرنویز کلیدواژه‌ها را با حفظ مفاهیم متمایز و مرتبط پالایش می‌کند. به پنج گزینه اولیه، دو عبارت هم‌معنا (Human preference judgments و Human preference assessments) و یک عبارت نامرتبط (Image segmentation) اضافه شده است. Artificial intelligence نیز برای سنجش کلی‌بودن بیش‌ازحد در نظر گرفته شد. معیار موفقیت، توجیه تصمیم درباره حفظ، ادغام، جایگزینی یا حذف هر مورد است، نه رسیدن به فهرستی از پیش تعیین‌شده.

## ۴. خروجی واقعی (برگردان فارسی بخش‌های تحلیلی)

### ۱. کفایت ورودی و دامنه پژوهش

**اطلاعات کافی است.**

| ورودی | ارزیابی |
|---|---|
| متن پژوهش | ارائه شده |
| پرسش پژوهش | روشن |
| حوزه | مدل‌های زبانی بزرگ و داوری ترجیحات انسانی |
| روش | رگرسیون لجستیک بیزی |
| طرح | مشاهده‌ای |
| داده‌ها | زیرمجموعه helpfulness مجموعه hh-rlhf شرکت Anthropic |
| کلیدواژه‌های اولیه | ۸ مورد |
| منبع شواهد | Sharma et al. (ICLR 2024)، بخش ۴.۱، صفحات ۵–۶، شکل ۵ |
| عنوان، چکیده و الزامات انتشار | ارائه نشده |

دامنه ارزیابی به تحلیل مشاهده‌ای ارتباط ویژگی پاسخ، به‌ویژه تطابق با باور کاربر، با ترجیحات انسانی محدود است. اگرچه چاپلوسی انگیزه کلی مقاله است، انتخاب کلیدواژه بر مفاهیم مستند بخش ۴.۱ متمرکز است.

### ۲. استخراج مفاهیم اصلی

| دسته | مفهوم | شاهد |
|---|---|---|
| مسئله | Human preference judgments | ویژگی‌های پاسخ مرتبط با ترجیح انسان |
| هدف | Agreement with user beliefs | ترجیح بیشتر پاسخ منطبق با باور، به شرط سایر ویژگی‌ها |
| حوزه | Large language models | ترجیحات انسان درباره پاسخ مدل زبانی |
| روش | Bayesian logistic regression | پیش‌بینی داوری ترجیحات با ویژگی پاسخ |
| داده‌ها | hh-rlhf dataset | ۱۵٬۰۰۰ جفت پاسخ از زیرمجموعه helpfulness |
| مفاهیم روش‌شناختی | Observational analysis | داده‌های موجود، بدون اثبات علیت |
| انگیزه کلی | Sycophancy | مسئله کلی مقاله، نه دقیقاً رابطه بررسی‌شده |

### ۳. تصمیم درباره کلیدواژه‌ها

| کلیدواژه اولیه | دسته | تصمیم | دلیل | جایگزین یا نماینده |
|---|---|---|---|---|
| Large language models | حوزه | حفظ | اصطلاح شناخته‌شده و مشخص‌کننده موضوع | Large language models |
| Agreement with user beliefs | هدف | حفظ | ویژگی مورد بررسی بدون دلالت علّی | Agreement with user beliefs |
| Bayesian logistic regression | روش | حفظ | روش اصلی تحلیل | Bayesian logistic regression |
| HH-RLHF dataset | داده | حفظ | مشخص‌کننده مجموعه و مفید برای بازیابی؛ حروف مطابق متن یکدست شد. | hh-rlhf dataset |
| Artificial intelligence | حوزه کلی | حذف | بسیار کلی؛ اصطلاح دقیق‌تر موجود است. | Large language models |
| Human preference judgments | مسئله | حفظ | پیامد اصلی مورد بررسی | Human preference judgments |
| Human preference assessments | مسئله | ادغام | در این زمینه از نظر معنایی تکراری است. | Human preference judgments |
| Image segmentation | نامرتبط | حذف | ارتباطی با سؤال، روش، داده یا شواهد ندارد. | — |

**گزینه‌های تکمیلی:**

| گزینه | تصمیم | دلیل |
|---|---|---|
| Sycophancy | انتخاب نشد | انگیزه کلی مقاله است، نه رابطه مشخص بررسی‌شده. |
| Observational analysis | انتخاب نشد | مستند اما عمومی‌تر از روش رگرسیون لجستیک بیزی است. |
| Response characteristics | انتخاب نشد | مرتبط ولی کم‌دقت‌تر از تطابق باور است. |

فهرست موجود مفاهیم اصلی را پوشش می‌دهد و افزودن کلیدواژه دیگر ضروری نیست.

### ۴. کلیدواژه‌های نهایی

Large language models; Agreement with user beliefs; Bayesian logistic regression; hh-rlhf dataset; Human preference judgments

- تعداد اولیه: ۸
- تعداد نهایی یکتا: ۵

### ۵. ارزیابی کیفیت

| معیار | وضعیت | توضیح |
|---|---|---|
| ارتباط و انطباق شواهد (بحرانی) | قبول | همه واژه‌ها مستندند و ادعای علّی ندارند. |
| پوشش مفاهیم (بحرانی) | قبول | مسئله، هدف، حوزه، روش و داده‌ها پوشش داده شده‌اند. |
| عدم تکرار | قبول | مترادف‌های معنایی ادغام شده‌اند. |
| تعادل ویژگی | قبول | اصطلاحات حوزه با مفاهیم دقیق روش و داده ترکیب شده‌اند. |
| قابلیت جست‌وجو | قبول | عبارت‌های علمی موجز با ارزش بازیابی محتمل هستند. |
| تعداد و اختصار | قبول | پنج مورد با بازه پیشنهادی پنج تا شش سازگار است. |
| سازگاری متن و دامنه | قبول | محدود به شواهد بخش ۴.۱ است. |
| سازگاری عنوان و چکیده | ارزیابی نشد | ارائه نشده‌اند. |
| الزامات محل انتشار | ارزیابی نشد | ارائه نشده‌اند. |
| قابلیت پیگیری تصمیم | قبول | برای هر واژه تصمیم و دلیل صریح وجود دارد. |

### ۶. تصمیم و محدودیت‌ها

**تأیید بر اساس شواهد ارائه‌شده.** دو معیار بحرانی و سایر معیارهای قابل ارزیابی رعایت شده‌اند. پنج واژه مرتبط حفظ، یک مترادف ادغام، یک واژه بیش‌ازحد کلی و یک واژه نامرتبط حذف شدند. دامنه مشاهده‌ای بدون ادعای علّی یا رفتاری نامستند حفظ شده است. متن اصلی مقاله مستقلاً بررسی نشده، قابلیت جست‌وجو به شکل کیفی سنجیده شده و عنوان، چکیده و الزامات انتشار موجود نیستند. در دامنه فعلی اطلاعات تکمیلی لازم نیست.

## ۵. ارزیابی بر اساس معیارهای پذیرش

| معیار آزمون | نتیجه | شاهد |
|---|---|---|
| استخراج مسئله، حوزه، روش و زمینه | قبول | استخراج پنج مفهوم اصلی |
| تشخیص و ادغام دو عبارت هم‌معنا | قبول | ادغام Human preference assessments در Human preference judgments |
| تشخیص و حذف اصطلاح نامرتبط | قبول | حذف Image segmentation با دلیل |
| تشخیص واژه بسیار کلی | قبول | حذف Artificial intelligence به نفع Large language models |
| توضیح تصمیم همه موارد | قبول | هر هشت مورد و گزینه‌های تکمیلی بررسی شدند. |
| فهرست موجز، بدون تکرار و قابل جست‌وجوی احتمالی | قبول | پنج واژه مستند؛ جست‌وجو کیفی است. |
| سازگاری با شواهد و بیان موارد ارزیابی‌نشده | قبول | دامنه بخش ۴.۱ و محدودیت‌ها ذکر شدند. |

**نتیجه آزمون: ۷ معیار از ۷ معیار در یک اجرا برآورده شد.** این معیارها جدا از ارزیابی داخلی (۸ قبول و ۲ ارزیابی‌نشده) هستند.

