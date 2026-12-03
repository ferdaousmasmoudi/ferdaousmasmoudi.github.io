---
layout: post
title: What a discharge test reveals about a solar battery
description: A photograph from my doctoral thesis shows how we compared a manufacturer’s discharge curve with measurements from a lead-acid battery on the bench.
date: "2026-12-03"
author: Dr.-Ing. Ferdaous Masmoudi
lang: en
edition_root: /blog/2026/battery-discharge-bench/
edition_date: 3 December 2026
permalink: /blog/2026/battery-discharge-bench/
thumbnail: /assets/img/blog/archive-notes/battery-discharge.webp
image_alt: A laptop, battery and illuminated load on the experimental discharge bench.
image_caption: Photograph from my doctoral thesis. The discharge bench for the Power Kingdom PS7-12 battery, Chapter IV, Figure IV.8(b), printed page 124.
image_width: 1240
image_height: 697
related_posts: false
categories:
  - energy-systems
tags:
  - batteries
  - photovoltaics
  - modelling
---

The lit lamp in the photograph is part of the load. Beside it, a computer records what happens as the battery discharges. This modest bench answered a question I faced when modelling a stand-alone photovoltaic system. How much does the choice of data change the battery behaviour predicted by the model?

{% include blog-archive-figure.liquid %}

## Two ways to identify the same model

The first route begins with the discharge curve in the manufacturer's datasheet. Selected points on that curve give an initial set of parameters. For the second route, we used a Power Kingdom PS7-12 lead-acid battery, initially charged, and recorded current and terminal voltage as it supplied a load representative of the photovoltaic application. We then adjusted the parameters to fit the measured curve. The model structure stayed the same, which made the effect of the identification data easier to see.

## Read the end of the curve

Figure IV.10 overlays the measured discharge with both simulated curves. For this battery and this test, fitting the experimental record brought the prediction closer to the measurement over a wider operating range. The discrepancy near deep discharge is worth looking at closely. It marks a part of the cycle in which even the adjusted model struggled to reproduce the bench behaviour.

When reading a battery-model result, I look for the applied load, the portion of the discharge used for fitting, and the region in which the error grows. Here, the photograph explains how the data were collected. The overlay on the following page shows where that data-informed model can be trusted.

## Sources

- [Doctoral thesis in French, Chapter IV](https://ferdaousmasmoudi.github.io/assets/pdf/These_Ferdaous_Overleaf_FR_2026.pdf#page=146)
