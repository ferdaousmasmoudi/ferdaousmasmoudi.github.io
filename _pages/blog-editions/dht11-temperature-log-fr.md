---
layout: post
title: FreshTech, d’un premier script Python au capteur accessible à distance
description: Calculer une moyenne en Python, lire un DHT11 avec Arduino, puis programmer un Raspberry Pi en ligne de commande via SSH.
date: "2026-12-03"
author: Dr.-Ing. Ferdaous Masmoudi
lang: fr
edition_root: /blog/2026/dht11-temperature-log/
edition_date: 3 décembre 2026
permalink: /blog/2026/dht11-temperature-log/fr/
thumbnail: /assets/img/teaching/freshtech-systems.webp
image_alt: Deux montages pour le DHT11. L’Arduino envoie les mesures par USB à Python sur un ordinateur. Le Raspberry Pi lit le capteur et se pilote depuis un terminal SSH.
image_caption: L’Arduino transmet les mesures à l’ordinateur par USB. Avec le Raspberry Pi, Python s’exécute sur le Pi et l’étudiant travaille dans son terminal via SSH.
image_width: 1000
image_height: 480
related_posts: false
---

Avec FreshTech, mes étudiants de première année en mécatronique à l’IIT de Sfax suivent une mesure de température depuis quelques lignes de Python sur leur ordinateur jusqu’à un capteur qu’ils peuvent interroger à distance.

## Commencer par quelques lignes de Python

Avant de brancher une carte, les étudiants saisissent eux-mêmes les valeurs. Avec les trois températures de cet exemple, le programme affiche une moyenne de 20,0 °C.

```python
temperatures = [19.5, 20.0, 20.5]
average = sum(temperatures) / len(temperatures)
print(f"{average:.1f} °C")
```

## Lire un DHT11 avec Arduino

Les étudiants programment une carte Arduino pour lire le DHT11. Après l’initialisation du capteur et du port série, le programme embarqué transmet les températures valides par USB. Sur l’ordinateur, un programme Python peut alors les lire sur le port série.

```cpp
float temperature = dht.readTemperature();
if (!isnan(temperature)) {
  Serial.println(temperature, 1);
}
```

{% include blog-archive-figure.liquid %}

## Programmer le Raspberry Pi via SSH

Le DHT11 est désormais raccordé directement au Raspberry Pi. Depuis leur ordinateur, les étudiants ouvrent une session SSH et utilisent le terminal du Pi pour écrire et exécuter leurs programmes Python. Si le programme d’acquisition est enregistré sous le nom `mesure.py`, la commande ci-dessous le lance dans le terminal distant. C’est le Pi qui lit le capteur et enregistre les mesures.

```bash
python3 mesure.py
```

[FreshTech dans mes enseignements à l’IIT](/teaching/fr/#freshtech)

## Références techniques

- [Lire un capteur DHT avec Arduino](https://learn.adafruit.com/dht/using-a-dhtxx-sensor-with-arduino)
- [Accéder au Raspberry Pi par SSH](https://www.raspberrypi.com/documentation/computers/remote-access.html#ssh)
