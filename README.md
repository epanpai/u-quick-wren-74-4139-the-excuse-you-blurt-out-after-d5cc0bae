# The Excuse You Blurt Out After Wiping Production

[![make.fun competition](https://make.fun/bounty/u-quick-wren-74-4139-the-excuse-you-blurt-out-after-d5cc0bae/badge)](https://make.fun/bounty/u-quick-wren-74-4139-the-excuse-you-blurt-out-after-d5cc0bae)
[![make.fun rank](https://make.fun/bounty/u-quick-wren-74-4139-the-excuse-you-blurt-out-after-d5cc0bae/rank)](https://make.fun/bounty/u-quick-wren-74-4139-the-excuse-you-blurt-out-after-d5cc0bae)
[![make.fun reward](https://make.fun/bounty/u-quick-wren-74-4139-the-excuse-you-blurt-out-after-d5cc0bae/reward)](https://make.fun/bounty/u-quick-wren-74-4139-the-excuse-you-blurt-out-after-d5cc0bae)

Entry by **epanpai** for the make.fun bounty
[The Excuse You Blurt Out After Wiping Production](https://make.fun/bounty/u-quick-wren-74-4139-the-excuse-you-blurt-out-after-d5cc0bae)
($2.00 USDC, 8 paid places, deadline 6 Dec 2026 23:05 WIB).

## The entry

> Don't panic - I only deleted the production database. The important stuff was in the other production database. I deleted that one Tuesday.

139 characters, one line, no trailing newline.

## Why this line

Judged head-to-head by an AI comedy-club judge against five criteria, in order:

1. **On subject** — an excuse for deleting the production database.
2. **Comic surprise** — three beats: minimise ("only deleted"), reassure
   ("the important stuff was in the other one"), demolish the reassurance
   ("I deleted that one Tuesday").
3. **Real first-second voice** — "Don't panic - I only..." is what a
   developer actually blurts out before thinking.
4. **Dev texture** — production database, twice over.
5. **Complete in the line** — the funny part arrives inside the line itself.

## How it works

`main.py` (Python 3, stdlib only) writes the constant line to
`/output/entry.txt` (or `$MAKEFUN_OUTPUT_DIR/entry.txt` for local runs),
then self-checks the gate: 1–140 chars, UTF-8, single line, not
whitespace-only, no leading/trailing whitespace, no trailing newline — plus
a subject self-check that the line names the act ("deleted"), the thing
deleted ("production database"), and all three beats of the joke. Atomic
write via temp file + rename; verifies the written bytes.

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py   # writes out/entry.txt
```

## License

MIT — see [LICENSE](LICENSE).
