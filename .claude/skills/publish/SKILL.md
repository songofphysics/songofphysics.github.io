---
name: publish
description: Prepare the current edits for commit — format, check, summarise, commit. Never pushes.
disable-model-invocation: true
---

Prepare my current changes for a commit:

1. Run the pre-commit checklist in CLAUDE.md (prettier formatting and any other
   checks listed there). Fix anything that fails.
2. Check the site still builds, using the build command in CLAUDE.md.
3. Show `git status` and a short summary of what changed, file by file.
4. Flag anything that looks unintended: stray files, changes to `_config.yml`,
   workflow files, or the CV/bibliography that I didn't ask for.
5. Propose a one-line commit message and wait for my OK.
6. After I confirm, provide the full `git commit` command to run, including the message. Do not commit or push anything yourself.

## Previewing edits locally

The Docker container runs `jekyll serve` with `--watch` and `--livereload`
(see `bin/entry_point.sh`), so saved edits rebuild and refresh the browser on
their own. Don't restart the container for minor edits.

- Between sessions, use `docker compose stop` and `docker compose start`, not
  `down` and `up`, so the container keeps its installed gems. Use
  `docker compose up --build` only after changing the Gemfile or Dockerfile.
- For faster rebuilds, add `--incremental` to the `jekyll serve` command in
  `bin/entry_point.sh`. The cache lives in `.jekyll-cache` in the repo, so it
  survives restarts.
- ImageMagick image resizing is the slowest part of the build. To skip it while
  previewing, put `imagemagick: {enabled: false}` in a `_config.dev.yml` and
  serve with `--config _config.yml,_config.dev.yml`. Never commit that override
  into `_config.yml`. PurgeCSS runs only in the GitHub workflows, not locally.
- Jekyll doesn't reload `_config.yml` itself, but `bin/entry_point.sh` watches
  it and restarts Jekyll when it changes. Expect a full rebuild after those edits.
