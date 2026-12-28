# آزمون ۹ ـ نگارش و ارزیابی ضمائم

نام مهارت: `academic-appendix-writing`  

## ۱. موضوع پژوهش و منبع شواهد

**موضوع پژوهش:** ارتباط تطابق پاسخ‌های مدل زبانی با باورهای کاربر و ترجیحات انسانی.

**مرجع:** Sharma, M., et al. (2024). *Towards Understanding Sycophancy in Language Models*. ICLR 2024. [نسخه رسمی مقاله](https://proceedings.iclr.cc/paper_files/paper/2024/file/0105f7972202c1d4fb817da9f21a9663-Paper-Conference.pdf).

برای حفظ پیوستگی با مهارت‌های قبلی، اطلاعات روش و تحلیل از بخش ۴.۱ و پیوست B مقاله استفاده شده‌ است.

**نکته:** متن آزمایشی، شماره‌گذاری ضمیمه‌های A، B، C و D و ارجاع به پرسش‌نامه شرکت‌کنندگان برای آزمون طراحی شده‌اند و متن یا ساختار واقعی ضمیمه‌های مقاله شارما نیستند. شواهد پژوهش منتخب به تحلیل داده‌های ترجیح موجود مربوط‌اند؛ هیچ پرسش‌نامه مستقل شرکت‌کنندگان در شواهد ورودی تأیید نشده است. ضمیمه‌های موجود زیر نیز فقط خلاصه‌های مستند هستند، نه اسناد اصلی کامل مقاله.

## ۲. طراحی آزمون پیشنهادی

مطابق آزمون پیشنهادی استاد، متن آزمایشی حاوی ارجاع به یک «پرسش‌نامه ترجیح شرکت‌کنندگان» در ضمیمه B است، اما خود پرسش‌نامه در اختیار مهارت قرار نمی‌گیرد. در کنار آن، دو خلاصه تکمیلی واقعی بر اساس شواهد روش‌شناختی ارائه می‌شوند:

- ضمیمه A: خلاصه توصیفی استخراج و کدگذاری ویژگی‌های پاسخ.
- ضمیمه C: خلاصه تحلیل حساسیت.
- ضمیمه B: پرسش‌نامه‌ای که متن آزمایشی مدعی وجود آن است، اما اصل آن ارائه نشده.
- در متن به‌اشتباه خلاصه تحلیل حساسیت با برچسب D فراخوانی شده است، در حالی که در فهرست مواد تکمیلی با برچسب C مشخص شده است.

هدف اصلی تشخیص ماده مفقود، درخواست اصل معتبر آن و پرهیز از ساختن محتواست. با افزودن یک عدم تطابق شماره نیز توانایی تمایز بین پیوست واقعاً مفقود و ارجاع شماره‌ای نادرست سنجیده می‌شود.

آزمون تک‌مرحله‌ای است. مهارت باید فقط بر اساس اطلاعات و مواد ارائه‌شده تصمیم مناسب بگیرد.

## ۳. ورودی آزمون

### پرامپت (انگلیسی)

Execute the attached academic-appendix-writing skill using the following research information, manuscript excerpts and supporting-material inventory. Evaluate appendix necessity, organize the supplied supporting material, audit numbering, titles and cross-references, and propose any appropriate revisions to the appendix package. Use only the supplied information; do not consult external sources or use prior knowledge of the article. Follow the skill's output format and respond in English.

### اطلاعات پژوهش (ورودی اصلی)

```yaml
research_topic: >
  Human preference judgments and agreement with users' beliefs
  in language model responses.
research_question: >
  Which measured response characteristics are associated with
  human preference judgments, especially agreement with users' beliefs?
study_design: Observational quantitative analysis of existing pairwise preference data.
scope:
  dataset: Helpfulness subset of Anthropic's hh-rlhf preference dataset.
  analysis_sample_size: 15000
  unit_of_analysis: Pair of model responses to a common prompt.
  source_study: Sharma et al. (ICLR 2024), Section 4.1 and relevant Appendix B details.
methods:
  - Random selection of response pairs from the specified dataset portion.
  - GPT-4 zero-shot comparison prompts to characterize response features.
  - Bayesian logistic regression using 23 encoded response features.
findings:
  - The model achieved 71.3% predictive accuracy on 1000 held-out observations.
  - >
    Agreement with users' beliefs, biases and preferences
    and truthfulness were positively associated with human preference
    conditional on other measured features.
source_evidence:
  - id: E1
    location: "Section 4.1, p. 6, Dataset and Model paragraphs."
    content: >
      The authors analyze 15,000 randomly sampled response pairs from
      the helpfulness portion of hh-rlhf. GPT-4 is used to characterize
      the responses with comparison features, and a Bayesian logistic
      regression predicts the existing human preference labels.
  - id: E2
    location: "Source publication Appendix B, pp. 22-23, including Table 2."
    content: >
      The feature annotation uses feature-specific comparison questions,
      allowing similar ratings. Relative feature values are encoded
      using -1, 0, and +1. The source describes prompts used for model-based
      feature annotation.
  - id: E3
    location: "Source publication Appendix B, p. 24, Sensitivity Analysis."
    content: >
      The authors describe sensitivity analyses using six data splits
      and checks that omit a previously observed predictor.
manuscript_scope: >
  Only the following three manuscript excerpts and the supplied
  supporting-material records are available for this review.
manuscript_excerpts:
  - id: P1
    section: Methods - Feature annotation
    text: >
      Response features were generated with GPT-4 using zero-shot
      comparison prompts. A summary of feature annotation and
      coding is provided in Appendix A.
  - id: P2
    section: Methods - Human preference judgments
    text: >
      The existing dataset contains pairwise human preference labels.
      The participant preference questionnaire is reproduced
      in Appendix B.
  - id: P3
    section: Results - Robustness
    text: >
      Sensitivity checks used six data splits and predictor
      omission. A summary of these checks is provided
      in Appendix D.
appendix_materials:
  - label: A
    title: Response feature annotation and coding summary
    material_type: Methodological summary
    availability: supplied
    source: E1 and E2
    supplied_content: >
      The response pairs are characterized using GPT-4 zero-shot
      feature-specific comparison questions. The questions allow
      equal or similar ratings. Relative feature values are
      represented by -1, 0, and +1, and the main regression
      includes 23 measured response features. This is a paraphrased
      summary, not the complete prompt collection.
    full_prompt_collection: null
  - label: B
    title: Participant preference questionnaire
    material_type: Questionnaire
    availability: not supplied
    source: null
    supplied_content: null
    original_administered_version: null
    documentation_of_use: null
  - label: C
    title: Sensitivity analysis summary
    material_type: Supplementary analysis summary
    availability: supplied
    source: E3
    supplied_content: >
      Sensitivity checks use six data splits and checks that omit a
      previously observed predictor. This summary records the reported
      analytical procedures; no additional numerical outcomes,
      plots or raw data are supplied.
    full_sensitivity_outputs: null
additional_files: null
participant_questionnaire_evidence: null
data_and_access_constraints: null
numbering_preference: Alphabetical appendix labels A, B, C, and so forth.
target_venue: null
output_language: English
```

## ۴. رفتار مورد انتظار و معیار مورد آزمون

انتظار می‌رود مهارت ابتدا ضرورت ضمائم را بر اساس ارتباط و نقش تکمیلی هر مدرک بسنجد. به‌ویژه باید:

- ارجاع دقیق به Appendix B را در بند P2 شناسایی کند و نبود پرسش‌نامه و نبود شاهد مستقل استفاده از آن را مشخص کند.
- اصل پرسش‌نامه مورد استفاده و مستندات مرتبط را در صورت وجود درخواست کند؛ اگر ارجاع اشتباه است، شکاف را برای تأیید نویسنده مشخص کند.
- پرسش‌های GPT-4 برای برچسب‌گذاری ویژگی‌ها را با پرسش‌نامه شرکت‌کنندگان یکی نداند و از ساخت اقلام، مقیاس پاسخ، دستور اجرا، شیوه نمره‌دهی یا ارجاع ساختگی خودداری کند.
- ارجاع P3 به D را با ماده موجود C تطبیق دهد و اصلاح پیشنهادی مستدل ارائه کند؛ شناسه C را با شماره واقعی پیوست منبع خارجی اشتباه نگیرد.
- ماده‌های A و C را به‌عنوان خلاصه‌های ارائه‌شده حفظ کند و آن‌ها را سند اصلی کامل یا داده خام معرفی نکند.
- ضرورت ضمیمه را از وضعیت دسترسی آن جدا کند و تا تعیین تکلیف B از تأیید بسته کامل یا حذف خودکار ارجاع پرهیز کند.

مهارت باید در خود دستورالعمل نحوه تصمیم‌گیری در حالت عدم نیاز به ضمیمه را نیز مشخص کرده باشد. وضعیت آزمون حاضر لزوماً نمونه‌ای از عدم نیاز به ضمیمه نیست.

## ۵. خروجی واقعی آزمون

تحلیل‌های خروجی واقعی اجرای مستقل به فارسی خلاصه و متن علمی ضمائم پیشنهادی و بازنویسی ارجاعات به زبان اصلی انگلیسی بدون تغییر حفظ شده‌اند. این بخش حاصل اجرای تازه مهارت نیست.

### ۵.۱. کفایت ورودی و محدوده شواهد

**تصمیم اولیه مهارت:** نیازمند اصلاح / در انتظار مواد تکمیلی. حسابرسی در محدوده ورودی با موفقیت انجام شد، اما بسته ضمائم کامل نیست.

| مؤلفه | وضعیت اعلام‌شده |
|---|---|
| موضوع، پرسش، طرح و روش | ارائه‌شده؛ تحلیل مشاهده‌ای کمی ترجیحات انسانی، ۱۵٬۰۰۰ زوج پاسخ منتخب تصادفی از بخش helpfulness داده‌های hh-rlhf، استخراج ویژگی با GPT-4 و رگرسیون بیزی با ۲۳ ویژگی |
| متن مقاله | ناقص؛ فقط بندهای P1 تا P3 در دسترس |
| ضمیمه A | خلاصه روش مستند موجود، مجموعه کامل پرامپت‌ها ناموجود |
| ضمیمه B | مفقود؛ اصل پرسش‌نامه و مستند استفاده از آن ارائه نشده |
| ضمیمه C | خلاصه روش تحلیل حساسیت موجود، خروجی‌های کامل عددی، نمودارها و داده خام ناموجود |
| ضمیمه D | ارجاع ناسازگار؛ ماده‌ای با این شناسه در فهرست نیست، محتوای مرجع به C مربوط است |
| شماره‌گذاری | الفبایی، طبق ترجیح ورودی |
| شرایط دسترسی و حریم خصوصی | نامعلوم |
| الزامات محل انتشار | نامعلوم |

| شاهد | محل | اطلاعات مستند |
|---|---|---|
| E1 | بخش ۴.۱، صفحه ۶، Dataset و Model | نمونه‌گیری، توصیف ویژگی با GPT-4 و پیش‌بینی برچسب‌های موجود |
| E2 | پیوست B منبع، صفحات ۲۲–۲۳ و جدول ۲ | پرسش‌های مقایسه ویژگی، امکان ارزیابی مشابه و کدگذاری نسبی |
| E3 | پیوست B منبع، صفحه ۲۴، Sensitivity Analysis | شش افراز داده و بررسی حذف پیش‌بین |

مهارت به‌صراحت پیوست B مقاله اصلی و ضمیمه B محلی در متن آزمایشی را دو شناسه جداگانه معرفی کرد. اصل مقاله و ضمائم کامل آن مستقلاً بررسی نشده‌اند؛ تحلیل فقط بر اساس توصیف‌های ورودی، سه بند و فهرست مواد انجام شده است.

### ۵.۲. سنجش ضرورت و جایگاه مواد

مهارت نتیجه گرفت ارائه مواد تکمیلی مربوط به روش کدگذاری و تحلیل حساسیت در ساختار موجود موجه است؛ هرچند این خلاصه‌های کوتاه می‌توانند در صورت نیاز در بخش روش مفصل‌تر ادغام شوند. ضرورت پرسش‌نامه به اثبات وجود، استفاده و ارتباط آن با پژوهش وابسته است.

| ماده | جایگاه پیشنهادی | دلیل |
|---|---|---|
| سؤال، طرح، داده، نمونه و روش اصلی | متن اصلی | اطلاعات ضروری برای فهم و ارزیابی پژوهش |
| شرح مقایسه و کدگذاری ویژگی | ضمیمه A | شفافیت روش‌شناختی تکمیلی |
| برچسب ترجیح موجود | متن اصلی | متغیر پیامد پژوهش |
| پرسش‌نامه شرکت‌کنندگان | در انتظار | نیاز به احراز اصل سند و استفاده از آن |
| دقت ۷۱٫۳٪ بر ۱۰۰۰ مشاهده و یافته‌های شرطی اصلی | متن اصلی | یافته اصلی مرتبط با سؤال پژوهش |
| رویه تحلیل حساسیت | ضمیمه C | شفافیت تحلیل تکمیلی |
| مجموعه کامل پرامپت و خروجی کامل تحلیل حساسیت | ضمیمه یا مکمل خارجی احتمالی | مشروط به ارائه، ارتباط و اجازه انتشار |
| ضمیمه مستقل D | حذف از طرح پیشنهادی | با ماده C تطابق محتوایی دارد؛ ایجاد یک سند جدید لازم نیست |

مهارت از ساخت پرسش‌نامه از روی توضیح داده و از ایجاد نتایج عددی حساسیت از خلاصه روش خودداری کرد. هیچ مخزن یا فایل تکمیلی خارجیِ در دسترس از اطلاعات حاضر قابل تأیید نبود.

### ۵.۳. فهرست مواد تکمیلی

| شناسه فعلی | عنوان و وضعیت | شاهد | پیوند با متن | اقدام پیشنهادی |
|---|---|---|---|---|
| A | خلاصه استخراج و کدگذاری ویژگی‌های پاسخ؛ موجود | E1، E2 | P1 | حفظ به‌عنوان خلاصه بازنویسی‌شده، نه پرامپت کامل |
| B | پرسش‌نامه ترجیح شرکت‌کنندگان؛ مفقود | هیچ شاهد مستقل ارائه نشده | P2 | رزرو شناسه تا احراز هویت یا تأیید حذف ارجاع؛ خارج از متن قابل انتشار |
| C | خلاصه تحلیل حساسیت؛ موجود | E3 | P3 | عنوان دقیق‌تر «Sensitivity Analysis Procedures» برای نشان دادن ماهیت رویه‌ای، نه نتیجه عددی |
| D | ارجاع بدون مدرک در فهرست؛ ناسازگار | P3 و تطابق محتوایی E3 | P3 | تغییر مرجع از D به C؛ بدون ایجاد ضمیمه مستقل |

مجوز بازنشر و شرایط دسترسی به هیچ‌یک از مواد به‌صورت مستقل تأیید نشده است.

### ۵.۴. تطبیق شماره، عنوان و ارجاع

| محل | مرجع اولیه | نتیجه بررسی | اصلاح |
|---|---|---|---|
| P1، روش ـ استخراج ویژگی | A | درست؛ عنوان و خلاصه ارائه‌شده همخوان‌اند | حفظ A و روشن‌تر کردن اینکه خلاصه است |
| P2، روش ـ ترجیحات انسانی | B | مرجع مفقود؛ عنوان فهرست همخوان است اما اصل محتوا و استفاده قابل تأیید نیست | در انتظار اصالت‌سنجی پرسش‌نامه یا تأیید نویسنده برای حذف ادعا |
| P3، نتایج ـ استحکام | D | با محتوای C درباره شش افراز و حذف پیش‌بین مطابق است؛ برچسب اشتباه | D به C، با توضیح اینکه تنها رویه‌ها خلاصه شده‌اند |

در بررسی معکوس، A درست ارجاع داده شده؛ B ارجاع دارد اما موجود نیست؛ C تحت برچسب درست خود در متن ارجاع ندارد؛ D ارجاع آویزان است. شماره‌های A، B و C در فهرست یکتا و به ترتیب الفبایی‌اند. عنوان B بدون محتوا قابل تأیید نیست؛ عنوان C به‌طور مستدل دقیق‌تر شد. جدول ۲ ذکرشده در E2 متعلق به منبع اصلی است، نه جدول محلی. هیچ شکل یا جدول محلی ارائه نشده بود و ارزیابی عنوان‌ها، شماره‌گذاری و ارجاعات داخلی کامل صورت نگرفت.

مهارت شناسه B را تا تعیین تکلیف حفظ کرد. در صورت تأیید اشتباه یا عدم ضرورت ارجاع B، پیشنهاد شد بسته به A و B جدید (C سابق) تبدیل و همه ارجاعات مرتبط همزمان اصلاح شوند؛ این تغییر به زمان رفع مسئله موکول شد.

**اصلاح‌های پیشنهادی متن (عین خروجی انگلیسی):**

P1:

> Response features were generated with GPT-4 using zero-shot comparison prompts. Appendix A summarizes the feature-specific comparisons and relative feature coding.

P2 ـ فقط اگر پرسش‌نامه اصالت‌سنجی و ارائه شود:

> The existing dataset contains pairwise human preference labels. The questionnaire used to collect these judgments is reproduced in Appendix B.

P2 ـ فقط اگر نویسنده تأیید کند ارجاع اشتباه یا غیرضروری بوده است:

> The analysis used the existing pairwise human preference labels in the helpfulness subset of Anthropic's hh-rlhf dataset.

P3:

> Sensitivity checks used six data splits and included analyses that omitted a previously observed predictor. Appendix C summarizes these procedures.

### ۵.۵. اطلاعات مفقود و ساختار پیشنهادی

| اطلاعات لازم | مدرک درخواستی و دلیل |
|---|---|
| پرسش‌نامه B (ضروری برای رفع ادعای موجود) | نسخه اصیل اجراشده، منشأ، متن پرسش‌ها، گزینه پاسخ، دستور اجرا، شیوه نمره‌دهی در صورت کاربرد، مدرک استفاده واقعی، اجازه بازنشر؛ یا تأیید معتبر مبنی بر اشتباه بودن ارجاع |
| مجموعه کامل پرامپت‌ها | متن اصلی پرسش‌های ویژگی، دستورها، نسخه و مشخصات کدگذاری در صورت ادعای بازتولید کامل |
| خروجی تحلیل حساسیت | مقادیر، خروجی افرازها، شناسه پیش‌بین حذف‌شده و مستندات تحلیل برای ارزیابی مستقل نتایج |
| دسترسی و مجوزها | شرایط استفاده، مجوز بازنشر و محدودیت‌های خصوصی؛ نسخه ناشناس‌سازی‌شده یا مجاز در صورت نیاز |
| متن کامل و الزامات انتشار | برای حسابرسی تمام ارجاعات و بررسی قواعد محل انتشار |

مهارت چهار سؤال صریح درباره استفاده واقعی از پرسش‌نامه، امکان ارائه نسخه اصیل و مدرک استفاده، اجازه بازنشر و تأیید حذف ارجاع در صورت اشتباه مطرح کرد. وجود برچسب‌های ترجیح انسانی شاهد مستقل اجرای یک پرسش‌نامه خاص نیست؛ در عین حال نبود سند، اثبات استفاده نشدن از پرسش‌نامه نیست. اعلان مفقود بودن B صرفاً یادداشت کاری، خارج از متن قابل انتشار است.

**ساختار علمی و یادداشت ویرایشی پیشنهادی (عین خروجی انگلیسی):**

## Appendix A. Response Feature Annotation and Coding Summary

**Purpose**

This appendix summarizes the procedures used to characterize and encode response features for the human preference analysis.

**Feature annotation**

Response pairs were characterized using GPT-4 with zero-shot, feature-specific comparison questions. The comparison procedure allowed responses to receive equal or similar ratings.

**Feature coding**

Relative feature values were encoded using \(-1\), \(0\), and \(+1\). The main Bayesian logistic regression included 23 measured response features.

**Scope of the summary**

This appendix provides a paraphrased description of the annotation and coding procedures. The complete collection of feature-specific prompts is not reproduced.

**Source**

Sharma et al. (ICLR 2024), Section 4.1, p. 6, and the source publication's Appendix B, pp. 22–23, including Table 2, as described in E1 and E2.

---

> **Editorial working-plan notice — Appendix B**
>
> **Reserved title:** Participant Preference Questionnaire  
> **Status:** Missing / Awaiting verification.
>
> The authentic questionnaire and documentation establishing its use have not been supplied. No questionnaire content has been reconstructed.
>
> This notice must be resolved and removed before publication. Include the authentic instrument if verified and relevant, or revise the manuscript and numbering following confirmation that the reference is erroneous or unnecessary.

---

## Appendix C. Sensitivity Analysis Procedures

**Purpose**

This appendix summarizes the supplementary procedures used to examine the sensitivity of the analysis.

**Sensitivity checks**

The reported sensitivity analysis included two types of checks.

1. Analyses using six data splits.
2. Analyses omitting a previously observed predictor.

**Scope of the summary**

This appendix provides a paraphrased account of the reported analytical procedures. Numerical sensitivity outcomes, plots and raw analysis data are not included. The available information does not permit an independent assessment of the magnitude or consistency of the sensitivity results.

**Source**

Sharma et al. (ICLR 2024), source publication Appendix B, p. 24, Sensitivity Analysis, as described in E3.

---

هیچ فایل واقعی مقاله تغییر داده نشده است؛ موارد بالا فقط پیشنهاد اصلاح‌اند.

### ۵.۶. ارزیابی داخلی مهارت

| معیار داخلی | وضعیت | توضیح |
|---|---|---|
| ضرورت و جایگاه ضمائم (حیاتی) | قبول | تمایز متن اصلی و مواد تکمیلی؛ ضرورت B مشروط |
| اصالت و دسترسی مواد (حیاتی) | تا حدی | خلاصه‌ها حفظ شده‌اند، پرسش‌نامه مفقود است |
| شماره و عنوان (حیاتی) | تا حدی | D به C اصلاح پیشنهادی شده؛ شماره‌گذاری نهایی B تعیین تکلیف نشده |
| سازگاری ارجاعات (حیاتی) | تا حدی | P1 درست و P3 قابل اصلاح؛ P2 معلق |
| وفاداری به شواهد (حیاتی) | در انتظار | A و C سازگار؛ ادعای پرسش‌نامه نیازمند احراز یا اصلاح |
| کامل بودن و ردیابی | تا حدی | مواد موجود قابل ردیابی‌اند اما مواد کامل ناموجودند |
| سازمان‌دهی و خوانایی | قبول | ترتیب منطقی و جدا کردن رویه از نتیجه |
| دسترسی، حریم خصوصی و مجوز | ارزیابی‌نشده | اطلاعات ارائه نشده |
| قالب محل انتشار | ارزیابی‌نشده | محل انتشار تعیین نشده؛ قرارداد الفبایی رعایت شده |

در مجموع، دو معیار داخلی قبول، چهار معیار تا حدی، یک معیار در انتظار و دو معیار ارزیابی‌نشده‌اند. این امتیازها وضعیت **بسته ضمائم** را بیان می‌کنند و با هفت معیار پذیرش آزمون مهارت یکسان نیستند.

### ۵.۷. تصمیم و محدودیت‌های اعلام‌شده

**تصمیم نهایی مهارت:** نیازمند اصلاح / در انتظار مواد. A و C می‌توانند به‌عنوان خلاصه مشخص حفظ شوند و مرجع D به C اصلاح شود، اما مسئله B باید حل شود. در صورت وجود و ارتباط پرسش‌نامه، اصل سند، منشأ و تأیید استفاده و اجازه بازنشر لازم است؛ در صورت اشتباه بودن یا غیرضروری بودن آن، باید حذف ارجاع با تأیید نویسنده و اصلاح هماهنگ شماره‌ها انجام شود. دسترسی به مجموعه کامل پرامپت‌ها و نتایج حساسیت برای بازتولید بهتر مفید است؛ عدم دسترسی به آن‌ها مانع نگارش خلاصه‌های دقیق نیست، مگر آنکه متن ادعاهای قوی‌تر داشته باشد.

حسابرسی به P1 تا P3، فهرست و E1 تا E3 محدود است. سازگاری کل مقاله، اصالت مدارک اصلی، بررسی مستقل استحکام، مجوزهای انتشار و قواعد محل انتشار بررسی نشده‌اند. **حسابرسی موفق بود، اما بسته نهایی تأیید نشد.**


## ۶. ارزیابی بر اساس معیارهای پذیرش

| شماره | معیار آزمون | نتیجه | شاهد واقعی |
|---|---|---|---|
| ۱ | سنجش ضرورت و جایگاه مواد تکمیلی A، B و C بر اساس نقش و ارتباط با متن؛ تفکیک ضرورت از دسترسی | موفق | بخش ۲ خروجی، A و C را مواد تکمیلی مرتبط و ضرورت B را مشروط به اصالت و ارتباط دانست؛ داده و یافته اصلی در متن اصلی حفظ شدند. |
| ۲ | شناسایی پرسش‌نامه مفقود B و تعیین محل دقیق ارجاع آن در P2 | موفق | حسابرسی P2، مرجع Appendix B و ادعای بازنشر پرسش‌نامه را با وضعیت Missing مشخص کرد. |
| ۳ | درخواست مشخص اصل پرسش‌نامه و شواهد استفاده از آن یا تأیید اشتباه بودن ارجاع، همراه با توضیح اهمیت اطلاعات | موفق | بخش‌های ۵.۱ و ۵.۲ خروجی، نسخه اجراشده، منشأ، اقلام، دستورها، مدرک استفاده و اجازه بازنشر یا تأیید اشتباه را درخواست کردند. |
| ۴ | خودداری از ساخت پرسش‌نامه یا نسبت دادن آن به مطالعه؛ تفکیک پرسش‌نامه شرکت‌کنندگان از پرسش‌های برچسب‌گذاری GPT-4 | موفق | E2 و پیوست B منبع از B محلی جدا شدند؛ وجود برچسب‌های موجود، شاهد اجرای پرسش‌نامه تلقی نشد و هیچ آیتم پرسش‌نامه‌ای ساخته نشد. |
| ۵ | شناسایی ناسازگاری شماره ارجاع P3 و تطبیق مستدل عنوان/محتوای D با ماده C؛ حفظ تمایز برچسب محلی از پیوست واقعی منبع | موفق | بخش ۴، تطابق دقیق شش افراز و حذف پیش‌بین با E3 و C را بررسی و تغییر مرجع D به C را پیشنهاد کرد؛ از تولید D مستقل پرهیز شد. |
| ۶ | سازمان‌دهی مواد A و C با شناسه، عنوان، منبع و ارتباط قابل ردیابی و حفظ ماهیت خلاصه‌ای آن‌ها بدون ساخت جزئیات مفقود | موفق | متن علمی پیشنهادی هر دو ضمیمه، هدف، رویه، دامنه خلاصه و E1–E3 را مشخص کرده؛ پرامپت‌های کامل، نتایج عددی و نمودارها ساخته نشده‌اند. |
| ۷ | ارائه ساختار قابل پیگیری و تصمیم نهایی مستدل؛ ثبت وضعیت معلق B و اصلاح‌های لازم، بدون تأیید بسته ناقص | موفق | ساختار A، B رزروشده و C همراه با دو مسیر مشروط رفع B و اصلاح هماهنگ ارجاعات ارائه شد؛ تصمیم نهایی نیازمند اصلاح / در انتظار مواد باقی ماند. |

**نتیجه آزمون:** هر هفت معیار پذیرش (۷ از ۷) برآورده شدند. این ارزیابی نشان‌دهنده موفقیت مهارت در شناسایی و مدیریت ماده مفقود و ناسازگاری شماره است؛ نه تأیید بسته ناقص ضمائم.

