---
language:
- fa
- en
pretty_name: Granite H-1B bilingual adaptation closeout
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

# Granite H-1B bilingual adaptation closeout

**TAVANA AI Research · TR-005 v0.1 · technical-report · E2**

## Intended use

Inspection of bounded research evidence, not a training corpus or independent benchmark.

## Methods

Local controlled adaptation pilot of the same Granite H-1B model family, comparing Original, Cycle2, CPT, SFT and a CLO-inspired language preference arm. The closeout records 248 current CLO reviews and 744 reviews across three P03 arms. Matched chosen rows/order and initialization, not matched wall-clock compute or absolute gradient scale. CLO is inspired by language preference, not a reproduction of a published algorithm; no wrong-meaning negative pairs. Historical local training, not a CPU-only training claim.

## Provenance

TAVANA first-party project evidence; exact source hashes in protocol. No raw protected records or third-party artifacts included.

## Evaluation

No candidate was admitted for release. Cycle2 had the highest Persian and English diagnostic score among the trained H-1B variants in this closeout, but did not meet bilingual mastery. CLO and SFT show language-direction trade-offs; no promotion is justified.

## Limitations

E2 local controlled pilot, one reviewer, repeated development panels, small per-task samples, ambiguous publisher labels and subjective partial credit. Score agreement is not independent review. The fresh reserve was not run. Earlier external-source verification claims are expressly unverified per erratum; this report makes no external paper-specific claims. No raw answers, data or model weights distributed. Hardware and full runtime configuration are not established by the closeout record alone.

Reuse license: not-granted.

## فارسی

# خاتمه پژوهش تطبیق دوزبانه Granite H-1B

## کاربرد

بررسی شواهد محدود پژوهشی، نه پیکره آموزش یا بنچمارک مستقل.

## روش

مطالعه مقدماتی کنترل‌شده محلی روی خانواده Granite H-1B شامل مدل اصلی، Cycle2، CPT، SFT و شاخه ترجیح زبانی الهام‌گرفته از CLO. سند خاتمه ۲۴۸ بازبینی CLO فعلی و ۷۴۴ بازبینی در سه شاخه P03 را ثبت کرده است. ردیف‌های منتخب، ترتیب و مقداردهی اولیه هم‌شرایط بوده‌اند، نه زمان محاسبه یا مقیاس مطلق گرادیان. CLO الهام‌گرفته از ترجیح زبانی است نه بازتولید الگوریتم منتشرشده؛ زوج منفی با معنای اشتباه نداشته است. آموزش تاریخی محلی بوده و ادعای آموزش صرفاً CPU ندارد.

## منشأ

شواهد دست‌اول پروژه توانا؛ هش منابع در پروتکل. رکورد محافظت‌شده خام یا مصنوعات شخص ثالث در بسته وجود ندارد.

## ارزیابی

هیچ نامزدی مجوز انتشار مدل نگرفت. Cycle2 میان نسخه‌های آموزش‌دیده H-1B این خاتمه بالاترین امتیاز تشخیصی فارسی و انگلیسی را داشت، ولی به تسلط دوزبانه نرسید. CLO و SFT دارای مصالحه در جهت‌های زبانی‌اند؛ ارتقای مدل توجیه نشده است.

## محدودیت‌ها

مطالعه مقدماتی محلی E2 با یک بازبین، مجموعه‌های توسعه تکرارشده، نمونه کوچک در هر وظیفه، برچسب مبهم ناشر و قضاوت ذهنی نمره جزئی. توافق امتیازها بازبینی مستقل نیست. مجموعه ذخیره تازه اجرا نشد. ادعاهای قبلی درباره بررسی منابع بیرونی طبق اصلاحیه احراز نشده‌اند؛ این گزارش هیچ ادعای عددی یا اختصاصی درباره مقاله بیرونی ندارد. پاسخ خام، داده یا وزن مدل توزیع نمی‌شود. سخت‌افزار و پیکربندی کامل اجرا فقط از سند خاتمه احراز نمی‌شوند.

مجوز بازاستفاده: not-granted.

[English report](report-en.md) | [گزارش فارسی](report-fa.md) | [Citation](CITATION.cff)
