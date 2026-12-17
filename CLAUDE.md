# Inside Racing Automation — project notes

## Inputs
Everything lives in `inputs/` under stable filenames. The production team
overwrites a file and reopens its page; nothing else changes.

### Vic Calendar is split by month
The Victorian calendar is supplied as one workbook per month, named with a
" - mmm yy" suffix:

    inputs/Vic Calendar - Sep 26.xlsx
    inputs/Vic Calendar - Oct 26.xlsx

`parsers/chart.js` `loadCharts()` finds them, sorts them chronologically and
reads them as one continuous chart. **Always process these in chronological
order, never in filename or discovery order.** It probes from one month before
the edition month (taken from `edition` in Edition Settings) through thirteen
months after, warns on a gap in the sequence, and falls back to a single
unsuffixed `Vic Calendar.xlsx` if no suffixed files are found. Month
abbreviations are title-case three-letter: Jan, Feb, Mar … Sep, Oct, Nov, Dec.

If other inputs start arriving split by month, follow the same pattern: same
suffix format, chronological sort, gap warning.

### The cover photograph is an input
`inputs/Cover.jpg` is the month's cover photograph, overwritten each edition.
These arrive at full camera resolution (6516×7385 in October), which is far too
heavy to composite on every page relayout, so the pages load a derivative:
`assets/photos/cover.jpg` at 5000px on the long edge. **Regenerate the
derivative whenever `inputs/Cover.jpg` changes** — the pages never reference the
original. The framing enlarges the hero (1.72× in October), so the derivative
must carry about 300ppi at that scale: at 1800px October printed at 108ppi and
went out grainy, and 2600px would only have reached 156ppi. The bake is 5000px
at JPEG quality 0.92, and the console warns when the printed figure falls below
250ppi.

`parsers/cover-frame.js` frames it. **The photograph starts at the foot of the
masthead, not at the head of the page**, and runs to the page foot; the strip
left above it is painted in a colour sampled from the picture's own top edge, so
the sky reads as continuous behind the wordmark. Nothing in the picture can
therefore cross the header, whatever it holds and however it measures.

That is deliberately structural, not measured. Two editions ran with the horse's
head under the wordmark while the framing was solved from a reading of where the
subject's leading edge sat: a frame whose crop is driven by its height has no
vertical overflow left to slide at all, and where there is overflow the amount
to slide depends on getting that edge right — which an energy scan does not do
reliably on a frame filled with one large subject. **Never restore a framing that
puts the photograph behind the masthead and relies on a measurement to keep the
subject clear.**

The photograph always **fills** that window, edge to edge and masthead foot to
page foot. Printing it under size instead only opens a band of flat sampled
colour under the wordmark, which reads as a mistake however well the colour is
matched.

The measurement does the job it is good at: sizing the subject and placing it in
the space that is free.

- The **hero** runs from the subject's leading edge (the first row carrying
  detail) to the foot of the interest band. Sizing off the interest band alone
  measures a horse from the shoulder down, and a frame given deliberate
  headroom then prints as mostly sky.
- The hero is enlarged to fill about 82% of the clear depth, and **further if
  the teaser strip demands it**: with the picture's foot on the page foot, only
  what lies below the hero in the frame separates the hooves from the strip, and
  only a larger picture opens that gap. Where the width cap and the teaser
  disagree, **the teaser wins** — an inch lost off the sides is ordinary for a
  cover, a horse standing on the teaser strip is not.
- Down the page the hero is **centred in the clear space**, not aimed by its
  energy centroid, with 18pt held at each end. The centroid sits wherever detail
  is heaviest — the crowd, the grandstand glass — and the keep-band then drags
  the crop to one limit.
- Across the page, column energy is measured **over the hero's own rows and at a
  tighter share**, and that band is centred. Whole-frame column energy cannot
  find the subject sideways: a grandstand runs the full depth and carries more
  detail than a horse, so its band starts hard at the left edge and the crop
  took the horse's hindquarters off the page.

An enlargement is expressed as the element's own size with the page cropping it,
never as `object-position` inside a window-sized box — `cover` recomputes its
own fit inside whatever box it is handed, so an enlargement written that way is
silently discarded and the picture prints at plain cover scale.

### Jumps arrives as three files on three rhythms
`inputs/Jumps Racing Program.xlsx` is the whole season, one row per jumps
meeting, with paired description/prizemoney columns for maiden hurdle,
restricted hurdle, open hurdle, restricted steeplechase and open steeplechase.
It is replaced once a year, not monthly. `parsers/jumps.js` keeps only the
edition month. Two shapes in the sheet matter: a meeting with two races of one
class runs onto a second row with the date and venue merged, which reads as a
row with no date and no venue and belongs to the meeting above; and a row with
a venue but no races is a trials or schooling day, kept out of the chart and
checked against the trials file instead.

`inputs/Jumps Trials.csv` holds the individual trial races, one row each, and
`inputs/Jumps Prizemoney Breakdowns.csv` holds the standing tiers. Both are
tab-separated with a header row, and both are meant to be edited by hand — the
breakdowns change rarely but must stay editable.

### Picnics is one workbook, one sheet per season
`inputs/Picnic Program.xlsx` keeps a worksheet per season ("2026 - 27", "2025-26",
"2024-25") and is replaced yearly. `parsers/picnics.js` reads every sheet and
filters by date, so a range crossing a season boundary needs no special
handling and past seasons drop out on their own. The section prints **everything
from the edition month onwards**, not a fixed horizon, so it runs to as many
pages as that takes — the 2026-27 season is 32 meetings over two pages. Passing
a month count to `loadPicnics` narrows it if that is ever wanted.

A meeting offering two or three races of one kind runs onto further sheet rows
with the date and venue merged, which reads as a row with no date and no venue
and belongs to the meeting above. The printed cell divides equally between them.
The eligibility notes at the foot of the sheet ride under the table, on the last
page when it has room and on a page of their own when it has not.

### Race programs take four optional team sheets
`parsers/programs.js` puts these over the export, each matched on date and
venue (sponsor optional; dates day-first). All optional; a header-only sheet
or a missing file changes nothing. Unmatched rows inside the edition window
warn; rows for later months are noted and left.

- `inputs/Add Twilight in Race Program.xlsx` — Date, Venue. Prints (TWILIGHT)
  where (NIGHT) sits.
- `inputs/Race Program - Race Name Updates.xlsx` — Date, Venue, Race No, Race
  Name. Replaces the export's name (a bare HANDICAP).
- `inputs/Country run as Metro.xlsx` — Date, Venue. Heading prints red (metro).
- `inputs/The Valley Transfer meetings.xlsx` — Date, Venue. Prints "THE VALLEY
  AT" before the venue.

**A grey bar with no class prints "Open"** — permanent rule. The export's
`race_conditions` carries age and class together ("3YO & Up BM66"), so a cell
that is blank prints "Open", and one holding only an age and sex ("3YO & Up",
"3 & 4YO", "3YO & Up F&M") has " Open" appended. Applied at render so an older
bake gets it too.

## The assembled edition renders from a bake, not the inputs
`Inside Racing Edition.dc.html` and its part files read `data/edition.json`,
which holds the parsed result of every input. Reading seventeen inputs live
takes too long for the PDF export, which snapshots a partly built document.
**Re-bake `data/edition.json` whenever an input changes** — the individual
section pages read the inputs directly and are the place to check a change
before baking.

## Pagination is an output, not a setting
Folios are never typed into Edition Settings. `parsers/pagination.js` holds the
printed running order and adds up the pages in front of each section. Fixed
sections declare their extent; flowing sections (deadlines, chart, race
programs, agents, picnics, jump-outs and flat trials, race series, the
industry notice and the stewards’ room) call `report(id, count)` after laying
out, which caches to sessionStorage so other pages pick up the real count.

No section clips. Copy or tables longer than the page run onto a further page:
the trials go four meetings to a row, the series blocks alternate down two
columns until both are full, and the two notice documents break between
paragraphs with no heading left stranded at a page foot. Depth is estimated
from each style’s printed metrics rather than measured, so the pages can be
worked out before layout. Any `page_*`
row left in the workbook is flagged as stale and overwritten.

## Conditional sections
Five sections are conditional, all Yes/No in Edition Settings and all set from
the producer console. When a flag is No the section takes no pages, the contents
page drops its row, and everything after it moves up.

`jumps_included` and `picnics_included` default **out** — they run in their
seasons, and the console proposes Yes for the months that usually carry them.

`notice_included`, `stewards_included` and `rules_included` default **in**: the
Industry Notice, From the Stewards' Room and Rules and Notices run in most
months, so a blank or missing setting reads as Yes. Never let a blank drop these
— an edition built before the toggles existed has no value for them. Switching
one off also stops the run looking for its .docx, so no awaiting-copy warning
is raised for a section that was deliberately left out.

## The entry deadlines export is mechanical; the printed section is not
`inputs/Entry Deadlines.csv` is a six-days-out calculation. Two workbooks the
team keeps by hand sit over it, both read by `parsers/deadlines.js` in the same
call as the export, both optional:

- `inputs/Feature Race Deadlines - Entry Deadlines.xlsx` — Date, Race, Stage,
  Time, Meeting date. The real feature schedule, which runs through late
  entries and staged acceptances the program file cannot know. **Where the
  sheet has rows they replace every feature race line the export produced** —
  otherwise a race prints twice, once on its real date and once six days out.
  A date the export never listed becomes a day of its own, which is how the
  Melbourne Cup's final acceptance reaches 31 October. Stages print
  latest-first, as the published edition sets them.
- `inputs/Meeting Corrections - Entry Deadlines.xlsx` — Date, Heading, Meeting
  as supplied, Print as, Time. For the ordinary lines: a trials meeting prints
  without its sponsor, or a time the export has wrong.

**The export's `date_order` column is month-first** (`8/3/2026` is 3 August),
so the date is read off the printed heading — "Monday, 3 August" — with the
year taken from the numeric column. One October export arrived day-first, so
both are accepted; never trust the numeric column's order alone.

A sheet left over from another month reads as every date missing, and the run
says so once rather than eleven times.

## Word documents arrive bold, not styled
`parsers/notices.js` reads block type from the paragraph style — Heading 1 for a
topic, Heading 2 for a sub-heading, Normal for body copy. In practice Integrity
Services and the Stewards set their headings **bold by hand**, which leaves the
whole document Normal and every heading invisible to a style test. So a
paragraph that is bold end to end, 90 characters or fewer, and not punctuated
as a sentence is read as a heading as well, and the run warns that styling it
Heading 1 would make it certain. An explicit Heading 1 always wins. This applies
to all four documents: the Industry Notice, Stewards Room, Rules Extracts and
the Division of Races Policy. **Never tighten this back to a style-only test** —
an October edition arrived with 26 unstyled paragraphs and printed as an
awaiting-copy panel because of it.

**The Industry Notice is the exception** (Jan 27 review): it follows its
document exactly, so only a paragraph styled Heading 1 is a heading there; a
paragraph set bold by hand prints as bold body copy. The Stewards Room, Rules
Extracts and Division of Races Policy keep the bold fallback.

**Underline needs an explicit `w:val`.** Pasted copy leaves
`<w:u w:color="000000"/>` on every run with no value, which Word shows as no
underline; read as single it underlined the whole January Industry Notice.

## Typography rules the markup asks for
These were set from the October review and are not preferences to re-litigate:

- **Class labels never break.** `0-56`, `0 - 56`, `BM 62`, `F&M`, `0-70+` hold
  together across a line break. A word joiner (`\u2060`, zero-width, no glyph)
  removes the break opportunity and a non-breaking space replaces a space
  inside a label, so nothing printed changes. `chAtomic()` in the edition files
  and `atomic()` on the chart page. **Make the text atomic before splitting it
  into words for the fit measure, never after** — split first and `0 - 56`
  reaches the rule as three separate words, nothing holds it together, and the
  column prints "0 -" over "56", which is how October's Murtoa cell went out.
- **A run of spaces collapses to one.** Some cells are typed `1200m  G2` where
  the column two over reads `1100m G2`; the spacing of a class after a distance
  is the same everywhere.
- **A cell the export wrapped in quotes is unwrapped.** The tab-separated files
  do not need quoting and mostly do not use it, but one October export quoted
  every cell, which printed the deadlines day headings as `"THURSDAY, 1
  OCTOBER"` and left the eyebrow reading `OCTOBER" - NOVEMBER" 2026`. The
  unwrapping is in `parsers/tsv.js`, so every tab-separated input gets it; a
  stray quote *inside* a cell is left alone, since a race name may carry an
  inch mark.
- **The chart's column heads are fitted to their boxes.** A label is held
  together with word joiners, so one wider than the column cannot break and
  overhangs the rule — `0-62/BM62,` did. `chHeadSize()` sets the head a half
  point smaller instead, and **the whole cell moves together**: a head of two
  or three lines at mixed sizes reads as uneven leading even when the leading
  is identical.
- **A whitespace-only run beside a VOBIS block is dropped.** Pulling the label
  out of its run only reaches the pieces of that one run; the workbook also
  leaves the newline as a run of its own, which arrives as an atom in its own
  right and printed as a blank line between VOBIS Silver and VOBIS Gold.
- **VOBIS labels start their own line, set bold**, as a block out of whatever
  run carried them — and **no blank line between one VOBIS type and the next**.
  The workbook leaves a newline beside the label; beside a block it would print
  as an empty line.
- **The chart's column heads are bold, on one leading** (8.4pt) whatever the
  number of lines in the cell.
- **Gotham Narrow Bold is a real face now** — `fonts/GothamNarrow-Bold.otf`,
  H&FJ 2.200 Pro, declared at weight 700 on every page. The hairline
  `-webkit-text-stroke` that stood in for it is gone; **never bring it back**.
  Bold is wider than Book, so `chFitSize()` measures at the weight the word
  will actually print — measured at 400 a bold race name reads as fitting and
  then overhangs its column.
- **A venue qualifier is capitalised** — CRANBOURNE (NIGHT), not (Night).
- **`OPEN 1701 AND OVER` prints as 1701M.** The workbook is left alone; the
  chart header normalises any bare distance before `AND OVER`.
- **No mid-word breaks in chart cells** — `hyphens:manual`, never `auto`.
- **Leading inside a chart cell is uniform.** The calendar export carries stray
  double newlines; any run of newlines collapses to one.
- **The chart grid stops clear of the footer.** `FOOTER_RESERVE = 40`.
- **No single line of a race carries into a new column.** When a column
  boundary would leave exactly one atom of a race on its own, one more atom is
  handed forward — unless that would empty the column.
- **A wrapped prizemoney breakdown puts its weight condition on its own line.**
  The column holds about 44 characters; past that, "Set Weights." is its own
  atom.
- **The trials spread across all four columns on the last page**, filled to the
  shallowest common depth that takes every remaining race, which also frees the
  depth the Division of Races Policy needs beneath them.
- Race series blocks sit 15pt apart, not 20pt and not 34pt. The packer
  constant and the rendered gap must stay the same figure.
- **The order of the race series does not matter; the space does.** Each
  column takes the deepest block still to place that will fit it, which closes
  the white space a fixed order leaves at a column foot. **The highweight
  schedule always prints last**, under the final series in the right-hand
  column.
- **The chart's country blue is `#2c9cd7`**, the same blue as the Entry
  Deadlines day headings (set from the v10 review; it replaced `#007ba8`), and
  the key swatch matches it. Column shading is
  `#f4fafd`.
- **The contents page carries a rule above the first row**, as the published
  edition does, and the accuracy note sets at 7.8pt directly under the last
  row's rule rather than adrift above the panel.
- **The Division of Races Policy is set to fit under the trials**: 17pt
  heading, 7.5pt body on 8.6pt. Its depth estimate and its printed styles are
  the same figures and must move together.
- **HR Assist runs on the page directly before the back cover**, baked by the
  console from `inputs/HR Assist.JPG` (reduced to 3508px, like the cover) —
  the page cannot load the input folder by path (whole-page artwork, exactly that filename — the
  site is case-sensitive). Booking `fullpage-1` in Ad Placements replaces it.

- **"Heat 1" never breaks, and an ampersand never ends a line.** `chAtomic()`
  holds Heat and its number with a non-breaking space and binds `&` to the word
  after it, so "VOBIS Silver & VOBIS Gold" cannot leave "&" on a line alone.
- **Bold in a chart cell belongs to the VOBIS label.** A bold run that also
  carries the race's conditions ("4YO & Up VOBIS Silver", bold end to end in
  the December workbook) prints the conditions regular.
- **The workbook's red is #FF0040 or #FF0000**; both read as the chart's red.
  FILLIES printed black in v10 because only #FF0040 was recognised.
- **The race programs export quotes a cell that holds a tab.** `parsers/tsv.js`
  reads quoted cells whole; a quote opens a cell only as its first character.
  Splitting on every tab shifted each later column right, which in v10 dropped
  the Acceptances, printed stray quotation marks and put PENALTIES and
  BALLOTING CONDITIONS in body slots, unbolded.
- **A race detail heading with no text under it is not printed.**
- **Entries and Acceptances are one atom.** A column break never falls between
  them; the pair moves together.
- **A bracketed series on a race name is dropped when the lines under it repeat
  it**: (MCC SERIES HEAT n) under an MCCS Series note, INGLIS (XTRA BONUS
  MAIDEN) under an Inglis Xtra Bonus note. `REPEATS` in `rpAtoms()` holds
  the pairs.
- **The series or bonus note under a VOBIS line starts a line of its own.**
- **Penalties, Balloting Conditions and Other Conditions may split across a
  column** so long as each column carries at least three lines of that text.
  **A page turn follows exactly the same rules as a column break**: a race
  may carry from column 4 onto the next page. The meeting-heading check runs last, after every rule
  that hands atoms forward.
- **The Entry Deadlines packer checks its own pages.** Once laid out, any
  column foot past the 30pt clearance re-cuts the section with the clearance
  raised by the overrun. The measuring rig's styles must match the printed
  rows; in v10 the group heading was measured at 7pt and printed at 7.5pt.
- **Official Flat Trials: 2YO and 3YO carry no dashes**, and "2YOTRIAL" gets
  its space back (`ageNoDash()` in `parsers/trials.js`).
- **Picnic table rules are all 1pt**, one colour (v10 review; they were
  0.75pt, which PDF viewers drew unevenly on screen). The cell dividers inside
  a meeting row use the same `RULE` in `pcPack()`.

- **An ampersand never starts or sits alone on a line in the chart.** It joins
  the end of what precedes it, at that text's weight: "VOBIS Silver &" over
  "VOBIS Gold & VOBIS Platinum". The workbook often gives the "&" a run of its
  own, unbolded, which printed it alone and regular in v11.
- **Both INGLIS (XTRA BONUS MAIDEN) and (INGLIS XTRA BONUS MAIDEN)** drop from
  a race name when the lines under it repeat Inglis Xtra Bonus.
- **Trial grey bars centre their text vertically**, conditions left and
  distance right, horizontal positions unchanged.
- **Notices carry the document's own formatting**: bold runs print bold,
  hyperlinks (and typed web or email addresses) print as links, and Word line
  breaks start a new line. `runsOf()` in `parsers/notices.js`.
- **The Industry Notice takes one contents row**, named after its first
  heading; the headings below it are sections of the same notice.
- **Race programs column rules stop at the deepest column** on a short last
  page, so the space under the copy is measured and offered as an ad panel
  (v15 p50). A page within 90pt of full keeps full-depth rules.
- **Filler ad panels are drawn again at print time**, so a late re-layout
  cannot send a page out without its bookable panel. The print hook is set
  when the page mounts, not when the settle timer first fires.

- **Every Highweight race and the Jericho Cup carry "For riders licensed to ride
  in jumps races"** on the line under "No allowances for Apprentices".
  `JUMPS_RIDERS` in `parsers/programs.js`, matched on the race name after the
  name updates are applied (v16 review). **Never add it twice**: the export
  sometimes carries it already, so every field of the race is searched for
  "licensed to ride in jumps races" first (v18).
- **`inputs/NOM ACCEPT REMOVE.xlsx`** — Date, Venue, Race No, Race Name. Drops
  the "Nomination $… Acceptance $…" line from the races listed; any declaration
  after it (Northern Hemisphere Bred Horses allowed…) still prints. Race Name is
  for the reader; the match is date, venue and race number. October lists the
  Caulfield Guineas, Thousand Guineas, Caulfield Cup, Cox Plate and Melbourne Cup.
- **Official Flat Trials: a dash inside brackets has a space either side** —
  (CL1 - CL2), (CL3 - OPN). A hyphenated word such as BLACK-TYPE is left alone
  (`bracketDash()` in `parsers/trials.js`).

## The summary chart's colour comes from the workbook
The venue name's colour marks metropolitan against country, and the meeting
block mixes 6pt and 9pt type. Both are read out of the workbook's own rich-text
runs, not applied by the template, so a month whose rows arrive unformatted
prints flat and `parsers/chart.js` warns "No venue colour on …". When a whole
month loses its styling, the workbook is the place to look, not the page.

## Advertising
`parsers/ads.js` holds the house-ad library, the bookable slots, the slot rules
and the count. House artwork lives as PNG under `assets/ads/` and
`assets/photos/` and recurs every edition; a new house ad means dropping
artwork there and adding a `LIBRARY` entry — `kind` is how it prints, `slots` is
where it may run, `enabled: false` benches one.

Month-to-month bookings are an input. `inputs/Ad Placements.xlsx` has three
columns: **Page number** (the page in the PDF, cover = 1), **Artwork file
name** (PNG or JPG in `inputs/ads/`) and **Run this ad?** (Yes/No, blank is
Yes), plus a "How to fill this in" sheet with sizes. Each row becomes slot
`page-N`. `applyFillers()` in the edition files places it once the edition has
laid out: a page carrying a standing position (`data-ad-fixed`: the contents
panel, the Jumps panel, a whole advertising page) takes it there, any other
page in the space it leaves over. PDF ads are exported to JPG at 300dpi first.
Booked artwork is never cropped and sits **centred in its space, with even white
above and below** (v18 p50). The producer drops the artwork in
`inputs/ads/`. `slot` is an id from `SLOTS` (`contents-panel`, `jumps-filler`,
`fullpage-1`) or `fullpage-N` for a signature padding page. A bare artwork
filename is resolved against `inputs/ads/`, then `assets/ads/`, then
`assets/photos/`, so house artwork can be named without a path. **A slot with
no row keeps its house ad; `enabled: no` runs it empty.** Missing artwork warns
and falls back rather than leaving a hole.

Two passes, because a booked full page changes the page count: `slotReport()`
prints the bookable slots with sizes in mm and px for the producer to fill the
CSV from, and pagination re-runs after the bookings are read.

Three placements, as the printed edition does it:

- **panel** — Stableline, in space the contents page does not use
- **filler** — Off The Track photo under a short section page (Jumps Program)
- **full page** — HR Assist, the page before the back cover, plus one bookable page in front of it when the count is odd

Full-page count is not fixed. The edition is published as a PDF, not
saddle-stitched, so it only has to **finish on an even page with the back
cover last**. HR Assist always sits directly before the back cover; when
content, HR Assist and back cover come to an odd count, one bookable page
(`fullpage-2`) runs in front of HR Assist. **Never pad an edition with a blank page — pad it with
advertising**, and never pad past the next even page.

Automatic fill: a page leaving more than 30% of its live depth empty is a filler
candidate (`hasBlankSpace`, `fillers()`), deepest gap first. The assembled
edition measures every page once it has laid out and draws a bookable panel in
what is left over, named after the folio it sits on — `page-26`. That name is
the slot id: put it in `inputs/Ad Placements.xlsx` against that page number with artwork and the panel
becomes the ad. The panel prints its own size in mm and pixels at 300dpi.

## Delivering a round of changes
Every change goes to two places in the same round: the project (`repo/`) and
the local clone at `Documents\GitHub\inside-racing-automation` on Simon's
computer, written straight into the clone rather than handed over as a zip.
Simon then commits and pushes from GitHub Desktop.

- Stage each clone file before writing it and write it back with the staged
  modification time as the guard, so an edit made in the clone is never
  overwritten.
- The clone uses LF line endings; keep them.
- **The PDF download prints `Inside Racing Edition-print.dc.html`, not the
  edition.** Whenever `Inside Racing Edition.dc.html` changes, rebuild the print
  copy from it in the same round: the edition plus the print-only parts (the
  colour-adjust style and print-probe script after the viewport meta, and
  `maybePrint()` called at the end of `componentDidUpdate`). V3 of the January
  2027 edition went out from a print copy a fortnight stale.
- When the session is not linked to Simon's computer, say so and fall back to
  a zip of the changed files.

## January 2027 review rules
- **The Riders' Agents reminder sits directly under the table**, 8pt below
  the last row, and moves with it.
- **The RMBL series prints after every other series and directly before the
  highweight schedule**, matched on "RMBL" in the title. Where it will not fit
  at the foot of the right-hand column, the series at the foot of that column
  move to the foot of the left-hand one, in print order, until it does; only
  then does it start a new page. The highweights may run onto a page alone.
- **Race series pack from measured depths.** Once laid out, every block is
  measured as printed and the section re-packed if that changes the layout,
  three tries at most. The estimate alone ran RMBL off the foot of p51.
- **A deadlines group's last line never starts a column alone.** It is pulled
  back using up to 12pt of the bottom clearance (`WIDOW_SLACK`), otherwise the
  line before it goes forward with it. The overrun check allows the same 12pt.
- **The Jumps Trials match the Official Flat Trials**: green rule, venue and
  date, regular-weight bars and titles, titles in capitals, 141.2pt column
  pitch, 0.75pt dark dividers between filled columns only, and the races spread
  across all four columns to the shallowest common depth.
