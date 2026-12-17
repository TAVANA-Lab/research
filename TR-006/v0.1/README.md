---
language:
- fa
- en
pretty_name: CPU response performance and capability screening
tags:
- tavana
- cpu-first
- technical-report
configs:
- config_name: observations
  data_files:
  - path: data/observations.jsonl
    split: observations
---

# CPU response performance and capability screening

**TAVANA AI Research · TR-006 v0.1 · technical-report · E1**

## Intended use

Inspection of bounded research evidence, not a training corpus or independent benchmark.

## Methods

Historical CPU-only development runs on 25 September 2026; Ollama non-streaming API, num_gpu=0, context 2048, temperature 0. Control uses 72 canonical development cases, constrained JSON and maximum 32 generated tokens, thinking off, keep_alive 5m. Direct E1-014/E1-016 uses the same frozen 96-item development battery in both waves, 32 FA/EN/MIX each, max 48 generated tokens, thinking off, JSON decision parsing without the API schema used in control. The separate 11-item native-tool specialist uses maximum 64 tokens and mock tool definitions, not execution of external tools. The source protocol and result summaries are pinned by hashes.

## Provenance

TAVANA first-party project evidence; exact source hashes in protocol. No raw protected records or third-party artifacts included.

## Evaluation

LFM2.5-350M Q4_K_M recorded 118.77 decode tokens/s on the 72-item control workload (median full response 0.339 s, 30/72 correct), and 131.47 tokens/s on the separate 96-item direct workload (34/96 correct). Faster decode does not imply better quality or effective response throughput. No model selected.

## Limitations

E1 development screening; no sealed promotion test, independent repetition or matched artifact/runtime comparison beyond the stated lanes. Historical CPU SKU, RAM, exact thread count, runtime version and immutable model digests were not established in the selected records. Decode rate is arithmetic mean of per-request eval_count/(eval_duration/1e9) where both values exist; it excludes prefill and loading. Full request latency is measured around HTTP request; control median and recorded p95 use the original evaluator's percentile convention on successful calls. Max load is recorded, not a standardized cold-start benchmark. Effective end-to-end tokens/s, TTFT and per-language throughput are not available in these aggregates; direct-lane latency not recovered from selected reports. No raw cases, weights, or private logs distributed. No cross-lane winner score. Zero direct-contract scores with 96 invalid results indicate protocol incompatibility, not zero semantic ability.

Reuse license: not-granted.

## فارسی

# سرعت پاسخ‌گویی CPU و غربالگری قابلیت مدل‌ها

## کاربرد

بررسی شواهد محدود پژوهشی، نه پیکره آموزش یا بنچمارک مستقل.

## روش

آزمون‌های تاریخی توسعه صرفاً روی CPU در ۲۵ سپتامبر ۲۰۲۶؛ API غیرجریانی Ollama، تنظیم num_gpu=0، زمینه ۲۰۴۸ و temperature صفر. آزمون کنترل شامل ۷۲ مورد canonical توسعه، JSON مقید، سقف ۳۲ توکن خروجی، thinking خاموش و keep_alive پنج دقیقه است. آزمون مستقیم E1-014/E1-016 در هر دو موج از مجموعه ثابت ۹۶ مورد توسعه با ۳۲ مورد در هر گروه فارسی، انگلیسی و ترکیبی، سقف ۴۸ توکن خروجی، thinking خاموش و تفسیر JSON بدون قید schema آزمون کنترل استفاده می‌کند. آزمون تخصصی جداگانه ۱۱‌موردی ابزار، سقف ۶۴ توکن و تعریف ابزار ساختگی دارد و ابزار خارجی اجرا نمی‌شود. پروتکل و خلاصه نتایج منبع با هش تثبیت شده‌اند.

## منشأ

شواهد دست‌اول پروژه توانا؛ هش منابع در پروتکل. رکورد محافظت‌شده خام یا مصنوعات شخص ثالث در بسته وجود ندارد.

## ارزیابی

LFM2.5-350M Q4_K_M در آزمون کنترل ۷۲‌موردی، ۱۱۸٫۷۷ توکن تولیدی بر ثانیه (میانه کل پاسخ ۰٫۳۳۹ ثانیه، ۳۰ پاسخ درست از ۷۲) و در آزمون مستقیم جداگانه ۹۶‌موردی، ۱۳۱٫۴۷ توکن بر ثانیه (۳۴ پاسخ درست از ۹۶) ثبت کرد. سرعت تولید بالاتر به معنی کیفیت یا سرعت مؤثر پاسخ بالاتر نیست. هیچ مدل انتخاب نشده است.

## محدودیت‌ها

شواهد E1 توسعه؛ بدون آزمون پذیرش مهروموم‌شده، تکرار مستقل یا مقایسه هم‌شرایط مصنوعات و محیط اجرا فراتر از مسیرهای مشخص. مدل دقیق CPU، RAM، تعداد رشته، نسخه موتور و هش تغییرناپذیر مدل‌ها در رکوردهای منتخب احراز نشده‌اند. نرخ تولید، میانگین حسابی eval_count تقسیم بر eval_duration بر حسب ثانیه در درخواست‌های دارای هر دو مقدار است؛ پیش‌پردازش و بارگذاری را شامل نمی‌شود. زمان کل درخواست پیرامون HTTP اندازه‌گیری شده است؛ میانه و p95 کنترل طبق روش محاسبه اصلی روی درخواست‌های موفق هستند. بیشینه زمان بارگذاری مشاهده ثبت‌شده است نه بنچمارک استاندارد شروع سرد. نرخ مؤثر انتها‌به‌انتها، TTFT و سرعت تفکیکی زبان در این خلاصه‌ها در دسترس نیستند؛ زمان پاسخ مسیر مستقیم نیز از گزارش‌های منتخب استخراج نشده است. موارد خام، وزن یا لاگ خصوصی توزیع نمی‌شوند. رتبه‌بندی ترکیبی میان مسیرها نداریم. امتیاز صفر با ۹۶ خروجی نامعتبر به معنی ناسازگاری قرارداد است نه فقدان توانایی معنایی.

مجوز بازاستفاده: not-granted.

[English report](report-en.md) | [گزارش فارسی](report-fa.md) | [Citation](CITATION.cff)
