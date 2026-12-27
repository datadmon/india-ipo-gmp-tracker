# India IPO GMP tracker for published rupee quotes

**On 27 December 2026 none of the 40 IPOs in the live report had a rupee premium.** A percentage was still present. All 40 history reports were empty. The program can run successfully and have nothing to save.

This Python reader asks [India IPO Tracker](https://apify.com/data_daemon/india-ipo-tracker) for mainboard and SME IPOs with a numeric grey market premium (GMP). It sets `requireGmp` before the Actor bills any rows. An empty result keeps your last table and CSV intact and sends no alerts.

If you copied an earlier version, replace [the Python file](ipo_gmp_tracker.py) in your copy. Check that the dry run below prints `"requireGmp": true`. Older copies can incur charges for rows without premiums. Your existing configuration and saved files work with this version.

## Before using these figures

Read [SEBI’s investor notice of 23 November 2026](https://www.sebi.gov.in/sebi_data/attachdocs/nov-2026/1795441481174.pdf). Unofficial premiums cannot establish a future listing price or return.

SEBI’s [16 December advisory](https://www.sebi.gov.in/sebi_data/attachdocs/dec-2026/1797420314167.pdf) covers publication and association with providers of GMP information, including through links and feeds. Exchanges, intermediaries and other regulated entities, and people acting for them, should review it before using or sharing such data.

For ordinary IPO data, use the Actor directly. Select `subscription` for QIB, NII and retail figures, `currentIpos` for dates or `listingPerformance` for listing gains. Leave `requireGmp` off for those reports. [See the report guide and costs](https://datadmon.github.io/guides/india-ipo-gmp-subscription-data-json/).

## Run locally

Use Python 3.9 or newer. No third-party packages are required.

```bash
python ipo_gmp_tracker.py --dry-run
```

This prints the input without making a network request. To fetch quotes, set `APIFY_TOKEN` in your environment and run the command below. Keep your token out of source files.

```bash
python ipo_gmp_tracker.py
```

The underlying request for all markets is

```json
{"reports": ["gmp"], "category": "all", "requireGmp": true}
```

## What gets saved

- [The latest table](data/latest.md) shows open and upcoming IPOs in the last saved snapshot. Read the date in its heading. The copy here is a historical example from 26 October 2026.
- [The CSV](data/gmp-history.csv) stores one observation per IPO per day in India. It includes closed and listed IPOs when quoted. The change in rupees compares an IPO with its value in the prior saved snapshot. There can be gaps between snapshots.
- A complete rerun on the same day replaces that day's rows. If a previously saved quote for that day is absent, the program keeps the earlier snapshot and skips alerts. When changing markets, use a separate `dataDir` for each selection.
- Zero and negative numbers are valid quotes. The reader skips dashes, missing amounts and percentage-only rows. Older saved files may contain zeros for unavailable quotes. Keep those observations separate in historical comparisons.
- The estimated price adds the amount to the issue price. The percentage is the source's reported value. It can differ from a calculation using the other columns.

To check whether historical quotes are available for an IPO, you can separately request `{"reports":["gmpHistory"],"ipoNames":["part of the name"],"requireGmp":true,"maxItems":20}` in the Actor. It can return no rows.

## Configuration and alerts

```json
{
  "category": "all",
  "maxCostPerRunUsd": 0.5,
  "dataDir": "data",
  "notify": {"githubIssue": false, "mainboardOnly": false, "minGmpPercent": 0}
}
```

Choose `all`, `mainboard` or `sme` in [config.json](config.json). The `notify` settings only affect alerts. A row needs both a rupee amount and a numeric percentage at or above `minGmpPercent`. Negative premiums are retained in the file even when the percentage misses the alert threshold.

The [existing template workflow](.github/workflows/ipo-gmp.yml) reads `APIFY_TOKEN` from repository secrets. For a private copy you can supply Telegram credentials (`TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_ID`), `SLACK_WEBHOOK_URL` or `DISCORD_WEBHOOK_URL`. The optional `githubIssue` setting uses the repository token. Review the audience before enabling alerts or sharing a copy.

## Cost

At the standard rate of $0.005 per saved report row, 20 rows cost $0.10. An empty quote-only run has $0 in Actor fees. The default `maxCostPerRunUsd` is $0.50. It limits a run to 100 rows at that rate. Check the run status before treating an export as complete.

## Related examples

- [Historical comparison of 294 IPOs listed through 28 October 2026](https://dev.to/daemondata/how-accurate-is-ipo-gmp-we-checked-all-294-indian-ipos-listed-in-2026-4bdg)
- [Python, Node.js, curl and n8n examples](https://github.com/datadmon/apify-data-actors-examples)

## More templates by Daemon Data

- [india-job-alerts](https://github.com/datadmon/india-job-alerts): daily new-job alerts from IIMJobs, Hirist, Foundit, Instahyre, Apna, Shine and Unstop.
- [uk-insolvency-monitor](https://github.com/datadmon/uk-insolvency-monitor): alerts when a watchlist company appears in The Gazette (winding-up petitions, administrations).
