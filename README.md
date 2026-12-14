# HexPet hatırlatma zamanlayıcısı

HexPet sitesinde geciken mama, su ve kum için e-posta gönderen dış zamanlayıcı.
Site kendi zamanlanmış işini çalıştırmaz. Bu depo, uygulama kapalıyken de
`POST /api/reminders/run` ucunu her 10 dakikada bir çağırır.

- Site: <https://hexpet-nv8wpx.freebuff.site>
- Uç: `POST /api/reminders/run`
- Gizli anahtar: `REMINDER_KEY` (Settings → Secrets and variables → Actions)

## Elle çalıştırma

Actions → **Hatırlatma** → **Run workflow**.

## Aralık

`.github/workflows/reminder.yml` içindeki cron satırı aralığı belirler. GitHub
en kısa 5 dakikalık aralığı destekler; zamanlanmış işler birkaç dakika
gecikebilir. Genel kullanımda 10 dakika yeterli.

GitHub, herkese açık depolarda 60 gün hareket olmazsa zamanlanmış işi kapatır.
Ayda bir kez **Run workflow**'a basmak bunu önler.

## Anahtar

`REMINDER_KEY`, HexPet Sites → Secrets içindeki değerle aynı olmalı. Değer
yalnız Actions gizli anahtarı olarak durur; bu dosyalarda yoktur.
