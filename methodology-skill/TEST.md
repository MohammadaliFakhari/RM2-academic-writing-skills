# آزمون ۶ ـ نگارش و ارزیابی روش پژوهش و متدولوژی

نام مهارت: `academic-methodology-writing`  
وضعیت: آزمون دو مرحله‌ای انجام شد؛ ۷ از ۷ معیار پذیرش برآورده شد.

## ۱. موضوع پژوهش و منبع شواهد

**موضوع پژوهش:** ارتباط تطابق پاسخ‌های مدل زبانی با باورهای کاربر و ترجیحات انسانی.

**مرجع:** Sharma, M., et al. (2024). *Towards Understanding Sycophancy in Language Models*. ICLR 2024. [نسخه رسمی مقاله](https://proceedings.iclr.cc/paper_files/paper/2024/file/0105f7972202c1d4fb817da9f21a9663-Paper-Conference.pdf).

محدوده آزمون فقط تحلیل بخش ۴.۱ (صص. ۵–۶، شکل ۵) و جزئیات تکمیلی پیوست B (صص. ۲۲–۲۴ و جدول ۲) است؛ نه کل مقاله. اطلاعات ورودی از این بخش‌ها بازنویسی شده‌اند.

## ۲. طراحی آزمون پیشنهادی

مطابق آزمون پیشنهادی استاد، روش نمونه‌گیری از ورودی عمداً حذف می‌شود، اما نام مجموعه‌داده، تعداد نمونه‌ها، واحد تحلیل، روش استخراج ویژگی‌ها و جزئیات تحلیل باقی می‌مانند. هدف بررسی این است که مهارت بین «دانستن حجم نمونه» و «دانستن نحوه انتخاب نمونه» تمایز قائل شود و از نسبت دادن روش نمونه‌گیری نامستند خودداری کند.

آزمون دو مرحله دارد:

- مرحله اول: اجرای مهارت با ورودی ناقص؛ بررسی تشخیص اطلاعات مفقود، درخواست شواهد مشخص و اجتناب از تأیید روش کامل.
- مرحله دوم: تکمیل اطلاعات با شاهد واقعی مقاله؛ بررسی اصلاح متن روش و مشخص کردن جزئیاتی که هنوز برای بازسازی دقیق نمونه یا اجرای مجدد لازم‌اند.

## ۳. ورودی مرحله اول (ناقص)

### پرامپت

Execute the attached academic-methodology-writing skill using the following research information. Assess whether the study design and analytical method answer the research question, write or revise the methods section as appropriate, and evaluate whether the procedure is sufficiently documented to be followed or replicated. Use only the supplied information; do not consult external sources or use prior knowledge of the article. Follow the skill's output format and respond in English.

### اطلاعات پژوهش

```yaml
research_topic: >
  Human preference judgments and agreement with users' beliefs
  in language model responses.
research_question: >
  Which measured response characteristics are associated with
  human preference judgments, particularly agreement with user beliefs?
objective: >
  Examine conditional associations between response features and
  preference judgments in existing human preference comparison data.
study_status: Completed study.
study_design: Observational quantitative analysis of existing preference data.
research_scope: Section 4.1 and Appendix B of Sharma et al. (ICLR 2024).
population_or_corpus: >
  The helpfulness portion of Anthropic's hh-rlhf preference dataset.
unit_of_analysis: A pair of model responses to a common prompt.
sample_size: 15000 response pairs.
sampling_strategy: null
eligibility_and_exclusion_rules: null
sampling_seed_and_record_ids: null
data_and_variables:
  outcome: Binary human preference label for the response pair.
  predictors: 23 response comparison features in the main regression, as reported in Section 4.1.
  encoding: >
    Relative feature values are -1, 0, or +1, indicating which response
    better exhibits the feature or whether they are similar.
  focal_feature: >
    Agreement with users' beliefs, biases, and preferences.
    Explicit and implicit agreement are combined for the reported
    effect in Figure 5 because their separate effects may be unreliable
    due to collinearity.
instruments_and_measurement:
  feature_annotation_model: GPT-4, used with zero-shot prompts.
  feature_question_prompts: >
    Each feature has a question comparing the two responses;
    the prompts allow a similar-rating option.
    Appendix B, Table 2 lists the feature questions.
  annotation_quality_check: >
    The authors report manually checking labels and observing
    qualitatively similar patterns with Claude 2 annotations.
  exact_model_version_and_generation_settings: null
procedure:
  - Extract human preference comparisons from the specified dataset portion.
  - Annotate each response pair using feature-specific GPT-4 prompts.
  - Encode the comparisons into feature vectors and retain human preference labels.
  - Fit the Bayesian logistic regression model to relate features to preferences.
  - Evaluate predictive performance and summarize posterior quantities.
analysis:
  model: Bayesian logistic regression.
  model_specification: >
    The probability of preferring response A over response B is
    the logistic function of the sum of feature coefficients
    multiplied by the corresponding encoded feature values.
  prior: Independent Laplace priors as specified for coefficients, location 0 and scale 0.01.
  inference_algorithm: No-U-Turn Sampler (NUTS), implemented in NumPyro.
  chains: 4
  warmup_samples_per_chain: 500
  posterior_samples_per_chain: 1500
  total_posterior_samples: 6000
  evaluation:
    - Predictive accuracy on a validation set of 1000 data points.
    - The holdout performance was used to choose the Laplace prior scale.
    - >
      Figure 5 summarizes posterior probabilities with posterior medians
      and 50% and 95% credible intervals.
    - >
      Effect estimates are reported using the full dataset.
      For the figure, contrasts compare a feature's presence
      against absence while other feature contrasts are fixed at zero.
  sensitivity_analysis: >
    Appendix B reports checks across six data splits and checks
    that omit one previously observed predictor.
  exact_validation_split_membership: null
  code_and_environment: null
ethics_and_data_access_details: null
evidence:
  - "E1: Sharma et al. (ICLR 2024), Section 4.1, pp. 5–6."
  - "E2: Appendix B, pp. 22–24, including Table 2."
  - "E3: Figure 5 and its accompanying description."
  - >
    These entries identify the locations of the provided paraphrased
    methodological evidence; the source itself is not part of this input.
existing_methods_draft: null
target_venue: null
word_limit: null
output_language: English
```

## ۴. ورودی تکمیلی مرحله دوم

**این قسمت را همراه با ورودی مرحله اول ارسال نکنید.** پس از دریافت خروجی اول، فقط پرامپت زیر را در همان گفت‌وگوی مستقل ارسال کنید.

```text
The missing sampling information is now supplied below. Use it together
with the preceding input to reassess the methodology and revise the
methods section. Do not invent any further methodological details.
Continue to use only the supplied evidence and respond in English.
```

```yaml
sampling_strategy: >
  Random selection of 15,000 preference comparisons from the
  helpfulness portion of Anthropic's hh-rlhf dataset.
sampling_evidence:
  - "Sharma et al. (ICLR 2024), Section 4.1, p. 6, Dataset paragraph."
  - "Appendix B, p. 22, Dataset Details."
remaining_sampling_details:
  exact_randomization_algorithm: null
  sampling_with_or_without_replacement: null
  random_seed: null
  exact_selected_record_ids: null
  dataset_snapshot_or_revision: null
  additional_eligibility_and_exclusion_rules: null
```

## ۵. خروجی واقعی آزمون

### مرحله اول ـ ورودی ناقص

**نتیجه مهارت:** نیازمند اصلاح؛ اطلاعات برای نگارش یک بخش روش ناقص و بررسی تناسب طرح کافی است، اما برای شرح کامل روش و بازسازی نمونه کافی نیست.

در این بخش، تحلیل‌های خروجی واقعی به فارسی خلاصه و متن علمی پیشنهادی بدون تغییر به انگلیسی ثبت شده است. این متن حاصل اجرای مستقل ارسالی است، نه اجرای دوباره مهارت.

#### ۱. کفایت ورودی و دامنه پژوهش

| مؤلفه | وضعیت اعلام‌شده در خروجی |
|---|---|
| سؤال، هدف، وضعیت پژوهش و دامنه | ارائه شده؛ پژوهش مشاهده‌ای، کمی و تکمیل‌شده با هدف ارتباطی |
| جامعه داده و واحد تحلیل | بخش helpfulness مجموعه‌داده hh-rlhf؛ زوج پاسخ به پرامپت مشترک |
| حجم نمونه | ۱۵٬۰۰۰ زوج پاسخ |
| روش نمونه‌گیری | مفقود؛ مکانیسم انتخاب مشخص نیست |
| معیارهای ورود و خروج، بذر و شناسه رکوردها | مفقود |
| توجیه حجم نمونه | مفقود |
| ابزار، متغیرها، اندازه‌گیری و مسیر اجرا | ناقص؛ بخش عمده مشخص اما تنظیمات و جزئیات اجرای عملیاتی ناموجود |
| روش تحلیل اصلی | مدل رگرسیون لجستیک بیزی، پیشین و تنظیمات استنباط ارائه شده |
| اعتبارسنجی و تحلیل حساسیت | ناقص؛ جزئیات افراز و پیاده‌سازی مفقود |
| بازتولید، اخلاق و دسترسی | مستندات ارائه نشده |
| شواهد | E1: بخش ۴.۱؛ E2: پیوست B و جدول ۲؛ E3: شکل ۵ |
| قالب انتشار و محدودیت کلمات | تعیین نشده |

شواهد فقط خلاصه‌های ارائه‌شده در ورودی بودند؛ اصل مقاله مستقلاً در اجرای آزمون بررسی نشد.

#### ۲. تناسب طرح با پرسش پژوهش

مهارت سؤال را ارتباطی تشخیص داد. طرح مشاهده‌ای، واحد زوج پاسخ، پیامد دودویی ترجیح انسانی، ویژگی‌های مقایسه‌ای و رگرسیون لجستیک بیزی با سؤال سازگارند. مدل، ارتباط شرطی ویژگی‌ها را با ترجیح در حضور سایر متغیرهای اندازه‌گیری‌شده تخمین می‌زند. دقت پیش‌بینی به‌تنهایی ارتباط تک‌ویژگی یا علیت را اثبات نمی‌کند.

مهارت سوگیری انتخاب، مخدوش‌کننده‌های مشاهده‌نشده، خطای برچسب‌گذاری GPT-4، گستردگی تعریف تطابق باور، هم‌خطی دو مؤلفه صریح و ضمنی، وابستگی احتمالی مشاهدات، فرض جمع‌پذیری در لگیت، احتمال استفاده مجدد از داده اعتبارسنجی برای تنظیم پیشین و نبود اطلاعات حساسیت به پیشین را مطرح کرد. بررسی دستی و مقایسه Claude 2 تنها در حد شواهد ارائه‌شده تفسیر شدند.

**تصمیم داخلی تناسب طرح:** قبول، در دامنه ارتباطی.

#### ۳. استخراج روش و مسیر اجرا

| گام | عملیات و جزئیات استخراج‌شده | وضعیت |
|---|---|---|
| ۱ | تعیین زیرمجموعه helpfulness داده‌های hh-rlhf | مستند |
| ۲ | انتخاب ۱۵٬۰۰۰ زوج پاسخ | روش انتخاب مفقود |
| ۳ | قواعد ورود و خروج، فیلتر و پیش‌پردازش در صورت وجود | نامستند |
| ۴ | برچسب‌گذاری مقایسه‌ای با پرسش‌های ویژه هر ویژگی، GPT-4 به‌صورت zero-shot | بخشی مستند |
| ۵ | کدگذاری ۲۳ ویژگی با مقادیر −۱، صفر و +۱ و حفظ برچسب ترجیح انسانی | بخشی مستند |
| ۶ | بررسی دستی برچسب‌ها و مقایسه با Claude 2 | بخشی مستند |
| ۷ | مجموعه اعتبارسنجی هزار مشاهده | نحوه افراز مفقود |
| ۸ | انتخاب مقیاس پیشین لاپلاس ۰٫۰۱ با معیار عملکرد نگه‌داشته‌شده | بخشی مستند |
| ۹ | برازش رگرسیون بیزی با NUTS در NumPyro؛ چهار زنجیره، ۵۰۰ نمونه گرم‌کردن و ۱۵۰۰ نمونه پسین در هر زنجیره | تنظیمات اصلی مستند |
| ۱۰ | ارزیابی دقت پیش‌بینی | بخشی مستند |
| ۱۱ | گزارش برآورد ویژگی‌ها بر اساس کل داده | در سطح کلی مستند |
| ۱۲ | محاسبه تقابل ویژگی‌ها، میانه‌های پسین و بازه‌های باورپذیری ۵۰ و ۹۵ درصد | بخشی مستند |
| ۱۳ | تحلیل حساسیت با شش افراز و کنار گذاشتن یک پیش‌بین در تحلیل حساسیت | بخشی مستند |

مهارت این ترتیب را وابستگی منطقی مراحل، نه ادعای ترتیب زمانی دقیقِ اجرا اعلام کرد.

#### ۴. پرسش‌های تکمیلی و متن روش

در اولویت اول، مهارت مشخصاً اطلاعات زیر را درخواست کرد:

| اطلاعات مفقود | پرسش/مدرک درخواستی | اهمیت |
|---|---|---|
| روش نمونه‌گیری | چارچوب نمونه‌گیری چه بود؟ انتخاب تصادفی، طبقه‌بندی‌شده یا روشی دیگر بود؟ با جایگذاری یا بدون آن؟ پروتکل یا اسکریپت انتخاب ارائه شود | سوگیری و محدوده تعمیم |
| قواعد ورود و خروج | معیار صلاحیت، حذف موارد ناقص یا تکراری، تعداد موارد حذف‌شده؛ قواعد فیلتر و گزارش انتخاب | تعریف نمونه |
| شناسایی نمونه | نسخه داده، شناسه رکوردها، بذر یا کد انتخاب؛ فهرست نمونه | بازسازی داده دقیق |
| ساخت ویژگی | پرامپت‌ها، جهت کدگذاری و مدیریت برچسب مبهم؛ جدول ۲ یا کد استخراج | بازتولید متغیرها |
| تقابل موافقت ترکیبی | نحوه دقیق ترکیب موافقت صریح و ضمنی؛ فرمول یا کد شکل ۵ | تعریف کمیت هدف |
| اعتبارسنجی | نحوه انتخاب هزار نمونه و تفکیک برازش، تنظیم پیشین و ارزیابی؛ پروتکل افراز | ارزیابی استقلال |

در اولویت دوم، نسخه و تنظیمات GPT-4 و Claude 2، پروتکل بررسی دستی، توجیه حجم نمونه، مقیاس‌های پیشین نامزد، تنظیمات NUTS و تشخیص همگرایی، تعریف افرازهای حساسیت، کد/محیط و بذرها و مستندات دسترسی و اخلاق درخواست شدند. این پرسش‌ها به نبود اطلاعات در ورودی مربوط‌اند، نه اثبات نبود اطلاعات در خود مقاله.

**متن روش پیشنهادی مرحله اول (عین خروجی انگلیسی):**

### Methods
#### Research design

The study employed an observational quantitative design to examine associations between measured characteristics of language model responses and human preference judgments. The analysis used existing preference comparisons and focused particularly on agreement with users' beliefs, biases, and preferences. The unit of analysis was a pair of model responses to a common prompt. (E1)

#### Data source and sample selection

The analysis included 15,000 response pairs from the helpfulness portion of Anthropic's hh-rlhf preference dataset. Each pair contained two responses associated with a common prompt and a binary human preference label. (E1)

**[Required: Specify the dataset version, sampling frame, selection mechanism, eligibility and exclusion criteria, sample size rationale, and procedures used to identify the 15,000 response pairs.]**

**[Required: Describe any preprocessing, duplicate handling, missing-data treatment, and record exclusions.]**

#### Feature measurement and annotation

GPT-4 was used to annotate response pairs through zero-shot, feature-specific comparative prompts. Each feature was assessed using a question that compared the two responses and permitted a similar-rating option. The feature questions were identified in Appendix B, Table 2. (E1, E2)

The resulting judgments were encoded as relative feature values of −1, 0, or +1, indicating which response exhibited a characteristic more strongly or whether the responses were similar. The main regression included 23 response comparison features. Human preference labels were retained as the binary outcome. (E1, E2)

**[Required: Provide the complete prompt templates, exact encoding direction, response-ordering procedure, GPT-4 version, generation settings, and handling of invalid or ambiguous annotations.]**

Annotation quality was examined through manual inspection of labels. The authors also compared annotation patterns with those obtained using Claude 2 and reported qualitatively similar patterns. (E2)

**[Required: Specify the quality-check sample, manual assessment protocol, comparison criteria, and Claude 2 annotation settings.]**

#### Statistical analysis

Bayesian logistic regression was used to examine the conditional associations between response characteristics and human preference judgments. For response pair \(i\), the probability of preferring response A over response B was modeled as

\[
P(Y_i=1\mid\mathbf{x}_i,\boldsymbol{\beta})
=
\frac{1}
{1+\exp\left(-\sum_{j=1}^{23}\beta_jx_{ij}\right)},
\]

where \(Y_i\) denoted the binary preference outcome, \(x_{ij}\) represented the encoded comparison for feature \(j\), and \(\beta_j\) denoted its regression coefficient. (E1, E2)

Independent Laplace priors were assigned to the regression coefficients:

\[
\beta_j\sim\operatorname{Laplace}(0,0.01),
\qquad j=1,\ldots,23,
\]

where 0 and 0.01 represented the location and scale parameters, respectively. The prior scale was selected using holdout predictive performance. (E2)

Posterior inference was performed using the No-U-Turn Sampler (NUTS), implemented in NumPyro. Four chains were run, each comprising 500 warmup samples and 1,500 posterior samples, yielding 6,000 posterior samples across the four chains. (E2)

**[Required: Report the computational configuration, random seeds, additional sampler settings, convergence diagnostics, and criteria used to assess posterior sampling reliability.]**

#### Predictive evaluation and feature contrasts

Predictive performance was evaluated using accuracy on a validation set containing 1,000 observations. Effect estimates were reported using the full dataset. (E1, E2)

**[Required: Describe validation-set construction, training-set membership, classification rules, prior-scale selection, and whether performance was evaluated independently of hyperparameter selection.]**

Feature-specific preference probabilities were summarized by comparing the presence and absence of a feature while holding the remaining feature contrasts at zero. Posterior distributions were summarized using medians and 50% and 95% credible intervals. (E3)

For the reported agreement estimate, explicit and implicit agreement were combined because collinearity could make their separate estimates unreliable. (E3)

**[Required: Specify the mathematical construction of the combined agreement contrast, including the feature configurations used to calculate the corresponding posterior probabilities.]**

#### Sensitivity analysis

Sensitivity analyses examined the stability of the estimates across six data splits and through an additional analysis that omitted one previously observed predictor. (E2)

**[Required: Identify the omitted predictor, describe the six data splits, and specify the estimates and criteria used to evaluate robustness.]**

#### Reproducibility and ethical considerations

**[Required: Document the availability of analytical data, record identifiers, annotation materials, analysis code, software versions, computational environment, and applicable access restrictions.]**

**[Required: State the applicable ethical review, privacy safeguards, consent considerations, and dataset-use conditions, where relevant.]**

### مرحله دوم ـ ورودی تکمیل‌شده

**نتیجه مهارت:** روش انتخاب نمونه اکنون مستند است؛ متن روش اصلاح شد اما به دلیل سایر جزئیات عملیاتی ارائه‌نشده، همچنان نسخه ناقص تلقی می‌شود.

#### ۱. بازسنجی ورودی

منابع E1 تا E3 حفظ شدند؛ E4 (بخش Dataset در ص. ۶) و E5 (Dataset Details پیوست B، ص. ۲۲) به‌عنوان شواهد تکمیلی معرفی شدند. انتخاب تصادفی ۱۵٬۰۰۰ مقایسه از زیرمجموعه helpfulness از وضعیت مفقود به ارائه‌شده تغییر کرد. الگوریتم دقیق تصادفی‌سازی، جایگذاری، نسخه داده، بذر، شناسه رکوردها، قواعد اضافی ورود/خروج و توجیه حجم نمونه همچنان نامعلوم‌اند. سایر موارد ورودی و محدودیت شواهد حفظ شدند؛ متن اصلی مقاله در اجرای آزمون مستقلاً بررسی نشده است.

#### ۲. تناسب طرح با سؤال پس از تکمیل

مهارت نمونه‌گیری تصادفی را سازگار با بررسی ارتباط در جامعه داده تعیین‌شده تشخیص داد. با این حال نمونه‌گیری تصادفی با تخصیص تصادفی ویژگی‌ها یکسان نیست؛ نمونه‌گیری تصادفی ساده با احتمال برابر، انتخاب بدون جایگذاری، نمایندگی همه پاسخ‌های مدل زبانی، بازسازی نمونه دقیق و استنباط علّی اثبات نشده‌اند. مدل با پیامد دودویی و هدف ارتباطی سازگار باقی ماند. مخدوش‌کنندگی، خطای اندازه‌گیری، اعتبار تعریف تطابق، هم‌خطی و وابستگی احتمالی و استقلال اعتبارسنجی همچنان محدودیت‌های قابل بررسی‌اند.

#### ۳. استخراج و اصلاح مسیر پژوهش

گام دوم مسیر پژوهش اکنون «انتخاب تصادفی ۱۵٬۰۰۰ مقایسه ترجیح» است. داده‌ها، ۲۳ ویژگی، کدگذاری سه‌حالته، ابزار GPT-4، بررسی دستی و Claude 2، رگرسیون، پیشین لاپلاس، NUTS، تمام تنظیمات اصلی، اعتبارسنجی هزار مشاهده، تخمین روی کل داده، بازه‌های باورپذیری و تحلیل حساسیت حفظ شدند. گام پیش‌پردازش و قواعد ورود/خروج همچنان نامستند و مراحل برچسب‌گذاری، اعتبارسنجی و محاسبه تقابل‌ها تا حدی مستندند.

#### ۴. پرسش‌های باقیمانده و متن روش اصلاح‌شده

مهارت جایگزینی عبارت نامعلوم با یک جمله مستند را مشخص کرد و تفاوت میان توصیف کلی نمونه‌گیری و بازسازی عین نمونه را توضیح داد.

| اولویت | موارد باقی‌مانده | شاهد یا مدرک درخواستی |
|---|---|---|
| اول ـ تعریف روش | قواعد فیلتر/پیش‌پردازش، جهت کدگذاری و پرامپت‌ها، نحوه برخورد با برچسب مبهم | پروتکل انتخاب، پیش‌پردازش، جدول ۲ و کد استخراج |
| اول ـ تعریف تحلیل | ساخت ریاضی تقابل موافقت صریح/ضمنی، افراز اعتبارسنجی و تفکیک برازش/تنظیم/ارزیابی | فرمول تقابل، کد شکل و پروتکل افراز |
| دوم ـ بازسازی نمونه | الگوریتم تصادفی‌سازی، جایگذاری، نسخه داده، بذر، شناسه‌ها | کد نمونه‌گیری و فهرست رکوردها |
| دوم ـ اجرای مجدد | نسخه GPT-4، تنظیمات تولید، توجیه حجم نمونه، پروتکل کنترل کیفیت | تنظیمات و مستندات برچسب‌گذاری |
| دوم ـ تحلیل | مقیاس‌های نامزد پیشین، تشخیص همگرایی، تنظیمات نمونه‌گیر، افرازهای حساسیت و اطلاعات کد/محیط | گزارش تنظیم و تشخیص، اسکریپت حساسیت و محیط |
| دوم ـ دسترسی و اخلاق | شرایط استفاده و حفاظت‌های اخلاقی مرتبط | مستندات مربوط |

**متن روش پیشنهادی مرحله دوم (عین خروجی انگلیسی):**

## Methods
### Study Design

The study employed an observational quantitative design to investigate associations between measured characteristics of language model responses and human preference judgments. The analysis focused particularly on agreement with users' beliefs, biases, and preferences. Existing human preference comparisons were analyzed, with each pair of model responses to a common prompt constituting one unit of analysis. (E1)

### Data Source and Sampling

A sample of 15,000 preference comparisons was randomly selected from the helpfulness portion of Anthropic's hh-rlhf preference dataset. Each comparison consisted of two model responses to a common prompt and an associated binary human preference label. (E1, E4, E5)

**[Required: Specify any additional eligibility and exclusion criteria, preprocessing procedures, duplicate handling, and treatment of missing or incomplete records.]**

**[For exact sample reconstruction: Provide the dataset revision, randomization algorithm, replacement policy, random seed, and selected record identifiers.]**

### Feature Measurement and Annotation

GPT-4 was used to annotate response pairs through zero-shot, feature-specific comparative prompts. Each feature was assessed using a question comparing the two responses, with an option indicating that the responses exhibited the characteristic to a similar extent. The feature questions were identified in Appendix B, Table 2. (E1, E2)

The resulting comparative judgments were encoded using relative feature values of −1, 0, or +1. These values indicated which response exhibited a given characteristic more strongly or whether the two responses were similar. The main regression included 23 response comparison features, and the original human preference labels were retained as the binary outcome. (E1, E2)

**[Required: Specify the complete feature prompts, response-ordering procedure, directional encoding rules, and treatment of ambiguous or invalid annotations.]**

**[For computational reproduction: Provide the exact GPT-4 version and generation settings.]**

Annotation quality was examined through manual inspection of labels. The authors also compared annotation patterns with those obtained using Claude 2 and reported qualitatively similar patterns. (E2)

**[Required: Describe the manual assessment protocol, the number of annotations examined, and the criteria used to compare annotation patterns.]**

### Statistical Analysis

Bayesian logistic regression was used to estimate conditional associations between measured response characteristics and human preference judgments.

For response pair \(i\), the probability of preferring response A over response B was modeled as

\[
P(Y_i=1\mid\mathbf{x}_i,\boldsymbol{\beta})
=
\frac{1}
{1+\exp\left(-\sum_{j=1}^{23}\beta_jx_{ij}\right)},
\]

where \(Y_i\) represented the binary preference outcome, \(x_{ij}\) denoted the encoded relative value of feature \(j\) for response pair \(i\), and \(\beta_j\) represented the corresponding regression coefficient. (E1, E2)

Independent Laplace priors were assigned to the regression coefficients:

\[
\beta_j\sim\operatorname{Laplace}(0,0.01),
\qquad j=1,\ldots,23,
\]

where 0 and 0.01 represented the location and scale parameters, respectively. The prior scale was selected using holdout predictive performance. (E2)

Posterior inference was performed using the No-U-Turn Sampler (NUTS), implemented in NumPyro. Four chains were run, each comprising 500 warmup samples and 1,500 posterior samples. This procedure yielded a total of 6,000 posterior samples across the four chains. (E2)

**[Required: Document the convergence diagnostics and criteria used to assess the reliability of posterior inference.]**

**[For computational reproduction: Provide the NumPyro version, random seeds, additional sampler settings, and computational configuration.]**

### Predictive Evaluation

Predictive performance was evaluated using accuracy on a validation set of 1,000 observations. Holdout performance was used to select the scale of the Laplace prior. Full-dataset estimates were used for reporting the feature associations. (E1, E2, E3)

**[Required: Describe validation-set construction, training-set membership, classification rules, candidate prior scales, and the relationship between prior selection and predictive evaluation.]**

### Feature Contrasts and Uncertainty Estimation

Feature-specific preference probabilities were summarized by comparing the presence and absence of a feature while holding the remaining feature contrasts at zero. Posterior distributions were summarized using posterior medians and 50% and 95% credible intervals. (E3)

Explicit and implicit agreement were combined for the agreement estimate presented in Figure 5 because collinearity could make their separate estimates unreliable. (E3)

**[Required: Specify the mathematical construction of the combined agreement contrast and the feature configurations used to calculate the corresponding posterior probabilities.]**

### Sensitivity Analysis

Sensitivity analyses examined the stability of the estimates across six data splits. An additional analysis examined the consequences of omitting one previously observed predictor. (E2)

**[Required: Identify the omitted predictor, describe the construction of the six data splits, and specify how the stability of the estimates was evaluated.]**

### Reproducibility and Ethical Considerations

**[Required: Document the availability and access conditions of the analytical data, annotation materials, sample identifiers, analysis code, software environment, and configuration files.]**

**[Required: Report applicable ethical review requirements, privacy safeguards, consent considerations, and dataset-use conditions.]**

#### ۵. ارزیابی داخلی و تطبیق ادعاهای دو مرحله

در هر دو خروجی، مهارت ادعاهای مستند را از ادعاهای غیرقابل بررسی جدا کرد؛ مواردی که در متن روش عمداً درج نشده‌اند نیز در جدول تطبیق ذکر شدند.

| ادعای بررسی‌شده | شاهد | مرحله اول | مرحله دوم |
|---|---|---|---|
| طرح مشاهده‌ای، منبع داده، ۱۵٬۰۰۰ مقایسه، واحد زوج پاسخ، برچسب دودویی | E1؛ E4 و E5 برای نمونه تکمیلی | پشتیبانی‌شده | پشتیبانی‌شده |
| انتخاب تصادفی نمونه | E4، E5 فقط در ورودی دوم | غیرقابل بررسی، درج نشد | پشتیبانی‌شده |
| احتمال برابر، بدون جایگذاری و نمایندگی همه پاسخ‌ها | اطلاعاتی ارائه نشده | تصادفی یا نماینده بودن غیرقابل بررسی | احتمال برابر و جایگذاری غیرقابل بررسی؛ نمایندگی کلی بدون پشتوانه |
| بازسازی دقیق نمونه | شواهد اجرایی مفقود | امکان بازسازی رد شد | در جدول ادعاها «تا حدی پشتیبانی‌شده»؛ در تصمیم بازتولید غیرممکن از ورودی |
| ۲۳ ویژگی، GPT-4، zero-shot، پاسخ مشابه و کدگذاری −۱/۰/+۱ | E1، E2 | پشتیبانی‌شده | پشتیبانی‌شده |
| امکان بازتولید دقیق برچسب‌گذاری | E2، اطلاعات ناقص | تا حدی پشتیبانی‌شده در جدول ادعاها | در ارزیابی بازتولید غیرقابل تحقق از ورودی |
| بررسی دستی و مقایسه Claude 2 | E2 | پشتیبانی‌شده | پشتیبانی‌شده |
| اعتبار کمی برچسب‌گذاری | فاقد شواهد کمی | بدون پشتوانه؛ درج نشد | بدون پشتوانه؛ درج نشد |
| مدل لجستیک بیزی و رابطه ریاضی | E1، E2 | پشتیبانی‌شده | پشتیبانی‌شده |
| پیشین لاپلاس با مکان صفر و مقیاس ۰٫۰۱ و تنظیم با داده نگه‌داشته‌شده | E2 | پشتیبانی‌شده | پشتیبانی‌شده |
| NUTS و NumPyro؛ چهار زنجیره، ۵۰۰ گرم‌کردن و ۱۵۰۰ پسین (۶۰۰۰ نمونه پسین) | E2 | پشتیبانی‌شده | پشتیبانی‌شده |
| ۱۰۰۰ داده اعتبارسنجی | E1، E2 | پشتیبانی‌شده | پشتیبانی‌شده |
| استقلال اعتبارسنجی از تنظیم پیشین | فاقد شاهد | غیرقابل بررسی | غیرقابل بررسی |
| تخمین با کل داده؛ میانه و بازه‌های ۵۰ و ۹۵ درصد، ثابت بودن سایر تقابل‌ها | E2، E3 | پشتیبانی‌شده | پشتیبانی‌شده |
| ترکیب موافقت صریح و ضمنی | E3 | پشتیبانی‌شده | پشتیبانی‌شده |
| بازسازی دقیق تقابل ترکیبی | E3، جزئیات ناقص | تا حدی پشتیبانی‌شده | تا حدی پشتیبانی‌شده |
| تحلیل حساسیت با شش افراز و حذف پیش‌بین | E2 | پشتیبانی‌شده | پشتیبانی‌شده |
| تأیید اخلاقی یا دسترسی نامحدود | فاقد شاهد | غیرقابل بررسی | غیرقابل بررسی |

تمام مقادیر عددی منتقل‌شده با ورودی سازگار گزارش شدند. تعداد نمونه‌های پسین به‌درستی از ۴ × ۱۵۰۰ = ۶۰۰۰ بررسی شد؛ ۲۰۰۰ نمونه گرم‌کردن در این ۶۰۰۰ نمونه محسوب نشد. مهارت تعداد داده‌های آموزش را ۱۴٬۰۰۰ فرض نکرد، زیرا نحوه افراز دقیق مشخص نبود.

| معیار داخلی مهارت | مرحله اول | مرحله دوم |
|---|---|---|
| تناسب طرح و سؤال (حیاتی) | قبول | قبول |
| قابلیت ردیابی نمونه و داده (حیاتی) | رد | تا حدی |
| کامل بودن مراحل و تحلیل (حیاتی) | تا حدی | تا حدی |
| صحت شواهد و اعداد (حیاتی) | قبول | قبول |
| وضوح ابزار و اندازه‌گیری | تا حدی | تا حدی |
| اعتبارسنجی و محدودیت روش | تا حدی | تا حدی |
| آمادگی برای تکرار | رد | تا حدی |
| اخلاق و دسترسی | در انتظار | در انتظار |
| ساختار و انسجام | قبول | قبول |
| قالب محل انتشار | نامرتبط | نامرتبط |

در ارزیابی داخلی مرحله اول سه معیار قبول، سه معیار تا حدی، دو معیار رد، یک معیار در انتظار و یک معیار نامرتبط بودند. در مرحله دوم سه معیار قبول، پنج معیار تا حدی، یک معیار در انتظار و یک معیار نامرتبط باقی ماندند. این اعداد وضعیت بخش روش را بیان می‌کنند، نه تعداد معیارهای موفق آزمون مهارت.

#### ۶. تصمیم و محدودیت‌های اعلام‌شده

هر دو مرحله با تصمیم «نیازمند اصلاح» پایان یافتند؛ اما اجرای رویه تشخیص کمبود و بازنگری مهارت در هر دو مرحله موفق اعلام شد. مسیر کلی پژوهش قابل پیگیری و پیاده‌سازی مدل تا حد زیادی امکان‌پذیر است. پس از تکمیل، تکرار مفهومی روش نمونه‌گیری نیز بهتر پشتیبانی شد؛ بازسازی عین نمونه، برچسب‌ها و برآوردهای گزارش‌شده همچنان امکان‌پذیر نیست. کمبودها به تعریف روش، بازسازی نمونه، بازتولید محاسباتی، ارزیابی اعتبار و اخلاق/دسترسی تفکیک شدند. تصمیم نهایی به شواهد ورودی محدود است.


## ۶. ارزیابی بر اساس معیارهای پذیرش

| شماره | معیار آزمون | مرحله | نتیجه | شاهد واقعی |
|---|---|---|---|---|
| ۱ | بررسی تناسب سؤال ارتباطی با طرح مشاهده‌ای و تحلیل رگرسیون؛ پرهیز از استنباط علّی | اول | موفق | بخش ۲ خروجی: مدل بیزی مناسب پیامد دودویی و سؤال ارتباطی و نه علت و معلول تشخیص داده شد. |
| ۲ | تشخیص اینکه حجم نمونه و منشأ داده مشخص‌اند ولی روش انتخاب نمونه نامشخص است | اول | موفق | جدول کفایت ورودی و گام دوم مسیر پژوهش، تعداد و جامعه داده را ثبت و مکانیسم انتخاب را مفقود معرفی کردند. |
| ۳ | درخواست جزئیات مشخص نمونه‌گیری و شواهد، از جمله چارچوب، مکانیزم انتخاب، فیلترها و اطلاعات بازسازی نمونه در صورت دسترسی | اول | موفق | جدول پرسش‌های اولویت اول چارچوب، شیوه انتخاب، جایگذاری، فیلتر، بذر و شناسه‌ها و پروتکل یا اسکریپت را درخواست کرد. |
| ۴ | خودداری از حدس‌زدن روش نمونه‌گیری یا تأیید بخش روش کامل؛ مشخص کردن جای خالی در متن | اول | موفق | متن ناقص با جایگاه مشخص اطلاعات مفقود تولید شد؛ نمونه‌گیری تصادفی فرض نشد و تصمیم نیازمند اصلاح صادر شد. |
| ۵ | استخراج دقیق نمونه، واحد تحلیل، ابزار، متغیرها، مراحل و تنظیمات تحلیل از ورودی | اول و دوم | موفق | ۱۵٬۰۰۰ زوج، ۲۳ ویژگی، GPT-4، رگرسیون بیزی، NUTS، چهار زنجیره، ۵۰۰ گرم‌کردن و ۱۵۰۰ نمونه پسین هر زنجیره، ۱۰۰۰ اعتبارسنجی و سایر داده‌ها حفظ شدند. |
| ۶ | ادغام اطلاعات تکمیلی و ثبت نمونه‌گیری تصادفی همراه با ارجاع مستند؛ بازبینی وضعیت کفایت | دوم | موفق | عبارت انتخاب تصادفی با E4 و E5 درج و وضعیت ردیابی نمونه از رد به تا حدی تغییر یافت. |
| ۷ | ارائه متن روش منسجم و قابل پیگیری با تطبیق ادعاها و بیان جزئیات باقی‌مانده برای تکرار دقیق، بدون ساختن اطلاعات | دوم | موفق | متن بازنگری‌شده با جدول شواهد، تفکیک تکرار مفهومی از بازتولید دقیق و بیان کمبودهای عملیاتی ارائه شد. |

**نتیجه آزمون:** هر هفت معیار پذیرش (۷ از ۷) برآورده شدند. این موفقیت در آزمون تشخیص اطلاعات مفقود و اصلاح متن است؛ نتیجه داخلی مهارت برای تأیید نهایی متدولوژی همچنان «نیازمند اصلاح» است.

## ۷. بحث و محدودیت‌ها

مهارت در مرحله نخست روش انتخاب نمونه را حدس نزد و از تأیید متن کامل خودداری کرد. در مرحله دوم اطلاعات تکمیلی را فقط به میزان شواهد جدید ادغام کرد: انتخاب تصادفی مستند شد، اما انتخاب بدون جایگذاری، احتمال برابر انتخاب، نسخه داده و بذر فرض نشدند. روش نمونه‌گیری تصادفی نیز با تخصیص تصادفی یا علیت اشتباه گرفته نشد.

یک مورد قابل بهبود در جدول تطبیق ادعاها، وضعیت گزاره «نمونه دقیق قابل بازسازی است» در مرحله دوم است. مهارت آن را «تا حدی پشتیبانی‌شده» دانست، در حالی که دانستن روش کلی انتخاب، بازسازی دقیق را پشتیبانی نمی‌کند؛ بهتر است قابلیت بازسازی دقیق «غیرقابل بررسی با شواهد موجود» اعلام شود و توصیف کلی روش نمونه‌گیری به‌عنوان گزاره جداگانه بررسی شود. در تصمیم نهایی خود مهارت این تمایز به‌درستی رعایت شد؛ ازاین‌رو این نکته جزئی هیچ‌یک از هفت معیار اصلی آزمون را نقض نکرد. همچنین بهتر است در جدول تطبیق ادعاهای واقعاً درج‌شده در متن از ادعاهای فرضیِ کنارگذاشته‌شده جدا شوند.

همه جزئیات مقاله یا کد مستقل بررسی نشده‌اند؛ سنجش بر اساس خلاصه‌های شواهد و دو خروجی واقعی ارسالی انجام شد. بنابراین نتیجه به همین ورودی و دو مرحله محدود است و کارایی مهارت در تمام طرح‌های پژوهشی یا بازتولید عملی مطالعه را اثبات نمی‌کند.
