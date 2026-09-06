# Website Monitor Wiki

53 checks across security, performance, SEO, privacy, accessibility and expiration, run from a web interface, a CLI, an API, Docker or a GitHub Actions workflow that commits the report back to the repository.

The [README](https://github.com/fabriziosalmi/websites-monitor#readme) is the reference and it is thorough: quick start for every interface, the full check list, API usage, configuration and how to add a check. This wiki covers what to do with 53 results.

## Pages

- **[Not all 53 checks are equal](Triaging-Results)**: what to act on, what is informational, and the status that is easiest to misread
- **[Monitoring as git history](Monitoring-As-History)**: the GitHub Actions mode is the interesting one, and the diff is the product
- **[Running it properly](Running-It)**: workers, timeouts, the API key that unlocks a check, and where not to bind
- **[FAQ](FAQ)**

## The four statuses

| | Status | Means |
| --- | --- | --- |
| 🟢 | Success | Checked, and fine |
| 🔴 | Failed | Checked, and wrong |
| 🟡 | Warning | Checked, worth a look |
| ⚪ | **Error** | **Could not be checked** |

The fourth one is the one to internalise. **A check that errored is not a check that passed**, and on a dashboard of 53 rows the white circle is the easiest thing in the world to scroll past. See [Not all 53 checks are equal](Triaging-Results).

## Five ways to run it

```bash
python main.py                    # CLI, writes the report
python api.py                     # API and web interface
docker compose up                 # container
```

Plus the GitHub Actions workflow, which is the mode that turns this from a scanner into a monitor.

## Configuration in one file

```yaml
websites:
  - example.com
output_file: README.md
max_workers: 2
timeout: 30
report_template: report_template.md
```

Two of those defaults matter more than they look, and both are covered in [Running it properly](Running-It).
