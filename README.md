<p align="center"><img src="assets/banner.png" alt="Flight Deals: find flights in one message with your flight connectors" width="100%"></p>

# Flight Deals

**Find flights in one message.** The skill queries every flight connector your
agent has (lastminute.com, Expedia, eDreams…) and answers with one short,
readable table: each price with its source.

An agent skill for Claude (and any agent that reads `SKILL.md`). It **never
invents a price** and **never scrapes travel websites**.

🇫🇷 [Lire en français](README.fr.md) · ⭐ [Flight Deals Pro on Agensi](https://www.agensi.io/skills/flight-deals-pro) — real total with bags, date comparison, group meeting point, EU261

```bash
npx skills add abdillahbo54-commits/flight-deals --skill flight-deals
```

## What you need

At least one **flight connector** installed in your agent (for example the
lastminute.com connector). Without one, the skill cannot search: it says so
and gives you a one-line summary of your trip to paste into the site of your
choice.

How many sources you compare depends on the connectors you install and on
what is available in your region.

## Why this skill

- **One message is enough.** Origin, destination and month → results. It asks
  at most one question, after showing the flights.
- **Official sources only.** Prices come from your connectors, or from figures
  you give it yourself (labelled as such).
- **Never invents a price.** Every price has its source and search time. No
  source available? It says so.
- **Never books for you.** You get the booking link and decide.
- **Honest about what is missing.** Unknown bag fees are marked "to check";
  long layovers and separate-ticket risks are flagged.
- **Compact and readable.** Top 5 first, full list on request.
- **Multilingual.** Answers in your language (French, English, Arabic…).
- **Regional tips.** Europe, Maghreb, North America, Gulf, Africa, Asia, Latin
  America and Oceania: peak periods, baggage, alternate airports, hubs.

## Install

With the `skills` CLI:

```bash
npx skills add abdillahbo54-commits/flight-deals --skill flight-deals
```

Manually (Claude Code):

```bash
git clone https://github.com/abdillahbo54-commits/flight-deals.git
mkdir -p ~/.claude/skills
cp -r flight-deals/skills/flight-deals ~/.claude/skills/
```

On claude.ai: zip the `skills/flight-deals` folder and upload it in
**Settings → Capabilities → Skills**.

## Try it

- "vol Casablanca Paris en décembre"
- "Cheap flights London to Dubai in March"
- "Billet d'avion pas cher Bruxelles – Nador cet été, 2 adultes, bagage 23 kg"
- "Flights to Lisbon around 12 July, direct only"
- "Alert me if Paris → Bangkok drops under 500 €"
- "Flight + hotel for 5 nights in Istanbul in June"

## Travellers, one way, dates…

Just write it in your sentence, in any order and any language. Anything you
don't say uses the default.

| You want | Write for example | Default |
|---|---|---|
| Travellers and ages | "2 adults", "à deux", "2 adults + children of 5 and 9", "a baby of 10 months", "a teen of 15" | 1 adult |
| Trip type | "one way", "aller simple" / "round trip" / "back from Marrakech" (open-jaw) | round trip |
| Stops | "direct only", "max 1 stop", "layover under 3 h", "no overnight layover" | any |
| Stopover | "2-day stopover in Istanbul" / "no stopover" | none |
| Dates | "in December" (flexible ±3 days) or "18 to 28 December" (exact) | flexible |
| Baggage | "with a 23 kg bag", "valise en soute" | not included |
| Cabin | "business", "premium economy" | economy |

Examples:
- *"vol Paris Marrakech aller simple le 12 avril, 2 adultes et 1 enfant de 6
  ans, avec bagage"*
- *"Paris to Bangkok in March, max 1 stop, no overnight layover"*
- *"Casablanca Montréal en juillet avec un stopover de 2 jours à Lisbonne"*

What can be filtered depends on the connector. If a filter leaves no flight,
the skill says so and shows the closest options.

Forgot something? After the results, just reply "à deux, aller simple": the
search runs again with the new settings. Prices shown are always the total
for all travellers.

## How it works

1. **Quick mode.** Defaults: 1 adult, economy, round trip, ±3 days, city
   codes (PAR, LON, NYC…) to cover every airport.
2. **Search.** Every flight connector available to the agent, in parallel.
   When two or more answer, the same flights are shown side by side.
3. **Robust.** One retry per source, then it reports the failure in one line
   and continues. It never bypasses logins, captchas or protections.
4. **Group and rank.** Duplicate fares merged; facts that matter highlighted,
   within each tool's own rules.
5. **Present.** Compact table, each tool's display rules respected (exact
   price, unmodified booking link).

Booking links come from partner sites and may contain tracking parameters;
the skill says so and does not alter them.

## Why no website scraping?

Versions up to 1.12 read comparison websites through a browser tool. The
terms of those sites restrict automated access without written permission, so
version 2.0 removed it. To compare with a website, open it yourself and paste
the prices into the chat: the skill adds them to the table, labelled as your
figures.

## Supported connectors

Tools are detected automatically. See
[`references/sources.md`](skills/flight-deals/references/sources.md).

| Type | Examples |
|---|---|
| Flight connectors | lastminute.com, Expedia, eDreams, SlickTrip |
| Hotel / package connectors | Booking.com, Trivago, lastminute.com, eDreams |
| Storage / calendar | Google Drive & Sheets, Notion, Calendar |
| Scheduling | Scheduled tasks for price alerts |

## Extras on request

Price alerts · flight + hotel total · save the shortlist to Sheets / Notion ·
calendar hold.

## Pro version

[**Flight Deals Pro**](https://www.agensi.io/skills/flight-deals-pro) (on
Agensi) adds, on top of everything here:

- **Real total with bags** for every traveller, from fees you can verify.
  Missing fees are marked "to check", never guessed.
- **Date comparison**: prices across several dates of a month.
- **Group meeting point**: where people leaving from different cities can meet
  for the lowest group total found.
- **Delay and cancellation rights (EU261 / UK261)**: eligibility, amount and
  a draft claim you send yourself.

## Safety

- Never books or pays without explicit confirmation
- Never types payment, passport or login details
- Never invents prices, schedules or availability
- Never scrapes or automates travel websites
- Never bypasses logins, captchas or protections
- Never removes or alters a tool's booking link

## Repository layout

```
flight-deals/
├── README.md / README.fr.md / CHANGELOG.md / LICENSE
├── assets/                     # banner
└── skills/flight-deals/
    ├── SKILL.md
    └── references/
        ├── sources.md              # connectors and rules
        ├── iata-codes.md           # city & airport codes
        ├── comparison-checklist.md
        ├── price-alerts.md
        └── regional-tips.md       # peaks, bags, hubs by region
```

## Contributing

Issues and pull requests welcome: new connectors (a row in `sources.md`), new
city codes (`iata-codes.md`), regional tips, translations.

## License

MIT
