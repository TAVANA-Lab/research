---
language:
- fa
- en
pretty_name: MiniCPM and LFM bilingual development diagnostic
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

# MiniCPM and LFM bilingual development diagnostic

**TAVANA AI Research · TR-004 v0.1 · technical-report · E2**

## Intended use

Inspection of bounded research evidence, not a training corpus or independent benchmark.

## Methods

Single-seed development diagnostic on CPU (seed 42, 16 threads, PyTorch 2.15.0+cpu, Transformers 4.57.6, native BF16 weights with FP32 computation, context budget 16384, time ceiling 1800 s per item). Each model used the same recorded 20-item suite (10 Persian and 10 English) but its own sampling configuration. MiniCPM: temperature 0.9, top_p 0.95; LFM: temperature 0.05, top_k 50, repetition penalty 1.05.

## Provenance

TAVANA first-party project evidence; exact source hashes in protocol. No raw protected records or third-party artifacts included.

## Evaluation

MiniCPM5-1B passed 0/10 Persian and 8/10 English content checks; LFM2.5-1.2B-Thinking passed 2/10 and 9/10 respectively. These are exploratory development observations, not a model selection or a matched inference benchmark.

## Limitations

Small development suite, one seed, model-specific sampling, no independent adjudication, no representative workload; language fidelity noted separately in source; no learning experiment. CPU model and total RAM not specified in these profiles. Aggregate effective token rates and latency are recorded observations, not matched throughput claims. No prompts, weights or raw responses are redistributed.

Reuse license: not-granted.

## فارسی

# ارزیابی تشخیصی دوزبانه MiniCPM و LFM

## کاربرد

بررسی شواهد محدود پژوهشی، نه پیکره آموزش یا بنچمارک مستقل.

## روش

ارزیابی تشخیصی توسعه روی CPU با یک Seed برابر ۴۲، شانزده رشته، PyTorch 2.15.0+cpu و Transformers 4.57.6، وزن‌های بومی BF16 و محاسبه FP32، بودجه زمینه ۱۶۳۸۴ و سقف ۱۸۰۰ ثانیه برای هر مورد. هر مدل با مجموعه ثبت‌شده ۲۰ پرسش (۱۰ فارسی و ۱۰ انگلیسی) ولی تنظیمات نمونه‌گیری اختصاصی خود آزموده شد: MiniCPM با temperature برابر 0.9 و top_p برابر 0.95؛ LFM با temperature برابر 0.05 و top_k برابر 50 و repetition penalty برابر 1.05.

## منشأ

شواهد دست‌اول پروژه توانا؛ هش منابع در پروتکل. رکورد محافظت‌شده خام یا مصنوعات شخص ثالث در بسته وجود ندارد.

## ارزیابی

MiniCPM5-1B در کنترل محتوایی فارسی صفر از ده و انگلیسی هشت از ده موفق بود؛ LFM2.5-1.2B-Thinking به‌ترتیب دو از ده و نه از ده. این مشاهدات اکتشافی توسعه هستند، نه انتخاب مدل یا بنچمارک هم‌شرایط استنتاج.

## محدودیت‌ها

مجموعه توسعه کوچک، یک Seed، نمونه‌گیری متفاوت، بدون داوری مستقل یا بارکاری نماینده؛ رعایت زبان در منبع جداگانه بررسی شده است؛ آزمایش یادگیری انجام نشده. مدل CPU و کل RAM در پروفایل‌ها ثبت نشده‌اند. نرخ مؤثر توکن و زمان ثبت‌شده ادعای سرعت هم‌شرایط نیستند. پرسش، وزن یا پاسخ خام بازتوزیع نمی‌شود.

مجوز بازاستفاده: not-granted.

[English report](report-en.md) | [گزارش فارسی](report-fa.md) | [Citation](CITATION.cff)
