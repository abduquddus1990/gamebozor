# Suhbat 08 (2026-11-27) — Oracle bot-serverga ko'chish

Gamebozor endi Uzumbot va Choyxona bilan bitta Oracle serverda (Ubuntu 24.04, 1 GB RAM + 2 GB swap,
84.12.165.209) ishlaydi.

## Sozlama
- Kod: `~/gamebozor` (GitHub, `git pull`), venv `.venv`, testlar serverda o'tdi.
- `.env`: `WEBAPP_URL=https://gamebozor.duckdns.org`, `WEB_HOST=127.0.0.1`, `WEB_PORT=8080` — tunnel yo'q
  (`WEBAPP_URL=auto` bo'lganda cloudflared ishlardi).
- nginx: `gamebozor.duckdns.org` -> 127.0.0.1:8080 (`deploy/nginx-gamebozor.conf`), Let's Encrypt SSL.
- systemd `gamebozor.service`: `Restart=always`, `MemoryMax=300M` (200M da ishga tushishdayoq chegaraga yetib swap qilardi), server yoqilganda o'zi ishga tushadi.
- Baza: noutbukdagi `gamebozor.db` sqlite backup API bilan ko'chirildi, `integrity_check` = ok.
- Kunlik zaxira: cron 04:00 -> `~/gamebozor-backups` (14 kun).

## Yangilash
`bash ~/gamebozor/deploy/update.sh` — zaxira nusxa -> git pull -> pip -> **testlar** (o'tmasa bot
qayta ishga tushirilmaydi) -> restart.

## Muhim
Noutbukda `start_bot.bat` ni ishga tushirmang: bitta tokenga ikkita bot ulansa, Telegram ularni
almashtirib uzib turadi (TelegramConflictError).
