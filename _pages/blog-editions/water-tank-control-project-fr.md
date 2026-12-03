---
layout: post
title: Une cuve peut-elle garder son niveau quand on ouvre davantage la sortie ?
description: Un mini-projet de l’ENET’Com transforme une cuve, une pompe et un capteur de niveau en premier problème de régulation sous Simulink.
date: "2026-12-03"
author: Dr.-Ing. Ferdaous Masmoudi
lang: fr
edition_root: /blog/2026/water-tank-control-project/
edition_date: 3 décembre 2026
permalink: /blog/2026/water-tank-control-project/fr/
thumbnail: /assets/img/teaching/tank-control.webp
image_alt: Vue de principe d’une cuve alimentée par une pompe et reliée à un capteur de niveau et à un régulateur.
image_caption: Schéma fonctionnel extrait de la fiche de régulation de niveau de mon catalogue de mini-projets à l’ENET’Com.
image_width: 1200
image_height: 441
related_posts: false
---

La cuve est au niveau demandé. On ouvre un peu plus le robinet de sortie. La consigne reste identique, mais le niveau commence à baisser. J’utilise ce cas dans les mini-projets d’automatique que j’encadre à l’ENET’Com. Il donne aux étudiants de première année une façon concrète de distinguer une commande d’une perturbation.

{% include blog-archive-figure.liquid %}

## Commencer par une prédiction

Le premier modèle repose sur un bilan. Pour une section de cuve donnée, c’est la différence entre le débit entrant et le débit sortant qui détermine la vitesse de variation du niveau. La fiche propose deux consignes, 12 et 20 centimètres. Avant de fermer la boucle dans Simulink, les étudiants peuvent prévoir l’évolution du niveau à commande de pompe constante, puis confronter cette prévision à la courbe simulée.

## Lire ce qui suit la perturbation

La fiche invite à comparer une commande tout-ou-rien avec hystérésis à un régulateur proportionnel-intégral. Un essai proposé augmente le débit de sortie de 20 % en gardant la même consigne. Jusqu’où le niveau s’en écarte-t-il ? Combien de temps faut-il pour retrouver la bande demandée ? La pompe atteint-elle sa limite pendant le rattrapage ?

Les deux niveaux et la variation de débit sont des conditions d’essai. Chaque équipe doit encore établir et expliquer la réponse de son propre modèle.

[Les mini-projets d’automatique à l’ENET’Com](/teaching/fr/#mini-projets)
