# Runbook: сервіси shop на VM devops

## Сервіси

| Сервіс | Юніт | Користувач / група | Де логи | Примітки |
|---|---|---|---|---|
| `nginx` | `/usr/lib/systemd/system/nginx.service` (з пакета) | master — `root`, worker — `www-data` | `/var/log/nginx/access.log`, `error.log`; старт і зупинка — `journalctl -u nginx` | програма `/usr/sbin/nginx`; конфіг сайту: `/etc/nginx/sites-available/shop` |
| `shop-status` | `/etc/systemd/system/shop-status.service` (копія з `lessons/04-linux-systemd/`) | `shop` / `shopdev` | `journalctl -u shop-status` | скрипт `/usr/local/bin/shop-status` (оновлюємо вручну з репозиторію) |
| `shop-check` | `/etc/systemd/system/shop-check.service` + `shop-check.timer` | `root` | `journalctl -u shop-check` | щохвилини перевіряє `http://localhost/status.json` |

## Алгоритм діагностики, коли сервіс не працює

1. `systemctl status X` — чи працює, з яким кодом упав, останні рядки журналу.
2. `journalctl -u X -b` — повна історія від завантаження VM; шукаю першу помилку, а не останню.
3. `systemctl cat X` — який юніт діє насправді; порівнюю з файлом у репозиторії.
4. `sudo -u shop /usr/local/bin/shop-status` — запускаю програму вручну від імені сервісу.
5. `namei -l /шлях` — права на кожному каталозі шляху.
6. `systemd-analyze verify файл` — чи немає помилок у самому юніті.

Підказка за кодом: 200 і більше (`203/EXEC`, `217/USER`) — systemd не зміг запустити програму, дивлюся юніт;
`1/FAILURE` — програма запустилась і впала сама, читаю її повідомлення в журналі.

## Інциденти

### Інцидент 1: процес убито (SIGKILL)

- **Симптом:** сервіс зник на 2 секунди і знову `active (running)`, але з новим PID (26003 → 29218).
  На сайті цього майже не видно.
- **Діагностика:**
  ```text
  $ systemctl status shop-status --no-pager -n 0
  ● shop-status.service - shop status writer
       Loaded: loaded (/etc/systemd/system/shop-status.service; enabled; preset: enabled)
       Active: active (running) since Sun 2026-12-27 19:09:04 EET; 1s ago
   Invocation: 718d89eb88684d808cdec74e929ed178
     Main PID: 29218 (bash)
        Tasks: 2 (limit: 4107)
       Memory: 1.8M (max: 64M, available: 62.1M, peak: 4.3M)
          CPU: 25ms
       CGroup: /system.slice/shop-status.service
               ├─29218 bash /usr/local/bin/shop-status
               └─29225 sleep 30

  $ journalctl -u shop-status --since 2026-12-27 19:09:02 --no-pager
  Dec 27 19:09:02 devops systemd[1]: shop-status.service: Sent signal SIGKILL to main process 26003 (bash) on client request.
  Dec 27 19:09:02 devops systemd[1]: shop-status.service: Killed unit cgroup '/system.slice/shop-status.service' with SIGKILL on client request.
  Dec 27 19:09:02 devops systemd[1]: shop-status.service: Main process exited, code=killed, status=9/KILL
  Dec 27 19:09:02 devops systemd[1]: shop-status.service: Failed with result 'signal'.
  Dec 27 19:09:04 devops systemd[1]: shop-status.service: Scheduled restart job, restart counter is at 1.
  Dec 27 19:09:04 devops systemd[1]: Started shop-status.service - shop status writer.
  Dec 27 19:09:04 devops shop-status[29218]: shop-status: старт (user=shop, pid=29218, root=/srv/shop/www, interval=30s)
  Dec 27 19:09:04 devops shop-status[29218]: shop-status: оновлено /srv/shop/www/status.json (2026-12-27T17:09:04Z, user=shop, pid=29218)
  ```
- **Причина (хто підняв сервіс і чому):** процес отримав SIGKILL (`status=9/KILL`), який не можна перехопити, тому
  рядка про коректне завершення немає. Підняв його systemd: `Restart=on-failure` спрацьовує на смерть від сигналу,
  пауза — `RestartSec=2s`.
- **Виправлення:** не потрібне, сервіс піднявся сам. Якщо повторюється — шукати, хто вбиває процес,
  зокрема `oom-kill` у журналі (ліміт `MemoryMax=64M`).

### Інцидент 2: опечатка в ExecStart (203/EXEC)

- **Симптом:** після `restart` сервіс не працює: `activating (auto-restart)`, код `203/EXEC`;
  `status.json` не оновлюється.
- **Діагностика:**
  ```text
  $ grep ExecStart /etc/systemd/system/shop-status.service
  ExecStart=/usr/local/bin/shop-statuss

  $ systemctl status shop-status --no-pager -n 0
  ● shop-status.service - shop status writer
       Loaded: loaded (/etc/systemd/system/shop-status.service; enabled; preset: enabled)
       Active: activating (auto-restart) (Result: exit-code) since Sun 2026-12-27 19:09:22 EET; 843ms ago
   Invocation: a5d16ab4c5dd45f0b7611bde4a650f75
      Process: 29752 ExecStart=/usr/local/bin/shop-statuss (code=exited, status=203/EXEC)
     Main PID: 29752 (code=exited, status=203/EXEC)
     Mem peak: 2.2M
          CPU: 8ms

  $ journalctl -u shop-status --since 2026-12-27 19:09:20 --no-pager
  Dec 27 19:09:20 devops shop-status[29218]: shop-status: отримано сигнал завершення, виходжу коректно (код 0)
  Dec 27 19:09:20 devops systemd[1]: Stopping shop-status.service - shop status writer...
  Dec 27 19:09:20 devops shop-status[29218]: Terminated                 wait $!
  Dec 27 19:09:20 devops systemd[1]: shop-status.service: Deactivated successfully.
  Dec 27 19:09:20 devops systemd[1]: Stopped shop-status.service - shop status writer.
  Dec 27 19:09:20 devops systemd[1]: Started shop-status.service - shop status writer.
  Dec 27 19:09:20 devops (shop-statuss)[29698]: shop-status.service: Unable to locate executable '/usr/local/bin/shop-statuss': No such file or directory
  Dec 27 19:09:20 devops (shop-statuss)[29698]: shop-status.service: Failed at step EXEC spawning /usr/local/bin/shop-statuss: No such file or directory
  Dec 27 19:09:20 devops systemd[1]: shop-status.service: Main process exited, code=exited, status=203/EXEC
  Dec 27 19:09:20 devops systemd[1]: shop-status.service: Failed with result 'exit-code'.
  Dec 27 19:09:22 devops systemd[1]: shop-status.service: Scheduled restart job, restart counter is at 1.
  Dec 27 19:09:22 devops systemd[1]: Started shop-status.service - shop status writer.
  Dec 27 19:09:22 devops (shop-statuss)[29752]: shop-status.service: Unable to locate executable '/usr/local/bin/shop-statuss': No such file or directory
  Dec 27 19:09:22 devops (shop-statuss)[29752]: shop-status.service: Failed at step EXEC spawning /usr/local/bin/shop-statuss: No such file or directory
  Dec 27 19:09:22 devops systemd[1]: shop-status.service: Main process exited, code=exited, status=203/EXEC
  Dec 27 19:09:22 devops systemd[1]: shop-status.service: Failed with result 'exit-code'.

  --- після виправлення
  $ systemctl is-active shop-status
  active
  ```
- **Причина:** в `ExecStart` зайва літера: `/usr/local/bin/shop-statuss`, такого файлу немає. Перезапуски
  не допомагають, бо помилка в юніті, а не в процесі.
- **Виправлення:** повернути юніт із репозиторію:
  ```bash
  sudo cp lessons/04-linux-systemd/shop-status.service /etc/systemd/system/
  sudo systemctl daemon-reload && sudo systemctl restart shop-status
  ```
  Щоб не повторилось: правити юніт у репозиторії і перед копіюванням запускати `systemd-analyze verify`.

### Інцидент 3: втрата права запису в /srv/shop/www

- **Симптом (що бачить користувач сайту і `systemctl status`):** сторінка відкривається, але `status.json` застарів:
  nginx віддає останній записаний файл (о 17:09:57Z — дані за 17:09:23Z). `systemctl status` —
  `activating (auto-restart)`, код `1/FAILURE`.
- **Діагностика:**
  ```text
  $ systemctl status shop-status --no-pager -n 0
  ● shop-status.service - shop status writer
       Loaded: loaded (/etc/systemd/system/shop-status.service; enabled; preset: enabled)
       Active: activating (auto-restart) (Result: exit-code) since Sun 2026-12-27 19:09:55 EET; 1s ago
   Invocation: 39da087e15f54dcbacf009551c22dc8a
      Process: 30679 ExecStart=/usr/local/bin/shop-status (code=exited, status=1/FAILURE)
     Main PID: 30679 (code=exited, status=1/FAILURE)
     Mem peak: 2.1M
          CPU: 16ms

  $ journalctl -u shop-status --since 2026-12-27 19:09:38 --no-pager
  Dec 27 19:09:53 devops shop-status[29824]: shop-status: немає права запису в /srv/shop/www для користувача shop
  Dec 27 19:09:53 devops systemd[1]: shop-status.service: Main process exited, code=exited, status=1/FAILURE
  Dec 27 19:09:53 devops systemd[1]: shop-status.service: Failed with result 'exit-code'.
  Dec 27 19:09:55 devops systemd[1]: shop-status.service: Scheduled restart job, restart counter is at 1.
  Dec 27 19:09:55 devops systemd[1]: Started shop-status.service - shop status writer.
  Dec 27 19:09:55 devops shop-status[30679]: shop-status: старт (user=shop, pid=30679, root=/srv/shop/www, interval=30s)
  Dec 27 19:09:55 devops shop-status[30679]: shop-status: немає права запису в /srv/shop/www для користувача shop
  Dec 27 19:09:55 devops systemd[1]: shop-status.service: Main process exited, code=exited, status=1/FAILURE
  Dec 27 19:09:55 devops systemd[1]: shop-status.service: Failed with result 'exit-code'.

  $ namei -l /srv/shop/www
  f: /srv/shop/www
  drwxr-xr-x root root    /
  drwxr-xr-x root root    srv
  drwxr-xr-x root root    shop
  dr-xr-sr-x shop shopdev www

  $ bash -c sudo -u shop test -w /srv/shop/www || echo "shop не може писати"
  shop не може писати

  $ bash -c date -u +%FT%TZ; curl -fsS localhost/status.json
  2026-12-27T17:09:57Z
  {"service":"shop-status","status":"ok","user":"shop","host":"devops","pid":29824,"updated_at":"2026-12-27T17:09:23Z","epoch":1798391363}

  --- після chmod 2775 (сервіс вручну не запускали)
  $ systemctl is-active shop-status
  active

  $ journalctl -u shop-status --since 2026-12-27 19:09:58 --no-pager
  Dec 27 19:09:58 devops systemd[1]: shop-status.service: Scheduled restart job, restart counter is at 2.
  Dec 27 19:09:58 devops systemd[1]: Started shop-status.service - shop status writer.
  Dec 27 19:09:58 devops shop-status[30756]: shop-status: старт (user=shop, pid=30756, root=/srv/shop/www, interval=30s)
  Dec 27 19:09:58 devops shop-status[30756]: shop-status: немає права запису в /srv/shop/www для користувача shop
  Dec 27 19:09:58 devops systemd[1]: shop-status.service: Main process exited, code=exited, status=1/FAILURE
  Dec 27 19:09:58 devops systemd[1]: shop-status.service: Failed with result 'exit-code'.
  Dec 27 19:10:00 devops systemd[1]: shop-status.service: Scheduled restart job, restart counter is at 3.
  Dec 27 19:10:00 devops systemd[1]: Started shop-status.service - shop status writer.
  Dec 27 19:10:00 devops shop-status[30864]: shop-status: старт (user=shop, pid=30864, root=/srv/shop/www, interval=30s)
  Dec 27 19:10:00 devops shop-status[30864]: shop-status: оновлено /srv/shop/www/status.json (2026-12-27T17:10:00Z, user=shop, pid=30864)
  ```
- **Причина:** `chmod 555 /srv/shop/www` забрав право запису в усіх, зокрема у власника `shop`.
  Скрипт перевіряє запис і завершується з кодом 1.
- **Виправлення та як не допустити знову:** `sudo chmod 2775 /srv/shop/www`. Сервіс піднявся сам за наступною
  спробою `Restart=on-failure`. Надалі: права каталогу міняти лише свідомо й перевіряти
  `stat -c '%U:%G %a' /srv/shop/www` → `shop:shopdev 2775`; стежити за віком `status.json`, а не лише за тим,
  що сайт відповідає.

## Таймер shop-check

`shop-check.timer` щохвилини запускає `shop-check.service` (`curl -fsS http://localhost/status.json`).
Обмеження: перевірка бачить, що файл віддається, але не помітить, що він застарів (інцидент 3).

```text
$ systemctl is-active shop-status
active

$ systemctl list-timers shop-check* --no-pager
NEXT LEFT LAST                         PASSED UNIT             ACTIVATES
-       - Sun 2026-12-27 19:12:01 EET 8ms ago shop-check.timer shop-check.service

1 timers listed.
Pass --all to see loaded but inactive timers, too.

$ journalctl -u shop-check -n 6 --no-pager
Dec 27 19:11:02 devops systemd[1]: shop-check.service: Deactivated successfully.
Dec 27 19:11:02 devops systemd[1]: Finished shop-check.service - shop status.json check.
Dec 27 19:12:01 devops systemd[1]: Starting shop-check.service - shop status.json check...
Dec 27 19:12:01 devops curl[34107]: {"service":"shop-status","status":"ok","user":"shop","host":"devops","pid":32402,"updated_at":"2026-12-27T17:11:55Z","epoch":1798391515}
Dec 27 19:12:01 devops systemd[1]: shop-check.service: Deactivated successfully.
Dec 27 19:12:01 devops systemd[1]: Finished shop-check.service - shop status.json check.
```

## Hardening shop-status

До юніта додано `PrivateDevices=yes` і `ProtectKernelTunables=yes`.
Порівняння — `systemd-analyze security shop-status` (менше — краще):

| | До | Після |
|---|---|---|
| Загальна оцінка | 8.3 EXPOSED | 7.5 EXPOSED |
| `PrivateDevices=` | ✗ 0.2 | ✓ |
| `DeviceAllow=` | ✗ 0.2 | ✓ |
| `CAP_SYS_RAWIO` | ✗ 0.2 | ✓ |
| `CAP_MKNOD` | ✗ 0.1 | ✓ |
| `ProtectKernelTunables=` | ✗ 0.2 | ✓ |

`PrivateDevices=yes` закрив одразу чотири пункти: сервіс не бачить справжніх пристроїв і не може їх створювати.
`ProtectKernelTunables=yes` забороняє міняти параметри ядра в `/proc/sys` і `/sys`. Після перезапуску сервіс працює
як раніше: йому потрібен лише запис у `/srv/shop/www`.
