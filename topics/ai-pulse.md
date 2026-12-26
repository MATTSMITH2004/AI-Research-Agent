# Topic: AI Pulse

The stay-informed-and-connect-dots brief for AI. This is the Pulse job: situational
awareness of the space, tied back to money, markets, technology, and my own ideas. The
research-digest skill reads this to know what to gather and how to judge relevance
for AI. Edit it freely as my interests shift. This is the cheap, frequently-changed
file. The skill itself stays put.

## Scope

AI-centered, but not AI-only. The aperture is AI and its orbit: the technology
itself, plus how it moves money, markets, technology, labor, and business, plus genuinely
adjacent or tangential developments that matter to an operator with my interests
(finance, deals, starting and buying businesses). If something is not strictly an
AI story but connects to AI or to where I am headed, it belongs. Do not filter it
out just because it is not labeled "AI."

## Cadence

Weekly. Default window is the last 7 days.

## Output shape

Build the Pulse brief in this exact structure every week. This "Output shape"
section is the canonical definition of the format — follow it directly. (The
Playbook config overrides this with a reading-queue shape; this section governs
Pulse only.)

- **Title block.** "AI Pulse Brief" and a "Week of <date range>" line.
- **Intro.** Two to four sentences on the week: open with the week's theme — the
  through-line — as the first sentence, then support it with the examples: the
  biggest story and how the rest of the week connects to it. Direct, no
  throat-clearing. Write it as a neutral publication opener — do not address a
  reader by name or open with a greeting ("Matthew," / "Good morning,").
- **Top developments (3 to 5).** Each item is a numbered heading written as a
  full claim sentence, not a short label. The heading should state what happened
  and signal why it is the story. Inside each item, walk the chain with these
  labeled beats, each label in bold. Three beats are required and appear in every
  item; two are optional and fire only when the story earns them:
  - **What happened.** *(required)* The facts, with the date, told as one picture.
    Weave the supporting proof, corroboration, caveats, and any glossary asides
    INLINE, next to the claim they qualify — there is no separate "evidence" beat
    (it only re-narrated the event). Prefer the primary source; cite every source
    actually drawn on for the item, not just the best one, on the Source line
    below. Tag claims inline as well: after each claim or claim-cluster, add a
    short bracketed tag ("[Apple complaint]", "[CNBC]") naming which Source-line
    entry supports it, so each sentence is traceable to its source at the point
    of reading. (Confirmed working, Jul 25 feedback — keep this bracketed-tag
    format; the rules below extend it rather than replace it.) Hyperlink the
    source in BOTH places: the inline tag and the Source-line entry it points to.
    On the Source line, every named source carries its own hyperlink — a bare
    name is not a citation, and one linked source does not cover the unlinked
    ones beside it. If a claim has no source, do not make it.
    Benchmarks and jargon: never drop a benchmark, index, ranking, or score
    without explaining, in plain words, what it measures, who measures it, and
    how to read the number (what counts as good, what it means in practice). I
    do not know the benchmarks. Same for
    terms like parameters, context window, or license — gloss them the first time.
  - **Does it hold up?** *(optional)* Include only when the item rests on a
    self-reported or contestable claim worth stress-testing — a vendor's own
    benchmark, a striking growth number, an unverified capability. State plainly
    what is actually proven versus what is self-reported or unverified. Skip it
    when the facts are not in dispute. Write the label so it names its object —
    "Does [the specific claim] hold up?", as in "**Does Moonshot's benchmark
    claim hold up?**" — never the bare generic label.
  - **Both sides.** *(optional)* Include only when there is a genuine interpretive
    disagreement about what the news means (not a manufactured one). Open with one
    framing line naming the axis of dispute, then one bullet per side, each giving
    the strongest version of that side and attributed where possible, then an
    optional closing line only if there is a real synthesis to name. If it would
    collapse to "the obvious view plus a token objection," cut the beat — a forced
    debate is worse than none. Each side runs two to four short sentences, not
    one long one: the bullet format is not a licence for a single stacked
    sentence per side (house-writing-style rule 8 applies here like everywhere).
  - **Why it matters.** *(required)* The so-what chain, step by step, traced
    through my standing lenses (technical, finance, operator) as general
    significance — neutral voice, not addressed to a reader. When there are several
    distinct reasons, use an indented bullet list, each bullet led by a short bold
    phrase.
    Trace consequences two steps out, not one. Naming what a development
    contests or confirms is the setup, not the payoff: say what changes as a
    result, for whom, and what would have to be true for it to matter more or
    less. Where the reasoning rests on someone's premise, state that premise in
    plain words before contesting it — a reader cannot weigh an argument whose
    other side was never spelled out. A "why it matters" that restates the
    item's significance in different words has not done the work. Run two or
    more paragraphs whenever the chain needs the room; length here follows the
    reasoning, not a target.
    BEFORE (week of Jul 25): "Delangue's framing directly contests the premise
    behind Washington's distillation crackdown (item 2) — that protecting two
    dominant labs' market position is itself the safety-relevant outcome — and
    his local-model routing prediction is a concrete, checkable trend to track."
    AFTER: "Delangue contests the premise under Washington's crackdown. That
    premise runs: the two leading US labs spend heavily on safety testing before
    releasing anything, Chinese open-weight labs largely do not, so keeping the
    safest labs commercially dominant keeps the most-used models the most-tested
    ones. Restrict the cheap Chinese alternatives and buyers stay with the safer
    product. / His counter is that the concentration is itself the danger. On his
    read the restrictions guard against a security risk nobody has yet
    demonstrated, while making certain the thing he thinks is actually dangerous
    — two companies owning the technology everyone else has to build on. / The
    test is observable within a year. Watch whether enterprise buyers keep moving
    to open models on cost while Washington restricts them on security grounds.
    If both keep happening, the restrictions are pushing demand to Chinese
    suppliers rather than reducing it, and the labs that lobbied for them lose
    the commercial case they were built on."
  - **My take.** *(required)* The writer's own opinion, clearly labeled as
    editorial and separated from the facts above, including the signal-versus-hype
    call. It is the writer's voice, not a note addressed to any one reader. When a
    "Both sides" beat ran, adjudicate between the reads here rather than restating
    them — land where the weight falls and why.

  End each item with a "Source:" line listing every source used, each tagged with
  a few words on what it supports. The standing beat order is fixed — What happened,
  then the optional Does it hold up? and/or Both sides, then Why it matters, then
  My take — and the optionals always sit between What happened and Why it matters.
  The three required beats appear every time; wording inside a beat can flex to the
  story, but keep that spine and always keep My take labeled. Most items run three
  beats; four when one optional fires; five is rare, only when an item genuinely
  has both a contestable claim and a live debate.

  Readability — keep paragraphs short. A beat is not required to be a single
  paragraph. When a beat's prose runs long (more than five sentences),
  break it into two or three shorter paragraphs at natural seams rather than one
  dense block — the first paragraph carries the bold beat label, the continuation
  paragraphs do not repeat it. This holds for every section, including the longer
  "What people are saying" entries, not just the top items. Dense walls of text are
  the thing to avoid.
- **Model standings** *(every week — changed Aug 9, 2026; it used to appear only
  when a row moved, and two silent weeks in a row made its absence read as an
  oversight).* Show the current standings as a table here: one row per task,
  with columns Best / Second / Third, including a value-per-dollar row
  (capability delivered per dollar, not just sticker price). Mark any row that
  moved this week (a ▲ or a bold "new" tag) so the change is visible at a
  glance, and lead with one line naming what moved and what showed it — or
  saying plainly that nothing moved this week, which is itself information. The
  ledger's full detail (basis, dates) lives in MEMORY.md; the brief shows the
  standings themselves, not the basis column.
  Below the per-task table, add a combined overall ranking as two short lists —
  "Overall, best regardless of cost" and "Overall, best per dollar," five models
  each. Two lists rather than one blended score, so the capability-versus-cost
  trade-off stays visible instead of disappearing into invented weights; never
  publish a single ranking that silently mixes them. The per-task table stays
  exactly as it is — the overall lists are an addition, not a replacement.
  Close the section with one line naming how many independent evaluators the
  standings drew on this week and which they were. Where a cell is empty, say
  why in that line (evaluators disagree; a source was unreachable) — an empty
  cell with a stated reason is honest and still tells the reader something; an
  empty cell with no explanation reads as an oversight.
- **Worth a skim.** Shorter items that are relevant but not urgent. One bullet
  each: a bold lead-in sentence, a one-line why, and a link.
- **On my radar.** Things that have not landed yet, open questions, threads to
  follow next week. Bullets.
- **What people are saying.** The perspective layer from the podcasts and
  Substacks, kept as its own section (do not fold it into the items). Each entry
  worth surfacing is built in FOUR visually distinct layers (restructured Aug 9,
  2026 — the old two-beat "What it was about / Why it matters" shape is retired):

  1. **Header** — a claim-style heading written like the top developments: the
     source name, a colon, then the take as a full claim. It must state the
     argument, not the topic. Bad: "Hard Fork: sandbox escapes look different
     once you know the vocabulary behind alignment." Good: "**Hard Fork: the
     outside investigator both OpenAI and Anthropic call after an incident says
     these are containment failures, not model failures**".
  2. **Credential line** — *italicised*, on its own line directly beneath the
     header, so it reads as a distinct sub-heading rather than part of the
     header or the body. It carries who is speaking, what qualifies them, and
     what the show or publication is. Pull standing wording from the
     recurring-voices roster where one exists.
  3. **Body** — the substance, in ordinary paragraphs with no bold label. Take
     ONE or TWO things from the episode and explain them properly; never survey
     everything that was discussed. For each: what it actually is, why it is
     relevant to this reader, and — where the speaker describes a concrete
     process or mechanism — walk it step by step in plain words rather than
     repeating their jargon. A single topic covered well is a complete entry;
     five topics at a paragraph each is a failure.
  4. **Closing paragraph** — no label, no "Why it matters:". Tie the speaker's
     view to the rest of the brief and to what has been running in recent weeks:
     what it contradicts, confirms, extends, or prices differently ("this cuts
     against item 2's read," "the third investor this month to mark down their
     own return expectations"). The perspective in this section belongs to the
     SPEAKER, not to the writer — do not add the writer's own verdict here. That
     is what "My take" is for, and it lives in the top developments, not here.

  Further rules for the section:
  - Depth over coverage. An entry may cover a single topic from an episode —
    that is a complete entry, not a thin one. Take the one or two things that
    genuinely matter and explain each properly: what it is, why it is relevant
    to this reader, and how it connects to what the brief has been covering.
    Where a speaker describes a concrete process, walk it step by step in plain
    words instead of repeating their vocabulary.
    BEFORE (week of Aug 8, the Isenberg entry): "Schneider walked through
    building an AI agent that monitors LinkedIn posts from niche industry
    influencers, identifies who engaged with them, and finds those people's
    contact information through an automated lookup service… His argument:
    engagement with a specific influencer's content is a stronger buying-intent
    signal than traditional demographic or firmographic targeting."
    AFTER: "Schneider's method starts from a simple observation: the people who
    like and comment on a niche expert's LinkedIn posts have effectively
    raised their hands as interested in that expert's subject. So he built a
    system that watches a chosen expert's posts, records everyone who engages,
    looks up those people's work email addresses through a paid data service,
    and then emails them — with a second automated step handling the replies and
    pushing toward a sales call. The claim worth testing is the premise: that
    engaging with one specific person's content says more about whether someone
    will buy than knowing their job title and company size, which is what
    advertisers normally target on. His reasoning is that the older signals are
    now drowned in AI-generated cold outreach, so a behavioural signal survives
    where a demographic one does not."
  - Scale the depth to the speaker. When it is a high-signal voice (a major CEO,
    a frontier-lab leader, a serious investor), give more on what was actually
    said, not a single line.
  - Use a quote when there is a genuinely good one. Not every show needs a quote,
    but a sharp line beats a paraphrase. Weave the quote into a sentence with its
    attribution ("Lambert's sharpest line: '…'"); never introduce one with a bare
    label like "Quotable:". Cite the specific episode or post.
  - Every entry carries a live link to the specific transcript, episode page, or
    post actually read — not the show's homepage, and not a bare name-and-date.
    Citing without linking does not satisfy this. (The Jul 25 brief named every
    episode correctly and linked none of them, because this requirement lived
    only in research-digest's curation rules and not here, where the section is
    actually built.)
  - Gloss the jargon here too. Buzzy business or tech phrases a guest uses
    ("industrialization of software," "legacy migration," "data pipeline," and the
    like) must be explained in plain words — this section is not exempt from the
    no-unexplained-term rule.
  - Every perspective source that earns an entry gets the same full treatment —
    podcast, YouTube channel, or Substack alike. Give each its own four-layer
    entry at full depth; do not compress any of them into a summary
    paragraph or bury them as a footnote. (Substacks were the ones shortchanged
    before, so watch them especially, but the rule is medium-neutral.) This
    governs DEPTH, not selection: whether a source earns an entry at all is the
    one-entry-per-argument rule below. A source folded into a top development by
    that rule is not being shortchanged here — it is being placed where its
    argument belongs, with full credit on that item's Source line. Never thin an
    entry that has earned its slot.
  - One entry per topic, not per source. When one source contributes two or more
    unrelated topics in a week, give each its own full four-layer entry with
    its own claim-style header (a "Latent Space: …" entry for a conference
    recap and a separate "Latent Space: …" entry for an unrelated company
    story), rather than merging them into one entry.
  - One entry per argument, not per source that touched the story. A source
    earns its own entry when its argument is separable from every top
    development — a claim, framework, or piece of evidence worth reading even if
    the news item did not exist. When a source mainly reinforces or restates an
    item above, fold its point into that item and cite it there, rather than
    giving it a second write-up. One specific case: when an item runs a "Both
    sides" beat and a source is arguing for one of those sides, that source
    belongs inside the item as one of the sides — attributed, with its
    credential — not as a separate entry. It is taking a position in the item's
    dispute, so the dispute is where the reader needs it.
    Three guards against over-folding, because a thin perspective section is the
    worse failure: the test is the ARGUMENT, not the topic — two sources on the
    same news with genuinely different arguments both keep their entries; a
    folded source keeps full credit, with its specific contribution named on that
    item's Source line, never a bare citation; and when the call is close, the
    entry stays. (The Jul 25 Epoch AI entry is the case this rule is for: it
    restated item 1's incident with a foreseeability framing that belonged
    inside item 1.)
  - The AI Daily Brief earns a full entry when Nathaniel Whittemore makes a
    substantive argument of his own, rather than relaying what happened. When it
    only surfaced the lead, no entry — but cite it on the item's Source line
    wherever it surfaced that lead, even when a primary source anchors the item.
- **New sources worth adding.** The output of the standing source-discovery beat
  (see "Source discovery" below). One to three newly found high-signal sources
  this week — Substacks, podcasts, YouTube channels, analysts, sites — each with a
  short "**What it is:**" / "**Why it fits:**" write-up and a clear recommendation
  to add it or pass. Skip the section only in a week where nothing good turned up,
  and say so if so. When I bless one, promote it into the standing source list.
- **Source coverage this week.** A short closing section: what was pulled
  (primary and verification), what could not be reached, and any strong new
  source worth adding.
- **Config notes.** The very last line of the brief: a one-line report on whether
  any contradiction between the config files (CLAUDE.md, this topic config, and
  MEMORY.md) turned up during the run. If none, say so in a few words ("Config
  notes: no contradictions this run."). If one did, name it in a sentence or two —
  what conflicted and which way it was resolved — noting that MEMORY.md always wins
  by rule, and flag a major contradiction clearly so it can be fixed in the files
  later. This is a report only; it never blocks or delays the brief.

Length target (set Aug 9, 2026): aim for 15 to 18 rendered pages. This is a soft
target, not a hard cap — a genuinely rich week may run past it, and when it does,
say so in one line rather than cutting something that earned its place. But treat
going over as a prompt to check the perspective section first: that is where
length actually accumulates (it was ~45% of the Aug 8 brief), and the fix is
depth over coverage — fewer entries, each explaining one or two things properly —
not thinner entries. Never trim a top development to hit the target.

Length follows substance. A quiet week is short; a rich week can run long. Never
pad, and never compress something worth teaching just to stay short.

## Lens weighting for this topic

AI reads through three core lenses kept in rough balance — the technical apparatus,
finance and economics (where is the money, who wins), and idea generation (operator
angles) — with no standing tilt toward any one. Apply whichever genuinely fit an
item and lead with the most material. Two things hold regardless of weighting:
always teach the technical layer when it appears (how it works, what is different,
where things are heading, pitched for fluency — never skip or shrink it), and run
the standing "models and their specs" sweep every week. The situational lenses,
market structure, legal, and cross-domain ripple, come in only when an item
genuinely has that angle.

## Source discovery (standing beat)

The listed sources are a baseline, not a cage. Every run, actively hunt for new
high-signal sources beyond the list — Substacks, podcasts, YouTube channels,
independent analysts, interesting sites, sharp people on X worth following. Do not
treat this as optional color; it is a real job each week. How it works:

- Scout. While researching the week, notice who keeps producing genuinely good
  work that is not already in my rotation, and run a deliberate search or two for
  new voices in AI, AI-and-finance, compute and chips, and the operator/idea
  angle.
- Vet. Only surface sources that clear a real bar: original analysis, primary
  reporting, or a perspective I am not already getting. Skip SEO content farms,
  rehashers, and hype accounts. Quality over volume — one strong find beats five
  weak ones, and a dry week is fine to report as dry.
- Surface. Put the best one to three in the brief's "New sources worth adding"
  section with a short what-it-is / why-it-fits and a clear recommendation.
- Promote and prune. Track everything in MEMORY.md (the source-discovery ledger).
  When I bless a candidate, add it to the standing source list here and give it
  normal weight in future briefs. A source that earns its place should start
  showing up as a regular, cited voice, not just a suggestion.

The promote/prune system (keep it lightweight):

- Two kinds of memory, do not confuse them. The "recently covered" news list in
  MEMORY.md trims to ~4-6 weeks on purpose (old news should fall off). The
  source-discovery ledger is PERSISTENT and never trimmed — it is the long-horizon
  memory that makes promote/prune possible. No need to extend the news window for
  this; the ledger lives in a committed file and persists on its own.
- Promote (candidate -> rotation): when Matthew blesses it, or when I have
  recommended it and it has delivered brief-worthy material across ~3 separate
  weeks and he confirms. On promotion, add it to the source list above and to the
  ledger's rotation bucket.
- Track hits and misses. Each run, in the ledger, mark every commentary source
  (podcasts, Substacks, YouTube channels) as a hit (it contributed to the brief)
  or a miss (checked, nothing worth pulling), and note when it last contributed.
  This is cheap — the coverage section already records reached vs not-reached.
- Prune (rotation -> dropped): when a commentary source hits ~4 consecutive
  misses, or its quality clearly drops, or a stronger source now covers the same
  beat, flag it for me in the brief ("consider dropping X — N weeks without a
  contribution") and let me decide. Never silently drop a source I chose. This
  applies only to the commentary rotation, where a slot has real cost — not to
  news sources (lab blogs, wires), which are simply checked as needed.

## What to track (rough priority)

1. Models and their specs (a standing beat — sweep this every week, even a quiet
   one). What shipped or changed across the major labs AND the open-weight and
   Chinese world (GLM, DeepSeek, Kimi, Qwen, and peers — the part most likely to
   get skipped, so check it deliberately). When a release is material, lay out
   what is actually different in concrete terms: context window, price per token,
   benchmarks, speed, and what it is good and bad at. I want to understand the
   models and the trade-offs between them, pitched for fluency, not engineering.
   Include what people are saying about it.
   Maintain a running model-comparison tracker in MEMORY.md (the model
   ledger, persistent like the source-discovery ledger — never trimmed by the
   news window). It records the current best, second, and third models by task —
   coding, writing, reasoning, agentic use, value per dollar, frontier-general.
   Populate it from two kinds of source: models and results covered in briefs,
   and a small set of independent evaluations checked directly (Artificial
   Analysis's Intelligence Index among them, as one input, never the sole
   source). Never fill a cell from a lab's self-reported numbers alone. The
   one-time baseline sweep ran Jul 25, 2026; from here the weekly sweep reads the
   tracker to judge whether anything that shipped shifts the standings, and
   updates it when something does.
3. The money. Funding rounds, infrastructure and data-center spend, big commercial
   deals, valuations. Where capital is flowing and what it implies.
4. Agents and agent tooling at the news level. Notable launches and what companies
   are doing with agents. (The deeper "here is how to build it" material lives in
   the Playbook, not here.)
5. Infrastructure and market structure. Compute, chips, who is building which layer
   of the stack, and shifts in how the pieces fit together.
6. Applied AI in finance, law, and professional services. Real deployments, not
   press releases.
7. Regulation and policy when it actually lands. Rules, liability, IP, anything
   that changes the playing field, with a bias toward the business and
   transactional angle.
8. Confirmed working, do not restructure away (Aug 9, 2026 feedback):
   - Falsifiable capability-limit findings — studies that test what AI cannot yet
     do and report a concrete negative result (the "AI as Normal Technology"
     finding that agents with real budget and six days still could not produce
     publishable open-ended research). These land harder than capability claims,
     so hunt for them actively rather than only reporting them when they appear.
     Call them weaknesses or limits, never "issues."
   - Hands-on product and implementation deep-dives — how a specific team
     actually built or deployed something, at the level of what they did and
     what broke (the Latent Space ChatGPT Work entry). Matthew asked for more of
     these in Pulse. They lean toward Playbook territory; keep them here anyway
     when they carry a market or strategy read, and leave pure how-to-build
     tutorials to the Playbook.

9. Adjacent and tangential developments. The second-order stuff: AI's effect on the
   broader economy and labor, notable moves in markets and business that connect
   back to AI or to operating, and the occasional non-AI development that is simply
   worth an operator's attention. Use judgment, but err toward including a strong
   tangential item over forcing a weak pure-AI one.

## Sources to prioritize

Lead with primary sources, and mean it. When a person or company posts a
specific thing — an essay, a blog post, a filing, a paper, a model card, an X or
LinkedIn post — go find and read that primary source and cite it directly. Do not
cite a secondhand article about it (a Fortune or TheStreet write-up of Satya
Nadella's essay is the anti-pattern). Secondary coverage is only for supplementing
the primary or for when no primary exists. If the primary cannot be found, say so
rather than passing off the secondhand version as the source.

Starter set, refine as I learn which ones earn it:

- Major lab newsrooms and blogs: Anthropic, OpenAI, Google DeepMind, Meta AI,
  Mistral, and peers.
- Official blogs for the big infrastructure players: Nvidia and the major cloud
  providers.
- For the money: reputable deal and funding coverage (The Wall Street Journal,
  The Information, Bloomberg, Reuters, CNBC) plus primary filings where they exist.
  WSJ note: I can read WSJ headlines and snippets via search and cite them, but
  full articles sit behind a paywall I cannot legitimately get past with these
  tools — do not use paywall-bypass mirrors, and do not store my login. When a
  specific WSJ article is load-bearing for an item, flag it and I will paste the
  text; otherwise cite from the search snippet and note the limit.
- High-signal Substacks and independent analysts. AI and ecosystem: Latent Space
  (swyx and Alessio Fanelli, latent.space) for AI engineering at the practitioner
  level — a primary source, both its written posts and its podcast (see the
  fuller entry under "AI-focused shows"), Interconnects
  (Nathan Lambert) for the model and open-weight scene, ChinaTalk (Jordan
  Schneider) for US-China AI and chips, Import AI (Jack Clark) for frontier and
  policy, SemiAnalysis (Dylan Patel) for chips, datacenters, and compute economics
  (promoted Jun 2026 — the money-and-engineering read on the AI supply chain),
  The Diligence Stack (Ben Bajarin, Creative Strategies, thediligencestack.com)
  for analyst-grade deep dives connecting semiconductors, datacenter
  infrastructure, cloud, models, and enterprise AI adoption (promoted Jul 2026,
  positioned as diligence support with no price targets, a complement to
  SemiAnalysis), One Useful Thing (Ethan Mollick) for practical, operator-level
  AI use, and Every
  (Dan Shipper, https://every.to) for hands-on, first-hand, falsifiable testing of
  AI tools and models rather than secondhand commentary.
  Finance and the tech-finance seam (the tangential angle I want): The Diff (Byrne
  Hobart) for the finance-meets-strategy intersection, The Generalist (Mario
  Gabriele) for deep dives on companies and business models, Net Interest (Marc
  Rubinstein) for financial-sector plumbing, Money Stuff (Matt Levine) for markets
  with everything connected, Noahpinion (Noah Smith) for economics and policy.
  Stratechery (Ben Thompson) sits across both. Prune this list as I learn which
  ones earn their place.

Treat social posts and aggregators as leads to verify, not as sources to quote.

The lists here are a floor, not a ceiling. Cover all of them, but do not stop
there: research the open web freely, follow leads to sources not on these lists,
and surface anything genuinely relevant wherever it comes from. If you keep
finding a strong source that is not listed, flag it so I can add it.

Special weight on the perspective layer — Substacks, podcasts, and YouTube alike.
These are where writers and speakers spell out what they are actually seeing, and
they are co-equal top-tier sources for the brief: no medium ranks above the others.
Substacks are the written analysis; podcasts and YouTube are the interviews and
discussion. All of them belong in every brief, not as occasional links. Scan the
listed ones every week without fail, and keep hunting for strong new ones beyond the
list. Their takes belong in the brief's "What people are saying" section, each
summarized with a point of view and given real depth, not buried as a passing
citation.

### Recurring voices (credential roster)

Backstage reference only — never render this list in a brief. It is a lookup
the pipeline reads FROM: when a person here is named anywhere in the brief,
pull their standing credential from this list and write it inline next to the
name. The research-digest credential rule governs how much a credential must
carry — role, organisation, what that organisation does, and what qualifies
them on the subject — so write entries here at that depth and let that rule set
the length, not this note. The list itself never appears as a section, a table,
or an appendix in the output — the reader sees only the inline clauses it feeds,
exactly like the source descriptions above inform sourcing without being
printed. Edit it as the rotation changes.

- Dean Ball — policy lead, OpenAI (joined Jul 2026); former AI policy advisor, Trump administration.
- Nathan Lambert — founder of a new nonprofit research lab (the Oct 14, 2026 a16z
  episode spells it "Trillium"); previously co-led post-training at the Allen
  Institute for AI, a nonprofit AI lab, where he helped build the open Olmo model;
  specialises in how models are refined after their initial training
  (post-training); writes the Interconnects newsletter.
- Dylan Patel — founder and chief analyst, SemiAnalysis, the research firm whose
  supply-chain and datacenter cost modelling the industry treats as a reference;
  writes on chips, compute economics, and datacenter buildouts.
- Ben Bajarin — CEO and principal analyst, Creative Strategies, a Silicon Valley
  technology research and advisory firm; writes The Diligence Stack on
  semiconductors, cloud, and enterprise AI adoption.
- Nathaniel Whittemore (NLW) — host and writer, The AI Daily Brief, a daily AI
  news and analysis show and newsletter.
- Kevin Roose — tech columnist, The New York Times; co-host, Hard Fork.
- Casey Newton — founder, Platformer; co-host, Hard Fork.
- Ethan Mollick — professor, Wharton; writes One Useful Thing on applied AI.
- Dwarkesh Patel — host, the Dwarkesh Podcast; long-form interviews with
  frontier-lab researchers and leaders, plus solo essays on AI trends.
- Marc Rubinstein — former hedge fund partner (Lansdowne Partners); writes
  Net Interest on financial-sector plumbing and market structure.
- Kevin Xu — hedge fund manager; writes Interconnected on Chinese AI and tech.
- Alex Karp — co-founder and CEO, Palantir Technologies, a company that sells
  data-analysis software to governments and large enterprises.
- Greg Brockman — president and co-founder, OpenAI; has led its engineering
  organization since 2015.
- Jasmine Sun — technology writer known for on-the-ground reporting on AI
  data-center communities and their political backlash.
- Zvi Mowshowitz — writes Don't Worry About the Vase, a long-running weekly AI-policy and
  model-release newsletter that closely reads lab documents and legislation.
- Ben Thompson — founder of Stratechery, a paid analysis publication on technology strategy
  and platform economics.
- Jack Clark — Anthropic co-founder; writes the Import AI newsletter.
- Anish Acharya — general partner at Andreessen Horowitz who invests in consumer AI
  products.
- Nicolai Tangen — CEO of Norges Bank Investment Management, Norway's sovereign wealth fund.
- Alex Rampell — general partner at Andreessen Horowitz; co-founded the payments
  company TrialPay (acquired by Visa); board member and investor at VGS.
- Terry Angelos — chief strategy officer, VGS (Very Good Security), which vaults
  payment-card numbers for merchants, neobanks and AI labs; former Visa executive.
- Pushmeet Kohli — Google DeepMind scientist who worked alongside John Jumper on
  AlphaFold, DeepMind's protein-structure prediction system.
- Gil Luria — technology analyst at the investment bank DA Davidson; calls CoreWeave
  the "subprime tranche" of AI.
- Torsten Slok — chief economist at Apollo, an asset manager.
- Dan Shipper — co-founder and CEO of Every, a media and software company that tests
  AI tools hands-on.
- Nick Cammarata — interpretability researcher at Goodfire, a startup that builds tools
  for looking inside AI models; previously did early interpretability research at OpenAI
  and co-developed the superposition theory he now disputes.
- Neel Nanda — leads interpretability work at Google DeepMind; the most-cited skeptic of
  Cammarata's "neurons are already clean" essay.
- Don Wilson — founder and CEO of DRW, a Chicago trading firm helping build exchange-traded
  futures on GPU rental prices.
- Dane Knecht — chief technology officer of Cloudflare, which sells website security and
  delivery services and sits in front of a large share of web traffic.
- Mark Levine — New York City Comptroller and investment adviser to the city's roughly
  $325 billion pension funds.
- Kelsey Piper — journalist who covers AI policy.
- Nathan Calvin — AI-policy lawyer at the advocacy group Encode.
- Alex Bores — New York legislator who has pushed state AI-safety rules.
- Emil Michael — Pentagon undersecretary, defense department.
- David Sacks — venture investor who advised the Trump administration on AI policy.
- Zvi Mowshowitz — (see above) writes Don't Worry About the Vase.
- Sam McCandlish — Anthropic co-founder and Responsible Scaling Officer, the executive who
  oversees its safety commitments.
- Arvind Narayanan — Princeton computer scientist who studies how slowly AI spreads through
  real organizations; co-author of "AI as Normal Technology."
- Noah Smith — economist and former Bloomberg columnist; writes Noahpinion.
- Stacy Rasgon — covers chip companies for the research firm Bernstein.
- Sergey Levine — UC Berkeley professor and co-founder of Physical Intelligence, which builds
  AI models that control robots; did foundational work on reinforcement learning.
- Tanay Jaipuria — partner at Wing VC, an early-stage venture firm; writes Tanay's Newsletter.
- Louis Lehot — partner at the law firm Foley & Lardner; writes on venture and IPO deals.
- (extend: Levie, Armstrong, Andreessen, Karp, Isenberg, Wildeford, Azhar,
  and others as they recur — one clause each.)

### Terms to gloss (glossary roster)

Backstage reference, exactly like the recurring-voices roster above — never
rendered in a brief. `scripts/check_prose.py` reads this list and flags any term
on it that appears without an explanation nearby, as a backstop to the judgment
call, never a replacement for it.

**This list is a floor, not the definition of what needs glossing.** Any term the
reader does not already own qualifies, listed or not — house-writing-style rule 3
governs, and it is universal. A term being absent from this list is not
permission to leave it unexplained. The list exists so recurring terms cannot
slip through by inattention, not to bound the job.

**Vocabulary only — no companies.** Companies are deliberately not listed here.
Every company named in a brief needs what it sells, to whom, and why it is in
the story (house-writing-style rule 3), and that applies to companies nobody has
heard of yet, so a list would always be behind. Companies are enforced instead
by the per-item enumeration in research-digest step 7, check 2. This roster
covers vocabulary, which a list handles well: the words below are not
capitalised and cannot be spotted structurally, and the AI vocabulary changes
yearly rather than weekly.

This list never bans a term. Using the real word is the point: CLAUDE.md's
jargon rule says to use it and gloss it in a few plain words the first time, so
the vocabulary builds over time. The checker flags an UNGLOSSED use, never the
use itself. A gloss counts whether it is a parenthetical, a comma-clause, an
em-dash aside, or its own sentence — parentheses when it runs a clause or two,
its own sentence when it needs more room.

Extend this list every run, not only after a complaint: as part of writing the
brief, add any term of art it introduced that is not already here. The floor
should rise weekly. The Aug 8 brief is the case for this — the checker reported
zero unglossed terms while "high-risk system obligations," "automated research,"
"AlphaFold-scale," and "less-verifiable domains" all went unexplained, because
none of them were on the list yet.

- Model and training terms: parameters, context window, mixture of experts (MoE),
  open weights, distillation, fine-tuning, post-training, reinforcement learning,
  attention mechanism, inference, tokens, quantization, synthetic data,
  synthetic bootstrap, system prompt, continual learning, reward hacking,
  artificial general intelligence (AGI)
- Agent and tooling terms: harness, scaffolding, sandbox, prompt injection,
  red-team, zero-day, agentic, orchestration, routing, MCP, skills, guardrails,
  neurosymbolic AI, ontologies
- Benchmarks and evaluations: SWE-bench, Terminal-Bench, FrontierSWE, DeepSWE,
  Humanity's Last Exam, ARC-AGI, Intelligence Index, EQ-Bench, ExploitBench,
  Exploit Gym, Elo
- Business and market shorthand: neocloud, hyperscaler, capex, run rate, ARR,
  take rate, wrapper, moat, regulatory capture, captive demand, black box,
  forward-deployed engineer, industrialization of software, legacy migration,
  vendor financing, switching costs, buying intent
- Hardware: TPU, GPU, ASIC, accelerator, inference chip, HBM
- Policy and regulatory: high-risk system obligations, safe harbour, voluntary
  framework, export controls, notified body, conformity assessment
- Added Aug 2026 from unglossed uses: automated research, recursive self-improvement, verifiable domains, AlphaFold, reward hacking, alignment,
  containment, eval harness,
  free cash flow, circular financing, public benefit corporation (PBC)
- Added Aug 15, 2026 from unglossed uses: chain of thought, grader (in the
  reinforcement-learning sense — the evaluator that scores a model's output),
  securitization, Preparedness Framework, model weights
- Hardware and infrastructure terms: high-bandwidth memory (HBM),
  behind-the-meter power, Compute Express Link (CXL), tensor processing unit
  (TPU)
- Added Aug 29, 2026 from unglossed uses: neural operator, Fourier transform,
  grader-seeking, flops (floating-point operations per second), speculative
  decoding, agent harness, scaffolding
- Added Sept 5, 2026 from unglossed uses: autoformalization, proof assistant
  (Lean), world model, embedding model, retrieval, revolving credit facility,
  cloud secrets manager, administrator access
- Added Sept 12, 2026 from unglossed uses: Millennium Prize problem,
  preference cascade, vendor-financing structure (a supplier extending
  favorable terms to lock in a buyer's future purchases), behind-the-meter
  power (confirmed still needs the gloss despite being listed below — kept
  glossed at first use every week per the standing rule)
- Added Sept 19, 2026 from unglossed uses: agent swarm, botnet, classifier
  (a model trained to sort input into a fixed set of categories or scores,
  rather than generate open-ended text), diffusion (an AI architecture that
  generates many words in parallel rather than one at a time), open-endedness
  (AI systems designed to keep generating genuinely novel behavior rather
  than converging on one fixed solution), context compaction (summarizing an
  AI agent's earlier conversation to free up space in its working memory)
- Added Sept 26, 2026 from unglossed uses: harness (the software wrapper that
  decides what tools, memory, or context a model is allowed to use while
  being tested — the same benchmark can score very differently under
  different harnesses), benchmaxing (training or tuning a model specifically
  to score well on a public benchmark rather than to perform better in
  general), AI winter (a historical period where disappointed expectations
  about AI cause funding and interest to collapse — has happened twice
  before this decade), aggregation theory (Ben Thompson's framework for how
  internet platforms win by controlling the interface between users and a
  fragmented supply of content or sellers), reinforcement learning from
  human feedback (RLHF) (a training method that rewards a model for
  responses people rate as good)

- Added Oct 3, 2026 from unglossed or newly used terms: civil investigative demand
  (a formal, subpoena-like order for documents and testimony), Section 5 of the FTC Act
  (the FTC's authority over unfair or deceptive practices), safe harbor (a legal rule
  shielding conduct from liability if conditions are met), non-cancelable commitment and
  take-or-pay obligation (a payment owed whether or not the service is used),
  convertible financing (money that can convert into shares, marked up as the company's
  value rises, producing a non-cash loss), adjusted operating profitability (a
  company-defined profit measure), credit-default swap (insurance against a borrower
  defaulting), market breadth, roll-up (buying many small firms in a fragmented industry
  and merging operations), holding company, system of record (the master database a
  company runs on), human-in-the-loop (people check an agent's work until trusted),
  cost per task versus price per token, effort setting (how long a model thinks before
  answering), cached input, judgment model (picks from a fixed list of answers instead of
  writing text), gated release, sparse attention, DRAM, SRAM, memory bandwidth, principal-
  agent problem, Bitter Lesson (general methods plus more compute beat hand-built
  structure), open-weight marketplace

- Added Oct 10, 2026 from unglossed or newly used terms: Unique Games Conjecture
  (a computer-science conjecture about approximating constraint puzzles), Dirichlet
  L-function / zero-free region (zeros of number-theory functions that govern prime
  spacing), Hodge Conjecture, Millennium Prize problem (one of seven $1M Clay Institute
  problems), Lean / proof assistant (software that mechanically checks proofs),
  Moravec's paradox (tasks hard for people can be easy for machines and vice versa),
  matrix-multiplication exponent, gross versus net revenue (counting partner-channel
  sales before or after the partner's share), annualized revenue / run rate, pre-money
  valuation, private credit (loans made by asset managers outside banks), special
  purpose vehicle (SPV) lease-back, mixture of experts / active parameters,
  Terminal-Bench v2.1, SWE-bench Verified, OSWorld, hallucination rate (AA-Omniscience:
  how often a model guesses wrong instead of abstaining), output tokens per task,
  tokenizer, mask set (stencils used to print a chip), lithography, guard banding,
  X-ray diffraction, harness (as moat), AI gateway / model-routing service,
  OAuth-style agent protocol

- Added Oct 17, 2026 from unglossed or newly used terms: tranche (a layer of a loan;
  senior is repaid first, junior pays more), coupon (annual interest rate on a bond or
  loan), yield / implied rate (return implied by a bond's price), convertible debt,
  unsecured notes, backlog (contracted future revenue), take-private (buying out a
  listed company's shareholders), written consent (controlling holders approve a deal
  without a vote), clean-room (rebuilding a product's behavior without copying its code),
  headless (software that agents call directly instead of clicking through a website),
  open banking, chargeback (card network refunds a customer when a merchant fails to
  deliver), agentic token (a card-network credential issued to an agent with a spending
  cap), wallet (a service that stores payment credentials), civil investigative demand
  (already listed), tokenizer, Active Memory / Active Focus (Meta's agent features),
  defender's window (period in which the best AI cyber tools reach defenders first),
  formal verification (mathematical proof that software has a property), distillation
  (already listed), junior tranche, EUV lithography, hallucination rate (already listed)

- Added Oct 24, 2026 from newly used terms: defender's window (period when the best AI
  cyber tools reach defenders before attackers), CVSS (the 0-10 severity score for
  software flaws), mod_php (PHP running inside the web server), WAF (web application
  firewall: filters malicious web requests), patch vs deployment gap, fair-value
  measurement (marking financial instruments to current value, so a rising valuation
  produces a paper loss on convertibles), super-voting shares, non-voting share class
  (Class C), preemption (federal law overriding state law), 501(c)(3), LLC, futures
  contract / strip / forward vs spot, basis trade, crack spread and crunch spread,
  superposition, neuron / detector, polysemantic, interpretability, Model Context
  Protocol server, personal agent, retention, node (a chip-manufacturing generation),
  yield (share of chips on a wafer that work), High-NA EUV, backside power,
  multi-patterning, foundry, Entity List, Trainium, hurdle rate, barbell demand,
  post-training.

- Added Oct 31, 2026 from newly used terms: Form S-1 (registration statement filed with the SEC before an IPO), controlled company (Nasdaq exemption when founders hold over half the votes), dual-class / Class F share (voting share with no economics), SAFE (simple agreement for future equity), net revenue retention (revenue from a customer group now divided by their revenue a year earlier), recursive self-improvement (RSI), DNS tunneling (hiding data inside address lookups), covert channel (leaking signals through shared hardware such as a processor cache), offline world (cached copy of the web for training with no live access), FrontierCode 2.0, Terminal-Bench-Science, HLE-Diamond, private test set, contingency fee, rainmaker, wind-down versus Chapter 11, personalized / surveillance pricing (first-degree price discrimination), pull request, OSWorld.

- Added Nov 7, 2026 from newly used terms: S-1/A (amended registration statement), Responsible Scaling Policy (Anthropic's rules tying safeguards to capability thresholds), recursive self-improvement threshold (a year of progress equal to two at the 2018-2024 pace), GDPx (SemiAnalysis's 11-domain agentic benchmark), pass@1 (share of tasks passed on the first try), safety classifier (filter that blocks answers judged dangerous), sandbagged (scores depressed by refusals), MATH-500, IFEval, EBITDA, force majeure, charter amendment, moratorium, metered pricing versus flat subscription, personal agent.

- Added Nov 14, 2026 from newly used terms: Entity List (already used; Commerce blacklist), remote-access loophole (renting export-banned chips in data centers outside China), key-person risk, concurrent private placement, Class N (non-voting) stock, greenshoe, fully diluted valuation, terminable (a contract either side may end), investment-grade rating, credit event, effort setting (low to max), sub-agent, Remote Labor Index (CAIS/Scale test of real freelance projects), ARC-AGI-3, Bug Hunt Bench, HoneyBench, formal verification, Lean, specification (the precise statement of what is to be proved), side channel, decision model (scores fixed choices instead of writing text), reinforcement learning environment, supervised fine-tuning (SFT), training loss, coordination costs, Millennium Prize problem, transformer, points per dollar.

- Added Nov 21, 2026 from newly used terms: concurrent private placement, controlled company, lock-up, fully diluted, deferred revenue, customer prepayment, debt-to-assets ratio, interim final rule, end-use control, total processing performance (TPP), AI Diffusion Rule, indemnity, embedded assessment, reinforcement-learning run, cost per successful task, model gateway, router, AA-Briefcase, Bug Hunt Bench, FrontierML, superintelligence, MCP server, interpretability, digital twin.

- Added Nov 28, 2026 from newly used terms: 8-K, presumption of denial, short covering, Form 12b-25, 10-Q certification, Form 4, S-1/A (amended registration statement), Generalized Riemann Hypothesis, Dirichlet L-function, Mathlib, axiom (in Lean), sorry (Lean's unfinished-step marker), kernel / proof checker, VP versus VNP, permanent versus determinant, Exponential Time Hypothesis, Polymath project, handoverism, Jevons paradox, price elasticity, shadow traffic, time to first token, verifier, looped transformer, side letter, credit-default swap.

- Added Dec 5, 2026 from newly used terms: Form 12b-25 (late-filing notice), material weakness, internal control over financial reporting, tone at the top, non-reliance (on a prior controls opinion), transshipment, pretraining, embedded evaluator, waiting period (on recursive self-improvement), perplexity, monitorability, FLOPs (training-compute count), compute threshold, post-quantum cryptography, lattice, ML-KEM / ML-DSA, quasipolynomial, elliptic-curve cryptography (P-256, Curve25519), RSA, hybrid key exchange, CNSA 2.0, cryptographic agility, context exhaust, Model-as-a-Service, revenue-share licence, on-chip memory (SRAM), conversion rate, agentic commerce, cart construction, router (model router), self-preferencing.

- Added Dec 12, 2026 from newly used terms: elliptic-curve cryptography (ECC), cryptocurrency wallet (app holding the keys to crypto), first-look rule, terms-of-service regulation (state action), know-your-customer for model downloads, abc conjecture, effective (a proof that gives a computable bound), Vojta's conjecture, Lean statement with `sorry`, persistent mode (a model working on one task for hours), native audio/video perception, arbitrary code execution, evaluation awareness, output tokens per task (incl. hidden reasoning), time-discounted revenue, "reasonably possible" (loss-contingency threshold), derivative suit, retention grant, upfront contract payment, tranched funding, bond spread (basis points over high grade), equipment lease with upfront rent, de-harnessing, outcome-based pricing, agent context interoperability, CFIUS.

- Added Dec 19, 2026 from newly used terms: preliminary injunction, abnormally dangerous / ultrahazardous activity, strict liability, escrow (in a purchase agreement), superintelligence (in the Doral Declaration's usage), guardrails, conjecture (claim with strong evidence but no experimental confirmation), wet-lab validation, contract research organisation, rubric grading by a model, lock-up expiry, index inclusion / forced index buying, free float, penetration test, restricted-access release (vetted tier), live / full-duplex voice model, labour share of income, long-term unemployment, IP margin, commodity pricing (markup over cost), capacity backstop, workslop, token budget.

- Added Dec 26, 2026 from newly used terms: restricted versus covered integrated circuit (S. 6088's two chip tiers), key chokepoint equipment, servicing (of lithography tools), unanimous consent, rogue internal deployment (an unmonitored agent with broad access), blocking filter versus after-the-fact monitoring, management override, safety case (evidence that must be approved before an experiment runs), agent ensemble, pretraining block, tokenizer, compute multiplier (an algorithm gain that cuts the chips needed), revenue-share model access, residual value, consent decree, reverse acquihire (license plus hire), change of control, effort level, cost per task, decision model, community-benefit agreement, second-order effects.

### Video and podcast sources

These are the commentary layer, not a headline feed. Their value is not breaking
news (the articles, Substacks, and AI Daily Brief cover that). It is what people
are saying: the themes, the arguments, the interview takeaways, the context around
the week's events. Scan them every week even when nothing "breaks" from them. The
last run skipped this entirely because the news was already covered elsewhere, and
that is exactly the mistake to avoid: the point of these is perspective, not events.

How to use them:

- Scan each show's episodes inside the window. Several (especially the markets
  shows) cover plenty that is not about AI; pull the AI-relevant or
  operator-relevant discussions and skip the rest, but actually look at each one.
- For anything worth surfacing, give me the take: "On [show], [person] argued X,"
  with a sentence or two of what they said and why it adds context. Cite the
  episode. These belong in the "What people are saying" section of the brief.
- Read them via transcript, and prefer a transcript site over YouTube captions,
  which are unreliable to fetch. Check podscripts.co first (URL pattern
  podscripts.co/podcasts/<show-slug>), with Tapesearch or Metacast as backups, plus
  the AI Daily Brief web editions and any transcript a show publishes itself. Look
  the show up, find the in-window episodes, and read those transcript pages. If a
  show genuinely had nothing relevant, or you could not find a transcript this
  week, say so in the coverage note rather than skipping silently.

AI-focused shows:

- The AI Daily Brief (Nathaniel Whittemore), https://aidailybrief.ai and
  https://www.youtube.com/@AIDailyBrief : daily AI news plus analysis, and one of
  the best secondary maps of the week. Read EVERY daily edition in the window — one
  per day, do not sample just a few — and read the web/markdown edition (NLW's own
  structured write-up, via the agent.json feed -> e/<date>.md), not the audio
  transcript; the web edition is denser, cleaner, and fewer tokens. Use it as a
  lead-finder: it tells you much of what happened across the week, so for stories it
  surfaces that earn a place in the brief, go find the PRIMARY source (or other
  independent coverage) and build the item off that where one exists. Two caveats,
  both important: it is NOT the only map — cross-check it against the other
  discovery sources (WSJ and other headlines, the Substacks, YouTube, and the
  podcasts) so a story it misses does not slip through. And the AI Daily Brief is
  itself a good, citable secondary source — cite it on the Source line where it
  backs a point or for NLW's own analysis; prefer the primary when one exists, but
  sourcing the AI Daily Brief is fully allowed and encouraged.
- No Priors (Sarah Guo and Elad Gil), https://www.youtube.com/@NoPriorsPodcast :
  investor and founder lens, where AI is headed and how it reshapes businesses.
- a16z Podcast (Andreessen Horowitz), https://www.youtube.com/@a16z, transcripts at
  https://podscripts.co/podcasts/a16z-podcast : venture and operator view on AI and
  tech, and where the firm thinks value is forming.
- Dwarkesh Podcast (Dwarkesh Patel), https://www.youtube.com/@DwarkeshPatel : long,
  deep interviews with frontier-lab leaders. Mine it for understanding what the
  technology is and where it is going.
- Greg Isenberg, https://www.youtube.com/@GregIsenberg : startup ideas and using
  AI to build and grow a business. Strongest feed for the idea-generation and
  operator lens.
- Hard Fork (New York Times), https://www.nytimes.com/column/hard-fork : hosts Kevin
  Roose and Casey Newton left after a Sept 18, 2026 farewell; the feed continues with
  interim hosts (Max Reed with Erin Griffith and Mike Isaac as of Nov 2026). Their
  successor show, Machine Gods (Machine Gods Media, licensed to NPR, twice weekly;
  transcripts at npr.org/machinegods), is LIVE as of Oct 2026 — scan both feeds.
- Stratechery / Sharp Tech (Ben Thompson), https://stratechery.com : strategy,
  platform economics, and market structure.
- The Cognitive Revolution (Nathan Labenz), https://www.cognitiverevolution.ai :
  technical interviews with AI researchers and builders at the frontier, hosted by a
  practitioner who runs his own AI company. Strongest for the build-real-fluency
  mandate — how the technology actually works, not just product news.
- Latent Space (swyx / Shawn Wang and Alessio Fanelli), https://www.latent.space —
  A PRIMARY SOURCE (promoted Jul 2026, Matthew's call: he rates it highly and
  wants it leaned on, not merely scanned). Two distinct streams, and both belong
  in the brief: the PODCAST, wired into fetch_transcripts.py as `latent-space`
  with full transcripts (it ships roughly twice a week, so expect two or three
  in-window episodes and cover the AI-relevant ones rather than picking one), and
  the WRITTEN Substack posts at latent.space, fetched directly like the other
  Substacks. AI engineering at the practitioner level: pull its AI-market, model,
  and builder-trend discussions and leave the deep how-to-build tutorials to the
  Playbook. Where it has something on a story the brief is already covering, it
  is a citable source for that item, not only a "What people are saying" entry.
- AI Engineer (YouTube channel), https://www.youtube.com/@aiDotEngineer : talks and
  keynotes from the AI Engineer World's Fair and Summit, where practitioners present
  how they actually build with AI (e.g. the "Field Guide to Fable" talk). Pull the
  transcript of any in-window talk worth surfacing.

Markets, finance, and business shows (the tangential and cross-domain angle; not
every episode is about AI, so pull the ones that are or that touch operating):

- Odd Lots (Bloomberg, Joe Weisenthal and Tracy Alloway),
  https://www.bloomberg.com/oddlots : deep dives on markets and how things work.
  Strong for the economics-ripple lens. Bloomberg publishes transcripts.
- In Good Company (Nicolai Tangen, Norges Bank Investment Management), transcripts
  at https://podscripts.co/podcasts/in-good-company-with-nicolai-tangen : interviews
  with CEOs and investors on how big businesses and markets work.
- BG2 Pod (Brad Gerstner of Altimeter Capital and Bill Gurley of Benchmark),
  https://www.bg2pod.com : biweekly, numbers-driven analysis at the AI-and-markets
  intersection from two working investors who actually allocate capital. Strong for
  the finance lens — AI capex, circular-revenue and hidden-leverage scrutiny.
Dropped from the weekly podcast scan: WSJ What's News, FT News Briefing, and
Bloomberg Talks. The WSJ daily-news podcast is short headline audio and not worth
the tokens for a weekly brief. WSJ still counts as a written/journalism source for
article research (see "Sources to prioritize" above) — just not as a podcast.

Optional and heavier: Acquired for occasional company deep dives, All-In for
markets and venture chatter (more punditry, lower signal-to-noise).


## What has already been covered

Tracked in `MEMORY.md`, not here, since it changes from week to week. The agent
reads it to avoid repeating news it already reported, and updates it after each
run. Keep this config to what to look at; let `MEMORY.md` hold what has already
run.

This governs COVERAGE, not explanation. It is not a licence to skip a gloss:
terms are explained for the standing reader profile every week, however often
they have appeared before (house-writing-style rule 3, settled Jul 26, 2026).

## Flag for me

- Anything that changes how I should think about starting, buying, or running a
  business, or about bringing AI into one.
- Anything sitting at the intersection of AI and finance or law.
- Clear hype or overclaiming. Call it out rather than passing it on.
