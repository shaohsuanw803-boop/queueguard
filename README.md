# QueueGuard

**What happens when a traffic queue grows past its warning signs?**

[**Open the live simulation**](https://shaohsuanw803-boop.github.io/queueguard/?seed=9&t=2262&speed=5) · [Watch the 42-second clip](https://shaohsuanw803-boop.github.io/queueguard/media/queueguard-pitch-clip.mp4) · [Results](#results) · [Site planner](https://shaohsuanw803-boop.github.io/queueguard/guideline.html) · [Pitch deck](https://shaohsuanw803-boop.github.io/queueguard/pitch/)

QueueGuard runs the same roadworks traffic twice. The top road uses fixed signs. On the bottom road, the controller estimates where the back of the queue will be in **90 seconds** and chooses which signs should warn approaching drivers. The signs stay put. The warning moves.

[![Two simulated roads with the same traffic. The lower road shows the predicted queue tail, warning boards and changing speed limits.](pitch/img/dashboard.png)](https://shaohsuanw803-boop.github.io/queueguard/?seed=9&t=2262&speed=5)

*FEIT Hackathon 2026 · RPM Hire end-of-queue challenge · Team noname*

## Try the demo

1. [Jump to a growing queue](https://shaohsuanw803-boop.github.io/queueguard/?seed=9&t=2262&speed=5). Press **Pause**. Find the white queue marker and the amber prediction on the lower road. Compare the warning locations.
2. [Simulate a detector outage](https://shaohsuanw803-boop.github.io/queueguard/?seed=9&failsafe=1&t=1845&speed=5). At **T+31:00**, after 60 seconds without detector data, the boards switch to **PREPARE TO STOP**. Watch the alert log.
3. Change **Seed** and choose **Restart** to try different traffic. Both roads use the same arrivals and driver behaviour for each seed.

To run locally, download or clone this repository and open [index.html](index.html) in a browser. There is no build step.

## Results

Across **40 paired simulation runs per strategy**, QueueGuard recorded **68% fewer severe conflicts at the back of the queue** than static signs. The model counts close encounters using time to collision and braking demand. These results describe a simulated lane closure. Field performance and crash reduction remain unverified.

| Strategy | Severe conflicts per hour | 85th percentile arrival speed | Throughput |
| --- | ---: | ---: | ---: |
| Static signs | 0.72 | 67.5 km/h | 1,113 vehicles/h |
| Fixed-position queue warning | 0.67 | 65.8 km/h | 1,112 vehicles/h |
| **QueueGuard** | **0.23** | **53.3 km/h** | **1,113 vehicles/h** |

The dashboard shows one run. To reproduce the comparison, open [Evaluation](https://shaohsuanw803-boop.github.io/queueguard/eval.html) and choose **Re-run in this browser**.

[Experimental design and uncertainty](docs/EXPERIMENT.md) · [Model assumptions](docs/ASSUMPTIONS.md) · [Recorded data](results/results.json)

## Explore the prototype

| Goal | Start here |
| --- | --- |
| Follow the control logic | [Traffic model and controller](js/sim.js) · [Dashboard](js/app.js) · [Rendering](js/render.js) |
| Test what changes the outcome | [Experiments](js/eval.js) · [Paired comparisons](tools/paired.html) · [Evaluation tools](tools/) |
| Explore a site layout | [Site planner](https://shaohsuanw803-boop.github.io/queueguard/guideline.html) · [Planner code](js/guideline.js) |
| Present the project | [23-slide presentation](https://shaohsuanw803-boop.github.io/queueguard/pitch/) · [PDF](docs/QueueGuard_final_pitch_Team_noname.pdf) · [Full demo video](https://shaohsuanw803-boop.github.io/queueguard/media/queueguard-demo.mp4) |

In the presentation, use the arrow keys for slides, <kbd>N</kbd> for notes, <kbd>T</kbd> for the timer and <kbd>A</kbd> for the appendix. Slide 11 includes the short demo.

## Pilot plan

The prototype has no live control over roadside signs. The proposed pilot would start in **shadow mode**, comparing predicted queue positions with camera observations while leaving site operations unchanged. A supervised trial would then test warning timing, driver responses and equipment failures under an approved traffic management plan. Any operational use would require separate field validation and authorisation.

The [site planner](guideline.html) is a modelling exercise. Its virtual trial uses the standard road geometry even when the user changes traffic inputs.

## Team and licence

This fork of [Morlan1hp/queueguard](https://github.com/Morlan1hp/queueguard) publishes Team noname’s updated pitch and demonstration for the RPM Hire challenge.

Copyright © 2026 QueueGuard team · [MIT licence](LICENSE)
