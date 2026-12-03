---
layout: post
title: Measuring temperature with FreshTech, from Python to Raspberry Pi
description: A temperature average in Python leads to a DHT11 on Arduino, then to programming a Raspberry Pi over SSH from the command line.
date: "2026-12-03"
author: Dr.-Ing. Ferdaous Masmoudi
lang: en
edition_root: /blog/2026/dht11-temperature-log/
edition_date: 3 December 2026
permalink: /blog/2026/dht11-temperature-log/
thumbnail: /assets/img/teaching/freshtech-systems.webp
image_alt: Two setups for a DHT11 sensor. An Arduino sends data over USB to Python on a computer. A Raspberry Pi reads the sensor and is accessed through an SSH terminal.
image_caption: The Arduino sends readings to the computer over USB. In the Raspberry Pi setup, Python runs on the Pi and the student works in its terminal over SSH.
image_width: 1000
image_height: 480
related_posts: false
categories:
  - teaching
tags:
  - instrumentation
  - data-acquisition
  - python
---

In FreshTech, my first-year mechatronics students at IIT Sfax follow a temperature reading from a few lines of Python on their computer to a sensor they can access remotely.

## Start with a few lines of Python

Students enter values themselves before connecting any hardware. With these three example temperatures, the script prints an average of 20.0 °C.

```python
temperatures = [19.5, 20.0, 20.5]
average = sum(temperatures) / len(temperatures)
print(f"{average:.1f} °C")
```

## Read a DHT11 with an Arduino

Students program an Arduino board to read the DHT11. Once the sensor and serial port have been initialized, the sketch sends valid temperatures over USB. A Python program on the computer can now read those values from the serial port.

```cpp
float temperature = dht.readTemperature();
if (!isnan(temperature)) {
  Serial.println(temperature, 1);
}
```

{% include blog-archive-figure.liquid %}

## Program the Raspberry Pi over SSH

The DHT11 now connects directly to the Raspberry Pi. Students open an SSH session from their computer and use the Pi’s command line to write and run Python. If they save their acquisition program as `mesure.py`, they can start it in the remote terminal with the command below. The script reads the sensor on the Pi and records the measurements.

```bash
python3 mesure.py
```

[FreshTech in the IIT teaching programme](/teaching/#freshtech)

## Technical references

- [Reading a DHT sensor with Arduino](https://learn.adafruit.com/dht/using-a-dhtxx-sensor-with-arduino)
- [Raspberry Pi remote access over SSH](https://www.raspberrypi.com/documentation/computers/remote-access.html#ssh)
