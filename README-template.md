# US Daycare Quality - Based on aggregate statistics from Childery by ZIP Code Tabulation Area

## 1. Research Question

Which U.S. states have higher quality daycare providers?  Is urbanicity related to daycare quality score?  This matters because for working parents, childcare is essential and the cost of childcare is significant.

## 2. Hypothesis

I expect that mean_overall_stars will show a higher rating for daycare providers in urban Minnesota zip codes than other areas, such as rural Nevada zip codes.

Null hypothesis: Urbanicity labels are unrelated to daycare quality scores (mean_overall_stars).

**Findings:**
As shown below, the mean stars for Minnesota (urban and rural) and Nevada (urban and rural) are each near 4 (and on a 5 point scale, I would consider anything less than half-a-point to be practically similar)

So - when I found that Minnesota's rankings were still within a half-point or less of Nevada's rankings, then I pivoted my focus to see if urbanicity (urban vs rural) is related to a difference in mean_overall_stars.  See my permutation test in my Jupyter notebook **Permutation Test: Urban vs Rural ZCTA Mean Stars** - I did find the permutation results to show that there is a small but significant difference when comparing mean_overall_stars between USA urban zip codes vs rural zip codes.

 	 	
| State | Urbanicity | Rated ZCTAs | Mean stars |
|---|---|---:|---:|
| MN | urban | 12 | 3.98 |
| MN | rural | 275 | 4.39 |
| NV | urban | 5 | 4.01 |
| NV | rural | 26 | 3.91 |

## 3. Data Description

Describe your data source(s):

* Where it comes from (URL, API, dataset name)
    https://childery.com/data
    I found this as one of the GitHub awesome-public-datasets
* What each observation represents (unit of analysis)
    Each row represents a "Zip Code Tabulation Area" in the U.S.  Essentially, daycare providers are being grouped by zip code and then the zip code is assessed as a whole for daycare quality and daycare features.
* Number of observations and key variables
    21k observations.  Key variables:
        **zcta**: 5-digit ZIP Code Tabulation Area
        **providers_total**: Count of active licensed daycares in the ZCTA
        **mean_overall_stars**: Mean of Childery's 1-5 Overall rating across providers with a rating
        **mean_process_stars**: Mean of Process subscore (QRIS + NAEYC + CLASS)
        **mean_structural_stars**: Mean of Structural subscore (state regulatory baseline)
        **pct_naeyc_accredited**: Share NAEYC-accredited


* Any filtering, cleaning, or transformation steps
        Some zip codes have their data suppressed if there are less than 5 providers within a zip code.

## 4. BS-Audit (required section)

1. **Question your source.** Who produced your data, how do they know what they claim to record, and what were they trying to accomplish by collecting it? What biases or blind spots could that origin introduce?
    This data was collected by an independent organization called Childery, which describes themselves as "a free, public-good website that publishes daycare quality information drawn from state licensing databases, state quality rating systems, federal Head Start reporting, and other public sources."  Childery also says "Daycares cannot pay for placement, ratings, claimed listings, ads, or sponsored content. We are funded by other means"
    
    Blind spot: The methodology of masking scores for zip codes with fewer than 5 providers does introduce a blind spot for many rural counties.  If you see my chart **"ZCTA's by State, along with urbanicity and suppression percentages"** (especially Rural Suppression % and Urban Suppression %), you can see even just at a glance that in many states a greater percentage of rural zip codes are suppressed than urban zip codes.

2. **Check your comparisons.** Are the groups or quantities you compare truly comparable — same definitions, timeframe, and population? Name one way your comparison could be unfair, and how you guarded against it.

    Comparing daycare quality scores (mean_overall_stars) by urbanicity may not be fair based on the blind spot above: many rural zip codes have their data suppressed, so we know that our rural data is less complete than our urban data.  To mitigate this, I've used bootstrap to calculate a 95% confidence interval for urban & rural mean_overall_stars, so we can consider the intervals in addition to the mean stars rating.  See my chart **Bootstrap intervals by state: urban vs rural overall mean stars**  Bootstrap cannot magically supply the suppressed rural data, but it can calculate an interval based on variability in the original data.

3. **Interrogate a too-good (or too-bad) result.** Is any finding suspiciously clean, large, or convenient for your hypothesis? Explain why it's real and not an artifact of cleaning, selection, or coincidence.

    My primary interest was in comparing Minnesota and Nevada (states where I've lived for 15 years or more).  But looking at the scores, the state of Tennessee is an outlier - amazing mean stars across urban (4.96 out of 5) AND rural (4.97 out of 5).  I don't see any other state with such high scores across both urbanicities.  To support this being real data and not an artifact of cleaning or selection, I looked at suppression by urbanicity (see my chart **ZCTA's by State, along with urbanicity and suppression percentages**) for Tennessee and I see suppression percents similar to other states (39% rural suppression, 9% urban suppression).  I also see counts similar to other states for number of counties (95), count of zcta's (473) and count of daycare providers (8,033) - so, based on these percentages and counts being similar to other states, I don't see any immediate red flags to suggest that Tennessee's data has been skewed in some way that is different from the rest of the USA.  I think Tennessee might actually have a lot of amazing daycare providers.

4. **Sanity-check the magnitude.** Do your key numbers survive a back-of-the-envelope (Fermi) plausibility check? State one result in real-world terms and confirm the order of magnitude makes sense.

    *Count of daycare providers in Tennessee from the dataset*: 8,033

    *Real-world number: Population of Tennessee (2025 Census)*: 7.3 million
    *Real-world number: Children under age 5 in Tennessee (Us Census Bureau's 2025 American Community Survey DP05)*: 410,000
        Link to survey URL: https://data.census.gov/table/ACSDP1Y2025.DP05?g=040XX00US47

[410,000 little children] divided by [8,000 daycare providers] = **51 kids per provider** (larger daycares might be able to handle this number of children, but many smaller providers such as in-home daycares exist.  8,033 is probably too few daycare providers to serve the whole state, but this may be explainable or understandable if not every single daycare center is tracked by Childery.)


5. **Name your confirmation bias.** What did you want to find, and where might that desire have shaped a choice — which test, which subset, which framing? What evidence would have changed your mind?

    I wanted to find that Urban Minnesota (where I've now lived for 15 years) has higher daycare quality scores than Rural Nevada (where I grew up).  To mitigate this bias, I decided to compare zip code daycare rating scores by urbanicity to review actual data including differences in each states' mean overall scores.  I did find evidence that changed my mind: using a permutation test to shuffle urbanicity labels, I did find a low enough p-value to suggest statistical significance, but looking at the chart and using my own subjective judgment, I don't feel there's really a strong enough difference that would make me think of rural and urban star scores as meaningfully different.

## 5. Methods

Summarize how you analyzed the data:

* The test statistic for your permutation test: difference in mean overall scores by zip code (urban minus rural)
* How you simulated or resampled under the null hypothesis: shuffled urbanicity labels (urban minus rural) and then recalculated 10,000 times
* The metric(s) for which you created bootstrap confidence intervals: median & mean overall stars by state+urbanicity (urban or rural)
* Why the CLT does not apply to at least one metric: CLT does not apply to median overall stars by state+urbanicity, because CLT is used for means, not for median.

## 6. Results

Present your main findings:

* Key summary statistics and visualizations

Test statistic: mean of ZCTA overall star ratings for urban ZCTAs minus the mean for rural ZCTAs, across all states.

* Observed test statistic and p-value (if applicable)

Observed difference in mean overall scores (urban - rural): 0.107
Two-sided permutation p-value: 0.0001

* Bootstrap confidence intervals for relevant metrics

95% percentile intervals from 1,000 bootstrap resamples per group.

 	 	Rated ZCTAs	Missing ratings	Mean stars	95% CI lower	95% CI upper	95% CI width
State	Urbanicity	 	 	 	 	 	 
MN	urban	99	12	3.98	3.89	4.06	0.18
MN  rural	301	275	4.39	4.36	4.43	0.07

NV	urban	57	5	4.01	3.94	4.08	0.14
NV  rural	23	26	3.91	3.78	4.04	0.26

## 7. Uncertainty Estimation

Discuss your resampling results:

* How many resamples you used: 1,000
* What the bootstrap or randomization distributions looked like: I used replacement (a key aspect of bootstrapping) to calculate a 95% confidence interval for mean_overall_scores by state and urbanicity.
* How you interpret the interval estimates: The interval estimates for mean_overall_scores by state and urbanicity were often as narrow as .17 or .25 on a 5-point scale.  Since those are smaller than half a point from a 5-point scale, I don't think those differences are wide enough to cause concern in interpretting our dataset.

## 8. Limitations

Briefly note any limitations in data, assumptions, or methods, including sources of bias or missing data.

Aside from suppressing results for zip codes with fewer than 5 providers, the mean_overall_scores data point (for daycares within the zip code) relies in some states on government reporting that does not exist uniformly in other states: Childery warns of this on their website: "Process ratings draw from voluntary state quality programs, national accreditation, and federal Head Start classroom observation. Only about a third of US daycares have any of these signals; the rest are rated on Structural alone, and that Structural Rating becomes the Overall." (source: Childery Methodology FAQ: What might a daycare have only one of the two component ratings?)

## 9. References

List all datasets, tools, libraries, or papers you cited.

Main Childery Dataset link: https://childery.com/data
Childery Methodology FAQ: https://childery.com/methodology#faq
Link to US Census Bureau Ameerican Community Survey DP05: https://data.census.gov/table/ACSDP1Y2025.DP05?g=040XX00US47

