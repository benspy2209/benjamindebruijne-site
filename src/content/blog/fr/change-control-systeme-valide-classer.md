---
title: "Change control sur un système validé : classer avant d'agir"
description: "Ce que l'annexe 11 et l'annexe 15 demandent sur les changements, comment évaluer l'impact, doser le re-test, et les trois pièges qui coûtent le plus cher."
date: 2026-12-21
rubrique: gxp
lang: fr
tags: [GxP, CSV, Change control, Annexe 11, GAMP 5]
points:
  - "Classer le changement avant de chiffrer le re-test"
  - "L'annexe 15 demande d'évaluer l'impact, pas tout refaire"
  - "Une traçabilité non mise à jour annule le travail"
---

Un fournisseur annonce une montée de version pour le trimestre prochain. Le système est validé, utilisé en production dans un environnement GxP (*Good x Practice*, les bonnes pratiques réglementées : fabrication, laboratoire, distribution), et la première question en réunion est toujours la même : « on doit tout revalider ? »

La réponse est non, presque toujours. Mais ce n'est pas « on ne fait rien » non plus. Entre les deux, il y a un travail de classification que beaucoup d'équipes sautent, et qui détermine le reste : volume de tests, documents à rouvrir, temps passé.

## Le cadre existe déjà, et il dit « contrôlé », pas « tout refaire »

L'obligation européenne vient de l'**annexe 11** d'EudraLex volume 4 (*Computerised Systems*), révision de janvier 2011, le texte en vigueur publié par la Commission européenne. Sa **section 10, « Change and Configuration Management »**, tient en une phrase : tout changement apporté à un système informatisé, y compris ses configurations, ne doit être réalisé que de façon contrôlée et conformément à une procédure définie. Contrôlé et procéduré. Pas revalidé.

L'**annexe 15** du même volume 4 (*Qualification and Validation*, version d'octobre 2015) va plus loin sur la méthode. Sa **section 11, « Change Control »**, demande que les changements planifiés susceptibles d'affecter la qualité du produit soient formellement documentés et que leur **impact sur l'état validé ou sur la stratégie de contrôle soit évalué**. Sa section 11.4 précise l'outil : la gestion du risque qualité sert à évaluer un changement planifié pour en déterminer l'impact potentiel sur la qualité du produit, le système qualité pharmaceutique, la documentation, la validation, le statut réglementaire, la calibration et la maintenance — et à **planifier les efforts de validation, de vérification ou de requalification nécessaires**. Sa section 11.6 ajoute que les données justificatives sont revues pour confirmer que l'impact a été démontré avant l'approbation finale.

Le **chapitre 1** du même volume 4 (*Pharmaceutical Quality System*, révision 3 de 2013) encadre les deux bouts : son point 1.4(xii) demande l'**évaluation prospective des changements planifiés et leur approbation avant mise en œuvre**, y compris la notification réglementaire quand elle est requise ; son point 1.4(xiii) demande qu'**après la mise en œuvre, une évaluation soit conduite** pour confirmer que les objectifs qualité sont atteints et qu'il n'y a pas eu d'effet indésirable non voulu sur la qualité du produit.

Côté américain, le **21 CFR 11.10(k)(2)** est une réglementation, pas un guide : il exige des procédures de révision et de change control maintenant une piste d'audit qui documente, dans l'ordre chronologique, le développement et la modification de la documentation des systèmes. Nuance : la guidance FDA *Part 11 — Scope and Application* annonce une discrétion d'application (*enforcement discretion*) sur certaines exigences, dont le 11.10(e) et le 11.10(k)(2). Cela n'efface pas le texte du CFR, et la position en vigueur se vérifie sur fda.gov.

Les guides, eux, recommandent. **ICH Q10** (*Pharmaceutical Quality System*, texte Step 5 hébergé par l'EMA) fait de la gestion des changements l'un de ses quatre éléments ; sa section 3.2.3 part du risque, avec une profondeur d'évaluation proportionnée, des équipes pluridisciplinaires, des critères définis à l'avance et une revue après mise en œuvre. **GAMP 5** 2e édition (ISPE, 2022) sépare deux moments : l'annexe M8 pour le projet, l'annexe O6 pour la phase opérationnelle, qui traite notamment des changements chez un fournisseur cloud et de l'articulation avec les processus de l'IT et des prestataires. Le **PIC/S PI 041-1** (*Good Practices for Data Management and Integrity*, adopté le 1er juin 2021, en vigueur depuis le 1er juillet 2021) attend que les modifications des systèmes soient restreintes et soumises au change control.

Un point de calendrier, à ne pas confondre avec le texte en vigueur. La Commission européenne a mis en consultation une révision de l'annexe 11 et du chapitre 4, plus une nouvelle annexe 22 sur l'intelligence artificielle ; la page de consultation annonce des exigences renforcées sur la gestion du cycle de vie. Le projet élargit la formulation sur les changements (configuration, matériel, logiciel, plateforme, système d'exploitation) et prévoit qu'un changement significatif pouvant impacter la qualité du produit, la sécurité du patient ou l'intégrité des données soit soumis à requalification et validation. Sa numérotation diffère de celle de 2011. Aucune procédure ne se construit sur un projet : le statut en vigueur se vérifie sur les pages EudraLex.

## La méthode en six étapes

1. **Décrire le changement, pas l'intention.** « Montée de version » n'est pas une description. Ce qui est utile : quels composants bougent, quelles fonctions sont touchées, quelles interfaces, quelles données, et ce qui ne bouge pas. Un formulaire qui ne permet pas de répondre à ça ne permet pas d'évaluer l'impact.
2. **Évaluer l'impact, dans trois directions.** GxP d'abord : la fonction touchée sert-elle à décider de la qualité d'un lot, d'un résultat, d'une libération ? Les données ensuite : enregistrements électroniques, signatures, pistes d'audit, rapports. Les interfaces enfin, celles qu'on oublie : un changement de format en sortie se paie chez le voisin.
3. **Classer, et assumer la classe.** Trois classes suffisent dans la plupart des systèmes qualité : mineur (pas d'impact GxP ni données, documentation à jour et c'est tout), majeur (impact GxP ou données, re-test ciblé, approbation Qualité avant mise en œuvre), urgence (correctif nécessaire tout de suite, avec justification écrite et régularisation du dossier dans un délai défini par la procédure). La classification est une décision tracée, signée, pas une case cochée.
4. **Doser le re-test sur le risque, pas sur l'habitude.** L'annexe 15 demande de planifier les efforts de validation, de vérification ou de requalification *nécessaires* — nécessaires, c'est le mot. En pratique : les fonctions touchées, les fonctions critiques en aval, et un échantillon de non-régression sur le reste. Ce qui n'est pas touché n'est pas re-testé, et cette décision s'écrit avec sa justification.
5. **Mettre à jour la documentation et la matrice de traçabilité.** C'est l'étape qu'on repousse et qui coûte le plus en inspection. Spécifications, configuration, procédures utilisateurs, matrice qui relie exigence, spécification, test et résultat : si la matrice ne reflète plus le système, le re-test n'est plus démontrable.
6. **Clore avec une revue après mise en œuvre.** Le point 1.4(xiii) la demande. Une semaine ou un mois après, selon le risque, avec un regard sur les incidents survenus depuis.

## Ce qui bloque en pratique

**L'urgence qui court-circuite la procédure.** Un correctif passe un vendredi soir, le dossier suit « plus tard », et plus tard n'arrive jamais. La parade n'est pas d'interdire l'urgence, c'est de la prévoir : qui autorise, quelle justification, quel délai de régularisation, et une revue de ces cas au comité suivant.

**Le changement qui vient du fournisseur.** Sur un système hébergé, le fournisseur met à jour son environnement selon son propre calendrier. Si l'accord qualité ne prévoit pas la notification préalable des changements impactants et un droit de report, le change control interne les découvre après coup. C'est un point de contrat autant que de procédure.

**L'effet cumulé.** Dix changements mineurs, chacun correctement classé, peuvent déplacer le système loin de son état documenté. C'est la raison d'être de la revue périodique : l'annexe 11 demande d'évaluer périodiquement les systèmes pour confirmer qu'ils restent dans un état validé, et l'historique des mises à jour fait partie des entrées à couvrir. La revue est le filet du change control.

## Par où commencer, en six semaines

Semaine 1 : lister, sur les douze derniers mois, les changements passés sur un système validé. Semaine 2 : les reclasser rétrospectivement selon la grille à trois classes et compter ceux qui n'ont pas de trace d'évaluation d'impact. Semaines 3 et 4 : écrire une grille d'impact d'une page (GxP, données, interfaces, documentation à rouvrir, re-test proposé) et la tester sur deux changements réels. Semaine 5 : vérifier la matrice de traçabilité contre la configuration actuelle. Semaine 6 : passer grille et écarts en revue avec la Qualité, et caler le traitement des changements d'urgence.

Le gain n'est pas d'écrire plus. C'est de décider plus vite, avec un dossier qui tient debout quand un inspecteur demande pourquoi ce changement-là n'a pas été re-testé. Sur les points d'interprétation — ce qui compte comme significatif — c'est votre Qualité qui tranche, texte applicable en main.

---

*Benjamin de Bruijne est Digital Technology SME dans un groupe biopharmaceutique belge. Il aide les équipes Labs, Production et Qualité à cadrer et valider leurs projets digitaux en environnement GxP. [Profil et disponibilité](/biopharma/).*
