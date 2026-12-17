# بررسی گذشته‌نگر قابلیت گردش کار CPU در Granite.Build

**گزارش گذشته‌نگر شواهد گردش کار | E1 | بدون بازتولید مستقل**

## چکیده و سؤال پژوهش
آیا بستر رسمی Granite.Build می‌تواند گردش آموزش LoRA و استنتاج وابسته به Adapter را در محیط CPU-only و بدون تغییر کد اصلی مراحل سازنده اجرا کند؟ شواهد ۱۵ و ۱۶ دسامبر ۲۰۲۶ از آزمون‌های مصنوعی استخراج شده‌اند. اجرای دو Target و اتصال Adapter موفق بود؛ با این حال هر دو پاسخ نهایی خالی بودند. نتیجه صرفاً احراز محدود اتصال و اجرای گردش کار است، نه موفقیت یادگیری یا آمادگی تولید.

## طراحی و محیط
محیط مستعار Compute-C. رکورد زیرساختی جداگانه مورخ ۱۴ دسامبر: Xeon E5-2690 v3 @ 2.60 GHz، ۳۲ vCPU، دو سوکت مجازی با ۱۶ پردازنده منطقی، دو NUMA مهمان، RAM قابل مشاهده ۹۴٫۳۸ GiB پس از ارتقا، VMware. این رکورد خط مبناست و ثبت هم‌زمان مصرف حافظه هر اجرای آموزش نیست. نسخه Python در پیش‌بررسی 3.12.3 بود. نسخه Granite.Build و Commit در environment.json تثبیت شده‌اند. محیط اجرای CPU و محیط سرور گردش کار مستقل بودند؛ فهرست وابستگی‌های سرور به معنی قفل وابستگی Trainer نیست. ثبت کامل نسخه‌های مؤثر Trainer در هر مرحله هنوز در رکوردهای منتخب احراز نشده است.

## روش
مدل تصادفی FP32 با معماری granitemoehybrid، دو لایه، hidden size=64، intermediate size=128، چهار attention head و دو KV head، context=256، seed=42 و ۸ رشته در ساخت Fixture. دو مثال مصنوعی، LoRA rank=4، alpha=8، dropout=0، batch=1، gradient accumulation=1، learning rate=0.0001، دو گام و router auxiliary loss=0. در گردش دو Target، OMP و MKL هر یک ۸، GPU غیرفعال، حالت آفلاین فعال؛ Target استنتاج Adapter خروجی Target آموزش را دریافت کرد. سقف تولید ۸ توکن. کد اصلی مراحل سازنده طبق رسید دست‌نخورده بود؛ Bootstrap محلی و Overlay وابستگی protobuf استفاده شد. این تنظیمات نماینده آموزش یک مدل واقعی نیستند.

## یافته‌ها
جدول نتایج از مشاهدات ثبت‌شده در observations.jsonl تولید می‌شود. در اجرای مستقیم کد رسمی، loss نهایی 11.536603927612305 و زمان گزارش‌شده 0.5 ثانیه بود. این زمان یک مشاهده ثبت‌شده در Fixture کوچک است؛ تعداد توکن مؤثر آموزش و زمان کل گردش کار احراز نشده، بنابراین نرخ توکن بر ثانیه محاسبه نمی‌شود. در آزمون گردش دو Target، هش Adapter با نتیجه اجرای مستقیم یکسان بود و وضعیت استفاده از Adapter مثبت گزارش شد. هر دو خروجی متنی خالی بودند؛ نه دقت و نه حفظ قابلیت اثبات نشده است. نخستین تلاش این گردش به دلیل مقداردهی نشدن جدول مشاهده گام‌ها Pending باقی ماند. حل وابستگی‌های fm-tune (۱۰۶ بسته، بدون بسته GPU مسدودشده) تنها مرحله Resolution بود و به معنی نصب یا موفقیت آموزش نیست.

## تحلیل و محدودیت
موفقیت اجرا، موفقیت یادگیری و پذیرش محصول سه موضوع جدا هستند. آزمون کوچک تصادفی برای مقایسه سرعت Trainerها، کیفیت فارسی، پایداری checkpoint یا کارایی مدل اصلی مناسب نیست. ثبت RAM اوج، تعداد توکن‌های آموزش، زمان کل، تکرار مستقل و فاصله اطمینان در این داده‌ها موجود نیست. هیچ مدل یا آزمون جدیدی اجرا نشده است. منابع اصلی و نام میزبان و مسیرهای داخلی خصوصی‌اند. هش‌ها منشأ شواهد را مشخص می‌کنند، اما دسترسی مستقل به کل آرشیو عمومی نیست.

## منابع
- [Granite.Build](https://github.com/ibm-granite/granite.build)
- [مرجع ثابت مدل Granite H-1B](https://huggingface.co/ibm-granite/granite-4.0-h-1b/tree/d18cca4c121edb87d022116d281ce212c9136f57)
- رسیدهای تاریخی و هش‌های مندرج در provenance.json.
- این گزارش تأیید یا گواهی رسمی IBM نیست.

## بازتحلیل
کد analyze.py فقط سازگاری مشاهدات ثبت‌شده را بررسی می‌کند. بازاجرای مدل یا Runner انجام نمی‌شود.

| رکورد | وضعیت ثبت‌شده |
|---|---|
| GRN-BUILD-001 | FAIL stage=quickstart exit=1 |
| GRN-BUILD-002 | FAIL exit=1 |
| GRN-BUILD-002-v2 | PASS_VENDOR_DIRECT_SYNTHETIC_STEP |
| GRN-BUILD-003 | OBSERVATION_COMPLETE_REVIEW_BUILD_STATUS |
| GRN-BUILD-004 | PASS_OFFICIAL_TWO_TARGET_BINDING |
| direct-vendor-synthetic | PASS_VENDOR_DIRECT_SYNTHETIC_STEP |
| two-target-first-attempt | PENDING_AFTER_OBSERVER_FAILURE |
| two-target-recovery | SUCCESS |
| fm-tune-dependency-resolution | PASS_RESOLUTION_ONLY_INSTALL_NOT_STARTED |
