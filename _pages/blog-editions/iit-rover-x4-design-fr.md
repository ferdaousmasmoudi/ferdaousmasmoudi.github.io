---
layout: post
title: Lire le rover IIT ROVER X4 en partant de ses roues
description: Deux vues de CAO de mon cours de prototypage mécatronique à l’IIT de Sfax montrent comment se rencontrent transmission, châssis et électronique.
date: "2026-12-03"
author: Dr.-Ing. Ferdaous Masmoudi
lang: fr
edition_root: /blog/2026/iit-rover-x4-design/
edition_date: 3 décembre 2026
permalink: /blog/2026/iit-rover-x4-design/fr/
thumbnail: /assets/img/teaching/rover-assembly.webp
image_alt: Vue CAO assemblée du rover pédagogique à quatre roues motrices IIT ROVER X4.
image_caption: Vue assemblée issue de la révision R06 du dossier de prototypage IIT ROVER X4.
image_width: 870
image_height: 618
related_posts: false
---

Où placer quatre motoréducteurs sur un robot mobile ? La vue de dessus aide à fixer les distances entre roues. Elle laisse ouverte une autre question. Pourra-t-on monter les moteurs, la batterie et la commande, puis y accéder ? Dans mon cours de prototypage mécatronique à l’IIT de Sfax, le rover IIT ROVER X4 sert à faire le lien entre ces deux décisions.

{% include blog-archive-figure.liquid %}

## Partir des roues

L’empattement est la distance entre les essieux avant et arrière. La voie est la distance entre les centres des roues gauche et droite d’un même essieu. Sur les dessins du rover, chaque roue est reliée à son motoréducteur par un accouplement. En remontant cette chaîne, on retrouve le support moteur puis la platine inférieure. Déplacer une roue conduit ainsi à réexaminer les points de fixation.

## Démonter le rover sur le papier

La vue éclatée sépare les platines du châssis, le berceau de batterie, le plateau électronique et l’habillage. On peut la lire en choisissant la batterie et en se demandant quelles pièces il faudrait déplacer pour la sortir. Reprendre la question pour un moteur permet d’aborder l’accessibilité et l’ordre de montage.

<figure class="article-illustration rover-detail">
  <img src="{{ '/assets/img/teaching/rover-exploded.webp' | relative_url }}" width="688" height="753" alt="Vue éclatée séparant les roues, les supports moteurs, la platine inférieure, le berceau de batterie et la partie supérieure." loading="lazy" decoding="async">
  <figcaption>Le même rover décomposé en sous-ensembles sur le dessin RX4-10. Les repères renvoient aux pièces du dossier de conception.</figcaption>
</figure>

Ces dessins rendent compte de la conception. Les performances en déplacement et la facilité d’accès en maintenance restent à éprouver sur un prototype physique.

[Le prototypage mécatronique à l’IIT de Sfax](/teaching/fr/#rover-x4)
