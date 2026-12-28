# Contributing

Thank you for helping to keep this list useful. Please read the criteria below before you open a pull request. Submissions that do not meet them are closed, and you are welcome to submit again once they do.

## Criteria for new entries

A new project must meet all of these:

- **Relevant.** It is made for systematic trading: research, backtesting, data, analytics or execution.
- **Public code.** The entry links to a repository where the source code can be read. We do not add websites, or projects whose core engine is not published.
- **Open licence.** The repository contains an open-source licence.
- **At least 50 GitHub stars.**
- **More than six months old,** counted from the creation of the repository.

Some older entries were added before these criteria and may not meet them.

## How to add an entry

1. Check that the project is not already in the list.
2. Open one pull request per project.
3. Add one row to the section of `README.md` that fits best. Rows are ordered by number of stars, highest first.
4. Use the same columns as the other rows:

   ```markdown
   | [Name](https://github.com/owner/repo) | What it does, in one factual sentence | ![GitHub stars](https://badgen.net/github/stars/owner/repo) | ![made-with-python](https://img.shields.io/badge/Made%20with-Python-1f425f.svg) |
   ```

5. Run `python scripts/update_counts.py` to update the counters.
6. If you work on the project, say so in the pull request.

Adding the entry to `README_zh.md` and `README_ja.md` is welcome but not required.

## Corrections

Pull requests that fix a broken link, a wrong description or an outdated status (`archived`, `dormant since`) are always welcome. The criteria above do not apply to them.

Papers With Backtest
