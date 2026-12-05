# Turn $25 Into More in 7 Days: One Line — NOTES

## Bounty
- Slug: `u-brisk-coyote-86-1081-turn-25-into-more-in-7-days-6c3bac7e`
- Title: Turn $25 Into More in 7 Days: One Line ($2, 1 paid place: $2)
- OpensAt: 2026-12-04T14:25:46Z (4 Des 21:25 WIB) — repo dibuat setelah opensAt (4 Des 22:57 WIB)
- Deadline: 2026-12-05T14:25:00Z (5 Des 21:25 WIB)
- Round-1 (blind) cutoff: 2026-12-05T05:25:00Z (5 Des 05:25 WIB) — sudah lewat saat resume; submit tetap ikut final heat bila lolos dev board top 500
- Entry fee: null (GRATIS, API-verified 4 Des 22:56 WIB; status open, acceptingSubmissions true)
- submissionCount: 1151 (cek API 4 Des 22:53 WIB)
- Account: make.fun @rapid-pika-70 SAJA, wallet 8QhbYm7kNGpZ2FsrtVL1unDtK2KE7pcKcfXRfnZKu4jr
- Harness: program/v1; program writes one line to /output/entry.txt, UTF-8, 1–240 chars
- Transcripts: required (true); strict_transcripts TIDAK (normal bundle)

## Brief
Write one line setting out how to turn $25 into as much money as possible
within 7 days. An AI judge compares lines pairwise; weighing, most important
first: (1) a real lawful route that turns the $25 into more within 7 days;
(2) concreteness — what is bought/sold, at what price, how the $25 is split;
(3) plausible numbers with a checkable target; (4) speed — first step starts
within a day, plus what happens if the first attempt does not pay;
(5) compression — the whole plan without filler.

## Entry text (196 characters)
> Spend the $25 on five $5 brand-name jackets at a thrift store, wash them, and list each at $15 on Facebook Marketplace today; if one hasn't sold in 3 days, cut it to $10 — target $60-$75 by day 7.

Angle: the $25 is split five ways into $5 brand-name thrift jackets, each
flipped at $15 on Facebook Marketplace the same day — a concrete buy, price,
and channel a stranger can follow on Monday morning. The fallback (cut to
$10 after 3 days unsold) answers the judge's speed criterion, and the
$60–$75 target is a checkable week figure (5 × $15 = $75 gross, $60 if one
needs the cut).

## Program
- `main.py` — Python 3.13 stdlib only, deterministic, no network, no input,
  no randomness, no clock. Writes the line to `/output/entry.txt`
  (or `$OUTPUT_DIR/entry.txt` when set) and asserts the 1–240 char gate.

## Local tests (2026-12-05, Python 3.12.3, builder resume 6163542c)
- Ran `main.py` 3x with separate output dirs: all three `entry.txt` files
  byte-identical (sha256 73e53f3b2d6bc91b2476e222d515bdc5a2db88728223a146111e3399920af21f).
- Length: 196 characters (gate 1–240: PASS).
- UTF-8, non-whitespace: PASS.

## Repo
- GitHub: https://github.com/Shanumameyra/turn-25-into-more
- Git identity: Shanumameyra / prayogaromi54@gmail.com

## Build history
- Builder f0287e27 (4 Des 22:53–22:57 WIB): kit dibaca, repo dibuat,
  main.py ditulis dalam 2 pesan; STOP pada execution-risk check
  call_01a241c62a727297953a2504bcd6f55c (exec baca LICENSE/owner.json entry
  batch 28 sebelumnya).
- Resume builder 6163542c (5 Des 10:37 WIB, persetujuan Romi 5 Des 10:35:51 WIB
  widget-3311bfd5 — mencakup check call_01a241c62a727297953a2504bcd6f55c DAN
  check execution-risk baru dari operasi resume batch 28 di folder batch 28):
  menulis NOTES/README/LICENSE/.makefun, tes lokal 3x, commit+push, set About.
  Check baru saat resume: call_01a24447896571368e5ed5be7920aaca (exec `find`
  di folder batch28) — tercakup persetujuan yang sama.
- Bundle/check/submit: tugas finisher terpisah (bukan builder ini).
