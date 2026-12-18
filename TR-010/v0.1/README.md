---
language:
- fa
- en
pretty_name: 'Tokenizer algorithm and vocabulary-size trade-offs: retrospective Tavana
  study'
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

# Tokenizer algorithm and vocabulary-size trade-offs: retrospective Tavana study

**TAVANA AI Research · TR-010 v0.1 · technical-report · E1**

## Intended use

Historical tokenizer representation-cost analysis; not a corpus or model quality benchmark.

## Methods

Fixed corpus and diagnostic; aggregate arithmetic verification; three algorithms and vocabulary sweep.

## Provenance

Private historical receipts linked by source hashes; diagnostic hash verified.

## Evaluation

On a fixed 20-million-character corpus and 85 diagnostic records, 48K SentencePiece BPE used 2350 tokens (0.311878 tokens/character). Each 48K recipe passed 68 transport probes; 64K saved 20 additional tokens over 48K at 13.312M additional embedding parameters for width 832. The 48K artifact was reused, not retrained.

## Limitations

Historical aggregate E1 evidence only. No new training or independent reproduction. Exact CPU SKU, RAM, thread scheduling and complete per-run dependency lock unavailable in selected receipts. Original tokenizer binaries and corpus not found at recorded locations. No semantic quality, downstream capability or controlled hardware performance comparison. No corpus, diagnostic text or tokenizer artifacts distributed; no additional reuse license.

Reuse license: not-granted.

## فارسی

# بررسی گذشته‌نگر الگوریتم و اندازه واژگان Tokenizer توانا

## کاربرد

تحلیل هزینه نمایش متن فارسی و ساختاری؛ نه ارزیابی کیفیت مدل و نه پیکره آموزشی.

## روش

مقایسه سه روش در ۴۸ هزار واژه و سه اندازه واژگان BPE روی پیکره و آزمون ثابت؛ بازتحلیل آفلاین.

## منشأ

رکوردهای تاریخی دست اول با هش و ردیابی؛ متن آزمون و پیکره منتشر نمی‌شوند.

## ارزیابی

روی پیکره ثابت ۲۰ میلیون کاراکتری و ۸۵ رکورد تشخیصی، SentencePiece BPE با واژگان ۴۸ هزار، ۲۳۵۰ توکن (۰٫۳۱۱۸۷۸ توکن بر کاراکتر) مصرف کرد. هر سه روش ۴۸ هزار در ۶۸ آزمون انتقال متن موفق بودند. واژگان ۶۴ هزار نسبت به ۴۸ هزار فقط ۲۰ توکن کمتر داشت، با ۱۳٫۳۱۲ میلیون پارامتر embedding بیشتر در عرض ۸۳۲. نمونه ۴۸ هزار همان نمونه قبلی است، نه آموزش مجدد.

## محدودیت‌ها

شواهد تجمیعی تاریخی E1؛ بدون آموزش مجدد یا بازتولید مستقل. مدل دقیق CPU، RAM، زمان‌بندی رشته‌ها و قفل کامل نرم‌افزار هر اجرا احراز نشده‌اند. فایل‌های اصلی Tokenizer و پیکره در مسیرهای ثبت‌شده یافت نشدند. کیفیت معنایی، قابلیت پایین‌دستی و مقایسه کنترل‌شده سرعت سخت‌افزار احراز نشده‌اند. پیکره، متن آزمون و فایل Tokenizer منتشر نمی‌شوند؛ مجوز بازاستفاده اضافی اعطا نشده است.

مجوز بازاستفاده: not-granted.

[English report](report-en.md) | [گزارش فارسی](report-fa.md) | [Citation](CITATION.cff)
