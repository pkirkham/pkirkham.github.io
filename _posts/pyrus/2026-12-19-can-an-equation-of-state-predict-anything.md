---
layout: article
title: Can an Equation of State Predict Anything?
modified:
categories: pyrus
excerpt: Thirty reservoir fluids, their compositions and nothing else. How close does an untuned cubic equation of state get to the laboratory? The first post in a series on a predictive equation of state in Pyrus.
tags: [pvt, equation_of_state, eppr78, characterisation, predictive_eos, pyrus_suite]
image:
  feature: feature-can-an-equation-of-state-predict-anything-1024x256.jpg
  teaser: teaser-can-an-equation-of-state-predict-anything-400x250.jpg
  linkedin: teaser-can-an-equation-of-state-predict-anything-400x250.jpg
  thumb:
comments: false
mathjax: false
---

Understanding PVT is something of a roller-coaster ride. At the very start there is a naive view that everything can be modelled and understood. As you peel back the layers of the onion, it becomes apparent that over a century of research into the field still has not yielded a perfect exact solution to predict all fluid properties at any state of temperature and pressure. Indeed, for many reservoir engineers, they have resigned themselves to accept that an equation of state can't predict the behaviour of a reservoir fluid, at least not without tuning. And even despite this knowledge, it's not unusual to see arguments between the relative merits of Soave-Redlich-Kwong versus Peng-Robinson. Talk about missing the wood for the trees.

Reality is that if you feed a cubic equation of state a composition (typically measured in mol %), you will be able to generate a saturation phase envelope that may, or may not, be somewhere in the right postcode concerning a match to a laboratory measured saturation point for that fluid. But fear not, because once you have that laboratory data, you can tweak the parameters of your chosen equation of state (plenty to choose from) in order to match it to the laboratory report. All of which means why bother with the model to start with? Let's face it, there are many reservoir engineers who will reach for a fully compositional reservoir simulation -- because it's more complicated and must therefore be better right? -- without actually thinking whether the equation of state used in the simulator is accurately predicting the fluid behaviour.

I've been on a mission to educate myself more about cubic equations of state. Since you can't really learn unless you write your own, that has meant that I wrote an implementation for a cubic equation of state in Pyrus. Recently the advent of effective large language models and coding harnesses has meant that I've been able to leverage these tools to refine the code further and accelerate the capabilities and features that are included. More specifically I've been able to look, and test with data, whether a cubic equation of state can be considered predictive.

I took a range of different reservoir fluids I have laboratory data for, thirty of them, gave the cubic equation of state in Pyrus their compositions and nothing else, and compared the answers with the laboratory results. Here's the initial result before any explanation.

<figure>
	<a href="{{ site.url }}/images/Pyrus/predictive-eos/predictive-scorecard.svg" data-lightbox="image-1" data-title="Saturation pressure of 30 reservoir fluids predicted with one recipe and nothing tuned (filled markers), and after the standard three-stage tune (open circles). The bars show how far the untuned prediction moves when the plus fraction data are allowed to be a little wrong.">
		<img src="{{ site.url }}/images/Pyrus/predictive-eos/predictive-scorecard.svg" alt="Saturation pressure error of 30 reservoir fluids, untuned and tuned, against the laboratory."/>
	</a>
	<figcaption><strong>Figure 1: Saturation pressure of 30 reservoir fluids predicted with one recipe and nothing tuned (filled markers), and after the standard three-stage tune (open circles). The bars show how far the untuned prediction moves when the plus fraction data are allowed to be a little wrong.</strong></figcaption>
</figure>

Each row is one fluid. The filled marker is the untuned prediction of the bubble point (for the oils) or dew point (for the gas condensates), as a percentage error against the laboratory. The shaded band is ±5%. Of the thirty fluids, 23 land inside it and 29 are within 10%. The median error over all thirty is 2.1%.

That is certainly better than I expected when I started, and probably a lot better than might be expected by those familiar with the topic. Of course the devil is in the detail, and rather than just stating blindly that cubic equations can be made predictive, let's break down how I got to these answers.

## What "Predictive" Means Here

It is worth being precise, because "predictive" will mean different things to different people. For this series it means:

 - **In:** the measured composition as the laboratory reports it, plus a characterisation approach to determine molecular weight and specific gravity of the heavy end (the C7+). Nothing else about the fluid is used.
 - **Out:** any data that might conventionally be used to tune the equation of state including laboratory experiments such as saturation pressure, constant composition expansion, differential liberation, separator tests and swelling tests.
 - **Adjusted:** nothing. The same recipe for every fluid, with no parameter chosen for any one of them. Every single fluid uses the same approach.

There is one honest exception to "no parameter chosen", which is the reason the chart is split into three groups. This is an adjustment that was baked into the recipe to account for some non-physical behaviour observed with some of the correlations used for the C7+ characterisation.

## The Recipe for Predictive Equation of State

The details are for later posts. In outline, every fluid goes through the same steps:

1. **Composition.** Take the laboratory's weight percentages and convert them to mole percentages. Everything from C7 upwards becomes a single C7+ fraction. The weight percentages are the measurement, and are held from here on.
2. **C7+ molecular weight and specific gravity.** Where the report gives its own C7+ gravity, scale the carbon number gravities by one common factor until together they reproduce it. Then, for each carbon number, find the molecular weight that matches both its carbon number and its new gravity, letting the paraffin, naphthene and aromatic content move as needed. The heaviest "plus" cut keeps its molecular weight, as its carbon number is unknown. The C7+ molecular weight and the mole percentages follow.
3. **Split the C7+.** If the analysis reaches C20+, split by the measured carbon numbers, dividing the last one into three. Otherwise use a gamma distribution with seven pieces.
4. **Critical properties.** For each piece, take the boiling point from Søreide, and critical temperature and pressure from Kesler-Lee, with a smooth taper on the critical pressure of the heaviest pieces. The acentric factor follows.
5. **PNA.** Estimate each piece's paraffin, naphthene and aromatic content from its molecular weight and gravity, and turn that into groups. These groups are needed to use EPPR78, the enhanced predictive Peng-Robinson equation of state.
6. **Equation of state.** EPPR78 with Pedersen's volume shift. Nothing is fitted.

The interesting choice is the last one. EPPR78 is the Peng-Robinson equation with binary interaction parameters that come from a group contribution method rather than from a table someone fitted to data (Jaubert et al. 2010). The cubic is the same one everyone uses. The difference is in how the components are allowed to interact, and it turns out to be a large part of the story. Run the same thirty fluids with the same characterisation through plain Peng-Robinson and the median error is 17%. Alternatively if your preferred poison runs more to SRK, then the error is a modestly improved 15.6%. With EPPR78 it is 2.1%.

Getting the correct measured composition based on wt% and using a split for the C7+ component appears to be of secondary importance. If the laboratory mol% composition is used, together with a single C7+ component that is not split, then the median error with plain PR increases from 17% to 19.6%, SRK from 15.6% to 18.5%, and with EPPR78 it increases from 2.1% to 5.1%. This shows that getting an accurate composition and a good C7+ characterisation matters, but it would appear not to matter as much as the interaction parameters.

### The Taper, and Why the Chart Has Three Groups

Step 4 contains the one empirical choice in the recipe. Kesler-Lee, like most correlations for the critical properties of petroleum fractions, was fitted to fractions much lighter than the heaviest pieces of a black oil, so above about 300 g/mol it is extrapolating. 

As the pieces get heavier they also get denser, and in Kesler-Lee the rising density holds the critical pressure up, so it flattens out instead of continuing to fall. The heavy oils told us that was too high: untuned, they over-predicted their bubble points by up to 14%. The taper is a gentle reduction of the critical pressure above 350 g/mol, reaching 30% at 1,000 g/mol, which changes the extrapolation and leaves the correlation alone inside its range. The taper is determined using data from twelve oils: Negahban, two from Al-Ajmi and nine from Aoki.

<figure>
	<a href="{{ site.url }}/images/Pyrus/predictive-eos/kesler-lee-pc-taper.svg" data-lightbox="image-2" data-title="The critical pressure of the plus fraction pieces from Kesler-Lee, as published and with the default taper. Below 350 g/mol the pieces are untouched.">
		<img src="{{ site.url }}/images/Pyrus/predictive-eos/kesler-lee-pc-taper.svg" alt="Kesler-Lee critical pressure against molecular weight, with and without the taper."/>
	</a>
	<figcaption><strong>Figure 2: The critical pressure of the plus fraction pieces from Kesler-Lee, as published and with the default taper. Below 350 g/mol the pieces are untouched.</strong></figcaption>
</figure>

That makes those fluids in-sample. Their bubble points are shown at the bottom of Figure 1, in grey, and they must not be quoted as predictions. They are there because leaving them out would hide how the default was chosen.

The fair test is the other eighteen fluids, which had no part in choosing the taper:

| Fluids not used to choose the taper | Number | Median error | Within 5% | Within 10% |
| --- | ---: | ---: | ---: | ---: |
| Oils | 11 | 2.1% | 8 | 11 |
| Gas condensates | 7 | 2.5% | 4 | 6 |
| All | 18 | 2.2% | 12 | 17 |

These other fluids come from the published data of Coats and Smart (1986), Whitson and Brulé (2000), Kenyon and Behie (1987) and the Volve data set released by Equinor (2018), along with two gas condensates from Miami E-1 and Millrich-1, two wells drilled by Lodore Resources in onshore Louisiana when I was one of its executive directors.

### The Error Bars

A prediction to 2% sounds precise, but the inputs aren't. A laboratory C7+ specific gravity is good to perhaps ±0.01, and a C7+ molecular weight, which might be measured by freezing point depression (assuming it is even measured at all), to perhaps ±5%. The shape of the gamma split is a default, not a measurement.

So each fluid was predicted 400 times, with those three inputs drawn at random within those ranges, and the bar on each row is the 10th to 90th percentile of the answer. Two things come out of that.

First, the bars are wide: typically 6 to 8 percentage points. The uncertainty in the heavy end alone is enough to move a bubble point by several per cent either way. There is an inherent limitation in how accurate an equation of state model can predict a laboratory result, not because of the mathematics behind the model, but simply because of the uncertainty associated with the measured values that are provided to the model in the first place.

Second, the laboratory value falls inside the bar for 23 of the 30 fluids. A perfectly calibrated 80% range (P90 to P10) should in theory catch 24. That's pretty close. The ranges were set before the run and not adjusted afterwards. So for the majority of these fluids, the remaining error is about what you would expect from the plus fraction data alone, and there isn't much left for the model to be blamed for.

Notably the two fluids that the bars can't explain are Coats oil 3, which is 60% CO₂, and CSP3, the gas condensate of the Third SPE Comparative Solution Project, whose separator gas was made up in the laboratory from pure components. Both get their own discussion later in the series.

### What Tuning Then Does

The open circles in Figure 1 are each fluid after the standard three-stage tune in Pyrus: one multiplier on the critical pressure of the heavy end to match the saturation pressure, one on the CO₂ interaction parameters where there is a CO₂ swelling test, and one volume shift to a measured density. At most three numbers, but usually just two.

A tuned saturation pressure is a fitted number, so the open circles sitting on zero aren't a predictive result in themselves. What I think matters here is how little effort it took to get a match. For every fluid but one, the critical pressure multiplier was within 4% of unity. And tuning the saturation pressure improved the other measurements it was never shown, such as formation volume factors, solution gas-oil ratios etc. On the held-out fluids, the median error on relative volume below the saturation pressure went from 1.2% to 0.8%, on formation volume factor from 3.7% to 2.9%, and on solution gas-oil ratio from 4.7% to 3.8%. In other words the tuning, whilst exceptionally simple, does not just affect the match of one specific laboratory measurement. It improves the matches to all laboratory measurements across the board.

## How Is This Any Better Than Existing Workflows?

I don't expect to convince anyone that cubic equations of state can approach predictive capability through this post alone. There are many more expert researchers out that that have studied PVT in much more detail than I could ever hope to. On the other hand, it is refreshing to take a contrary view, and a little exciting when that view appears to yield some positive results.

Of course, like all good research, I'm merely standing on the shoulders of giants who have trodden before me.

Coats and Smart (1986) is the classic paper. They took twelve reservoir fluids, ran them through both Peng-Robinson and Zudkevitch-Joffe-Redlich-Kwong, and found that neither predicted the laboratory data adequately without regression, while both matched well with it. That paper did a great deal to establish regression as standard practice, and on the tools of the time the conclusion was right. 

These days the tuning of &Omega;<sub>ai</sub> and &Omega;<sub>bi</sub> is generally seen as a crude approach to the multi-variate regression, and different tuning parameters have emerged since Coats and Smart first proposed using a computer to regress an optimal solution in 1986. A modern regression tool can offer many different parameters and a button (I'm guilty of this very feature in Pyrus as an additional optimisation), and with multiple parameters you can probably match any laboratory report if there are no constraints applied. The result is a model that reproduces the report's results and nothing else, and has the potential to go wrong the moment it is asked to extrapolate outside the bounds of the regression to provide an answer to something the laboratory didn't measure, such as a gas injection scheme. For Pyrus, a model that starts close and needs three physically meaningful nudges is a very different thing from one that is forced onto the data. I should also note that the multi-variate regression optimisation offered as a fourth step is highly constrained.

## What I Should Be Honest About

There are three points that should be noted. These are caveats concerning the results obtained that arise from the fact that I don't have a massively large PVT dataset at my disposal, and of course I have used some of the data that I have available to guide the results. Whilst I've tried to be careful not to just force a fit to the limited data available (which would be worse than over-fitting a tuned EOS to laboratory results for a single fluid), a healthy scepticism is warranted.

**"No part in choosing the taper" is narrower than "never seen".** Pyrus was developed with many of these fluids in its tests, and Volve in particular has been looked at closely. Volve is a fluid I'm looking to demonstrate the modelling of using Pyrus in a future post, and it is imperative that it was not used to create any empirical relationship used in the Pyrus PVT recipe. No parameter was fitted to the held-out fluids, but it would be naive to pretend that thirty fluids I have been staring at for months are a blind test. Now that I've pretty much settled the recipe I'll hunt for some additional data that can be used to perform a true blind test.

**The condensates only came right late.** When the scorecard was first run, the median dew point error on the held-out condensates was over 10%. What fixed it was describing the heavy end from the measured carbon numbers where the laboratory resolves them, and that change was only developed while looking at those same fluids. Whilst the fixes applied had a physical basis and justification, I'd be lying if I didn't admit that I was looking for a way to improve the performance for this class of fluids.

**It's only thirty fluids.** That's enough to confidently say the approach appears to work far better than classic SRK or PR equations of state, but it's also a long way from a large enough number to be conclusive. It is also a reasonable test of EPPR78 as applied to complicated compositions. This matters because my understanding is that the binary interaction parameters for EPPR78 were put together mainly from binary fluids.

## References

 - Aoki, T., Furuta, T., Leekumjorn, S. et al. 2020. A New Technique for Common EoS Model Development for Multiple Reservoir Fluids with Gas Injection. Paper presented at the Abu Dhabi International Petroleum Exhibition & Conference, Abu Dhabi, UAE, 9–12 November. SPE-202923-MS. [https://doi.org/10.2118/202923-MS](https://doi.org/10.2118/202923-MS).
 - Al-Ajmi, M. F., Tybjerg, P., Rasmussen, C. P. et al. 2011. EOS Modeling for Two Major Kuwaiti Oil Reservoirs. Paper presented at the SPE Middle East Oil and Gas Show and Conference, Manama, Bahrain, 25–28 September. SPE-141241-MS. [https://doi.org/10.2118/141241-MS](https://doi.org/10.2118/141241-MS).
 - Coats, K. H. and Smart, G. T. 1986. Application of a Regression-Based EOS PVT Program to Laboratory Data. _SPE Res Eng_ **1** (3): 277-299. SPE-11197-PA. [https://doi.org/10.2118/11197-PA](https://doi.org/10.2118/11197-PA).
 - Equinor. 2018. Disclosing all Volve data. [https://www.equinor.com/news/archive/14jun2018-disclosing-volve-data](https://www.equinor.com/news/archive/14jun2018-disclosing-volve-data).
 - Jaubert, J.-N., Privat, R., and Mutelet, F. 2010. Predicting the Phase Equilibria of Synthetic Petroleum Fluids with the PPR78 Approach. _AIChE J_ **56** (12): 3225-3235. [https://doi.org/10.1002/aic.12232](https://doi.org/10.1002/aic.12232).
 - Kenyon, D. E. and Behie, G. A. 1987. Third SPE Comparative Solution Project: Gas Cycling of Retrograde Condensate Reservoirs. _J Pet Technol_ **39** (8): 981-997. SPE-12278-PA. [https://doi.org/10.2118/12278-PA](https://doi.org/10.2118/12278-PA).
 - Negahban, S., Pedersen, K. S., Baisoni, M. A. et al. 2010. An EoS Model for a Middle East Reservoir Fluid with an Extensive EOR PVT Data Material. Paper presented at the Abu Dhabi International Petroleum Exhibition & Conference, Abu Dhabi, UAE, 1–4 November. SPE-136530-MS. [https://doi.org/10.2118/136530-MS](https://doi.org/10.2118/136530-MS).
 - Whitson, C. H. and Brulé, M. R. 2000. _Phase Behavior_, Vol. 20. Richardson, Texas: Monograph Series, Society of Petroleum Engineers. [https://doi.org/10.2118/9781555630874](https://doi.org/10.2118/9781555630874).