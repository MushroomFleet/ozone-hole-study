# 🌐 Ozone Hole Study

**An open, evidence-first look at the Antarctic ozone hole. It tests the standard chlorine explanation and the natural-cycle alternatives against the same public data, and sets out the predictions that will decide between them.**

---

## What this project is

The Antarctic ozone hole is usually presented as a settled story: CFCs went up, the ozone thinned, CFCs were banned, and the ozone is recovering. This project goes back to the data and asks the awkward questions:

- Is 70 years of measurements long enough to rule out natural cycles?
- How reliable are the instruments, given the Antarctic conditions and the gaps in the record?
- Could solar, oceanic or **planetary** cycles, such as the Jupiter–Saturn alignments, explain the record as well as chlorine does?
- Where does the chlorine actually come from, and could natural sources (volcanoes, buried deposits, radioactive decay) matter?
- Has the theory steered how the data is read?

The aim isn't to argue for one side. It's to set out **what is established, what is still open, and which tests could settle the open questions**, so that anyone can check the evidence for themselves.

---

## What it's for

- **Researchers and students** who want a single, sourced overview of the evidence, including the parts that are uncertain.
- **Sceptics and independent investigators** who want to test the mainstream explanation rather than take it on trust.
- **Anyone tracking the next decade of measurements:** the study includes predictions with dates attached that will show which explanation holds up.

---

## What's inside

The core document is **`antarctic-ozone-hole-evidence-review.md`**. It contains:

| Section | Contents |
|---|---|
| **1. What is established** | The Halley station ozone record (1956–), independent cross-checks, stratospheric chlorine measurements, the chemical mechanism, the response to the CFC ban, year-to-year weather effects, and the sizes of natural chlorine sources |
| **2. Findings from this study** | A new test of sunspots, El Niño and planetary-alignment indices against Halley spring ozone, plus published planetary periods (9.1, 11.07, 19.86, 22.14 and 59.6 years) |
| **2.1–2.4 Context** | Published research on the planetary hypothesis (both sides), the wave-cancellation argument, accepted long natural cycles, and notes on statistics |
| **3. What is still open** | The deep past, recovery timing, climate effects, the role of El Niño, undetected emissions, untested cycles, data gaps |
| **4. Where the readings disagree** | The sceptical and mainstream interpretations side by side, and the common ground |
| **5. Tests that could settle it** | Eleven tests (T1–T11), each stating what each explanation predicts and when it can be checked, plus rules for T10 fixed in advance (5.1) |
| **6. Update, November 2026** | Rising unregulated dichloromethane (DCM) emissions, what is (and isn't) being done, the chain of chemical substitutes, and the case for regulating by outcome |
| **7. Update, December 2026** | The 2026 hole's real rankings; findings that cut **against** and **for** the sceptical reading (feedstock loophole, TFA deposition, satellite aluminium, agency attributions); errors in the source video; an interim check of the cycle model; **registered forecasts F1–F4** |
| **8. Corrections** | Errors and overstatements found and fixed during the analysis |
| **9. Sources** | Data sets and papers, all public |

---

## Key findings at a glance

**The spring ozone record (Halley, Sep–Nov average):**
- 1957–1972: **318 DU** (every spring between 286 and 356 DU)
- 1990–2020: **181 DU** (every spring since 1985 below 260 DU)

**Natural cycles tested against that record:**

| Cycle | Share of the record explained | Notes |
|---|---|---|
| Sunspots, 11-year solar cycle | weak (r = +0.26) | within chance |
| El Niño (Sep–Nov) | none | |
| 9.1 / 11.07 / 19.86 / 22.14-year cycles | ≤ 4% each | within chance |
| All planets on the same side of the sun | r = −0.45 | strong before 2000, fails after |
| **59.6-year cycle (three Jupiter–Saturn conjunctions)** | **67%** | strongest single signal; only about one cycle fits in the record |

**Registered forecasts (entered 18 December 2026; section 7.7 of the review):**

| ID | Hypothesis | Halley spring average, 2028–2032 |
|---|---|---|
| F1 | ~60-year Jupiter–Saturn cycle, low point 1999 | **305 DU** |
| F2 | Same cycle, shifted +6 years for the feedstock delay | **284 DU** (290 DU in 2036–2040) |
| F3 | Chlorine explanation, including DCM and feedstock leaks | **180–210 DU** |
| F4 | Satellite aluminium masking | Ozone stalls or worsens in the 2030s while chlorine falls |

> Scoring is fixed in advance: a five-year average **above 260 DU favours the cycle**, **below 230 DU favours chlorine**, and anything in between is unresolved.
> An interim check found the 60-year cycle already running ahead of measurements (260 forecast against 197 measured for 2016–2020). Both cycle versions are kept on the record so that future springs can decide.

---

## Data sources

Every data set used is public:

- **Halley ozone:** British Antarctic Survey, and the gap-filled monthly record from the [dobsonfill-halley](https://github.com/lnz0018/dobsonfill-halley) project (MIT)
- **Sunspots:** [WDC-SILSO](https://www.sidc.be/SILSO/), Royal Observatory of Belgium
- **El Niño:** NOAA CPC Oceanic Niño Index
- **Planetary positions:** calculated with [Astropy](https://www.astropy.org/)'s built-in ephemeris
- **Context:** NASA, NOAA, WMO and peer-reviewed literature (full list in the review document)

---

## Approach

1. **Measurements first.** Claims are graded by how directly they've been measured and how independently they've been confirmed.
2. **Both sides tested with the same rules.** The chlorine explanation and the cycle explanations are judged on whether their predictions held up when tested on later data, not only on how well they fit the past.
3. **Uncertainty kept.** Short records, gaps in the data and untested cycles are stated plainly rather than smoothed over.
4. **Corrections recorded.** Overstatements found along the way are logged, not quietly removed.

---

## Contributing

Contributions are welcome, especially:

- adding the **QBO, PDO, AMO** and longer solar cycles to the cycle analysis (test T4)
- defining a **specific cycle model** (period, phase, delay) to score against future springs (test T3)
- extending the Halley record past 2020 and adding other Antarctic stations
- independently re-analysing the raw data (test T8)

Please open an issue or a pull request, and include sources for any data you add.

---

## 📚 Citation

### Academic Citation

If you use this codebase in your research or project, please cite:

```bibtex
@software{ozone_hole_study,
  title = {Ozone Hole Study: An evidence-first review of the Antarctic ozone hole, testing chlorine and natural-cycle explanations against public data},
  author = {Drift Johnson},
  year = {2026},
  url = {https://github.com/MushroomFleet/ozone-hole-study},
  version = {1.0.0}
}
```

### Donate:

[![Ko-Fi](https://cdn.ko-fi.com/cdn/kofi3.png?v=3)](https://ko-fi.com/driftjohnson)

---

More projects: [MushroomFleet on GitHub][github-url]

[github-url]: https://github.com/MushroomFleet/
