# Running it properly

## The two defaults that shape a run

```yaml
max_workers: 2
timeout: 30
```

**`max_workers: 2`** is deliberately gentle. 53 checks against a site with high concurrency looks like a scan, and a WAF or a rate limiter will start refusing you, which turns into ⚪ errors that look like the site's fault rather than yours.

Raise it if you are monitoring many sites and each one is yours. Keep it low if you are monitoring anything you do not control, or anything behind an aggressive edge.

**`timeout: 30`** is per check. Some checks are inherently slow, and a short timeout converts a slow-but-healthy answer into an error. If a specific check is always white, try a longer timeout before concluding anything.

## The API key that unlocks a check

```bash
PAGESPEED_API_KEY=your_key_here
```

Without it, PageSpeed checks fall back to whatever the unauthenticated quota allows, which in practice means intermittent failures on any run of reasonable size. The key is free from Google and it is the single highest-value entry in `.env`.

Other keys and services are similar: **a check that needs a credential and does not have one reports ⚪, not 🟢**. That is the correct behaviour and it is why the white circles are worth counting after every run.

## Where to bind the API

```bash
API_HOST=0.0.0.0
API_PORT=8000
```

`0.0.0.0` is the container-friendly default. On a host with a public address it means the web interface and the API are reachable from the internet, and there is no authentication in front of them.

What that exposes is modest compared to some tools, since this one only reads public properties of websites, but it is still an endpoint that lets a stranger run 53 network checks against any target of their choosing **from your machine and your IP address**. That is a resource-abuse and reputation concern rather than a data one.

Bind it to `127.0.0.1` or a private address, or put it behind an authenticating proxy.

## The production profile

`docker-compose --profile production` brings in PostgreSQL and Redis, with credentials from `.env`:

```bash
DB_PASSWORD=secure_password_change_me
```

That default is a placeholder and says so. Generate a real one before the profile runs anywhere that matters, and remember that `.env` then holds a database credential, so it belongs outside version control with restrictive permissions.

## Scheduling

```bash
MONITOR_INTERVAL=3600     # seconds
```

Hourly is aggressive for checks that answer the same thing all week. Domain expiry does not change hourly, and neither do your security headers.

**Daily is the right cadence for most of the 53**, and it is what the GitHub Actions mode does. Reserve a shorter interval for the handful of checks you genuinely want to know about within the hour, and consider running two schedules rather than one fast one, since every run costs requests against every site you monitor.

## Monitoring sites you do not own

Every check here is a read of a public property, so this is not scanning in the intrusive sense. Even so:

- **Keep `max_workers` low.** Politeness costs you nothing and being rate-limited costs you results
- **Do not schedule frequent runs against someone else's infrastructure.** Daily is defensible, hourly against a third party is not
- **Some checks reach third-party services** on your behalf, such as blacklist and breach lookups. Their terms apply to you

For sites you own, none of this applies and you can run it as often as you find useful.
