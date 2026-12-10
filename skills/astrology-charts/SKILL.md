---
name: astrology-charts
description: Calculate and explain birth charts, transits, compatibility (synastry), horoscopes and astrocartography lines with the Astrology API tools. Use when the user asks about their natal chart, Sun, Moon or rising sign, current transits, a horoscope, how two people's charts compare, or where a planet's lines run for travel or relocation.
---

# Astrology charts

Planetary positions come from the Astrology API tools. Never work out a Moon sign, Ascendant, house or aspect from memory.

## Pick the tool

| The user wants | Tool |
| --- | --- |
| Birth chart, or their Moon or rising sign | `natal_chart` |
| What is happening for them now or on a date | `transits` |
| Two people compared | `synastry` |
| A short forecast for a day, week or month | `horoscope` (birth data for a personal one, `sign` for a general one) |
| Places linked to a planet, travel, relocation | `astrocartography_lines` (pass `planets`; Uranus, Neptune and Pluto appear only if named) |
| Coordinates for an unclear birth place | `find_place` |
| Plan, credits left, reset date | `account_status` |

## Collect the birth data

Skip this for `account_status`, `find_place` and a general horoscope by sign: they need no birth data.

1. The other tools need the date, local time and city of birth. Ask for everything missing in one message.
2. Read an ambiguous date back before calculating: 03/04/1990 is 3 April or March 4.
3. Pass the clock time at the birth place. Do not convert it to UTC; the API applies the historical time zone.
4. Pass `country_code` with the city. The chart tools pick one match without asking, so for a common city name call `find_place` first, let the user choose, then pass its latitude and longitude.
5. If the time is approximate, use it and call the Ascendant and houses approximate. If it is unknown, use 12:00, say so, then:
   - Ignore the Ascendant, Midheaven, houses, sect, Lot of Fortune and any aspects to them, even though the result lists them. Do not call `astrocartography_lines`.
   - Call `natal_chart` with `detail: "detailed"` to see degrees. The Moon can be up to 8° off: between 8° and 22° its sign is certain, otherwise name both possible signs. Any other planet within 1° of a sign boundary is also uncertain.
   - `synastry` and `transits` still work without houses, angles and natal Moon aspects. For `horoscope`, pass `sign` instead of birth data.

Reuse birth data already given in the conversation.

## Present the result

- Start with the date, time and place used, so the user can spot a mistake.
- Answer the question that was asked first. For a whole chart, lead with the Sun, Moon and Ascendant, then the closest aspects.
- Name the placement behind every statement, for example "Venus in Taurus in the 8th house". For horoscopes, relay the result and do not add placements it does not contain.
- Pass on any warnings in the result, such as a change of house system near the poles.
- `transits` reads one day, at noon at the birth place. The Moon can be up to 8° off at other hours and may change sign. Pass `on_date` as the user's local date; the default is today in UTC.
- For astrocartography, name the broad regions the sampled path crosses. The points are far apart, so do not say a line runs through a particular city.
- Charts use the tropical zodiac and Placidus houses. Say so if the user expects sidereal (Vedic) positions.

Present astrology as a tool for reflection and entertainment. Do not predict illness, death, legal outcomes or investment results.

## Credits and errors

- Chart tools use credits from the user's Astrology API plan. Do not repeat a call whose result is already in the conversation.
- When a tool reports that the credit limit is reached, stop calling chart tools, get the reset date from `account_status` and share the link from the message.
- On a sign-in error, ask the user to reconnect the Astrology API plugin.
