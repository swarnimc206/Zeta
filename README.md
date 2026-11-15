# Zeta — Market Requirements Document (MRD) v1.1

Universal Multi-Provider Intelligence Platform · Nov 15, 2026 · @Chinmay

```
```

## 1. Document control

This MRD turns the Zeta Product Discovery brief (v1.0, 12 Nov 2026) into testable requirements an engineering team can build the MVP from.

| Field | Value |
| --- | --- |
| Product | Zeta — Universal Multi-Provider Intelligence Platform |
| Version | 1.1 (supersedes Discovery v1.0) |
| Audience | Product, engineering, design, QA, legal |
| Scope | MVP: Ride Comparison, Rider Intelligence, Product Price Comparison |
| Target market | India, launch city Bengaluru |

**How to read requirements**

- IDs follow `<AREA>-<NN>`: RC (Ride Comparison), RI (Rider Intelligence), PC (Price Comparison), CORE (shared platform), NFR (non-functional), CMP (compliance).
- Priority uses MoSCoW: **M** = Must for MVP, **S** = Should, **C** = Could, **W** = Won't (this release).
- Every Must has an acceptance criterion written so QA can turn it into a test case.

## 2. Executive summary

Zeta is a provider-agnostic decision layer: it pulls offers from competing apps, normalizes them, ranks them against the user's criteria, and hands the user off to complete the action.

- **Who:** urban customers booking rides, gig drivers choosing jobs, and online shoppers comparing sellers.
- **MVP bet:** one shared core can serve three very different decisions — a customer picking a ride, a driver picking a job, a shopper picking a seller — by adding only a domain module and provider adapters.
- **Data rule:** live data only via authorized interfaces; everything else is clearly labeled simulated data.
- **Action rule:** Zeta recommends and deep-links; it books or accepts only where a provider officially allows it.
- **MVP exit test:** users pick Zeta's top recommendation ≥ 50% of the time, and a new provider adapter ships in ≤ 5 engineering days without core changes.

## 3. Market context & opportunity

Indian consumers and gig workers routinely juggle 2–4 competing apps per category, and no neutral layer compares them in one view.

| Category | Providers named in brief | Comparison pain | MVP? |
| --- | --- | --- | --- |
| Mobility (customer) | Uber, Ola, Rapido | Fare, ETA and surge differ by minute | Yes |
| Mobility (driver) | Uber, Ola, Rapido | Multi-apping while driving is unsafe | Yes |
| E-commerce | Amazon, Flipkart | Price, delivery fee, offers, delivery date | Yes |
| Food delivery | Swiggy, Zomato | Fees, discounts, delivery time | Later |
| Quick commerce | Zepto, Blinkit, BigBasket | Basket price, slot availability | Later |

**Competitive alternatives today**

- Manual app-switching (the default behavior Zeta replaces).
- Single-domain comparison sites and browser price trackers for e-commerce.
- In-app recommendations that optimize only within one provider's ecosystem.

**Zeta's differentiation:** one cross-provider engine, transparent "why this option" explanations, and a voice-first mode for drivers.

Market sizing (TAM/SAM/SOM) is not in the discovery brief and is listed under Open questions.

## 4. Target users & personas

Three primary personas drive the MVP; each maps to one use case.

| Persona | Profile | Goal | Top pain points | Key constraint |
| --- | --- | --- | --- | --- |
| **P1 — Commuter Customer** | Urban professional, 2–3 ride apps installed, books daily | Cheapest or fastest ride that meets comfort needs | Opening 3 apps; surge surprises; unclear ETAs | Decision in < 30 s |
| **P2 — Multi-app Driver** | Bike-taxi or cab driver logged into 2+ platforms | Maximize net earnings per hour | Judging payout vs. pickup distance while riding; fuel cost blind spots | Must not handle phone while moving |
| **P3 — Value Shopper** | Price-conscious online buyer | Lowest total cost with acceptable delivery date | Different fees, offers and delivery dates per site | Trusts only verifiable prices |

**Secondary stakeholders:** provider partners (data/API access), Zeta ops team (adapter onboarding, monitoring), and regulators (data protection, road safety).

## 5. Problem statements & jobs-to-be-done

Each persona has one core job; the optimization criteria from the brief become the ranking inputs.

| Persona | Job-to-be-done | Optimization criteria (ranking inputs) |
| --- | --- | --- |
| P1 Customer | When I need to travel now, show me the best ride across apps so I can book in one tap. | Fare, ETA (pickup + trip), vehicle type/comfort, provider rating, personal preference |
| P2 Driver | When a job request arrives, tell me by voice if it beats my alternatives so I can decide without touching my phone. | Net earnings (payout − fuel/operating cost), pickup distance, trip time, earnings per hour, safety |
| P3 Shopper | When I want a product, show the lowest total cost and delivery date across sellers so I can buy with confidence. | Item price, delivery fee, applicable offers, delivery date, seller rating, return policy |

**Shared problem for engineering:** each provider exposes different fields, units and freshness. The platform must map them into one comparable model per domain without hard-coding any provider into the core.

## 6. MVP scope

The MVP ships three use cases on one shared core, with a mobile app (customer + shopper), a driver voice mode, and an internal admin console.

**In scope**

- Ride Comparison across ≥ 3 mobility providers (live or simulated).
- Rider Intelligence with voice announcements and voice accept/skip intent for ≥ 2 driver platforms (simulated job feed acceptable).
- Product Price Comparison across ≥ 2 e-commerce providers for a curated catalog of ≤ 500 SKUs.
- Deep-link handoff to the provider app/site to complete the action.
- User preferences, transparent ranking explanations, and a data-source label on every offer.
- Admin console to register providers, toggle live/simulated mode, and tune ranking weights.

**Out of scope (Won't, this release)**

- Payments, wallets, or in-app checkout inside Zeta.
- Automatically accepting driver jobs on a provider's behalf without an authorized API.
- Screen-scraping or reverse-engineering provider apps.
- Food delivery, grocery, travel, ticketing, logistics modules.
- Cities beyond Bengaluru; languages beyond English, Hindi and Kannada voice.

**Data strategy**

| Mode | When used | User-facing label | Allowed actions |
| --- | --- | --- | --- |
| Live (authorized) | Provider grants API, partner feed or affiliate access | "Live from \<provider>" + timestamp | Deep link; booking only if the API permits |
| Simulated | No authorized access yet | "Simulated data — for demo" banner on every card | Display and ranking only; no handoff that implies a real price |

## 7. Functional requirements by use case

Each use case lists its requirements with priority and a testable acceptance criterion.

### 7.1 Ride Comparison (P1 Customer)

| ID | Requirement | Pri | Acceptance criterion |
| --- | --- | --- | --- |
| RC-01 | User enters pickup (GPS default) and drop location | M | Pickup auto-fills from GPS within 3 s; drop supports search + map pin |
| RC-02 | Fetch quotes from all enabled mobility providers in parallel | M | Results from ≥ 3 providers render within 3 s p95; a slow provider never blocks others |
| RC-03 | Show normalized offer cards: provider, vehicle type, fare (₹), pickup ETA, trip ETA, surge flag | M | Every card shows all six fields or an explicit "unavailable" |
| RC-04 | Rank offers by user's chosen mode: Cheapest, Fastest, Best value, Most comfortable | M | Switching mode re-ranks in < 200 ms without refetch |
| RC-05 | Show a one-line "why this is #1" explanation | M | Explanation names the top 1–2 deciding factors with values |
| RC-06 | Deep-link to provider app with pickup/drop prefilled | M | Handoff opens provider app (or store page if not installed) in 1 tap |
| RC-07 | Filter by vehicle type (bike, auto, mini, sedan, SUV) | S | Filter persists for the session |
| RC-08 | Save favorite places (home, work) | S | Saved places appear as one-tap chips |
| RC-09 | Fare-drop alert: notify when a provider's fare falls below a set amount | C | Push notification within 60 s of threshold being met |
| RC-10 | Price history per route | W | — |

### 7.2 Rider Intelligence (P2 Driver)

| ID | Requirement | Pri | Acceptance criterion |
| --- | --- | --- | --- |
| RI-01 | Driver profile: vehicle type, fuel type, mileage (km/l or km/kWh), fuel price, home zone | M | Profile required before first job evaluation |
| RI-02 | Ingest incoming job offers from connected platforms (live where authorized, else simulated feed) | M | Job appears in Zeta within 1 s of ingestion |
| RI-03 | Compute net earnings = payout − (pickup km + trip km) × cost per km | M | Calculation matches a reference spreadsheet within ₹1 on 50 test jobs |
| RI-04 | Compute earnings per hour including pickup time | M | Shown alongside net earnings on every job |
| RI-05 | Score each job vs. driver's target ₹/hr and vs. other open jobs; label Good / OK / Poor | M | Label thresholds configurable per driver |
| RI-06 | Voice announcement: "Rapido, ₹142 net, 1.2 km pickup, Good" | M | Spoken within 1.5 s of job arrival; ≤ 8 s long |
| RI-07 | Driving mode: no touch input required; screen shows only large-text summary | M | All core flows completable by voice; UI passes a glanceability review (≤ 2 s read) |
| RI-08 | Voice intent "accept" / "skip": triggers provider-authorized accept, else opens provider app at that job | M | Intent recognized ≥ 90% in a 70 dB road-noise test set |
| RI-09 | Daily earnings summary across platforms | S | Summary at end of shift with totals per platform |
| RI-10 | Suggest a better zone to reposition to | C | Uses historical demand; shown only when parked |
| RI-11 | Auto-accept jobs on any platform | W | Excluded for safety and provider-terms reasons |

### 7.3 Product Price Comparison (P3 Shopper)

| ID | Requirement | Pri | Acceptance criterion |
| --- | --- | --- | --- |
| PC-01 | Search by keyword, or paste a product URL from a supported provider | M | URL paste resolves to the matching product in ≤ 2 s |
| PC-02 | Product matching across providers by GTIN/EAN, model number, then attribute similarity | M | ≥ 95% precision on a 200-pair labeled test set |
| PC-03 | Show total cost = price + delivery fee − best applicable offer, with delivery date | M | Total cost breakdown visible on tap |
| PC-04 | Rank by Lowest total cost, Fastest delivery, Best rated seller | M | Default sort = Lowest total cost |
| PC-05 | Flag offers needing conditions (bank card, coupon, membership) | M | Conditional offers shown separately, never in the headline price |
| PC-06 | Show price freshness timestamp | M | Prices older than 30 min marked "may have changed" |
| PC-07 | Deep-link / affiliate link to product page | M | 1 tap to provider product page |
| PC-08 | Price-drop watchlist with alerts | S | Alert within 1 h of a qualifying drop |
| PC-09 | Compare variants (color, storage) side by side | C | — |
| PC-10 | In-app checkout | W | — |

## 8. Shared platform core requirements

The core is domain-neutral: adding a provider means writing one adapter, and adding a domain means writing one module, with zero changes to core services.

### 8.1 Core capabilities

| ID | Capability | Requirement | Pri | Acceptance criterion |
| --- | --- | --- | --- | --- |
| CORE-01 | Provider contract | Every adapter implements one interface: `capabilities()`, `getOffers(query)`, `getOfferDetail(id)`, `buildHandoff(offer)`, optional `performAction(offer, action)`, `health()` | M | Contract tests pass for every adapter in CI |
| CORE-02 | Adapter registry | Providers registered via config (id, domain, mode live/simulated, credentials ref, rate limits) | M | New provider enabled from admin console without redeploy |
| CORE-03 | Normalization | Adapters output a domain canonical model (`RideOffer`, `JobOffer`, `ProductOffer`) extending a shared `Offer` base | M | Schema validation rejects non-conforming offers and logs them |
| CORE-04 | Fan-out & aggregation | Query all providers in parallel with per-provider timeout (default 2.5 s) and circuit breaker | M | One failing provider degrades to "unavailable" card, never an error page |
| CORE-05 | Optimization engine | Pluggable strategy per domain; weighted multi-criteria score, weights from user prefs + domain defaults | M | Strategy swappable via config; unit tests per strategy |
| CORE-06 | Recommendation & explanation | Returns ranked list + top factors for each item | M | Every ranked list has a non-empty explanation for #1 |
| CORE-07 | User preferences | Store per-domain preferences (mode, filters, weights, saved places, driver profile) | M | Preferences sync across sessions within 5 s |
| CORE-08 | Voice | Speech-to-text, intent parsing, text-to-speech behind a provider-neutral interface | M | Supports English + Hindi at MVP; Kannada = S |
| CORE-09 | Notifications | Push + in-app channels with per-user quiet hours | S | Alerts respect quiet hours |
| CORE-10 | Handoff | Generate deep links / universal links with prefilled parameters | M | Handoff success logged per provider |
| CORE-11 | Caching | Short-TTL cache per domain (rides 30 s, jobs none, products 15 min) | M | TTLs configurable per provider |
| CORE-12 | Audit log | Log every recommendation shown, chosen option and handoff | M | Logs queryable by user id and time range |
| CORE-13 | Admin console | Manage providers, modes, weights, feature flags | M | Role-based access; every change audited |

### 8.2 Canonical data model (minimum fields)

| Model | Fields |
| --- | --- |
| `Offer` (base) | `offerId`, `providerId`, `domain`, `dataMode` (live/simulated), `fetchedAt`, `expiresAt`, `price` (amount, currency), `handoff` |
| `RideOffer` | + `vehicleType`, `pickupEtaSec`, `tripEtaSec`, `surgeMultiplier`, `capacity`, `providerRating` |
| `JobOffer` | + `payout`, `pickupDistanceKm`, `tripDistanceKm`, `estTripTimeSec`, `pickupPoint`, `dropPoint`, `expiresInSec` |
| `ProductOffer` | + `productKey` (GTIN/model), `sellerName`, `itemPrice`, `deliveryFee`, `offers[]` (conditional flag), `deliveryDate`, `sellerRating`, `returnPolicy` |

The architecture diagram below shows how a request flows through these components.

&#91;embedded content: Zeta MVP architecture · 6 layers\]

Provider-specific code lives only in adapters; domain modules add a canonical model and a ranking strategy, and everything else is shared.

## 9. Non-functional requirements

The MVP targets responsiveness and safety first, then extensibility; scale targets are sized for a single-city pilot.

| ID | Area | Requirement | Target |
| --- | --- | --- | --- |
| NFR-01 | Latency | Ride comparison end-to-end | ≤ 3 s p95 |
| NFR-02 | Latency | Driver job evaluation + voice start | ≤ 1.5 s p95 |
| NFR-03 | Latency | Product search results | ≤ 2 s p95 |
| NFR-04 | Availability | Core API uptime | ≥ 99.5% monthly |
| NFR-05 | Scale | Pilot load | 5,000 DAU, 50 req/s peak, horizontally scalable |
| NFR-06 | Extensibility | New provider adapter | ≤ 5 engineer-days, no core code change |
| NFR-07 | Extensibility | New domain module | ≤ 4 weeks, no core code change |
| NFR-08 | Security | Transport and storage | TLS 1.2+; AES-256 at rest; provider credentials in a secrets vault |
| NFR-09 | Security | Auth | OAuth 2.0 / OIDC; phone OTP login for users; RBAC for admin |
| NFR-10 | Privacy | Location data | Precise location retained ≤ 30 days, then aggregated |
| NFR-11 | Observability | Telemetry | Traces, metrics and logs per provider call; dashboards for latency, error rate, freshness |
| NFR-12 | Reliability | Provider failure | Circuit breaker opens after 5 consecutive failures; auto-retry with backoff |
| NFR-13 | Accessibility | App UI | WCAG 2.1 AA; driver mode font ≥ 24 pt |
| NFR-14 | Localization | Languages | English, Hindi (M); Kannada (S) |
| NFR-15 | Testability | Coverage | ≥ 80% unit coverage on core; contract tests per adapter |

## 10. Data, legal & compliance constraints

Authorized access is a hard gate: no adapter goes live without a documented permission basis, and legal sign-off is required per provider.

| ID | Constraint | Requirement | Pri |
| --- | --- | --- | --- |
| CMP-01 | Authorized access only | Live data only via public APIs, partner agreements or affiliate programs; no scraping or app automation | M |
| CMP-02 | Provider terms | Each adapter stores its permission basis, allowed fields, cache limits and attribution rules | M |
| CMP-03 | Simulated data labeling | Simulated offers carry a visible label on every surface (card, voice, notification) | M |
| CMP-04 | Data protection (India DPDP Act) | Explicit consent per purpose (location, preferences, voice); data export and deletion on request | M |
| CMP-05 | Voice data | Audio processed for intent only; raw audio not stored unless user opts in | M |
| CMP-06 | Driver safety | No mandatory touch interaction while vehicle speed > 5 km/h; voice-only in driving mode | M |
| CMP-07 | Price transparency | Conditional offers never shown as the headline price; freshness timestamp always shown | M |
| CMP-08 | Neutrality disclosure | If any provider pays Zeta (affiliate/commission), disclose it and never let it alter ranking silently | M |
| CMP-09 | Audit readiness | Retain recommendation and consent logs ≥ 1 year | S |

Legal review should confirm the exact DPDP obligations and provider terms before any live launch; this MRD is not legal advice.

## 11. Success metrics & MVP validation

The MVP passes if users act on Zeta's recommendations and the core proves extensible; targets are initial hypotheses to recalibrate after the first 4 weeks.

| Metric | Use case | Definition | MVP target |
| --- | --- | --- | --- |
| Recommendation acceptance | All | % of sessions where user hands off on the #1 option | ≥ 50% |
| Handoff rate | RC, PC | % of comparison sessions ending in a handoff | ≥ 35% |
| Time to decision | RC | Search to handoff | ≤ 30 s median |
| Savings perceived | RC, PC | Avg. ₹ difference between chosen and median offer | Report weekly; no target |
| Driver net-earnings uplift | RI | Net ₹/hr vs. driver's 2-week baseline | +10% |
| Phone touches while moving | RI | Touches per hour at speed > 5 km/h | ≤ 1 |
| Voice intent accuracy | RI | Correct accept/skip recognition | ≥ 90% |
| Match precision | PC | Correct cross-provider product matches | ≥ 95% |
| D7 retention | All | Users active 7 days after install | ≥ 30% |
| Adapter lead time | Core | Engineer-days to add a provider | ≤ 5 |
| Domain extensibility proof | Core | PC module built with zero core changes | Pass / fail |

## 12. Release plan

The MVP ships in five phases over about 24 weeks, ordered so the core is proven on rides before the e-commerce module tests extensibility.

&#91;embedded content: MVP roadmap · 5 phases, 4 gates, 24 weeks\]

Each gate must pass before the next phase starts; the e-commerce phase is the extensibility proof, so any core change it needs is logged as a defect.

| Phase | Weeks | Deliverables | Exit gate |
| --- | --- | --- | --- |
| 0 Foundations | 1–4 | CORE-01 to CORE-07, CORE-13; simulated feeds for all providers; CI with contract tests | All adapters pass contract tests; admin console toggles live/simulated |
| 1 Ride Comparison | 5–10 | RC-01 to RC-06; 3 mobility adapters; handoff | NFR-01 met; internal dogfood ≥ 20 users |
| 2 Rider Intelligence | 11–16 | RI-01 to RI-08; voice stack (CORE-08); driving mode | Voice intent ≥ 90%; safety review signed off |
| 3 Product Price Comparison | 17–20 | PC-01 to PC-07; 2 e-commerce adapters; 500-SKU catalog | Match precision ≥ 95%; zero core code changes |
| 4 Pilot | 21–24 | Bengaluru pilot with customers, drivers, shoppers; metrics dashboards | Section 11 targets reviewed; go / no-go decision |

## 13. Risks, assumptions & dependencies

The biggest risk is provider access: without authorized feeds the MVP proves the architecture but not real-world value.

| Risk | Impact | Likelihood | Mitigation |
| --- | --- | --- | --- |
| Providers refuse API/partner access | High | High | Start with affiliate programs (e-commerce); simulated mode for mobility; pitch Zeta as demand source |
| Provider terms forbid comparison or caching | High | Medium | Per-adapter legal review (CMP-02); configurable cache TTLs |
| Stale prices erode trust | High | Medium | Freshness timestamps, short TTLs, "may have changed" flag |
| Voice recognition fails in road noise | Medium | Medium | Noise-robust STT, confirmation tone, fallback to large single-tap button when parked |
| Driver distraction liability | High | Low | Voice-only driving mode (CMP-06), safety review before pilot |
| Product matching errors | Medium | Medium | GTIN-first matching, human-reviewed catalog for MVP |
| Perceived bias toward paying providers | Medium | Low | Neutrality disclosure (CMP-08), ranking audit log |

**Assumptions**

- Users accept a handoff to the provider app instead of booking inside Zeta.
- Drivers will grant Zeta notification or job-feed access where platforms allow it.
- Simulated data is acceptable to pilot users when clearly labeled.

**Dependencies**

- Provider APIs / affiliate programs and their legal sign-off.
- Maps and geocoding service (distance, ETA estimates).
- Speech-to-text and text-to-speech services supporting Indian English and Hindi.
- Push notification service (FCM/APNs).

## 14. Open questions & decisions needed

These decisions block or reshape parts of the build and need an owner before Phase 1 ends.

- [ ] Which providers can grant authorized access first, and through which channel (API, partner feed, affiliate)?
- [ ] Business model: affiliate commission, driver subscription, B2B data/insights, or a mix?
- [ ] Market sizing (TAM/SAM/SOM) for Bengaluru pilot and India rollout.
- [ ] Driver job ingestion: is there any authorized path on Android (platform APIs, partner SDK), or is RI simulated-only for MVP?
- [ ] Client stack: native vs. cross-platform (React Native/Flutter) for the mobile app.
- [ ] Voice provider choice and on-device vs. cloud processing for privacy and latency.
- [ ] Default ranking weights per domain — to be set from pilot user research.
- [ ] Pilot size and recruitment plan for customers, drivers and shoppers.
