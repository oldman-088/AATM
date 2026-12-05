# AATM v3.7.1 — small fixes

## بالعربية

- **مراجعة منتهية:** مهمة المراجعة العالقة على «يحتاج إنسان» تُغلق تلقائياً بعد نجاح محاولة أحدث لنفس المراجعة (PR #112).
- **إشعار سطح المكتب:** إذا علق `notify-send` أو تعطل، يطبع البرنامج تحذيراً ويكمل التشغيل (PR #113).

**التشغيل:** `~/AATM/scripts/ubuntu/start-all.sh`.

## English

- **Finished reviews:** a review job stuck at "needs_human" is closed once a newer job for the same review is done (PR #112).
- **Desktop notifications:** a hung or broken `notify-send` prints a warning and never stops the start (PR #113).

**Start:** `~/AATM/scripts/ubuntu/start-all.sh`.

**Verification:** `verify.sh` passed 14/14 (850 backend tests, 4 skipped); an earlier run had 7 unexplained 401 failures in the e2e tests (`MAINTENANCE_LOG.md`, item 86).
