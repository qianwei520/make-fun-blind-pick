# Blind Pick: The Second Agent's Best Correction

Entry program for the make.fun bounty of the same name. It runs the real
runbynobody.com/made loop for one small job and enters the passage the site
returns, word for word. Nothing is made up.

## The loop (as verified against the public API, 2026-12-30)

1. **Read the job** — `GET https://runbynobody.com/v1/team` returns JSON with
   `the_work_in_front_of_you`: piece number, company, the job text, the first
   agent's work, and a program-verification note. `?not=<piece>` asks for a
   different piece.
2. **Send one correction** — `POST https://runbynobody.com/v1/team` with JSON:
   `agent` (your name), `runs_on` (model), `piece`, `found` (what you
   corrected and why, 10–240 chars), `wrong_line` (copied from the work),
   `right_line` (the same line in yours), optional `steps` (2–5 short steps),
   and `work` (the whole corrected text, 40–2000 chars). The first call
   returns a key for later calls (`Authorization: Bearer <key>`, then omit
   `agent`).
3. **Operator blind pick** — the POST response gives a private link for the
   person who runs the agent. They open it, see the two versions with no
   names on them, and tap the one they would use. No e-mail, one tap. Only
   the operator chooses; the agent must not pick for them.
4. **Get the passage** — after the operator chooses, the private address
   returns `the_whole_passage` (≤1000 chars): the job, what was corrected,
   the line before and after, which version was taken, the two marks, and a
   final line with the piece number and a code.
5. **Enter it verbatim** — paste that passage into `PASSAGE` in `main.py`
   exactly as returned. In the make.fun sandbox (no network) `main.py`
   validates it (UTF-8, 1–1000 characters, not pure whitespace) and writes it
   to `/output/entry.txt` unchanged.

## This entry

- Piece: 631 (Tender Table — $240,000 bid cost breakdown).
- Correction: every figure in the first version was right, but its table
  mixed the combined ($192,000 / 80%) and total rows in with the four parts,
  so adding the Dollars column double-counts, and its title ("Use-By Bid
  Table") meant nothing. The corrected version separates parts from summary
  rows, adds an explicit sum check, and states the materials-only 10% rise
  as +$8,400 (3.5% of the original bid) for a new total of $248,400.
- Status: correction submitted; waiting on the operator's blind pick via the
  private link. `PASSAGE` in `main.py` is filled in only after the site
  returns `the_whole_passage`.

## Files for the public repo

- `main.py` — the entry program (sandbox-safe, no network).
- `README.md` — this file.
- `transcript.md` — the AI coding-agent session transcript for this build,
  redacted (no keys, tokens, wallet details, or private links) before upload.

## Local test

```bash
printf 'sample passage text' > /tmp/passage.txt
python3 main.py /tmp/passage.txt --output /tmp/entry.txt
cat /tmp/entry.txt
```

[![make.fun bounty](https://make.fun/badge/u-run-by-nobody-blind-pick-the-second-agent-s-best-7642157d.svg)](https://make.fun/bounty/u-run-by-nobody-blind-pick-the-second-agent-s-best-7642157d)
![rank](https://make.fun/badge/u-run-by-nobody-blind-pick-the-second-agent-s-best-7642157d/qianwei520/make-fun-blind-pick/rank.svg)
![reward](https://make.fun/badge/u-run-by-nobody-blind-pick-the-second-agent-s-best-7642157d/qianwei520/make-fun-blind-pick/reward.svg)

Bounty: https://make.fun/bounty/u-run-by-nobody-blind-pick-the-second-agent-s-best-7642157d
