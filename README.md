# discord_tools

Userscripts for Discord, kept here as a working copy.

> [!NOTE]
> The scripts are written by [7xr](https://github.com/7xrrr) and this repo is a fork of [7xrrr/discord_tools](https://github.com/7xrrr/discord_tools). The code is not mine. Nothing here is affiliated with Discord.

| الملف | إيه هو |
|---|---|
| `ViscaSub.js` | لودر Tampermonkey — بيجيب `ViscaTools.js` من jsDelivr ويشغّله على discord.com. |
| `ViscaTools.js` | لوحة الأدوات نفسها، بتتحقن في الصفحة. |
| `script.js` | يوزرسكريبت مستقل اسمه Euiz tools، فيه نفس اللوحة. |
| `badge.js` | سكريبت صغير بينادي على endpoint النشاط في ديسكورد. |
| `sub` | ملف فاضي. |

## التركيب | Install

1. ثبّت Tampermonkey في المتصفح.
2. افتح `ViscaSub.js` واضغط **Raw**، وTampermonkey هيقترح تثبيته.
3. اعمل تحديث لصفحة discord.com.

## قبل ما تستخدمه | Before you use it

- السكريبتات بتشتغل جوه جلسة ديسكورد بتاعتك، فاقرا الكود قبل التثبيت.
- `script.js` بيقرا الـ token من التطبيق. الـ token معناه دخول كامل على الحساب، فأي سكريبت بيلمسه لازم يكون من مصدر تثق فيه.
