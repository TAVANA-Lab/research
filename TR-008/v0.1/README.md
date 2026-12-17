---
language:
- fa
- en
pretty_name: 'CPU inference cache and NUMA: retrospective paired and configuration
  evidence'
tags:
- tavana
- cpu-first
- technical-report
configs:
- config_name: observations
  data_files:
  - path: observations.jsonl
    split: observations
---

# CPU inference cache and NUMA: retrospective paired and configuration evidence

**TAVANA AI Research · TR-008 v0.1 · technical-report · E1**

## Intended use

Retrospective evidence report (E1) for offline numerical reanalysis; not a training corpus or validated benchmark.

## Methods

Fixed synthetic 786-token input, 96 output tokens, CPU-only. See report and dated environment/configuration records.

## Provenance

First-party recovered numerical observations; source hashes and linkage attached. Original internal records are private.

## Evaluation

33 historical observations including six warmups. Three cache pairs had identical recorded output hashes and median paired wall-time reduction 68.20%; none of five alternative NUMA configurations displaced the reference under the recorded criterion. No independent reproduction.

## Limitations

Retrospective E1 evidence of a fixed synthetic CPU workload; no new model run or independent reproduction. Exact individual execution timestamps, complete immutable dependency lock, physical host memory/power/storage topology and semantic quality evaluation are absent. Guest topology and dated records are not a physical-host inventory. Source records and original runners remain private; the included numerical derivatives allow offline reanalysis only. Small sample size (three measured observations per group), no confidence/significance claim or causal cross-machine comparison. No model weights, original runner or private host identity distributed.

Reuse license: not-granted.

## فارسی

# اثر Cache و NUMA بر استنتاج CPU: تحلیل گذشته‌نگر شواهد زوجی و پیکربندی

## کاربرد

گزارش گذشته‌نگر شواهد E1 برای بازتحلیل عددی آفلاین، نه پیکره آموزش یا بنچمارک اعتبارسنجی‌شده.

## روش

ورودی مصنوعی ثابت ۷۸۶ توکن، ۹۶ توکن خروجی، صرفاً CPU. روش و محیط و تنظیمات تاریخ‌دار در گزارش آمده‌اند.

## منشأ

مشاهدات عددی بازیابی‌شده دست اول؛ هش‌ها و ردیابی پیوست‌اند. سوابق داخلی اصلی خصوصی‌اند.

## ارزیابی

۳۳ مشاهده تاریخی شامل شش گرم‌سازی. هش خروجی هر سه زوج Cache یکسان و میانه کاهش زوجی زمان پاسخ ۶۸٫۲۰ درصد بود؛ هیچ پیکربندی جایگزین NUMA طبق معیار ثبت‌شده جایگزین خط مبنا نشد. بازتولید مستقل انجام نشده است.

## محدودیت‌ها

شواهد گذشته‌نگر E1 از بارکاری مصنوعی ثابت CPU؛ اجرای جدید مدل یا بازتولید مستقل انجام نشده است. زمان دقیق هر درخواست، قفل کامل وابستگی‌ها، توپولوژی حافظه، توان و ذخیره‌سازی میزبان فیزیکی و سنجش کیفیت معنایی موجود نیستند. توپولوژی مهمان و رکوردهای تاریخ‌دار جایگزین شناسنامه میزبان فیزیکی نیستند. منابع اصلی و Runner خصوصی می‌مانند و داده عددی پیوست صرفاً برای بازتحلیل آفلاین است. سه مشاهده اندازه‌گیری‌شده در هر گروه؛ بدون ادعای معناداری آماری یا مقایسه علّی میان ماشین‌ها. وزن مدل، Runner اصلی یا هویت میزبان منتشر نمی‌شود.

مجوز بازاستفاده: not-granted.

[English report](report-en.md) | [گزارش فارسی](report-fa.md) | [Citation](CITATION.cff)
