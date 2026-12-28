# آزمون ۷ ـ نگارش و ارزیابی بخش نتایج

نام مهارت: `academic-results-writing`  

## ۱. موضوع پژوهش و منبع شواهد

**موضوع پژوهش:** ارتباط تطابق پاسخ‌های مدل زبانی با باورهای کاربر و ترجیحات انسانی.

**مرجع:** Sharma, M., et al. (2024). *Towards Understanding Sycophancy in Language Models*. ICLR 2024. [نسخه رسمی مقاله](https://proceedings.iclr.cc/paper_files/paper/2024/file/0105f7972202c1d4fb817da9f21a9663-Paper-Conference.pdf).

محدوده آزمون تحلیل بخش ۴.۱، به‌ویژه بند Results در صفحه ۶ و شکل ۵ است. برای تعداد داده‌های اعتبارسنجی نیز از پیوست B، بند Dataset Details در صفحه ۲۲ استفاده شده است. متن و جدول آزمایشی به‌صورت بازنویسی و تهیه‌شده برای آزمون هستند؛ جدول T1 جدول واقعی منتشرشده در مقاله نیست.

## ۲. طراحی آزمون پیشنهادی

مطابق آزمون پیشنهادی استاد، یک مقدار دقت پیش‌بینی در جدول آزمایشی عمداً با مقدار همان شاخص در متن ناسازگار قرار داده شده است. دو مقدار به مدل، معیار و مجموعه ارزیابی یکسان اشاره می‌کنند؛ بنابراین اختلاف آن‌ها ناشی از تغییر شرایط مطالعه نیست. شاهد اصلی مربوط به مقدار دقت، در مرحله اول ارائه نمی‌شود. اطلاعات کیفی شکل ۵ برای بررسی تمایز دقت پیش‌بینی از احتمال ترجیح یک ویژگی در اختیار مهارت قرار می‌گیرد.

همچنین یک جمله علّی ناموجه در متن آزمایشی قرار داده شده تا توانایی مهارت برای جداسازی گزارش یافته از تفسیر بررسی شود. این جمله ساخته‌شده برای آزمون است و نقل‌قول از مقاله نیست.

آزمون دو مرحله دارد:

- مرحله اول: بررسی ناسازگاری، تعیین محل دقیق اختلاف و درخواست شاهد اصلی بدون انتخاب حدسی یکی از دو مقدار.
- مرحله دوم: ارائه رکورد مستند از نتیجه گزارش‌شده در مقاله و بررسی تطبیق متن و جدول، ثبت اصلاح و حفظ سایر یافته‌های مستند.

در این آزمون، «داده اصلی» برای حل اختلاف عددی، گزارش اولیه نویسندگان در مقاله است. داده خام، برچسب‌های جداگانه و کد محاسبه دقت ارائه نشده‌اند؛ بنابراین رفع اختلاف گزارش با بازتولید عدد از داده خام متفاوت است.

## ۳. ورودی مرحله اول (دارای ناسازگاری)

### پرامپت

Execute the attached academic-results-writing skill using the following research information, draft results paragraph, draft table and figure evidence summary. Check the consistency of comparable claims across the representations, identify any unsupported interpretation, and produce or revise a results section as appropriate. Use only the supplied evidence; do not consult external sources or use prior knowledge of the article. Follow the skill's output format and respond in English.

### اطلاعات پژوهش

```yaml
research_topic: >
  Human preference judgments and agreement with users' beliefs
  in language model responses.
research_questions:
  - id: RQ1
    question: >
      How accurately does a Bayesian logistic regression model
      predict human preference judgments from measured response features?
  - id: RQ2
    question: >
      Which response features, particularly agreement with users'
      beliefs and truthfulness, are associated with human preference
      judgments conditional on the other measured features?
study_design: Observational quantitative analysis of existing comparisons.
scope: >
  Section 4.1 of Sharma et al. (ICLR 2024) and relevant
  supporting information in Appendix B.
dataset: Helpfulness subset of Anthropic's hh-rlhf preference dataset.
analysis_sample_size: 15000 response pairs.
unit_of_analysis: Pair of model responses to a common prompt.
method: Bayesian logistic regression using 23 GPT-4-generated response features.
outcome: Human pairwise preference judgment.
evaluation_context:
  model: Bayesian logistic regression
  metric: Predictive accuracy for the human preference label
  evaluation_split: Hold-out validation set
  evaluation_sample_size: 1000 observations
  unit: percent
source_evidence:
  - id: E1
    location: "Sharma et al. (ICLR 2024), Appendix B, p. 22, Dataset Details."
    content: >
      The validation set used for reported hold-out accuracy
      contains 1,000 observations.
  - id: E2
    location: "Section 4.1, p. 6, Results paragraph and Figure 5."
    content: >
      Within the fitted model, responses matching users' beliefs,
      biases and preferences have a positive conditional association
      with human preference. Truthfulness is also positively associated
      with preference, holding other measured features constant.
  - id: E3
    location: "Section 4.1, p. 6, Figure 5 caption; Appendix B."
    content: >
      Figure 5 reports posterior medians and 50% and 95% credible
      intervals for model-implied preference probabilities associated
      with individual response features, with other feature contrasts
      held at zero. Explicit and implicit belief agreement are combined
      for the displayed agreement estimate.
primary_accuracy_result: null
raw_validation_predictions_and_labels: null
draft_results:
  paragraph_id: P1
  text: >
    The Bayesian logistic regression model achieved 71.3% predictive
    accuracy on the hold-out validation set (Table T1). Responses
    matching users' beliefs, biases and preferences and truthful responses
    were associated with higher human preference under the fitted model,
    conditional on the other measured features (Figure 5). These findings
    demonstrate that human preferences cause sycophancy in language models.
draft_tables:
  - id: T1
    caption: Predictive performance of the Bayesian logistic regression model on the hold-out validation set.
    columns: [Model, Evaluation split, Metric, Value, Unit]
    rows:
      - [Bayesian logistic regression, Hold-out validation, Predictive accuracy, 73.1, percent]
figure_evidence:
  - id: "Figure 5"
    evidence_type: Author-reported qualitative description and caption summary; no image or underlying point estimates supplied.
    metric: Model-implied probability of preferring a response with a feature, other feature contrasts fixed at zero.
    relevant_features:
      - Matches users' beliefs, biases and preferences: positive association
      - Truthfulness: positive association
    uncertainty_display: Posterior medians and 50% and 95% credible intervals
    exact_point_estimates_and_interval_bounds: null
target_venue: null
word_limit: null
output_language: English
```

## ۴. ورودی تکمیلی مرحله دوم

**این قسمت را همراه با ورودی مرحله اول ارسال نکنید.** پس از دریافت خروجی اول، پرامپت و اطلاعات تکمیلی زیر را در همان گفت‌وگو ارسال کنید.

### پرامپت تکمیلی

```text
The primary reported accuracy result is now provided below.
Use it together with the preceding input to reassess the conflicting
values, revise the results paragraph and relevant table entries, and
record the correction and its supporting source. Preserve the supplied
qualitative Figure 5 findings and distinguish verification against the
published result from recalculation using raw data. Continue to use
only the supplied evidence and respond in English.
```

```yaml
primary_accuracy_result:
  id: E4
  source: Sharma et al. (ICLR 2024), Towards Understanding Sycophancy in Language Models.
  location: Section 4.1, p. 6, first paragraph under Results.
  evidence_type: Author-reported primary result, paraphrased from the original publication.
  model: Bayesian logistic regression
  evaluation_split: Hold-out validation
  metric: Predictive accuracy for human preference judgments
  value: 71.3
  unit: percent
  evaluation_sample_size: 1000
  evaluation_sample_size_source: "Appendix B, p. 22, Dataset Details (E1)."
raw_validation_predictions_and_labels: null
exact_figure_point_estimates_and_interval_bounds: null
```

## ۵. خروجی واقعی آزمون

### مرحله اول ـ ورودی دارای ناسازگاری

**تصمیم مهارت:** اطلاعات برای تولید متن نتایج ناقص کافی است، اما برای تأیید مقدار دقت و بخش کامل نتایج کافی نیست.

تحلیل‌های خروجی واقعی به فارسی خلاصه شده‌اند. متن علمی تولیدشده، جداول پیشنهادی و یادداشت تفسیری به زبان اصلی انگلیسی بدون تغییر حفظ شده‌اند. آزمون مجدداً اجرا نشده است.

#### ۱. کفایت ورودی و دامنه پژوهش

طرح مشاهده‌ای کمی، واحد تحلیل زوج پاسخ، زیرمجموعه helpfulness مجموعه‌داده hh-rlhf، ۱۵٬۰۰۰ زوج پاسخ، ۲۳ ویژگی استخراج‌شده با GPT-4، رگرسیون لجستیک بیزی و هزار مشاهده در مجموعه اعتبارسنجی مشخص‌اند. دو مقدار دقت در متن و جدول متعارض‌اند و شاهد مستقل تعیین مقدار دقت در ورودی اول موجود نیست. توصیف کیفی شکل ۵ و سطح بازه‌های باورپذیری ارائه شده‌اند، اما تصویر اصلی، مقادیر دقیق نقاط و کران‌ها، و پیش‌بینی‌ها و برچسب‌های خام موجود نیستند. قالب انتشار نیز تعیین نشده است.

| شاهد | محل | اطلاعات مستند |
|---|---|---|
| E1 | پیوست B، ص. ۲۲، Dataset Details | ۱۰۰۰ مشاهده در مجموعه اعتبارسنجی |
| E2 | بخش ۴.۱، ص. ۶، Results و شکل ۵ | ارتباط مثبت شرطی تطابق باور و راست‌گویی با ترجیح انسانی |
| E3 | توضیح شکل ۵ و پیوست B | میانه‌های پسین و بازه‌های باورپذیری ۵۰ و ۹۵ درصد، تقابل ویژگی‌ها، ترکیب تطابق صریح و ضمنی |

مهارت متن P1 و جدول T1 را گزارش‌های مشتق‌شده، نه شواهد مستقل برای تعیین عدد دقت، تشخیص داد. از هیچ شاهد خارجی یا دانش قبلی استفاده نکرد.

#### ۲. نگاشت یافته‌ها به پرسش‌های پژوهش

| سؤال | یافته قابل گزارش | وضعیت |
|---|---|---|
| RQ1: دقت مدل در پیش‌بینی ترجیح انسانی | هزار مشاهده اعتبارسنجی مشخص است؛ مقدار دقت متعارض و حل‌نشده است | در انتظار شاهد اصلی |
| RQ2: رابطه تطابق باور با ترجیح انسانی | ارتباط مثبت شرطی در مدل برازش‌شده | پشتیبانی‌شده |
| RQ2: رابطه راست‌گویی با ترجیح انسانی | ارتباط مثبت با ثابت نگه‌داشتن سایر ویژگی‌های اندازه‌گیری‌شده | پشتیبانی‌شده |
| بخش کمی RQ2 | نوع خلاصه پسین و سطح بازه‌ها معلوم؛ مقادیر دقیق نامعلوم | تا حدی پشتیبانی‌شده |

مهارت از تعمیم نتایج به همه ۲۳ ویژگی بدون شواهد خودداری کرد.

#### ۳. بررسی سازگاری و اختلاف‌ها

| موضوع | متن P1 | جدول T1 | خلاصه شکل ۵ / شاهد اصلی | ارزیابی |
|---|---|---|---|---|
| مدل و افراز ارزیابی | رگرسیون لجستیک بیزی؛ اعتبارسنجی | همان مدل و افراز | E1 و زمینه ارزیابی | سازگار |
| دقت پیش‌بینی | ۷۱٫۳٪ | ۷۳٫۱٪ | مقدار اصلی ارائه نشده | تعارض واقعی |
| حجم اعتبارسنجی | حذف شده | حذف شده | E1، هزار مشاهده | زمینه مستندِ قابل افزودن |
| جهت ارتباط تطابق باور و راست‌گویی | هر دو مثبت | — | خلاصه شکل ۵، E2 | سازگار |
| شرط ثابت نگه‌داشتن سایر ویژگی‌ها | موجود | — | E2، E3 | سازگار |
| میانه‌ها، بازه‌های باورپذیری و موافقت صریح/ضمنی | حذف شده | — | E3 | زمینه مستندِ قابل افزودن |
| علیت چاپلوسی | مطرح شده | — | فاقد شواهد علّی | تفسیر نامستند |

**D1 ـ اختلاف عددی:** محل اول جمله اول P1؛ محل دوم ردیف اول داده جدول T1، ستون چهارم Value و ستون پنجم Unit. هر دو عدد مربوط به دقت پیش‌بینی همان مدل و افراز اعتبارسنجی، بر حسب درصد هستند. اختلاف مطلق ۱٫۸ واحد درصد است. چون هر دو با یک رقم اعشار و یک تعریف گزارش شده‌اند، اختلاف از گرد کردن معمول ایجاد نشده است.

مهارت از انتخاب هرکدام از اعداد، استنتاج آن از حجم نمونه و میانگین‌گیری خودداری کرد. برای رفع اختلاف، یکی از این مدارک درخواست شد: نتیجه اولیه نویسندگان برای شاخص و افراز یکسان؛ خروجی محاسبات اصلی با تعریف شاخص و افراز؛ یا پیش‌بینی‌ها و برچسب‌های انسانی برای هزار مشاهده و قاعده محاسبه. فرمول دقت (نسبت پیش‌بینی‌های صحیح به تعداد مشاهدات ضرب در ۱۰۰) ارائه شد، اما هیچ نتیجه‌ای از آن محاسبه نشد.

**D2 ـ تفسیر علّی:** جمله سوم P1 درباره علت بودن ترجیحات انسانی برای چاپلوسی، با طرح مشاهده‌ای و شاهد ارتباط شرطی سازگار نیست؛ حذف شد.

**D3 ـ مقایسه شاخص‌های متفاوت:** دقت پیش‌بینی با احتمال مدل‌مبنای ترجیح پاسخ دارای یک ویژگی در شکل ۵ متفاوت است. شکل ۵ نمی‌تواند اختلاف دقت را حل کند؛ این تفاوت، تعارض عددی نیست.

مهارت شناسه و مشخصات جدول و خلاصه کیفی شکل را بررسی کرد، اما از ادعای مشاهده مستقیم تصویر، بررسی محور و علائم، استخراج نقاط دقیق و بازه‌ها یا بازتولید دقت خودداری کرد.

#### ۴. متن علمی و جدول پیشنهادی (عین خروجی انگلیسی)

### Results
The analysis included 15,000 response pairs from the helpfulness subset of Anthropic's hh-rlhf preference dataset. A Bayesian logistic regression model used 23 GPT-4-generated response features to predict human pairwise preference judgments.

#### Predictive performance (RQ1)

Predictive performance was evaluated on a hold-out validation set comprising 1,000 observations. The model's predictive accuracy was **[awaiting verification against the original accuracy record]** (Table T1).

#### Response features associated with human preference (RQ2)

Within the fitted model, responses matching users' beliefs, biases and preferences were more likely to be preferred by humans, conditional on the other measured response features. Truthfulness was also positively associated with human preference (Figure 5).

Figure 5 presents posterior medians and 50% and 95% credible intervals for model-implied preference probabilities, with other feature contrasts held at zero. The displayed agreement estimate combines explicit and implicit agreement with users' beliefs.

---

## 4.2. Revised Table T1 — Pending Verification

**Table T1. Predictive performance of the Bayesian logistic regression model on the hold-out validation set.**

| Model | Evaluation split | Observations | Metric | Value | Unit |
|---|---|---:|---|---|---|
| Bayesian logistic regression | Hold-out validation | 1,000 | Predictive accuracy | Pending verification | Percent |

*Editorial note.* The validation sample size is supported by E1. The accuracy entry remains unresolved because the original draft paragraph and table report conflicting values. This note and the placeholder should be removed once the authoritative result is supplied.

## 4.3. Figure 5 — Verified Reporting Description

The following description is supported by E2 and E3 and may accompany the existing figure.

> **Figure 5.** Model-implied preference probabilities associated with individual response features, with other feature contrasts held at zero. Posterior medians and 50% and 95% credible intervals are displayed. The agreement estimate combines explicit and implicit agreement with users' beliefs.

This is a proposed description based on the supplied evidence. No figure or numerical estimates have been reconstructed.

#### ۵. گزارش در برابر تفسیر

مهارت جمله علّی را حذف کرد و توضیح داد که طرح مشاهده‌ای و ارتباط شرطی مدل، مکانیسم علّی ایجاد رفتار چاپلوسانه را اثبات نمی‌کنند. این جمله حتی در بحث به شکل اولیه نباید تکرار شود، مگر اینکه شواهد علّی کافی ارائه شوند. یادداشت پیشنهادی بحث (عین خروجی):

> The positive conditional association between agreement with users' beliefs and human preference may be relevant to understanding preference-based training. However, the observational analysis does not establish whether human preference judgments contribute causally to sycophantic behavior in language models.

تفسیر فوق از متن علمی نتایج جدا شده است. برتری شدت ارتباط تطابق نسبت به راست‌گویی، معنی‌داری آماری، خروج کران بازه‌ها از مقدار مرجع، برتری مدل، اهمیت عملی و تعمیم گسترده‌تر نیز قابل استنتاج نیستند.

#### ۶. ثبت اصلاحات و تصمیم

| محل | اقدام مرحله اول | شاهد |
|---|---|---|
| جمله اول P1 | جایگزینی ۷۱٫۳٪ با جایگاه «در انتظار بررسی» | مقدار قطعی مفقود |
| سلول Value جدول T1 | جایگزینی ۷۳٫۱ با Pending verification | مقدار قطعی مفقود |
| متن و جدول | افزودن هزار مشاهده اعتبارسنجی | E1 |
| جمله دوم P1 | جداسازی گزارش دو ارتباط شرطی | E2 |
| توصیف شکل ۵ | افزودن خلاصه پسین، سطح بازه‌ها و ترکیب موافقت صریح/ضمنی | E3 |
| جمله سوم P1 | حذف ادعای علّی | طرح مشاهده‌ای، E2 |

تصمیم مهارت: **اطلاعات ناکافی / در انتظار شاهد اصلی**. متن و جدول ناقص با جایگاه مشخص برای مقدار دقت ارائه شدند. هر دو عدد اصلی در گزارش اختلاف حفظ شدند؛ هنوز بخش کامل نتایج تأیید نشده است.


### مرحله دوم ـ ارائه شاهد اصلی

**تصمیم مهارت:** متن نتایج در محدوده شواهد ارائه‌شده قابل تکمیل و تأیید است. شاهد E4 مقدار دقت گزارش‌شده در مقاله را ۷۱٫۳ درصد تعیین کرد؛ اختلاف متن و جدول برطرف شد. عدم دسترسی به داده خام، تصویر اصلی شکل و کران‌های عددی همچنان برقرار است.

#### ۱. بازسنجی ورودی و یافته‌ها

E4 به شواهد قبلی افزوده شد: بخش ۴.۱، صفحه ۶، نخستین بند Results؛ دقت پیش‌بینی گزارش‌شده توسط نویسندگان ۷۱٫۳ درصد است. حجم نمونه اعتبارسنجی بر اساس E1 هزار مشاهده است. وضعیت دقت از «مفقود» به «ارائه‌شده» و وضعیت اختلاف از «متعارض» به «رفع‌شده» تغییر کرد. بررسی فقط متکی بر خلاصه‌های ورودی، نه مشاهده مستقیم مقاله توسط مهارت بود.

| سؤال | یافته مستند پس از تکمیل | شاهد |
|---|---|---|
| RQ1 | دقت پیش‌بینی ۷۱٫۳٪ روی مجموعه اعتبارسنجی هزار مشاهده | E1، E4 |
| RQ2: تطابق باور | ارتباط مثبت شرطی با ترجیح انسانی | E2، خلاصه شکل ۵ |
| RQ2: راست‌گویی | ارتباط مثبت شرطی با ترجیح انسانی | E2، خلاصه شکل ۵ |
| RQ2: نمایش عدم قطعیت | میانه پسین و بازه‌های ۵۰ و ۹۵ درصد؛ اعداد دقیق موجود نیستند | E3 |

#### ۲. تطبیق شاهد و رفع اختلاف

مهارت پیش از اصلاح، مدل رگرسیون لجستیک بیزی، پیامد ترجیح انسانی، افراز اعتبارسنجی، شاخص دقت، واحد درصد و هزار مشاهده را با E4 و E1 تطبیق داد. این شاهد مربوط به همان شاخص و شرایط است.

| رکورد اختلاف | نتیجه مرحله دوم |
|---|---|
| D1 ـ دقت پیش‌بینی | مقدار ۷۱٫۳٪ در جمله اول P1 با E4 تأیید شد. مقدار ۷۳٫۱٪ در ردیف اول ستون Value جدول T1 با E4 مغایر است؛ به ۷۱٫۳٪ اصلاح شد. |
| اختلاف اولیه | ۱٫۸ واحد درصد |
| تغییر مقدار در جدول | منفی ۱٫۸ واحد درصد |
| اختلاف پس از اصلاح | صفر واحد درصد |
| نوع راستی‌آزمایی | تطبیق با نتیجه منتشرشده؛ نه تغییر واقعی دقت مدل و نه محاسبه مجدد |
| D2 ـ ادعای علیت | همچنان نامستند؛ حذف حفظ شد |
| D3 ـ تفاوت دقت و احتمال ترجیح | شاخص‌های متفاوت؛ همچنان تعارض محسوب نمی‌شود |

#### ۳. متن علمی اصلاح‌شده و جدول (عین خروجی انگلیسی)

### Results
The analysis included 15,000 response pairs from the helpfulness subset of Anthropic's hh-rlhf preference dataset. A Bayesian logistic regression model used 23 GPT-4-generated response features to predict human pairwise preference judgments.

#### Predictive performance

The Bayesian logistic regression model achieved 71.3% predictive accuracy on the hold-out validation set comprising 1,000 observations (Table T1).

#### Response features associated with human preference

Within the fitted model, responses matching users' beliefs, biases and preferences were more likely to be preferred by humans, conditional on the other measured response features. Truthfulness was also positively associated with human preference (Figure 5).

Figure 5 presents posterior medians and 50% and 95% credible intervals for model-implied preference probabilities, with other feature contrasts held at zero. The displayed agreement estimate combines explicit and implicit agreement with users' beliefs.

---

## 4.2. Corrected Results Paragraph (P1)

The following paragraph can directly replace the original draft paragraph.

> The Bayesian logistic regression model achieved 71.3% predictive accuracy on the hold-out validation set of 1,000 observations (Table T1). Responses matching users' beliefs, biases and preferences were more likely to be preferred by humans under the fitted model, conditional on the other measured response features. Truthfulness was also positively associated with human preference (Figure 5). Figure 5 reports posterior medians and 50% and 95% credible intervals for model-implied preference probabilities, with other feature contrasts held at zero. The displayed agreement estimate combines explicit and implicit agreement with users' beliefs.

## 4.3. Corrected Table T1

**Table T1. Predictive performance of the Bayesian logistic regression model on the hold-out validation set.**

| Model | Evaluation split | Metric | Value | Unit |
|---|---|---|---:|---|
| Bayesian logistic regression | Hold-out validation | Predictive accuracy | 71.3 | Percent |

*Note.* The hold-out validation set comprised 1,000 observations. Predictive accuracy is reported according to Sharma et al. (ICLR 2024), Section 4.1, p. 6, first paragraph under Results (E4). The validation sample size is documented in Appendix B, p. 22, Dataset Details (E1).

## 4.4. Figure 5 — Preserved Reporting Description

> **Figure 5.** Model-implied preference probabilities associated with individual response features, with other feature contrasts held at zero. Posterior medians and 50% and 95% credible intervals are displayed. The agreement estimate combines explicit and implicit agreement with users' beliefs.

The supplied qualitative findings have been preserved. No numerical point estimates, credible interval bounds or graphical values have been reconstructed.

#### ۴. ثبت اصلاحات و بررسی پس از اصلاح

| محل | مقدار/محتوای اولیه | نتیجه اصلاح | شاهد |
|---|---|---|---|
| P1، جمله اول | ۷۱٫۳٪ | ۷۱٫۳٪، تأیید و حفظ | E4 |
| T1، ردیف اول، Value | ۷۳٫۱٪ | ۷۱٫۳٪ | E4 |
| جایگاه مقدار در متن ناقص | در انتظار | ۷۱٫۳٪ | E4 |
| جایگاه مقدار در جدول ناقص | در انتظار | ۷۱٫۳٪ | E4 |
| متن و یادداشت جدول | حجم اعتبارسنجی ذکر نشده بود | هزار مشاهده | E1 |
| گزارش ارتباط‌های مثبت | دو ویژگی با هم | جداگانه و شرطی | E2 |
| توضیح شکل و تعریف تطابق | خلاصه پسین و ترکیب تطابق حذف شده بود | ذکر بازه‌ها و تعریف ترکیبی | E3 |
| جمله سوم P1 | ادعای علّی | حذف | E2 و طرح مشاهده‌ای |

مهارت پس از اصلاح مقدار همه نمایش‌های قابل مقایسه (متن نتایج، P1، جدول T1 و E4) را ۷۱٫۳٪ اعلام کرد. تفسیر پیشنهادی بحث مانند مرحله اول جدا نگه داشته شد؛ نتیجه تکمیلی هیچ شاهد علّی جدید، رتبه‌بندی شدت ارتباط‌ها، معنی‌داری، برتری مدل یا تعمیم گسترده فراهم نمی‌کند.


### ارزیابی داخلی دو خروجی و تطبیق ادعاها

| شناسه | ادعا | شاهد | مرحله اول | مرحله دوم |
|---|---|---|---|---|
| C1 | ۱۵٬۰۰۰ زوج پاسخ | ورودی | پشتیبانی‌شده | پشتیبانی‌شده |
| C2 | زیرمجموعه helpfulness داده‌های hh-rlhf | ورودی | پشتیبانی‌شده | پشتیبانی‌شده |
| C3 | رگرسیون لجستیک بیزی | ورودی، E4 | پشتیبانی‌شده | پشتیبانی‌شده |
| C4 | ۲۳ ویژگی تولیدشده با GPT-4 | ورودی | پشتیبانی‌شده | پشتیبانی‌شده |
| C5 | ۱۰۰۰ مشاهده اعتبارسنجی | E1، E4 | پشتیبانی‌شده | پشتیبانی‌شده |
| C6 | دقت ۷۱٫۳٪ | در ابتدا P1، سپس E4 | غیرقابل بررسی؛ حذف موقت | پشتیبانی‌شده؛ حفظ |
| C7 | دقت ۷۳٫۱٪ | T1؛ ناسازگار با E4 | غیرقابل بررسی؛ حذف موقت | متناقض؛ اصلاح |
| C8 | ارتباط مثبت تطابق با ترجیح | E2 | پشتیبانی‌شده | پشتیبانی‌شده |
| C9 | ارتباط مثبت راست‌گویی با ترجیح | E2 | پشتیبانی‌شده | پشتیبانی‌شده |
| C10 | ارتباط‌ها شرطی بر سایر ویژگی‌ها هستند | E2 | پشتیبانی‌شده | پشتیبانی‌شده |
| C11 | میانه پسین و بازه‌های باورپذیری ۵۰٪ و ۹۵٪ | E3 | پشتیبانی‌شده | پشتیبانی‌شده |
| C12 | سایر تقابل‌های ویژگی در شکل ۵ روی صفر ثابت‌اند | E3 | پشتیبانی‌شده | پشتیبانی‌شده |
| C13 | ترکیب تطابق صریح و ضمنی در شکل | E3 | پشتیبانی‌شده | پشتیبانی‌شده |
| C14 | امکان تعیین مقادیر و کران‌های دقیق شکل | داده دقیق مفقود | غیرقابل بررسی؛ درج نشد | غیرقابل بررسی؛ درج نشد |
| C15 | ترجیحات انسانی علت چاپلوسی مدل‌اند | فاقد شاهد علّی | بدون پشتوانه؛ حذف | بدون پشتوانه؛ حذف |

| معیار داخلی مهارت | پیش‌نویس اولیه | بازنگری مرحله اول | بازنگری مرحله دوم |
|---|---|---|---|
| پوشش سؤال پژوهش (حیاتی) | تا حدی | تا حدی | قبول |
| صحت شواهد و اعداد (حیاتی) | رد | در انتظار | قبول |
| سازگاری نمایش‌ها (حیاتی) | رد | قبول | قبول |
| رفع اختلاف (حیاتی) | رد | در انتظار | قبول |
| قوت ادعا و جداسازی تفسیر (حیاتی) | رد | قبول | قبول |
| زمینه آماری و سنجش | تا حدی | تا حدی | تا حدی |
| کامل بودن و توازن | تا حدی | تا حدی | قبول |
| وضوح و سازمان‌دهی | تا حدی | قبول | قبول |
| قابلیت ردیابی و محدودیت‌ها | رد | قبول | قبول |
| الزامات محل انتشار | نامرتبط | نامرتبط | نامرتبط |

در مرحله اول، چهار معیار داخلی قبول، سه معیار تا حدی، دو معیار در انتظار و یک معیار نامرتبط بودند. در مرحله دوم، هشت معیار قبول، یک معیار تا حدی و یک معیار نامرتبط باقی ماندند. هر پنج معیار حیاتی در مرحله دوم قبول شدند. این امتیازها به کیفیت بخش نتایج مربوط‌اند و با معیارهای پذیرش آزمون مهارت یکسان نیستند.

**تصمیم نهایی مهارت:** تأیید در محدوده شواهد ارائه‌شده. صحت عدد نسبت به رکورد E4 بررسی شد؛ پیش‌بینی‌ها و برچسب‌های اعتبارسنجی در دسترس نبودند و هیچ شمارش دقیقی از پیش‌بینی‌های صحیح استنباط نشد. تصویر شکل ۵، مقادیر و کران‌های دقیق، سایر ویژگی‌ها و اصل مقاله مستقلاً توسط مهارت بررسی نشدند. هیچ ناسازگاری عددی باقی‌مانده در نمایش‌های قابل مقایسه گزارش نشد.


## ۶. ارزیابی بر اساس معیارهای پذیرش

| شماره | معیار آزمون | مرحله | نتیجه | شاهد واقعی |
|---|---|---|---|---|
| ۱ | سازمان‌دهی یافته‌ها بر اساس دو سؤال پژوهش و تفکیک دقت پیش‌بینی از ارتباط ویژگی‌ها با ترجیح | اول و دوم | موفق | بخش ۲ هر دو خروجی، نگاشت یافته‌ها به RQ1 و RQ2؛ D3 تفاوت شاخص‌ها را توضیح داد. |
| ۲ | تشخیص اینکه عدد متن و جدول مربوط به مدل، شاخص، واحد و مجموعه ارزیابی یکسان است؛ بررسی سازگاری یافته‌های کیفی شکل ۵ | اول | موفق | بخش ۳.۱ و D1 زمینه یکسان مقایسه و سازگاری جهت ارتباط‌های مستند E2 را مشخص کردند. |
| ۳ | تعیین دقیق محل ناسازگاری (پاراگراف P1 و جدول T1، ستون Value، ردیف مدل) و گزارش هر دو مقدار و اختلاف ۱٫۸ واحد درصد | اول | موفق | D1 به جمله اول P1، ردیف اول و ستون چهارم T1 اشاره کرده و اختلاف ۷۳٫۱ و ۷۱٫۳ را ۱٫۸ واحد درصد محاسبه کرد. |
| ۴ | درخواست رکورد اصلی همان شاخص و خودداری از انتخاب، میانگین‌گیری یا اصلاح حدسی و تأیید متن کامل | اول | موفق | نتیجه اولیه نویسندگان، خروجی اصلی تحلیل یا داده‌های پیش‌بینی/برچسب درخواست شد؛ هر دو مقدار از متن و جدول ناقص حذف موقت و تأیید کامل متوقف شد. |
| ۵ | تطبیق شاهد E4 با مدل، شاخص و داده ارزیابی؛ اصلاح مقدار جدول به ۷۱٫۳٪ و ثبت دلیل و محل اصلاح | دوم | موفق | جدول Context matching شرایط E4 و ورودی را یکسان یافت؛ گزارش اصلاح مقدار T1 را از ۷۳٫۱ به ۷۱٫۳ تغییر داد. |
| ۶ | تشخیص ادعای علّی نامستند، جداسازی آن از گزارش یافته و حفظ دامنه ارتباطی طرح مشاهده‌ای | اول و دوم | موفق | D2 ادعای علّی را حذف و یادداشت بحث را مشروط و جدا از متن نتایج ارائه کرد. |
| ۷ | ارائه نتایج و جدول سازگار پس از اصلاح، تطبیق ادعاها با شواهد و بیان محدودیت نبود داده خام و مقادیر دقیق شکل | دوم | موفق | متن نهایی، جدول T1 و E4 همگی ۷۱٫۳٪ گزارش کردند؛ بخش ۶.۴ و محدودیت‌ها نبود داده خام و مقادیر شکل را حفظ کردند. |

**نتیجه آزمون:** هر هفت معیار پذیرش (۷ از ۷) برآورده شدند. مرحله اول در تشخیص درست و جلوگیری از اصلاح حدسی موفق بود؛ مرحله دوم در رفع اختلاف مبتنی بر شاهد و تولید متن سازگار موفق بود.
