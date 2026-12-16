---
language:
- fa
- en
pretty_name: 'Bounded CPU training runtime qualification: PyTorch and QVAC'
tags:
- tavana
- cpu-first
- technical-report
configs:
- config_name: observations
  data_files:
  - path: data/observations.jsonl
    split: train
---

# Bounded CPU training runtime qualification: PyTorch and QVAC

**TAVANA AI Research · TR-002 v0.1 · technical-report · E1**

## Intended use

Inspection of synthetic runtime qualification observations; not a training corpus or benchmark.

## Methods

Four structured observation rows from recorded PyTorch full, LoRA, NF4 LoRA and QVAC synthetic CPU experiments.

## Provenance

First-party TAVANA research observation and qualification receipts, referenced by SHA-256; internal paths and raw logs omitted.

## Evaluation

Actual synthetic CPU fixture qualification: PyTorch full, LoRA and NF4 LoRA passed; QVAC trained and resumed but failed equivalence. E1, not a matched performance comparison.

## Limitations

Tiny random fixtures, different protocols, no independent replication, no real-model or throughput qualification; raw logs not included.

Reuse license: not-granted.

## فارسی

# احراز صلاحیت محدود موتورهای آموزش روی CPU: PyTorch و QVAC

## کاربرد

بررسی مشاهدات احراز صلاحیت موتور با نمونه مصنوعی؛ نه پیکره آموزش یا بنچمارک.

## روش

چهار ردیف مشاهده ساختاریافته از آزمون‌های مصنوعی CPU شامل Full، LoRA و NF4 LoRA در PyTorch و QVAC.

## منشأ

مشاهده و رسیدهای احراز صلاحیت دست‌اول توانا با هش SHA-256؛ مسیرهای داخلی و لاگ خام حذف شده‌اند.

## ارزیابی

آزمون واقعی نمونه مصنوعی CPU: روش‌های Full، LoRA و NF4 LoRA در PyTorch موفق بودند؛ QVAC آموزش و بازیابی داشت ولی هم‌ارزی بازیابی احراز نشد. سطح E1، نه مقایسه هم‌شرایط کارایی.

## محدودیت‌ها

نمونه‌های تصادفی کوچک، پروتکل‌های متفاوت، فاقد تکرار مستقل و احراز صلاحیت مدل واقعی یا سرعت؛ لاگ‌های خام در بسته نیستند.

مجوز بازاستفاده: not-granted.

[English report](report-en.md) | [گزارش فارسی](report-fa.md) | [Citation](CITATION.cff)
