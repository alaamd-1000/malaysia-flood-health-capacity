# Who is exposed, and who keeps their care?

Flood exposure and health-care capacity in 144 Malaysian districts.

## The question

When a flood hits a district in Malaysia, how many people are exposed, and does the health care that serves them survive it?

Risk indices usually count exposed people. The number that decides outcomes is whether care is still standing when people need it. If facilities and people fail together, the same exposure means something far worse; if facilities are protected, it means something milder.

![Flood exposure and weak capacity across the 144 districts of Malaysia](figures/fig8_map.png)

## Data

HeiGIT "Malaysia - Risk Assessment Indicators" (HDX), admin level 2: demographics, vulnerability, rural population, facilities, access, rural accessibility index, evacuability, flood exposure at four return periods, cyclone exposure, and recorded IDMC and GLIDE events. 144 districts, one row each, joined on `ADM2_PCODE` with no missing keys.

Administrative boundaries: HDX COD-AB Malaysia, simplified for mapping.

## Method

1. Build one district table from the layers, check every join.
2. Build four indices: exposure (share of people flooded at 30 cm), social vulnerability (share of children under 5 and elderly), accessibility (share of population without 30-minute access to a hospital), evacuation (mean evacuation time).
3. Test whether the four are independent before combining anything.
4. Classify districts with k-means, choosing k by silhouette.
5. Build a district network from nearest neighbours, measure betweenness.
6. Model weak capacity with a random forest and cross-validation.
7. Test the index against recorded displacement.
8. Simulate the shock: flood the hospitals, let patients move to the nearest surviving facilities, and measure the load that arrives.
9. Repeat the shock across the four return periods to look for a threshold, and against 200 random placements of the same number of damaged hospitals to test whether geography matters.
10. Replay the same event hour by hour for 72 hours: patients arrive over the first day, each district serves up to its bed capacity, and overflow moves to neighbouring districts that still have room. Then repeat with the same beds placed at random across districts, 50 times.

## Findings

1. **People and care do not flood together.** At the 100-year return period 17.4% of people are exposed, but only 9.7% of hospitals (48 of 493).
2. **Access and evacuation are one dimension, not two** (Spearman 0.82), so capacity is a single axis rather than two separate indices.
3. **Exposure is independent of capacity (0.02) and of social vulnerability (0.11).** The districts that flood are not the districts with weak services.
4. **Three district types, separated mainly by capacity:** 74 districts with 25.6M people (weak capacity, low exposure), 32 districts with 8.1M people (high exposure, weak capacity), 34 districts with 2.4M people (better protected).
5. **Social vulnerability does not separate districts at all** (0.50 in every type).
6. **Exposure is moderately concentrated:** Gini 0.504, with half of all exposure in 29 of 144 districts.
7. **A top-20 priority list is a weighting choice.** Changing the weights changes 8 to 9 of the 20 names, so any ranking has to state its weights.
8. **Rural share explains 65% of weak capacity**, hospital counts only 3% (random forest, R2 0.31 across 5 folds). Weak capacity is geography, not facility shortage.
9. **The everyday gap is bigger than the flood.** 3.18M people lose 30-minute hospital access in a 100-year flood; 3.61M already have none today.
10. **The index does not predict recorded displacement** (-0.03). The event record covers 2025-2026 and 103 of 144 districts have at least one event, so the column cannot validate the index.
11. **The system loses more than the flood takes.** 48 of 493 hospitals are flooded, but once patients move to the nearest surviving facilities, 40 districts end up above their capacity and the peak load reaches 27 times normal.
12. **The system has a threshold and then saturates.** Districts above capacity go 22 at RP10, 37 at RP50, 40 at RP100, 41 at RP500. Between RP10 and RP50, 19 extra flooded hospitals push 15 extra districts past their capacity; after that the system is already failing and further water adds almost nothing.
13. **Where the damage lands matters as much as how much.** Placing the same number of damaged hospitals at random 200 times gives a mean peak load of 22.4 and a 95th percentile of 25.9. The actual flood geography gives 27.2, above almost every random arrangement.
14. **The district that collapses is not the district that flooded.** Setiu carries 25 times its normal load with none of its own hospitals flooded, and the same holds for Pasir Mas, Jeli, Kubang Pasu, Kemaman and Labuan. Loss is produced by the interaction, not by local exposure. Protecting only the exposed facilities protects the wrong end of the system.

15. **Total capacity is not the constraint; where it sits is.** Over 72 hours, 63,847 patients against 89,000 beds leave at most 225 people waiting at once, and the queue falls to 88 and stays there: all 88 are in the 20 districts that have no beds at all, and every other district clears. Placing the same 89,000 beds at random across districts gives a mean peak of 499 (range 183 to 1,294), and 46 of 50 random placements do worse than the real one. The national surplus hides a backlog that is entirely local.

## Figures

**People and care do not flood together**

Share of people, hospitals and primary care exposed at 30 cm, across the four return periods.

![People and care do not flood together](figures/fig1_gap_curve.png)

**Exposure against weak capacity**

Each bubble is a district, sized by population. The two axes are close to independent.

![Exposure against weak capacity](figures/fig2_exposure_capacity.png)

**Exposed people by state and district**

Where the exposed population sits, coloured by weak capacity.

![Exposed people by state and district](figures/fig3_sunburst.png)

**Concentration of exposure**

Districts ranked by exposure. Half of all exposure sits in 29 of 144 districts.

![Concentration of exposure](figures/fig4_lorenz.png)

**The four indices**

Spearman correlation. Access and evacuation are one dimension, not two.

![The four indices](figures/fig5_correlation.png)

**The district network**

Districts linked to their nearest neighbours. Node size is betweenness, colour is flood exposure.

![The district network](figures/fig6_network.png)

**The 20 districts to protect first**

Ranked by exposure times weak capacity. The ranking depends on those weights.

![The 20 districts to protect first](figures/fig7_priority.png)

**Exposure and capacity, side by side**

Flood exposure at RP100 on the left, weak capacity on the right.

![Exposure and capacity, side by side](figures/fig8_map.png)

**Overload after patients move**

Districts above their surviving capacity once patients move to the nearest standing facilities.

![Overload after patients move](figures/fig9_cascade.png)

**The threshold**

Districts pushed beyond hospital capacity as the return period rises, then saturation.

![The threshold](figures/fig10_threshold.png)

## Limits

- No time series. The package is a snapshot, so nothing here is a forecast.
- The unit is the district; nothing about individual or household behaviour can be inferred from district averages.
- The network is built from geographic distance, not from travel times or patient referral flows. It is a spatial proximity network, not a measured service-dependency network.
- Facility counts are counts. Bed capacity, staffing and equipment are not in the data, so "hospitals" here means "a hospital exists", not "a hospital can absorb patients".
- The displacement record covers only 2025-2026, which is too short and too widespread to validate a risk index.
- The capacity model leaves two thirds of the variation unexplained; the unmeasured part is likely institutional and financial.
- The simulation assumes every hospital has the same capacity, because bed counts are not in the data. It assumes patients move to the nearest neighbouring districts and not further. Both assumptions set the size of the cascade, so the result is a scenario, not a forecast.
- In the random-placement comparison, damage is spread one hospital per district, while the real flood concentrates it. Part of the gap is that concentration itself, which is the property being measured.
- The hour-by-hour queue gives every hospital the same capacity and lets overflow move only to neighbouring districts. A real referral system reaches further and has surge capacity, so 225 and 499 are properties of those rules, not measurements. Four of the 50 random placements did better than the real one, so the placement advantage is strong but not universal.

## Running it

Python 3 with pandas, numpy, matplotlib, seaborn, scikit-learn, networkx, plotly and geopandas. Open the notebook, place the HDX CSVs in the same folder, and run the cells in order.
