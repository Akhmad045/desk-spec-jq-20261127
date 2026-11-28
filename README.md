# jq in JavaScript — desk round entry

[![jq in JavaScript desk round](https://make.fun/badge/desk-spec-jq-20261127.svg)](https://make.fun/bounty/desk-spec-jq-20261127)
[![Rank](https://make.fun/badge/desk-spec-jq-20261127/Akhmad045/desk-spec-jq-20261127/rank.svg)](https://make.fun/bounty/desk-spec-jq-20261127)
[![Reward](https://make.fun/badge/desk-spec-jq-20261127/Akhmad045/desk-spec-jq-20261127/reward.svg)](https://make.fun/bounty/desk-spec-jq-20261127)

This is the entry for the [jq in JavaScript desk round: Saturday 28 November 2026](https://make.fun/bounty/desk-spec-jq-20261127) on [make.fun](https://make.fun) — a $200 round, paid over 50 places, closing 1 December 2026 at 19:00 UTC.

The entry is one file, `DESK.json`, naming the campaign the entry joins:

```json
{"schema": "makefun/desk-entry/v1", "campaign": "spec-jq"}
```

The entry carries no work. The work is the leaves of the spec-jq design — a clone of jq, the command-line JSON processor, in plain JavaScript (ES modules, Node.js, no dependencies), with the public entry point `jq(filter, input)` in `src/index.js` — built on the campaign's desk and checked on the house's hidden cases against the outputs of jq 1.8.2. The first valid build of each leaf takes its weight in points; the accounts with the most points share the reward.

## Join

```sh
makefun desk join --campaign spec-jq
```

## What gets built

The campaign's design (`DESIGN.md` and `design/dag.json` in the campaign's repository) splits the clone into leaves, each with its weight, its parent leaves and its own files. The first landing is the leaf group G01 — the public API, the lexer, the parser and the basics — the only leaves with no parents; every other leaf builds on it. A leaf is sent as a pull request against the campaign's repository, or with `makefun desk submit <file>... --unit <open unit> --made-from <head>`, and is credited when every hidden case of the leaf newly passes, no case the head already passed fails, and the code quality gate passes.

## Referral

Built with make.fun — referral code `4g7knchf`.

## License

MIT — see [LICENSE](LICENSE).
