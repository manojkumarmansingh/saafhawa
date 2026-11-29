# SaafHawa

An urban air quality assistant for families in smog-hit Indian cities. It does not stop at showing an AQI number. It turns today's readings into a plan: what to do, when to do it, and why.

Built for **Hack2Skill PromptWars Virtual, Challenge 6: Urban Air Quality Assistant**.

Live app: https://manojkumarmansingh.github.io/saafhawa/index.html

## The problem it solves

A raw AQI figure does not answer the questions a household actually has. Should the children play outside after school, or wait until evening? Is opening the windows a good idea right now? What helps indoors when an air purifier is not affordable? Which of these matters most for a pregnant family member or someone with asthma?

SaafHawa answers those, using the readings for the user's own location.

## What it does

1. **Live air quality.** Search any city or use the current location. US AQI, the band, and a table of PM2.5, PM10, NO2, ozone, SO2 and CO, with the data timestamp and source shown.
2. **Clean and dirty windows.** It computes the cleanest and dirtiest two-hour windows from the next 24 hours of hourly PM2.5, rather than repeating the common claim that mornings are cleanest.
3. **A household-specific plan.** The user selects who lives there: under-5s, school-age children, elderly, pregnant, asthma or heart condition, outdoor workers. Every action states what to do, when, why, and its cost.
4. **Indoor guidance by budget.** Free actions, actions under 2,000 rupees, and what to buy only if you can afford it.
5. **A swap calculator with the maths shown.** Distance, days and mode produce a CO2e estimate, with the formula and the assumption stated under the result, plus the honest note that one household's change does not alter city AQI today.
6. **An optional AI coach.** With a Gemini API key, the user's question is answered using their live readings, pollutant values, household profile and calculated windows. Without a key, the app falls back to deterministic rules, so nothing breaks.

## Design decisions worth noting

- **No fabricated numbers.** Every reading comes from the API. Missing values are left out of the table rather than shown as zero.
- **Deterministic core, AI on top.** The advice does not depend on an AI call succeeding. The AI layer explains, it does not decide.
- **Safety first.** A persistent disclaimer states this is not medical advice, and the asthma guidance points to the user's own doctor's plan rather than replacing it.
- **Honest about impact.** The calculator says plainly that household action does not change city AQI today.
- **Accessibility.** Semantic headings, labelled inputs, `aria-pressed` on the toggles, `aria-live` on the results, visible focus outlines, and a screen-reader caption on the pollutant table.
- **No build step, no dependencies.** One self-contained HTML file. No external fonts, images or CSS.

## Data

- Air quality and hourly forecast: Open-Meteo Air Quality API, no key required.
- City search: Open-Meteo Geocoding API.
- Emission factors in the swap calculator are approximate averages for a petrol car and public transport, labelled as estimates with the formula shown.

## Running it

Open `index.html` in a browser, or visit the live link. No installation, no server, no environment variables.

## Known limitations

- The AQI shown is the US AQI from the provider's model, not the official CPCB reading for a station.
- City search takes the first geocoding match, so very small localities may resolve to the nearest larger place.
- The AI layer needs the user's own Gemini key, and free tier keys have daily limits.
- Emission factors are estimates, not measurements.

## Gen AI usage

Drafted and iterated with Sarvam AI's assistant, then reviewed and tested in a headless browser with simulated API responses, including a simulated failure path for the AI call. The product itself uses the Gemini API optionally, as described above.
