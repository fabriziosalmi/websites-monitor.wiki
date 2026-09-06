# FAQ

### A check shows ⚪. Is that good or bad?

Neither: it means the check could not run. A timeout, a rate limit, a missing API key, an upstream service down. You have no information about that property, which is different from having a good answer. Count the white circles after every run. See [Not all 53 checks are equal](Triaging-Results).

### Half my checks time out

Lower the load or raise the timeout. `max_workers: 2` is deliberately gentle because 53 checks at high concurrency looks like a scan and gets you rate-limited, which then reports as errors that look like the site's fault. `timeout: 30` is per check, and some are inherently slow.

### PageSpeed keeps failing

Set `PAGESPEED_API_KEY`. Without it you are on the unauthenticated quota, which fails intermittently on any run of reasonable size. The key is free.

### Which results should I actually act on?

Expiration, blacklist and breach, and the security and privacy headers. Those are wrong in a way that costs something now. Broken links, deprecated libraries and accessibility deserve tickets, not alerts. And several checks report a property rather than a defect, such as which CMS you use or whether you have a CDN, so they can be permanently coloured on a perfectly healthy site.

### My report is always red on the same rows

Probably that third group. Decide once what the correct value is for that site and stop reading the row. A permanently red dashboard is one nobody reads, including the rows that matter.

### Where does the report go?

Wherever `output_file` points, by default `README.md`. In the GitHub Actions mode each run commits it, so the git history becomes your monitoring history. See [Monitoring as git history](Monitoring-As-History).

### Should the monitoring repository be public?

For your own sites it is a defensible choice. For a client's it is not: the daily commit publishes which security headers they are missing and whether their domain is blacklisted. A private repository works identically.

### How often should it run?

Daily suits most of the 53 checks, and it is what the Actions workflow does. Hourly means every site you monitor receives your traffic 24 times a day for answers that change weekly.

### Can I monitor sites I do not own?

Everything it checks is a public property, so it is not intrusive. Keep `max_workers` low, keep the schedule to daily, and remember that blacklist and breach checks reach third-party services on your behalf under their terms.

### Where should the API bind?

`127.0.0.1` or a private address unless it is behind an authenticating proxy. The default `0.0.0.0` is container-friendly and, on a public host, lets a stranger run 53 checks against any target from your IP.

### Can I add my own check?

Yes, the README documents the format and `checks/` has 53 worked examples, one file per check. Following the existing shape is the fastest route.

### What do I need for the production profile?

`docker-compose --profile production` adds PostgreSQL and Redis. Change `DB_PASSWORD` from its placeholder first, and keep `.env` out of version control since it then holds a database credential.

### Is there alerting?

Not built in. The Actions mode substitutes review for alerting: subscribe to the repository and read the daily diff, which is empty on a day when nothing changed. For real alerting, wire the API's JSON output into what you already run.
