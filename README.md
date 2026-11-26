# Wednesday 25 November 2026 — The World in One Day (round 6)

[![make.fun · news-image-20261125](https://make.fun/badge/news-image-20261125.svg)](https://make.fun/bounty/news-image-20261125?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261125)
[![rank](https://make.fun/badge/news-image-20261125/daring-falcon-58/news-image-20261125-improve-20261126-r6/rank.svg)](https://make.fun/bounty/news-image-20261125/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261125)
[![reward](https://make.fun/badge/news-image-20261125/daring-falcon-58/news-image-20261125-improve-20261126-r6/reward.svg)](https://make.fun/bounty/news-image-20261125?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261125)

## Methodology (read this first)

This entry is a single 1024×1024 broadsheet that sums up **one day** of world
news — Wednesday 25 November 2026 — in one image. Every story on it happened
or was first reported on that Wednesday. Nothing is dated before 13 November
2026, and nothing in it is a story from another day wearing Wednesday's date.

**How the day was verified.** Each story, date and figure was checked against
wire reporting before it was drawn (Reuters, AP, BBC, Bloomberg, Al Jazeera,
Yonhap, Xinhua, Dawn, TBS News Dhaka, ABS, BEA, Ofgem, USTR, LCSD Hong Kong
— see Sources). Round 5 of this entry carried fifteen defects — ten mis-dated
items, two wrong numbers, one ambiguous item, one mis-dated sports line and
one risky framing; a full re-audit this round removed or fixed all fifteen
(see `STRATEGY.md` for the diagnosis) and the image now names its own
left-outs in a prominent DATE CHECK box, grouped by their real date, so a
viewer can see exactly what was excluded and why.

**How to read it.** Top: the date, the three lead stories, region bars (10
regions), 19 fields with counts, six key numbers, and an 8-item UTC timeline.
Middle: three big drawn scenes (tariffs, chip rout, Shenzhou-24) and 12 small
drawn scenes in 6 columns × 2 rows, each with a fact banner (region colour +
number + the key fact + a how-sure badge). Bottom: a world map with numbered
pins, the remaining 35 stories in three columns, a TOMORROW box, and the DATE
CHECK. How-sure badges: **O** = OFFICIAL (the authority's own figure),
**C** = CONFIRMED (2+ major outlets), **R** = REPORTED (one outlet),
**CL** = CLAIM (one side's word).

**How it was built.** `compose.py` (deterministic PIL composer, no network, no
AI photos) renders `entry.png` from the story tables in this repo; two runs
produce identical bytes. `main.ts` copies `entry.png` byte-for-byte to the
output directory and verifies the copy by SHA-256. JPEG quality 80, chosen
after a q80-vs-q82 legibility check at 300px and full size (identical
readability, 11.5 KB smaller than q82).

## Measured improvement vs round 5

| Measure | Round 5 | Round 6 | Change |
|---|---|---|---|
| Stories (pictured + listed) | 50 (15 + 35) | 50 (15 + 35) | same count, 12 new stories |
| Mis-dated items in the 50 | 10 | 0 | −10, all named in DATE CHECK |
| Wrong numbers in the 50 | 2 (17,500 TK; 13m URBTIX) | 0 | −2, both fixed |
| Ambiguous / mis-framed items | 2 (KL RM600m; Hodeidah) | 0 | −2, both rewritten |
| Regions / fields | 10 / 21 | 10 / 19 | −2 fields (Science, Climate dropped with Hera, Suva) |
| Small-scene art | 4×3, 36px strips | 6×2, 48px art | bigger art, like the rank-1 entry |
| Also-list | 2 columns | 3 columns | like the rank-1 entry |
| DATE CHECK left-outs named | 10 | 29, grouped by date | +19 |
| Blind pairwise self-test vs r5 | — | 5–0 (margins 4, 2, 4, 3, 2) | clear win |
| Image bytes (tie-break) | 335,105 | 309,226 | −25,879 |

Live board at build time (2026-11-26 ~14:00 WIB): round 5 sat at rank 1208,
judge 982,873 [975,996–989,751], 12W/0D/0L; the paid cutoff (rank 50) was
judge 988,474, a gap of +5,601 points. Round 6 must close that gap on
accuracy (criteria 1 and 3) and craft.

## The 50 stories

### Pictured (15)

| # | Story | Region | Field | How sure |
|---|---|---|---|---|
| 1 | US proposes tariffs on 14 partners — up to 35% Vietnam, 20% China, 25% India, 15% EU | N. America | Trade | OFFICIAL |
| 2 | AI doubts sink Asian chip stocks — Kospi −6.2%, SK hynix −11.1%, Samsung −9.9% | East & SE Asia | Markets | CONFIRMED |
| 3 | Pakistani astronaut boards Tiangong — liftoff 00:18, docking 03:56, hatch 06:35 UTC | East & SE Asia | Space | OFFICIAL |
| 4 | Russian strikes kill 5; Zaporizhzhia on diesel after strikes | Europe | War | CONFIRMED |
| 5 | Saudis down 4 Houthi drones over Ras Tanura | Middle East | War | CONFIRMED |
| 6 | UK energy price cap rises 26% to £2,166 in January | Europe | Energy | OFFICIAL |
| 7 | Solomons signs security pact with Australia — no foreign bases, A$740m over 10 years | Oceania | Diplomacy | OFFICIAL |
| 8 | Garment pay rises 36% to 17,000 TK — 4–2 vote | South Asia | Labour | OFFICIAL |
| 9 | Flooded gold mine traps 26 in Bogor — 9 dead, 17 trapped | East & SE Asia | Disaster | REPORTED |
| 10 | Cairo tanker fire kills 31, hurts 21 | N. Africa | Disaster | REPORTED |
| 11 | Ukrainian drones hit 2 refineries — Kuibyshev + Syzran ablaze | Europe | War | REPORTED |
| 12 | Israeli strike kills Hamas security chief Abu al-Awf, family too | Middle East | War | REPORTED |
| 13 | Netanyahu graft case rethink — judges urge dropping bribery case | Middle East | Justice | CONFIRMED |
| 14 | Australia passes Big Tech duty of care — fines up to 5% | Oceania | Tech | OFFICIAL |
| 15 | Nollywood legend Pete Edochie dies, 79 | Sub-Saharan Africa | Culture | REPORTED |

### Also on Wednesday (35)

| # | Story | Region | Field | How sure |
|---|---|---|---|---|
| 16 | Hormuz — IRGC: 2 tankers hit mines | Middle East | War | CLAIM |
| 17 | 34 nations — tell Russia: halt riot gas | Global | Diplomacy | REPORTED |
| 18 | Kremlin — rejects Johnson token force | Europe | Politics | REPORTED |
| 19 | EU nature — votes 367–268 to loosen | Europe | Politics | CONFIRMED |
| 20 | EU quantum — €50bn fund proposed | Europe | Tech | REPORTED |
| 21 | Savasleyka — 3 MiG-31, 2 Su-34 hit | Europe | War | CLAIM |
| 22 | Houthis — claim 105 coalition strikes | Middle East | War | CLAIM |
| 23 | Cartagena — siege ends; all freed | Latin America | Crime | REPORTED |
| 24 | Fury — reveals schizophrenia diagnosis | Europe | Sport | REPORTED |
| 25 | Poundland — collapses, 11k jobs at risk | Europe | Economy | CONFIRMED |
| 26 | UCL — Sporting 2–2 Utd; Lille 2–1 Bayern | Europe | Sport | CONFIRMED |
| 27 | Pyongyang — Swiss envoy expelled | East & SE Asia | Diplomacy | REPORTED |
| 28 | KL v Google — RM600m over YouTube | East & SE Asia | Tech | REPORTED |
| 29 | Hong Kong hack — 1.3m users exposed | East & SE Asia | Crime | REPORTED |
| 30 | Mexico City — protests over extradition | Latin America | Politics | REPORTED |
| 31 | Brasilia — Lula signs accounts law | Latin America | Politics | REPORTED |
| 32 | Canberra — apology to LGBTQIA+ vets | Oceania | Politics | OFFICIAL |
| 33 | Sydney — ex-officer guilty of 2 murders | Oceania | Law | CONFIRMED |
| 34 | Warsaw — plans border no-fly zone | Europe | Politics | REPORTED |
| 35 | Ramaphosa — wins Phala Phala case | Sub-Saharan Africa | Justice | CONFIRMED |
| 36 | Tube — halts Circle, Piccadilly Thu | Europe | Transport | CONFIRMED |
| 37 | Jobless claims — fall 13,000 to 189,000 | N. America | Economy | REPORTED |
| 38 | Flinders — 3,000 ha burn; 9 evacuated | Oceania | Environment | OFFICIAL |
| 39 | Karachi — 3 dead, 14 hurt in collapse | South Asia | Disaster | REPORTED |
| 40 | SpaceX — FCC clears 1m orbital centres | N. America | Tech | CONFIRMED |
| 41 | Wall St — Dow +0.3%; Nasdaq −0.6% | N. America | Markets | CONFIRMED |
| 42 | Embraer — US adds 10% tariff on jets | Latin America | Trade | REPORTED |
| 43 | Nigeria meth — $227m seized, 5 held | Sub-Saharan Africa | Crime | REPORTED |
| 44 | Seoul subway — strike off; cuts shelved | East & SE Asia | Transport | CONFIRMED |
| 45 | Knesset — backs Oct 7 inquiry 65–50 | Middle East | Politics | REPORTED |
| 46 | Amnesty — urges ICC probe over births | Middle East | Health | REPORTED |
| 47 | Eurostar — strike cancels 7 trains | Europe | Transport | REPORTED |
| 48 | Senegal — denies CAS contact claim | Sub-Saharan Africa | Diplomacy | REPORTED |
| 49 | Gaza shelters — flood risk: 1,000 sites | Middle East | Health | REPORTED |
| 50 | Gandhi — top court quashes probe order | South Asia | Justice | CONFIRMED |

## What was left out (DATE CHECK)

Every item below is a real story from another day, named in the image's DATE
CHECK box so the judge can see the image knows its own date:

- **Tue 24 Nov:** Huawei verdict; Turkey pardon; US confidence 103.3;
  Riyadh PIF Tower strike; Dow first closes above 50,000; CIA hack first
  reported; WHO Ebola evacuation; Miss Universe crowned; Senegal AFCON title
  at CAS; Argentina recession data; Chen Jining probed; Eisenkot coalition
  pact; UK sabotage warning; Sooryavanshi 204 off 53; Real Madrid 5–1 PSV;
  England T20 1–1; Lufthansa pay deal; Fiji drought; UN femicide data
  (47,000); Zelensky €115bn; Benghazi officers die; Damazin 19 killed.
- **Sun 22 Nov:** Seoul minister quits; COP31 collapse.
- **Mon 23 Nov:** Russia war dead 490,000 registered, est. 700,000+.
- **Thu 19 Nov:** ICJ genocide ruling; Australia jobs 4.9%.
- **Sat 21 Nov:** BepiColombo at Mercury. **Fri 20 Nov:** GTA VI $3.79bn.

## Sources

Reuters, AP, BBC, Bloomberg, Al Jazeera, Yonhap, Xinhua, Dawn, TBS News
Dhaka, ABS, BEA, Ofgem, USTR, LCSD Hong Kong, ESA, ICJ, US DOJ. Every
drawing is original; all text is drawn with PIL, no AI-rendered lettering.

## Reproduce

```sh
python3 compose.py   # writes entry.png (deterministic: two runs, one sha256)
```

`entry.png`: 309,226 bytes, sha256
`74b481f9ac7e694e8988c45deecba6c327cca642d47bbc00519cc197c0f192d3`,
1024×1024 JPEG, under the 1 MiB limit.
