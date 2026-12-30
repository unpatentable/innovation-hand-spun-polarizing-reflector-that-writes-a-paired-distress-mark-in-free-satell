# Hand-Spun Polarizing Reflector That Writes a Paired Distress Mark in Free Satellite Radar Images

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Space & Aerospace](https://unpatentable.org/innovation/?domain=space-aerospace)
**Subdomain:** [Space Observation](https://unpatentable.org/innovation/?domain=space-aerospace&subdomain=space-observation)

---

### Why We Invented This Technology
Crews of small wooden and fiberglass fishing boats in West Africa, South Asia, Southeast Asia and the Pacific can drift for days or weeks after an engine fails or a storm hits, dying of thirst, exposure or capsize while families have no way to say where they are. One modelled study puts all fishing-related deaths above 100,000 a year (older ILO and FAO figures are 24,000 and 32,000); this covers every kind of fishing death, and I found no reliable count of drifting-boat deaths, so the true share is unknown, which is itself a sign of how invisible these crews are. The best existing answer, a satellite distress beacon, typically costs hundreds of dollars plus battery replacement, phones lose signal offshore, and satellite messaging still needs a compatible, charged, dry handset and local service. The problem is newly approachable because free, all-weather radar imagery from Sentinel-1 is now joined by the NISAR mission, and low-cost printed or folded radio-reflecting structures and open machine-learning detectors have matured. It remains hard: published work finds small wooden and fiberglass hulls give weak radar returns, one industry source considers Sentinel-1 unsuitable for them, and infrequent satellite passes mean this could narrow a search for a drifting boat but not replace an instant alarm. If nothing changes, crews too poor to buy a beacon will keep vanishing, and their families will lose both a breadwinner and any proof of what happened.

### The Innovation
## Abstract
A drifting crew cranks a foam-and-foil disc in front of a folded foil corner reflector. The disc is a rotating microwave quarter-wave plate. It converts the reflector's echo into two Doppler-shifted copies carrying opposite circular-polarization signatures. Satellite radar processing maps Doppler shift to position, so the 0.7 m device should draw two matched dots about 150 m apart in free Sentinel-1 images. No known natural or vessel echo combines that spacing, equal co- and cross-polarized brightness, and opposite phase handedness. Hull motion shifts both dots together, so the pattern should survive rough seas. Estimated materials cost is about US$8, with no battery, electronics or subscription. A published detector could turn routine radar passes into a distress watch.

## Background & Prior Work
NASA proposed satellite radar rescue using passive reflectors in 1976 ([TN D-8172](https://ntrs.nasa.gov/citations/19760014279)). Auckland's [SAR4SaR](https://www.auckland.ac.nz/en/news/2025/11/18/Space-based-tech-for-locating-missing-boats.html) is developing a collapsible device for small craft. [US4843396](https://patents.google.com/patent/US4843396A/en) discloses a static cross-polarizing trihedral. [SARLink](https://arxiv.org/html/2402.09682v4) signals to Sentinel-1 by switching a servo-driven reflector on and off. In the extracts reviewed, none uses continuous polarization rotation to create a self-verifying image pair.

The incumbent is the personal locator beacon; this device should cost about 1/31 as much, although it alerts only when a satellite passes.
Basis: beacon ≈ US$250 (recalled); this design ≈ US$8 (materials estimate below); 250 ÷ 8 ≈ 31.

## Competitive Landscape & Strategic Edge
Beacons alert globally within minutes and remain the better choice for anyone who can afford one. Satellite messengers add subscriptions and charging. Flags, mirrors and flares need a searcher already nearby. Ordinary radar reflectors are cheap, but they produce one bright point that resembles any other vessel. The missed opportunity is treating the satellite image as a photograph in which a target must simply be brighter. A radar image is a computed display: controlled echo modulation determines where energy appears. Immersive displays exploit similar effects. Persistence-of-vision wands paint images larger than their hardware, and polarized 3D cinema separates left and right views by circular handedness. This device combines both principles without electronics aboard.

## Core Concept
**Mechanism.** A trihedral reflector returns radar energy toward its source with polarization essentially unchanged. A quarter-wave plate crossed twice acts as a half-wave plate. At plate angle ψ = 2πf·t + ψ₀, the combined scattering matrix is S = A[[cos2ψ, sin2ψ],[sin2ψ, −cos2ψ]]. Sentinel-1 transmits vertical polarization and coherently receives vertical (VV) and horizontal (VH), so it records VV = A·cos2ψ and VH = A·sin2ψ. Each splits into components at +2f and −2f. The ratio VH/VV is −j in the positive component and +j in the negative one. Starting angle cancels. Reversing the spin swaps the signs.

**Image geometry.** Doppler shift f_D moves a radar image point along-track by d = f_D·λR/(2V). With λ = 5.55 cm, slant range R ≈ 850 km and satellite speed V ≈ 7.6 km/s, d ≈ 3.1 m per Hz. Spinning at 12 revolutions per second gives ±24 Hz, placing dots at ±75 m, or 149 m apart. That is nearly seven 22 m azimuth cells. The operating range is 10–14 Hz. Sentinel-1's wide-swath mode observes each target for only about 0.15 s, so small speed variations scarcely blur the dots. A hull moving at 1 m/s along the line of sight shifts the whole pair by about 110 m but leaves its spacing unchanged.

**Reflector.** Join three right-isosceles panels with 0.70 m legs, cut from 10 mm foam board faced with continuous aluminium foil. Hold panel flatness to 2 mm RMS and corner angles to 90° ± 0.7° using a die-cut gauge. Peak radar cross-section is 4πa⁴/(3λ²) ≈ 326 m² (25.1 dBm²), with a usable cone of roughly ±20°. The panels fold flat.

**Spinning plate.** Build a 0.57 m diameter, 38 mm thick disc from expanded-polystyrene strips, each 36 ± 2 mm wide, with foil glued between neighbours. The foil sheets run parallel across the disc and span its full thickness.
- A field perpendicular to the foils travels nearly as in free space, with index about 1.015.
- A field parallel to them travels as a waveguide mode, with index √(1.03 − (λ/2s)²) ≈ 0.66 at spacing s = 36 mm.
- The resulting retardance is about 88°, or 77–102° across the spacing tolerance.

Converted amplitude varies as the sine of retardance, so workshop errors cost under 0.3 dB. Unconverted energy only brightens a central VV dot. The disc covers about 91% of the trihedral's effective aperture and floats.

**Drive.** Mount the disc 10 mm outside the reflector mouth on a steel pin held by a PVC crossbar. Wrap a cord belt around a 25 mm hub pulley and a 200 mm handline spool. Cranking at 1.5 turns per second produces 12 Hz. Calculated air drag is about 5 W, and total effort is estimated at 5–8 W. A coloured streamer or clicker calibrated at manufacture indicates correct speed. A mesh guard covers the rim.

**Aiming.** Sentinel-1 follows a dawn–dusk orbit and looks right, so the satellite is on the sunset side in the evening and the sunrise side in the morning. Within about 25° of the equator:
1. Start when the sun is one hand-width above the horizon at sunset and continue for about an hour. Reverse this timing around sunrise.
2. Face the sun, then turn (12 + δ)/10 fist-widths left at sunset or right at sunrise, where δ is solar declination in degrees. Negative values mean the opposite direction. A month table printed on the panel gives the number.
3. Tilt the boresight about 52° above the horizon, using a printed plumb-line mark.
4. Rest the reflector in a rope sling, correct against the horizon, and share cranking in five-minute turns.

**Detector.** Use free dual-polarization single-look complex products, not amplitude-only images.
1. Calibrate, deramp and co-register VV and VH bursts. Estimate the local 2×2 clutter covariance C.
2. At each pixel x = [VV, VH]ᵀ, compute q± = |s±ᴴC⁻¹x|²/(s±ᴴC⁻¹s±), with s± = [1, ∓j]ᵀ.
3. Search the same range bin (±1) for opposite-signature pairs separated by 110–200 m in azimuth. Test both spin directions and require both dots to exceed 12 dB.
4. Require brightness agreement within 3 dB and |VH/VV| = 0 ± 4 dB, widening the latter in strong VV clutter.
5. Require the phase of (VH/VV)₊·conj[(VH/VV)₋] to be 180° ± 75°. This differential test cancels fixed channel-phase error.
6. Report the midpoint, time, uncertainty and image chip to a rescue coordinator.

**Variants.** A disc of parallel foil strips on plastic film, acting as a simple polarizer, is easier to build but makes the outer dots 6 dB weaker. With calibrated channel phase, clockwise and anticlockwise spin can distinguish "need tow" from "medical emergency". A wind-turbine drive is optional; exposed blades and gust overspeed create injury risks, so hand cranking is primary.

## Physics & Logical Feasibility
Each dot receives one quarter of the echo power in each channel (−6 dB). Allowing 3 dB for coverage, reflection and surface losses leaves about 16 dBm². Assuming rough-sea VH clutter plus noise of −22 dB and a 104 m² ground cell, background is about −2 dBm², giving 18 dB contrast. At −10 dB VV clutter, VV contrast is only about 6 dB. VH therefore supplies detection and VV supplies confirmation.

In ideal Gaussian clutter, two 12 dB crossings with about 30 pair hypotheses across 4×10⁸ cells imply roughly 2×10⁻⁴ false pairs per scene. Real breaking waves are spikier, so field calibration is essential. The device adds no radio energy; cranking only modulates the satellite's own echo. These are calculations, not test results.

## Implementation Readiness & Key Constraints
Suggested roadmap:
- **Months 0–6:** measure plate retardance and rotating sidebands with a 5.4 GHz bench radar.
- **Months 6–12:** spin prototypes on land during scheduled Sentinel-1 passes.
- **Years 1–2:** conduct escorted boat trials across sea states, wind speeds and hull types.
- **Years 2–4:** run a regional detector with a rescue coordination centre and local workshops.

The main dependency is satellite tasking. Wide-swath dual-polarization images mostly cover land, coasts and selected seas; much open ocean is excluded. With two satellites and every ascending and descending pass acquired, a covered low-latitude point is imaged roughly every three days on average. Product delivery commonly takes hours to a day (recalled). Deployment should begin only where archived coverage supports a useful chance of detection. Aim, corner accuracy and wet-foil durability also need testing.

## Utility & Purpose
The intended users are artisanal crews in wooden or fiberglass boats who travel beyond phone range without beacons. After engine failure, they gain a way to declare distress without power, literacy or a working clock. Rescuers gain a dated position rather than a last-known departure point. As an illustration, a 100 km uncertainty radius covers about 31,000 km². A radar fix delivered 24 hours later, with 0.3 m/s residual drift uncertainty, implies a 26 km radius and about 2,100 km², roughly fifteen times less area. At 5–8 W, two one-hour sessions should cost the whole crew roughly 0.1 litre of water daily, assuming all metabolic heat is lost through sweat.

## Potential Applications & Impact
Fishing cooperatives could store one kit per boat, while families report overdue crews to trigger focused image searches. Life rafts, remote expeditions and isolated communities after disasters could use the same mark. Researchers could use the rotating plate as an inexpensive polarimetric calibration target, because its two dots test channel balance, relative phase and Doppler geometry together.

More broadly, the work treats a satellite radar image as a surface on which ordinary people can write. Different spin rates could identify temporary landing sites, drifting equipment or damaged infrastructure without powered tags. A public distress signature could also strengthen the case for acquiring images over neglected fishing grounds and releasing them faster. Similar plates, redesigned for wavelength and viewing direction, may serve other coherent dual-polarization missions.

## Market/Adoption Feasibility (If Applicable)
Estimated small-batch materials are foam board (US$3), polystyrene and foil (US$1), adhesive and tape (US$2), and spindle, spool, cord and brackets (US$2), totalling US$8 before labour and distribution. Fish-box foam and existing handline spools could reduce this. Production needs knives, templates and a spacing gauge, making local repair practical. Detection software can run centrally on free data, so users pay nothing per alert. The principal barrier is institutional: a rescue authority must agree to receive, verify and act on detections. Boat registration, safety training and cooperative purchasing offer natural distribution routes. Kits should not be promoted before a regional detector is operating.

## Risk & Counterarguments
The strongest objection is intermittency: a crew may crank perfectly while no image is acquired. The device must therefore supplement beacons, never justify removing them. Heavy roll can move the reflector outside its useful cone during the 0.15-second observation. Poor corners, broken foil or incorrect speed can hide a dot. Strong VV clutter weakens handedness confirmation. Exhausted or solitary crews may be unable to crank. Hoaxes and practice use could create false alerts, so tamper seals, notified training times and human review are needed. Authorities must also restrict location sharing where boats could face piracy or persecution. A missed detection must never be interpreted as proof that nobody is there.

## Open Questions & Future Research Directions
Priority experiments should measure two-dot detection probability against wave height, wind, incidence angle and crew fatigue. Does a rope sling keep boresight error within 20°, or is a gimballed cradle needed? How often do breaking waves or paired vessels pass every detector test? Can short chirp corrections recover contrast lost to hull acceleration? Archived imagery should be used to map actual acquisition probability by fishing ground and season. Materials work should examine salt exposure, folding cycles and foam creep. Later designs could explore safe wind assistance, L-band plates for NISAR's different look direction, and spin-coded messages, provided added information never weakens basic distress detection.

## Novelty Threshold Justification
**Medium Novelty.** Individual foundations are known: reflector-based rescue, static cross-polarizing trihedrals, rotating wave plates and radar backscatter messaging. The closest references are [NASA TN D-8172](https://ntrs.nasa.gov/citations/19760014279), [US4843396](https://patents.google.com/patent/US4843396A/en) and [SARLink](https://arxiv.org/html/2402.09682v4). [US5677768](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/5677768) treats a rotating plate's frequency shift as an optical measurement error to be corrected. The new element is using that shift deliberately: a manually rotated plate over a wide-angle reflector creates two displaced radar-image dots with opposite VV/VH quadrature, and a detector accepts them only as a matched pair. The limited search did not find this combination; it cannot prove global novelty.

## References & Prior Art Checks
Search extracts, not full documents, were reviewed. Sentinel-1 parameters, clutter levels, beacon price and standard scattering formulas are from recall.

- [NASA TN D-8172, passive-target rescue](https://ntrs.nasa.gov/citations/19760014279)
- [SAR4SaR, University of Auckland](https://www.auckland.ac.nz/en/news/2025/11/18/Space-based-tech-for-locating-missing-boats.html)
- [SARLink](https://arxiv.org/html/2402.09682v4)
- [US4843396, trihedral reflector](https://patents.google.com/patent/US4843396A/en)
- [US5007721, rotating-helix Doppler shifter](https://patents.google.com/patent/US5007721)
- [US5677768, rotating-frame interferometer](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/5677768)
- [US6864858B1, radar rescue device](https://patents.google.com/patent/US6864858B1/en)

**Prior art searched:**
1. "spinning rotating dihedral or trihedral corner reflector polarization modulation passive tag azimuth ghost sidebands synthetic aperture radar Sentinel-1 identification". Used: SARLink.
2. "passive radar reflector distress signal lost boat life raft detected by synthetic aperture radar satellite beaconless search and rescue NASA SAR2 patent cross-polarized reflector". Used: NASA TN D-8172, SAR4SaR, US6864858B1.
3. "rotating quarter-wave plate in front of trihedral retroreflector microwave rotational Doppler frequency shift radar target modulated polarization twist reflector SAR calibration patent". Used: US4843396, US5007721, US5677768.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/hand-spun-polarizing-reflector-that-writes-a-paired-distress-mark-in-free-satellite-radar-images)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-hand-spun-polarizing-reflector-that-writes-a-paired-distress-mark-in-free-satellite-radar-images)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-hand-spun-polarizing-reflector-that-writes-a-paired-distress-mark-in-free-satellite-radar-images)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Hand-Spun-Polarizing-Reflector-That-Writes-a-Paired-Distress-Mark-in-Free-Satellite-Radar-Images.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Hand-Spun-Polarizing-Reflector-That-Writes-a-Paired-Distress-Mark-in-F.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Hand-Spun-Polarizing-Reflector-That-Writes-a-Paired-Distress-Mark-in.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/VDbt3yO6HreBcgfKIYR7r0DM3aM9VEjfO-qhnZhAGh4)
- [View Implementation Guide on Arweave](https://arweave.net/nlTXFYKBxVGlm0mId4N5qe9aV_Ueq_GJQ--UfOXtgQY)

**Suggested Citation:**
> Unpatentable.org (2026). *Hand-Spun Polarizing Reflector That Writes a Paired Distress Mark in Free Satellite Radar Images.* Defensive Publication Series.
> https://unpatentable.org/innovation/hand-spun-polarizing-reflector-that-writes-a-paired-distress-mark-in-free-satellite-radar-images

---

```json
{
  "domain": "Space & Aerospace",
  "subdomain": "Space Observation",
  "published": "2026-12-30",
  "arweave_main_tx": "VDbt3yO6HreBcgfKIYR7r0DM3aM9VEjfO-qhnZhAGh4",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "nlTXFYKBxVGlm0mId4N5qe9aV_Ueq_GJQ--UfOXtgQY",
  "value_unlocked": "$0.06B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
