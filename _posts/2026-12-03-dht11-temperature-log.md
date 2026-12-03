---
layout: post
title: What should a temperature chart show when a reading goes missing?
description: A DHT11, an Arduino and a short Python log make a useful exercise in reading time as carefully as temperature.
date: "2026-12-03"
author: Dr.-Ing. Ferdaous Masmoudi
lang: en
edition_root: /blog/2026/dht11-temperature-log/
edition_date: 3 December 2026
permalink: /blog/2026/dht11-temperature-log/
thumbnail: /assets/img/blog/archive-notes/temperature-log.webp
image_alt: Five illustrative temperature readings plotted at zero, two, four, eight and ten seconds, with a gap at six seconds.
image_caption: Teaching figure generated from five invented readings. The shaded band marks the expected instant at six seconds, when no value is available.
image_width: 1392
image_height: 725
related_posts: false
categories:
  - teaching
tags:
  - instrumentation
  - data-acquisition
  - python
---

In a first-year mechatronics exercise I prepared at IIT, an Arduino sends temperature readings from a DHT11 to a Python program. The sensor measures the air in the classroom. A cold room supplies the teaching scenario. What should the chart show if a reading never arrives? I ask this before introducing any alarm threshold.

{% include blog-archive-figure.liquid %}

## Try reading the horizontal axis

In the illustrated example, a reading is expected every two seconds. Values arrive at 0, 2, 4, 8 and 10 seconds. Plotting them at five equally spaced positions makes the interval between the third and fourth readings look just like the others. Recording elapsed time for each accepted value reveals the four-second gap. The figure leaves a break there. We have two neighbours, 25 °C and 26 °C, and no observation at six seconds.

## Let the file answer the question

In the lab, an early check is to see a numeric temperature arrive in the Arduino serial monitor. Python can then read the serial stream line by line, with a timeout. For each usable value, the program stores the time and temperature in a CSV file. An empty line or invalid value can be skipped without introducing a spurious zero into the record.

A short exercise for the reader is to plot the five points twice, once against sample number and once against elapsed seconds. Both plots contain exactly the same temperatures. Only the second lets a reader see how long the instrument went between those two observations.

## Sources

- [Adafruit guide to testing a DHT sensor with Arduino](https://learn.adafruit.com/dht/using-a-dhtxx-sensor-with-arduino)
- [pySerial documentation on reading lines and timeouts](https://pyserial.readthedocs.io/en/latest/shortintro.html)
