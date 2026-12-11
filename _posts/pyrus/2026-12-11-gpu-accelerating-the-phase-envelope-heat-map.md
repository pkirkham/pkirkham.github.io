---
layout: article
title: Putting the Phase Envelope Heat Map on the GPU
modified:
categories: pyrus
excerpt: Rewriting the flash of a PVT phase envelope heat map in OpenCL, and running it on a graphics card from Java through JogAmp.
tags: [pvt, phase_envelope, gpu, opencl, jogamp, pyrus_suite]
image:
  feature: feature-gpu-accelerating-the-phase-envelope-heat-map-1024x256.jpg
  teaser: teaser-gpu-accelerating-the-phase-envelope-heat-map-400x250.jpg
  linkedin: /Pyrus/pvt-fluid-properties-tool/pvt-fluid-properties-tool-figure3.png
  thumb:
comments: false
mathjax: false
---

I've longed to do more with my GPU for many years. When younger, getting a good GPU to drive better computer graphics was the objective, and as I got older, the attraction of the GPU's parallel computational capabilities was tempting. But writing the kernel used to be the barrier. That barrier has now evaporated, and so I have put the generation of the phase envelope heat map in Pyrus's PVT tool onto the graphics card. It used to take 620 milliseconds on my desktop, with a relatively powerful Ryzen 9 5950X sporting 32 threads (16 cores), on a deliberately coarse 150 &times; 150 map. It now takes 192 milliseconds, and the map is 500 &times; 500 rather than 150 &times; 150. This delivers better looking results in less time. Win-win.

The difference is that the flash of the fluid is no longer running on the processor. It runs on the GPU, in OpenCL, called from Java through the JogAmp library. This is the first time I have used the GPU in Pyrus for actual computation rather than for drawing. That is not to say I've neglected the GPU with Pyrus. Far from it. Where once I hand wrote OpenGL (Open Graphics Language) shader code, I've since moved on an embraced the Visualisation Toolkit (VTK) for 3D rendering. Everything so far has been VTK and the fragment shaders that colour surfaces, which is a very different kind of problem: there the GPU draws what the processor already worked out. Here the GPU does the arithmetic, and unlike VTK which provides a convenient abstraction layer on top of OpenGL so you don't have to write the low-level code, I've not come across a similar approach for OpenCL (Open Compute Language).

<figure>
	<a href="{{ site.url }}/images/Pyrus/pvt-fluid-properties-tool/pvt-tool-gpu-card.png" data-lightbox="image-1" data-title="The Radeon RX 9070 XT that now does the flashing.">
		<img src="{{ site.url }}/images/Pyrus/pvt-fluid-properties-tool/pvt-tool-gpu-card.png" alt="The Radeon RX 9070 XT that now does the flashing."/>
	</a>
	<figcaption><strong>Figure 1: The Radeon RX 9070 XT that now does the flashing.</strong></figcaption>
</figure>

In Figure 1 the new RX 9070 XT can be seen in my desktop machine. By the time you are running custom water cooling loops (dual 280 and 120 radiators) you can see that it gets to be a tight squeeze. Maximum space efficiency! It's also the first time I'm back 100% on Team Red since I built my first computer back in 1999. NVIDIA may be the darling of the stock market, but never count out AMD.

## Why a Heat Map Is the Obvious Thing to Put on a GPU

It is tempting to reach for the GPU whenever an application feels slow, and usually that temptation is misplaced. A single flash of a mixture is a few thousand multiply-adds per iteration of the successive substitution, and a GPU launch costs somewhere between ten and fifty microseconds. You would spend more time telling the card what to do than doing it. A single flash is not a GPU problem.

A heat map is a completely different proposition. It is not one flash, it is a quarter of a million of them, one per cell, and every one of them is independent: the temperature and pressure of each cell are known before the sweep starts, and no cell needs to know anything about any other cell. There is no sharing, no ordering, no reduction. It is the textbook case of work that a GPU is built for.

There is a second reason, and it is the one that decided it. Pyrus is a single-developer application, and the heat map was already using every core of my Ryzen 9 on all its thirty-two threads. That's fine for me, but a user on an average laptop is probably going to struggle. On a machine with four cores the same map would have been eight times slower. A GPU is a way of getting more arithmetic without asking the user to have more processor, and many laptops these days have some form of graphics acceleration.

## The Barrier Has Evaporated

I would love to say that I became an excellent C programmer overnight, but in truth I did not write the OpenCL kernel. And rather than finding a library that would make it easier to write GPU programs, I simply used a large language model to help translate the existing CPU code onto the GPU. The kernel is the part that does the actual work: it takes each cell's temperature and pressure, runs the successive substitution with the Wilson K-values, does the Rachford-Rice solve, falls back to the Michelsen stability trials when that finds no split, picks the root of least Gibbs energy, and works out the vapour fraction and the two densities. It is about six hundred lines of C, and almost every line of it is a piece of fluid thermodynamics that has to be exactly right or the map is wrong.

Until recently that was the barrier. Writing a correct GPU kernel for a piece of numerical physics meant holding the equations in your head, learning a second language (OpenCL is C, but a C with a mental model of SIMD execution that is not the same as the C you write for a processor), and debugging in a place where the tools are much thinner than the ones you have for ordinary code. For a single developer with a real job to do, that was a hard sell, however tempting the prize.

That barrier has evaporated. Not the physics, which I still own, but the translation into a parallel kernel. A language model will write the OpenCL for you, and, more usefully, will read the OpenCL and tell you why it disagrees with the Java in the fourth decimal place. The debugging loop that used to need a compiler, a driver and a debugger now needs a compiler and a language model. The work that remains is the work that actually needs a person: deciding what the kernel should compute, and checking that it computes the right thing.

I should be clear about what this means. It does not mean the physics got easier, and it does not mean the kernel is correct because a model produced it. Every version of this kernel had a bug, and the bug was usually in the interaction between the physics and the parallel execution: cells whose splits every start missed, cells whose phase name was wrong, cells where the arithmetic ran out of precision. The model got me to those bugs faster. It did not get me past them.

## Calling OpenCL From Java

The access was the easy part, which surprised me. I expected this to be the difficult bit: OpenCL from a Java application that has to run on a user's machine, with no native libraries to install and no build step for the user to get wrong.

JogAmp does it. JOCL is the OpenCL binding that ships inside the JogAmp fat jar, and it finds the card, builds the context and compiles the kernel with no extra packaging at all. Best of all, since I'm using JOGL for my VTK rendering, I already import this library into Pyrus. It's literally no extra weight to the application and was just one more module dependency and about three hundred lines of Java. The kernel itself is a resource file next to the class that uses it.

The application side has three jobs. It searches the OpenCL platforms once, on first use, and keeps the answer, preferring a graphics processor and then the device with the most compute units; every failure along the way is caught and logged once and leaves the application with no device. It builds the equation of state's parameters once per temperature column on the processor, in parallel, and uploads them flat, because they depend on temperature and need not be rebuilt per cell. And it reads four numbers a cell back: the vapour fraction, the vapour density, the liquid density, and a route that says how the cell was settled.

Two decisions are worth picking out. The heat map runs in single precision, also referred to as 32-bit floating point arithmetic or FP32. On the card I measured, double precision (FP64) was seven to fourteen times slower and gained nothing that a colour map could show. And the processor path stays: it is the default and the fallback, the GPU path sits beside it rather than instead of it, and there is a system property that keeps everything on the processor for testing.

## Getting the Answer Right

The first version of the kernel was fast and wrong, and the interesting part is how wrong. Looking at the map, there was a smattering of visible speckles, comprising single-phase cells inside the envelope, and there were also two-phase cells leaking out of the envelope near the critical point.

Both artefacts came from the same place: cells where the substitution found no split at all. In the Java, the flash tries several starts and Newton's method and finds a split with a vapour fraction near 0.43. In the kernel, the substitution fell to the trivial solution and the stability trials missed. The leak was the opposite: the substitution settled on a split so close to trivial that the Java rejects it, but the kernel kept.

Three layers fixed it. The kernel now uses more stability starts, the ones that apply, and keeps a split only if it lowers the Gibbs energy of the feed treated as one phase, which rejects the near-trivial ones. A second kernel then seeds cells that found no split from the converged K-values of their neighbours, pass by pass until nothing changes, which finds the splits that every start missed. And every cell next to a change of phase class is flashed again on the processor, round by round, until a round finds none. That last layer is the expensive one, because the boundary cells are the hardest flashes there are, but it is also the safety net: every boundary cell in the final map is the processor's own answer.

The envelope is used as a mask on top of all this. Each column of the map has the lowest and highest pressure of the phase envelope at its temperature, and a cell outside them is written as the feed in one phase without a flash at all. That removes the region where the near-critical-point leaks were happening in the first place.

Single precision is what makes the card fast, and it is where the kernel has to be careful. Single precision uses 32-bit floating point numbers (FP32) rather than 64-bit double precision floating point numbers, meaning that fewer decimal places can be stored by a particular value. Two problems came up. On the cold, low-pressure corner of one fluid the smallest Wilson log K-value is -182, because of a heavy pseudo-component with a critical temperature of 1,067 K; single precision's exponential gives zero below about -87, so the K-value became zero, its vapour mole fraction became zero, and the Gibbs energy of the split became not a number, and the whole split was lost. The fix is to keep the K-values in logarithms, floored so that the exponential can never underflow. And near the critical point, log K is a difference of fugacity terms with noise of about 1.0e-06 in single precision, so the substitution "converged" on a split that was wrong; the kernel now accelerates the substitution and uses a much tighter convergence tolerance. The same near-critical window went from 58,311 of 250,000 cells differing visibly from the processor to 1,099, none of them in the wrong phase class.

## What the Numbers Look Like

<figure>
	<a href="{{ site.url }}/images/Pyrus/pvt-fluid-properties-tool/pvt-fluid-properties-tool-figure3.png" data-lightbox="image-2" data-title="The CPU heat map at 150 by 150 cells against the GPU heat map at 500 by 500 cells.">
		<img src="{{ site.url }}/images/Pyrus/pvt-fluid-properties-tool/pvt-fluid-properties-tool-figure3.png" alt="The CPU heat map at 150 by 150 cells against the GPU heat map at 500 by 500 cells."/>
	</a>
	<figcaption><strong>Figure 2: The CPU heat map at 150 by 150 cells against the GPU heat map at 500 by 500 cells.</strong></figcaption>
</figure>

Figure 2 is the comparison that matters to me. On the left is the old map, on the right the new one, at more than eleven times the resolution. The envelope and the phase boundary are visibly smoother and better defined on the right, and the staircase along the top right of the left-hand image is gone. Even though the GPU calculations were carried out with FP32 arithmetic (with fallback to FP64 on CPU where they struggled), you'd be hard pressed to pick out any visual errors in the colours that are shown.

The per-flash figure is the one that explains why this was worth doing. On the processor, the average flash over the heatmap takes about 30 microseconds. On the card it takes about 0.8. That is not a constant factor of speed-up, it is a change in what the work costs, and it is why the map can be finer rather than just faster: going from 22,500 cells to 250,000 costs the card only about 124 milliseconds more (increase from 68 ms to 192 ms) -- this is not a linear increase in time.

I would not claim the GPU path is uniformly faster in use. The processor re-flash of the edges grows with the side of the grid rather than its area, so it eats more and more of the saving as the grid gets finer, and at 500 &times; 500 it is most of the 192 milliseconds. On the fluids I have measured, the whole path is between seven and twenty-one times the CPU sweep at that size.

## Checking the Answer

The point of all this speed is that the map has to be the same map. Two checks are worth naming.

The first is cell by cell against the processor, on the same grid, over a range of fluids and both equations of state. On the final build, with 500 &times; 500 cells over 26 fluids, no cell was in the wrong phase class on any fluid, and at most 51 cells per fluid differed visibly. Those cells were all near the envelope, where single precision cannot settle whether a cell is just inside or just outside the boundary.

The second is the case that should worry anyone reading this. On one fluid, in the Peng-Robinson form, the device and the processor disagree about a lens of several thousand cells under the bubble line. The processor says one liquid; the card finds a split with a vapour fraction of 0.18. Checking against the fluid's own bubble point at that temperature, the card is right and the processor is wrong: the processor's flash is missing a split hundreds of psi below the bubble point. The edge re-flash copies the processor's answer over the card's, so the map shows the wrong answer, but it shows the same wrong answer it always showed. That is a bug in the processor's flash, not in the kernel, and it is recorded as such.

There is one more honest limitation. The kernel is exact for the Peng-Robinson forms and it does not yet handle water or the aqueous phase, so fluids with water stay on the processor. The three-phase region is also handled on the processor. None of this is hidden: the application checks what it is about to do and takes the processor path when the kernel would not be exact.

## What I Have Learned

 1. **The barrier to writing a kernel has gone, and the barrier to trusting one has not.** The kernel here is about six hundred lines of thermodynamics in a language I do not use every day, and a language model wrote most of it. Every version was wrong until it was checked against the processor, cell by cell, and some versions were wrong in ways that were only visible in a picture.
 2. **The GPU is a good fit for a grid of independent calculations, and a bad fit for a single calculation.** The test is not whether the application is slow, it is whether the work can be cut into pieces that need to know nothing about each other.
 3. **Single precision is a design decision, not a shortcut.** It is the reason the card is fast, and it needs the underflow floor, the tighter convergence tolerance and the processor re-flash of the edges to make the answer match. Doing it in double precision would have been simpler and would have thrown away most of the gain.
 4. **The processor path is worth keeping.** It is the fallback for the machines with no card, the path for the fluids the kernel is not exact for, and the oracle that the kernel is checked against. We aren't going to be replacing CPUs with pur GPU-only machines any time soon, no matter what NVIDIA would like us to believe.
 5. **A faster map changes what the map is for.** At 150 &times; 150 I could see the blockiness of pixels at the phase boundary; at 500 &times; 500 I can see the smooth edge of the phase envelope instead and the transitions of vapour fractions become clearer. The speed was not the point. The resolution was.

This is my first attempt at using the graphics card for computation rather than for drawing, and the results have been encouraging enough that I expect to look for more of these. The next candidates are obvious: the same trick applies to any property map behind the envelope, and the boundary lines on the chart are still drawn on the processor. Whether those are worth moving is a question for later.

## References

 - Pedersen, K. S., Christensen, P. L., and Shaikh, J. A. 2024. _Phase Behavior of Petroleum Reservoir Fluids_, third edition. Boca Raton, Florida: CRC Press.
 - Peng, D.-Y. and Robinson, D. B. 1976. A New Two-Constant Equation of State. _Industrial & Engineering Chemistry Fundamentals_ **15** (1): 59-64. [https://doi.org/10.1021/i160057a011](https://doi.org/10.1021/i160057a011).
