# Saved & Savoured: product requirements document

*A personal product I designed and built to turn my Google Maps saved places into decisions: where I've been, what I loved, and where my friends and I would all want to eat.*

**Status:** V1 live for friends (static site plus a shared-group database). V2 items listed below.
**Owner:** me (problem, product decisions, build, testing).

---

## The 60-second version

I moved to the US and started saving every place I wanted to try or had loved. A few months in, I had hundreds of pins and no way to use them. Google Maps is a great place to *save* a place, but it can't answer the questions I actually ask: *have I been there? how much did I like it? and does it overlap with where my friends want to go?*

So I built a tool that takes my Google Maps saves, lets me tag each place once (been there, my rating, price, neighbourhood), sorts everything into types and cuisines, writes me a short read of my own taste, and compares my list with friends' lists to find places we'd all enjoy.

The most interesting part wasn't the build. It was finding out that the "obvious" design (read my saved places through an API) is blocked, and then deciding what to build instead.

---

## 1. Problem statement

I love to travel and to explore new places in a city. Since moving to the US I have been going out a lot and saving every place I go to or want to go to. Google Maps is great for saving places, but it has no way to filter saved places by:

1. **whether I've been there**,
2. **how much I liked it**, and, most importantly,
3. **whether the restaurant overlaps with my friends' saved places.**

The result is that my saved list grows, but I make dinner decisions from memory, from the last thing I saw on social media, or from the same five places I already know.

### Who it's for
- **Primary user:** me, a frequent explorer with a large saved list (hundreds of places) who wants to use it.
- **Secondary user:** my friends, who each have their own saved lists and who I regularly plan meals with.

### The jobs to be done
- "When I'm deciding where to eat, show me places I saved but haven't been to, near where I am, that fit my mood and budget."
- "When I'm planning with friends, show me where our tastes overlap so we stop going in circles."
- "When I look back, tell me what I actually like, so I can find more of it."

---

## 2. Goals and non-goals

### Goals (V1)
| # | Goal |
|---|---|
| G1 | Get my saved places in with as little effort as possible. |
| G2 | Let me mark, per place: **been there**, **my own rating**, **price**, **neighbourhood**. |
| G3 | Sort every place into a **type** (restaurant, café and bakery, bar, sweets, markets, things to do, parks and outdoors, shopping) and every restaurant into a **cuisine**. |
| G4 | Give me a short, honest **summary of my taste** from my own data. |
| G5 | Let a friend upload their list and show **where we overlap**. |
| G6 | Make recommendations that respect filters: type, cuisine, neighbourhood on a map, budget, and been / not been. |

### Non-goals (for now)
- Reading my saved places **live** from my Google account (see "What blocked me", below).
- Replacing Google Maps. It remains the place I navigate and save.
- Reviews, bookings or reservations.
- A mobile app. V1 is a web page.

---

## 3. What blocked me (and how I decided what to do)

My first design was the obvious one: **read my saved lists directly through a Google API.** I researched it before building and tried it.

| What I tried | What I found |
|---|---|
| Google Maps Platform (Places API etc.) | It can search for places and return details, but has **no API for a user's personal Saved lists**. |
| The official Data Portability API | The only official route to saved-place data. It needs a Google Cloud project, OAuth consent, and a restricted scope, and it is **only offered in certain countries**. My account's region isn't covered, so it was a dead end for me. |
| Scraping or browser automation | Fragile and likely against Google's terms. I ruled it out. |
| Takeout scheduled exports into Drive | Official and automatic, but only **every 2 months for 1 year** (about six snapshots). Too slow to feel "live", so I dropped it. |

**Decision:** V1 uses **Google Takeout** (a manual export you can drop straight into the site as a `.zip`, no unzipping), plus a **search-and-add box** so new places never need Takeout at all. The live API link is a **V2** feature, and the product design doesn't depend on it.

I chose this over waiting for the "perfect" integration because the value is in the tagging, the taste summary and the overlap, not in the import step.

---

## 4. The product (what V1 does)

**1. Bring places in**
- Drop the Takeout `.zip` and the site reads it in the browser. Nothing is uploaded for this step.
- Or search for any place by name and add it. The search runs on OpenStreetMap (free, no key) and fills in the address, neighbourhood and category.

**2. Tag each place (the core interaction)**
Each place has a **Tag** panel:
- **Been there**: yes or no.
- **My rating**: 1 to 5 stars.
- **Price per person**: $ to $$$$, or a dollar amount.
- **Want to go**: a heart for unvisited places I'm keen on.
- **Neighbourhood**: typed, or suggested from the map (I confirm every suggestion).

A **"needs tagging" filter** shows only places missing a neighbourhood, a price from me, or a rating on places I've been to, so I can work through the list in batches instead of facing hundreds of rows.

**3. Automatic sorting**
Every place gets a type and (for restaurants) a cuisine from layered rules: a known-places list I curated first, then keyword rules on the name and my notes, then OpenStreetMap's own tags for places found by search. Anything I correct is remembered and re-applied on the next upload. Items it can't place go to "Not sure where / other" rather than being guessed.

**4. Location filters**
A country, state and city filter, plus a neighbourhood map of NYC. Takeout has no coordinates, so I infer each place's region from its saved-list name, its neighbourhood and the name text, and the page shows how sure it is.

**5. Taste summary**
For each person: what they save most, their usual price level, their favourite neighbourhoods, and how much they follow through (the share of saves they've visited).

**6. Recommendations ("What are you in the mood for?")**
Top three places for a chosen type, cuisine, neighbourhood and budget, with a reason for each. A shared **been / not been** filter applies across all sections.

**7. Overlap with friends**
Friends join through a private group link and add their own list. The page shows places that fit everyone, by type, cuisine and neighbourhood.

**8. Insights**
Where I go, what I eat, what I spend, and which parts of the city keep pulling me back, drawn on a map.

**Optional: live AI (local only).** A small local server can have an LLM write the taste notes and top three live, using my filters and neighbourhood map. I run it on my own computer only, so the API key never reaches the hosted site.

---

## 5. How it's built (and why)

| Choice | Why |
|---|---|
| **One static HTML page, vanilla JavaScript** | Zero hosting cost, nothing to maintain, easy for friends to open. |
| **GitHub Pages** for hosting | Free, shareable link. |
| **Supabase** (shared database) for groups | Friends need to see each other's lists. No sign-in: a **private group code** is the access key, and the database is only reachable through a few controlled functions. Your edit token stays on your device. |
| **OpenStreetMap search** | Free and key-less, so friends can use it without me paying per lookup. |
| **Embedded NYC neighbourhood shapes** | Lets me turn a latitude and longitude into a neighbourhood with no external service. |
| **Rules first, LLM second** | Rules are free, instant, explainable and testable. I only use an LLM where rules run out. |
| **Notes stay private** | The synced data never includes my raw notes, only a favourite or avoid flag. |

**A note on keys:** the database key visible in the page is the public "anon" type that is designed to be in a browser. Real access control is in the database rules. The AI key is never in the page.

---

## 6. What I built vs. what I'd planned

I'm being specific here because the original plan was wider than V1.

| Planned capability | Status | Notes |
|---|---|---|
| Take Google Saved places via API | **Not possible, moved to V2** | No personal-lists API; the official portability API isn't offered in my region. Takeout zip and search-and-add instead. |
| Mark been there | **Built** | Syncs to the group. |
| Mark my rating | **Built** | 1 to 5 stars, feeds recommendations. |
| Mark places I *want* to go | **Built** | A want-to-go flag per place: filterable everywhere, boosts the top three, clears itself when I mark the place visited. |
| Filter by the city I'm in | **Built** | Defaults to my biggest city; the NYC neighbourhood map only opens for New York City. |
| Neighbourhood from OpenStreetMap | **Built, with a human check** | Matches a place by name, finds the neighbourhood from coordinates, and shows the suggestion for me to accept. |
| Price range from OpenStreetMap | **Not possible** | OpenStreetMap has no restaurant prices. Price is a category-based estimate until I set it. |
| Cuisine from OpenStreetMap | **Partly built** | Used for places found by search. Takeout places use rules and my curated list. |
| **LLM prompt to identify type and cuisine** | **Built as a batch step, not yet a live API call in the app** | One shared prompt with a fixed list of types and cuisines, a confidence score and "unknown" as a valid answer. Code rejects anything off-list. I ran it over all 1,043 saved places using AI assistants in a session; `tools/llm_tag.py run` does the same through the API once a key is set. High-confidence tags are applied only to places the rules were merely guessing; hand-checked tags are never overwritten. |
| Categorise into food, bakery, park etc. | **Built** | Rule-based, with corrections remembered. |
| Taste summary | **Built** | Rule-based text from my data; optional live AI version runs locally. |
| Friend upload and overlap | **Built** | Via a private group link. |

---

## 7. How I measure whether the tagging is right

**Honest status:** I have a first, imperfect measurement and a plan for a proper one.

**First measurement (done):** I compared the AI's type and cuisine tags with the 321 places that already had hand-written tags. The AI agreed on **87% of types** (279 of 321) and **93% of cuisines** (124 of 133). When the AI said it was highly confident, it agreed on **97.5% of types** (199 of 204). On the roughly 700 places the rules were only guessing, the rules and the AI agreed on just **44%** of types, which shows why the rules alone weren't enough outside my home city. **The catch:** the hand-written tags were not made by me independently, so this measures agreement, not truth. Many disagreements look like the AI being more specific (Basque, Hawaiian, Georgian) or the old tag being debatable (a tavern as bar or restaurant).

**Still to do:** the proper test below, with my own labels. Here is how, and what "good" means.

### Step 1: a golden set
I hand-label a random sample of about 100 places from my own list (place type, cuisine, neighbourhood), **before** looking at what the tool guessed, so my answers can't be biased by it. I already used this method on the sister project (below).

### Step 2: score each tag type separately

| Tag | Metric | How |
|---|---|---|
| Place type | Accuracy, plus a confusion table | Which types get mixed up? A bar sorted as a restaurant is a worse error than a café sorted as a bakery. |
| Cuisine | Precision per cuisine; share left blank | A wrong cuisine is worse than "unknown", so I'd rather it abstain than guess. |
| Neighbourhood | Exact match; "close enough" (adjacent area) | Neighbourhood suggestions only count when the name match is confident. |
| Price | Within one price band | Estimates are labelled as estimates. |

### Step 3: set a bar that reflects the cost of being wrong
- Type and cuisine errors silently change recommendations, so the target is high precision, even at the cost of leaving some places unlabelled.
- Any tag the tool isn't confident about should be shown as "unconfirmed" for me to check, not presented as fact.

### Step 4: a live signal that needs no extra labelling
The app already knows which tags I've corrected. The **correction rate** (the share of auto-tags I change) is a free, ongoing measure of quality. If it's falling over time, the tagging is improving; if one cuisine is corrected constantly, that is the next rule or prompt to fix.

### How I tested the recommendations (sister project)
Separately, I built an evaluation for the recommender in a project called **Resto Scenario Tool**: 30 real situations I might need a restaurant for (including a food-allergy case and cases where nothing should match), my own golden answers, and three systems compared (a keyword baseline, a single LLM prompt, and a three-stage pipeline). On the tuning split, the single prompt found a good place in the top three for all 11 place-scenarios, against 7 for the baseline and 10 for the pipeline. The more elaborate pipeline did **not** beat the simpler prompt, and I reported that finding as-is. The same discipline (labels first, honest reporting) applies to tagging.

---

## 8. Roadmap: what I couldn't build now, and will later

**Next (V1.5)**
- **Put the LLM tagging behind a button in the app** (today it runs as a batch step on my computer), then measure it against my own golden labels before relying on it. The prompt, the allowed lists and the validation already exist.
- **Bulk review mode** for tagging faster: swipe or keyboard through places that need a tag.
- **Import and export of my tags**, so tagging work is never lost.

**V2**
- **Live Google link.** If a personal-lists API or an approved portability route becomes available for my region, replace the manual import with an authorised sync. The rest of the product doesn't change.
- **Real prices and ratings** from a paid places data source, for the places where estimates are weakest.
- **Coordinates for every place**, which makes the neighbourhood filter exact instead of inferred.

**Later ideas**
- "Plan a night": pick a neighbourhood and get a restaurant plus a nearby bar or dessert, based on the group's overlap.
- Seasonal and mood tags ("good for a rainy day", "good for 6 people").
- A "visit reminder": nudge me about saved places near where I am.
- Share a read-only taste card with a friend ("here's what I like") before they upload anything.
- Support more cities beyond NYC, with the neighbourhood map loaded per city.

---

## 9. Risks and what I did about them

| Risk | Mitigation |
|---|---|
| Wrong auto-tags quietly distort recommendations | Show uncertain tags as unconfirmed, remember my corrections, and measure the correction rate. |
| Privacy: friends' lists are sensitive | Private group code, no raw notes synced, no sign-in data stored. |
| Takeout has no coordinates, so locations are inferred | The page states how locations are worked out and keeps unknowns visible under "Not sure where". |
| Free map search is rate-limited and sometimes wrong | One request per second, only accept a name match, and always ask me to confirm. |
| Dependence on Google's export format | Parsing is isolated in one place, and search-and-add works without Takeout. |
| An LLM could invent places | The live-AI feature may only choose from my own saved list; anything not on the list is dropped by the code, not just by the prompt. |

---

## 10. What I learned (the interview section)

- **Check feasibility before designing.** My first idea hinged on an API that doesn't exist for this purpose. Researching it first meant I could change the plan in an afternoon instead of discovering it after weeks of work.
- **Separate the value from the plumbing.** The product's value is tagging, taste and overlap. Import is plumbing, so I used a worse-but-working import and shipped the value.
- **Rules before LLMs.** Where a rule is right, it's cheaper, faster and testable. I add an LLM only where I can show it improves a measured number.
- **Say what you haven't measured.** I know my tagging accuracy is unmeasured, and I wrote down how I'll measure it instead of claiming it's good.
- **A more complex system isn't automatically better.** In my evaluation, the multi-stage pipeline lost to a single well-written prompt. I kept the finding and the simpler design.
- **Privacy as a design input.** Deciding what *not* to sync (raw notes) and what never goes to the browser (the AI key) shaped the architecture early.

---

## 11. Files in this project

| File | What it is |
|---|---|
| `index.html` | The hosted site |
| `supabase_setup.sql` | The database setup for shared groups |
| `SETUP.md` | How to set up your own copy |
| `local_ai_server.py` | Optional local-only server for live AI picks and taste notes |
| `PRD.md` | This document |
