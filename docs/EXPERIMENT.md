# QueueGuard experiment notes

[Project overview](../README.md) · [Run the evaluation](https://shaohsuanw803-boop.github.io/queueguard/eval.html) · [Model assumptions](ASSUMPTIONS.md) · [Recorded data](../results/results.json)

## Research question

If a queue grows upstream, can changing the active warning board reduce late warnings? The prototype compares fixed signs, a single detector-triggered board and a controller that coordinates several signs with variable speed limits.

### What the controller sees

- **Detection** — The model supplies mean radar speeds every 20 seconds at 400 m intervals. The controller estimates the queue tail between detectors.
- **Prediction** — It uses the preceding 180 seconds of estimated tail positions to project the tail 90 seconds ahead.
- **Warnings** — The projected tail and stopping distance determine the active upstream message board. Other boards and speed signs change with it. The simulation holds milder warnings back for 60 seconds to avoid frequent changes.
- **Lost data** — If all radar data disappears for 60 seconds, the simulated signs switch to a common warning. Individual detector failures are outside this model.
- **Alerts** — The demo displays a crew alert and drafts a radio message. It models a supervisor confirming the message after 20 seconds. Real phone delivery and live sign control are outside the experiment.

See [sim.js](../js/sim.js) for the controller and [ASSUMPTIONS.md](ASSUMPTIONS.md) for the road, driver model and metric definitions.

## Comparison

Each strategy runs 40 seeds, about 43 simulated hours per strategy. For a given seed, every strategy gets the same arrivals and drivers. The main comparison assigns every warning a 60% chance of being noticed, so the model gives no extra benefit to colour or flashing.

The first column of results shows the mean severe conflict rate with its 95% confidence interval expressed as a margin. The last two rows remove one feature at a time.

| Strategy | Severe conflicts/h | Collisions/h | Arrival speed, 85th percentile | Drivers warned in time | Throughput (vehicles/h) |
| --- | ---: | ---: | ---: | ---: | ---: |
| Static signs | 0.72 ± 0.33 | 0.23 | 67.5 km/h | 78% | 1,113 |
| Fixed-position warning | 0.67 ± 0.30 | 0.25 | 65.8 km/h | 83% | 1,112 |
| QueueGuard | 0.23 ± 0.17 | 0.07 | 53.3 km/h | 100% | 1,113 |
| Without variable speed limits | 0.46 ± 0.29 | 0.14 | 64.7 km/h | 100% | 1,113 |
| Without prediction | 0.37 ± 0.27 | 0.05 | 55.1 km/h | 100% | 1,113 |

### How to read the results

**Paired comparison.** Compare differences within each seed. QueueGuard averaged 0.48 fewer severe conflicts per hour than static signs. The 95% confidence interval for the difference (QueueGuard minus static) was −0.85 to −0.12. For the fixed-position system the difference was −0.05 with an interval of −0.39 to +0.30, which includes zero. The [paired analysis](../tools/paired.html) implements this calculation.

**Prediction trade-off.** The forecast reduced cases where a warning was placed too late from 10.9% to 6.7%. Its mean position error was 149 m, compared with 137 m for the current estimate. Earlier warning and a more accurate point estimate are separate outcomes.

**Limits.** The results depend on this lane closure, driver model and response assumptions. The [evaluation page](https://shaohsuanw803-boop.github.io/queueguard/eval.html) also varies driver attention, recognition distance and traffic demand. The model has no field calibration. See the [proposed pilot](../README.md#pilot-plan) for how those assumptions could be tested.

## Reproduce the analysis

1. Open [eval.html](../eval.html) locally and choose **Re-run in this browser**. The calculations can take several minutes.
2. Review [experiment definitions](../js/eval.js) and [saved results](../results/results.json). The main simulation and sensitivity experiments use the same traffic model.
3. On Windows, [evaluate.ps1](../tools/evaluate.ps1) runs the batch evaluation using Edge. The scripts in [tools](../tools/) also include the smoke test, paired analysis and demo recording utilities.

## Background reading

- Transport for NSW and Deakin University, *Working Near Traffic – Work Zone End of Queue Study*, summary report, iMOVE project 1-064, April 2025.
- Austroads, *Guide to Temporary Traffic Management*.
- Treiber, Hennecke and Helbing (2000), *Congested traffic states in empirical observations and microscopic simulations*, Physical Review E 62.
- Kesting, Treiber and Helbing (2007), *General lane-changing model MOBIL for car-following models*, Transportation Research Record 1999.
- Minderhoud and Bovy (2001), *Extended time-to-collision measures for road traffic safety assessment*, Accident Analysis & Prevention 33.
