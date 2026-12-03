---
layout: post
title: Reading the IIT ROVER X4 from its wheels up
description: Two CAD views from my mechatronic prototyping course at IIT Sfax show how the drive, frame and electronics fit together.
date: "2026-12-03"
author: Dr.-Ing. Ferdaous Masmoudi
lang: en
edition_root: /blog/2026/iit-rover-x4-design/
edition_date: 3 December 2026
permalink: /blog/2026/iit-rover-x4-design/
thumbnail: /assets/img/teaching/rover-assembly.webp
image_alt: Assembled CAD view of the four-wheel-drive IIT ROVER X4 teaching platform.
image_caption: The assembled rover from revision R06 of the IIT ROVER X4 prototyping dossier.
image_width: 870
image_height: 618
related_posts: false
categories:
  - teaching
tags:
  - mechatronics
  - design
---

Where should four geared motors sit on a mobile robot? A top view helps set the distance between wheels, but leaves another question open. Can those motors, the battery and the controller all be mounted and reached? I use IIT ROVER X4 in my mechatronic prototyping course at IIT Sfax to connect these two design questions.

{% include blog-archive-figure.liquid %}

## Start at the wheels

Wheelbase is the distance between the front and rear axles. Track width is the distance between the left and right wheel centres on an axle. In the rover drawings, each wheel connects to a geared motor through a coupling. Following that chain inward leads to the motor bracket and then to the lower chassis plate. Changing the wheel position therefore gives the designer a reason to check the mounting points as well.

## Take the assembly apart on paper

The exploded drawing separates the chassis plates, battery cradle, electronics tray and body panels. One way to read it is to pick the battery and ask which parts must move before it can come out. Repeating the exercise for a motor turns a list of parts into practical questions about access and assembly order.

<figure class="article-illustration rover-detail">
  <img src="{{ '/assets/img/teaching/rover-exploded.webp' | relative_url }}" width="688" height="753" alt="Exploded CAD view showing the wheels, motor mounts, lower plate, battery cradle and upper parts of the rover." loading="lazy" decoding="async">
  <figcaption>The same rover separated into assemblies in drawing RX4-10. The callouts identify parts in the design dossier.</figcaption>
</figure>

These drawings document the design stage. Driving performance and service access are questions for a physical prototype to test.

[Mechatronic prototyping at IIT Sfax](/teaching/#rover-x4)
