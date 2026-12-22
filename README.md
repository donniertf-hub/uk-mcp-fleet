# UK public data for agents

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-donniertf-hub-uk-mcp-fleet-294d8930/badge.svg)](https://www.tensorblock.co/mcp/servers/github-donniertf-hub-uk-mcp-fleet-294d8930)

## Start here: connect, try free data, then choose a pack

This repository is the product catalogue and setup guide, not the official public registers. You do not need to contact us to try the free tools.

1. Open the [Companies House product page](https://uk-ch-mcp.donniertf.workers.dev), or try the [free London area sample](https://uk-ch-mcp.donniertf.workers.dev/v1/discover/new-cos?area=London).
2. In a client that supports remote **Streamable HTTP MCP**, add this server URL: `https://uk-ch-mcp.donniertf.workers.dev/mcp`. If your client accepts `mcpServers` configuration, use the example below; clients with a server-URL field can use the URL directly.
3. Ask the agent to call `company_status` with your chosen `company_number`, or search by `name` to find the right number. This status tool is free and needs no payment key. Confirm the company name and number before buying.
4. For a full company pack, call `kyb_pack` with **that explicit company number**. Review the company number, product and price returned before opening any checkout link. In a browser, [`/buy`](https://uk-ch-mcp.donniertf.workers.dev/buy) asks you to enter the company number first and rejects invalid numbers; it never picks a company for you.
5. After Stripe payment, follow the success redirect or call `redeem_pack` with the paid Checkout `session_id`. The documented redemption returns the pack JSON once; save the result. The [current tool descriptions](https://uk-ch-mcp.donniertf.workers.dev/tools) list the REST routes and required inputs.

```json
{
  "mcpServers": {
    "uk-companies-house": {
      "url": "https://uk-ch-mcp.donniertf.workers.dev/mcp"
    }
  }
}
```

**Example request to your agent:** “Find the Companies House number for the company I name, show me its name and status for free, and ask me before buying its full pack.”

**Billing is product-specific.** The original UK packs are one-time purchases; the Companies House pack is £0.49 through Stripe, with $0.60 USDC on Base via x402 as an alternative. The subscription products below are separate monthly plans. Free discovery does not unlock a paid pack or a subscription. Check each product's current page and [Companies House pricing](https://uk-ch-mcp.donniertf.workers.dev/pricing.json) before paying. Payment and redemption have not been tested end to end in this documentation update.

**Freshness:** Companies House status may be cached for six hours, and area discovery for 24 hours. The area search is not a guarantee of today's incorporations or the newest companies across an entire area; inspect each company's incorporation date. A response-generation timestamp does not establish when the company's status changed. The separate `daily_new_companies` tool covers daily incorporations as described in the [agent guide](https://uk-ch-mcp.donniertf.workers.dev/llms.txt).

See [Connect](#connect) for the other original UK server addresses, or browse the catalogue below.

## 🆕 Subscriptions (free tier + monthly Pro, cancel anytime)

| Product | Free tool | Pro | Page / MCP |
|---|---|---|---|
| **UK Property Deal Finder** — streets selling below the district median (Land Registry sold prices) + planning + EPC refurb hints | `deal_scan` (top 3 streets) | £9/month | https://uk-property-deals-mcp.donniertf.workers.dev · `/mcp` |
| **UK Tender Alerts** — live Contracts Finder tenders matched to your keywords + region, deadlines, values, daily `new_since` | `tender_match` (top 3) | £9/month | https://uk-tender-alerts-mcp.donniertf.workers.dev · `/mcp` |
| **UK Insolvency Alerts** — Gazette winding-up petitions, liquidations, administrations; watch 50 customers/suppliers | `insolvency_check` | £15/month | https://uk-insolvency-alerts-mcp.donniertf.workers.dev · `/mcp` |
| **UK Sanctions Screening** — batch-screen names against the UK Sanctions List (FCDO/OFSI), audit-ready | `sanctions_check` | £19/month | https://uk-sanctions-screen-mcp.donniertf.workers.dev · `/mcp` |
| **UK Visa Sponsor Register** — Home Office licensed sponsors: check, town/route lead lists, new & removed, B-rated | `sponsor_check` | £15/month | https://uk-sponsor-register-mcp.donniertf.workers.dev · `/mcp` |
| **UK Fuel Price Finder** — cheapest diesel/petrol near a postcode, fleet depot reports, £ saved per fill | `cheapest_fuel` | £9/month | https://uk-fuel-prices-mcp.donniertf.workers.dev · `/mcp` |
| **UK Electricity Price Slots** — cheapest half-hour Agile prices by postcode, best N-hour window for EV/heat/batteries | `cheapest_slots` | £9/month | https://uk-energy-prices-mcp.donniertf.workers.dev · `/mcp` |
| **UK Salary Benchmarks** — ONS pay percentiles by postcode, area comparisons, offer checks | `area_salary` | £9/month | https://uk-salary-benchmarks-mcp.donniertf.workers.dev · `/mcp` |
| **UK Business Calendar** — working days, bank holidays, invoice due dates, HMRC & Companies House deadlines | `next_bank_holidays` | £9/month | https://uk-business-calendar-mcp.donniertf.workers.dev · `/mcp` |
| **UK Food Recall Alerts** — FSA recalls & allergy alerts, batch codes, stock watchlists | `latest_alerts` | £9/month | https://uk-food-alerts-mcp.donniertf.workers.dev · `/mcp` |

Subscribe at each page's `/buy`. Not a valuation; not legal or procurement advice.

### Trading data (separate)

| Product | Free tool | Pro | Page / MCP |
|---|---|---|---|
| **Crypto Perps Pulse** — funding rates, open interest, 24h movers across perpetual futures. Read-only, never trades. Not financial advice. | `market_pulse` | £19/month | https://trading-data-mcp.donniertf.workers.dev · `/mcp` |
| **Prediction Market Rule Check** — risk-score Polymarket/Kalshi settlement wording before you trade. Not financial advice. | `rule_check` | £12/month | https://prediction-rules-mcp.donniertf.workers.dev · `/mcp` |

## 🇺🇸 US data MCPs (free tier + monthly Pro, USD)

20 remote MCP servers on official US government data. Each has a free tool (no key), Stripe monthly Pro, `/llms.txt`, `/.well-known/mcp`, `/pricing.json`, `POST /checkout` and `GET /token?session_id=`.

| Product | Free tool | Pro | Page / MCP |
|---|---|---|---|
| **US Bank Check (FDIC)** — Is this bank FDIC-insured, healthy and still open? Bank profiles, ROA/ROE, failures feed and state screens from FDIC BankFind. | `bank_check` | $12/month | https://us-bank-check-mcp.donniertf.workers.dev · `/mcp` |
| **US Business Calendar** — US federal holidays, business-day maths, invoice due dates and IRS deadlines — for bookkeeping, payroll and AI agents. | `next_holidays` | $9/month | https://us-business-calendar-mcp.donniertf.workers.dev · `/mcp` |
| **US Company Financials (SEC XBRL)** — Revenue, profit, cash, debt and EPS for any US-listed company straight from SEC XBRL filings — history and peer comparison. | `key_financials` | $15/month | https://us-company-financials-mcp.donniertf.workers.dev · `/mcp` |
| **US Disaster Declarations (FEMA)** — FEMA disaster declarations by state and county — history, frequency and a daily feed of new declared areas. | `recent_disasters` | $12/month | https://us-disaster-declarations-mcp.donniertf.workers.dev · `/mcp` |
| **US Drug Shortages (FDA)** — Which drugs are in shortage right now? FDA shortage status, reasons and availability — with formulary watchlists for pharmacies and clinics. | `shortage_check` | $9/month | https://us-drug-shortages-mcp.donniertf.workers.dev · `/mcp` |
| **US Earthquake Risk & Alerts** — Earthquakes near any US ZIP — recent shaking, 20-year seismic history and multi-site monitoring from USGS. | `recent_quakes` | $9/month | https://us-earthquake-alerts-mcp.donniertf.workers.dev · `/mcp` |
| **US EPA Compliance Check** — Polluters next door? EPA compliance, violations, inspections and penalties for any US ZIP code or company. | `epa_check` | $12/month | https://us-epa-compliance-mcp.donniertf.workers.dev · `/mcp` |
| **US Federal Grants Finder** — Open and upcoming US federal grants for your keywords — agency and eligibility filters, closing-soon alerts — from Grants.gov. | `grant_search` | $15/month | https://us-federal-grants-mcp.donniertf.workers.dev · `/mcp` |
| **US Federal Register Watch** — New federal rules, proposed rules and notices for your keywords and agencies — with open comment deadlines — in your AI agent. | `reg_search` | $12/month | https://us-federal-register-mcp.donniertf.workers.dev · `/mcp` |
| **US Flood Claims by ZIP** — How often does this ZIP flood? FEMA NFIP flood-insurance claim history — claims, dollars paid, flood zones and named storms. | `flood_history` | $12/month | https://us-flood-claims-mcp.donniertf.workers.dev · `/mcp` |
| **US FDA Recalls (Food, Drug, Device)** — FDA food, drug and medical-device recalls by keyword, class and state — supplier watchlists and daily checks for your AI agent. | `latest_recalls` | $9/month | https://us-food-drug-recalls-mcp.donniertf.workers.dev · `/mcp` |
| **US Insider Trades (SEC Form 4)** — Insider buying and selling from SEC Form 4 filings — parsed, sized and scanned for open-market purchases. | `insider_trades` | $19/month | https://us-insider-trades-mcp.donniertf.workers.dev · `/mcp` |
| **US Nonprofit & Charity Check** — Check any US charity by name or EIN — Form 990 revenue, expenses, assets and exec pay — plus nonprofit prospect lists. | `nonprofit_check` | $9/month | https://us-nonprofit-check-mcp.donniertf.workers.dev · `/mcp` |
| **US Healthcare Provider (NPI) Lookup** — Verify any US doctor, dentist, therapist or clinic by NPI — and build specialty lead lists by city — from the CMS NPI Registry. | `npi_lookup` | $9/month | https://us-npi-lookup-mcp.donniertf.workers.dev · `/mcp` |
| **US Consumer Product Recalls (CPSC)** — Is it recalled? US consumer product recalls from the CPSC — search by product, brand, retailer or hazard, and check your inventory. | `product_recalls` | $9/month | https://us-product-recalls-mcp.donniertf.workers.dev · `/mcp` |
| **US OFAC Sanctions Screening** — Screen customers, vendors and counterparties against the OFAC SDN list from your AI agent — batch, fuzzy, audit-ready. | `ofac_check` | $19/month | https://us-sanctions-screen-mcp.donniertf.workers.dev · `/mcp` |
| **US SEC Filings Watch** — Latest 10-K, 10-Q and 8-K filings for any US-listed company, with 8-K red flags decoded — bankruptcy, delisting, auditor changes, restatements. | `latest_filings` | $12/month | https://us-sec-filings-mcp.donniertf.workers.dev · `/mcp` |
| **US Vehicle Recalls & VIN Check** — Decode any VIN and see NHTSA safety recalls and owner complaints — batch checks for dealers, fleets and car flippers. | `vehicle_recalls` | $9/month | https://us-vehicle-recalls-mcp.donniertf.workers.dev · `/mcp` |
| **US H-1B Visa Sponsors** — Which US employers actually sponsor H-1B visas? Approvals, denials and sponsor lead lists by city, state and industry. | `h1b_check` | $15/month | https://us-visa-sponsors-mcp.donniertf.workers.dev · `/mcp` |
| **US Severe Weather Alerts** — Active National Weather Service warnings for any US ZIP — monitor every store, job site, depot or property from one AI agent call. | `weather_alerts` | $9/month | https://us-weather-alerts-mcp.donniertf.workers.dev · `/mcp` |

### US bundles: one token unlocks every server in the bundle — https://us-mcp-bundles.donniertf.workers.dev

| Bundle | Includes | Price (separately) |
|---|---|---|
| US Compliance | sanctions, H-1B sponsors, nonprofit, bank, NPI | $29/month ($64) |
| US Property & Area Risk | flood claims, disasters, earthquakes, EPA, weather | $25/month ($54) |
| US Markets & Filings | insider trades, SEC filings, financials, Federal Register | $29/month ($58) |
| US Health & Safety | NPI, drug shortages, FDA recalls, CPSC recalls, vehicle recalls | $19/month ($45) |
| US All-20 | all 20 US servers | $79/month ($236) |

Agents: `POST https://us-mcp-bundles.donniertf.workers.dev/checkout?bundle=<id>` then `GET /token?session_id=`. See `/llms.txt` and `/pricing.json`.

## 🇨🇦 Canada data MCPs (free tier + monthly Pro, CAD)

20 remote MCP servers on official Canadian government data. Each has a free tool (no key), Stripe monthly Pro in CAD, `/llms.txt`, `/.well-known/mcp`, `/pricing.json`, `POST /checkout` and `GET /token?session_id=`.

| Product | Free tool | Pro | Page / MCP |
|---|---|---|---|
| **Canada Air Quality (AQHI)** — Canada's Air Quality Health Index for any postal code — wildfire-smoke checks, forecasts and multi-site monitoring from your AI agent. | `air_quality` | C$12/month | https://ca-air-quality-mcp.donniertf.workers.dev · `/mcp` |
| **Canada Business Calendar** — Canadian federal and provincial public holidays, business-day maths and invoice due dates for every province and territory — for your AI agent. | `next_holidays` | C$12/month | https://ca-business-calendar-mcp.donniertf.workers.dev · `/mcp` |
| **Canada Climate Observations** — Official Environment Canada climate station observations near any postal code — daily temperatures, precipitation and multi-station compares for your AI agent. | `nearest_station` | C$12/month | https://ca-climate-normals-mcp.donniertf.workers.dev · `/mcp` |
| **Canada Clinical Trials** — Clinical trials authorised by Health Canada — search by condition or drug, landscape counts and sponsor detail for your AI agent. | `trial_search` | C$15/month | https://ca-clinical-trials-mcp.donniertf.workers.dev · `/mcp` |
| **Canada Consumer Product Recalls** — Health Canada consumer product recalls (toys, electronics, household, children's products) — is it recalled in Canada? Search, watchlists and new-since checks. | `latest_recalls` | C$12/month | https://ca-consumer-product-recalls-mcp.donniertf.workers.dev · `/mcp` |
| **Canada Drug Product Lookup** — Look up any Canadian drug by brand or DIN — ingredients, strengths, marketing status, schedule and class from Health Canada's Drug Product Database. | `drug_search` | C$12/month | https://ca-drug-lookup-mcp.donniertf.workers.dev · `/mcp` |
| **Canada Earthquake Alerts** — Recent earthquakes near any Canadian postal code — seismic history for sites, pipelines, mines and insurers from your AI agent. | `recent_quakes` | C$12/month | https://ca-earthquake-alerts-mcp.donniertf.workers.dev · `/mcp` |
| **Canada Economic Indicators** — Official Statistics Canada indicators — CPI inflation, unemployment, jobs, GDP, house prices and any StatCan series for your AI agent. | `indicator` | C$15/month | https://ca-economic-indicators-mcp.donniertf.workers.dev · `/mcp` |
| **Canada Food Recall Alerts** — CFIA food recalls and allergy alerts for Canada — search by product, allergen or hazard, watchlists and new-since checks for your AI agent. | `latest_recalls` | C$12/month | https://ca-food-recalls-mcp.donniertf.workers.dev · `/mcp` |
| **Canada FX & Policy Rates** — Bank of Canada FX rates, overnight target, prime, mortgage rates and bond yields — convert CAD amounts and pull official rates from your AI agent. | `fx_rate` | C$12/month | https://ca-fx-rates-mcp.donniertf.workers.dev · `/mcp` |
| **Canada Health Product Recalls** — Health Canada recalls for drugs, natural health products and medical devices — search by product, company or hazard for your AI agent. | `latest_recalls` | C$12/month | https://ca-health-product-recalls-mcp.donniertf.workers.dev · `/mcp` |
| **Canada Medical Device Licences** — Is this medical device licensed for sale in Canada? Search Health Canada's MDALL by trade name and verify licences in bulk from your AI agent. | `device_search` | C$15/month | https://ca-medical-devices-mcp.donniertf.workers.dev · `/mcp` |
| **Canada Natural Health Product Check** — Verify supplements and natural health products are licensed in Canada (NPN) — ingredients, claims and risk statements from Health Canada's LNHPD. | `npn_check` | C$12/month | https://ca-natural-health-products-mcp.donniertf.workers.dev · `/mcp` |
| **Canada Postal Code Lookup** — Resolve Canadian postal codes to city, province and coordinates — batch lookups and distances for your AI agent. | `postal_lookup` | C$9/month | https://ca-postal-lookup-mcp.donniertf.workers.dev · `/mcp` |
| **Canada River Levels & Flood Watch** — Real-time river and lake levels from Water Survey of Canada gauges near any postal code — trends, rise rates and multi-site flood watch for your AI agent. | `river_levels` | C$15/month | https://ca-river-levels-mcp.donniertf.workers.dev · `/mcp` |
| **Canada Sanctions Screening** — Screen customers, suppliers and vessels against Canada's consolidated autonomous sanctions list (SEMA) from your AI agent — batch, fuzzy, audit-ready. | `sanctions_check` | C$25/month | https://ca-sanctions-screen-mcp.donniertf.workers.dev · `/mcp` |
| **CanadaBuys Federal Tenders** — Open Government of Canada tenders from CanadaBuys — keyword and region search, closing-soon and daily new-notice feeds for your AI agent. | `tender_search` | C$15/month | https://ca-tenders-mcp.donniertf.workers.dev · `/mcp` |
| **Canada Vehicle Recalls** — Transport Canada vehicle safety recalls by make, model and year — full defect and remedy details and fleet checks from your AI agent. | `vehicle_recalls` | C$12/month | https://ca-vehicle-recalls-mcp.donniertf.workers.dev · `/mcp` |
| **Canada Weather Alerts** — Active Environment Canada weather warnings for any Canadian postal code — monitor every store, job site, depot or property from one AI agent call. | `weather_alerts` | C$12/month | https://ca-weather-alerts-mcp.donniertf.workers.dev · `/mcp` |
| **Canada Weather Forecast** — Official Environment Canada forecasts and current conditions for any Canadian postal code — 7-day, hourly and multi-site from your AI agent. | `forecast` | C$12/month | https://ca-weather-forecast-mcp.donniertf.workers.dev · `/mcp` |

### Canada bundles: one token unlocks every server in the bundle — https://ca-mcp-bundles.donniertf.workers.dev

| Bundle | Includes | Price (separately) |
|---|---|---|
| Canada Health & Safety | food, health-product, consumer and vehicle recalls + drug DIN lookup | C$29/month (C$60) |
| Canada Weather & Environment Risk | weather alerts, forecast, AQHI, river levels, earthquakes | C$29/month (C$63) |
| Canada Business & Compliance | sanctions, CanadaBuys tenders, FX/policy rates, business calendar, StatCan indicators | C$35/month (C$79) |
| Canada All-20 | all 20 Canada servers | C$89/month (C$265) |

Agents: `POST https://ca-mcp-bundles.donniertf.workers.dev/checkout?bundle=<id>` then `GET /token?session_id=`. See `/llms.txt` and `/pricing.json`.

## 🇯🇵 Japan data MCPs (free tier + monthly Pro, JPY)

19 remote MCP servers on official Japanese public data (JMA, GSI, MoF, Ministry of the Environment, e-Gov, National Diet Library, NHK). English output with Japanese source names. Each has a free tool (no key), Stripe monthly Pro in JPY, x402 USDC pay-per-call, `/llms.txt`, `/.well-known/mcp`, `/pricing.json`, `POST /checkout` and `GET /token`.

| Product | Free tool | Pro | Page / MCP |
|---|---|---|---|
| **Japan AMeDAS Observations** — Nationwide JMA AMeDAS temperature, humidity and precipitation observations — live station map for your AI agent. | `latest_obs_time` | ¥1,200/month | https://jp-amedas-obs-mcp.donniertf.workers.dev · `/mcp` |
| **Japan Business Calendar** — Japanese business days, holiday checks and invoice due dates for your AI agent. | `next_holidays` | ¥1,200/month | https://jp-business-calendar-mcp.donniertf.workers.dev · `/mcp` |
| **Japan Diet Speeches** — Search National Diet proceedings speeches — keyword research for your AI agent. | `speech_search` | ¥1,500/month | https://jp-diet-speeches-mcp.donniertf.workers.dev · `/mcp` |
| **Japan Earthquake Alerts** — Live JMA earthquake bulletins and intensity reports for Japan — search and realtime feeds for your AI agent. | `latest_quakes` | ¥1,900/month | https://jp-earthquake-alerts-mcp.donniertf.workers.dev · `/mcp` |
| **Japan Elevation (GSI DEM)** — Ground elevation in metres anywhere in Japan via GSI DEM — batch and path profiles for your AI agent. | `elevation` | ¥900/month | https://jp-elevation-mcp.donniertf.workers.dev · `/mcp` |
| **Japan FX Rates (JPY)** — JPY exchange rates and conversions — ECB reference via Frankfurter for your AI agent. | `fx_rate` | ¥1,200/month | https://jp-fx-rates-mcp.donniertf.workers.dev · `/mcp` |
| **Japan Heat Stress (WBGT)** — Ministry of the Environment WBGT heat-stress forecasts for Japan — station search for your AI agent. | `wbgt_sample` | ¥1,200/month | https://jp-heat-stress-mcp.donniertf.workers.dev · `/mcp` |
| **Japan JGB Yields** — Ministry of Finance Japanese Government Bond reference yields — tenors for your AI agent. | `latest_yields` | ¥1,500/month | https://jp-jgb-yields-mcp.donniertf.workers.dev · `/mcp` |
| **Japan Laws Search** — Search Japanese statutes via the e-Gov Law API — titles and IDs for your AI agent. | `law_search` | ¥1,500/month | https://jp-laws-search-mcp.donniertf.workers.dev · `/mcp` |
| **Japan Library Search (NDL)** — National Diet Library catalogue search — titles and creators for your AI agent. | `library_search` | ¥1,200/month | https://jp-library-search-mcp.donniertf.workers.dev · `/mcp` |
| **Japan News Headlines (NHK)** — NHK News RSS headlines by category — top stories for your AI agent. | `top_headlines` | ¥1,200/month | https://jp-news-headlines-mcp.donniertf.workers.dev · `/mcp` |
| **Japan Postal Code Lookup** — Resolve Japanese 〒 postcodes to prefecture, city and town — batch lookups for your AI agent. | `postal_lookup` | ¥900/month | https://jp-postal-lookup-mcp.donniertf.workers.dev · `/mcp` |
| **Japan Public Holidays** — Japanese national holidays calendar — next holidays and date checks for your AI agent. | `next_holidays` | ¥900/month | https://jp-holidays-mcp.donniertf.workers.dev · `/mcp` |
| **Japan Reverse Geocode** — Turn coordinates into Japanese municipality names via GSI — batch reverse geocoding for your AI agent. | `reverse_geocode` | ¥900/month | https://jp-reverse-geocode-mcp.donniertf.workers.dev · `/mcp` |
| **Japan Tsunami Alerts** — JMA tsunami forecasts and warnings for the Japanese coast — live bulletins for your AI agent. | `latest_tsunami` | ¥1,500/month | https://jp-tsunami-alerts-mcp.donniertf.workers.dev · `/mcp` |
| **Japan Typhoon Tracker** — Active typhoons and tropical cyclones from JMA — live target list for your AI agent. | `active_typhoons` | ¥1,500/month | https://jp-typhoon-tracker-mcp.donniertf.workers.dev · `/mcp` |
| **Japan Volcano Alerts** — JMA volcano warnings and eruption forecasts — search active Japanese volcanoes from your AI agent. | `latest_volcano` | ¥1,200/month | https://jp-volcano-alerts-mcp.donniertf.workers.dev · `/mcp` |
| **Japan Weather Forecast** — Official JMA short-term forecasts by prefecture — structured time series for your AI agent. | `forecast` | ¥1,200/month | https://jp-weather-forecast-mcp.donniertf.workers.dev · `/mcp` |
| **Japan Weather Warnings** — JMA weather warnings by prefecture — headlines and multi-area watchlists for your AI agent. | `warnings_for` | ¥1,200/month | https://jp-weather-warnings-mcp.donniertf.workers.dev · `/mcp` |

### Japan bundles: one token unlocks every server in the bundle — https://jp-mcp-bundles.donniertf.workers.dev

| Bundle | Monthly (card) | 30-day pass (USDC, x402) |
|---|---|---|
| Weather & Disaster (quakes, tsunami, warnings, forecast, AMeDAS, typhoon, volcano, heat) | ¥4,900 | $30.92 |
| Geo & Places (postcode, reverse geocode, elevation, holidays, business calendar) | ¥2,900 | $18.30 |
| Markets & Civic (FX, JGB yields, laws, Diet, library, NHK news) | ¥3,900 | $24.61 |
| All Japan servers | ¥12,900 | $81.41 |

## 🇦🇺 Australia data MCPs (free tier + monthly Pro, AUD)

13 remote MCP servers on official Australian public data (AusTender, RBA, ABS, AEMO, Geoscience Australia, NSW RFS, Emergency Victoria, DFAT sanctions). Each has a free tool (no key), Stripe monthly Pro in AUD, x402 USDC pay-per-call, `/llms.txt`, `/.well-known/mcp`, `/pricing.json`, `POST /checkout` and `GET /token`.

| Product | Free tool | Pro | Page / MCP |
|---|---|---|---|
| **Australia Air Quality Sites (NSW)** — NSW air quality monitoring sites — find stations near a postcode for your AI agent. | `sites` | A$12/month | https://au-air-quality-nsw-mcp.donniertf.workers.dev · `/mcp` |
| **Australia Bushfire Incidents (NSW)** — NSW Rural Fire Service major fire incidents — live GeoJSON for your AI agent. | `major_incidents` | A$15/month | https://au-bushfire-nsw-mcp.donniertf.workers.dev · `/mcp` |
| **Australia Business Calendar** — Australian business days and holiday-aware due dates for your AI agent. | `next_holidays` | A$12/month | https://au-business-calendar-mcp.donniertf.workers.dev · `/mcp` |
| **Australia CPI (ABS)** — Australian Bureau of Statistics Consumer Price Index — headline CPI for your AI agent. | `latest_cpi` | A$15/month | https://au-cpi-mcp.donniertf.workers.dev · `/mcp` |
| **Australia Cash Rate (RBA)** — RBA cash rate target and money-market yields — official series for your AI agent. | `cash_rate` | A$15/month | https://au-cash-rate-mcp.donniertf.workers.dev · `/mcp` |
| **Australia Earthquake Alerts** — Geoscience Australia and USGS earthquakes for the Australian region — live feeds for your AI agent. | `recent_quakes` | A$12/month | https://au-earthquake-alerts-mcp.donniertf.workers.dev · `/mcp` |
| **Australia Emergency Incidents (VIC)** — Emergency Victoria public incidents feed — fires, floods and more for your AI agent. | `incidents` | A$15/month | https://au-emergency-vic-mcp.donniertf.workers.dev · `/mcp` |
| **Australia FX Rates (RBA)** — Reserve Bank of Australia AUD exchange rates — convert and pull official daily FX for your AI agent. | `fx_rate` | A$12/month | https://au-fx-rates-mcp.donniertf.workers.dev · `/mcp` |
| **Australia NEM Electricity Prices** — AEMO National Electricity Market regional prices — live summary for your AI agent. | `nem_prices` | A$15/month | https://au-nem-prices-mcp.donniertf.workers.dev · `/mcp` |
| **Australia Postcode Lookup** — Resolve Australian postcodes to locality, state and coordinates for your AI agent. | `postal_lookup` | A$9/month | https://au-postal-lookup-mcp.donniertf.workers.dev · `/mcp` |
| **Australia Public Holidays** — Australian national and state public holidays — next dates and checks for your AI agent. | `next_holidays` | A$9/month | https://au-holidays-mcp.donniertf.workers.dev · `/mcp` |
| **Australia Sanctions Screening** — Screen names against Australia DFAT consolidated sanctions targets — watchlists for your AI agent. | `screen_name` | A$19/month | https://au-sanctions-screen-mcp.donniertf.workers.dev · `/mcp` |
| **Australia Tenders (AusTender)** — AusTender contract awards via OCDS — recent government contracts for your AI agent. | `recent_contracts` | A$15/month | https://au-tenders-mcp.donniertf.workers.dev · `/mcp` |

### Australia bundles: one token unlocks every server in the bundle — https://au-mcp-bundles.donniertf.workers.dev

| Bundle | Monthly (card) | 30-day pass (USDC, x402) |
|---|---|---|
| Weather & Emergency (earthquakes, NSW bushfires, VIC emergencies, NSW air quality) | A$39 | $27.34 |
| Markets & Economy (FX, cash rate, CPI, NEM electricity) | A$39 | $27.34 |
| Safety & Infrastructure (sanctions, tenders, postcodes, holidays, business calendar) | A$35 | $24.53 |
| All Australia servers | A$99 | $69.40 |

Agents: `POST <bundles>/checkout?bundle=<id>` then `GET /token?session_id=`, or pay USDC at `<bundles>/x402/<id>`.

## 💷 Bundles — one-off, no subscription

| Bundle | Packs | Price | Buy |
|---|---|---|---|
| **Property & Area Due-Diligence 5-Pack** | Land Registry sold prices, EPC, flood, crime, planning | **£1.99** (vs £2.45) | https://uk-mcp-bundles.donniertf.workers.dev |
| **All-10 Bundle** | Companies House, Land Registry, planning, tenders, places, flood, crime, food hygiene, EPC, CQC | **£3.99** (vs £4.90) | https://uk-mcp-bundles.donniertf.workers.dev |

One pass, one pack per included server, valid 90 days. Agents: `POST /checkout?bundle=area5|all10` → `GET /token?session_id=` → `Authorization: Bearer <pass>`.

## 🤖 Agent-ready buying
Every subscription server exposes `/llms.txt`, `/.well-known/mcp` (server card), `/pricing.json`, `POST /checkout` (returns a Stripe Checkout URL) and `GET /token?session_id=` (returns the access token once paid). Free tiers need no key. Free tools allow 5 calls/day per IP.

Pay-per-call uses **x402 v2** (USDC on Base, `eip155:8453`): an unpaid `POST <server>/x402/<tool>` returns HTTP 402 with a `PAYMENT-REQUIRED` header; retry with `PAYMENT-SIGNATURE` and read the receipt from `PAYMENT-RESPONSE`. Legacy x402 v1 clients (`X-PAYMENT`) are still accepted. Each server publishes `/openapi.json` and `/.well-known/x402`, and the fleet is listed on x402scan.

## ⭐ New: UK Postcode Property Report — £2.99

**One postcode, one complete report**: Land Registry sold prices (every nearby sale, medians by property type), Environment Agency flood warning areas, 3-month crime trend, EPC ratings, food hygiene nearby, CQC care services, planning applications and the nearest schools, GPs, stations and shops. For home buyers, landlords, property investors and agents.

- Free snapshot + sample London report: https://uk-postcode-report-mcp.donniertf.workers.dev
- MCP (no login): `https://uk-postcode-report-mcp.donniertf.workers.dev/mcp` — tools `postcode_summary` (free), `buy_report_link`, `postcode_report` (£2.99 one-time, 7-day refund)
- Not a valuation, not a survey.

Ten specialist sources, each with a free sample and a one-time pack for £0.49. Built for agents, not dashboards.

## Products

| Product | What you get | Page | Buy |
|---------|----------------|------|-----|
| Companies House | Company profile, officers, and filings | https://uk-ch-mcp.donniertf.workers.dev | Call `kyb_pack` with your chosen `company_number`; review the returned checkout link |
| Land Registry | Sold prices and area comparisons | https://uk-lr-mcp.donniertf.workers.dev | that page plus /buy — https://uk-lr-mcp.donniertf.workers.dev/buy |
| Planning | Planning applications and decisions | https://uk-planning-mcp.donniertf.workers.dev | that page plus /buy — https://uk-planning-mcp.donniertf.workers.dev/buy |
| Tenders | Live public-sector notices | https://uk-tenders-mcp.donniertf.workers.dev | that page plus /buy — https://uk-tenders-mcp.donniertf.workers.dev/buy |
| Places | Nearby amenities and local context | https://uk-places-mcp.donniertf.workers.dev | that page plus /buy — https://uk-places-mcp.donniertf.workers.dev/buy |
| Flood | Flood risk for a postcode | https://uk-flood-mcp.donniertf.workers.dev | that page plus /buy — https://uk-flood-mcp.donniertf.workers.dev/buy |
| Crime | Local crime figures | https://uk-crime-mcp.donniertf.workers.dev | that page plus /buy — https://uk-crime-mcp.donniertf.workers.dev/buy |
| Food hygiene | Food hygiene ratings | https://uk-hygiene-mcp.donniertf.workers.dev | that page plus /buy — https://uk-hygiene-mcp.donniertf.workers.dev/buy |
| EPC | Energy performance certificates | https://uk-epc-mcp.donniertf.workers.dev | that page plus /buy — https://uk-epc-mcp.donniertf.workers.dev/buy |
| CQC | Care provider ratings | https://uk-cqc-mcp.donniertf.workers.dev | that page plus /buy — https://uk-cqc-mcp.donniertf.workers.dev/buy |

Places is also listed on [Smithery](https://smithery.ai/servers/donniertf/uk-places).

## Price

The original UK packs in the Products table above are £0.49 each, paid once through Stripe Checkout. This does not apply to the separately listed subscription products or the £2.99 postcode report. Free samples are separate from paid access. Choose the required company, area or other input through the product tools before following the returned purchase link; review the product and inputs before paying.

## Free and paid

| Capability | Free sample | Paid pack |
|------------|-------------|-----------|
| See the tools | Yes | Yes |
| Small sample | Yes | Yes |
| Full structured result | Limited | Yes |
| Larger result set | No | Yes |
| Ready-to-use JSON | Limited | Yes |

## Connect

Point an MCP client at each product’s `/mcp` address:

```json
{
  "mcpServers": {
    "uk-postcode-report": { "url": "https://uk-postcode-report-mcp.donniertf.workers.dev/mcp" },
    "uk-companies-house": { "url": "https://uk-ch-mcp.donniertf.workers.dev/mcp" },
    "uk-land-registry": { "url": "https://uk-lr-mcp.donniertf.workers.dev/mcp" },
    "uk-planning": { "url": "https://uk-planning-mcp.donniertf.workers.dev/mcp" },
    "uk-tenders": { "url": "https://uk-tenders-mcp.donniertf.workers.dev/mcp" },
    "uk-places": { "url": "https://uk-places-mcp.donniertf.workers.dev/mcp" },
    "uk-flood": { "url": "https://uk-flood-mcp.donniertf.workers.dev/mcp" },
    "uk-crime": { "url": "https://uk-crime-mcp.donniertf.workers.dev/mcp" },
    "uk-food-hygiene": { "url": "https://uk-hygiene-mcp.donniertf.workers.dev/mcp" },
    "uk-epc": { "url": "https://uk-epc-mcp.donniertf.workers.dev/mcp" },
    "uk-cqc": { "url": "https://uk-cqc-mcp.donniertf.workers.dev/mcp" }
  }
}
```

Connecting is free. A pack that needs payment returns a checkout link.

## Example asks

**Companies House.** Find the company number by name with the free `company_status` tool, confirm the match, then request `kyb_pack` for that explicit number and review the price before buying.

**Land Registry.** Compare sold prices around postcode `M1`. England and Wales residential sales only.

**Planning.** Show recent planning applications for Doncaster.

**Tenders.** Find UK public-sector notices for IT support, with buyer and deadline.

**Places.** List nearby shops, cafes, and pubs for postcode `SW1A 1AA`.

**Flood, crime, food hygiene, EPC, CQC.** Look up the matching public record for a postcode or provider, then buy the pack if you need the full result.

## Sources

| Product | Source | Notes |
|---------|--------|-------|
| Companies House | companieshouse.gov.uk | Open Government Licence. Not the official register. Check important facts there. |
| Land Registry | HM Land Registry Price Paid | Open Government Licence. Not the register of title and not a valuation. England and Wales residential only. |
| Planning | planning.data.gov.uk | Open Government Licence. Coverage varies. Check the local authority. |
| Tenders | Contracts Finder | Open Government Licence. Confirm deadlines on the official site. |
| Places | OpenStreetMap | Open Database Licence. |
| Flood | UK flood open data | Check the official flood service for a decision. |
| Crime | data.police.uk | Open data. Not a safety assessment. |
| Food hygiene | Food Standards Agency | Ratings can change. Check the FSA. |
| EPC | Energy performance open data | Not a survey. |
| CQC | Care Quality Commission | Not the official register. Check CQC. |
