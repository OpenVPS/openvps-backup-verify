# openvps-backup-verify

أداة بسيطة تتأكد إن النسخ الاحتياطية موجودة وحديثة ومش فاضية، وإن الأرشيف نفسه يفتح. بتدور في المجلد على أحدث ملف مطابق للـ pattern، وتقيس عمره وحجمه، ولو حبيت تفتح الـ gzip / tar / zip وتقرأه فعلاً. بايثون 3 بدون مكتبات.

Checks that your backups exist, are recent, are not empty, and can actually be read. Pure Python 3, no dependencies. It finds the newest file matching a glob, checks its age and size, and with `--check-integrity` opens the archive and reads through it.

## التثبيت / Install

```bash
git clone https://github.com/OpenVPS/openvps-backup-verify.git
cd openvps-backup-verify
```

## الاستخدام / Usage

```bash
python3 backup_verify.py --dir /var/backups --pattern '*.tar.gz' --max-age-hours 26 --check-integrity
```

- `--dir`: المجلد اللي تدور فيه، وبتدور جواه في كل المجلدات الفرعية / directory to scan, recursive.
- `--pattern`: شكل اسم الملف، الافتراضي `*` / filename glob, default `*`.
- `--max-age-hours`: أقصى عمر مسموح لأحدث نسخة، الافتراضي 26 ساعة / oldest allowed age of the newest backup, default 26.
- `--min-size`: أصغر حجم مقبول، مثل `1M` أو `500K` / minimum size, e.g. `1M`.
- `--check-integrity`: يفتح أحدث أرشيف ويقرأه كله / open the newest archive and read it.
- `--json`: يطبع النتيجة JSON / print JSON instead of text.

المخرجات / Output:

```
backup-verify: /var/backups  pattern '*.tar.gz'
NEWEST  /var/backups/db-2026-12-06.tar.gz  1.2 GB  2.1h old
PASS    found      3 file(s) matching '*.tar.gz'
PASS    age        2.1 h old (limit 26.0 h)
PASS    size       1.2 GB (minimum 1.0 MB)
PASS    integrity  42 entries
RESULT  OK
```

كود الخروج 0 لو كل حاجة تمام، و1 لو فيه مشكلة، عشان تقدر تستخدمه في cron أو في فحص / Exit code 0 when everything passes, 1 when a check fails, so you can use it from cron or a monitoring check.

## كل يوم بـ cron / Daily cron

```bash
0 6 * * * python3 /opt/openvps-backup-verify/backup_verify.py --dir /var/backups --pattern '*.tar.gz' --check-integrity || echo "backup problem" | mail -s "backup" you@example.com
```

## ملحوظة / Note

الفحص بيقرأ الأرشيف بالكامل، فممكن ياخد وقت لو النسخة كبيرة. شيل `--check-integrity` لو عايز فحص سريع للعمر والحجم بس.

`--check-integrity` reads the whole archive, so a big backup takes a while. Drop it for a quick age-and-size check.

## الترخيص / License

MIT
