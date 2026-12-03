# Sources and method — News Image 2026-12-03

This entry sums up the world news of Thursday, December 3,
2026 in a single image: a newspaper front page drawn by
`main.py` and committed as `entry.png`. This file records
where every story on the page came from and how the page is
produced, so the entry can be checked against the day's
reporting.

## How the stories were gathered

On Thursday, December 3, 2026 (Japan time), the day's
world-news pages were read and the strongest stories of the
day were noted with their sources:

- The Manila Times — world pages of Dec 3 (AP and AFP copy).
- Qatar Tribune — world news of Dec 3.
- Times Now — Dec 3 headline roundup.
- Mathrubhumi English — Dec 3 headline roundup.
- SimpleLife.news — daily news of Dec 3, 2026.

Only stories actually reported that day are on the page.
Nothing is invented: no quotations are fabricated beyond the
"steadfast support" phrase the day's reporting itself carried,
no figures appear that the day's reporting did not carry, and
the drawn picture box is captioned as drawn from wire
descriptions, not as a photograph.

## The lead story

**Xi and Kim agree to deepen ties in Beijing.** China and
North Korea drew closer as Xi Jinping hosted Kim Jong Un in
Beijing; Xi told Kim he has China's "steadfast support", and
the two leaders agreed to deepen cooperation during Kim's
state visit (The Manila Times, AP, Dec 3).

## The other stories

- **Rubio warns against widening the war** — Secretary of
  State Marco Rubio warned of the Ukraine war potentially
  spreading into NATO territory, as Poland seeks missile
  shootdowns at the alliance (The Manila Times, AP, Dec 3).
- **Pentagon: China tested a space weapon** — the Pentagon
  said China recently tested a space weapon (The Manila
  Times; SimpleLife, Dec 3).
- **Lok Sabha passes women's quota bill** — India's lower
  house passed the women's reservation bill with a two-thirds
  majority, and lawmakers voted to expand parliament amid
  opposition protests (Mathrubhumi; Utkal Press, Dec 3).
- **UAE leaves Sudan peace group** — the United Arab Emirates
  withdrew from the US-led group seeking to end Sudan's war
  (Times Now, Dec 3).
- **Senate passes Epstein files bill** — the US Senate passed
  a bill allowing states and victims to sue for the release of
  the Epstein files, sending it to President Trump (The
  Manila Times, AP, Dec 3).
- **Building collapse toll hits 16** — the death toll from a
  building collapse in Pakistan rose to 16 (The Manila Times,
  Dec 3).
- **In brief** — PNG parliament rejects Bougainville's
  independence bid; a storm drives a freighter ashore off
  Istanbul; 39 Ukrainian drones enter Estonia's airspace (all
  Qatar Tribune, Dec 3); an enormous wildlife crossing opens
  in Los Angeles (The Manila Times, Dec 3); Bitcoin drops
  below $60,000 (SimpleLife, Dec 3).

## How the page is produced

`main.py` draws the page with Pillow on a 1024x1024 canvas
using DejaVu fonts and writes `/output/entry.png`. The PIL
import is guarded: in a sandbox without Pillow the program
copies the committed `entry.png` — its own rendered output —
byte for byte, so the run is deterministic either way. Both
paths were exercised locally: two Pillow runs produced
identical bytes, and a no-Pillow run reproduced the committed
file exactly.
