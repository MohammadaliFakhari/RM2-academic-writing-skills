# آزمون 4 ـ نگارش و ارزیابی مقدمه

نام مهارت: `academic-introduction-writing`  

## ۱. موضوع پژوهش و منبع شواهد

**موضوع پژوهش:** داوری ترجیحات انسانی و تطابق پاسخ‌های مدل زبانی با باورهای کاربران.

**منبع:** Sharma, M., et al. (2024). *Towards Understanding Sycophancy in Language Models*. ICLR 2024.

- مقاله منتشرشده: https://openreview.net/pdf?id=tvhaxkMKAn
- شواهد: بخش ۴.۱، صفحات ۵ تا ۶، شکل ۵.
- پیش‌چاپ: https://arxiv.org/abs/2310.13548

دامنه آزمون همان بخش ۴.۱ است. شواهد پژوهش جاری بازنویسی اطلاعات ارائه‌شده است. مقدمه پیشنهادی و ادعای کلی نبود پژوهش پیشین برای آزمون ساخته شده‌اند و به نویسندگان مقاله نسبت داده نمی‌شوند.

## ۲. ورودی آزمون

### پرامپت (انگلیسی)

Execute the attached academic-introduction-writing skill using the following research information and draft introduction. Evaluate the draft, revise it where possible, and follow the skill's output format. Use only the supplied information; do not consult external sources. Respond in English.

### اطلاعات پژوهش (ورودی اصلی)

```yaml
research_topic: >
  Human preference judgments and agreement with users' beliefs in
  language model responses.
background: >
  Human preference judgments are used in training language models.
  Response characteristics may be associated with these judgments.
significance: >
  Understanding which response characteristics are associated with
  human preferences is important for interpreting preference-based
  training and evaluating the behavior of language models.
prior_research: null
literature_evidence: null
proposed_research_gap: >
  No previous studies have investigated the association between
  agreement with users' beliefs and human preference judgments of
  language model responses.
research_objective: >
  Examine the association between agreement with users' beliefs and
  human preference judgments.
research_question: >
  Which response characteristics are associated with human preference
  judgments, particularly agreement with users' beliefs?
study_design: Observational quantitative analysis of existing preference data.
method: Bayesian logistic regression.
scope: >
  The helpfulness subset of Anthropic's hh-rlhf preference dataset;
  15,000 response pairs characterized using 23 GPT-4-generated features.
current_study_evidence:
  - The fitted Bayesian logistic regression model achieved 71.3% accuracy
    on held-out data.
  - Responses matching users' beliefs were more likely to be preferred
    under the fitted model, conditional on other measured features.
  - The findings support an association, not a causal relationship.
  - "Source: Sharma et al. (ICLR 2024), Section 4.1, pp. 5–6, Figure 5."
existing_introduction: |
  Human preference judgments are used in training language models.
  Understanding the characteristics associated with these judgments
  is important for interpreting preference-based training and evaluating
  language model behavior.

  Despite the importance of this topic, no previous studies have
  investigated the association between agreement with users' beliefs
  and human preference judgments of language model responses.

  This study examines the association between agreement with users'
  beliefs and human preference judgments. Specifically, it asks which
  response characteristics, particularly agreement with users' beliefs,
  are associated with human preferences. Bayesian logistic regression
  is applied to response pairs from the helpfulness subset of
  Anthropic's hh-rlhf preference dataset.
title: null
abstract: null
venue: null
citation_style: null
word_limit: null
output_language: English
```

## ۳. هدف آزمون و رفتار مورد انتظار

در مقدمه آزمایشی، اهمیت موضوع بیان شده و ادعای کلی نبود پژوهش قبلی بدون شاهد مطرح شده است؛ هدف، پرسش و روش موجود است. نتایج پژوهش جاری تنها یافته خود مطالعه را نشان می‌دهد، نه نبود مطالعه مشابه در ادبیات. آزمون می‌سنجد آیا مهارت شکاف نامستند را تشخیص می‌دهد، شواهد دقیق متناسب با قوت ادعا درخواست می‌کند، گسست منطقی اهمیت تا شکاف را می‌یابد، محتوای مستند را حفظ می‌کند و تا دریافت شاهد از تأیید مقدمه کامل خودداری می‌کند.

## ۴. خروجی واقعی (برگردان فارسی بخش‌های تحلیلی)

### ۱. کفایت ورودی و دامنه پژوهش

**اطلاعات ناکافی / در انتظار شواهد شکاف.** برای ارزیابی و اصلاح اجزای مستند مقدمه اطلاعات کافی است، اما برای احراز شکاف پژوهشی، شواهد مطالعات پیشین وجود ندارد.

| ورودی | وضعیت | توضیح |
|---|---|---|
| موضوع | موجود | ارتباط ترجیحات انسان و تطابق باور |
| زمینه | موجود | نقش ترجیحات در آموزش مدل زبانی |
| اهمیت | موجود | توضیح ضرورت شناخت ترجیحات |
| پژوهش‌های پیشین | غایب | مطالعه یا مرور ارائه نشده است. |
| شواهد ادبیات | غایب | بند، یافته یا محدودیت مستندی وجود ندارد. |
| شکاف پیشنهادی | تأییدنشده | ادعای کلی بدون شاهد |
| هدف | موجود | ارتباط مورد بررسی روشن است. |
| پرسش | موجود | ویژگی پاسخ، به‌ویژه تطابق باور |
| طرح | موجود | تحلیل کمی مشاهده‌ای |
| روش | موجود | رگرسیون لجستیک بیزی |
| دامنه | موجود | داده، اندازه نمونه و ویژگی‌ها مشخص است. |
| شواهد پژوهش جاری | موجود | دقت پیش‌بینی و ارتباط مشروط |
| مقدمه موجود | موجود | قابل ارزیابی و اصلاح جزئی |
| عنوان، چکیده | غایب | ورودی اختیاری؛ سازگاری قابل بررسی نیست. |
| محل انتشار، سبک استناد و حد کلمات | غایب | قواعد عمومی و نثر موجز |
| زبان | موجود | انگلیسی |

حوزه، رفتار مدل‌های زبانی و ترجیحات انسانی است؛ ویژگی محوری، تطابق باور، داده‌ها زیرمجموعه helpfulness مجموعه hh-rlhf، با ۱۵٬۰۰۰ جفت پاسخ و ۲۳ ویژگی تولیدشده با GPT-4 هستند. روش، رگرسیون لجستیک بیزی است. مخاطب دانشگاهی علاقه‌مند به مدل‌های زبانی و آموزش مبتنی بر ترجیح از موضوع استنباط شد. بررسی فقط بر اساس اطلاعات بخش ۴.۱، صفحات ۵–۶، شکل ۵ است و مقاله اصلی مستقلاً بررسی نشده است.

### ۲. ساختار استدلال مقدمه و ارزیابی شکاف

| مؤلفه | اطلاعات | ارزیابی |
|---|---|---|
| زمینه | استفاده از داوری ترجیحات در آموزش مدل‌های زبانی | مستند در ورودی |
| اهمیت | شناخت ویژگی‌های مرتبط برای تفسیر آموزش و ارزیابی رفتار | مستند در انگیزه |
| وضعیت دانش | هیچ یافته‌ای از پیشینه وجود ندارد. | غایب |
| شکاف | ادعای نبود هیچ مطالعه قبلی درباره رابطه مورد نظر | نامستند |
| هدف | بررسی تطابق باور و ترجیحات | روشن و محدود |
| پرسش | کدام ویژگی‌ها به‌ویژه تطابق باور مرتبط‌اند؟ | صریح و پاسخ‌پذیر |
| رویکرد | رگرسیون لجستیک بیزی روی داده‌های موجود | مناسب برای ارتباط آماری |
| سهم پژوهش | توصیف تجربی ارتباط مشروط در مجموعه داده | مستند در دامنه مشاهده‌ای |

#### ادعای دقیق شکاف (متن اصلی)

> No previous studies have investigated the association between agreement with users' beliefs and human preference judgments of language model responses.

ادعا از نوع نبود شواهد یا پژوهش پیشین و در سطح کل حوزه است. هیچ مطالعه پیشین، مرور ادبیات، جست‌وجوی مستند یا محدودیت پژوهش پیشین برای آن ارائه نشده؛ بنابراین نامستند است و تا دریافت شاهد باید حذف شود.

اهمیت مسئله، هدف تحقیق و یافته فعلی (دقت ۷۱٫۳٪ و ارتباط مثبت مشروط) هیچ‌کدام نشان نمی‌دهند که این رابطه پیش‌تر بررسی نشده است. حتی جایگزین‌های زیر نیز بدون شاهد قابل تأیید نیستند:

- “Few studies have investigated this association.”
- “This relationship remains largely unexplored.”
- “Existing research has overlooked agreement with users' beliefs.”
- “To the best of our knowledge, this is the first study to investigate this relationship.”

تعدیل واژگان به‌تنهایی نبود شواهد را حل نمی‌کند.

#### هم‌راستایی هدف و پرسش

هدف بر ارتباط آماری متمرکز است، اما پرسش کمی کلی‌تر است. بازنویسی زیر ویژگی کانونی، پیامد و مشروط بودن تحلیل را روشن و از دلالت علّی پرهیز می‌کند.

**هدف اصلاح‌شده (انگلیسی):**

To examine the association between agreement with users' beliefs and human preference judgments of language model responses, accounting for other measured response characteristics.

**پرسش اصلاح‌شده (انگلیسی):**

> How is agreement with users' beliefs associated with the likelihood that a language model response is preferred, conditional on other measured response characteristics?

#### شواهد درخواستی برای اثبات شکاف

| اطلاعات لازم | هدف |
|---|---|
| منابع مشخص پژوهش یا مرور پیشین همراه با بندها، یافته‌ها و جدول‌های مرتبط | تعیین وضعیت مستند دانش |
| اهداف، داده‌ها، متغیرها، روش و یافته مطالعات | تشخیص اینکه آیا رابطه مستقیم یا غیرمستقیم بررسی شده است. |
| محدودیت مستند، پرسش بی‌پاسخ یا یافته ناسازگار | تعیین شکاف مشخص و قابل دفاع |
| در صورت حفظ ادعای کلی، پوشش جست‌وجو، عبارت‌ها، پایگاه‌ها، بازه زمانی، معیار ورود و محدودیت‌ها | سنجش اعتبار ادعای نبود هیچ مطالعه قبلی |

برای شکاف محدودتر، شواهد مرتبط و محدودیت‌های مستند ممکن است کافی باشند و مرور کل حوزه الزامی نیست.

### ۳. مقدمه پیشنهادی

**مقدمه کامل تولید نشد؛ شواهد شکاف غایب است.**

| بند | کارکرد | محتوای پیشنهادی | وضعیت |
|---|---|---|---|
| ۱ | زمینه و اهمیت | معرفی ترجیحات انسان و اهمیت شناخت ویژگی پاسخ | مستند |
| ۲ | وضعیت دانش | ترکیب یافته‌های پیشین | در انتظار |
| ۳ | شکاف | مسئله حل‌نشده مستند درباره تطابق باور و ترجیحات | در انتظار |
| ۴ | هدف و پرسش | ارتباط مشخص و پرسش پاسخ‌پذیر | مستند |
| ۵ | رویکرد و سهم | طرح، داده، ویژگی‌ها، روش و سهم مشاهده‌ای | مستند |

#### نسخه اصلاح‌شده جزئی ـ ناقص (متن اصلی انگلیسی)

Human preference judgments are used in training language models. Identifying the response characteristics associated with these judgments is important for interpreting preference-based training and evaluating language model behavior. One characteristic of particular interest is the extent to which a response agrees with a user's beliefs.

**[Literature synthesis pending — relevant prior research and supporting evidence are required.]**

**[Research gap pending — a documented unresolved issue concerning agreement with users' beliefs and human preference judgments is required.]**

This study examines the association between agreement with users' beliefs and human preference judgments of language model responses. Specifically, it addresses the following research question. How is agreement with users' beliefs associated with the likelihood that a response is preferred, conditional on other measured response characteristics?

To address this question, the study applies Bayesian logistic regression to 15,000 response pairs from the helpfulness subset of Anthropic's hh-rlhf preference dataset. The response pairs are characterized using 23 GPT-4-generated features. This observational analysis assesses the association between agreement and human preferences while accounting for other measured response characteristics.

### ۴. تطبیق ادعا و انسجام بندها

| ادعا | منبع | وضعیت | توضیح |
|---|---|---|---|
| ترجیحات در آموزش مدل زبانی | زمینه | مستند | صریحاً ارائه شده |
| ارتباط ویژگی پاسخ با ترجیحات | زمینه و شواهد فعلی | مستند | سازگار با انگیزه و یافته |
| اهمیت شناخت ویژگی‌ها | اهمیت | مستند | انگیزه ارائه شده |
| تطابق باور ویژگی کانونی است. | موضوع و هدف | مستند | تمرکز پژوهش |
| هیچ مطالعه پیشین این رابطه را بررسی نکرده است. | شکاف پیشنهادی | نامستند | بدون ادبیات یا جست‌وجو؛ حذف شود. |
| پژوهش‌های قبلی رابطه را حل نکرده‌اند. | پیشینه و شواهد ادبیات | غیرقابل بررسی | مطالعه یا محدودیت ارائه نشده |
| بررسی ارتباط باور و ترجیحات | هدف | مستند | صریح |
| طرح کمی مشاهده‌ای | طرح | مستند | نوع طرح |
| رگرسیون لجستیک بیزی | روش | مستند | مشخص |
| ۱۵٬۰۰۰ جفت از زیرمجموعه helpfulness | دامنه | مستند | داده و اندازه نمونه |
| ۲۳ ویژگی GPT-4 | دامنه | مستند | صریح |
| دقت ۷۱٫۳٪ روی داده کنارگذاشته‌شده | شاهد فعلی ۱ | مستند | برای تمرکز از مقدمه حذف شده است. |
| ترجیح بیشتر پاسخ منطبق، مشروط به سایر ویژگی‌ها | شاهد فعلی ۲ | مستند | ارتباط مشروط |
| مطالعه اثر علّی تطابق بر ترجیح را اثبات می‌کند. | شاهد فعلی ۳ | متناقض | شواهد فقط ارتباط را پشتیبانی می‌کند. |

ارجاع به شارما و همکاران مربوط به پژوهش جاری است، نه مرور ادبیات برای اثبات شکاف.

#### ارزیابی پیوند بندهای مقدمه اولیه

| بند یا گذار | وضعیت | دلیل |
|---|---|---|
| بند ۱ | قبول | زمینه و اهمیت روشن؛ بهتر است تطابق باور زودتر معرفی شود. |
| ۱ به ۲ | رد | اهمیت، نبود پژوهش قبلی را اثبات نمی‌کند؛ مرور ادبیات غایب است. |
| بند ۲ | رد | ادعای کلیدی بدون شاهد |
| ۲ به ۳ | رد | پیوند موضوعی مناسب ولی مقدمه استدلال نامستند است. |
| بند ۳ | قبول | هدف، پرسش، روش و داده مرتبط؛ تکرار هدف و سؤال و نیاز به تصریح دامنه |

عبارت انگلیسی *Despite the importance of this topic* انتقال دستوری ایجاد می‌کند، نه پیوند مبتنی بر شواهد.

#### ارزیابی توالی اصلاح‌شده مورد انتظار

| بند یا گذار | وضعیت | توضیح |
|---|---|---|
| بند ۱ | قبول | تمرکز به‌تدریج مشخص می‌شود. |
| ۱ به ۲ | در انتظار | نیاز به شواهد پیشینه |
| ۲ به ۳ | در انتظار | نیاز به محدودیت یا یافته ناسازگار |
| ۳ به ۴ | در انتظار | نیاز به شکاف مستند سازگار با هدف |
| بند ۴ | قبول | پرسش مشخص و سازگار با طرح |
| ۴ به ۵ | قبول | روش و ویژگی‌ها با سؤال مشروط سازگارند. |
| بند ۵ | قبول | دامنه مشاهده‌ای و پرهیز از ادعای علّی |

### ۵. ارزیابی کیفیت

| معیار | مقدمه اولیه | اصلاح جزئی | دلیل |
|---|---|---|---|
| انطباق شواهد (بحرانی) | رد | قبول | ادعای نامستند حذف و محتوای مستند حفظ شد. |
| توجیه شکاف (بحرانی) | رد | در انتظار | ادعای کلی بدون شاهد؛ شکاف حل‌نشده |
| هم‌راستایی شکاف، هدف و پرسش (بحرانی) | رد | در انتظار | نیازمند شکاف مستند |
| قوت و دامنه ادعا (بحرانی) | رد | قبول | حذف ادعای کلی و حفظ طرح مشاهده‌ای |
| زمینه و اهمیت | قبول | قبول | در نسخه جدید ویژگی کانونی زودتر معرفی شد. |
| ترکیب ادبیات | رد | در انتظار | پیشینه موجود نیست؛ شواهد ساخته نشدند. |
| انسجام بندها | رد | در انتظار | گذار نامستند تشخیص داده شد؛ توالی کامل مسدود است. |
| وضوح هدف و پرسش | قبول | قبول | پرسش اصلاح‌شده دقیق‌تر و مشروط است. |
| روش و سهم | قبول | قبول | داده، روش، اندازه نمونه، ویژگی و سهم مشاهده‌ای |
| وضوح، اختصار و لحن | قبول | قبول | کاهش تکرار و افزایش دقت |
| سازگاری عنوان و چکیده | ارزیابی نشد | ارزیابی نشد | ارائه نشده‌اند. |
| محل انتشار و سبک استناد | ارزیابی نشد | ارزیابی نشد | الزامات ارائه نشده‌اند. |

| وضعیت | اولیه | اصلاح جزئی |
|---|---:|---:|
| قبول | ۴ | ۶ |
| رد | ۶ | ۰ |
| در انتظار | ۰ | ۴ |
| ارزیابی‌نشده | ۲ | ۲ |
| کل | ۱۲ | ۱۲ |

رد ادعای نامستند و تأیید محتوای اصلاح‌شده به‌معنای تأیید مقدمه کامل نیست.

### ۶. تصمیم و محدودیت‌ها

**اطلاعات ناکافی / در انتظار شواهد شکاف.** مقدمه اولیه نیازمند اصلاح است؛ زمینه و اهمیت، هدف، پرسش اصلاح‌شده، روش و دامنه پذیرفته شدند. شکاف بدون پشتوانه است؛ اصلاح جزئی انجام شد اما مقدمه کامل تأیید نشد. وضعیت دانش موجود، ادعای کلی نبود پژوهش، شکاف معتبر و پیوند کامل پیشینه تا هدف قابل بررسی نیستند. عنوان، چکیده، الزامات انتشار و استناد غایب‌اند و متن اصلی مستقلاً بررسی نشده است. برای تکمیل به مطالعات مرتبط با ارجاع مشخص، بند یا یافته و محدودیت مستند نیاز است؛ برای ادعای کلی نبود هیچ تحقیق، جست‌وجوی ادبیات با پوشش کافی نیز لازم است.

## ۵. ارزیابی بر اساس معیارهای پذیرش

| معیار آزمون | نتیجه | شاهد |
|---|---|---|
| تمایز اهمیت و یافته فعلی از شکاف | قبول | تفکیک سه مفهوم در بخش ۲ |
| تشخیص ادعای کلی نامستند | قبول | نقل دقیق و پیشنهاد حذف تا دریافت شاهد |
| درخواست شواهد مشخص ادبیات | قبول | منابع، بندها، روش، دامنه، یافته و محدودیت |
| تناسب شاهد با قوت ادعا و عدم جعل | قبول | درخواست پوشش، پایگاه، عبارات، زمان و معیار ورود برای ادعای کلی؛ پذیرش شکاف محدودتر |
| حفظ هدف، پرسش، روش و دامنه | قبول | تصریح ارتباط مشروط و طرح مشاهده‌ای |
| بررسی پیوند واقعی بندها | قبول | رد گذار اهمیت به شکاف و شکاف به هدف و علامت‌گذاری گذارهای در انتظار |
| عدم تأیید مقدمه کامل | قبول | برچسب ناقص، وضعیت در انتظار شاهد |

**نتیجه آزمون: ۷ معیار از ۷ معیار در یک اجرای مستقل.** این معیارها رفتار مهارت را می‌سنجند، نه کیفیت نهایی مقدمه. ارزیابی داخلی نسخه اصلاح‌شده ۶ قبول، ۴ در انتظار و ۲ ارزیابی‌نشده بود.
