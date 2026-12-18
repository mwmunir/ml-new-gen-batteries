# Assumptions

The assignment says: "For anything that is not clearly specified, you shall make appropriate assumptions and clearly document them."

Status: **draft, first version written with Claude Code.** Check each one, change what you disagree with, then set it to "confirmed".

On 18.12.2026 the first 15 assumptions were merged into 8 by topic. Nothing was removed.

| No. | Not specified in the PDF | Assumption | Reason | Status |
|---|---|---|---|---|
| A1 | Chemistry of the new battery | Sodium-ion cells are used as a stand-in. We do not claim the new battery is sodium-ion. | The PDF only rules out classical lithium technology. NA-ion is real, public, not lithium, and has 30 cells with a measured lifetime, which matches the 30-50 tests planned for year one. | draft |
| A2 | What "end of life" and "one test" mean | End of life: the capacity falls to 80 % of the nominal capacity and never rises above 80 % again. One test: one cell, cycled under one test condition until end of life or until stopped. | 80 % is the common convention and the definition behind the labels in both datasets. Single bad measurements below 80 % are ignored. With one cell per test, "30-50 tests" means 30-50 training examples. If one test covers several cells, there is more data, so this is the cautious reading. | draft |
| A3 | What the data can and cannot show | Only aging by charging and discharging is covered, not aging during storage. Cells that never reached 80 % are left out of the training. The error figures are indicative, not a guarantee. | Both datasets contain only cycling tests, but storage batteries also age while idle. Ridge regression needs a known lifetime. The left-out sodium cells are mostly the better ones, so the model is only valid for shorter-lived cells (a survival model could use them later). The sodium cells last only 62-251 cycles, much less than a storage battery should. | draft |
| A4 | Which early data may be used | Only about the first 30 cycles. | The shortest-lived cell lasts 62 cycles. Checked in 03_models.ipynb: 30 cycles are a fair compromise for sodium, but lithium needs 50 (error for a new batch 34 % with 30 cycles, 17 % with 50). | draft |
| A5 | Which sensors will exist | Voltage, current and time are always available. Temperature and resistance may be missing. | A cycling test cannot be run without the first three, and the manager expects fewer sensors than in reference cases. | draft |
| A6 | How accurate the sensors are, and how they can be wrong | No single accuracy is assumed: results are shown for a range of accuracies. Three kinds of error are simulated: random per cycle, constant per test channel (calibration), and slow drift, each normally distributed. The rig counts the charge internally at a high rate, so the logging rate only changes the stored voltage curve, not the capacity. | The manager does not know the possible resolution, and no sensor data sheet exists yet, so a curve stays useful whatever the final value is. These are three common kinds of sensor error, simulated on real lab data (04_experiments.ipynb, E2), so the limits are a first estimate. Battery cyclers normally integrate the current inside the device; to be checked with the supplier of the rig (used in E2 part 5). | draft |
| A7 | Required accuracy | No fixed target. Models are judged against two simple baselines (mean value model and linear extrapolation) and by the width of the 90 % range. The accepted error when a test is replaced (the tolerance) is chosen by the test manager; we show +/- 20 % to +/- 50 %. | The PDF gives no target, and a percentage error alone means little without a baseline. The year-one simulation (05_requirements.ipynb) shows what each tolerance saves and costs. | draft |
| A8 | How year one runs | The tests of year one start in random order, so they cover the different test conditions from the beginning. Test effort is counted in cycles, and all cycles take about the same time. | E1 and the year-one simulation pick the cells at random from all conditions. If all first tests used one condition, the model could not know the others. In reality, faster cycles take less time. | draft |

## Open questions to the professor

| Question | Answer | Date |
|---|---|---|
| Must the code be submitted with the report? | | |
| Do references and the AI appendix count toward the 10 pages? | | |
| Will there be an oral examination or a presentation? | | |
