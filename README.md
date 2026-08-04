# NYC Parking Ticket Data

Aggregated statistics on NYC parking & camera violations — hearing dismissal rates, fine reductions, and ticket volumes by violation type, borough, and year.

**Powered by [NYC Ticket Odds](https://tickets.zalize.com)** — a free NYC parking/camera ticket appeal helper: look up dismissal rates for your violation, generate an appeal statement, set deadline reminders. No sign-up, 11 languages.

NYC issues **~16.1 million tickets a year**, but only **~14%** ever reach an adjudicated hearing — and of those that do, **26.3% are dismissed**. Full 2025 report: https://tickets.zalize.com/data

![NYC tickets issued vs. hearing dismissal rate, 2016-2025](docs/annual-overview.png)

Built from [NYC Open Data](https://opendata.cityofnewyork.us/) (Open Parking and Camera Violations, dataset `nc67-uf89`, and Parking Violations Issued, `pvqr-7yc4`). Underlying data is public domain.

## Highlights (FY2025)

- NYC issued **16,101,510** tickets totaling **$1.15B** in fines
- Of all adjudicated hearings across years, **26.3%** of tickets were found not guilty (dismissed)
- Only roughly **14%** of tickets ever reach an adjudicated hearing — most people pay without contesting

Full interactive report: https://tickets.zalize.com/data

## Files

| File | Description |
|------|-------------|
| `data/violations.csv` / `.json` | Per-violation-type hearing outcomes: decided count, guilty, reduced, not guilty, dismissal rate, reduction rate, average fine |
| `data/counties.csv` / `.json` | Per-borough breakdowns |
| `data/annual.csv` / `.json` | Yearly ticket volume and fine totals |

Data is aggregated only — no personal information (no plates, names, or individual ticket records).

## Live API

The same data is available as a free, CORS-enabled JSON/CSV API:

```
GET https://tickets.zalize.com/api/public/violation-stats?dataset=violations
GET https://tickets.zalize.com/api/public/violation-stats?dataset=counties&format=csv
GET https://tickets.zalize.com/api/public/violation-stats?dataset=annual
```

Docs: https://tickets.zalize.com/data/api

## Embeddable widgets

Per-violation dismissal-rate cards you can iframe into any page: `https://tickets.zalize.com/embed/<violation-slug>` — see https://tickets.zalize.com/data for embed codes.

## License

Free to use, share, and republish **with attribution**: link to https://tickets.zalize.com/data. Underlying source data from NYC Open Data is public domain.

## Notes and caveats

- Statistics describe historical group outcomes. They are **not** a prediction or guarantee for any individual ticket.
- Dismissal rates are computed from adjudicated hearings only; tickets paid without a hearing are not part of the denominator.
- This project is not affiliated with the City of New York, NYC DOF, or any government agency, and is not legal advice.
