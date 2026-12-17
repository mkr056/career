`ping ХОСТ` шлёт ICMP-пакеты (`echo request`) и ждёт ответ (`echo reply`). Он отвечает на вопрос «жива ли сеть до хоста и насколько быстро».

# Синтаксис
```bash
ping -c 4 example.com
```

# Вывод
```
PING example.com (93.184.216.34): 56 data bytes
64 bytes from 93.184.216.34: icmp_seq=0 ttl=56 time=11.8 ms
64 bytes from 93.184.216.34: icmp_seq=1 ttl=56 time=12.1 ms
...
4 packets transmitted, 4 received, 0% packet loss
round-trip min/avg/max = 11.8/12.0/12.3 ms
```

- `time=… ms` — это RTT (round-trip time).
- `packet loss` — доля потерянных пакетов. `0% loss` — путь стабилен; `20% loss` — пакеты теряются (перегруженный канал, плохой Wi-Fi), отсюда «то работает, то нет»;
- `ttl=` в ответе — сколько «жизни» осталось у пакета.

---
Важная оговорка: молчание `ping` ≠ хост мёртв. ICMP — отдельный протокол, и многие серверы и фаерволы его намеренно режут.
