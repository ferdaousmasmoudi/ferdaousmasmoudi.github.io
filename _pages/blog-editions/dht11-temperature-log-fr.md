---
layout: post
title: Que tracer lorsqu’une mesure de température manque ?
description: Un DHT11, une carte Arduino et quelques lignes de journal Python permettent de lire le temps aussi attentivement que la température.
date: "2026-12-03"
author: Dr.-Ing. Ferdaous Masmoudi
lang: fr
edition_root: /blog/2026/dht11-temperature-log/
edition_date: 3 décembre 2026
permalink: /blog/2026/dht11-temperature-log/fr/
thumbnail: /assets/img/blog/archive-notes/temperature-log.webp
image_alt: Cinq températures illustratives relevées à zéro, deux, quatre, huit et dix secondes, avec une interruption à six secondes.
image_caption: Figure pédagogique générée à partir de cinq valeurs fictives. La bande colorée marque l’instant attendu à six secondes, pour lequel aucune mesure n’est disponible.
image_width: 1392
image_height: 725
related_posts: false
---

Dans un TP que j’ai préparé pour la première année de mécatronique à l’IIT, une carte Arduino transmet à Python les températures d’un DHT11. Le capteur mesure l’air de la salle. La chambre froide sert de scénario pédagogique. Avant même de régler le seuil d’alerte, une question mérite d’être posée. Que doit montrer la courbe lorsqu’une mesure manque ?

{% include blog-archive-figure.liquid %}

## Lire l’axe du temps

Dans l’exemple illustré, une valeur est attendue toutes les deux secondes. Cinq relevés arrivent aux instants 0, 2, 4, 8 et 10 secondes. En les espaçant régulièrement d’après leur numéro, on donne à l’intervalle entre le troisième et le quatrième point la même largeur qu’aux autres. En enregistrant le temps écoulé pour chaque valeur acceptée, on retrouve les quatre secondes qui séparent ces deux relevés. La figure laisse une interruption à cet endroit. Les deux valeurs voisines sont 25 °C et 26 °C. À six secondes, la température reste inconnue.

## Revenir au fichier de mesures

Pendant le TP, un premier contrôle consiste à repérer une température numérique dans le moniteur série Arduino. Python peut ensuite lire les lignes avec un délai d’attente. Pour chaque valeur exploitable, le programme enregistre l’instant et la température dans un fichier CSV. Une ligne vide ou invalide peut être écartée sans introduire un zéro artificiel.

Pour refaire l’exercice, tracez les cinq températures en fonction du numéro de mesure, puis du temps écoulé. Les mêmes valeurs figurent sur les deux graphiques. Le second permet de lire directement la durée de l’interruption.

## Sources

- [Guide Adafruit pour tester un capteur DHT avec Arduino](https://learn.adafruit.com/dht/using-a-dhtxx-sensor-with-arduino)
- [Documentation pySerial sur la lecture de lignes et les délais d’attente](https://pyserial.readthedocs.io/en/latest/shortintro.html)
