---
name: check
description: Run the project's full quality gate (rspec, rubocop, brakeman) and report results. Use before committing or opening a pull request.
---

Run these in order from the repo root and stop to report if one fails:

1. `bundle exec rspec`
2. `bin/rubocop`
3. `bin/brakeman --no-pager`

Report in this format:
- Specs: N examples, N failures
- RuboCop: N offenses
- Brakeman: N warnings (the one reviewed redirect ignore is expected)

If anything fails, show the first failing output and propose a fix,
but do not change files until I say so. Never commit.
