---
title: "Revue des pistes d'audit : qui, quoi, à quelle fréquence"
description: "Ce que l'annexe 11, le 21 CFR Part 11 et PIC/S attendent d'une revue de pistes d'audit : qui la fait, sur quoi, à quel rythme, et comment la tracer."
date: 2026-12-07
rubrique: gxp
lang: fr
tags: [GxP, CSV, Intégrité des données, Annexe 11, GAMP 5]
points:
  - "Annexe 11 § 9 : pistes disponibles, lisibles, revues régulièrement"
  - "Fréquence et rôles se justifient par l'analyse de risque"
  - "Revue par exception plutôt que des milliers de lignes lues"
---

« Les pistes d'audit, on les a. » La phrase revient à chaque audit interne, et elle est souvent vraie : le système les génère. La question suivante fait moins de bruit : qui les regarde, sur quoi exactement, à quel rythme, et où se trouve la preuve que la revue a eu lieu ?

C'est l'exigence que tout le monde cite et que peu de sites savent montrer. Voici ce que disent les textes, et la méthode que j'applique pour qu'une revue tienne dans la semaine au lieu de devenir un projet.

## Ce que le cadre demande déjà

Côté européen, le texte applicable est l'**annexe 11 d'EudraLex volume 4** (*Computerised Systems*), révision 1 de janvier 2011. Sa **section 9** dit trois choses, et seulement trois : il faut envisager, sur la base d'une analyse de risque, que le système enregistre les changements et suppressions pertinents pour les BPF (c'est la piste d'audit) ; la raison d'un changement ou d'une suppression doit être documentée ; et les pistes d'audit doivent être disponibles, convertibles sous une forme généralement intelligible, et **revues régulièrement**. Notez ce qui n'y est pas : aucun chiffre, aucune fréquence, aucun nom de fonction. « Régulièrement » est à justifier, pas à deviner.

Côté américain, le **21 CFR Part 11** est une réglementation, pas un guide. Son **§ 11.10(e)** demande des pistes d'audit sécurisées, générées par ordinateur et horodatées, qui enregistrent de façon indépendante la date et l'heure des actions créant, modifiant ou supprimant un enregistrement électronique ; les modifications ne doivent pas masquer l'information précédente ; et cette documentation est conservée au moins aussi longtemps que les enregistrements concernés. Là encore, le texte impose la **piste**, pas une cadence de revue. Avec une nuance que la FDA a posée elle-même dans *Part 11 — Scope and Application* (2003) : elle y annonce une discrétion d'application concernant les exigences de piste d'audit générée par ordinateur du § 11.10(e), tout en rappelant que les réglementations sous-jacentes (*predicate rules*) continuent de s'appliquer. Une discrétion d'application n'est pas une suppression d'exigence.

Le « qui, quoi, à quelle fréquence » vient des documents d'inspecteurs. Le guide **PIC/S PI 041-1**, *Good Practices for Data Management and Integrity in Regulated GMP/GDP Environments*, en vigueur depuis le 1er juillet 2021, demande des procédures définissant quelles données figurent dans les pistes d'audit et comment elles sont revues, selon les principes de gestion du risque. Il précise que **la fréquence, les rôles et les responsabilités de la revue reposent sur une analyse de risque**, en fonction de la valeur BPF/BPD de la donnée. Il attend que les pistes d'une opération soient revues avec les autres enregistrements de cette opération et **avant sa clôture** (par exemple avant la libération de lot), que la fonction de piste reste activée et verrouillée, et que toute désactivation ou modification par un administrateur génère elle-même une entrée. Il place enfin dans l'auto-inspection la revue, par l'unité qualité, d'un échantillon de journaux choisi selon le risque.

Le **MHRA**, dans *GxP Data Integrity Guidance and Definitions*, révision 1 de mars 2018, ajoute les deux éléments les plus utiles en pratique. D'abord, la revue de piste d'audit est **documentée** et s'inscrit dans la revue de données de routine lorsqu'une analyse de risque l'a identifiée comme nécessaire ; son enregistrement porte un énoncé explicite indiquant si des anomalies ont été trouvées ou non. Ensuite, elle peut se faire par lecture d'une liste de données pertinentes **ou** par **rapport d'exception** : un outil de recherche validé qui identifie et documente des données ou actions prédéfinies comme anormales.

Ne pas confondre les registres : **GAMP 5** 2e édition (ISPE, 2022) recommande, il ne réglemente pas. Il distingue les pistes d'audit de données des journaux système et oriente vers la revue par exception. Dernier point de statut, à écrire tel quel : la révision de l'annexe 11 est passée en consultation publique et le projet va plus loin sur ce sujet, mais aucun texte révisé n'est publié à ce jour. Le texte opposable reste celui de janvier 2011 ; vérifiez le statut en vigueur sur health.ec.europa.eu.

## La méthode, en cinq étapes

1. **Lister les données, pas les écrans.** Partez des enregistrements GxP que le système produit (résultats d'analyse, recettes, paramètres critiques, statuts de lot) et non de son arborescence de menus. Pour chacun : qui peut le créer, le modifier, le supprimer, et par quel chemin. Cette liste est la seule base défendable pour décider ce qui mérite une revue.
2. **Nommer qui revoit, en deux niveaux.** Première ligne : le département qui a généré la donnée, seul capable de juger si une modification est plausible. Seconde ligne : l'unité qualité, qui vérifie que la revue a eu lieu et prélève un échantillon selon le risque, typiquement en auto-inspection. Les deux rôles figurent dans la procédure, avec leurs droits en lecture.
3. **Choisir la fréquence par le risque, et l'écrire.** Deux rythmes coexistent sans se contredire : un rythme **événementiel**, où la piste est revue avec les autres enregistrements de l'opération avant clôture de celle-ci, et un rythme **périodique** pour les systèmes sans opération à clôturer (gestion documentaire, outil de tickets, paramétrage d'une supervision). Le choix se justifie par la valeur BPF de la donnée, et la justification vit dans l'analyse de risque, pas dans un courriel.
4. **Définir quoi chercher.** Une revue sans liste de recherche devient une lecture. Les entrées qui méritent presque toujours un regard : suppressions d'enregistrements ; modifications de résultats après première saisie ; modifications de paramètres critiques, de bornes d'alarme ou de l'heure système ; désactivation de la fonction de piste ; actions sous un compte générique ou partagé ; essais abandonnés ou résultats exclus du traitement final, que le relecteur doit pouvoir voir pour se protéger d'un report sélectif.
5. **Documenter la revue elle-même.** Date, périmètre revu, requête utilisée, énoncé positif (« aucune anomalie » ou la liste des écarts), signature, lien vers les déviations ouvertes. Sans cet enregistrement, la revue a peut-être eu lieu ; elle n'est pas démontrable, et en inspection cela revient au même.

## Ce qui bloque en pratique

**L'export de 40 000 lignes.** Un système qui ne sait exporter que l'intégralité de sa piste rend la revue manuelle impossible, et une revue impossible devient une revue fictive. La sortie n'est pas d'y mettre plus de monde : c'est le rapport d'exception, avec une requête testée et versionnée comme un livrable de validation. Tant que l'outil ne le permet pas, on documente le palliatif — les questions-réponses publiées côté européen admettent qu'un rapport de piste d'audit imprimé soit rattaché manuellement à l'enregistrement soutenant la libération, tant que la fonctionnalité n'est pas supportée par le fournisseur.

**Confondre deux revues différentes.** La revue de pistes d'audit regarde les données et les actions des utilisateurs. La revue périodique du système validé regarde l'état du système : correctifs, écarts, changements, formations, droits. Les deux sont nécessaires, à des rythmes différents, et fondre la première dans la seconde produit une revue annuelle de données : difficilement défendable sur un système à impact direct sur la qualité.

**Les droits qui vident la revue de son sens.** Si des comptes partagés subsistent, ou si un utilisateur métier conserve des droits d'administration lui permettant de modifier une donnée hors procédure, la piste enregistre des actions qu'on ne peut rattacher à personne. Le correctif n'est alors pas dans la revue : il est dans la gestion des accès, et la revue ne prouvera rien avant.

## Par où commencer, en six semaines

Semaines 1 et 2 : un seul système, celui dont les données soutiennent une libération, et la liste des enregistrements GxP qu'il produit. Semaine 3 : testez la piste — ce qu'elle capture, ce qu'elle n'attrape pas, ce qu'elle sait exporter, si elle peut être désactivée. Les trous se documentent, ils ne se cachent pas. Semaine 4 : la liste de recherche de l'étape 4, puis une revue blanche sur un mois de données ; vous saurez en une heure si la lecture directe tient ou s'il faut un rapport d'exception. Semaine 5 : fréquence et rôles, rattachés à l'analyse de risque existante. Semaine 6 : procédure courte, formulaire d'enregistrement, première revue réelle signée.

Un point d'interprétation restera : jusqu'où descendre dans les journaux système, et ce qui relève de la libération de lot plutôt que d'une revue périodique. À confirmer avec votre Qualité, pas dans un guide.

---

*Benjamin de Bruijne est Digital Technology SME dans un groupe biopharmaceutique belge. Il aide les équipes Labs, Production et Qualité à cadrer et valider leurs projets digitaux en environnement GxP. [Profil et disponibilité](/biopharma/).*
