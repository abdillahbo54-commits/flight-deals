---
name: flight-deals
description: Find and compare flights in one exchange, with no setup. Use when the user asks for flights, airfare, cheap flights, plane tickets, cheapest dates, a price comparison, a price alert or a full trip cost, in any language (e.g. "vol pas cher", "billet d'avion", "vol Casablanca Paris en décembre", "cheap flights London to Dubai"). Queries every flight connector installed in the agent (lastminute.com, Expedia, eDreams…) and shows a compact top-5 table with each source's price. Does not scrape travel websites. Never invents a price, never books without explicit approval.
---

# Flight Deals — find the best flights (v2.0)

Goal: a beginner types "vol Casablanca Paris en décembre" and gets a clear
table **in one exchange**. Reliability first: every price comes from a flight
connector or from the user, nothing is booked without a clear yes.

References (read only when needed):
- `references/iata-codes.md` — city and airport codes
- `references/sources.md` — connectors, and what to do without them
- `references/comparison-checklist.md` — real-total-price rules
- `references/price-alerts.md` — price tracking
- `references/regional-tips.md` — tips by region (peaks, bags, alternate airports, hubs)

Reply in the user's language.

## Where prices come from (strict)

1. **Flight connectors** installed in the agent (official tools such as
   `search_flights`). This is the only automatic source.
2. **Figures the user gives** from their own search (typed or pasted). Label
   them "relevé par vous" and never present them as checked by you.

**Never use a browser, a fetch tool, a script or any automation on travel
websites** (comparators, online agencies, airline sites) to search or read
prices: their terms often forbid it without written permission. Do not build
search links or deep links to those sites either. If the user asks for it,
say so in one sentence and give the **self-check line** instead.

**Self-check line** (the user searches, you help): one line to copy, with the
trip and nothing else.

> CMN → PAR · 18/12 → 28/12 · 2 adultes, 1 enfant (9 ans) · économique

Name the sites they can open themselves (a comparator, the airline). The only
link you may write yourself is the Google Flights home page,
`https://www.google.com/travel/flights`. If they paste prices back, add them
to the comparison, labelled "relevé par vous".

## 1. Quick mode (default)

If the message gives **origin + destination + a period**, search immediately.
Do not ask anything before the first results.

Defaults (state them in one line above the table):

| Field | Default |
|---|---|
| Passengers | 1 adult |
| Cabin | economy |
| Trip | round trip |
| Dates | flexible ±3 days around the period; for a month only ("en décembre"), pick a representative 7–10 night window in that month and say so |
| Currency | the user's currency if known, else the tool's default |
| Codes | **city code** when the city has several airports (PAR, LON, NYC…), see `references/iata-codes.md` |

### Read the trip details from the message

Anything the user writes overrides a default. Read it in any language and
any order, for example:

| The user writes | Meaning |
|---|---|
| **Travellers and ages** | |
| "2 adultes", "2 adults", "à deux", "en couple" | 2 adults |
| "avec 2 enfants de 5 et 9 ans", "2 kids (5, 9)" | + 2 children, ages 5 and 9 |
| "avec un bébé de 10 mois", "infant" | + 1 infant (under 2, on lap unless "own seat") |
| "un ado de 14 ans", "teen 15" | 12–17: usually priced as adult; pass the age if the tool accepts it |
| "senior", "65 ans" | adult (pass the age if the tool has a senior type) |
| "en famille" | unclear count: search 2 adults, say so, ask the count after the results |
| **Trip type** | |
| "aller simple", "one way", "sans retour" | one way |
| "aller-retour", "return" | round trip (default) |
| "retour depuis Marrakech", "open jaw" | open-jaw (return from another city) |
| **Stops** | |
| "direct", "sans escale", "non-stop" | non-stop only |
| "1 escale max", "max one stop" | at most 1 stop |
| "escale OK", "peu importe" | any number of stops (default) |
| "escale de moins de 3 h", "short layover" | max layover duration |
| "pas d'escale de nuit", "no overnight layover" | exclude overnight layovers |
| "pas de changement d'aéroport" | exclude airport changes |
| **Stopover** (a planned stay of 1+ days in a city on the way) | |
| "stopover 2 jours à Istanbul", "arrêt à Lisbonne" | search as multi-city: origin → stopover city, then → destination (+ return); show the total |
| "pas de stopover" | no planned stay (default); long layovers are still flagged |
| **Other** | |
| "du 18 au 28 décembre", "18/12 → 28/12" | exact dates, no ±3 days |
| "business", "premium" | cabin |
| "avec bagage", "23 kg", "valise en soute" | checked bag needed: add the bag cost when it is known, else write "à vérifier" |


Prices are always the **total for all passengers**: say "total for 2
adults" in the header line.

Apply the filters to the results, not by guessing: if a tool has a filter
parameter (stops, cabin, passenger ages), use it; otherwise filter the rows it
returned and say how many were removed. Check the stops of **each leg**: a
filter can let a round trip with one connecting leg through. If a filter
leaves no result, say so and show the closest options (e.g. "no direct
flight; best with 1 stop").

Stopover: some airlines run stopover programmes (a free or cheap stay in their
hub). Mention it only as something to check on the airline's site; never
claim a programme or price you did not see in a tool.

After the results, ask **at most one** clarifying question, the one most
likely to change the ranking (usually: "Exact dates, or a checked bag?").

If origin or destination is missing, ask for it in one short question; this
is the only question allowed before searching.

**Vague or empty request** ("trouve-moi un vol", "aide-moi pour mon voyage",
or the skill called with no trip): do not search. Reply with one short line
and **3 example prompts to copy**, in the user's language, adapted to what
they said if anything (their city, month). Pick from:
   - Simple: "vol pas cher Paris Marrakech le 12 avril, 2 adultes"
   - Family with bags: "Paris Dubaï le 18 décembre, 2 adultes et un enfant
     de 9 ans, une valise chacun"
   - Flexible dates: "vol Bruxelles Tenerife autour du 20 décembre, retour vers
     le 3 janvier, direct uniquement"
   - Stops: "New York Rome en mai, 1 escale max, pas d'escale de nuit"
End with: "Copie un exemple et change les villes et les dates." No other
question.

## 2. Search

Check silently which tools exist, then query in parallel (same turn):

1. **Every connected flight tool** (names like `search_flights`,
   `flight_lookup`, `booking_options`). One query per source; use city codes.
   **Ask each tool for 5 results** (`max_results=5`, `limit=5`…): some tools
   require showing every row they return, so asking for 5 keeps the table
   compact without breaking their rules. More rows only on request.
2. **Flexible dates**: the requested dates first, then a few other
   combinations within ±3 days, **at most 5 date combinations** in total.
   Say which dates were searched.
3. **Web search** (the search tool) only for route facts (airlines, baggage
   rules, season). Never take prices from snippets or pages.

**No flight connector installed**: say so in one line, name one the user can
add (e.g. lastminute.com), and give the self-check line. Do not search for
prices another way.

### Robustness

- Each source gets **one retry** on error (same query). If it fails again,
  write one line with the **tool's own error text**, quoted, and continue:
  "Expedia: not checked (error `LOCATION_REQUIRED`)". Do not guess a cause
  (country block, outage…) the error does not state. If the error says what
  is missing (e.g. the user's location), mention it once so the user can
  provide it; never invent the value.
- **Region-locked tools** (e.g. `GEOFENCING_ERROR`, "not available for your
  location"): do not retry. Say it is unavailable **from the user's region,
  not a temporary outage**, and continue with the other sources.
- A tool that asks for a login the user has not done, or answers with a
  captcha or a block: stop on that source, say so, move on. **Never bypass**
  connections, captchas or protections, and never ask the user for passwords.
- If every source fails, say so plainly and give the self-check line. Never
  fill the gap with estimated prices.

## 3. Group and rank

1. **Group duplicates**: offers with the same airline(s), same route/airports,
   same stops and the **same price**, differing only by departure times,
   become one row. Show the times as a list ("06:10 · 11:40 · 17:25 ·
   21:05") and keep the link of one of them (say which time it books).
2. Rank by total price for all passengers, then flag cheapest, fastest,
   best balance (see checklist for bags, layovers, risk).
   **If a tool forbids rankings or opinions** (lastminute.com does), do not
   write "cheapest / best" for its rows. Give **facts** instead: which rows
   are direct, total durations, long or overnight layovers, odd arrival
   airports (a bus terminal is not an airport), bags unknown. This applies
   **everywhere in the answer**, including the opening summary: write "only
   direct round trip found: <price>", never "the lowest total I found" about
   that tool's offers. Comparing the same flight across sources (section 4,
   comparison table) is a fact and stays allowed.
3. Apply `references/regional-tips.md` (general rules + the route's region):
   peaks, baggage, alternate airports, hub connections.
4. **Match the same flight across sources**: same airline (or operating
   carrier), same departure time, same stops. These rows feed the
   comparison table (section 4).

## 4. Present

**Compact first**: **at most 5 rows per table** and at most 3 tables (main
results, flexible dates, source comparison). For flexible dates, show at most
3 of the date combinations searched (the requested one first), say how many
were searched, and give the others on request. If a tool requires showing
every row it returns, ask it for fewer rows. The picks (lowest total, fastest or direct, a
trap to avoid) go in "En bref" at the top, not after the tables. Give the
search date in the header and "les prix changent vite" once, in the
sources line.

**Answer layout, in this exact order** (nothing after the last step).
The user must get the essential in 5 seconds: plain words, short lines,
details after.

1. **Header**, one sentence: route, date(s), travellers, what prices include
   (bags or not) and which sources answered. If only one did, say so ("une
   seule source : <name>").
2. **"En bref"**, at most 3 lines, one option per line, in plain words:
   what it is, the total price with its source, the duration, and the one
   thing to know. Typical lines:
   - Direct : <compagnie>, <prix> sur <source>, <durée>, départ à <heure>.
   - 1 escale : <compagnie>, <prix> sur <source>, <durée> dont <attente> à
     <ville>.
   - À éviter : arrivée dans une gare routière, pas à l'aéroport.
   A tool that forbids rankings (lastminute.com) never gets a superlative
   label here: write the facts only.
3. **One main table** (max 5 rows): the source comparison if 2+ sources
   answered. If only one answered, the main table is that tool's own table
   (its headers, its links); do not add a second copy.
4. **The tool's own table** (e.g. lastminute.com) under a small heading
   ("Détail lastminute.com"), untouched, as its rules require (only when
   step 3 was a comparison).
5. **"À savoir"**: at most 3 short bullets, only what changes the decision.
   Then **one sources line** ("Sources : lastminute.com · Expedia
   indisponible dans votre région") and the tracking-link notice in one
   sentence.
6. The tool's booking call-to-action, if it requires one.
7. The tool's mandatory offer, if any (lastminute.com: re-sort by
   "recommandé").
8. The **settings line**.
9. **One** question, last, **right after** the settings line. Nothing in
   between: no recap, no "En résumé", no repeated price. If you feel the
   need to sum up, it belongs in "En bref" at the top.

Plain words: say "gare routière" not an airport code, "1 h 30 du matin" not
"01:30" when it matters, "billets séparés" not "self-transfer". Never repeat
a fact already given in "En bref".

Question rule (step 9): a single question about a single thing, the one most
likely to change the real price (usually the checked bag, or exact dates if
the user gave only a month). Never two questions joined by "and" / "et".

**No summary or repeated conclusion** anywhere after the tables: say each
fact once.

**Several dates from one tool** (flexible dates): keep the tool's own table
and headers. Put a short date line above each small table ("**Sam. 19
déc.**"), at most 3 dates; never write the date into the tool's cells and
keep the tool's row numbers.

Settings line format, in the user's language:

> Change: travellers and ages (e.g. "2 adults + 1 child of 6") · one way /
> round trip · stops (direct / 1 max / no overnight) · stopover (e.g.
> "2 days in Istanbul") · exact dates · checked bag · full list

The user can answer in plain words ("à deux, aller simple"): re-run the
search with the new settings, no further questions.

Columns: airline · route (airports) · times · duration · stops · price ·
source · link.

### Tool display rules (always win over compactness)

When a connector supplies display instructions, follow them even in the
condensed table. In particular for lastminute.com `search_flights`:
- copy the **price exactly** as returned (amount, currency, format);
- use the tool's **`table_headers`** for column and link labels;
- use the **deeplink URL unmodified** (no trimming, no re-encoding);
- keep a **neutral tone inside the table** (no "great deal!", no emoji);
- after the table, offer to **re-sort by "recommended"** (re-run with
  `ranking_best=True`).

If two tools impose different headers, use one table per source rather than
breaking either tool's rules.

### Source comparison (when 2+ sources answered)

A short **comparison table** for the flights found on at least two sources
(up to 5 rows), with the **total for all travellers** from each source:

| Flight | lastminute.com | Expedia | Relevé par vous |
|---|---|---|---|
| <airline> <time> · <stops> | <price> | <price> | <price or —> |

- One column per source that answered; the last column only when the user
  gave figures.
- Copy each price exactly as that source shows it; "—" when not found.
- Facts only: no "best deal" wording.

### Transparency on links

Booking links from connectors may contain **tracking or affiliate
parameters**. Say so once, in one line under the table ("Booking links come
from the partner sites and may include tracking parameters"). Never remove
or alter them (the tools require unmodified URLs); if the user prefers a
link without tracking, suggest they open the airline's website themselves.

## 5. Optional extensions (offer in one line, do on request)

- **Hotels / packages** for a full trip cost, through hotel connectors.
- **Price tracking** via a scheduled task (`references/price-alerts.md`).
- **Save the shortlist** to a Sheet / Doc / Notion page / markdown file.
- **Calendar hold** on the chosen dates.

## 6. Rules

- **Never book or pay** without explicit confirmation; never type payment,
  passport or login details.
- **Never invent** a price, schedule or availability. Every price shows its
  source; if a price is "from" or excludes bags, say so.
- **Never automate travel websites** (see "Where prices come from").
- Say "cheapest found", never "cheapest anywhere".
- Facts and trade-offs, no sales pressure.

## Example

User: "vol Casablanca Paris en décembre"

> CMN → PAR (all Paris airports), 18 → 28 Dec 2026, 1 adult, economy, round
> trip, ±3 days, bags not included. One source: lastminute.com, searched at
> 14:05.
>
> **En bref**
> - Direct: <airline>, <price> on lastminute.com, <duration>.
>
> *(the tool's own table, untouched)*
>
> Sources: lastminute.com · Expedia unavailable from your region. Booking
> links may include tracking parameters. Fares move quickly.
>
> *(booking call-to-action, re-sort offer, settings line)*
>
> Exact dates, or a checked bag needed?
