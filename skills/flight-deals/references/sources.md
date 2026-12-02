# Sources registry

Flight Deals takes prices from **flight connectors** (official tools installed
in the agent) and from figures the user gives. Web search is used for facts
only.

## A. Connectors

| Service | Flights | Hotels | Notes |
|---|---|---|---|
| lastminute.com | ✅ | ✅ | `search_flights`, hotels, packages. Display rules: exact price, `table_headers`, unmodified deeplink, neutral table, offer `ranking_best=True` re-sort |
| Expedia | ✅ | ✅ | Region-locked in some countries (seen from Morocco: `GEOFENCING_ERROR`, also `LOCATION_REQUIRED`): report as unavailable from the user's region, no retry. "Unknown error" = connection expired: retry once, then report |
| eDreams | ✅ | ✅ | Check the final price with fees |
| SlickTrip | ✅ | ✅ | Account/login required; alerts and seat info |
| Booking.com, Trivago | ➖ | ✅ | Same-dates hotel comparison |

Names and availability vary from one agent to another: use what is installed.
If a useful connector is missing, say which one in one line and continue with
the others. Each connector has its own terms and display rules: follow them.

## B. Generic detection

Any tool whose name looks like `search_flights`, `flight_lookup`,
`booking_options`, `search_hotels`, `accommodations_search` or
`search_flight_and_hotel_package` is used automatically, even if the service is
not in the table above.

## C. Websites: no automated reading

Do not open, search, scrape or automate travel websites with a browser, a
fetch tool or a script, and do not build search links or deep links to them.
Comparators, online agencies and airlines often restrict this without written
permission (the terms of Skyscanner, Kayak, Google Flights and Trip.com were
checked on 2 Dec 2026).

A website can become a source only through an official connector or API the
user has access to, or with that site's written permission.

## D. Query plan (to limit time and cost)

1. All connectors in parallel, with **city codes** (PAR, LON, NYC…).
2. Flexible dates: at most 5 date combinations in total.
3. Hotels: hotel connectors, same dates.
4. Label every price with its source and the search time.
5. Errors: one retry per source, then report in one line and continue.

## E. The user's own search

When the user wants to compare with a website, or no connector can answer,
give one copyable line (route, dates, travellers, cabin). Prices they paste
back are labelled "relevé par vous", with the date if they give it.

## F. Fact sources (not prices)

Through the web search tool:
- Airline route maps and baggage policies (name the official page)
- Official government pages for visa / transit rules
- Weather, season and events at the destination (price drivers)

## G. Output / storage tools (optional)

| Tool type | Use |
|---|---|
| Google Drive / Sheets, Notion, Docs | Save the shortlist and comparison |
| Calendar | Tentative hold on chosen dates |
| Scheduled tasks | Recurring price check (see price-alerts.md) |
| Email draft | Send the shortlist to a travel companion |

## H. Adding a new source

1. Connector: nothing else to do, it is detected automatically (section B).
   Add a row in section A if it has special rules.
2. Website: do not add a browsing or scraping procedure (section C).
