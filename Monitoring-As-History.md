# Monitoring as git history

The GitHub Actions mode writes the report into a file in the repository and commits it. That sounds like a limitation next to a proper monitoring stack, and it is quietly the best thing about the tool.

## What you get

```yaml
output_file: README.md
```

Every scheduled run rewrites the report and commits it. So the repository accumulates **one commit per run, each a diff of your sites' posture**.

That gives you three things a dashboard does not:

- **A date for every change.** "When did this start failing" is `git log -p` rather than a guess
- **Diffs you can read.** A commit that flips one row from green to red is a two-line diff. A commit that flips twenty rows is a story
- **Free retention.** No database, no retention policy, no cost. Git keeps it

## Reading it

```bash
git log --oneline -- README.md            # every run
git log -p -- README.md | grep -B3 '🔴'   # when things went red
git diff HEAD~7 -- README.md              # a week of change
```

The second one is the useful habit. Rather than reading today's report, read **what changed since yesterday**, which is a much shorter document and the one that contains the news.

## Reviewing rather than alerting

There is no alerting layer here, and for a small estate that is a reasonable trade. What replaces it is a routine:

- **Watch the commits.** Star or subscribe to the repository and the daily commit arrives in your feed
- **Read the diff, not the report.** If the diff is empty, nothing changed and you are done in five seconds
- **Look at the run itself when a check goes white.** The Actions log has the error the report only shows as ⚪

If you need real alerting, the API mode and the scheduler exist, and you can wire the JSON output into whatever you already use.

## Why the commit noise is fine

A daily commit that changes nothing is still a commit, and some people dislike that. Two answers.

It is evidence: a run that produced no change is proof the check ran, which is exactly the thing you cannot demonstrate from a dashboard that shows the same green today as yesterday.

And it costs nothing. If it bothers you, point `output_file` at a dedicated file or a separate branch rather than at `README.md`, and the main history stays quiet.

## The variant worth considering

Monitoring your own sites from a **public** repository publishes their posture: which security headers you are missing, which libraries are deprecated, whether your domain is on a blacklist.

That is a reasonable thing to publish for a personal site, and a poor idea for a client's. The obvious fix is a private repository, and the setup is identical. Worth deciding deliberately rather than by default, because the daily commit makes it very discoverable.
