# rivddos

UDP / TCP SYN / HTTP GET flooder — ერთი ფაილი, მხოლოდ Python-ის სტანდარტული ბიბლიოთეკა, neon cyber ინტერფეისი.

## დაყენება

```bash
git clone https://github.com/<შენი-რეპო>/rivddos
cd rivddos
pip install -r requirements.txt     # არაფერს ტვირთავს — გარე ბიბლიოთეკა არ არის
python rivddos.py                   # ან python3 rivddos.py
```

Python 3.8+ (სატესტო გარემო: 3.13 / Windows 11 და Linux).

## გაშვება

სრული ინტერაქტივი — მენიუ ისრებით: სამიზნე (IP / საიტი / Minecraft), ვექტორი, პარამეტრები.

```bash
python rivddos.py
```

პირდაპირ პარამეტრებით:

```bash
python rivddos.py -t 1.2.3.4 -m udp -y -M
python rivddos.py -t example.com -m http --http-mode keep-alive -y
sudo python rivddos.py -t 1.2.3.4 -m all -y -M      # Linux
```

## ვექტორები

| ვექტორი | რას ატვირთავს | საჭიროება |
|---|---|---|
| `udp` | არხს / გამტარობას | არაფერი |
| `syn` | კავშირების ცხრილს (half-open backlog) | root / Administrator |
| `http` | აპლიკაციასა და CPU-ს (ნამდვილი TCP handshake + GET) | არაფერი |
| `both` | udp + syn | root |
| `all` | udp + syn + http | root |

`http`-ის რეჟიმები: `per-request` (ყოველ მოთხოვნაზე ახალი კავშირი — უფრო ძლიერი, პასუხს არ კითხულობს) და `keep-alive` (კავშირის ხელახლა გამოყენება — მაღალი req/s, ნაკლები handshake).

## ვექტორისა და პორტის დახმარება

IP-ის (ან დომენის) შეყვანის შემდეგ ეკრანზე ორი დახმარების პანელი ჩნდება:

1. **VECTORS** — თითოეული ვექტორი თავისი ფენით: `L4` = ტრანსპორტი (ნედლი მოცულობა, კავშირების ცხრილი), `L7` = აპლიკაცია (მხოლოდ ვები). თითო ხაზზე წერია, რომელი პორტებისთვისაა.
2. **PORT MAP** — პორტი → სერვისი → ფენა → რომელი ვექტორი უხდება.

შეყვანილი პორტიდან სისტემა **თავად ირჩევს** შეთავაზებულ ვექტორს (443 → `http`, 25565 → `udp`, 22 → `syn`, უცნობი → `syn`, ცარიელი → ყველა პორტი) და მენიუში ის წინასწარ მონიშნულია. არჩევანზე დაჭერისას ორივე პანელი **ქრება** — ეკრანზე მხოლოდ არჩეული ვექტორი და პორტი რჩება.

`nmap` აქ არ არის: პორტებს არ სკანირებს, მხოლოდ იმას გიჩვენებს, რომელი ვექტორი ერგება არჩეულ პორტს.

## Enter = მაქსიმუმი

| კითხვა | Enter |
|---|---|
| port | ყველა 65535 პორტი |
| bytes per packet | 1472 B (MTU ზღვარი, ფრაგმენტაციის გარეშე) |
| threads | ბირთვი × 8 (32–128) |
| processes | ბირთვების რაოდენობა (ჭერი 8) |

`-M` მთელ კითხვარეობას გამოტოვებს და პირდაპირ მაქსიმუმზე უშვებს. `-y` კითხვებს გამოტოვებს, მაგრამ ნაგულისხმევ (მაქსიმალურ) მნიშვნელობებს იყენებს — pipe-ში გაშვებისას სწორედ ეს გჭირდება.

## მეტრიკა — პატიოსანია

- `pps sent` — `sendto`-ს რამდენმა გამოძახებამ დააბრუნა OK. **ეს არ არის** დადასტურებული ჩასვლა სამიზნემდე.
- `refused` — ბირთვმა რეალურად რამდენი გაგზავნა უარყო.
- `● healthy / ● flaky / ● degraded / ● failing` — ვერდიქტი გაზომილი შედეგიდან, არა დეკორაცია.
- `reconn` (http) — ჩავარდნილი კავშირების რაოდენობა.

## sysctl (Linux, ერთხელ)

```
net.core.wmem_max=33554432
net.core.wmem_default=33554432
net.core.netdev_max_backlog=16384
```

## HTTP / HTTPS (L7)

`-m http` აპლიკაციის ფენაზე ურტყამს: თითო მოთხოვნაზე ნამდვილი TCP handshake და GET.

- **root არ სჭირდება.** `sudo` აქ საჭირო არაა.
- **HTTPS ავტომატურია** 443/8443/9443 პორტებზე. იძულებით: `--tls on`, გამორთვა: `--tls off`.
- ნაგულისხმევი რეჟიმი **per-request** (ახალი კავშირი თითო დარტყმაზე); keep-alive-ს `--http-mode keep-alive`.
- `--timeout 0.5` — connect-ის ლოდინი წამებში. ნაგულისხმევი 0.25, HTTPS-ზე მინიმუმ 1.2.

**L7 ბევრ worker-ს ვერ იტანს.** 400 worker-ით სერვერი იჭედება და req/s ეცემა, ამიტომ http-ისთვის ნაგულისხმევი დაბალია (ბირთვი × 2, ჭერი 24, 1 პროცესი). თუ `to` (timeout) იზრდება — `-n` შეამცირე, თუ `fail` იზრდება — სამიზნე უარყოფს.

მრიცხველები: `http req/s` = გაგზავნილი მოთხოვნა, `fail` = უარყოფილი (RST), `reconn` = გახსნილი კავშირი, `to` = უპასუხოდ დარჩენილი handshake. `○ silent` = პორტი დუმს, იქ `-m udp` ან `-m syn` ჯობია.

## შეზღუდვები

- SYN-ს `sudo` / Administrator სჭირდება; უფლების გარეშე ავტომატურად გამოტოვებს და დანარჩენ ვექტორზე გადადის.
- spoofed წყაროზე SYN-ACK უკან არ ბრუნდება — kernel RST-ს არ აგზავნის, backlog ივსება.
- Cloudflare/Google frontend-ს მილიონი pps მაინც უნდა; სახლის არხით ვერ დააწვებით.
- Windows-ის raw socket-ს ბირთვი ადრე ჭრის; `WinError 10055` თუ გხვდათ — `-n` შეამცირე.
- `req/s` ითვლის syscall-ს, რომელმაც OK დააბრუნა — არა დადასტურებულ HTTP პასუხს.
- TLS handshake CPU-ზე ძვირია; სუსტ მანქანაზე ან სუსტ სერვერზე `to` ბუნებრივად იზრდება.

## v4 engine notes

**What changed and why.** The old send core waited. Every vector ran through
`select()` and per-packet tuple work, so the flood idled whenever the target
was slow, and L7 defaults were cut down to paper over it. Now nothing in a hot
loop blocks.

- **Socket pool.** Each worker keeps N descriptors (default scales with cores,
  `--pool` to override). One socket serialises on its own send queue; a pool is
  what the kernel drains in parallel. This is the single biggest change.
- **UDP / SYN / ICMP / DNS / NTP** run non-blocking on pre-built packet rings -
  a full buffer raises `BlockingIOError` and is counted, never waited on.
- **HTTP / HTTPS** uses blocking connect/send in its own thread with a pool of
  in-flight handshakes. No readiness round trip, no dead seconds.
- **Kernel tuning** (`--no-tune` to skip): wmem/rmem 16 MB, backlog 50000,
  port range 1024-65535. Buffer ceilings cap throughput before the program does.
- **Peak pps** is on screen so a stall is obvious in one second.

### Methods

| vector | layer | when |
|---|---|---|
| `udp` | L4 | raw volume - games 25565/27015, VoIP 3478, memcached 11211 |
| `bypass` | L4 | same volume, random destination port - slips past port filters |
| `syn` | L4 | connection table - any TCP service, raw socket |
| `http` | L7 | web only - 80, 8080, TLS on 443/8443 |
| `dns` | L4 | DNS amplification, needs a resolver with recursion open |
| `ntp` | L4 | NTP monlist amplification, old time servers on 123 |
| `icmp` | L3 | ping echo - tiny, reaches any host, raw socket |
| `both` / `all` | L4 / L4+L7 | mixed volume |
| `slow` modes | - | not implemented (HTTP/2 and reflection lists are out of scope) |

`--amp-target` sends dns/ntp straight at the target instead of the public
resolver list.

### Measured on loopback (relative, not a promise for your uplink)

- UDP, 64 threads x 2 processes: 343k pps sent, 505 Mb/s, zero failures.
- HTTP per-request against a local server: continuous, no dead seconds.
- Closed port: fast refusals, verdict `● failing`, no frozen screen.
- SYN and ICMP need root/Administrator; without it the run downgrades to `udp`
  and says so on the panel.
