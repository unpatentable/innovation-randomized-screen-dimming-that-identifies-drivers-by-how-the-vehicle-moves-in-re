# Randomized Screen Dimming That Identifies Drivers by How the Vehicle Moves in Response

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Digital Media & Entertainment](https://unpatentable.org/innovation/?domain=digital-media-entertainment)
**Subdomain:** [Interactive Media](https://unpatentable.org/innovation/?domain=digital-media-entertainment&subdomain=interactive-media)

---

### Why We Invented This Technology
In the US, distraction-affected crashes killed 3,208 people in 2024 (about 9 a day) and injured roughly 315,000 (about 860 a day), including passengers, pedestrians and cyclists who never touched a phone ([NHTSA 2024 research note](https://crashstats.nhtsa.dot.gov/Api/Public/ViewPublication/813790)). Only 437 of those deaths (about 1.2 a day) were recorded as phone-related. That is probably an undercount, since police often cannot verify phone use and few drivers admit it, and we found no reliable figure for feeds, video or games alone. Drivers seen visibly handling a hand-held device reportedly rose from 2.2% in 2015 to 4.5% in 2024, a secondary-source figure ([The Crash Report](https://www.vehicle-safety.org/stories/distracted-86-percent-not-phones)). The best tools people already have are the free driving modes built into iPhone and Android, but these mostly silence notifications, are optional, and can be dismissed by saying you are not driving. The problem stays open because motion sensing shows that a phone is in a moving vehicle, not whose hand it is in, so a strict lock would also block passengers and bus or train riders, and people would switch it off. If nothing changes, families keep losing people to a glance at a feed.

### The Innovation
## Abstract
Existing driver detectors ask where a phone is or how its user behaves. This invention instead tests whether the vehicle responds to the phone. While a vehicle moves, a feed, video or game goes dark for 1.2 seconds at secretly randomized instants. If the viewer is driving, their eyes tend to return to the road and a small steering or speed correction follows. If the viewer is a passenger, bus rider or train rider, vehicle motion is statistically independent of the dimming. A sequential randomization test turns this difference into a lock or clear decision. It uses only the phone's motion sensors and satellite speed, with no camera, vehicle hardware, self-declaration or data upload. Dimming begins within about two seconds.

## Background & Prior Work
The incumbent is the phone's built-in driving focus mode. It mainly silences notifications, leaves an open feed playing, and can be dismissed by tapping "I'm not driving."

**Expected margin:** about 2.7 times more driver-held media sessions interrupted, within participating apps.
**Basis:** about 20% of iPhone owners had automatic activation set (IIHS survey, recalled). This design targets 90% detection × 60% of driving with a usable signal (both estimates) = 54%; 54 ÷ 20 = 2.7.

[US8750853B2](https://patents.google.com/patent/US8750853B2/en) passively correlates typing with vehicle movement. [US20140274023A1](https://patents.google.com/patent/US20140274023?oq=app) makes users pass a randomized two-handed or visual task, but scores the user's performance. [Eyes on the Road](https://dl.acm.org/doi/fullHtml/10.1145/3313831.3376822) classifies camera images quickly and accurately. None of the excerpts reviewed describes randomly withdrawing content and measuring the vehicle's response.

## Competitive Landscape & Strategic Edge
Phone platforms offer voluntary focus modes, insurers score distraction after the trip, and hardware blockers need installation. Camera classifiers are faster than this method, but they need camera permission and a view of the cabin. Passive correlation has a deeper weakness: road events affect both drivers and passengers, so a bump or bend can create misleading associations. The shared blind spot is treating media as something to block after classification, when media is also a controllable experimental input. Because the app chooses the dimming times itself, road conditions cannot explain a consistent response. A media company can deploy this in software, across left-hand-drive, right-hand-drive and older vehicles, without a seat map.

## Core Concept
**Inversion and cross-domain source.** The usual question is, "What does the car do to this phone?" The inverted question is, "What does this phone do to the car?" The method borrows from randomized cloud-seeding trials, which randomize the intervention because natural weather variability hides its effect. Here, dimming is the seeding, normal lane-keeping is the weather, and a steering correction is the rainfall signal. The intervention only removes visual content. It never adds a flash, alert or task.

**Intervention.** Probation starts when satellite speed exceeds 5 m/s for 3 seconds. Time is divided into 4-second blocks. In each block, a cryptographic random generator picks one onset *j\** uniformly from K = 11 candidates: 0, 0.2, … 2.0 seconds. The screen fades to black over 150 ms, stays dark until 1.2 seconds after onset, then resumes. Touches are ignored while it is dark, and audio continues so that sound cannot cue the actual driver. The screen is therefore dark 30% of the time during probation, and uninterrupted viewing lasts 0.8–4.8 seconds. Navigation, calls and emergency functions are exempt.

**Separating vehicle motion from hand motion.** Accelerometer and gyroscope data are sampled at 100 Hz, levelled using a gravity-tracking attitude filter, and band-passed at 0.1–2 Hz. The lateral axis comes from satellite course plus phone heading. Heading is estimated by regressing levelled acceleration against satellite-derived acceleration over the previous 60 seconds, with the magnetometer as fallback. A turning vehicle must satisfy:

*a_lat = v · ω*

Here *v* is speed and *ω* is yaw rate. Twisting the phone produces yaw without matching lateral acceleration, and sliding it produces acceleration without matching yaw. The vehicle-consistent yaw rate is therefore:

*ω_c = sign(ω) · min(|ω|, |a_lat/v|)* if the signs agree; otherwise 0.

At 25 m/s, a 0.5°/s correction produces about 0.22 m/s², well above typical phone sensor noise. Longitudinal acceleration is a secondary channel, counted only when its sign agrees with the satellite speed trend.

**Response score.** For every candidate onset *k*, whether or not it was used, the phone computes:

*S_k = ln(R_after / R_before)*

*R_after* is the mean squared rate of change of *ω_c*, plus the equivalent longitudinal term, from 0.3 to 2.0 seconds after the onset. *R_before* is the same quantity over the preceding 1 second. Each channel is first scaled by its median absolute deviation over the past 60 seconds. Scores are standardized the same way and clipped to ±3. The unused onsets act as controls recorded on the same road, at nearly the same time, in the same hand.

**Sequential decision.** Each block yields an evidence multiplier:

*e = exp(θS_j\*) / [(1/K) Σ_k exp(θS_k)]*, with θ initially 1.0–1.5.

If vehicle motion is independent of the secret choice, the expected value of *e* is exactly 1, whatever the road, vehicle or noise distribution. Evidence accumulates as *Λ = Π e*, starting from 1.

1. **Lock:** if *Λ ≥ 1/α_j*, pause visual media. For the *j*-th probation in a trip, *α_j = 0.02/[j(j+1)]*, so the first threshold is 100 and the second is 300. By Ville's inequality and a union bound, the false-lock probability across the whole trip is at most 2% under independence.
2. **Clear:** if *Λ ≤ 0.1*, restore full playback. This limits missed drivers to 10% only if drivers respond at least as strongly as the calibrated θ model assumes.
3. **Undecided:** continue the 30% dimming cycle. Uncertainty never earns uninterrupted playback.
4. **Maintain:** after clearance, run one block every 45 seconds, preferably at a content transition. Update *M = max(1, M) · e*, starting from 1, and restart probation if *M ≥ 10*.
5. **Recheck:** restart probation after a phone rotation above 90° within 2 seconds, which suggests a handoff. A locked phone is retested after 5 minutes. Any state persists through stops shorter than 60 seconds.

**Expected speed.** Assume a driver response of 1.0–1.5 standard deviations and about four effectively independent controls per block. Evidence then grows by roughly 0.30–0.55 natural-log units per block (estimate). Clearing a passenger needs 2.3 units, or about 17–31 seconds. Locking a driver needs 4.6 units, or about 33–61 seconds. The first dimming still occurs within 2 seconds of probation starting, so **protection starts in seconds while the verdict takes tens of seconds**.

**Disclosed variants.** The withdrawn element may be brightness, contrast, frame updates, scroll response or game progression. Block length may be 3–10 seconds, darkness 0.5–2 seconds, and K 4–20. Passive or camera cues may set the starting value of *Λ*, although the 2% guarantee then no longer strictly applies. The same test can run on tablets, or on a dashboard passenger display to check whether the driver is watching it.

## Physics & Logical Feasibility
The motion constraint is standard planar kinematics. For gentle lane corrections, the phone's offset from the vehicle's centre adds only about 0.02 m/s² at 1 metre and 1°/s². Below 5 m/s the lateral signal becomes too weak. The computation is light enough for any current phone.

The behavioural premise, that visual distraction alters steering correction activity, is supported by driving research (Engström et al., 2005, recalled). The size of the response to brief dimming from a handheld phone is **unmeasured** and is the main assumption. The false-lock bound also requires that a passenger's reaction to dimming does not leak into *ω_c*. The kinematic filter reduces leakage but cannot guarantee its absence, because a combined twist and slide could mimic a turn. Lane-centring systems weaken the causal signal and may cause a driver to be wrongly cleared.

## Implementation Readiness & Key Constraints
All components exist today: motion and location interfaces, secure random generation, and app-controlled rendering. A human team could follow this 12–18 month plan:

- **Months 0–4:** build the software kit and test passenger leakage in cars, buses and trains.
- **Months 3–9:** run an ethics-approved driving-simulator study to measure response size and gaze behaviour.
- **Months 8–12:** run closed-track tests with a safety driver and dual controls.
- **Months 12–18:** pilot with passengers and publish the reference code.

The estimated budget is $750,000: engineering $400,000, simulator work $150,000, track work $120,000, and ethics, statistics and privacy review $80,000. **Stop criteria:** redesign if passenger false locks exceed 2%, if response size is below 0.7, or if dimming lengthens glances at the phone.

## Utility & Purpose
The problem statement attributes about 9 deaths and 860 injuries each day in the US to distraction-affected crashes. This method targets the part involving visual media in a driver's hand. It protects drivers, their passengers, and the pedestrians and cyclists who cannot influence the driver's phone settings. Passengers and transit riders get full playback back without scanning their face, naming their seat or completing a puzzle. Owners of older cars need no accessory. Immediate uses are short-video feeds, streaming apps, social media and mobile games, where a publisher controls the display and can add the test through an app update.

## Potential Applications & Impact
Publishers could use the open module as a shared safety layer, and phone platforms could later offer it system-wide. Fleet operators could apply it to work tablets. Vehicle makers could check whether dashboard passenger video is distracting the driver. Researchers could use the anonymous response size, with consent, to study how quickly drivers recover from visual distraction.

The broader contribution is a way to establish who controls a machine by randomly withdrawing information and observing the machine. With separate validation, this could extend to boats, mobility scooters and remotely operated equipment. It may also move interactive media from self-declared safety modes toward testable ones with published error limits. No reduction in crashes should be claimed until field evidence exists.

## Market/Adoption Feasibility (If Applicable)
There is no hardware cost, and processing stays on the phone, so the marginal cost per user is close to zero. The main barrier is commercial: publishers lose viewing time from drivers and briefly irritate passengers. Adoption is most plausible through platform policy, insurer partnerships, fleet contracts, liability concerns or safety regulation. An app-level release fits current app-store rules and needs only foreground location and motion access. If location is refused, the app can keep visual media in the dimming cycle whenever motion sensing suggests vehicle travel. Shared adoption matters because a driver could switch to a non-participating app, which makes platform integration the strongest long-term route.

## Risk & Counterarguments
The most serious risk is that a driver stares at the dark screen waiting for it to return. The 1.2-second limit and simulator stop criterion address this, but only testing can settle it. A driver who never looks back at the road may show no response and be wrongly cleared, so maintenance tests continue. Sessions under a minute may end before a lock, receiving only partial dimming. At night, screen changes could affect the actual driver through cabin lighting, so brightness should be capped. Results must not be used as proof of guilt, sold to insurers or stored by default. Accessibility review is needed for users sensitive to screen changes.

## Open Questions & Future Research Directions
How large is the steering response on motorways, on city streets and during adaptive cruise control? Do habitual phone users respond differently? Which withdrawal returns eyes to the road fastest without prolonging phone glances? Can the filter better reject coordinated hand twists and slides? Researchers should also compare block lengths, tune θ on separate data, and report performance by age, vehicle type and road class. Two extensions deserve priority: using natural video transitions as low-annoyance test points, and combining this test with a fast on-device camera cue to shorten decisions for users who choose to grant camera access.

## Novelty Threshold Justification
**High Novelty**, based on recall and three searches, not an exhaustive legal review. The closest prior art is [US8750853B2](https://patents.google.com/patent/US8750853B2/en), which passively correlates device use with vehicle movement, and [US20140274023A1](https://patents.google.com/patent/US20140274023?oq=app), which uses randomized on-screen tasks. The new combination is: (1) secretly randomized *withdrawal* of media, (2) *vehicle motion* as the measured response, (3) unused onset times as matched controls, and (4) sequential evidence with a trip-wide false-lock limit. It is non-obvious because prior methods treat vehicle motion as the cause of user behaviour or as a location cue. This one tests the reverse causal direction. Only search excerpts were reviewed, so full patent-family claims need checking.

## References & Prior Art Checks
**Recalled, not searched:**
- Engström, Johansson & Östlund (2005), visual and cognitive load in motorway driving, *Transportation Research Part F*.
- Reagan & Cicchino (2020), cellphone-blocker use, *Safety Science* (IIHS).
- Wyoming Weather Modification Pilot Program, randomized seeding design.
- Ville's inequality.

**Prior art searched:**

1. Query: "patent determine phone user is driver not passenger by correlating user interaction with device and vehicle steering lateral acceleration changes, pausing or altering displayed content as test and measuring vehicle motion response"
   - [US8750853B2](https://patents.google.com/patent/US8750853B2/en)
   - [US10455361B2](https://patents.google.com/patent/US10455361)
   - [US20150382156A1](https://patents.google.com/patent/US20150382156A1/en)
2. Query: "randomized screen blanking or content interruption on smartphone, steering correction after glance returns to road, infer driver versus passenger from vehicle response inertial sensors"
   - [Eyes on the Road](https://dl.acm.org/doi/fullHtml/10.1145/3313831.3376822)
   - [TEXIVE](https://arxiv.org/pdf/1307.1756)
   - [I am a Smartphone and I Know My User is Driving](https://sinrg.csl.illinois.edu/papers/smartrtphoneDriverDetect.pdf)
3. Query: "patent mobile device lockout stimulus or perturbation presented at random times, measure change in vehicle motion time-locked to stimulus, causal test that device user is controlling the vehicle, driver passenger discrimination"
   - [US20140274023A1](https://patents.google.com/patent/US20140274023?oq=app)
   - [Apple lockout patent coverage](https://www.macrumors.com/2014/04/22/apple-patent-distracted-driving/)

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/randomized-screen-dimming-that-identifies-drivers-by-how-the-vehicle-moves-in-response)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-randomized-screen-dimming-that-identifies-drivers-by-how-the-vehicle-moves-in-response)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-randomized-screen-dimming-that-identifies-drivers-by-how-the-vehicle-moves-in-response)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Randomized-Screen-Dimming-That-Identifies-Drivers-by-How-the-Vehicle-Moves-in-Response.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Randomized-Screen-Dimming-That-Identifies-Drivers-by-How-the-Vehicle-M.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Randomized-Screen-Dimming-That-Identifies-Drivers-by-How-the-Vehicle.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/AWyRcamg9IEsCPBuUKbxwIwCx56XRuDl2r-mIcdgV50)
- [View Implementation Guide on Arweave](https://arweave.net/8VNXTJSbkwQXmGt5Q8wCbhk5y-KYHeYgzDIeJBYpID0)

**Suggested Citation:**
> Unpatentable.org (2026). *Randomized Screen Dimming That Identifies Drivers by How the Vehicle Moves in Response.* Defensive Publication Series.
> https://unpatentable.org/innovation/randomized-screen-dimming-that-identifies-drivers-by-how-the-vehicle-moves-in-response

---

```json
{
  "domain": "Digital Media & Entertainment",
  "subdomain": "Interactive Media",
  "published": "2026-12-30",
  "arweave_main_tx": "AWyRcamg9IEsCPBuUKbxwIwCx56XRuDl2r-mIcdgV50",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "8VNXTJSbkwQXmGt5Q8wCbhk5y-KYHeYgzDIeJBYpID0",
  "value_unlocked": "$5B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
