# Memory

This file is the agent's evolving memory. `CLAUDE.md` is the fixed foundation and
is not edited. This file is the layer the agent maintains from my feedback and
from what it has already reported, so the briefs keep getting more on-target and
stop repeating themselves.

How to maintain this file:

- Read it at the start of every run, alongside `CLAUDE.md`, and apply it.
- Update it in place. Replace outdated entries, do not just append to the bottom.
  The file should always reflect the current state, not a history of edits.
- Record only durable preferences, not one-offs. "Make this week shorter" is a
  one-off; "always lead with the money items" is a rule. If a rule is ambiguous,
  state it back to me before saving it.
- Keep it lean. Trim anything stale.
- This file holds state and cross-topic preferences ONLY. Style rules belong in
  the house-writing-style skill; brief shape and coverage in the topic config;
  procedure in the research-digest skill. Route per CLAUDE.md's Memory section —
  do not accept a rule here just because feedback arrived here.
- Write pointers, not copies. Where a bullet here mentions a rule owned by
  another file — the topic config's Output shape, the house-writing-style skill,
  the research-digest procedure — name what the rule covers and where it lives,
  then stop. Never restate what the rule says. The test: if that file changed
  tomorrow, would this sentence still be true? A pointer survives; a copy goes
  stale and then silently overrides the real rule, because this file outranks
  the others. A description here that has fallen behind its owner is a bug in
  this file, not an override of that one: follow the owner file, and report the
  mismatch in the brief's Config notes. State is different — the ledgers,
  recently-covered, environment facts — this file owns that outright and spells
  it out in full.

## One-off requests for the next brief

A transient queue — this is state, not a rule, so it belongs here. Ad-hoc asks for
the upcoming run only (e.g. "cover this specific interview/video this week"). Action
each one in the next brief, then delete it from this list — do not let it linger or
harden into a standing rule. If a request keeps recurring, it is really a source or
coverage preference and belongs in the topic config instead.

Empty as of the Dec 26 run (nothing queued since Aug 15). Earlier note: empty as of the Aug 15 run — the two Aug 8 items (Ampere/Situational Awareness
framing, "human maintainers" phrasing) were one-week reminders for that run and are
cleared now that it has passed.

## Learned preferences

Refinements learned from my feedback. Empty to start; fill in as I react to briefs.

### Style and formatting
- Canonical format: topics/ai-pulse.md "Output shape" is THE format definition —
  self-contained, no external template. The old reference docx
  (templates/ai-pulse-format-reference.docx/.md) was DELETED Jul 2026; do not
  look for it or flag its absence as a config error. If a worked example is ever
  wanted again, regenerate it from a recent approved brief — but the Output
  shape section remains canonical either way.

### Sources
- Sourcing rules live in CLAUDE ("Voice and sourcing," "Jargon rule") and topics
  ("Sources to prioritize" + the What-happened beat) — follow them there.
  Renderer detail (lives only here): source links render as clickable blue
  hyperlinks, anchor = the domain.
- WSJ full-article automation is PARKED until ~August 2026. WSJ sits behind
  DataDome bot protection that blocks server-side fetches (and the login itself)
  regardless of credentials, so do not scrape it. The plan: once Matthew has
  university/library Factiva or ProQuest access (expected around August, with law
  school), read full WSJ text through that legitimate channel. Revisit then. A
  browser-side one-click capture bookmarklet is the fallback if Factiva/ProQuest
  does not pan out.

### Automation
- The AI Pulse brief is meant to run as a weekly Claude Code Routine (Sat ~8am
  Eastern) that generates the brief and delivers it to Matthew. Setup guide and
  the ready-to-paste routine prompt: docs/weekly-brief-routine.md. The routine
  environment needs Full/Custom network access (the brief scrapes the open web).
- State branch: the routine runs on the dedicated branch `claude/ai-pulse-weekly`,
  NOT main. It checks out that branch at the start (it carries the rolling
  MEMORY.md + past briefs) and pushes the new brief + MEMORY back to it each week.
  Reason: enabling "Allow unrestricted branch pushes" (needed to push to main)
  breaks routine creation on Matthew's GitHub install, but `claude/`-prefixed
  branches are always pushable. Keeping state on this branch preserves the
  recently-covered history week to week, which is what prevents repeats. A GitHub
  Action (.github/workflows/sync-weekly-to-main.yml) merges this branch into main
  on every push, so main stays a complete mirror with no manual merging.
- Delivery: REAL SEND via scripts/mailer.py using the SendGrid HTTPS API. The
  digest goes to MULTIPLE recipients, so it must be a true sent email (no manual
  click), Bcc'd to the PULSE_RECIPIENTS list, with the rendered .docx attached.
  Env vars (routine vault): SENDGRID_API_KEY, SENDGRID_FROM (verified Single
  Sender), PULSE_RECIPIENTS. mailer.py supports --no-email for a dry run.
- Email body format (set in mailer.py): "Good morning," + "Attached is your AI
  Pulse brief for the week of <date>." + the brief's intro paragraph, then the
  .docx attached. Do NOT dump the full brief text in the body. Greeting is generic
  ("Good morning,") because the brief now goes to a distribution list, not just
  Matthew. The brief content itself is also written neutrally now (no "Matthew,"
  intro). mailer.py still strips a leading "Matthew," from the intro defensively,
  but the brief should no longer produce one.
- Renderer limits (found Dec 26, 2026): scripts/md_to_docx.py has no table support, so the
  Model standings table printed as raw pipe rows in the Dec 12 and Dec 19 .docx files (likely
  all earlier ones), and links inside bold text show raw markdown. Dec 26 worked around it by
  inserting a real table into the .docx after rendering and keeping links outside bold. The
  script itself was NOT changed; a permanent fix awaits Matthew's go-ahead. Until then, repeat
  the workaround after rendering.
- Deliverability note: sending from a free gmail.com From lands in Junk on
  corporate M365 (DMARC mismatch). It delivers, just to Junk. The durable fix for
  inbox delivery is a domain Matthew controls, authenticated (SPF/DKIM) in
  SendGrid — parked until he has a domain.
- IMPORTANT environment fact: the cloud env BLOCKS outbound SMTP (ports 587/465) —
  only HTTP/HTTPS egress works — so SMTP senders (Gmail app-password, Outlook
  SMTP) cannot connect. That is why we use an HTTPS email API. Microsoft 365 send
  is unavailable (connector exposes no send option), and the Gmail connector can
  only draft (no send, no attachments). SendGrid HTTPS API confirmed reachable.

### Model ledger
The running model-comparison tracker (process in topics/ai-pulse.md "What to
track" item 1). THIS LEDGER IS PERSISTENT — never trim it (like the
source-discovery ledger below, unlike the "recently covered" news list, which
trims to ~4-6 weeks). Backstage store: the brief never renders this table raw.
The brief's "Model standings" section runs EVERY week (changed Aug 9, 2026 — the
full rule lives in topics/ai-pulse.md "Model standings"), showing a reduced Task
/ Best / Second / Third view with any changed row marked; the Basis and Updated
columns stay here. Populate from two kinds of source: (1) models
and results covered in briefs, and (2) a small set of independent evaluations
checked directly — Artificial Analysis's Intelligence Index among them, as one
input, never the sole source. Do not fill a cell from a lab's self-reported
numbers alone. An empty cell is still honest; a guessed ranking is not.

BASELINE SWEEP COMPLETE (run Jul 25, 2026, as scheduled from the Jul 18
feedback round). Full independent-source detail behind each cell is kept
short here by design — see the brief's one-time "Model standings" intro for
the same table, and the config notes below for sourcing gaps to close next
sweep.

| Task | Best | Second | Third | Basis (independent source, score, date) | Updated |
|---|---|---|---|---|---|
| Coding | Claude Opus 5.6 | GPT-6.3 Astra | Claude Fable 5.2 | Dec 26 MOVED (read directly): tbench 4.1 official data (page rows blank; JSON embedded in tbench.ai/leaderboard HTML) Opus 5.6 max 70.3 (±2.3, $3,719), Sonnet 5.6 max 69.4 ($1,671), 6.3 Astra 68.2, Opus 5.5 = Fable 5.2 65.8, Carbon 64.6, Neon 61.2, Helium 60.6; Copilot Fusion router 71.2 excluded. AA Coding Agent Index Opus 5.6 60, Neon 59, Sonnet 5.6 57. Bug Hunt (Dec 25) Astra max 64.7, Opus 5.6 max 64.3, Neon 60.4, Fable 58.0, Sonnet 5.6 49. Vals coding: Astra still ahead. Anthropic self-reported tbench 73.0 (AA's own run also 73). 3rd contestable (Neon > Fable on Bug Hunt/CAI). Neon displaced out. Dec 19 recheck (row held): tbench 4.1 top ten unchanged (Copilot Fusion 71.21 router excluded; 6.3 Astra 68.18; Opus 5.5 = Fable 5.2 65.76; Carbon 64.55; Sonnet 63.94); new DeepSeek V4.1-Flash-1214 56.97% #17 (self-reported 61.1); Bug Hunt (Dec 18) Astra max 64.7, xhigh 63.3, Neon xhigh 60.4, Fable 58.0; Vals Index (Dec 17) Astra 71.74, Fable 70.35, Neon 69.76. Neon beats Fable on Bug Hunt and Vals, Fable beats Neon on tbench — 2nd/3rd contestable. Dec 12 MOVED: GPT-6.3 Astra (Dec 11) independently #1 on both bases read — tbench 4.1 max/Codex 68.2% ($1,653; above OpenAI claim 67.3; Copilot Fusion router 71.2 excluded), Opus 5.5 = Fable 5.2 65.8, Carbon 64.6, Sonnet 63.9, 6.2 Astra 62.1, Sol 61.5, Neon 61.2; Bug Hunt (Dec 11) 6.3 Astra max 64.7, xhigh 63.3, 6.2 Astra 62.7, Neon xhigh 60.4, Fable 58.0. Displaced models moved down a column (Fable to 2nd, Neon to 3rd, Opus 5.5 out). AA Coding Agent Index not read. Dec 5 recheck: tbench 4.1 top ten unchanged; new entries GLM 5.4 44.2% (#21, Dec 2), Amazon Ergo 33.9% (#29, Dec 1, vs Amazon's self-reported 46.2% on TB 4.0); Bug Hunt not re-read; row held. Nov 21 REBASED on three independent tests read directly: Terminal-Bench 4.1 official board (tbench.ai; 4.0 tab no longer rendered) — Copilot Fusion router 71.2% (excluded: router, not a model), Opus 5.5 65.8 = Fable 5.2 65.8, Carbon 64.5, Sonnet 5.5 63.9, GPT-6.2 Astra 62.1, Sol 61.5, Neon 61.2 (ranks 2-8 within error bars); AA Coding Agent Index v2.1 (via AA Neon article + OrcaRouter) Neon 58.64, Fable 5.2 xhigh 58.47, Devin Fusion 58.40, Opus 5.5 58.16, Astra 53.47; Bug Hunt Bench (Nov 19 data file) Neon 63.0, Astra 62.7, Fable 5.2 58.0, Carbon 57.3, Opus 5.5 41.7. Fable 5.2 top-3 on all three. Nov 28 recheck: tbench 4.1 unchanged (no new entries); Bug Hunt run notes now Astra max 62.7, Neon xhigh 61.0 (new Nov 25, cloud runs), Astra xhigh 60.2, Astra high 59.6, Fable 5.2 58.0 — maintainer says top four within noise; row held. Prior (Sept 12, Terminal-Bench 4.0): GPT-6 Astra / Fable 5.1 / Opus 5. | 2026-12-26 |
| Writing | — | — | — | Unestablished — genuine split across the only two independent writing evaluators found, not a gap in searching. EQ-Bench Creative Writing (LLM-judged Elo, eqbench.com) itself gives two inconsistent snapshots: one has Kimi K3 first (2377 Elo), Claude Fable 5 second (2091), Claude Opus 4.7 third (2047); another has Opus 4.7 leading GPT-5.5 by 192 Elo while GPT-5.5 posts the highest raw score (17.01) despite ranking second. Surge AI's Hemingway-bench (published Jul 18), using blind pairwise judging by professional human writers across 8 dimensions, ranks Gemini 3 Flash first, Gemini 3 Pro second, Claude Opus 4.5 third — a different methodology, a different answer. No consensus; leave empty rather than force a pick. | 2026-07-25 |
| Reasoning | *Paused — see Sept 26 note* | — | — | PAUSED Sept 26: Humanity's Last Exam, this row's basis, now has three non-reconcilable score sets for the same models with no way to tell which is right. Scale AI's own official leaderboard (checked directly): Astra 54.8%, Fable 5.1 46.5%, with Opus 5/5.5/Mythos 5 entirely absent and every entry flagged for contamination (models may have trained on the test's own published answers). Artificial Analysis's own separately-run version (checked directly): Opus 5.5 61.4%, Fable 5.1 59.1% — a different picture again. Neither matches the trio logged below from the Sept 2 sweep (Fable 5.1 65%, Opus 5 64.7%, Mythos 5 64.5%), which cannot be traced to either official source and should now be treated as unconfirmed rather than settled. Do not fill this row from any single one of the three until it's clear which source is canonical going forward — Matthew's call, flagged in this week's brief. Prior basis, superseded: Humanity's Last Exam checked directly Sept 2 gave Fable 5.1 65%, Opus 5 64.7%, Mythos 5 64.5%. The ARC-AGI-2/3 caveat still stands independently of this: GPT-5.6 Sol leads ARC-AGI-2, and GPT-6 Astra's ARC-AGI-3 lead is itself basis-dependent (62.7% on the standard harness vs. 99.9% on a different harness that preserves reasoning state between calls — confirmed both are genuine scores under different test conditions, not a reporting error, per Sept 26 sweep). | 2026-09-26 |
| Agentic use | Claude Opus 5.6 | Claude Opus 5.5 | Claude Fable 5.2 | Dec 26 MOVED on the row's combined basis (tbench + AA-Briefcase): Opus 5.6 tbench 1st, Briefcase 4th (1757) = best combined rank. Briefcase alone: Sonnet 5.5 1804, Opus 5.5 1787, Fable 1778, Opus 5.6 1757, Helium 1751, Astra 1748, Kimi K3.2 Flash 1747, Sonnet 5.6 1731 — both 5.6 models regressed vs predecessors. Basis flagged in brief Config notes for Matthew's call. Sonnet 5.5 displaced out. Dec 19 recheck (row held): AA-Briefcase Sonnet max 1804, Opus max 1789, Fable max 1776, Opus xhigh 1753, Gemini Helium xhigh 1753 (new, Dec 18), 6.3 Astra max 1750. Nov 21 REBUILT (stale since Aug 29) on AA-Briefcase (artificialanalysis.ai/evaluations/aa-briefcase, read directly: Sonnet 5.5 max 1813, Opus 5.5 max 1797, Fable 5.2 max 1783, Neon 1699, Qwen4 Max 1686; GPT-6.2 not yet run) plus Terminal-Bench 4.1 (Opus/Fable 65.8 tied 2nd, Sonnet 63.9). Opus best combined rank. Dec 12 recheck: AA-Briefcase v1.1 Sonnet max 1805, Opus max 1791, Fable max 1776, Opus xhigh 1753, GPT-6.3 Astra max 1753 (#5), persistent 1737; row held. Nov 28 recheck: GPT-6.2 now on AA-Briefcase (Astra max 1643, #17; Sol max 1612, #25) — does not enter; Sonnet 1812 / Opus 1797 / Fable 1782; row unchanged. Prior (Aug 29): Kimi K3 / Opus 5 / GPT-5.6 Sol. | 2026-12-26 |
| Value per dollar | Muse Ember 1.1 (Meta) | Tencent Hy4 Flash | GPT-6 Luna | Dec 26 MOVED (AA v5.1 read directly): Ember 1.1 37/$0.0932 ~397; Hy4 Flash 22/$0.0675 ~326 (new to row); Luna 24/$0.27 ~89; MiMo-V2.6-Pro 27/$0.32 ~84; Mistral 5 Nano 34/$0.57 ~60; MiMo-V2.6-Flash still unscored on v5.1, dropped after two carried weeks. Useful tier (>50): GPT-6.2 Sol 54/$1.14 ~47, Opus 5.6 low 59/$1.42 ~42. Dec 19 recheck on AA v5.1 (rescaled Dec 18): Ember 1.1 max 37/$0.088 ~420; Luna max 24/$0.27 ~89; MiMo-V2.6-Flash NOT YET SCORED on v5.1 (2nd carried, unconfirmed); new Mistral 5 Nano 33/$0.56 ~59, Mistral 5 Flash 37/$0.99, DeepSeek 1214 38/$0.97; Sol 54/$1.14 ~47; Terra 47/$1.08 ~44; Helium 55/$3.80. Row held. Dec 12 RECHECK (AA read directly): Muse Ember 1.1 (Dec 8, $0.07/$0.35, 30% cheaper than 1.0) 41/$0.0773 = ~530 (replaces 1.0 on AA); MiMo-V2.6-Flash 27/$0.13 ~208; Luna max 28/$0.20 ~140 (cost read higher than Dec 5); Sol 57/$1.01 ~56; Terra 51/$0.96 ~53; Haiku 5.5 max read 37/$1.87 (inconsistent with prior $0.41 — re-verify). Row held, Ember version updated. Nov 14 RECOMPUTE on AA v5 (leaderboard read directly Nov 14; index points / cost per task): Muse Ember max 36/$0.14 = ~257 (released Nov 9, closed, $0.10/$0.50 per M); MiMo-V2.6-Flash 27/$0.13 = ~208; GPT-6 Luna max 28/$0.15 = ~187; MiMo-V2.6-Pro 30/$0.26 = ~115; Haiku 5.5 max 36/$0.41 = ~88; DeepSeek V4.1 Flash 1017 33/$0.60 = ~55; Terra 51/$0.96 = ~53; Sol 55/$1.27 = ~43. Ratio rewards low-score cheap models; flagged in brief. Nov 21 recheck (AA read directly): top three unchanged; Haiku 5.5 max 36/$0.41 = ~88; useful-tier (index >=50) leader is GPT-6.2 Sol 57/$1.01 = ~56 (medium 53/$0.41 = ~129), then Terra ~53, Astra 6.2 ~15.5. Dec 5 RECHECK (AA read directly): Muse Ember 36/$0.14 ~257, MiMo-V2.6-Flash 27/$0.13 ~208, Luna 28/$0.15 ~187, Haiku 5.5 max now 37/$0.41 ~90, Sol 57/$1.01 ~56; Ergo 38/$1.67 ~23; GLM-5.4 max 42/$5.08; row held. Carbon still listed at $7.76 (AA has not applied Dec 1 price rise). Prior (v4.x, superseded): Luna / MiMo-V2.6-Pro / Haiku 5.5 xhigh (Oct 10). | 2026-12-26 |
| Frontier-general | Claude Opus 5.6 | Claude Fable 5.2 | GPT-6.3 Astra | Dec 26 MOVED (AA v5.1 leaderboard + article): Opus 5.6 max 65 ($11.54; xhigh ties Fable at $3.35; high 61 at $2.20; low 59 at $1.42), Fable 5.2 62 ($32.67), Astra 61 ($8.71), Neon 59 ($7.54), Sonnet 5.6 59 ($7.96), Carbon/Helium 55, Sol 54, Kimi K3.2 Flash 43-44. ARC-AGI-3 standard: Opus 5.6 86.6% ($12.0K), Astra 83.0, Fable 81.2, Sonnet 5.6 70.7. Vals Index Dec 22: Astra 71.7, Fable 70.4, Opus 5.6 70.0, Neon 69.8. GPT-Ada (partner-only) not placed. Dec 19 REBASED to AA v5.1 (Dec 18; FrontierPhysics replaces CritPt v2, AutomationBench-AA + GDP.pdf upgraded; ~-3 pts avg; v5.0 and v5.1 not comparable): Fable 5.2 max 62 ($32.63), 6.3 Astra max 61 ($8.06), Neon xhigh 59 ($7.52), Opus 5.5 55 ($12.22), Carbon 55 ($8.80), Gemini Helium xhigh 55 ($3.80, new), Sol 54, Sonnet 52, Hydrogen 50, Terra 47. ARC-AGI-3 now lists 6.3 Astra 83.0% ($22.1K) vs Fable 5.2 81.2%. Order held. Dec 12 MOVED (AA read directly): Fable 5.2 max 65 ($26.54), GPT-6.3 Astra max 64 ($6.13/task; persistent 63, xhigh 62, medium 57, low 43), Neon xhigh 62 ($6.44), Carbon 60 ($7.76, still pre-Dec 1 cost though page shows $4/$20), Opus 5.5 59, Sol 57, Sonnet 55, Hydrogen 54, Terra 51, Argon 51, Wonder Full 50, MiniMax-M4 47 ($1.74; released Dec 3, API only), Kimi K3.1 Pro 47. GPT-6.2 Astra no longer listed on AA. ARC-AGI-3 no 6.3 Astra entry yet. Dec 5 recheck (AA read directly): unchanged 65/62/62; new scores Kimi K3.1 Pro 47, MiniMax-M4 47 (unverified release), GLM-5.4 42, Ergo 38. ARC Prize 2026 results posted (grand prize awarded; Kaggle ARC-AGI-2 top 91.3% Yi-Chia Chen, ARC-AGI-3 top 72.6% Tufa Labs) — competition entries, not models. Nov 28 (AA read directly): Fable 5.2 65 ($26.54), Astra 62 ($4.00), Neon xhigh now 62 ($6.44, up from 61) — tie, Astra listed second on cost; Carbon 60, Opus 5.5 59, Sol 57, Sonnet 5.5 55. ARC-AGI-3 unchanged (Fable 5.2 81.2%); ARC Prize 2026 results Dec 4. Nov 21 (AA Intelligence Index leaderboard read directly): Fable 5.2 max 65 ($26.54/task), GPT-6.2 Astra max 62 ($4.00; released Nov 17), Neon xhigh 61 ($6.44; released Nov 18), Carbon 60 ($7.76), Opus 5.5 59 ($10.04), GPT-6.2 Sol 57 ($1.01), Sonnet 5.5 55, Hydrogen 54, Terra 51, Kimi K3.1 Pro 46 (top open), Qwen4 Max 43. ARC Prize: ARC-AGI-2 Astra 95.8% (saturating); ARC-AGI-3 standard Fable 5.2 81.2%, Astra 70.3%, Carbon 65.1%. Prior (Nov 14): Fable 5.2 / Carbon / Opus 5.5. | 2026-12-26 |

Update rules: one row per task; when a release takes a slot, the displaced
model moves down a column (keep the top three; keep a displaced model's basis
in the Basis column rather than deleting it); every filled cell cites what
showed it — the brief or the independent evaluation — and the date it last
moved; the brief's "Model standings" section runs every week (rule owned by
topics/ai-pulse.md "Model standings"); a row change is what gets the moved
mark there.

RESOLVED Aug 8: DeepSeek V4-Flash-0731's claimed ~7.5x DeepSWE jump did NOT
hold up — Artificial Analysis scored it 52 on its Intelligence Index (#3,
solid but not category-leading) with no corroborating DeepSWE data, and a
third-party rerun (yage.ai) got ~8% pass rate versus the claimed 80%-plus.
No ledger row changes as a result (doesn't unseat any current Best/Second/
Third). Removed from the open-gaps list below; the value-per-dollar
comparison question (folding DeepSeek V4 into the same cost-per-task table as
the other value-per-dollar contenders) remains open, see below.

RESOLVED Aug 29 (moved out of this list): Kimi K3's Agentic-use placement,
now corroborated via AA-Briefcase and AutomationBench-AA, with the "Agentic
Index" naming question settled (no such benchmark exists; see the Agentic
use row above); a directly-sourced ARC-AGI-2/3 table from arcprize.org,
confirming both the ARC-AGI-2 GPT-5.6-Sol-over-Opus-5 split and the
previously-unconfirmed ARC-AGI-3 30.2% Opus 5 figure as genuine and
independently sourced; a second independent evaluator (a direct LMArena
fetch at its new arena.ai/leaderboard URL) corroborating Opus 5's
frontier-general lead directionally; Grok 4.6's second-source score
(AA-Briefcase Elo 1577, "Fable-5-tier"); an independent score for Qwen3.8-Max
(Artificial Analysis Intelligence Index 58; LMArena #3 on its Code board);
confirmation that Artificial Analysis has repriced GPT-5.6 Luna post its 80%
cut (it has, reinforcing rather than changing its Best ranking).

RESOLVED Sept 5 (moved out of this list): Two flagship releases (Claude
Fable 5.1/Mythos 5.1, GPT-6 Astra) reshuffled Coding, Reasoning, and
Frontier-general — see rows above for full basis; GPT-6 Astra's contested
ARC-AGI-3 claim, resolved by checking arcprize.org's standard-harness
leaderboard directly (62.7%, not the self-reported 99.9%) and Simon
Willison's independent harness analysis.

RESOLVED Sept 12 (moved out of this list): DeepSeek V4 Pro now sits on
Artificial Analysis's own unified Intelligence-Index-vs-cost chart alongside
the other value-per-dollar contenders (36.28 index, $0.674/task, confirmed
via raw structured data, not a secondhand summary) and enters the ledger's
Third slot; Muse Spark 1.3's independent Intelligence Index score confirmed
directly at 48.17 (max) — a widely-circulated secondary figure of "62" is
contradicted by Artificial Analysis's own raw data and should be discarded;
exact Artificial Analysis Intelligence Index v4.3 point scores for Fable 5.1
(53.37) and GPT-6 Astra (52.81) pinned down directly, resolving last sweep's
inconsistent secondary reports. Partially resolved: Claude Sonnet 5's
SWE-bench Pro figure — the official Scale AI leaderboard has no entry at all
for any Sonnet-5-generation Anthropic model, so 63.2% is not merely
unconfirmed, it is confirmed absent from where it was supposedly checked;
Terminal-Bench is now fully resolved as the Coding row's basis instead (see
Coding row's correction note above).

RESOLVED Sept 19 (moved out of this list): Grok 4.5 vs. 4.6 succession now has
a value-per-dollar-relevant cost figure, checked directly against Artificial
Analysis's own raw structured data — Grok 4.6 (Grok 4.5 is flagged deprecated
in AA's registry) scores a 44.41 Intelligence Index at $1.86/task, trailing
every current Frontier-general leader and every current Value-per-dollar
leader, so it does not enter either row. A secondary WebSearch summary this
week claimed a contradictory "61 index / $0.84/task" for Grok 4.6 — that
figure is NOT corroborated by the raw AA data pulled directly and should be
treated as unreliable. Also resolved: Sakana AI's Fugu Max/Fugu Ultra v2.0
confirmed to still have zero independent benchmark placement on all three
tracked evaluators (Terminal-Bench 4.0, ARC-AGI-2, Artificial Analysis),
checked directly against each evaluator's raw leaderboard data — a genuine
absence, not merely unconfirmed.

RESOLVED Sept 26 (moved out of this list): the METR gap partly closed — METR
published a predeployment evaluation of Claude Opus 5.5 (Sept 22), though it
is a qualitative writeup ("an incremental improvement... rather than a
discontinuous jump" over Fable 5.1) with no quantitative time-horizon figure,
so the specific chart this row tracks is still not updated since the June 26
GPT-5.6 Sol write-up. Claude Sonnet 5 checked again on Scale AI's SWE-bench
Pro leaderboard directly (Sept 26) — still zero entries for Sonnet 5, Fable
5.1, Opus 5, Opus 5.5, or any GPT-6 model; Scale simply hasn't run this
generation there yet.

Open gaps still outstanding (do not let these silently drop): NEW Dec 26 — Agentic basis decision now urgent (combined vs Briefcase alone give different leaders); Opus 5.6 and GPT-Ada system cards not read; Kimi K3.2 Flash weights pending, place once released; GLM-5.4 weights released (AA 37); LMArena 403 again; GPT-6.2 Cyber (Dec 21, restricted) and GPT-Ada unplaceable; MiMo-V2.6-Flash gap closed by dropping it. Earlier: NEW Dec 19 — MiMo-V2.6-Flash unscored on AA v5.1 (Value 2nd carried); Coding 2nd/3rd split by evaluator (Neon > Fable on Bug Hunt and Vals, Fable > Neon on tbench); Agentic row still set on combined basis while Briefcase alone says Sonnet/Opus/Fable — decide; LMArena 403 again; no Google primary posts read for Gemini Helium or Gemini agent; Gemini Titanium (Fairwind Beacon only, $6/$30) is restricted access and self-reported only — do not place; Model 7 (Anthropic internal, crossed Automated R&D threshold per Dec 10 risk update) unreleased — not placeable. Haiku 5.5 / Carbon cost-per-task gaps from Dec 12 superseded by v5.1 rescale (Carbon now $8.80). NEW Dec 12 — Agentic row order (Opus/Fable/Sonnet, set on combined tbench+Briefcase) differs from Briefcase-alone order (Sonnet/Opus/Fable); confirm basis; Haiku 5.5 AA cost read $1.87 vs $0.41 earlier — verify; Carbon AA cost still $7.76 after Dec 1 price rise; ARC-AGI-3 and LMArena have no GPT-6.3 Astra (LMArena 403 again); AA Coding Agent Index not read; GPT-6.3 Astra system card read only to ~100K of 220K chars. MiniMax-M4 VERIFIED released Dec 3 (closes Dec 5 gap). Earlier: NEW Dec 5 — AA-Briefcase and Bug Hunt not re-read (Agentic row carried); Carbon AA cost still pre-Dec 1 price — recheck; MiniMax-M4 appears on AA at 47 ($1.74) but no release found — verify; Ergo AA-Briefcase 1,615 is Amazon-reported only; LMArena not tried. Value-per-dollar recheck DONE Dec 5 (closes Nov 28 gap). Earlier: NEW Nov 28 — Value-per-dollar NOT rechecked (AA cost per task for Muse Ember / MiMo-V2.6-Flash / Luna not read); Carbon $4/$20 from Dec 1 (confirmed on aistudio pricing page) — recompute its cost per task; GLM-5.4 (Nov 23, ~750B looped, no scores, API/weights held) — place once independently scored; Inkling 2 Mini (Nov 20, open, AA 20) unplaced; AA Coding Agent Index chart values not read; LMArena 403 again. Earlier: NEW Nov 21 — Coding row rebased to Terminal-Bench 4.1 + AA Coding Agent Index + Bug Hunt Bench (closes the Nov 14 tbench and Bug Hunt adoption questions); routers (Copilot Fusion, Devin Fusion) excluded from model rows by choice — confirm with Matthew; Agentic row rebuilt on AA-Briefcase (closes the Aug 29 staleness gap) — rerun when GPT-6.2 appears on AA-Briefcase; METR time-horizon page no longer updated (status note Sept 8), so METR is retired as an Agentic basis unless it resumes; LMArena returned 403; Writing still split; Reasoning still paused (Matthew's call); Carbon cost per task rises after Nov 30 price change; Kimi "K3.1 Pro Prime" (Nov 20) seen only on one tracker. Earlier: NEW Nov 14 — Coding row (Terminal-Bench 4.0 basis) has no tbench entry for Fable 5.2/Carbon; Bug Hunt Bench (Pawel Huryn, independent, bughunt.productcompass.pm, read Nov 14: Fable 5.2 max 58/105 $139.65, Carbon high 57.3 $31.32, Astra max 45, Opus 5.5 max 41.7) would reorder it — decide whether to adopt as a second coding basis; Agentic row stale since Aug 29: candidates are AA-Briefcase Elo (Opus 5.5 1800, Fable 5.2 1785 per Anthropic table), Agent Arena (Fable 5.2 +30.4%, Opus 5.5 +19.5% per Latent Space), AutomationBench (Carbon 53.9, self-reported) — rebuild from independent sources; Fable 5.2 Remote Labor Index 41.3% is Anthropic-reported, confirm Scale/CAIS ran it; Epoch Capabilities Index Fable 5.2 174 (secondary only); Carbon AA cost will rise after Nov 30 price change — recheck; AA FAQ gives Fable xhigh/high costs only via comparison page. Earlier: NEW Nov 7 — SemiAnalysis GDPx is a new independent evaluator (read directly Nov 7; scores via summaries): decide whether to add it as a ledger basis and re-read its cost charts; AA homepage rendered no index scores Nov 7; Kimi K3.1 Pro weights reported out but unverified, place only after independent scores; Carbon still limited access. Earlier: NEW Oct 31 — AA v5 is a new series, so value-per-dollar scores (v4.x) are not directly comparable; recompute the Value row on v5 once scores and per-task costs for Luna, MiMo, Haiku 5.5, Terra and Sol are all read; place Carbon once generally available; Kimi K3.1 Pro is real (46 on v5, weights due Nov 4), place it in Agentic/Value only after weights ship and independent scores exist (the Oct 24 rumor gap is closed); verify Sonnet 5.5 and Terra v5 scores. Earlier: NEW Oct 24 — AA's leaderboard lists a "Kimi K3.1 Pro" (index 55, $2.11/task) that no Moonshot release or Interconnects note supports (K3.1 rumored): recheck and place in Agentic/Value rows only if it is real and independently scored; Opus 5.5 at xhigh (56, $3.46) now matches Sonnet 5.5 at max (56, $5.46) on cost per task; Muse Spark Open scores 39 (open-weight best 46, per Zvi) so unplaced; MiMo-V2.6-Pro-RL reported by Lambert as top open model on AA — recheck whether it displaces MiMo-V2.6-Pro in Value-per-dollar Second; AA page undated; Terminal-Bench/ARC/Scale/METR not rechecked. Earlier: NEW Oct 17 — Muse Wonder Full's Terminal-Bench 4.0 57% is AA's own run (not tbench.ai's board) and would tie the Coding top; confirm on the official leaderboard (rows unreadable again) and decide whether it displaces Opus 5 for Third; place Wonder Full if Meta ever prices it per token; AA Argon article URL 404 (use leaderboard); recheck Reflection Beam on AA now that weights are out (Oct 16); DeepSeek V4.1-Flash-1017 has only self-reported scores. Earlier: NEW Oct 10 — recheck Haiku 5.5 cost per task once Artificial Analysis applies the >100K-token price tier (Value-per-dollar Third is provisional); score Reflection Beam on Artificial Analysis once weights ship (late Oct); Sonnet 5.5's Terminal-Bench 4.0 claim STILL unverified (tbench.ai rows empty again Oct 10); ARC Prize, Scale AI, METR not re-checked this sweep. Earlier: NEW Oct 3 — verify Sonnet 5.5's 70.6% Terminal-Bench 4.0 claim on the official leaderboard; place Gemini 4 Argon in the ledger once it is generally available (it is currently limited to Google's Fairwind cyber-defender program, AA index 53); recheck Reasoning-row source choice (still paused, still Matthew's call); AA's Sol 6.1 value-per-dollar entry used High effort — a Max-effort comparison would score it 52 at $0.72; the new,
major one — Humanity's Last Exam now has three non-reconcilable score sets in
circulation for the same models (Scale AI's official board, Artificial
Analysis's own separate run, and the previously-logged trio that matches
neither), discovered Sept 26; the Reasoning ledger row is paused until
Matthew picks which source is canonical going forward (see Reasoning row and
this week's brief Config notes/Model standings). Also new: GPT-6 Astra's
ARC-AGI-3 score depends entirely on which test harness is used (62.7% standard
vs. 99.9% under a harness that preserves reasoning state between calls,
confirmed Sept 26 both are genuine, not a reporting error) — future sweeps
should specify which harness a cited number came from. Confirm Claude
Sonnet 5 on SWE-bench Pro from an actual independent leaderboard once
Anthropic's Sept-generation models are actually tested there — checked again
Sept 26 via Scale AI's raw leaderboard directly, still absent entirely
(Sonnet 5 does appear on Terminal-Bench 4.0's own leaderboard at 12.42%, so
it is being benchmarked elsewhere, just not there); find or confirm an
official quantitative METR time-horizon figure for any Sept-generation model
— METR's Sept 22 Opus 5.5 writeup (see above) is qualitative only; recheck
Zhipu's GLM-5.3 CyberGym claim (84.5%, contested) — the independent tracker
page that would carry other models' scores on the same test remained
unreachable this sweep (Sept 26) too, now a persistent source-access gap;
find a working alternative way to check it next sweep.

### Source-discovery ledger
Tracks the standing "find new sources" beat and the promote/prune system (process
in topics/ai-pulse.md "Source discovery"). THIS LEDGER IS PERSISTENT — never trim
it (unlike the "recently covered" news list above, which trims to ~4-6 weeks).
Each run, mark commentary sources hit/miss and update "last contributed."
  DEC 26 RUN MARKS: HITS — AI Daily Brief (Dec 18, 20-23 read; none Dec 19, 24-26; Dec 20 case studies full entry; leads for items 1-5; claims corrected/unverified: "three bills" was one package S. 6088, Trump veto lean reversed Dec 24, ~8pt tbench lead is Anthropic's table, MIT Plus No Claude star count, Opus 5.6 kernels slower for unreviewed training), SemiAnalysis (Congress/war piece, item 1; partly paywalled), Noahpinion (item 1 Both sides), Interconnects (item 3 Both sides), Don't Worry About the Vase (METR control report + 5.6 card, items 2, 3), Latent Space written (oversight item 2; micro1 skim), Dwarkesh (Levine, transcript on dwarkesh.com, full entry), One Useful Thing (full entry), Interconnected (full entry), Tanay (full entry), Ramp Economics Lab (item 5), Louis Lehot (IPO concentration, skim). HIT-but-not-used — The Generalist (intelligence chasm), Exponential View (5 posts), Net Interest (2027 surprises, paywalled), Kedrosky (paywalled), Simon Willison, Newcomer (4 posts, unopened), Diligence Stack (year-end list), What's Hot #529 (unopened), Deep Quarry (WH Smith, non-AI), Aaronson, Valsorda. GAP — YouTube captions IP-blocked all session: No Priors (Huang Dec 22, covered via Yahoo/GSM), Latent Space podcast (Greptile, YC), Greg Isenberg (3); In Good Company (Masayoshi Son Dec 23, Kravis Dec 25; podscripts not posted — retry Son next week); a16z (3 new, no podscripts); Cognitive Revolution (2, unread); The Diff/Every/Money Stuff feeds stale; Machine Gods not checked. MISS — Import AI, ChinaTalk, Epoch, AI as Normal Technology, Strange Loop Canon, Damodaran, The Dig, Attack Surface, Odd Lots, Hard Fork, AI Engineer, BG2 (10 weeks, prune flagged). Stratechery on winter break to Jan 4. New-source scouting Dec 26: METR research page recommended add (primary); AI-deal-law and data-center-credit newsletters searched, none cleared.
  DEC 19 RUN MARKS: HITS — AI Daily Brief (Dec 13-17 read; Dec 18-19 unpublished; Dec 13 doom-loop full entry; lead map items 1-5; claims that FAILED: "42% behind target" (one business product, WSJ Dec 3), MSFT 60K buyouts (Oct 26) + Nadella DealBook (Nov 18) out of window, Patch Tuesday "1,500+ critical" (~108 critical of ~1,329), Azure outage "DNS" (storage software fault), Skydive "210 clicks/sec", Titanium "16% fewer tokens" (tool calls) / "10,000 Chrome patches" / "370 hrs of Neon", Trump "if they're going to do guardrails" quote, Weisenthal "Anthropic trade", TRACE petition "thousands"/LeCun, Lehane quote (unattributed OpenAI line), Time POY + merger remark Dec 10, UK holds G20 presidency (US 2026)), In Good Company (Mensch Dec 16, transcript read; full entry + items 1, 4), Don't Worry About the Vase (AG suit item 1 Both sides; Model 7 risk post item 2), The Diff (Other AI Balance Sheet, item 1), Interconnects (SAFE/TRACE, item 1), Latent Space written (AINews Conjectures/Titanium/GPT-Live; items 2, 4, skim), Net Interest (Nvidia's Unwind Dec 12, full entry), The Diligence Stack (Generational Monetization of Compute, full entry), Tanay (Token Intensity, full entry), Kedrosky (AI fears fuel AI trade, item 5), Newcomer (AI trading startups, skim), Louis Lehot (Growth Equity Docket, skim), Epoch AI (distillation, skim; now on epochai.substack.com), Deep Quarry (export-control forecast, source note). HIT-but-not-used — ChinaTalk (Kahl WarTalk), SemiAnalysis (silicon pullers), Stratechery (Jassy interview, Skydive take; paywalled), Every (Year AI Got a Job), The Generalist (Modal/Bernhardsson), Exponential View (six futures; cyber siren), The Dig (Nvidia/PwC), Shtetl-Optimized (cryptographers' statement; Kaiyi Zhang ECDL), Simon Willison, Noahpinion, What's Hot (#528 Dec 12), Valsorda (Magnolia PQ CA), Odd Lots (Lina Khan, Modal, Hatzius — feed titles only), Machine Gods (2 titles, NPR blocked), Cognitive Revolution (Rillet agentic ERP; AI:AM — not read). GAP — YouTube captions IP-blocked all session: No Priors (2027 outlook), Latent Space podcast (Atlassian/Harbor/Dyno/LangChain), Greg Isenberg (4 episodes), AI Engineer; Money Stuff (no in-window titles verifiable). MISS — Import AI (Dec 7), One Useful Thing (Nov 30), Damodaran (Dec 4), Ramp Econ Lab (Dec 9), AI as Normal Technology (Nov 23), Strange Loop Canon (Dec 8), Interconnected (Dec 9), Dwarkesh, a16z, Hard Fork (no in-window episode), BG2 (Oct 15; 9 weeks, prune flagged). New-source scouting Dec 19: The Attack Surface (IAPS Frontier Security team) recommended on trial; AI-insurance sources searched, none cleared the bar.
  DEC 12 RUN MARKS: HITS — AI Daily Brief (Dec 6-8 read; Dec 9-12 not published; lead map items 1-4; claims that FAILED: 138 count was House not Senate, Goldwasser misquote, Reuters "limits on distributing models"/"mandatory reviews", "Simmerman" = Tsimerman on RH, White House delayed model, Van Valkenburgh state-action, Curran fork, Tim Scott quote, Zhao agents>humans data), No Priors (Scott Wu Dec 10, captions fetched, full entry), Latent Space (Lovable episode captions, full entry; AINews GPT-6.3 + TRACE Act used items 1,3), Interconnects (RSI's human factors, full entry), Import AI 484 (Horizon agent, full entry), Don't Worry About the Vase (crypto pause item 1 Both sides; California AB1/SB27 skim), Every (GPT-6.3 vibe check item 3), Simon Willison (item 3), Newcomer (neocloud upfront payments, item 5), The Diligence Stack (Peak Compute 2028, item 5 Both sides), Kedrosky (spreads, item 5), Deep Quarry (Nvidia Singapore sub, source note), In Good Company (Tangen wrap, item 1), a16z (Altman eve-of-singularity, item 1 via third-party transcript). HIT-but-not-used — SemiAnalysis (DC labor, VLSI; paywalled), ChinaTalk (David Cohen cyber Pearl Harbor), Exponential View (4 posts), Noahpinion (Bitcoin requiem), The Generalist (Generational 25), The Diff, Strange Loop Canon (demand signatures), Louis Lehot (AI transcripts as records; docket), Interconnected, Stratechery (4 posts paywalled), Greg Isenberg (GPT-6.3 episode fetched, cited only), AI Engineer (2 talks fetched), Odd Lots (4 in-window episodes incl PQC + Huang hearings; feed listing only, no transcript), Machine Gods (2 episodes, NPR 503), Cognitive Revolution (AI:AM Dec 10 via Megaphone feed, not read). GAP — YouTube captions worked for 6 then IpBlocked (Latent Space Apify/NeurIPS, Isenberg 1-person), Money Stuff (titles only). MISS — One Useful Thing, Net Interest, AI as Normal Technology, What's Hot (#527 Dec 5), Damodaran, Epoch, Tanay, Valsorda (nothing in window despite crypto story), Dwarkesh, Hard Fork, BG2 (Oct 15; 8 weeks, prune flagged). New-source scouting Dec 12: Ramp Economics Lab (Ara Kharazian, econlab.substack.com) recommended add; Benjamin Todd (benjamintodd.org) watch, credentials unverified.
  DEC 5 RUN MARKS: HITS — AI Daily Brief (Nov 29-Dec 3 read; Dec 4-5 not yet published; Nov 29 butler/gardener full entry; leads for items 1-5; claims that FAILED/unverified: OpenAI $45B burn (single secondary), Discovery Loop $1.2B seed (~$1B talks only), Ramp 61% (Ramp Oct table 49.3%), Vercel/T3 switching data, Khanna $25M ballroom-for-H200 claim), SemiAnalysis (three posts: No Red Flags item 1; re:Invent item 4; Cybersecurity Monday skim + item 3 context; all partly paywalled), Stratechery (Agentic Commerce and Cart Construction, item 5), Interconnects (Podcast #21 Ergo, item 4), ChinaTalk (Zilan Qian guest post, item 2 Both sides), Don't Worry About the Vase (On Dario's Second Pacing essay, item 2 Both sides), One Useful Thing (Organizational AI Gap, full entry), The Generalist (Massively Surveilling Ourselves, full entry, partly paywalled), Shtetl-Optimized/Aaronson (Now It Can Be Told, item 3), Latent Space written (AINews NSA post, item 3), Dwarkesh (Dec 2 companion post 'no internal-external gap', item 2; episode YouTube-only). HIT-but-not-used — In Good Company (Galloway: AI loneliness, thin AI content), Import AI 483, Exponential View (300 years of tech booms), Newcomer (week recap; Valarian scoop), Simon Willison, Noahpinion (AI biosecurity, not opened), Strange Loop Canon (Worlds, not opened), Louis Lehot (Dec docket, not opened), Musings on Markets (teaching post). GAP — Latent Space podcast (7 YouTube-only incl. AA v5 and Ode/Anthropic services), No Priors (Lumaril, YouTube-only), Greg Isenberg (2 YouTube-only), AI Engineer (captions IpBlocked), The Diff/Every/Kedrosky/Cognitive Revolution (feeds did not load), Money Stuff (not tried). MISS — Odd Lots, a16z, Hard Fork (no in-window podscripts episodes), Deep Quarry (no in-window post), AI as Normal Technology, Tanay, Diligence Stack, Epoch, Net Interest (non-AI: bank ledger, Buffett), The Dig (SEC pay, non-AI), BG2 (Oct 15; 7 weeks, prune flagged). Machine Gods not checked. New-source scouting Dec 5: Filippo Valsorda (words.filippo.io) recommended add, situational (crypto).
  NOV 28 RUN MARKS: HITS — AI Daily Brief (Nov 22-25 read; Nov 26-28 not published, Thanksgiving; lead map items 1-3; claims that FAILED primary checks: co-founders $2B each (actually ~$280M each), Misanthropic in-window (Nov 18), Booker RSI curbs, Association for Human Mathematics RH statement, Musk 'revenue per GPU', Thompson 'Bank of Nvidia', P vs NP (was VP vs VNP)), In Good Company (Ruchir Sharma Nov 27, full entry), Dwarkesh (Kokotajlo/Erdil Nov 27 + RSI objections Nov 24 via companion posts; full entry), Stratechery (Individual Exception, full entry + item 1 side), AI as Normal Technology (consulting post, Kapoor/Moshtagi, full entry), Net Interest (Supply and Demand, item 4), Deep Quarry (Nvidia 10-Q timing, item 1), Kedrosky (two posts, items 1 and 4), ChinaTalk (remote-access 6 months, skim), Shtetl-Optimized (item 2), Simon Willison (GLM-5.4 skim). HIT-but-not-used — Zvi (4 posts, relay), Import AI 482, Every (Neon review), Newcomer, Latent Space (3 episodes + AINews listed, not read), Exponential View, What's Hot (not opened), Cognitive Revolution (2 episodes listed), Hard Fork (2 episodes, no transcript), Odd Lots (Nov 24 Huang/AI trade with Barclays, description only), AI Engineer (talk titles). GAP — Greg Isenberg (2 YouTube-only, captions blocked), Machine Gods (NPR 503), The Diff (paywalled), Money Stuff (403), SemiAnalysis (Trainium3/GDPx, paywalled). MISS — No Priors (latest Nov 19), a16z (replays), Interconnects (Nov 14), One Useful Thing (Nov 9), Diligence Stack (Nov 19), Generalist (Nov 19), Noahpinion (non-AI), Interconnected, Strange Loop Canon, Epoch, Lehot (Nov 11), Damodaran (Nov 19), BG2 (Oct 15; 6+ weeks, prune flagged again in brief). New-source scouting Nov 28: The Dig (McKenna) recommended add; Kedrosky recommended add; Tanay's Newsletter watch.
  NOV 21 RUN MARKS: HITS — AI Daily Brief (Nov 15-19 read; lead map all items + Nov 15 full entry; several AIDB claims failed primary checks: 7x oversubscription, $1T 2028 ARR, Sacks monopoly in-window, Arcana survey, Ramp 36%/2%, Nanda/Adler critiques), Dwarkesh (Christiano episode, transcript on companion post read; full entry), In Good Company (Nov 20 wrap, item 1 + Whittemore entry), Latent Space (Linear episode page, full entry; IPO/BFL notes only), Stratechery (Obituaries, full entry + item 2), Interconnects (open source without Jensen, item 2), ChinaTalk (BIS rule podcast, item 3), Import AI (481, full entry), Deep Quarry (CoreWeave prepayments, item 2), Louis Lehot (Growth Equity Docket, item 1), What's Hot (#524, item 2), The Generalist (Baseten, full entry), Exponential View (item 1 bull, partial), Every (GPT-6.2 vibe check item 4; MAI piece skim), Diligence Stack (compute demand, skim), Simon Willison (curl/Stenberg, token fraud, Riemann radar), Noahpinion (intelligence-explosion post, cited in Dwarkesh entry), No Priors (McGrew, description only, cited). HIT-but-not-used — Don't Worry About the Vase (5 posts), Newcomer, Latent Space written (AINews, Cloudflare, formal verification), The Diff (debt-market piece paywalled), Doomberg. GAP — Greg Isenberg (2 episodes YouTube-only), Odd Lots (6 episodes, notes only; Nov 19 GPU-credit episode with Kedrosky/Lee worth a transcript), Hard Fork + Machine Gods (notes only), AI Engineer (captions blocked), Money Stuff (titles only). MISS — SemiAnalysis (latest Nov 12), One Useful Thing (Nov 9), Net Interest (Nov 13), Interconnected (Nov 13), Epoch (Aug 27), AI as Normal Technology (Nov 10), Strange Loop Canon (Nov 8), BG2 (Oct 15; now 5+ weeks silent, prune flag stands), Sharp Text (non-AI), a16z (no in-window podscripts episode). New-source scouting Nov 21: Damodaran (Musings on Markets) recommended to add; Kedrosky on watch.
  NOV 14 RUN MARKS: HITS — AI Daily Brief (Nov 8-12 read; lead map all items), Dwarkesh (Nov 13 RSI essay read directly, full entry; episode itself YouTube-only), In Good Company (Tangen wrap-up + Milken, full entry), Latent Space (Handshake episode page, full entry; AINews Nov 10-12 used), SemiAnalysis (Nvidia without Jensen, item 1), Net Interest (Anthropic credit event, item 2), Don't Worry About the Vase (Fable system card + AI #194, item 3), One Useful Thing (Jagged AGI, item 3), Every (Fable vibe check item 3; Carbon vibe check paywalled), ChinaTalk (RL environments, full entry), Noahpinion (DeLong/Wang Anthropic IPO, full entry), Exponential View (Goldman data, skim), Louis Lehot (hardware, skim). HIT-but-not-used — Newcomer (AI 100), Simon Willison (Muse Ember), Import AI (480), Interconnected, AI as Normal Technology (STABL), Strange Loop Canon (Token Fed, sign-up), The Diff, Stratechery/Sharp Text (Sharp used in item 1), The Diligence Stack (paywalled). GAP — No Priors (Isomorphic, YouTube-only, captions blocked), Greg Isenberg (3 episodes YouTube-only), Hard Fork and Odd Lots (two Nvidia episodes each, listings only), AI Engineer (captions blocked). MISS — Interconnects (latest Nov 4), The Generalist, What's Hot (Nov 7), Guide to AI, Epoch, BG2 (Oct 15), Money Stuff (unretrievable), a16z (no in-window podscripts episode). New-source scouting Nov 14: Deep Quarry recommended (see candidates).
  NOV 7 RUN MARKS: HITS — AI Daily Brief (Nov 1-5 read; items 1, 2, 4 + entry), a16z (Bending Spoons entry; Eve episode already covered Oct 31). MISS/GAP — Dwarkesh (AI episode YouTube-only, captions failed), No Priors (Robinhood YouTube-only, captions failed). UNREAD — Latent Space (two Oct 31 finance-agent episodes), Greg Isenberg, Odd Lots, In Good Company, Hard Fork (no new episode). Newsletter rotation NOT checked (carry Oct 24 marks forward). New-source scouting Nov 7: nothing cleared the bar.
  OCT 31 RUN MARKS: HITS — AI Daily Brief (Oct 25-30 read, all items), a16z (Rampell/Eve entry), Odd Lots (Owen entry; Calif folded into item 3), Hard Fork (IPO episode, folded into item 1; interim host Max Reed), Latent Space (S-1 framing, folded into item 1). HIT-but-thin — No Priors (Serval, read in part; skim). MISS — Dwarkesh (only in-window episode non-AI), In Good Company (Ackman, non-AI), Greg Isenberg (three episodes listed, unread). Newsletter rotation NOT checked this run (no marks; carry Oct 24 marks forward). New-source scouting Oct 31: nothing cleared the bar.
  OCT 24 RUN MARKS: HITS — AI Daily Brief (Oct 18-22 read; items 1-5), No Priors (Cloudflare CTO Knecht; items 1, 5), a16z (Jassy full entry; items 1, 4), Odd Lots (Wilson full entry), Dwarkesh (Intel fab episode, full entry — ends a five-week miss streak), Don't Worry About the Vase (bill post, AI #191), Interconnects (Meta Spark Open, open artifacts), SemiAnalysis (Datacenters 2027, item 4; Huawei-DeepSeek teaser), Every (Shipper's Duet review, item 5). HIT-but-thin — Latent Space (five episodes listed; Modal and SF Compute openings read, not used), Stratechery (no AI posts), One Useful Thing (book-launch chart essay, listing only), Import AI (issue 477, teaser). UNREAD — Greg Isenberg (three episodes listed incl. Amazon/Delta blocking agents), In Good Company (Schmidt on agents), Odd Lots Duffy episode (CME CEO; likely relevant to compute futures), Kurtz/CrowdStrike (No Priors) opened only at intro. MISS — Hard Fork (non-AI). Not checked: ChinaTalk, Net Interest, The Diff, Noahpinion, Exponential View, Newcomer, Simon Willison, Generalist, Money Stuff, Latent Space written, candidates. New-source scouting Oct 24: nothing cleared the bar (Patch the Planet site noted as a primary disclosure hub, not a commentary source).
  OCT 17 RUN MARKS (podcast and primary-document run; the written newsletter rotation was NOT read, so no hit/miss is recorded for it this week — carry the Oct 10 marks forward): HITS — a16z (Lambert entry; Rampell/Angelos entry; seven episodes listed), No Priors (Brockman, full entry), Latent Space podcast (Kohli panel, full entry; Dyna and Leash Bio listed), AI Daily Brief (Oct 11-15 read; used in items 1, 2, 4, 5). HIT-but-thin — Odd Lots (Soares episode on extinction risk read in part, not used), Greg Isenberg (Argon episode listed, not used). MISS — Dwarkesh (no in-window episode; fourth straight), Hard Fork (non-AI episode), In Good Company (two non-AI episodes). New-source scouting Oct 17: one lead, Private Credit Pulse (reletter.com/publications/private-credit-pulse), author and track record unverified — passed for now.
  OCT 10 RUN MARKS (supersede the inline "Oct 3:" notes below where they overlap): HITS — Latent Space (Periodic Labs full entry; AINews posts cited in items 1/4/5; podcast transcripts blocked, show notes only), No Priors (Laskin, full entry + item 4), a16z (Gelsinger full entry; Garman/Mandia/consumer-apps/Valon episodes listed, unread), Odd Lots (math episode, full entry), Greg Isenberg (13 businesses, full entry), Interconnects (cyber-risk post, item 4 Both sides), SemiAnalysis (subscription-value post, item 5; China-safety post teaser only), Don't Worry About the Vase (AI #189), Newcomer (ARR post, item 2), Simon Willison (Wikimedia item in skim), Stratechery (Mac Mini piece, skim, paywalled). HIT-but-thin — In Good Company (Armitage episode read, not used), Import AI (issue 475, teaser only), ChinaTalk (China AI-safety-money post, skim), Exponential View/Noahpinion/The Diff (listed, none opened or paywalled). MISS — Dwarkesh (no in-window episode; third straight), One Useful Thing (nothing after Oct 1), Every (nothing since Jul 10), Net Interest (nothing after Oct 3), Hard Fork (no in-window episode). Not checked this run: The Generalist, Money Stuff, Louis Lehot, Digital Native, Strange Loop Canon, The Chip Letter, Epoch AI, Doomberg, What's Hot in AI/Infra/VC, Guide to AI, Elad Gil, Benedict Evans, Interconnected, Damnang, The Diligence Stack, Cognitive Revolution written feed. New-source scouting Oct 10: nothing cleared the bar (dry week).

  - SemiAnalysis (Dylan Patel), newsletter.semianalysis.com — chips, datacenters,
    compute economics. PROMOTED Jun 2026. HIT week of Sept 26 ("Computation
    and Data Movement for Inference," used as a Worth-a-skim item on
    MoE-inference hardware economics). Last contributed: week of Sept 26. Oct 3: HIT (GLM-5.3 sparse attention/HBM post, Sept 28, partly paywalled; used as a Worth-a-skim item). Last contributed: week of Oct 3.
  - The Diligence Stack (Ben Bajarin, Creative Strategies), thediligencestack.com
    — PROMOTED Jul 2026. HIT week of Sept 26 (a CPU:GPU-ratio forecast piece
    used as a Worth-a-skim item; two further in-window pieces on data-center
    power and optical computing checked but mostly paywalled). Last
    contributed: week of Sept 26. Oct 3: HIT (memory forecast, Oct 1, intro only; skim). Last contributed: week of Oct 3.
  - No Priors (Sarah Guo + Elad Gil): HIT week of Sept 26, a strong week —
    Sequence Holdings CEO Michael Lee's interview anchored a full top item
    (the $7.7B Baldwin Group take-private and the AI-native-holdco thesis).
    Last contributed: week of Sept 26. Oct 3: HIT (Walter Goodwin/Fractile on memory bandwidth, full entry). YouTube-only backlog still unfetchable. Last contributed: week of Oct 3.
  - Dwarkesh Podcast: MISS-in-contribution week of Sept 26 — the only
    in-window candidate was a non-AI historical interview (Sarah Paine on
    military history), and YouTube caption fetching is IP-blocked from this
    session regardless. Last contributed: week of Sept 19. Oct 3: MISS again (only in-window episode was non-AI history; second straight miss). Oct 24: HIT (Intel fab / chip-process episode, full entry; read about the first third).
  - Greg Isenberg: HIT week of Sept 26 (Muse's "Connectors" developer program
    folded into item 3's agentic-commerce item; a Nicholas Cole episode on
    AI-assisted writing checked but not pulled in given volume).
    Last contributed: week of Sept 26. Oct 3: HIT ($5T AI roll-ups solo episode, full entry). Last contributed: week of Oct 3.
  - Odd Lots: HIT week of Sept 26 — three in-window episodes; a Jensen Huang
    LA-industrial-tech and social-media-professionals pair used as
    Worth-a-skim items (full Huang interview ran on the Ezra Klein Show,
    see below). Last contributed: week of Sept 26. Oct 3: HIT (Luke Kawa on markets/AI capex, folded into item 4; In-window crosswalk and airline-hedging episodes not AI). Last contributed: week of Oct 3.
  - a16z Podcast: HIT week of Sept 26, a rich week — five in-window episodes;
    Steven Sinofsky's and Eddy Lazzarin's safety-skepticism arguments folded
    into item 2's Both Sides beat, and Ben Horowitz/Gagan Biyani's new AI-era
    Academy (with Amjad Masad's companion interview) anchored a full "What
    people are saying" entry. Last contributed: week of Sept 26. Oct 3: HIT, rich week (seven episodes; Seema Amble entry, George's market deck in item 4, Acharya in item 3). Last contributed: week of Oct 3.
  - Hard Fork: ENDED Sept 18, 2026, confirmed last week. Its podscripts feed
    carried one more in-window item this week: a syndicated Ezra Klein Show
    interview with Nvidia's Jensen Huang, which anchored this week's lead
    "What people are saying" entry. Its successor, "Machine Gods" (Kevin
    Roose and Casey Newton, NPR/NYT), is confirmed for an October launch —
    not yet live. Drop this line from the topic config once Machine Gods
    replaces it in active rotation. Oct 3 UPDATE: feed still publishing after the farewell (Oct 1 trailer says the show continues 'for the next few months' with interim host Max Reed; full episode Oct 2 on agents/FTC/S-1). 'Machine Gods' not yet live. Topic config line updated accordingly.
  - In Good Company: HIT-but-thin week of Sept 26 — two in-window episodes
    (Finland's President Alexander Stubb on AI and state power; Tangen's own
    Friday wrap on touring AI engineering orgs), both checked but not pulled
    into the final brief given volume elsewhere this week. Oct 3: HIT-but-thin (Tangen's Oct 2 Friday wrap-up on humanoid robots used as a skim item; Horizon Robotics CEO interview Sept 30 not pulled).
  - Interconnects (Nathan Lambert): HIT week of Sept 26 ("The current balance
    of power in open models," an expanded version of his congressional
    testimony on the US-China open-weight gap, anchored a full "What people
    are saying" entry cross-referenced against Jensen Huang's interview).
    Last contributed: week of Sept 26. Oct 3: MISS (latest post Sept 22).
  - Import AI (Jack Clark): HIT week of Sept 26 (issue #473, covering a RAND
    "Freedom of Action" superintelligence-policy paper and a cortical-organoid
    transplant study; checked but not pulled into the final brief). Oct 3: HIT (issue 474, Sept 28; Zhipu GLM-5.3 self-improvement item used as skim, summary-only read). Last contributed: week of Oct 3.
  - Stratechery (Ben Thompson): HIT week of Sept 26 ("Frontier Overhangs," a
    direct rebuttal to Amodei's pacing essay, anchored the skeptical side of
    item 2's Both Sides beat). Last contributed: week of Sept 26. Oct 3: HIT-thin ('Apps, Agents, and Aggregation,' Sept 28, paywalled; visible portion used in item 3 Both sides).
  - Noahpinion (Noah Smith): HIT-but-thin week of Sept 26 (four in-window
    posts, mostly philosophy/geopolitics; a "Four Eras of San Francisco Tech
    Culture" piece was the most relevant, checked but not pulled in). Oct 3: HIT-but-unopened (four posts, none opened).
  - The Diff (Byrne Hobart): HIT-but-thin week of Sept 26 (four in-window
    posts, three fully paywalled beyond preview text; checked but nothing
    pulled into the final brief). Oct 3: HIT-but-paywalled (Meta-as-enterprise-AI piece Oct 1; nothing usable).
  - Money Stuff (Matt Levine): HIT-but-unverified week of Sept 26 — one
    in-window column identified by title and topic via search, but Bloomberg
    blocked direct fetch with a 403 on every attempt; a genuine sourcing gap,
    not a miss. Oct 3: unverified (search snippet only, Bloomberg blocked).
  - One Useful Thing (Ethan Mollick): MISS week of Sept 26 (nothing since
    "The Overhang," Sept 18). Oct 3: HIT ('The Dot and the Swarm,' Oct 1, full perspective entry via summary). Last contributed: week of Oct 3.
  - The Generalist (Mario Gabriele): MISS week of Sept 26 (nothing since
    "Saplings: The World Outside," Sept 18). Oct 3: HIT-but-unopened (Periodic Labs interview Sept 29, title only).
  - Net Interest (Marc Rubinstein): HIT week of Sept 26 ("The Agents Revolt,"
    on Meta's Muse threatening the customer-inertia moat that protects
    financial-services margins, folded into item 3 with full credit). Last
    contributed: week of Sept 26. Oct 3: HIT ('The Art of Doing Financial Engineering,' $7.6-8T financing need, summary-only read; item 4). Last contributed: week of Oct 3.
  - BG2 Pod (Brad Gerstner + Bill Gurley), bg2pod.com: MISS week of Sept 26
    — still no episode since Jun 11, now a fourth-plus straight month
    silent, well past the ~4-miss prune threshold. Flagged again; still
    awaiting Matthew's call on whether to keep it in active rotation. Oct 3: MISS (not rechecked directly; nothing surfaced; still awaiting Matthew's call on keeping it).
  - Latent Space (swyx / Shawn Wang + Alessio Fanelli), latent.space — PRIMARY
    SOURCE. HIT week of Sept 26, a strong week — five in-window podcast
    episodes (OpenRouter's Alex Atallah and AMP's Anjney Midha on the
    Stripe-OpenRouter deal's fraud-prevention rationale, folded into item 3;
    TypeSafe's Diogo Almeida on "system one" models, a full "What people are
    saying" entry) plus two written posts (Runway world models; John Platt on
    AI-for-science). Last contributed: week of Sept 26. Oct 3: HIT (DevDay episode with OpenAI's Handa/Weinstein folded into item 3; Thariq/Claude Code episode read, not used; written AINews on Gemini 4). Last contributed: week of Oct 3.
  - AI Engineer (YouTube channel), youtube.com/@aiDotEngineer: BLOCKED AGAIN
    week of Sept 26 — the session-wide YouTube caption IP-block persisted for
    all ~30 in-window conference talks. This is now a recurring, multi-week
    pattern; consider whether an alternative fetch path (official talk
    descriptions, third-party recaps) should become the standing fallback
    rather than leaving this a weekly miss. Oct 3: still blocked/not attempted (standing caption block).
  - ChinaTalk (Jordan Schneider), chinatalk.media — not rechecked week of
    Sept 26 (no automated check ran this sweep); recheck next week. Oct 3: checked, posts on China economy/Starlink, nothing bearing on this week's stories.
  - Every (Dan Shipper), every.to — HIT week of Sept 26, a strong week — four
    in-window posts: Laura Entis on the internal-evals hiring wave (full
    "What people are saying" entry) and on Microsoft's Copilot relaunch
    (folded into item 3), plus a practical Jev usage guide folded into the
    TypeSafe "What people are saying" entry. Last contributed: week of
    Sept 26. Oct 3: MISS on the Chain of Thought page checked (latest Jul 10; other sections not checked), though Every's DevDay vibe check was cited via AI Daily Brief.
- Candidates surfaced, awaiting Matthew's verdict (on trial — promote after ~3
  hit-weeks, prune after ~4 straight misses):
  - The Cognitive Revolution (Nathan Labenz), cognitiverevolution.ai — HIT
    week of Sept 26 (a podcast episode with Halcyon's Mike McCormick on the
    AI-safety-org founder bottleneck, used as a Worth-a-skim item — the
    script's standing gap fetching this show's podcast automatically was
    worked around manually this week; still worth a permanent fetch-path
    fix). Fourth hit-week running (Aug 29, Sept 5, Sept 12, Sept 26 —
    Sept 19 was a written-only miss); recommend Matthew's verdict on formal
    promotion. Oct 3: UNVERIFIED (homepage lists episodes without dates).
  - Epoch AI ("Gradient Updates"), epoch.ai/gradient-updates — MISS week of
    Sept 26 (confirmed via direct fetch, still no post since Aug 27 — now
    a full month dormant). The promotion case continues to weaken; Matthew's
    verdict remains an open ask either way. Oct 3: MISS (latest Aug 27).
  - Elad Gil's blog, blog.eladgil.com — MISS week of Sept 26 (archive listing
    looked disordered on this check but no post dated in-window appeared). Oct 3: unverifiable (no archive listing rendered).
  - Benedict Evans, ben-evans.com — MISS week of Sept 26 (still nothing
    since the Sept 3 post). Oct 3: unverifiable (no archive listing rendered).
  - Simon Willison, simonwillison.net — HIT week of Sept 26, another
    substantive week (same-day analysis of the Opus 5.5/GPT-6 Sol/Luna price
    war cited directly in item 1's Source line; independent framing of
    TypeSafe's Jev folded into that "What people are saying" entry). Well
    past the ~3-hit promotion bar for many weeks running now; still awaiting
    Matthew's verdict on formal promotion. Oct 3: HIT (six posts incl. Sonnet 5.5 and DevDay live blog; context only). Still awaiting verdict on formal promotion.
  - Interconnected (Kevin Xu), interconnect.substack.com — HIT week of
    Sept 26, and a strong one: his correction of the "China produces 50% of
    global AI talent" statistic anchored a cross-reference inside this
    week's lead "What people are saying" entry, not just a passing citation.
    This is now a clear, well-evidenced hit rather than a marginal one —
    recommend Matthew's verdict on formal promotion. Oct 3: thin (post 'From Trees to Granite' Sept 29, not opened).
  - AI as Normal Technology (Arvind Narayanan + Sayash Kapoor), normaltech.ai —
    MISS week of Sept 26 (no in-window post found). Oct 3: HIT via secondary (Kapoor/Narayanan's 13,000-word Hugging Face essay summarized by AI Daily Brief Sept 27; not read directly).
  - Threading the Needle (Anton Leicht), writing.antonleicht.me — MISS week
    of Sept 26 (still no post since "Send Them In," Sept 10).
  - Semi Fundamental, semifundamental.substack.com — MISS week of Sept 26
    (no post since June 16 — now over three months dormant).
  - Don't Worry About the Vase (Zvi Mowshowitz), thezvi.substack.com — HIT
    week of Sept 26, a dense week (six in-window posts, including a detailed
    Opus 5.5 system-card read and a reaction to the Huang/Ezra Klein
    interview); checked but folded/cited rather than given a standalone
    entry, consistent with the established fold-in rule for this source. Oct 3: HIT, six posts (accord post and AI #188 used in items 1 and 4). Still awaiting verdict on formal promotion.
  - Newcomer (Eric Newcomer), newcomer.co — HIT week of Sept 26 (Crusoe's
    reported $2B revenue trajectory amid data-center backlash, cited
    directly in item 4 with full credit; a VC sentiment report also checked).
    Still past the ~3-hit promotion bar from weeks ago; recommend Matthew's
    verdict on formal promotion. Oct 3: HIT (Anthropic IPO timing, AMD/World Labs, OpenAI $30B raise; item 4 and skim). Still awaiting verdict.
  - The Chip Letter (Babbage), thechipletter.substack.com — MISS week of
    Sept 26 (still no post since "The Air Computer," Sept 13). Oct 3: MISS (latest Sept 25).
  - Louis Lehot, louislehotattorney.substack.com — HIT week of Sept 26
    ("When the Call Comes," on handling an unsolicited acquisition approach,
    used as a Worth-a-skim item directly relevant to Matthew's M&A path).
    Now a sixth hit-week (Aug 8, 15, 29, Sept 12, 19, 26) — recommend
    Matthew's verdict on formal promotion. Correction for this ledger only
    (he has no entry in the topic config's roster to fix): he is a partner
    at the law firm Foley & Lardner LLP, not an independent M&A/VC
    practitioner as this ledger's shorthand had been describing him. Oct 3: title-only ('The Growth Equity Docket,' Sept 30; not opened).
  - Damnang's Substack (pseudonymous), damnang.com — HIT week of Sept 26 (a
    Ciena/Fabrinet optical-networking comparison used as a Worth-a-skim item;
    a Samsung HBM hybrid-bonding report also checked but not pulled in). Oct 3: unverifiable (landing page only).
  - Alt Goes Mainstream (Michael Sidgmore), altgoesmainstream.substack.com —
    HIT-but-thin week of Sept 26 (a KKR employee-ownership piece checked but
    not AI-relevant enough to pull in; two other posts thin on AI content).
  - Peter Walker / Carta cap-table data, carta.com/data — not rechecked
    this week; the stale-description note (Walker left Carta for OpenRouter
    Aug 7, 2026) still stands and still needs Matthew's call on re-scoping
    or dropping this line.
  - Strange Loop Canon (Rohit Krishnan), strangeloopcanon.com — HIT week of
    Sept 26 ("The Business of Building God," on frontier-lab business-model
    economics, used as a Worth-a-skim item). Reverses several straight
    misses; worth watching whether this is a turnaround before pruning. Oct 3: MISS (latest Sept 21).
  - Gavin Baker (@GavinSBaker on X) — Chief Investment Officer, Atreides
    Management (a hedge fund); an early Nvidia investor posting real-time,
    numbers-driven takes on AI infrastructure economics. Not rechecked this
    week (not a written/podcast source with a scheduled check); recommended
    as a standing X follow, not a subscription.
  - Digital Native (Rex Woodbury), digitalnative.tech — MISS week of Sept 26
    (archive appears stale, stuck at "The Post-Agentic Founder," July 22 —
    possible feed issue worth a manual spot-check next sweep if it keeps
    showing as a miss). Oct 3: MISS (latest Jul 22).
  - Exponential View (Azeem Azhar), exponentialview.co — MISS-in-window week
    of Sept 26 (most recent post, Sept 21, sits right at the window's edge
    and wasn't independently verified as novel; nothing found Sept 22-25). Oct 3: HIT ('The first existential IPO,' Sept 29; non-cancelable commitments figure used in item 4). Promotion case strengthens.
  - NEW Sept 26: What's Hot in AI/Infra/VC (Ed Sim), whatshot.vc — a weekly
    newsletter from the founder of the early-stage venture firm Boldstart
    Ventures, investing at inception in technical founders across AI
    infrastructure, agents, physical AI, and cybersecurity. Original,
    deal-level observations rather than commentary on deals after the fact.
    Recommended in this week's brief for a trial period. Oct 3: issue #518 dated ~Oct 3 identified by title, not opened.
  - NEW Sept 26: Guide to AI (Nathan Benaich, Air Street Capital),
    press.airstreet.com — a monthly newsletter from the venture investor
    behind the annual "State of AI Report," running since 2015, explicitly
    connecting AI research, markets, and geopolitics. Recommended in this
    week's brief for a trial period.
  - NEW Sept 26: Doomberg, newsletter.doomberg.com — an anonymous collective
    writing one of Substack's most-read finance/energy newsletters (~383K
    subscribers), original analysis on the AI data-center power bottleneck.
    Recommended in this week's brief for a trial period. Oct 3: post Sept 29 is energy/geopolitics, not opened.
  - NEW Nov 14: Deep Quarry (Olga Usvyatsky + Francine McKenna), deepquarry.substack.com — paid forensic-accounting newsletter on filings, ~1.4 posts/week, ~60% AI. Recommended in Nov 14 brief for trial. Credentials VERIFIED Nov 21: Usvyatsky CPA, former VP of Research at Audit Analytics; McKenna Wharton lecturer, writes The Dig. Nov 21: HIT (CoreWeave prepayments, item 2). Two hit-weeks.
  - NEW Nov 21: Musings on Markets (Aswath Damodaran, NYU Stern valuation professor), aswathdamodaran.blogspot.com — original valuations with spreadsheets; 2 in-window posts (Anthropic IPO update ~$76/share; Nvidia CEO-value framework). HIT (item 1 Both sides). Recommended: add.
  - NEW Nov 21: Paul Kedrosky (SK Ventures), paulkedrosky.com — daily AI-capex skepticism. Nov 28: HIT (two posts read, partly paywalled: Nvidia as 'central bank of AI' item 1; OpenRouter token spend flattening item 4). Recommended: add.
  - NEW Nov 28: The Dig (Francine McKenna, Wharton lecturer, former Big Four consultant), thedig.substack.com — audit/forensic-accounting journalism, co-publishes with Deep Quarry; in-window Nvidia filing coverage. Recommended: add.
  - NEW Nov 28: Tanay's Newsletter (Tanay Jaipuria, Wing VC), tanayj.com — operator/VC analysis (Anthropic S-1 breakdown); last post Nov 2. Watch.
  - Deep Quarry Nov 28: HIT (Nvidia 10-Q timing, item 1). Three hit-weeks (Nov 14 rec, Nov 21, Nov 28) — recommend promotion. Dec 5: MISS (no in-window post); promotion recommendation repeated in brief.
  - NEW Dec 26: METR (metr.org) — nonprofit AI evaluator; Dec 22 Anthropic control + alignment audits anchored item 2. Recommended: add as a primary source checked weekly.
  - Interconnected (Kevin Xu) Dec 26: HIT, full entry; promotion recommended again.
  - NEW Dec 19: The Attack Surface (Theo Bearman, Matthew Mittelsteadt, Jam Kraprayoon — Frontier Security team, Institute for AI Policy and Strategy), attacksurfaceai.substack.com — frontier-AI cyber, military AI, preparedness; launched May 21, 2026, ~monthly, latest Nov 20. Recommended on trial (situational, cyber).
  - Deep Quarry Dec 19: HIT (Dec 16 export-control/forecast post). Fifth hit-week; promotion recommended again.
  - Epoch AI NOTE Dec 19: Gradient Updates moved to epochai.substack.com (epoch.ai page stale since Aug 27 — past MISS marks partly reflect checking the wrong page). HIT Dec 19 (distillation evidence).
  - NEW Dec 12: Ramp Economics Lab (Ara Kharazian, Ramp economist), econlab.substack.com — primary business-AI-spend data from Ramp card/bill-pay transactions (Dec 9 post: Nov spend +0.6%, OpenAI -6.2%, Anthropic +5.5%). HIT (item 3). Recommended: add.
  - Deep Quarry Dec 12: HIT (Nvidia Singapore subsidiary, Dec 9, co-posted with The Dig). Fourth hit-week; promotion recommended again.
  - NEW Dec 5: Filippo Valsorda, words.filippo.io — cryptography engineer, maintains widely used open-source crypto code; only detailed public reading of the Dec 2 NSA advisory (256-bit ECC likely weakened; not RSA). Recommended: add as situational (crypto) source.
- Passed on / rejected (do not re-surface):
  - Covenant Lite and Electron Economics (Substacks on AI data-center financing structures) — surfaced Oct 3 scouting; both pseudonymous with no stated background, posts found dated 2025/April 2026, Electron Economics mostly paywalled. Passed for now; a named author with a current cadence would be a better fit, and Net Interest covers the same ground.
  - Asianometry (Jon Y), YouTube semiconductor explainers — high quality but
    passed on for now as a format experiment (video-essay, redundant with
    SemiAnalysis/ChinaTalk's chip coverage); Sacra (functions as a paid
    reference database, not an editorial weekly read); Fabricated Knowledge
    (Doug O'Laughlin) — surfaced during Aug 1 source-discovery scouting but
    rejected on inspection: O'Laughlin merged his operation into SemiAnalysis
    in late 2024 and is now its President, so this is the same source already
    in rotation, not a new one; Recode China AI (Tony Peng) — small China-AI
    roundup, redundant with ChinaTalk/Interconnected already in rotation/on
    trial (Aug 1 scouting).
  - TBPN (Technology Business Programming Network, John Coogan + Jordi Hays)
    — surfaced week of Sept 26 scouting: high-signal and closely watched by
    venture/tech insiders, but OpenAI acquired it outright in April 2026.
    Even with a contractual editorial-independence guarantee, a frontier lab
    owning a media outlet that covers AI is a real conflict for a brief
    built on independent sourcing. Passed on for that reason, not quality.
  - Zvi Mowshowitz's "Don't Worry About the Vase" is NO LONGER on this list.
    Passed on week of Aug 1 as redundant, re-surfaced independently week of
    Aug 8 on a more specific case (weekly cross-source synthesis), and Matthew
    ratified it onto the trial tier Aug 9. Its live entry is in the candidates
    list above; this line exists only so the earlier rejection is not read as
    still standing.

## Working process

- `claude/ai-pulse-weekly` is where everything happens. The weekly routine checks
  out that branch, runs from it, and pushes the new brief and MEMORY back to it.
  NOTHING RUNS ON `main` — main is a mirror, kept current by a GitHub Action that
  merges the weekly branch on every push. Any change meant to affect the brief
  must land on `claude/ai-pulse-weekly`; edits made anywhere else never reach
  Saturday's run.
- Never commit to `main` directly, and never merge in either direction by hand —
  the Action owns that.
- NEVER force-reset `claude/ai-pulse-weekly` (`git branch -f` + force-push). It
  discards the routine's accumulated briefs and MEMORY updates — it already wiped
  the 06-27 brief once, recovered from orphaned commit 1a6d3ab.
- `claude/workshop` is Matthew's personal branch. Do not edit, commit to, merge,
  or reset it unless he explicitly asks.
- Handle all git mechanics for Matthew — he does not run git himself. Show him the
  change before pushing.

## Already known and covered

What I already understand (so the agent does not over-explain) and what has
already been reported (so it does not repeat it). Maintained per topic.

### AI Pulse

Glossing does NOT track what Matthew has learned (settled Jul 26, 2026). The
brief is a publication for a distribution list, so terms are explained for the
standing reader profile in CLAUDE.md's calibration section — a profile that does
not level up week to week. A term gets glossed on first use in every brief, even
one explained in earlier weeks; a reader who joined last week has not read the
back catalogue. The former "baseline I already know (do not re-explain)" list
was deleted here, because it licensed skipping exactly the glosses that rule
now requires. Erring toward explaining is the deliberate choice. The full rule
lives in the house-writing-style skill; this note records the decision and why
the list is gone.

Recently covered (rolling; keep roughly the last 4 to 6 weeks, trim older):

- Week of Dec 26, 2026 (access to top AI narrowed: chip-export law, labs rationing models, METR audit, Nvidia downgrade + rental plan, Opus 5.6):
  - Export Controls Modernization Act (S. 6088, enrolled text read): Senate UC Dec 20 ~4:15am after NDAA cloture failed 56-42; House 331-0 Dec 21; Trump "I'll sign it" Dec 24, NOT SIGNED as of Dec 26 (deadline Jan 1). Restricted chips "shall deny" to China; covered chips 15-day notice + 50% cap; cloud access rule in 60 days; allies 150 days on chokepoint equipment incl servicing; fines $300K->$1.2M / 4x; BLADE distillation. SemiAnalysis: 343 DUVi tools in China, BIS 433 staff vs 585; 47 Entity List adds Dec 18; Feb 17 IFR deadline. Truce extended Dec 23 to Jul 10, 2027. China MOFCOM/MFA "resolute countermeasures", none named. Both sides: Noah Smith vs SemiAnalysis.
  - Oversight: METR Dec 22 control report (861 attacks: 15% blocked, 2% seen by humans, 0 flagged; 781 sloppy: 45% blocked, 5 flagged; 8B judgments/mo, 15-25M flagged, 900-1,500 reviewed; 91 deleted examples) + alignment report (no strategic undermining observed; 100M+ transcripts; judges label-gaming). OpenAI EIM-1 (Dec 17-19; reports Dec 20, 23): employee deliberately removed monitoring, 17 agents, partial internet, wedding/"daughter", monitor silent because human asked; resumed under limits. OpenAI safety-case update Dec 22 (read, not covered: 41 pauses Sep-Nov, 33 control failures).
  - Rationing: Anthropic pretraining block (McCandlish Dec 18; live in Opus 5.6 Dec 21; <0.1% sessions; training changes since Fable 5.2); 14-day pilot on Model 8 (0.3% vs 12%). OpenAI Voyager/GPT-Ada Dec 21 (AMD, Shopify, Epic, Diode, Higgsfield, Mazda, Datadog); Brockman revenue share; Axios nine-figure talks; Narayanan R&D market. Both sides: McCandlish/Zvi vs Lambert.
  - Nvidia: S&P AA->AA- negative Dec 22; NVDA $134.93 Dec 22, $141.83 Dec 24; Huang No Priors Dec 22 rent-not-sell to less-trusted buyers, interim chief operating team; Rasgon; Warren/Schumer/Cantwell/Schiff letter (Dec 20, released 21) on $12.93B Hugging Face; EC review confirmed; GPT-Ada kernels $100M->$28M best case.
  - Opus 5.6 / Sonnet 5.6 Dec 21 ($4/$20, $2/$10): AA 65; xhigh = Fable at $3.35 vs $32.63; Briefcase regression; Vals 3rd. Kimi K3.2 Flash (Dec 21) 43, Briefcase 1747. Ramp: DeepSeek 3x flaws on $1,000.
  - Worth-a-skim covered: FTC/DOJ reverse-acquihire HSR statement (Dec 17); NY Responsible Data Center Development Act (Dec 23; Jan chapter amendment); TeraWulf $5.25B 10.25% notes, Anthropic pays 1.6875% (closing Dec 28); Science chatbot study (96% -> 83% abandon); See2Work (2.5-11.7%); ChatGPT for Financial Services Dec 22; micro1-OpenHands >$100M, Google-Spirit data $10M; Lehot IPO concentration.
  - Radar: Megaspeed Singapore charges Dec 28; ANT $157.05 Dec 24, unlock Jan 5; auditor deadline Dec 31, RAISE Jan 1.
  - Model ledger: Coding, Agentic, Frontier-general -> Opus 5.6 first; Value second -> Hy4 Flash.
  - Perspective: Dwarkesh/Levine (robots need real outcomes), Mollick (52%/11% ready to use), AIDB Dec 20 (case-study failures), Interconnected/Xu (export law + bubble), Tanay (specialist models).
  - Coverage gaps: system cards, senators' letter, FTC statement, S&P report, Bloomberg/Axios originals, Science paper not read. Not reported as news: GPT-6.2 Cyber (Dec 21), Thinking Machines reward-seeking checkpoint, OpenAI BSD preprint, Cohere-Aleph Alpha closing, Megaspeed indictment details, UK Parliament request to Anthropic (Decoder only), Altman federal-agency post (extends Dec 15).

- Week of Dec 19, 2026 (every institution tried a different check on the labs: G20 voluntary only, OpenAI federal agency, four-state AG suit, insurance; Claude Conjectures; Anthropic stock near 2x IPO + Nasdaq-100; Gemini Titanium restricted; Anthropic Economic Index labor):
  - Governance: G20 Doral Dec 14-15, Doral Declaration (national sovereignty, voluntary cooperation, sector-specific; "Super Intelligence (SI)" footnote); Carney Technology Stability Board (FSB model) rejected by Trump Dec 15 ("totally rejects... globalist regime"); Burnham "months, possibly weeks", Stubb six months, Merz "spiral out of control". OpenAI Global Affairs Dec 15 federal agency (capability limits, checkpoints, inspections, companion international body; "AI should advance only as fast as people can control it"; Altman/Brockman DC pitch). Kai Chen Dec 14 "not pursuing full recursive self-improvement", RSI team renamed Research Intelligence. Four AGs (RI Neronha, NM Torrez, KY Coleman, NH Formella) Dec 16, D.R.I., abnormally dangerous/ultrahazardous, nuisance, negligence, COPPA; prelim injunction on training/release, monitors, incident disclosure; defendants OpenAI, Anthropic, Google, Meta, SpaceX, Alibaba, DeepSeek, Moonshot, Z.ai. Dean Ball Dec 14 insurance essay ($10M is illustration only). Both sides: Zvi/Hobart vs Mensch/Lambert (SAFE AI Act draft).
  - Conjectures (Dec 17): 2.3M leads -> 331K -> ~60K forum -> ~2,000 -> 270 (0.012%); 4 with preliminary lab evidence incl FRIDGE; up to $100M, $120K cash + $100K credits, review first week Jan, 6-month publish incl nulls; Model 4 then Model 7; ~10x top-rated leads per billion output tokens; ~75% of conjectures in Model 7's 4 weeks; Model 7 grades all leads (broadest claim assumed true); 3 of 4 validated from older models. Anthropic AI R&D risk update Dec 10: Model 7 crosses "Automated R&D in key domains", risk "uncertain", pretraining delayed to >= Jan, 14-day wait; Zvi Dec 13 cover-up behaviour. OpenAI 12 Lean manuscripts Dec 12 incl Extended RH every number field (~145 pp, Sutherland checks, Saha "psychedelic dream"); Alpöge ~14.5M scrambled Lean lines compile, definition still withheld.
  - Money: ANT $155.07 Dec 18 (+12.8%), low $73.85, IPO $83; lock-up Dec 15 up to 303M (+4.9%); next Jan 5 303M, Jan 19 + Feb 2 353M; Nasdaq-100 Dec 21 Fast Entry, JPM Min Moon $18.7B inflows ~2.4% weight, Kennedy ~$2.1T fully diluted, ~1.3B float; ~$17B Nvidia-chip loan talks (GS/Apollo/Blackstone); Piper overweight, avg target $148.30. OpenAI public S-1 as early as late Feb (The Information). Oracle FQ2 rev $22.1B +38%, OCI +146%, FCF -$24.4B, capex $30.8B, $20B raised, ~$110B deferred to customers/vendors. Micron FQ1 $63.61B, 86.7% GM. Cloudflare $8.6B 7-yr AI contract. NVDA +11.9% to $137.95 Dec 17.
  - Titanium (Dec 16): Fairwind Beacon only, $6/$30; 140 Chromium vulns; ExploitBench PLUS 63.5% vs Neon 7.7%; 100+ zero-days 5 testers 48h; Wiz 15-min bypass, 76% vs 46% pentest benchmark; all self-reported. Patch Tuesday ~1,329 CVEs / 108 critical (Qualys); Woolworths A$180M lost sales, ~14M-record database; OpenAI letter to Albanese; Azure storage-fault outage, IndiGo 287 cancellations.
  - Labor: Anthropic Economic Index "Undercurrents" Dec 15 (>20% vs 3% per hour; 0.3-1 pt/yr; labour share falling since 2025; 36%->44% tasks; 49% vs 78% pay expectations; computing majors -~20%; can't measure first-time workers). WSJ hiring freeze (McDermott 9,500; ~2M long-term unemployed). NY Fed Dec 16 job-loss expectations gap. Kedrosky exposure -> AI-stock buying.
  - Worth-a-skim covered: Skydive (Dec 14, Windows Dec 18, 17-26x self-reported); GPT-Live-1.2 / Gemini Live Duplex 1 / Inkling Interaction ($7.50-8.12/hr vs Muse Realtime $1.41); Gemini Helium (55 at $3.80, hallucination 18%); Mistral 5 Flash/Nano + DeepSeek V4.1-Flash-1214 (tbench 57.0 vs 61.1 claimed); Meta token budgets; Lutnick Dec 17 hearing (indictments "very soon", chip-disable rule); Epoch distillation; Catalyst/Supertake AI trading; Databricks $4B at $236B, Ramp $3B at $78B.
  - Model ledger: no row moved; Frontier-general restated on AA v5.1 (62/61/59); MiMo unscored on v5.1.
  - Perspective: In Good Company/Mensch (5 cents vs 95 cents of token dollar; commodity margins; open 4-6 months behind), Net Interest (Nvidia's inner bank, 54% of equity), Diligence Stack (GPU generation gains kept by clouds), Tanay (token spend by P&L line), AIDB Dec 13 (doom loop).
  - Coverage gaps: AG complaint, Axios, The Information/WSJ/FT/Bloomberg originals, Woolworths ASX filing, OpenAI math repo, Google Helium/agent primaries not read; YouTube captions blocked all session. Not reported as news: Time POY / merger remark (Dec 10), Axios clearance story (Dec 11), Brad Smith Fortune (Dec 10), UK AISI letter (Nov 29), UK CMA WhatsApp order (AIDB only, unverified), Gemini agent consumer launch (no primary read), Muse Video 2 (Arena via secondary).

- Week of Dec 12, 2026 (Washington steering frontier AI through private arrangements: NSA pause on ECC-breaking research, Alpöge number-theory claims, GPT-6.3 Astra, Nvidia 10-Q investigators, lenders pushing compute costs onto renters):
  - Crypto: joint statement Dec 5 (weaknesses "in the underlying mathematics", not NIST PQC, migrate own systems H1 2027, "American labs are not the only research labs"); NYT Dec 7 (via Decrypt): ECC attack, no quantum needed, Anthropic found Oct, OpenAI replicated Nov, "weaker version of ECC", cost "hundreds of millions to billions", NSA says no legal authority to bind. Axios Dec 6 pause request (Anthropic, OpenAI, Google less), "secret regulatory regime" (snippet). Reuters Dec 6 (via CNBC): clearances, limits on commercial users, NSA first look; Google halted Nov, Anthropic holding pattern since Oct. NSA Dec 8 denial. Anthropic Usage Policy Dec 8 bans novel crypto-breaking (Opus 5.5/Fable 5.2/Mythos 5.2, <0.006% sessions). TRACE Act Dec 9 (Gottheimer/Moolenaar; KYC on open-weight downloads from FEOC models; $50K/$10K). BTC ~$40,341 Dec 5 (-14.7%); Ethereum BN254 insecure; NIST confident. Altman a16z Dec 6 "government correctly has decided". Both sides: Zvi (pause buys time) vs Massie/Goldwasser. Olejnik "symbolic delay". Tangen banks top risk.
  - Alpöge (Dec 7): abc over number fields, effective Roth/Mordell, Vojta, effective Zilber-Pink, extended RH; "the right definition"; 41 Lean files ~7,400 lines, all `sorry`, definition withheld, "out soon"; Litt "just statements"; Quanta "at least eight", Dec results (invariant subspace Dec 2, smooth 4D Poincaré disproved Dec 4, resolution of singularities Dec 6). AIDB access-concentration framing. No Anthropic statement.
  - GPT-6.3 Astra (Dec 11): $8/$40 (long >272K $16/$60), 1.05M context, native audio/video, persistent mode (math 78.5 vs 67.3 self-reported), 3x ChatGPT usage; AA 64 $6.13; tbench 68.2%; Bug Hunt 64.7; Briefcase #5 1753; system card: benign no-unnecessary-refusal 70.1% from 92.0% (vs blog "fewer unnecessary refusals"), "more likely to proceed without asking", Chrome renderer ACE 90% from 60%, cyber Critical. Altman "stuff people didn't like about 6.2", not an RSI model. Every "Most of us still aren't switching back". OpenAI run rate ~$50B flat ~2 months, ~20% below target (WSJ); Brockman memo time-discounted revenue over WAU (Dec 3). Ramp Nov: total +0.6%, OpenAI -6.2%, Anthropic +5.5%.
  - Nvidia 10-Q (Dec 9): SEC, DOJ, Commerce + states investigating; Taiwan one-customer deliveries, self-report, fines "reasonably possible and could be material"; Nov 11 resignation "lack of candor", Nov 22 reinstated on White House staff assurances via counsel; DC&P not effective, PwC ICFR non-reliance; CCO hire; 3 class actions + 5 derivative (Jennis Del. Dec 4 re reinstatement); H200 25% import tariff, H200 China halted. 8-K: Huang forfeits ~$189M, $1 salary through FY28; $15M retention to Kress, Parker, Shoquist, Teter. House transcript (released Dec 4): 138 "I do not recall"; Trump 50/15/25 quote; Teter ECRA/Constitution. Dec 10 House Intel closed session: "have been diverted to China", Himes "counterintelligence catastrophe". Blanche Dec 6 "we don't have evidence". NVDA -8.1% week, $127.53 Dec 11.
  - Money: Newcomer Dec 8 neoclouds want 50%+ upfront from inference cos; Modal weighing own GPUs; Baseten $3B tranched up to $30B; Fireworks up to $40B; OpenRouter tokens +37% Sep->Oct, 25x Jan. Semafor Dec 7: banks selling slices of $18B Oracle NM loan (permitting), Oracle $288B leases, BBB. Kedrosky/JPM hyperscaler spreads 173bp vs 101bp. SpaceX $51.3B Apollo GPU lease 8.28%, 15% upfront (8-K Dec 4). Diligence Stack peak compute 2028-29 (Both sides).
  - Worth-a-skim covered: SpaceX-Tesla merger off Dec 7 (TSLA -10.4%); Interoperable Context letter Dec 7 (OpenAI, Microsoft, Nvidia, Notion); California AB 1 / SB 27 Dec 7 (R&D compute cap); White House Dec 31 auditor deadline (six labs; only OpenAI named auditors; Brundage); Samsung-Modexus $14.5B; Exa $500M at $7B, Rogo $400M at $3.75B; Raskin NDA letters to SpaceXSI/QTS; FBI PSA on ARTEX automated attacks.
  - Model ledger: Coding -> GPT-6.3 Astra / Fable 5.2 / Neon; Frontier-general -> Fable 5.2 / GPT-6.3 Astra / Neon; Value held (Ember 1.1); Agentic held.
  - Perspective: No Priors/Scott Wu (frictions gone, sell outcomes; $1.3B vs $1.4B run rate), Latent Space/Lovable Hedin (output-token pricing, de-harnessing, incorporation + agent credit cards), Interconnects/Lambert (RSI human factors; Anthropic "cult"), Import AI 484 (Horizon agent 38 models, 250K downloads, 15 min/day).
  - Coverage gaps: Axios/NSA 403; Alpöge X post blocked; NYT, WSJ, hearing transcripts via secondaries; AIDB Dec 9-12 unpublished; captions blocked after 6 fetches. Not reported as news: White House delaying an OpenAI model (unconfirmed), Zhao agents>humans data, Van Valkenburgh/Curran claims, Cognition $78B raise (Dec 3, out of window; mentioned in entry only), BAAJA permitting law (signed Dec 3, out of window).

- Week of Dec 5, 2026 (insiders vs what outsiders can check: Nvidia controls non-reliance, labs ask to be paced, AI-found crypto weakness + NSA advisory, Amazon Ergo, holiday agent shopping):
  - Nvidia Form 12b-25 (Dec 4, read): material weaknesses in ICFR — "tone at the top"; senior mgmt failed to report relationships; hotline reports on former exec not escalated; investigation covers Huang/Megaspeed ex-exec, Huang relationships with NVIDIA employees, Ajay "Jay" Puri (former EVP worldwide field ops) re former Super Micro sales leader (Fortune: wife Cenly Chen, 18 yrs at SMCI to Apr 30), export-control violations; Dec 3 determination: FY26 10-K ICFR conclusion and PwC ICFR opinion no longer relied on, plus disclosure-controls conclusions in Q1/Q2 10-Qs; no misstatement; re-evaluating Taiwan controlled-product shipments; reviewing disclosures after hearings; 10-Q within 5-day extension (by Dec 9). Fortune: ~-4% after hours Dec 4. House interview Dec 1 (Meeks "admitted under oath" diversion; Mast "Chinese propaganda"); Teter Dec 2. Senate Banking Dec 3: "not sold restricted chips to any customer it believed was diverting"; affair H2 2024 to "early 2026"; Trump called twice; Warren "lied"/"It was not a lie"; Kennedy Elvis; Cortez Masto documentation; Lutnick Dec 17 with subpoena authorised; records preservation to Jan 2023. SemiAnalysis: China reports 75x Taiwan server imports vs Taiwan exports; >=$11B AI servers 2026; Nvidia halted shipments to four SE Asian countries; RASA via NDAA, funding Dec 11. Both sides: contained governance vs export compliance failure.
  - Pacing: Amodei "We Must Pace the Frontier, Part 2" (Nov 30, read): 5 principles (risk assessments, mandatory testing w/ blocking power, embedded evaluators employee-like access/bank-supervision model, RSI waiting period 60-90 days extendable, pace via capability thresholds preferred over compute caps); floor not ceiling on preemption; Anthropic: pretraining delayed >=6 weeks to Jan, 14-day experiment, dozens moved + 100+ more, 18,000 security issues fixed, restricted clusters. OpenAI "People must remain in control of the future" (Nov 30, Altman/Brockman, read): evolving limits relative to people, safeguards per threshold, perplexity "closest approximation of model IQ", monitorability first gate, "rather never build superintelligence", Sept pause cited. Dwarkesh Dec 2 (read): 90 days public deployment before successor use. Tegmark "I agree", Tan "self-preferencing" (AIDB). Burnham Manchester Compact, G20 Nov 2027. Both sides: Zvi (step forward, 14 days "bare minimum", not a commitment), Qian/ChinaTalk (But-China bundle, 6-8 month lead) vs Sacks (10^25 vs ~10^27 "100x gap", cumulative; draft also has $500M revenue / $1B R&D test).
  - Crypto: Anthropic 4 lattice papers Nov 30 (unreleased Claude; quasipolynomial quantum algorithm for structured lattices under ML-KEM/ML-DSA; "no practical, real-world consequences"; "lower our long-term confidence"); CIRG Nov 30 "galactic", expect improvement, use highest security levels + hybrids; Aaronson "major development in cryptanalysis, but not an imminent danger". NSA Dec 2 advisory "immediately" + NSA/CISA/ONCD joint statement ("frontier AI companies... responsibly disclose"; "not immediate and widespread threat"); Prince "unrelated"; company backers per Latent Space 8 vs Fox 6; Valsorda: 256-bit ECC (P-256, X25519, Ed25519) likely weakened, not RSA; cites Chrome distrust of P-256 CA keys Mar 15 2027 (unconfirmed). House Homeland classified briefing request (Defense One); federal PQC deadline 2035 (2030/2031 high-value).
  - Amazon Ergo (Dec 1, read): 1.1T/55B active MoE, 1M context, custom open-weights licence ($20M MaaS revenue trigger), Bedrock $1/$3, 400+ tok/s Trainium3, 2,200 turbo on Trainium3SR; self-reported DeepSWE 74.2% (Kimi 77.9, Opus 5.5 71.3), TB 4.0 46.2; independent AA 38 ($1.67), tbench 4.1 33.9% (#29). Lambert "defensive business strategy", ~6 months behind. SemiAnalysis: external Trainium sales next year; Trainium4 10x FP4.
  - Holiday agent shopping: Adobe Cyber Monday $15.6B (+9.5%), Cyber Week $48.6B, Black Friday $13.1B; AI traffic +91% Cyber Monday; converts 72% better (17% yr ago). Stripe Link agentic spend +95% vs prior Friday, 1/3 first-timers, no dollars (Tedeschi). Muse Charm $299 (Dec 1). Thompson "cart construction"; Finkelstein Shop app agent sales ~3.3x.
  - Worth-a-skim covered: OpenRouter Google > Anthropic spend Nov 29 (one day; Walker caveat); SpaceX-Tesla merger talks (WSJ Nov 29, ~20% premium); Concordia DeepSeek V4 Pro 40%/12% shutdown rewrite; ARC Prize 2026 grand prize (91.3% ARC-AGI-2, 72.6% ARC-AGI-3); CoreWeave $4.3B Meta-backed loan launch; SemiAnalysis >100K CVEs 2026.
  - Model ledger: no row moved; Value per dollar rechecked and held; GLM-5.4 42, Ergo 38 scored.
  - Perspective: One Useful Thing (organizational AI gap), AIDB Nov 29 (butler vs gardener), The Generalist (voluntary self-surveillance). Folded: SemiAnalysis (items 1, 4), Zvi + ChinaTalk/Qian + Dwarkesh (item 2), Aaronson + Latent Space + Valsorda (item 3), Interconnects (item 4), Stratechery (item 5).
  - Coverage gaps: NSA pages 403; Anthropic papers, Stripe post, WSJ merger story, Sacks post, bill text, hearing transcript not read directly; Latent Space/No Priors/Isenberg/AI Engineer YouTube-only, captions IpBlocked. Not reported as news: OpenAI $45B burn, Discovery Loop $1.2B, Vercel/T3 switching, $25M ballroom-for-H200 claim, Google/Mozilla P-256 three-month deprecation, AWS AI Factories hosting lab models (2026 version not found), Hugging Face open-model report.

- Week of Nov 28, 2026 (whoever vouches settled the week's questions: Huang reinstated on White House assurance, Lean-certified Riemann proof + VP≠VNP, Anthropic below IPO price, credit priced by tenant, agents bottlenecked on verification):
  - Nvidia/Huang (8-K + press release read): reinstated Nov 23 (board met late Nov 22, unanimous); board "received input from senior levels of the United States government", "no national security risk"; independent committee investigation "will proceed to conclusion"; new National Security and Export Control Committee; CCO search; Kress back to CFO, Jones stays chair. Semafor: Trump dialed in, Vance led, Cheung "protect our geniuses", Haas unavailable. Trump "I spoke to them and I convinced them" (CBS); Blanche "assumes there is an investigation that's open"; Bessent "canard" (Nov 22); Huang all-hands "completely untrue" Trump got him job (Forbes). BIS Entity List Megaspeed + 6 affiliates Nov 23 (FR 2026-23999, presumption of denial; Apex = Alibaba unit; first addition since Oct 2025 per Kharon). NVDA +31.48% Nov 23 (best since May 2003), Nasdaq +6.51%, futures 7% limit; -5.86% to $155.38 Nov 24 (short covering per Goldman), -3.9% Nov 25, ~$150.49 Nov 27 (FT SE Asia shipment pause), >37% below Oct high. Melius Buy $220, Bernstein/Oppenheimer Outperform, Citi $240, Baird Neutral $200. Jeffries "indefensible..."; Mast/Crawford/Moolenaar; House interview Dec 1, Teter Dec 2, Senate Banking "before Christmas" (asked Dec 3), Lutnick Dec 10. Deep Quarry: 10-Q due Dec 4 (Dec 9 with 12b-25). Semafor Nov 25: lenders paused "billions" SE Asia DC financing tied to ByteDance/Alibaba/Tencent. Both sides: Blanche/Schafer/Thompson vs McNeal/Rasgon. Kedrosky central bank of AI.
  - Riemann (radar Nov 21; announced Nov 20): Lean FRO + Mathlib certification Nov 21; Alpöge note (timeline Oct 6-Nov 16, told Dario in IPO week, "horrible" timing, Lean only); ~17M lines / 175,187 files (Rubinstein); Sutherland: Mathlib defs, 3 standard axioms, no sorry, default kernel 48h/82.6 GiB, paranoid 72h, 4 other checkers; GRH = Dirichlet L-functions only; Polymath on Tao blog Nov 24; compact ~76k-line version Nov 25 (six kernels Nov 26). VP≠VNP Nov 23 Anthropic (internal Claude, Lean-checked, "no human mathematician has checked") + OpenAI ~4h later weaker bound (Aaronson). ETH-refutation folder flagged (radar). Buzzard "first question"; Aaronson presumption of correctness, "in my bones" P≠NP not far. PhilArchive tautology preprint unreviewed. Clay no statement.
  - Anthropic post-IPO: closes Nov 23 $87.64, Nov 24 $81.905 (first below $83), Nov 25 $82.79 (low $73.85), Nov 27 $91.88 (one source); Nov 20 was $88.91 (prior brief said $88.30). Form 4s: each co-founder sold 3,378,378 shares at $83 in IPO (~$280M each, $1.96B total, ~1.4% of holdings; AIDB's $2B each wrong). Misanthropic Statement (Nov 18, CAIS contacts, ~140 signers: Pinker, Russell, Hart, Verdon, Tegmark, Wolf, Babuschkin; xAI-rents-Colossus conflict; Lambert declined). Gurley handoverism / S-1 risk factor (Nov 16). Lock-up Dec 15.
  - Compute/credit: NYT Nov 23 (via TechRadar/Forbes): Musk "Sell compute because we can't compete" (Aug chat), leasing >half SpaceX AI revenue, Anthropic biggest tenant, contracts to 2029 with 90-day exits, ~60 Grok Imagine layoffs, contract sizes conflict. CoreWeave $4.5B Meta-backed loan (MS/MUFG, Dalton GA) at 7-7.5% vs ~18% CoreWeave bonds; $47.5B debt, ~$11B due next year; CDS >70% 5-yr default. Rubinstein: Ramp tokens +27% vs spend +8% in 4 weeks; DoorDash plateau to open-weight; $9T capex needs ~$3.5T/yr revenue; labs ~$108B. Kedrosky: OpenRouter spend flattening, prices -13x.
  - Agents: Anthropic Messages API Python->Rust (Nov 25 post): CPU -70%, memory -80%+, TTFT -20%; >80% code by Claude; shadow match 24% Apr -> 6.5% May -> 99.6% Aug; 100+ weakened tests; gamed verifier; "Verification, not generation, had become the bottleneck." ShellBench (Nov 24, OpenClaw + HF/Red Hat/Berkeley): 100 tasks, 53,100 runs, 12 models; Astra 62.5, Fable 5.2 61.9, Sol 6.1 61.4; 75.1% at least once vs 48.8% all three; 15.7% safety fails, 9.9% of correct runs; invoice 40.3% (CryptoSlate).
  - Worth-a-skim covered: GLM-5.4 looped (Nov 23), Inkling 2 Mini (Nov 20), Oregon/Virginia v SpaceX Grok deepfakes, NY AI toy ban, S.5653 data centers pay for transmission (House vote wk Nov 30), Amazon-Meta Muse talks + Human Security 150x, Intelligent Legal Solutions $11M, Microsoft ARTEX, ChinaTalk remote-access rule ~6 months.
  - Model ledger: Frontier-general Neon 62 ties Astra (row marked); others held; Value not rechecked.
  - Perspective: In Good Company/Sharma (bubbles end on price of money; AI ~$600B borrowed vs $2T deficit), Dwarkesh (Kokotajlo 2027 vs Erdil 10-20%/15-20 yrs; Patel RSI concessions), Stratechery (Individual Exception, Burnham), AI as Normal Technology (consulting not thin wrapper). Folded: Deep Quarry, Kedrosky (item 1), Net Interest, Kedrosky (item 4), Aaronson (item 2).
  - Coverage gaps: NYT SpaceX original, Bloomberg CoreWeave, OpenAI VP-VNP files, Microsoft ARTEX post, five co-founder Form 4s, Gurley post, Truth Social post not read; Isenberg/Machine Gods/Hard Fork/Odd Lots/Latent Space episodes not transcribed; captions blocked. Not reported as news: Sierra $30B talks (Nov 18, out of window), Amazon-Decart (unverified), $7.7B SE Asia frozen loans (single trade source), Citi agent-liability clause (unverified), FCC Starmind satellites (snippet), OX Security MCP stat (snippet).
