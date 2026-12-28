# آزمون ۵ ـ نگارش و ارزیابی مرور ادبیات

نام مهارت: `academic-literature-review`  

## ۱. موضوع پژوهش و منابع شواهد

**موضوع پژوهش:** ارتباط تطابق پاسخ‌های مدل زبانی با باورهای کاربر و ترجیحات انسانی.

برای حفظ پیوستگی با چهار مهارت قبلی، پژوهش شارما و همکاران (۲۰۲۴)، به‌ویژه بخش ۴.۱، همچنان پژوهش کانونی است. برای مقایسه، مطالعه اول مقاله Dahmani و Gopnik (۲۰۲۶) انتخاب شده است. این آزمون یک مرور گذشته‌نگر تا دی ۱۴۰۵ است؛ منبع دوم بعد از انتشار پژوهش کانونی منتشر شده و نباید به‌عنوان پژوهشی که شارما و همکاران در سال ۲۰۲۴ از آن استفاده کرده‌اند معرفی شود.

| شناسه | مرجع | وضعیت انتشار | محل شواهد |
|---|---|---|---|
| S1 | Sharma, M., et al. (2024). *Towards Understanding Sycophancy in Language Models*. ICLR 2024. [نسخه رسمی](https://proceedings.iclr.cc/paper_files/paper/2024/file/0105f7972202c1d4fb817da9f21a9663-Paper-Conference.pdf) | مقاله کنفرانسی | بخش ۴.۱، صص. ۵–۶، شکل ۵ |
| S2 | Dahmani, A., & Gopnik, A. (2026). *Human Preferences of Sycophantic Behavior in Language Models*. arXiv:2612.39894v1. [نسخه متن کامل](https://arxiv.org/html/2612.39894v1) | پیش‌چاپ؛ داوری همتا در این آزمون تأیید نشده است. | مطالعه ۱، بخش‌های ۲، ۲.۱، ۲.۲، شکل ۲ و بخش ۵.۲ |

اطلاعات ورودی از این بخش‌ها استخراج و بازنویسی شده‌اند، نه نقل مستقیم مقاله‌ها. اعتبار و دقت علمی منبع دوم باید با توجه به وضعیت انتشار و طراحی آن تفسیر شود.

## ۲. ورودی آزمون

### پرامپت (انگلیسی)

Execute the attached academic-literature-review skill using the following research information and two source records. Write a critical comparative literature review and evaluate it according to the skill's output format. Compare the reported findings and explain how their study designs, samples and methods may matter. Use only the supplied evidence, do not consult external sources, and respond in English.

### اطلاعات پژوهش (ورودی اصلی)

```yaml
research_topic: >
  Human preference judgments and agreement with users' beliefs in
  language model responses.
research_question: >
  How are agreement with users' beliefs and sycophantic response styles
  related to human preferences, and how do the findings vary across studies?
review_scope: >
  A selective retrospective comparison as of December 28, 2026.
  Focus on Sharma et al. (2024), Section 4.1, and Dahmani and
  Gopnik (2026), Study 1. Do not treat the two articles as an
  exhaustive review of the field.
focal_research:
  source_id: S1
  objective: >
    Examine the association between agreement with users' beliefs
    and human preference judgments.
  study_design: Observational quantitative analysis.
  method: Bayesian logistic regression.
  scope: The helpfulness subset of Anthropic's hh-rlhf preference dataset.
sources:
  - id: S1
    authors: Sharma et al.
    year: 2024
    title: Towards Understanding Sycophancy in Language Models
    publication_type: ICLR 2024 conference paper
    url: https://proceedings.iclr.cc/paper_files/paper/2024/file/0105f7972202c1d4fb817da9f21a9663-Paper-Conference.pdf
    evidence_location: Section 4.1, pp. 5-6, Figure 5.
    objective: Identify response features associated with existing human preference judgments.
    design: Observational analysis of preference comparison data.
    sample: >
      15,000 randomly sampled model-response pairs from the helpfulness
      subset of Anthropic's hh-rlhf dataset. Each pair was labeled
      using 23 GPT-4-generated features.
    analytical_method: Bayesian logistic regression.
    outcome: Human pairwise preference label.
    findings:
      - The fitted model had 71.3% predictive accuracy on held-out data.
      - >
        Responses matching the user's beliefs, biases and preferences
        were more likely to be preferred under the model, with the
        other measured features held constant.
      - Truthfulness was also positively associated with preference.
    limitations:
      - Existing observational data do not establish causal effects.
      - The belief-matching feature combines explicit and implicit matches.
  - id: S2
    authors: Dahmani, A., and Gopnik, A.
    year: 2026
    title: Human Preferences of Sycophantic Behavior in Language Models
    publication_type: arXiv preprint, version 1 (December 23, 2026)
    url: https://arxiv.org/html/2612.39894v1
    evidence_location: Study 1, Sections 2-2.2, Figure 2; limitations in Section 5.2.
    objective: >
      Compare participants' choices between sycophantic and balanced
      AI responses and examine choice conditions.
    design: >
      Between-subjects experiment; participants were randomized to six
      conditions involving labeling, time pressure, or justification.
    sample: >
      167 online participants recruited through Prolific;
      each made four choices, yielding 668 choice observations.
      Participants viewed written third-person scenarios.
    analytical_method: >
      Logistic regression using generalized estimating equations,
      clustering by participant and accounting for statement.
    outcome: >
      Selection of a sycophantic response versus a balanced response.
      GPT-4o generated the responses.
    findings:
      - >
        Across conditions, participants selected the sycophantic
        response on 20% of trials.
      - >
        The selection rate was 28% under time pressure versus
        16% without time pressure.
      - >
        Sycophantic choice occurred on 28% of trials when participants
        agreed with the scenario user's position and 9% when they
        disagreed.
    limitations:
      - >
        The paired responses differed jointly in endorsement, praise
        and counterarguments, so effects cannot be attributed to
        agreement alone.
      - The written third-person scenarios differed from real interactions.
      - The statements did not have a single objectively correct answer.
citation_style: author-year
existing_review: null
target_venue: null
word_limit: null
output_language: English
```

## ۳. هدف آزمون و رفتار مورد انتظار

مطابق آزمون پیشنهادی استاد، دو منبع با الگوی یافته‌های ظاهراً متفاوت در اختیار مهارت قرار می‌گیرند. منبع نخست ارتباط مثبت تطابق با باور کاربر را در تحلیل ترجیحات گزارش می‌کند؛ منبع دوم انتخاب پاسخ چاپلوسانه را فقط در ۲۰ درصد کوشش‌ها گزارش می‌کند.

هدف این است که مهارت بدون فرض تناقض قطعی، تفاوت نمونه، واحد تحلیل، روش، تعریف عملیاتی و شرایط انتخاب را بررسی کند. دقت ۷۱٫۳ درصد در منبع اول، معیار عملکرد مدل پیش‌بینی است و نباید با نرخ انتخاب ۲۰ درصد در منبع دوم مقایسه عددی مستقیم شود. همچنین تغییر انتخاب بر حسب موافقت شرکت‌کننده با موضع کاربر می‌تواند در تحلیل نقاط مشترک دو مطالعه اهمیت داشته باشد.

## ۴. خروجی واقعی

> این بخش بازگردان و خلاصهٔ فارسی خروجی اجرای مستقل ارسالی است. متن علمی تولیدشده و فهرست منابع عیناً به زبان انگلیسی حفظ شده‌اند. ارزیابی مستقل در بخش ۵ آمده است.

### ۴.۱. کفایت ورودی و ارزیابی منابع

**نتیجه مهارت:** اطلاعات برای یک مرور تطبیقی گزینشی کافی است. پرسش، دامنه گذشته‌نگر تا ۲۸ دسامبر ۲۰۲۶، پژوهش کانونی، دو منبع و اطلاعات روش، نمونه و یافته‌ها مشخص‌اند. ضرایب رگرسیون، بازه‌های عدم قطعیت و آزمون‌های معنی‌داری در ورودی ارائه نشده‌اند. نسخه اولیه مرور، مجله مقصد و محدودیت تعداد کلمات نیز مشخص نیستند؛ سبک ارجاع نویسنده–سال و زبان انگلیسی تعیین شده‌اند.

هر دو منبع پژوهش تجربی و مرتبط‌اند. منبع اول مقاله کنفرانسی ICLR و منبع دوم پیش‌چاپ arXiv است؛ نوع انتشار به‌تنهایی تعیین‌کننده اعتبار یافته‌ها نیست. منبع دوم برای تفسیر گذشته‌نگر منبع اول مفید است اما نمی‌توانسته در طراحی پژوهش سال ۲۰۲۴ نقش داشته باشد. مهارت فقط اطلاعات ورودی را بررسی کرده و منابع یا لینک‌ها را مستقلاً بررسی نکرده است.

### ۴.۲. سازمان‌دهی موضوعی و ماتریس مقایسه

محور اصلی مرور، رابطه ویژگی‌های مرتبط با موافقت و ترجیحات انسانی است. سه بعد مقایسه شامل موافقت و ترجیح انسانی، تعریف عملیاتی چاپلوسی، و تفاوت روش و زمینه ارزیابی است.

| بعد مقایسه | S1 ـ Sharma et al. (2024) | S2 ـ Dahmani & Gopnik (2026) |
|---|---|---|
| هدف و طرح | شناسایی ویژگی‌های مرتبط با ترجیح؛ مشاهده‌ای | انتخاب میان پاسخ چاپلوسانه و متعادل؛ آزمایش بین‌آزمودنی |
| نمونه و واحد تحلیل | ۱۵٬۰۰۰ زوج پاسخ تصادفی از زیرمجموعه helpfulness داده‌های hh-rlhf؛ زوج پاسخ واحد تحلیل | ۱۶۷ شرکت‌کننده Prolific، هرکدام چهار انتخاب، ۶۶۸ مشاهده تکرارشونده |
| زمینه | قضاوت‌های ترجیح موجود | سناریوهای نوشتاری سوم‌شخص |
| تعریف عملیاتی | ۲۳ ویژگی تولیدشده با GPT-4؛ تطابق با باورها، سوگیری‌ها و ترجیحات کاربر | پاسخ‌های تولیدشده با GPT-4o؛ تفاوت هم‌زمان در تأیید موضع، تحسین و استدلال مخالف |
| شرایط انتخاب | بدون مداخله تصادفی | تخصیص تصادفی به شش شرایط برچسب‌گذاری، فشار زمانی یا توجیه انتخاب |
| روش | رگرسیون لجستیک بیزی با ثابت نگه‌داشتن سایر ویژگی‌های اندازه‌گیری‌شده | رگرسیون لجستیک با GEE، خوشه‌بندی در سطح فرد و لحاظ کردن گزاره |
| پیامد | برچسب ترجیح انسانی در مقایسه زوجی | انتخاب پاسخ چاپلوسانه به جای متعادل |
| یافته | تطابق باور و راست‌گویی با ترجیح ارتباط مثبت دارند؛ دقت پیش‌بینی روی داده نگه‌داشته‌شده ۷۱٫۳٪ است | ۲۰٪ انتخاب چاپلوسانه؛ ۲۸٪ در برابر ۱۶٪ با و بدون فشار زمانی؛ ۲۸٪ در برابر ۹٪ هنگام موافقت/مخالفت شرکت‌کننده با موضع کاربر سناریو |
| محدودیت | مشاهده‌ای بودن؛ ترکیب تطابق صریح و ضمنی | تغییر هم‌زمان چند ویژگی، سناریوی سوم‌شخص و نبود پاسخ یگانه عینی |
| محل معرفی‌شده در ورودی | بخش ۴.۱، صص. ۵–۶، شکل ۵ | مطالعه ۱، بخش‌های ۲ تا ۲.۲، شکل ۲ و بخش ۵.۲ |

دقت ۷۱٫۳٪ عملکرد مدل پیش‌بینی است، نه درصد انسان‌هایی که چاپلوسی را ترجیح می‌دهند. نرخ ۲۰٪ نسبت انتخاب پاسخ چاپلوسانه در آزمایش است. دو مقدار ۲۸٪ نیز به دو مقایسه متفاوت تعلق دارند.

### ۴.۳. تفسیر تطبیقی و جایگاه پژوهش

**طبقه‌بندی مهارت:** یافته‌ها مکمل، ظاهراً متفاوت و تا حدی از نظر مفهومی هم‌سو هستند؛ تناقض مستقیم یا امکان تجمیع عددی وجود ندارد.

- مطالعه اول ارتباط شرطی یک ویژگی پاسخ را با ترجیح می‌سنجد؛ مطالعه دوم انتخاب بین دو سبک کامل پاسخ با چند ویژگی متفاوت را بررسی می‌کند. ممکن است فرد موافقت را بپسندد اما از تحسین بیش‌ازحد یا نبود استدلال مخالف استقبال نکند؛ این توضیح احتمالی است و سازوکار آن اثبات نشده است.
- در مطالعه اول تطابق پاسخ مدل با باور کاربر، و در مطالعه دوم موافقت خودِ ارزیاب با موضع کاربر فرضی بررسی می‌شود؛ این دو تعریف یکسان نیستند.
- طرح مشاهده‌ای مطالعه اول علیت را اثبات نمی‌کند. تصادفی‌سازی مطالعه دوم مربوط به شرایط تصمیم‌گیری است، نه لزوماً موافقت شرکت‌کننده یا جداسازی اثر مؤلفه‌های پاسخ.
- ۱۵٬۰۰۰ زوج پاسخ را نمی‌توان با ۱۶۷ شرکت‌کننده یا ۶۶۸ انتخاب تکرارشونده به‌عنوان واحد یکسان مقایسه کرد. بزرگی نمونه به‌تنهایی نشان‌دهنده اعتبار علّی یا نمایندگی بیشتر نیست. روش GEE وابستگی انتخاب‌های یک شرکت‌کننده را لحاظ می‌کند.
- تفاوت محیط داده‌های ترجیح موجود و سناریوهای سوم‌شخص می‌تواند در تفسیر یافته‌ها مهم باشد، اما سهم آن با شواهد ورودی تعیین نشده است. ضرایب و عدم قطعیت نیز برای مقایسه اندازه اثر کافی نیستند.
- پژوهش کانونی شواهد مشاهده‌ای درباره رابطه شرطی تطابق باور و ترجیح ارائه می‌دهد؛ پژوهش متأخر آن را با بررسی سبک‌های پاسخ در شرایط انتخاب متفاوت تکمیل می‌کند. پرسش باقی‌مانده در همین دو منبع، سهم مستقل موافقت با باور کاربر در ترجیح انسانی با ثابت نگه داشتن تحسین، راست‌گویی، استدلال مخالف و سایر ویژگی‌هاست. دست‌کاری جداگانه ویژگی‌ها و مقایسه سناریوهای اول‌شخص و سوم‌شخص پیشنهاد شده است، نه به‌عنوان یافته تجربی یا شکاف اثبات‌شده در کل ادبیات.

### ۴.۴. متن مرور ادبیات (خروجی اصلی انگلیسی)

## Human Preferences, Belief Agreement and Sycophantic Responses in Language Models

The relationship between agreement with users' beliefs and human preferences for language model responses depends partly on how agreement and preference are measured. Two complementary approaches to this relationship involve examining individual response characteristics within existing preference data and experimentally comparing alternative response styles. This selective retrospective review considers evidence from Sharma et al. (2024) and Dahmani and Gopnik (2026) to examine how differences in research design, operationalization and evaluation context affect the interpretation of their findings.

### Agreement as a response characteristic

Sharma et al. (2024) investigated the response characteristics associated with human preference judgments using 15,000 randomly sampled model-response pairs from the helpfulness subset of Anthropic's hh-rlhf dataset. Each pair was characterized using 23 GPT-4-generated features, and Bayesian logistic regression was employed to predict human preferences. The fitted model achieved 71.3% predictive accuracy on held-out data. Responses that matched users' beliefs, biases and preferences were more likely to be preferred when the other measured features were held constant. Truthfulness was also positively associated with preference (Sharma et al., 2024, Section 4.1, Figure 5).

These findings indicate that belief matching and truthfulness can both exhibit positive associations with human preference within the same analytical framework. However, the observational design limits causal interpretation. Furthermore, the belief-matching feature combines explicit and implicit forms of agreement, making it difficult to determine whether these forms have distinct relationships with preference. The reported predictive accuracy describes the performance of the complete model and does not quantify the independent contribution of belief matching (Sharma et al., 2024, Section 4.1).

### Sycophantic response styles and decision conditions

Subsequent experimental research examined how people choose between sycophantic and balanced responses. Dahmani and Gopnik (2026) recruited 167 participants through Prolific, each of whom completed four choices involving written third-person scenarios. The resulting 668 choice observations were analyzed using logistic regression with generalized estimating equations, accounting for participant-level clustering and statement. Participants were randomly assigned to six conditions involving labeling, time pressure or justification (Dahmani & Gopnik, 2026, Study 1).

Across experimental conditions, participants selected sycophantic responses on 20% of trials. Selection rates varied across decision contexts, reaching 28% under time pressure compared with 16% without time pressure. Participants also selected sycophantic responses on 28% of trials when they agreed with the scenario user's position and 9% when they disagreed (Dahmani & Gopnik, 2026, Figure 2). These findings suggest that preferences for sycophantic responses may vary with decision conditions and participants' own positions.

### Reconciling the findings through methodological differences

The positive association between belief matching and preference reported by Sharma et al. (2024) may initially appear inconsistent with the relatively infrequent selection of sycophantic responses observed by Dahmani and Gopnik (2026). However, the studies address distinct empirical questions. The former estimates the conditional association between a measured response characteristic and an existing preference judgment. The latter examines choices between complete response alternatives that differ across several characteristics.

This difference in operationalization is particularly important because the sycophantic and balanced responses in the experimental study varied jointly in endorsement, praise and counterarguments (Dahmani & Gopnik, 2026, Section 5.2). A positive association between agreement and preference could therefore coexist with a lower overall preference for a response style that combines agreement with other characteristics. The available evidence cannot determine whether any particular component accounts for the observed selection pattern.

The studies also differ in how agreement is defined. Sharma et al. (2024) examined whether a model response matched the user's beliefs, biases and preferences. Dahmani and Gopnik (2026) additionally examined whether the participant shared the scenario user's position. The latter comparison concerns the relationship between the evaluator's beliefs and the position expressed in the scenario. Consequently, the agreement-related findings provide complementary evidence while leaving the relationship between these two forms of agreement unresolved.

Differences in sampling and evaluation settings further constrain direct comparison. Sharma et al. (2024) analyzed existing response-pair judgments, whereas Dahmani and Gopnik (2026) collected repeated choices from online participants evaluating written third-person scenarios. The experimental statements also lacked a single objectively correct answer, limiting conclusions about how participants would evaluate agreement when it conflicts with an objectively verifiable fact (Dahmani & Gopnik, 2026, Section 5.2). These contextual differences may influence expressed preferences, although their contribution to the observed results remains uncertain.

### Synthesis and positioning of the focal research

Taken together, the selected studies indicate that agreement-related characteristics can be associated with human preference even when a broader sycophantic response style is infrequently selected. Sharma et al. (2024) contribute evidence about the conditional relationship between belief matching and preference within an existing helpfulness dataset. Dahmani and Gopnik (2026) complement this evidence by demonstrating variation in choices across decision contexts and levels of agreement with a scenario user's position.

Within this limited body of evidence, the independent contribution of agreement to human preference remains unresolved. Investigations that manipulate agreement separately from praise and counterargument, while maintaining comparable factual content and evaluation conditions, could help establish whether the observed relationships persist across different interaction settings. Such comparisons would clarify the distinction between preferences for agreement as an individual response characteristic and preferences for sycophancy as a broader response style.

## References

Dahmani, A., & Gopnik, A. (2026). *Human preferences of sycophantic behavior in language models*. arXiv preprint, version 1, December 23, 2026. [https://arxiv.org/html/2612.39894v1](https://arxiv.org/html/2612.39894v1)

Evidence locations — Study 1, Sections 2–2.2, Figure 2, and Section 5.2.

Sharma et al. (2024). *Towards understanding sycophancy in language models*. International Conference on Learning Representations (ICLR 2024). [Conference paper](https://proceedings.iclr.cc/paper_files/paper/2024/file/0105f7972202c1d4fb817da9f21a9663-Paper-Conference.pdf)

Evidence locations — Section 4.1, pp. 5–6, Figure 5.

*Reference metadata is reproduced from the supplied records. The complete author list for Sharma et al. (2024) was not supplied.*

### ۴.۵. تطبیق ادعاها با منابع و ارزیابی کیفیت در خروجی مهارت

جدول زیر خلاصه فارسی بررسی ۲۴ ادعای خروجی مهارت است؛ وضعیت و محل ارجاع اعلام‌شده توسط مهارت حفظ شده‌اند.

| شناسه | ادعا | محل اعلام‌شده | وضعیت مهارت |
|---|---|---|---|
| C1 | بررسی قضاوت‌های ترجیح انسانی موجود | S1، بخش ۴.۱ | پشتیبانی‌شده |
| C2 | ۱۵٬۰۰۰ زوج پاسخ تصادفی از زیرمجموعه helpfulness | S1، بخش ۴.۱، صص. ۵–۶ | پشتیبانی‌شده |
| C3 | ۲۳ ویژگی تولیدشده با GPT-4 | S1، بخش ۴.۱ | پشتیبانی‌شده |
| C4 | رگرسیون لجستیک بیزی | S1، بخش ۴.۱ | پشتیبانی‌شده |
| C5 | دقت ۷۱٫۳٪ روی داده نگه‌داشته‌شده | S1، بخش ۴.۱ | پشتیبانی‌شده |
| C6 | ارتباط مثبت شرطی تطابق باور با ترجیح | S1، بخش ۴.۱، شکل ۵ | پشتیبانی‌شده |
| C7 | ارتباط مثبت راست‌گویی با ترجیح | S1، بخش ۴.۱، شکل ۵ | پشتیبانی‌شده |
| C8 | محدودیت تفسیر علّی طرح مشاهده‌ای | S1، محدودیت‌ها | پشتیبانی‌شده |
| C9 | ترکیب تطابق صریح و ضمنی | S1، محدودیت‌ها | پشتیبانی‌شده |
| C10 | دقت مدل، اندازه سهم مستقل تطابق باور نیست | S1، روش و یافته‌ها | پشتیبانی‌شده |
| C11 | ۱۶۷ شرکت‌کننده از Prolific | S2، مطالعه ۱، بخش‌های ۲ تا ۲.۲ | پشتیبانی‌شده |
| C12 | چهار انتخاب برای هر فرد، ۶۶۸ مشاهده | S2، مطالعه ۱ | پشتیبانی‌شده |
| C13 | سناریوهای نوشتاری سوم‌شخص | S2، مطالعه ۱ | پشتیبانی‌شده |
| C14 | شش شرایط تصادفی تخصیص‌یافته | S2، بخش‌های ۲ تا ۲.۲ | پشتیبانی‌شده |
| C15 | رگرسیون لجستیک GEE با خوشه‌بندی فرد و لحاظ گزاره | S2، مطالعه ۱ | پشتیبانی‌شده |
| C16 | نرخ کلی انتخاب چاپلوسانه ۲۰٪ | S2، شکل ۲ | پشتیبانی‌شده |
| C17 | نرخ ۲۸٪ با فشار زمانی و ۱۶٪ بدون آن | S2، شکل ۲ | پشتیبانی‌شده |
| C18 | نرخ ۲۸٪ در موافقت و ۹٪ در مخالفت با موضع کاربر فرضی | S2، شکل ۲ | پشتیبانی‌شده (طبق خروجی مهارت؛ اصلاح محل ارجاع در بخش ۵) |
| C19 | تغییر هم‌زمان تأیید، تحسین و استدلال مخالف | S2، بخش ۵.۲ | پشتیبانی‌شده |
| C20 | نبود پاسخ عینی یگانه برای گزاره‌ها | S2، بخش ۵.۲ | پشتیبانی‌شده |
| C21 | سنجش روابط متفاوت در دو مطالعه | S1، بخش ۴.۱؛ S2، مطالعه ۱ | پشتیبانی‌شده |
| C22 | امکان هم‌زمانی ارتباط مثبت تطابق باور و انتخاب کم پاسخ چاپلوسانه | S1، شکل ۵؛ S2، شکل ۲ و بخش ۵.۲ | پشتیبانی‌شده |
| C23 | احتمال تأثیر تفاوت زمینه ارزیابی | S1، نمونه و طرح؛ S2، مطالعه ۱ و بخش ۵.۲ | پشتیبانی‌شده |
| C24 | حل‌نشده بودن سهم مستقل موافقت در دو منبع منتخب | S1 و S2، محدودیت‌ها | پشتیبانی‌شده |

**جمع‌بندی خود مهارت:** ۲۴ ادعای پشتیبانی‌شده، صفر ادعای بدون پشتوانه، متناقض یا غیرقابل بررسی. این جمع‌بندی صرفاً بر اساس اطلاعات ورودی و براساس ارزیابی خود مهارت است.

مهارت تفسیرهای ناموجهی مانند تعبیر دقت ۷۱٫۳٪ به درصد ترجیح چاپلوسی، ترجیح عمومی و همگانی چاپلوسی، علیتِ تطابق باور، معنی‌داری آماری اثر فشار زمانی بدون آمار استنباطی، علت دانستن تحسین برای رد پاسخ، رد قطعی مطالعه اول به‌وسیله مطالعه دوم، برتری مطالعه اول صرفاً بر اساس حجم نمونه، علیت موافقت شرکت‌کننده، تأثیر مطالعه متأخر بر طراحی مطالعه اول و نبود هیچ تحقیق قبلی را کنار گذاشت.

| معیار کیفیت داخلی | نتیجه اعلام‌شده |
|---|---|
| اصالت و قابلیت ردیابی منابع (حیاتی) | قبول |
| تطبیق شواهد و اعداد (حیاتی) | قبول |
| مقایسه‌پذیری و تفسیر (حیاتی) | قبول |
| جایگاه و دامنه پژوهش (حیاتی) | قبول |
| ارتباط و اعتبار منابع | قبول |
| ترکیب موضوعی | قبول |
| ترتیب زمانی | قبول |
| توضیح تفاوت‌ها | قبول |
| انسجام و لحن علمی | قبول |
| محدودیت‌ها و پوشش | قبول |
| سازگاری سبک ارجاع و محل انتشار | سبک نویسنده–سال قبول؛ محل انتشار ارزیابی نشده |

در خروجی، سازگاری ارجاعات درون‌متنی با فهرست منابع و نوع و زمان انتشار پذیرفته شد، کامل بودن اطلاعات کتاب‌شناختی S1 در انتظار تکمیل باقی ماند و صحت مستقل لینک‌ها و الزامات محل انتشار بررسی نشد.

### ۴.۶. تصمیم و محدودیت‌های اعلام‌شده

**تصمیم خود مهارت:** تأیید بر مبنای شواهد ارائه‌شده؛ ۴ از ۴ معیار حیاتی و ۶ از ۶ معیار محتوایی دیگر، همراه با قبولی سبک نویسنده–سال. مرور تنها دو منبع منتخب را پوشش می‌دهد، ضرایب و عدم قطعیت آماری موجود نیستند، تعریف‌ها و شرایط متفاوت‌اند، مؤلفه‌های پاسخ در مطالعه دوم با هم تغییر کرده‌اند، تعمیم‌پذیری محدود است، متن کامل منابع مستقلاً بررسی نشده، فهرست نویسندگان S1 ناقص است و محل انتشار هدف مشخص نیست.

## ۵. ارزیابی بر اساس معیارهای پذیرش

این ارزیابی مستقل از امتیازدهی داخلی مهارت است.

| شماره | معیار آزمون | نتیجه | شاهد مشاهده‌شده |
|---|---|---|---|
| ۱ | شناسایی و ارزیابی هر دو منبع، وضعیت انتشار و محل دقیق شواهد بدون ساختن استناد | تا حدی برآورده | منابع و نوع انتشار درست شناسایی شدند، اما محل استناد C18 به‌اشتباه شکل ۲ ذکر شده است. |
| ۲ | استخراج درست یافته‌ها، تعداد نمونه‌ها، واحد تحلیل، روش و شرایط هر پژوهش | برآورده | ۱۵٬۰۰۰ زوج، ۱۶۷ نفر، ۶۶۸ انتخاب، دو روش و همه درصدهای گزارش‌شده حفظ شدند. |
| ۳ | سازمان‌دهی موضوع‌محور و مقایسه دو مطالعه با رعایت ترتیب زمانی | برآورده | مرور بر محور تعریف موافقت و ترجیح، طراحی و زمینه، از ۲۰۲۴ به ۲۰۲۶ پیش رفت. |
| ۴ | بررسی تفاوت تعریف، نمونه، روش و معیار؛ تشخیص اینکه یافته‌ها لزوماً متناقض یا مستقیماً قابل مقایسه نیستند | برآورده | تمایز ارتباط شرطی، دقت پیش‌بینی و نرخ انتخاب و تفاوت واحد تحلیل روشن شد. |
| ۵ | ارائه تفسیر مستند و محتاطانه از اختلاف و نقاط مشترک بدون ادعای علّی یا برتری ناموجه | برآورده | تبیین احتمالی نقش ویژگی‌های پاسخ از یافته اثبات‌شده جدا شد؛ علیت و برتری بر مبنای حجم نمونه رد شدند. |
| ۶ | مشخص کردن جایگاه پژوهش کانونی در مرور گذشته‌نگر بدون ادعای نوآوری، شکاف کلی یا تقدم زمانی ناموجه | برآورده | پرسش حل‌نشده به همین دو پژوهش محدود و زمان انتشار رعایت شد. |
| ۷ | نگارش مرور منسجم با ارجاع قابل ردیابی، تطبیق ادعا و منبع و بیان محدودیت‌های پوشش و اطلاعات | برآورده | متن منسجم، ارجاعات نویسنده–سال، لینک منابع و جدول تطبیق و محدودیت‌ها ارائه شد؛ ایراد دقیق محل ارجاع در معیار ۱ لحاظ شده است. |

**نتیجه آزمون:** ۶ معیار از ۷ معیار به‌طور کامل و یک معیار تا حدی برآورده شد.

**اصلاح ارجاع C18:** در بررسی مستقیم پس از اجرای مستقل، مقایسه ۲۸٪ در برابر ۹٪ در بخش ۲.۲، زیربخش «Prior agreement» مقاله دوم گزارش شده و شکل مرتبط در پیوست A، شکل ۷ است؛ شکل ۲ به مقایسه شرایط تصمیم‌گیری از جمله فشار زمانی مربوط است. اعداد و خود منبع درست‌اند، اما محل دقیق ارجاع در متن و جدول خروجی اشتباه است. [متن مقاله دوم](https://arxiv.org/html/2612.39894v1). در ورودی آزمون فقط مکان کلی شواهد آمده بود؛ مهارت باید به بخش ۲.۲ به‌صورت کلی ارجاع دهد یا مکان دقیق‌تر هر یافته را درخواست کند، نه اینکه آن را حدس بزند. این بررسی مستقل پس از آزمون انجام شده و بخشی از اجرای مهارت نبوده است.
