# Formula 1 — Season & Race Dashboard (Tableau Public)

A 2-page Tableau Public dashboard covering three Formula 1 seasons (2023–2025, 70 races): the championship fight round by round on one page, and any single race lap by lap on the other. Built from raw CSVs: data modelling in Tableau (joins, relationships, range joins), LOD expressions, table calculations, parameter, set, filter and highlight actions, and my own dark "control-room" design.

**Scope:** 2023–2025 seasons · **70 races** · 3 data sources · 2 pages at 1280 × 800 · every KPI checked against the source data for each season

**[View it live on Tableau Public ▸](https://public.tableau.com/app/profile/siam.sadman/viz/Formula1SeasonRace/Season)** · **[.twbx Download ▸](F1-multi-year.twbx)**

> **About this project:** I'm a BI Developer and Reporting Analyst who works mainly in Power BI and SQL Server. This is a Tableau project I built to learn Tableau's own way of doing things, especially LOD expressions, table calculations and dashboard actions, on a dataset I hadn't used before. I'd describe my Tableau level as working knowledge, not expert. Design, layout and the build in Tableau are mine; I used Claude (an AI assistant) for data preparation, calculation ideas and review.
>
> Microsoft certified: DP-700 (Fabric Data Engineer Associate), DP-600 (Fabric Analytics Engineer Associate), PL-300 (Power BI Data Analyst Associate).
>
> [Connect on LinkedIn](https://www.linkedin.com/in/siam-sadman)

![Season page](images/season.png)

> **Note on reproducibility.** The `.twbx` is a packaged workbook: the data is inside it as extracts, so it opens in Tableau Public or Tableau Desktop without the source CSVs. To refresh or extend it, download the RaceData CSVs (link below) and point the data sources at them.

---

## Why This Dataset

Formula 1 data is a good test for Tableau's calculation types because the questions people ask about it work at different grains at the same time. "Who led the championship after each round" is a running, ordered question (table calculations). "How fast was this lap compared with the rest of the field on that lap" needs a value computed at race-and-lap level, whichever driver is in the view (a FIXED LOD). "Which laps were under a safety car" needs a range join, because the safety car data stores lap ranges, not single laps.

I'm not an F1 expert, which also made it a fair test of designing for a reader who isn't one: each chart had to explain itself.

---

## Tech Stack

- **Tableau Public (Desktop)** — data modelling, calculations, dashboard design, publishing
- **TracingInsights RaceData** — results, lap times, pit stops, standings, qualifying, safety car and VSC periods (Ergast schema, CSV)
- **OpenF1 API** — tyre stints (compound and lap range per stint) for all 70 races, saved to CSV

---

## Data Model

Three Tableau data sources, each with a data-source filter on year (2023–2025) and an extract.

```mermaid
flowchart LR
    subgraph src["Source CSVs"]
        RD["TracingInsights<br/>RaceData"]
        OF["OpenF1<br/>tyre stints"]
    end

    subgraph tab["Tableau data sources"]
        direction TB
        SEA["<b>F1 Season</b><br/>driver_standings + races,<br/>drivers, results, constructors"]
        CON["<b>F1 Constructors</b><br/>constructor_standings"]
        RACE["<b>F1 Race</b><br/>lap_times joined to races,<br/>SC / VSC (range joins), pit_stops,<br/>results, qualifying"]
    end

    P1["Season page"]
    P2["Race page"]

    RD --> SEA
    RD --> CON
    RD --> RACE
    OF -.relationship.-> RACE
    SEA --> P1
    CON --> P1
    RACE --> P2
    P1 -.parameter action: p Race.-> P2
```

**F1 Season** (relationships): `driver_standings` as the base (one row per driver per round), related to `races`, `drivers`, `results` (race + driver) and `constructors`.

**F1 Constructors** (relationships): `constructor_standings` → `races` → `constructors`, for the points-share chart.

**F1 Race** (physical joins, then a relationship):
- `lap_times` inner join `races` on race id
- left join `safety_cars` and `virtual_safety_cars` as **range joins**: race key matches, and `lap >= Deployed` and `lap <= Retreated`
- left join `pit_stops` on race, driver and lap; left join `results`, `drivers`, `constructors`, `qualifying`
- relationship to `openf1_stints_2023_2025.csv` on race id and car number

### Why the Race source uses physical joins

The safety car band needs a lap to match a *range* of laps. Tableau relationships only match on equality, so the safety car tables are joined physically inside the logical table, with a join calculation on each side. The tyre stints only need equality, so they stay a relationship and don't multiply the lap rows.

### Why every LOD is keyed on year or race id

The dashboard started as 2025 only. Each FIXED expression was written so it can never mix seasons: 17 of the 20 include `[year]` (for example `{FIXED [year], [driverId] : ...}`), and the other 3 (`Race Laps`, `Winner Team`, `Winner Code`) are keyed on `[raceId]`, which is unique across seasons. Going from one season to three meant widening the year filter and adding a Year parameter. No calculation had to be rewritten.

---

## Data Quality: What I Found and How I Handled It

| Issue Found | Resolution |
|---|---|
| Missing values are written as `\N`, so Tableau reads some numeric columns as text | Changed types in the data source; in join calculations used `INT(FLOAT([Deployed]))` |
| A blank `Retreated` lap means the race finished under the safety car | Join calculation `IFNULL(INT(FLOAT([Retreated])), 999)` so the range stays open to the last lap |
| `driver_standings.points` includes sprint points, `results.points` doesn't | Championship charts use standings; wins and podiums use Grand Prix results only, and the chart says so |
| Standings have no team column, and some drivers changed team mid-season | `Driver Team` = the team in the driver's last raced round, via two FIXED LODs |
| Safety car tables key on text (`year + race name`), not race id | Join calculation on the races side: `STR([year]) + " " + [name]` |
| Two safety car periods in the 2024 Chinese GP touch at lap 27, so that lap joins twice and pit stops were double-counted | Pit stop KPI changed from `COUNT` to `COUNTD(driverId-stop)`. Checked: this is the only overlap in 2023–2025 |
| Missing grid positions for some drivers (2025 Qatar) | `Grid Filled` = `IFNULL([grid], [qualifying position])` |
| A few OpenF1 stints end before they start (data glitches) | Guarded in the stint length calculation |
| Two drivers retired on lap 1 with no lap times, so their `UNKNOWN` tyre never shows | Left as is; documented |

---

## Key Design Decisions

**Field median that ignores pit laps and slow laps.** `Field Median Lap` = `{FIXED [year], [raceId], [lap] : MEDIAN(...)}` over laps that aren't pit laps and are within 107% of the race median. Without that filter, in-laps and out-laps (about 20 seconds slower) drag the median and make everyone look fast after a pit window.

**Table calculations where order matters.** `Gap to Leader` = `MIN([points]) - WINDOW_MAX(MIN([points]))`, computed across drivers within each round. `Places Gained` uses `LOOKUP(..., -1)` across rounds, and the `Biggest Climb` KPI takes the `WINDOW_MAX` of that. `Share of Points` = `SUM([points]) / TOTAL(SUM([points]))`.

**A parameter, not a filter, drives the Race page.** The Race page uses three data sources, so a normal filter action wouldn't reach all of them. `p Race` (integer race id, 70 races) plus an `Is Selected Race` filter on every sheet works across sources. A parameter action on the winners strip sets it and jumps to the Race page.

**All four action types, each with a job.** Highlight (follow one driver through the Season charts), filter (click a team to filter wins and podiums), parameter (pick a race from the winners strip), set (click a driver on the Race page to change the focus driver in the lap-time chart).

**Team colours stay the same across pages and seasons.** One hex per team, entered once and shared by name across data sources. AlphaTauri's colour was lightened because the original was hard to see on the dark background.

---

## Dashboard Pages

### 1. Season
The championship fight: race winners strip (click a round to open that race), championship position by round for the top 10 (bump chart), gap to the leader, Grand Prix wins and podiums by driver, and the constructors' share of points. KPI strip: rounds run, different winners, title margin, champion's wins, biggest climb in one round. A Year selector switches between 2023, 2024 and 2025.

![Season page](images/season.png)

### 2. Race
One race lap by lap: position on every lap for all 20 drivers (stepped lines) with pit-stop rings and a shaded safety car / VSC band, tyre strategy by stint, grid-to-finish slopegraph, and one driver's lap times against the field median. KPI strip: laps and neutralised laps, winner and grid slot, biggest climber, pit stops, fastest lap.

![Race page](images/race.png)

---

## Notable Findings

- **2025 was decided by 2 points.** Lando Norris beat Max Verstappen 423 to 421. The McLaren team-mates swapped the lead: Norris led rounds 1–4, Oscar Piastri rounds 5–19, Norris again from round 20. Verstappen won the most races (8) but not the title.
- **The three seasons look very different on the same page.** 2023: 22 rounds, 3 different winners, a 290-point title margin and 19 wins for the champion. 2024: 24 rounds, 7 different winners, a 63-point margin. 2025: 24 rounds, 4 winners, 2 points.
- **2025 São Paulo GP:** Verstappen started 19th and finished 3rd (+16 places), through an early safety car and a VSC.

---

## Validation and Results

Every KPI was checked against the source CSVs, for each season, before publishing.

| Check | Expected (from the CSVs) | Dashboard |
|---|---|---|
| Rounds per season (2023 / 2024 / 2025) | 22 / 24 / 24 | ✅ match |
| 2025 final standings | NOR 423, VER 421, PIA 410 | ✅ match, title margin 2 |
| Different winners (2023 / 2024 / 2025) | 3 / 7 / 4 | ✅ match |
| Title margin (2023 / 2024) | 290 / 63 | ✅ match |
| Champion's wins (2023 / 2024 / 2025) | 19 / 9 / 7 | ✅ match |
| 2025 constructors' points total | 2,640 (McLaren 833, 31.6%) | ✅ match |
| Lap rows after all joins, 2025 São Paulo | 1,249 (no duplication from SC / VSC joins) | ✅ match |
| 2024 Chinese GP | 56 laps, 40 pit stops | ✅ match after the `COUNTD` fix |
| Tyre stints file | 3,977 stints, 70 races, every stint matches a driver | ✅ |

---

## Known Limitations

**Race list isn't filtered by year.** The Race dropdown lists all 70 races; picking a year on the Season page doesn't narrow it. Tableau parameters don't cascade without workarounds, and the winners strip already gives a per-year way in.

**Wins and podiums are Grand Prix only.** Sprint results count towards championship points (standings) but not towards the wins and podiums bars. The chart subtitle says so.

**The 107% slow-lap cut-off is my choice.** It removes in-laps, out-laps and laps behind a safety car from the field median. A different threshold would shift the deltas slightly.

**Safety car overlaps were checked for 2023–2025 only.** Adding older seasons means re-running that check, and adding team colours for teams that no longer exist.

**No phone layout.** The dashboard is designed for 1280 × 800; the automatic phone layout was removed because the KPIs didn't fit.

---

## Notes on Tableau Public

Things that cost time and weren't obvious:

**Custom fonts don't survive publishing.** Tableau Public renders on its server and falls back to a default font for anything that isn't a Tableau or web-safe font. I used Tableau's built-in fonts for all text and made the header title and subtitle a PNG image so the condensed display font survives.

**Text renders taller on the web than in Desktop.** KPI numbers that fitted in Desktop showed `####` online. The fix was a taller KPI row (94 px), not a smaller font.

**Relationships only match on equality.** Anything that needs a range (a lap between two laps) has to be a physical join inside the logical table, with join calculations to clean the `\N` text values first.

**FIXED LODs ignore dimension filters but not data-source filters or context filters.** That's what makes the `Top 10 Final` filter safe: the final position is computed before the filter removes drivers.

---

## Repository Structure

```
/f1-tableau-dashboard
├── README.md
├── F1-multi-year.twbx              — packaged workbook (data included as extracts)
├── data/
│   ├── openf1_stints_2023_2025.csv — tyre stints, all 70 races (OpenF1)
│   ├── team_colours_2025.csv       — team colour hex codes
│   ├── p_race_70_races.txt         — race id and label list for the Race parameter
│   └── header/                     — header images used on the dashboard
├── images/
│   ├── season.png
│   └── race.png
└── LICENSE
```

The full RaceData CSVs aren't stored here because of their size (`lap_times.csv` alone is 25 MB). Download them from the RaceData link below.

---

## Data Sources and Credits

- **[TracingInsights RaceData](https://github.com/TracingInsights/RaceData)** — CC0 (public domain).
- **[OpenF1](https://openf1.org)** — CC BY-NC-SA 4.0. The OpenF1-derived files in `data/` are shared under the same licence, for non-commercial use.

Unofficial fan project, not affiliated with Formula 1, the FIA or any team. The MIT licence covers the workbook design and this README, not the data.

---

## About

Built by Siam Sadman as part of a portfolio project.

[www.linkedin.com/in/siam-sadman](http://www.linkedin.com/in/siam-sadman)
