---
layout: post
title: Can a water tank hold its level when the outlet flow changes?
description: An ENET’Com mini-project turns a tank, a pump and a level sensor into a first control problem in Simulink.
date: "2026-12-03"
author: Dr.-Ing. Ferdaous Masmoudi
lang: en
edition_root: /blog/2026/water-tank-control-project/
edition_date: 3 December 2026
permalink: /blog/2026/water-tank-control-project/
thumbnail: /assets/img/teaching/tank-control.webp
image_alt: Concept drawing of a tank fed by a pump, with a level sensor and a controller.
image_caption: Functional sketch from the water-level project in my ENET’Com teaching catalogue.
image_width: 1200
image_height: 441
related_posts: false
categories:
  - teaching
tags:
  - control
  - simulation
---

A tank is holding the requested amount of water. Then someone opens an outlet further. The setpoint has stayed the same, but the water level begins to fall. I use this example in the control mini-projects I supervise at ENET’Com because it gives first-year students a concrete way to distinguish a command from a disturbance.

{% include blog-archive-figure.liquid %}

## Give the model something to predict

The model starts with a balance. The difference between inflow and outflow determines how quickly the level changes for a tank of a given cross-section. The project brief proposes two target levels, 12 and 20 centimetres. Before closing the loop in Simulink, students can predict what the tank will do at a fixed pump command, then compare the prediction with the simulated trace.

## Read the curve after the disturbance

The brief asks teams to compare on–off control with hysteresis against a proportional–integral controller. One proposed test increases outlet flow by 20% while holding the setpoint fixed. The resulting plot gives three questions a precise meaning. How far does the level depart from its target? How long does it take to return to the specified band? Does the pump reach its limit on the way back?

The two levels and the flow change are test conditions in the teaching brief. The exercise leaves students to establish the response of their own model and explain it.

[Control mini-projects at ENET’Com](/teaching/#mini-projets)
