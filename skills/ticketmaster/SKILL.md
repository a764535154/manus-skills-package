---
name: ticketmaster
description: Find live events listed on Ticketmaster (concerts, gigs, sports, theatre, comedy, family shows, festivals) by country, city, date, artist, team or venue, with official ticket links. Use when the user asks what is on, for upcoming concerts or shows somewhere, for tour dates, for a venue's schedule, or where to buy tickets.
---

# Ticketmaster

Use the `ticketmaster` tools to answer questions about events listed on Ticketmaster. Use web search only for events that Ticketmaster does not list, or after the steps below find nothing. Label those results as not from Ticketmaster.

The tools are read-only. They find events and official ticket links; they cannot buy tickets, hold seats or show the user's orders.

## Workflow

1. **Pick the entry tool.**
   - A place and/or dates ("concerts in London next month") → `search_events`.
   - A named artist, team or show → `search_attractions`, then `search_events` with `attraction_id`.
   - A named venue → `search_venues`, then `search_events` with `venue_id`.
   - A partial or misspelt name → `suggest`, then continue with the matching ID.
   - One known event `id` → `get_event`.
2. **Build the smallest query that answers the question.**
   - Pass `country_code` when the country is known or implied.
   - Add `city`, `state_code` or `postal_code` only to narrow the search inside a country. For "near me" or a landmark, pass `latitude`, `longitude`, `radius` and `unit` instead.
   - For a category, pass `classification_name`: `music` for concerts and gigs, `sports`, `family`, `film`, or a genre such as `theatre`, `comedy` or `rock`. It matches any Ticketmaster segment, genre or sub-genre name.
   - Pass `keyword` only for a name or title, never for a category such as "concert" or "music". It matches whole words in names only (`Mado` does not find Madonna); use `suggest` for partial or uncertain names.
   - Do not pass `locale`. It filters events instead of translating them, so it can hide every result.
   - Convert the user's local dates to UTC: `start_date_time` is local 00:00:00 on the first day, and `end_date_time` is local 23:59:59 on the last day. Example: January 2027 in New York (UTC−5) is `2027-01-01T05:00:00Z` to `2027-02-01T04:59:59Z`.
   - Pass dates only when the user gives a period. Any date filter hides events whose date is still TBA or TBD, so omit dates for open questions such as an artist's tour dates.
   - For a calendar, use `sort: "date,asc"`. Use `size: 20`; use up to 50 only when the user wants the full list.
3. **Read `page.total_elements`.**
   - More results than shown: say how many exist, then narrow by date or category, or fetch the next `page`. `size * (page + 1)` must not exceed 1000.
   - Zero results: follow "Zero results" below before you tell the user anything.
4. **Answer** in the format under "Presenting results".

## Zero results

An empty result usually means that a filter is too narrow. Remove one filter per call, in this order, and stop when events appear. Make these calls one at a time, not in parallel, because all calls share one rate limit.

1. `locale`, if present
2. `keyword`
3. `city`, `state_code` or `postal_code`
4. `classification_name`
5. Widen the dates

If events appear, tell the user which filter you removed. If `country_code` and the date range alone still return nothing, say that Ticketmaster lists no matching events. Do not call it a coverage or tool problem. Offer to look for other sellers with web search.

## Presenting results

- Order events by local date. For each event, give `start.local_date` and `start.local_time` (already in venue time), the event name linked to its `url`, and the venue.
- Mention `status` only when it is not `onsale` (for example `cancelled`, `postponed`, `rescheduled` or `offsale`). It may lag.
- Say that the list comes from Ticketmaster and how many events matched.
- Never invent ticket links or recommend resale sites. Do not present `price_ranges` as live prices or availability; they are indicative and often missing.

## Errors

- `user_action: try_again`: retry the same call once.
- `user_action: retry_later`: wait at least `retry_after_seconds` (when present), then retry once.
- `user_action: check_arguments`: fix the arguments; do not repeat the same call.
- `user_action: narrow_request`: use a smaller `size` or narrower filters.
- No `user_action`: Ticketmaster cannot complete this request now. Tell the user, then use web search and label the source.
- `get_event` with `found: false`: Ticketmaster has no such event; do not guess its details.

## Examples

**"Find concerts in London next month"** (the current month is October 2026; London is on UTC+0 in November)

```json
{"name": "search_events", "arguments": {"country_code": "GB", "city": "London", "classification_name": "music", "start_date_time": "2026-11-01T00:00:00Z", "end_date_time": "2026-11-30T23:59:59Z", "sort": "date,asc", "size": 20}}
```

**"When is Coldplay touring?"**

1. `search_attractions` with `{"keyword": "Coldplay"}` → take the matching `id`.
2. `search_events` with `{"attraction_id": "<id>", "sort": "date,asc"}`. Add `country_code` only if the user names a country.

**"What's on at Madison Square Garden this month?"**

1. `search_venues` with `{"keyword": "Madison Square Garden", "country_code": "US"}` → take the venue `id`.
2. `search_events` with `{"venue_id": "<id>", "start_date_time": "...", "end_date_time": "...", "sort": "date,asc"}`.
