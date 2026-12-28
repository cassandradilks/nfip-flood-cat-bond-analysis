# Pricing Flood Risk in Capital Markets
### NFIP claim losses and FEMA catastrophe bond layers

**Author:** Cassandra Dilks, Florida State University (B.S., Actuarial Science and Risk Management & Insurance)

## Research question

How large are National Flood Insurance Program (NFIP) claim losses in Florida compared with the rest of the U.S., and what would a hypothetical catastrophe-bond layer on those losses cost in expected-loss terms, relative to FEMA's actual FloodSmart Re pricing?

## Why this question

Flood losses to the NFIP are large and highly concentrated in a few events, and FEMA transfers part of that risk to capital markets through FloodSmart Re catastrophe bonds. These bonds pay investors a premium and lose principal when a single named-storm flood event pushes NFIP losses past a multi-billion-dollar attachment point. Florida accounted for most of the NFIP dollars paid in 2022 and 2024, so the project asks how well a simple model built only from public claims data can reproduce the published risk estimates behind those bonds.

## Summary

- **Named storms drive the tail.** 114 named-storm events account for 74.4% of all paid losses, and three of them (Katrina, Harvey, Sandy) exceed $9 billion in 2024 dollars.
- **A simple model lands in the right range, with wide uncertainty.** A generalized Pareto model fitted to 12 events above $1 billion gives expected losses of about 4% to 10% across four FloodSmart Re layers, bracketing the published 4.25% to 6.83%. Bootstrap ranges run up to about 19%.
- **Pricing.** FEMA's 2022-1 Class B spread is 2.5 times its published expected loss, and between 1.5 and 2.7 times this model's estimates depending on the observation window.
- **The lesson.** With so few large events, the answer depends heavily on the window and assumptions. That is why professional catastrophe models rely on large simulated event catalogs, not on a few decades of claims.

## Data

| Source | Use |
|---|---|
| OpenFEMA, NFIP Claims v3 (`NfipClaims`) | 2,731,064 claim records, 1978 to 2026. After cleaning, 2,719,886 records for 1978 to 2025 are used. |
| FRED, `CPIAUCNS` (CPI-U, not seasonally adjusted) | Inflation adjustment to 2024 dollars. |
| Artemis Deal Directory: [FloodSmart Re 2022-1](https://www.artemis.bm/deal-directory/floodsmart-re-ltd-series-2022-1/) and [FloodSmart Re 2023-1](https://www.artemis.bm/deal-directory/floodsmart-re-ltd-series-2023-1) | Layer attachment and exhaustion points, initial expected losses, coupons and (2023-1 only) attachment probabilities. |

Claims are downloaded through the OpenFEMA API one year at a time, because deep paging with `$skip` returned repeated 503 errors.

## Method

1. **Clean.** Loss per claim is building + contents + increased cost of compliance (amount paid fields). Blank payment fields are treated as $0 (in 568,572 of 568,575 rows where the building payment field is blank, the net building payment is exactly 0). Negative payments (reissued checks) are kept. One record with no state is dropped. 2026 is excluded because it is a partial year.
2. **Inflation-adjust** to 2024 dollars using annual average CPI-U.
3. **Define events.** The `floodEvent` field names storms. An event is a named storm (Hurricane, Tropical Storm or Tropical Depression) plus the year of loss, because storm names are reused across decades. This gives 114 named-storm events, which account for 74.4% of all paid losses.
4. **Fit a tail model.** Peaks-over-threshold: a generalized Pareto distribution fitted to the amounts by which event losses exceed $1 billion (2024 dollars), using the 12 such events in 2000 to 2025. Event frequency is 12 events in 26 years, or 0.46 per year.
5. **Price the layers.** 200,000 simulated years (Poisson event counts, generalized Pareto severities). Layer losses are applied per event and capped at 100% of principal per year, mirroring the bonds' per-occurrence indemnity trigger. Output: attachment probability and expected loss for each layer.
6. **Quantify uncertainty.** Bootstrap over the 26 years (300 resamples), refitting the tail each time.
7. **Sensitivity.** Rerun with the same 12 events spread over 48 years (1978 to 2025).

## Findings

**1. Losses are concentrated in a few years and, recently, in Florida.**

![Annual NFIP losses](annual_losses.png)

In 2024 dollars, 2005 alone accounts for about a fifth of all NFIP paid claims since 1978, and the three largest years (2005, 2017, 2012) for about 42%. Florida made up about 94% of U.S. NFIP losses in 2022 and about 90% in 2024.

**2. A handful of named storms drive the tail.** Largest events by nominal dollars paid: Katrina (2005) $16.3B, Harvey (2017) $9.1B, Sandy (2012) $9.0B, Helene (2024) $6.8B, Ian (2022) $4.9B. Sandy falls just under $9B in nominal dollars but above it in 2024 dollars, which matters for layers that attach near $9B.

**3. A simple historical model brackets the published expected losses, but the data cannot pin them down.**

![Modeled vs published expected loss](layer_expected_loss.png)

| Layer | Published expected loss | Model, 26-year frequency | Model, 48-year frequency | Bootstrap 5th to 95th pct (26-year) |
|---|---|---|---|---|
| 2022-1 Class A ($9B to $10B) | 4.25% | 7.5% | 4.2% | 0.4% to 14.6% |
| 2022-1 Class B ($7B to $9B) | 5.48% | 9.1% | 5.2% | 0.7% to 18.0% |
| 2023-1 Class A ($8B to $10B) | 5.35% | 8.0% | 4.5% | 0.4% to 15.7% |
| 2023-1 Class B ($7B to $8B) | 6.83% | 9.7% | 5.5% | 0.9% to 19.0% |

For all four layers, the published figure lies between the 48-year and 26-year estimates and inside the bootstrap range. The tail shape parameter is 0.60, but its bootstrap 90% range (−1.49 to 1.09) spans both bounded and infinite-mean tails: 12 events cannot determine how extreme the worst case is. The choice of observation window alone moves expected losses by roughly a factor of two.

**4. FEMA's pricing is consistent with the longer-window view.** The 2022-1 Class B spread of 13.75% is 2.51 times its published expected loss. Against this model's expected loss for the same layer it is 2.65 times under the 48-year frequency but only 1.49 times under the 26-year frequency. The claims data alone cannot say which is right.

## Limitations

- **Claim payments are not the bonds' defined losses.** The bonds measure NFIP losses under their own definitions, which can include adjusting expenses. For example, Hurricane Helene is $6.8B in claim payments here, while Artemis reports partial principal repayments and maturity extensions on the 2022-1 Class B and C tranches after Helene ([Artemis](https://www.artemis.bm/news/two-floodsmart-re-cat-bonds-see-partial-repayments-extend-for-1-year-on-nfip-helene-loss-uncertainty)); the Class B tranche attaches at $7B.
- **Very few tail observations.** Three events exceed $7B in 2024 dollars. The 95% interval on the yearly rate of such events is roughly 2% to 34% for 2000 to 2025.
- **Event labels are incomplete before 2000.** Named-storm labels cover about 30% of dollars in the 1980s and 1990s versus 73% to 85% since 2000, which is why the baseline window starts in 2000. The 48-year sensitivity assumes no unlabeled pre-2000 events above $1B, which is an optimistic assumption. Annual totals show that no pre-2000 year exceeded about $2.7B in 2024 dollars.
- **Inflation adjustment only.** There is no adjustment for growth in insured exposure or changes in coverage and rating over time.
- **CPI.** October 2025 CPI was not collected, so the 2025 average uses 11 months. The base year, 2024, is complete.
- **Climate and stationarity.** The model assumes the historical event rate is stable and makes no attempt to attribute recent large losses to climate change; rising losses also reflect inflation, growth in insured property and improved event labeling. NOAA's Geophysical Fluid Dynamics Laboratory concludes it is premature to attribute past changes in Atlantic hurricane activity to greenhouse warming, while model projections point to more intense storms and higher rainfall rates later this century (Knutson, NOAA GFDL, https://www.gfdl.noaa.gov/global-warming-and-hurricanes/). Changes in NFIP policy are also not modeled.
- **Event definition.** Non-named flood events (for example, severe-storm floods) are excluded, as the bonds cover named storms. About 28% of claims carry no event label.
- **Published figures.** Artemis lists "initial expected loss" for each tranche without stating the period it covers. Market convention is expected loss in any given year (see [Verisk's description](https://verisk.com/blog/modeling-fundamentals-so-you-want-to-issue-a-cat-bond)), so the figures are treated here as annual. This was not confirmed against the offering circulars. The 2022-1 Class C tranche ($6B to $7B, 7.17% initial expected loss) is not modeled.
- This is an educational analysis, not a pricing model for investment use.

## Implications and next steps

This analysis does not test policies or forecast future losses. It shows that NFIP losses are dominated by a few named storms, that Florida's share has been large in recent years, and that 26 to 48 years of claims data leave expected losses on high layers uncertain by roughly a factor of two or more. Extensions that would address those limits:

- Adjust for exposure (policies in force and insured values) to separate growth in what is insured from changes in the hazard.
- Build a longer event set from NOAA's HURDAT2 storm-track record or modeled catalogs, so fewer conclusions rest on 12 events.
- Run illustrative stress tests that raise the frequency or severity of large events, to see how sensitive layer prices are to a changing hazard. These would be scenarios, not forecasts.
- Study how mitigation, such as elevating or flood-proofing buildings, would change expected losses, and what that implies for premiums and affordability. That requires property-level data not used here.

## Reproducing this analysis

Requirements: Python 3, pandas, numpy, scipy, matplotlib, requests. Run `NFIP_flood_cat_bond_analysis.ipynb` top to bottom. The year-by-year download takes about an hour because of retries. The full claims file is not included in this repository because of its size.

Files in this repository:
- `NFIP_flood_cat_bond_analysis.ipynb`: full analysis with outputs
- `nfip_annual_losses_real.csv`: annual losses, Florida vs. rest of U.S., millions of 2024 dollars
- `nfip_named_storm_events.csv`: loss by named-storm event
- `annual_losses.png`, `layer_expected_loss.png`: figures

## AI assistance

Developed with AI assistance (Claude) for code review, debugging and discussion of methodology. All analysis choices were reviewed by the author.
