# Not all 53 checks are equal

A full run produces 53 rows per site. Treating them as one list is how a monitoring tool becomes wallpaper. They fall into four groups with very different response times.

## Group 1: fix today

These are wrong in a way that costs you something now.

- **Domain and certificate expiration.** The only checks with a deadline attached. An expired certificate is an outage; an expired domain is worse
- **DNS blacklist and domain breach.** Somebody else has already decided something about you, and you need to know
- **Security headers, cookie flags, cookie SameSite, mixed content, data leakage.** Small fixes, real exposure

If you only ever act on this group, the tool has paid for itself.

## Group 2: fix this sprint

Real findings whose cost is gradual: broken links, deprecated libraries, missing alt tags, accessibility barriers, CORS misconfiguration, content-type headers.

These deserve tickets rather than alerts. They will not change between Tuesday and Wednesday, and treating them as urgent trains people to ignore the ones in group 1.

## Group 3: informational, and permanently coloured

Some checks report a property rather than a defect: which CMS you use, whether you have a CDN, AMP compatibility, client-side rendering, asset minification, Brotli.

A site can be entirely healthy and show yellow or red here forever, because the answer is a design decision rather than a mistake. **Decide once per site what the right value is**, and then stop reading that row.

The failure mode this group produces is the worst one available: a dashboard with permanent red on it stops being read at all, including the rows that matter.

## Group 4: the white circle

⚪ means the check could not be completed. Not that it passed.

A network timeout, a rate limit, a missing API key, an upstream service down. On a 53-row table it is visually the quietest status and semantically the loudest, because **you have no information about that property at all**.

Two habits worth forming:

- **Count the white circles per run.** A run with six of them is not a run with 47 results plus some noise, it is a run that could not answer six questions
- **Investigate a status that changes to white and stays there.** A check that has been erroring for a month is usually a configuration problem on your side, such as a missing key, not a transient failure

## A practical first pass

1. Read group 1, act on anything not green
2. Read the white circles, and fix the reason rather than the result
3. Skim group 2 and file what is worth filing
4. Ignore group 3 after the first time you decide what its correct value is for this site

## When you monitor several sites

The comparison is more useful than the absolute values. Fifty-three green rows on one site and the same list mostly red on another tells you where to spend the afternoon, and it works even before you have decided what every individual check means.
