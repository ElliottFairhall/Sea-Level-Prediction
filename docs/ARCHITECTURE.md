# Sea level, from 1880 to now - Architecture and design rationale

*Last updated: 2026-11-07 · commit 8a9bd36d4*

## 1. Purpose and scope

A Streamlit page that joins an old fixed record of global sea level (1880 to 2013) to live and regularly updated public
sources, and uses them to teach how sea level data is handled: how fast the sea is rising, how sure that estimate is,
and what it means on a particular coast. It covers stitching two records, trends with honest uncertainty, rolling rates,
tide-gauge comparison with an estimate of land movement, counting extreme days at one UK gauge, simple extrapolations
and a live tide panel.

It is a teaching and exploration tool. It is not a forecast, a flood-risk service or a physically based projection; the
page and README say so and point to the IPCC assessment for projections. Setup and usage are in the
[README](../README.md).

## 2. How this project was built

This project was built with Claude Code (Anthropic's AI coding assistant) in a complementary role. Elliott Fairhall is
the author and owner: the project is debugged, tested and used by him for learning and development, and the design
decisions below are explained so that they can be understood, questioned and learned from. AI assistance does not
replace that work, and nothing in this repository should be read as an unreviewed, machine-only product. The commit
history records the assistant as a co-author on the commits that redesigned and rebuilt the page.

## 3. Architecture at a glance

```mermaid
graph LR
    visitor["Visitor - web browser"]
    app["app.py - Streamlit script"]
    ui["src/ui.py - Streamlit page sections"]
    charts["src/charts.py - Plotly figures"]
    data["src/data.py - st.cache_data loaders"]
    sources["src/sources.py - requests and parsers"]
    analysis["src/analysis.py - NumPy, pandas, SciPy"]
    epa["assets/data/epa-sea-level.csv - bundled 1880 to 2013 record"]
    remote["Public data services - Colorado, PSMSL, NOAA, UHSLC, Environment Agency over HTTPS"]

    visitor -->|opens page and changes controls| ui
    app -->|requests series from| data
    data -->|fetches and parses through| sources
    sources -->|downloads from| remote
    data -->|reads| epa
    app -->|computes techniques with| analysis
    app -->|renders sections with| ui
    ui -->|draws figures with| charts
    ui -->|renders page for| visitor
```

- Every arrow into the public data services is an HTTPS request made at run time and cached for hours.
- The bundled CSV is the only data stored in the repository.

The page fetches third-party data when it runs and does not copy any of it into the repository. Each loader returns a
pair of data and error message, so one unavailable source removes only the section that needs it. `src/sources.py` has
no Streamlit dependency and sends every request through one function, which the tests replace.

## 4. Components

| Component   | Responsibility                                                                                              | Key files                                   | Depends on                                     |
| ----------- | ----------------------------------------------------------------------------------------------------------- | ------------------------------------------- | ---------------------------------------------- |
| Entry point | Section order, freshness table, per-section fallbacks                                                       | `app.py`                                    | `src/`                                         |
| Sources     | Source definitions, credits, HTTP, parsers for six formats                                                  | `src/sources.py`                            | requests, pandas, NumPy                        |
| Loaders     | Cached `(data, error)` wrappers with time-to-live                                                           | `src/data.py`                               | `src/sources.py`, `src/analysis.py`, Streamlit |
| Analysis    | Stitching, bootstrap trends, rolling rates, acceleration, deseasonalising, land motion, extremes, scenarios | `src/analysis.py`                           | NumPy, pandas, SciPy                           |
| Charts      | Plotly figures in the shared style                                                                          | `src/charts.py`                             | Plotly                                         |
| UI          | Sections, unit formatting, explanatory copy, credits                                                        | `src/ui.py`                                 | Streamlit, the modules above                   |
| Theme       | Colours, fonts, light and dark                                                                              | `.streamlit/config.toml`, `styles/main.css` | Streamlit                                      |
| Tests       | Offline fakes for every source, techniques, page, outages                                                   | `tests/`                                    | pytest, `AppTest`                              |

Behaviour that is not obvious from the names:

- `sources.discover_colorado_url()` reads the Colorado data page to find the newest release and falls back to a known
  address if that fails. The release name found is shown in the credits.
- `analysis.bootstrap_fit()` fits a polynomial, resamples blocks of consecutive residuals (block length about twice the
  cube root of the series length, 1,000 draws, fixed seed 42) and refits, so intervals reflect that neighbouring years
  are not independent. `Trend` also reports the textbook interval for comparison.
- Dates, years and citations are computed from the data and the clock. A test fails if a year from 2020 on appears in
  source code, except in the fallback address.

## 5. Data and control flow

1. `render_sidebar()` returns the display unit (millimetres or inches) and offers a "Refresh the data" button that
   clears the cache.
2. `data.load_epa()` reads the bundled file and converts inches to millimetres. `data.load_satellite()` fetches the
   Colorado series, which `analysis.annual_means()` reduces to years with at least 30 readings.
3. `analysis.stitch()` shifts the satellite series by its mean gap to the long record over the overlap, then reports the
   offset, root-mean-square disagreement and correlation of year-to-year changes. The stitched series feeds the
   rolling-rate, fit and scenario sections.
4. `render_station()` loads one of 14 gauges (eight UK, six US), expresses it against a common baseline, removes the
   seasonal cycle, fits a trend and, with at least 12 overlapping years, estimates land movement from the gap to the
   global ocean.
5. `render_extremes()` counts days above a fixed 99th-percentile threshold from 1915 to 1944 at Newlyn.
6. `render_live()` shows two days of 15-minute readings from an Environment Agency gauge.
7. The freshness table, limits and credits are built from what each loader actually returned.

State: loaders cache for six hours (the live panel for five minutes) in Streamlit's cache; widget state holds choices.
Failure: each loader catches source, value and key errors and returns a message; the page shows a warning for that
section and carries on. If the satellite record fails, the stitching, trend and scenario sections are replaced by a
warning.

## 6. Design rationale

### Rebuild a fixed 2013 dataset into a page that joins live public sources

- **Why:** the original page had a dataset that stopped in 2013, so its "now" was more than a decade old. Joining it to
  satellite altimetry that is current to within months, and to tide gauges, makes the page current and gives it real
  techniques to teach. The README says the project started from the fixed file.
- **Gave up:** the page now depends on six external services and an internet connection, and any of them can change
  format or disappear.
- **Alternative not taken:** copying the data into the repository, which is stable but stale and raises redistribution
  questions. The page fetches at run time and credits each source instead.
- **Evidence:** README and commit `a7ff09a0a` (`documented`).

### Degrade section by section instead of failing the page

- **Why:** with six sources the chance that one is down is high. Returning `(data, error)` from each loader lets the
  page explain the gap and keep everything else working.
- **Gave up:** more branching in the page code, and a partly empty page when several sources fail.
- **Alternative not taken:** raising and showing a single error, which would make the page fragile.
- **Evidence:** the `src/data.py` module docstring, README and commit `a7ff09a0a`; tests simulate each outage
  (`documented`).

### Keep network access in one module behind one function

- **Why:** `sources.http_get` is the only network call, and parsers take text. Tests substitute offline copies of every
  source in the real formats, so the suite never touches the network and a format change can be reproduced in a fixture.
- **Gave up:** the fakes are only as accurate as their authors' reading of each service; the `conftest.py` docstring
  says they were checked against the live responses, which this document has not re-verified.
- **Alternative not taken:** calling the services in tests, which is slow and flaky, or mocking `requests` per test.
- **Evidence:** `tests/conftest.py`, README and commit `a7ff09a0a` (`documented`).

### A moving-block bootstrap for trend uncertainty

- **Why:** sea level is smooth, so neighbouring years are not independent and the textbook slope interval is too narrow.
  A block bootstrap of residuals keeps that memory and gives an interval anyone can follow from the explanation on the
  page. The fixed seed makes results repeat, and `naive_half_width` lets the page show how much narrower the naive
  interval is.
- **Gave up:** speed (1,000 refits per fit, recomputed on each rerun for rolling windows; not timed) and a closed form.
  Block length is a rule of thumb.
- **Alternative not taken:** an effective-sample-size correction, which the commit message says gave unstable intervals.
- **Evidence:** commit `a7ff09a0a` (`documented`); two tests check that the interval is wider than the naive one for
  autocorrelated noise and that it covers the truth most of the time.

### Stitch by the mean offset over the overlap, then check the join

- **Why:** the long record and the satellite record share a quantity but not a baseline. Adding the average gap over the
  overlap is the simplest alignment, and reporting the leftover error and correlation tells the reader how far to trust
  it.
- **Gave up:** a constant offset cannot correct a drift or scale difference between the records.
- **Alternative not taken:** regression between the records, or showing them separately.
- **Evidence:** the `stitch()` docstring and tests with a known offset (`documented`).

### Estimate land movement from gauge minus global ocean

- **Why:** a gauge measures sea level relative to the land it stands on, so the trend of the gap to the global series is
  a rough proxy for vertical land motion, and it lets a visitor see why their coast differs.
- **Gave up:** the estimate also absorbs regional ocean differences; the docstring says to treat it as indicative, and
  it returns nothing with fewer than 12 overlapping years.
- **Alternative not taken:** GNSS-based land motion data, which is better but adds another source.
- **Evidence:** the `land_motion()` docstring (`documented`).

### Present extrapolations, not forecasts

- **Why:** two simple models (a straight line since the satellite era, and a quadratic fitted to the whole record) with
  statistical bands show what continuing the past would imply, and the copy states that they know nothing about ice
  sheets or emissions.
- **Gave up:** a quadratic extended to 2100 can look more authoritative than it is. Bands show fit uncertainty only.
- **Alternative not taken:** physically based projections, which the page refers to the IPCC report for.
- **Evidence:** README and `render_scenarios()` copy (`documented`).

### Fetch at run time, cache for hours, credit every source

- **Why:** the data providers update on different schedules (daily to yearly). A six-hour cache keeps pages fast and
  limits requests; a five-minute cache suits the live panel. A refresh button covers impatience. Each source has its
  credit and terms in `SOURCES`, with citation dates filled in from the clock.
- **Gave up:** data can be up to six hours old, and the first load is slow while several services respond.
- **Alternative not taken:** a scheduled job that stores snapshots, which would need infrastructure and redistribution
  checks.
- **Evidence:** the sidebar caption, README and commit `a7ff09a0a` (`documented`).

### Module split: sources, loaders, analysis, charts, UI

- **Why:** each layer can be tested alone: parsers with sample text, techniques with data that has known answers, the
  page with `AppTest`. `analysis.py` is pure and documented as teaching material.
- **Gave up:** `ui.py` is large (about 660 lines) because the explanatory copy lives beside the widgets.
- **Alternative not taken:** one script, or copy held in separate text files.
- **Evidence:** commit `a7ff09a0a` and the module docstrings (`documented`).

### Native theme, dependency floors without caps, Pillow guard, hosting

- **Why:** as in the sibling projects: theme in `.streamlit/config.toml`, small stylesheet, floors set to tested
  versions (adding `requests` for this project), and `test_pillow_security_sea_level.py`. The README badge links a
  Streamlit Community Cloud address.
- **Gave up:** bespoke styling, and protection from breaking upgrades beyond the tests; hosting settings are outside the
  repository.
- **Alternative not taken:** a lock file; a container host.
- **Evidence:** commits `5fca6c1d9`, `a7ff09a0a`, `1d92103f9` and the README badge (`documented`).

## 7. Quality and testing

Counts are from reading the files; the suite was not run for this document. Commit `a7ff09a0a` reports 78 offline tests
passing on Python 3.11 and 3.13; the functions below total 73, with the rest coming from parametrised cases.

- `tests/test_analysis.py` (30 functions): unit conversion, stitching with known offsets, trends against known slopes,
  honest-versus-naive intervals and coverage, rolling and era trends, acceleration, baselines, deseasonalising, land
  motion, exceedances, percentile shifts, scenarios and tidal range, mostly on synthetic series with known answers.
- `tests/test_sources.py` (17): each parser, error handling, release discovery and fallback, both station providers,
  network and HTTP errors, credit filling, and the no-hard-coded-years check.
- `tests/test_app.py` (16): every section renders, freshness table, data arriving later moves the years, citations carry
  today's date, units toggle, every gauge, controls, and outages of the satellite, Newlyn daily and live feeds, plus all
  sources down.
- `tests/test_app_smoke_sea_level.py` (5) and `tests/test_pillow_security_sea_level.py` (5, parametrised).

Not tested: `src/charts.py` directly (only through page renders), the real services (fixtures stand in), the speed of
the bootstrap, and the correctness of the fixtures against current live formats. A format change upstream would pass the
tests and fail in production, then show as a section warning.

## 8. Constraints, limitations and known gaps

- Needs an internet connection and six external services; each has its own latency, format and terms.
- The extrapolations are statistical only. Monthly and daily averages hide tides and storm surges. UK gauge records lag
  by about a year.
- The Colorado fallback address names release `2026_rel2`, so it will age; discovery is the primary path.
- `.devcontainer/devcontainer.json` launches `Main.py`, which does not exist; the entry point is `app.py`.
- `data._safe` catches only source, value and key errors; any other exception from a parser would reach the page.
- Rolling windows recompute the bootstrap on every rerun with no cache (not timed).
- The `User-Agent` header identifies the app with a browser-like prefix; some services may expect a plain identifier
  (`TODO: verify`).
- A comment in `src/sources.py` refers to a repository-wide mypy target of 3.10, while the project floor is 3.11.
- The hosted deployment's settings are not in the repository (`TODO: verify`).

## 9. Running and extending

See the [README](../README.md) for setup, running and testing. To add a source: define it in `SOURCES`, write a parser
that takes text and a fetcher that calls `http_get`, add a cached loader in `src/data.py` returning `(data, error)`, add
an offline fake in `tests/conftest.py`, and add an outage test. To add a technique: put a pure function in
`src/analysis.py` with a test on data whose answer you know, then a chart and a section.

## 10. Rationale (confirmed by the owner)

Confirmed by Elliott Fairhall on 2026-11-07. This reasoning was first reconstructed from the code and commit history;
the owner has since agreed it is correct, so it is now the stated rationale rather than an inference.

- Run-time fetching was chosen over bundling snapshots mainly for freshness and to avoid redistributing data.
- Six-hour and five-minute cache lifetimes were picked to match how often the sources update, not measured.
- The block bootstrap replaced the earlier correction because it gave unstable intervals (the commit message says so,
  but not how this was observed), not as a literature-led choice.
- Fourteen gauges (eight UK, six US) were chosen as a readable spread of coasts, not as a statistical sample.
- Leaving the bootstrap uncached and untimed was acceptable because the page was fast enough in use.
