# Sprung // Unsprung Calculator — Data, Methodology & Limitations

*A transparency companion to the [Sprung // Unsprung Suspension Mass Calculator](./sprung-unsprung-calculator.html), part of the Post Millennium Renaissance tool suite.*

This document exists because the calculator makes a lot of numbers look equally confident when they aren't. A weight typed into a text field looks the same whether it came from a manufacturer's spec sheet or a guess at "what a DH crankset usually weighs." This README is the un-collapsed version of that — what's actually known, what's actually assumed, and where the tool's own defaults are doing more work than a glance at the UI would suggest.

If you only read one section, read [§4, the Split percentages](#4-the-biggest-source-of-uncertainty-split-parts) — it's the softest part of the whole model.

---

## 1. What this tool actually is

A single-file, zero-dependency calculator that models how a mountain bike's mass divides between sprung (isolated by the suspension) and unsprung (moves with the wheel through the stroke). It ships with four preset builds and lets you edit every number, every classification, and every split percentage.

What it is **not**: a lab measurement, a manufacturer-endorsed figure, or a substitute for weighing your own bike. It's a modeling exercise assembled from public specs, retailer listings, and reasoned engineering defaults — useful for understanding proportions and testing "what if I swapped X" scenarios, not for citing as a verified fact about a specific physical bike.

## 2. Sprung vs. unsprung, briefly

**Sprung mass** is everything the spring holds up and isolates from bumps — front triangle, cockpit, saddle, most of the drivetrain. **Unsprung mass** is everything that moves with the wheel through the suspension stroke — wheels, tires, cassette, rear derailleur, brake calipers. A few parts (fork, shock, and a full-suspension frame's rear triangle) genuinely belong to both, which is what §4 is about.

## 3. The confidence system

Every part in the tool carries one of two tags:

- **VERIFIED** — a specific weight was found for this exact part on a manufacturer spec page or retailer listing.
- **EST.** — a typical figure for that class of part. Reasonable, but not sourced to this specific component. This is the tool's default state for most parts.

**"Verified" means a number was found published somewhere, not that anyone weighed it on a scale.** Manufacturer spec pages themselves aren't perfectly reliable — running changes, size variants, and press-kit rounding all introduce their own error. Treat VERIFIED as "sourced," not "certified."

### Exactly how verified is each build?

Pulled directly from the tool's data, not estimated from memory:

| Build | Parts modeled | Verified (by count) | Verified (by weight) | Modeled total | vs. published claim |
|---|---|---|---|---|---|
| XC — Santa Cruz Blur 90 TR | 29 | 1 (3%) | 4% | 12.67 kg | −78 g (12.75 kg claimed) |
| Trail — Devinci Troy Carbon Eagle 90 | 28 | 3 (11%) | 18% | 14.56 kg | +60 g (14.50 kg claimed) |
| Enduro — Propain Tyee AL (Jon's bike) | 28 | 11 (39%) | 75% | 15.47 kg | −26 g (15.50 kg claimed) |
| DH — Santa Cruz V10 DH S | 29 | 3 (10%) | 35% | 17.22 kg | +122 g (17.10 kg claimed) |

Two things worth sitting with:

- **"By weight" matters more than "by count."** One verified frame can outweigh a dozen verified bolts. The XC build's single verified part (a cassette) is a good example — 3% of the part *count* being verified overstates almost nothing, and 4% of the *weight* being verified is closer to the honest picture: this build is essentially a modeled composite, not a sourced one.
- **Landing close to the published total doesn't prove the individual parts are right.** All four builds land within roughly 0.1–1.2% of their manufacturer-claimed weight, which is a reasonable sanity check — but overestimates in one part and underestimates in another can cancel out and still produce a plausible total. The ~85 estimated line items across all four builds should be read as informed placeholders, not confirmed measurements. Overwrite any of them you know better.

## 4. The biggest source of uncertainty: "Split" parts

Three components don't belong cleanly to either side: the **fork** (crown and stanchions are sprung, lowers and axle are unsprung), the **shock** (one eye bolts to the sprung front triangle, the other to the unsprung rear triangle), and the **frame** on a full-suspension bike (front triangle is sprung, rear triangle is not). The tool handles these with a **Split** class and an editable "% unsprung."

The motorsport world has a name for this: **"hybrid weight."** [Motocross Action's breakdown](https://motocrossactionmag.com/mxa-tech-spec-what-makes-unsprung-weight-so-important/) is a decent primer on the concept and is where this tool borrowed the framing (fork and shock springs are conventionally split 50/50, for instance).

**Here is the part to be honest about: none of the specific percentages below are published or measured for any of these actual parts.** No manufacturer discloses what fraction of a Lyrik's mass is in the lowers versus the crown/steerer. These are this tool's own reasoned defaults, applied consistently across builds — not industry-standard values, not a spec, not something you could footnote to a source.

| Build | Frame split | Fork split | Shock split |
|---|---|---|---|
| XC | 20% unsprung | 38% unsprung | 50% unsprung |
| Trail | 30% unsprung | 38% unsprung | 50% unsprung |
| Enduro | 32% unsprung | 38% unsprung | 50% unsprung |
| DH | 35% unsprung | 36% unsprung | 50% unsprung |

Shock is held at a flat 50/50 across every build, matching the motocross convention. Fork sits around 36–38%. Frame climbs with travel/category, reflecting that longer-travel rear triangles are proportionally heavier relative to the front triangle — but that's a judgment call, not a citation. **If you have better insight into your own fork's internals or your frame's rear-triangle mass, change the number.** That's the whole reason the field is editable instead of locked.

## 5. Known weak points, build by build

- **XC — Santa Cruz Blur 90 TR:** Only the cassette is confirmed. Frame, fork, shock, both wheels, both tires, the full drivetrain, both brakes, cockpit, and saddle are all modeled from typical-for-class figures rather than this specific spec. The seatpost is an explicit assumption — it's modeled as a dropper, but the actual build's seatpost isn't confirmed, so that may not even be correct.
- **Trail — Devinci Troy Carbon Eagle 90:** Both tires are confirmed against real Maxxis specs (Assegai front, DHR II rear); nearly everything else is modeled. The 603g "Misc" line bundles cable routing, housing, and hardware for the frame's internal storage door — a legitimate but unusually heavy catch-all worth extra skepticism.
- **Enduro — Propain Tyee AL (Jon's actual bike):** The strongest-sourced build by a wide margin. Both wheels, both tires, the cassette, shifter, handlebar, and saddle are confirmed against real parts. Smaller items — tubes, rotors, derailleur, crank, brakes, cockpit hardware, seatpost — are still modeled estimates.
- **DH — Santa Cruz V10 DH S:** The frame — the single heaviest number in the build — comes from a real scale reading, and the front tire is a confirmed spec. Everything else, including the fork, shock, both wheels, the rear tire, and the full drivetrain, is modeled.

## 6. What this tool doesn't attempt to model

- **Leverage-corrected "effective" mass at the wheel.** A gram of unsprung mass doesn't feel the same on every bike — it's amplified or damped by that bike's specific suspension leverage ratio through the stroke. This tool models raw mass, not leverage-adjusted effective mass. A DH bike and a Trail bike with an identical unsprung percentage can behave differently at the wheel for reasons this tool doesn't capture.
- **Dynamic riding effects.** The rider-weight toggle adds rider mass as a static 100% sprung, which is a simplification useful for illustrating how quickly a rider dilutes a component decision — it is not a physics simulation of standing, pumping, or weighting/unweighting, all of which change how coupled the rider's mass is to the unsprung side moment to moment.
- **The manufacturer's own claimed-weight uncertainty.** The "target" totals used to calibrate each preset are themselves manufacturer or press-kit figures, which carry their own real-world variance from paint, size, and running changes — typically on the order of 100–300g on a complete bike. Landing within a claimed total is a sanity check against a number that has its own error bars, not an independent confirmation.
- **Size and model-year variance.** Presets represent one plausible spec for that bike, generally a mid-size build — not a definitive number for every size or revision of that model.
- **Physical measurement.** No teardown or scale weighing was performed for this project except where a part is explicitly marked VERIFIED and sourced to Jon's own bike or a supplied number.

## 7. Using this responsibly

- Treat it as a **relative** tool first — "how much does swapping to a DoubleDown casing shift my ratio" is a question this tool answers well. "My bike's unsprung mass is exactly X grams" is a claim it can't back up on its own.
- **Every field is editable, including the classification and the split percentage.** The confidence badge is a starting point, not a lock. If you own the part, your number beats the tool's.
- The Split percentages in §4 are, by design, the least certain numbers in the entire tool. They're a reasoned convention, not a spec — adjust them freely.

## 8. How the data was actually sourced

Manufacturer spec pages and retailer listings, cross-referenced against each other where more than one source existed. No lab teardown, no independent scale verification, except for the specific items marked VERIFIED and tied to Jon's own bike or supplied figures. Where a source blocked automated access (this happened with one saddle manufacturer's site), the figure was sourced from a retailer listing instead and is flagged accordingly in-tool.

## 9. Corrections

If you know a real number for a specific part — especially anything marked EST. — the fastest fix is just editing it in the tool itself; nothing here is locked. If you'd like a correction reflected in the shipped presets rather than just your own session, flag it through the PMR GitHub org or via [postmillenniumrenaissance.com](https://www.postmillenniumrenaissance.com).

## 10. Credits

The optional 3D reference model in the "View a real 3D bike model" button is [Santa Cruz V10 Downhill Mountain Bicycle](https://sketchfab.com/3d-models/santa-cruz-v10-downhill-mountain-bicycle-65e16e9785de4a019e35f599e47c9ee6) by [Arsen Ismailov](https://sketchfab.com/fdgasd7), licensed CC-BY 4.0 via Sketchfab. It's a visual reference only — it isn't tied to the color-coded diagram or any of the four presets.

---

Built by [Post Millennium Renaissance](https://www.postmillenniumrenaissance.com). Weights throughout are modeled estimates for comparison, not a substitute for weighing your own bike.

## License

© 2026 Post Millennium Renaissance. All rights reserved. Patent documents and third-party images are not covered.

Code, data, studies and images by others stay with their owners, under their own licenses. See [LICENSE](LICENSE).
