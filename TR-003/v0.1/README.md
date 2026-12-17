---
language:
- fa
- en
pretty_name: Granite native developer probes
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

# Granite native developer probes

**TAVANA AI Research · TR-003 v0.1 · technical-report · E2**

## Intended use

Inspection of bounded research evidence, not a training corpus or independent benchmark.

## Methods

Original IBM Granite 4.0 H-1B revision d18cca4c121edb87d022116d281ce212c9136f57; Transformers 4.57.6, PyTorch 2.15.0+cpu, FP32, 16 threads, greedy, 128 generated-token and 120-second per-case budgets. Strict rubric fixed before inference; no live tools, no weight changes. Model and publisher file hashes verified before and after.

## Provenance

TAVANA first-party project evidence; exact source hashes in protocol. No raw protected records or third-party artifacts included.

## Evaluation

Four completed developer probes: one strict pass, three strict failures. Correct partial semantics are not rescored. No training or production acceptance.

## Limitations

Four development probes, no independent or sealed holdout, no workload representative quality estimate; no CPU model or total RAM stated; RSS is process peak and not per-case allocation. Raw prompts and model outputs omitted from this release. Results do not establish training runtime qualification.

Reuse license: not-granted.

## فارسی

# آزمون‌های توسعه‌دهنده قابلیت‌های بومی Granite

## کاربرد

بررسی شواهد محدود پژوهشی، نه پیکره آموزش یا بنچمارک مستقل.

## روش

مدل اصلی IBM Granite 4.0 H-1B با بازبینی d18cca4c121edb87d022116d281ce212c9136f57؛ Transformers 4.57.6 و PyTorch 2.15.0+cpu، محاسبه FP32، شانزده رشته، greedy، سقف ۱۲۸ توکن خروجی و ۱۲۰ ثانیه برای هر مورد. معیار سخت‌گیرانه پیش از استنتاج ثابت شد؛ ابزار واقعی فراخوانی نشد و وزن تغییر نکرد. هش مدل و فایل‌های ناشر پیش و پس از آزمون کنترل شد.

## منشأ

شواهد دست‌اول پروژه توانا؛ هش منابع در پروتکل. رکورد محافظت‌شده خام یا مصنوعات شخص ثالث در بسته وجود ندارد.

## ارزیابی

چهار آزمون توسعه‌دهنده تکمیل شد: یک موفقیت و سه شکست با معیار سخت‌گیرانه. درستی جزئی معنا موجب تغییر نمره نشده است. هیچ آموزش یا پذیرش عملیاتی انجام نشد.

## محدودیت‌ها

چهار آزمون توسعه‌دهنده، بدون آزمون مستقل یا مجموعه مهروموم‌شده و فاقد تخمین کیفیت نماینده بارکاری. مدل CPU و کل RAM گزارش نشده؛ RSS اوج فرایند است نه تخصیص مستقل هر مورد. پرسش‌ها و خروجی خام در این انتشار نیستند. نتایج احراز صلاحیت موتور آموزش نیستند.

مجوز بازاستفاده: not-granted.

[English report](report-en.md) | [گزارش فارسی](report-fa.md) | [Citation](CITATION.cff)
