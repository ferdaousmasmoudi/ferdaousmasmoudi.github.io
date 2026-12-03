---
layout: post
title: Ce qu’un essai de décharge révèle sur une batterie photovoltaïque
description: Une photographie de ma thèse montre le banc utilisé pour comparer la courbe du constructeur aux mesures d’une batterie au plomb.
date: "2026-12-03"
author: Dr.-Ing. Ferdaous Masmoudi
lang: fr
edition_root: /blog/2026/battery-discharge-bench/
edition_date: 3 décembre 2026
permalink: /blog/2026/battery-discharge-bench/fr/
thumbnail: /assets/img/blog/archive-notes/battery-discharge.webp
image_alt: Un ordinateur portable, une batterie et une charge allumée sur le banc de décharge.
image_caption: Photographie extraite de ma thèse de doctorat. Banc de décharge de la batterie Power Kingdom PS7-12, chapitre IV, figure IV.8(b), page imprimée 124.
image_width: 1240
image_height: 697
related_posts: false
---

Sur la photographie, la lampe allumée fait partie de la charge. À côté, l’ordinateur enregistre le comportement de la batterie pendant la décharge. Ce montage m’a permis d’examiner une question concrète durant ma thèse sur les systèmes photovoltaïques autonomes. Jusqu’où le choix des données modifie-t-il la prédiction du modèle de batterie ?

{% include blog-archive-figure.liquid %}

## Deux jeux de paramètres pour un même modèle

La première méthode part de quelques points de la courbe de décharge fournie par le constructeur. Pour la seconde, nous avons utilisé une batterie au plomb Power Kingdom PS7-12, initialement chargée. Nous avons enregistré le courant débité et la tension aux bornes sous une charge représentative du système photovoltaïque. Nous avons ensuite ajusté les paramètres sur cette courbe expérimentale. En gardant la même structure de modèle, on peut examiner l’effet du choix des données d’identification.

## Regarder la fin de la décharge

La figure IV.10 superpose la mesure et les deux courbes simulées. Pour cette batterie et dans les conditions de cet essai, l’ajustement sur les mesures rapproche la prédiction de la courbe réelle sur une plage plus étendue. En décharge profonde, l’écart reste visible, y compris après ajustement.

Devant une courbe de ce type, je cherche d’abord la charge appliquée, la portion utilisée pour identifier les paramètres et la zone où l’écart augmente. La photographie permet de retrouver l’origine des mesures. La superposition des courbes, à la page suivante, permet de juger sur quelle partie de la décharge le modèle est exploitable.

## Sources

- [Thèse de doctorat en français, chapitre IV](https://ferdaousmasmoudi.github.io/assets/pdf/These_Ferdaous_Overleaf_FR_2026.pdf#page=146)
