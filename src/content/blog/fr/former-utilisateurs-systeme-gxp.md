---
title: "Former les utilisateurs d'un système GxP : ce qui doit rester tracé"
description: "Ce que l'annexe 11, le chapitre 2 du GMP et le 21 CFR 211.25 demandent sur la formation des utilisateurs d'un système validé, et comment la tracer."
date: 2026-12-28
rubrique: gxp
lang: fr
tags: [GxP, CSV, GAMP 5, Annexe 11, Formation]
points:
  - "L'annexe 11 veut des qualifications, pas un simple émargement"
  - "Le chapitre 2 demande d'évaluer l'efficacité de la formation"
  - "Former sur le système, pas sur la procédure papier seule"
---

Le système est validé, les tests sont signés, la mise en production est passée. Trois semaines plus tard, un utilisateur saisit un résultat dans le mauvais champ, et la question en réunion devient : « il avait été formé ? »

C'est le point traité en fin de projet, le plus vite, avec le moins de preuves : un émargement, une liste de noms, un jeu de 40 diapositives. En inspection, c'est rarement suffisant, et les textes le disent depuis longtemps.

## Le cadre existe déjà, et il parle de qualification avant de parler de formation

L'exigence européenne sur les systèmes informatisés vient de l'**annexe 11** d'EudraLex volume 4 (*Computerised Systems*), révision de janvier 2011, le texte publié par la Commission européenne. Sa section **Personnel** tient en deux idées : **tout le personnel doit avoir les qualifications, le niveau d'accès et les responsabilités définies appropriés** pour accomplir les tâches qui lui sont assignées, et il doit y avoir une coopération étroite entre les personnes concernées — *Process Owner*, *System Owner*, Personnes Qualifiées et IT.

Remarquez ce que l'annexe 11 ne dit pas : ni contenu, ni fréquence, ni format. Elle lie qualification, **niveau d'accès** et responsabilités. Si un utilisateur a un droit d'approbation dans le système, il doit être qualifié pour approuver ; si personne ne peut le démontrer, le problème est le droit d'accès, pas la formation.

Le détail vient d'ailleurs dans le même volume 4. Le **chapitre 2 (*Personnel*)**, dans la version publiée par la Commission (datée de mars 2014), demande que le fabricant forme tout le personnel dont les fonctions l'amènent en production, en stockage ou dans les laboratoires de contrôle — techniciens, maintenance et nettoyage compris — avec des **programmes approuvés** par le responsable de la Production ou celui du Contrôle Qualité selon le cas. Et il ajoute la phrase qui change le travail : **une formation continue doit aussi être donnée, et son efficacité pratique doit être évaluée périodiquement**. La numérotation varie selon les versions ; vérifiez celle en vigueur sur les pages EudraLex avant de la citer.

Le chapitre documentation du même volume liste d'ailleurs, parmi les enregistrements conservés, la **vérification de l'efficacité de la formation**. L'évaluation n'est donc pas une bonne pratique optionnelle : c'est un enregistrement attendu.

## Ce que la réglementation exige, ce que les guides recommandent

Côté américain, le **21 CFR 211.25(a)** est une réglementation. Il exige que la formation aux BPF en vigueur (*current good manufacturing practice*) soit **conduite par des personnes qualifiées, sur une base continue et avec une fréquence suffisante** pour que les employés restent familiers des exigences qui s'appliquent à eux. Le texte ne fixe **aucun intervalle** : pas d'obligation annuelle, pas de recyclage imposé. C'est à vous de justifier la fréquence que vous retenez.

Le **21 CFR 11.10(i)** vise directement les systèmes : il demande une **détermination que les personnes qui développent, maintiennent ou utilisent** des systèmes d'enregistrements électroniques et de signatures électroniques ont l'éducation, la formation et l'expérience nécessaires pour les tâches qui leur sont assignées. La guidance FDA *Part 11 — Scope and Application* annonce une discrétion d'application sur certaines exigences de la partie 11, mais indique qu'elle entend faire appliquer les autres, dont des contrôles de la section 11.10 ; le 11.10(i) en fait partie. Statut en vigueur à vérifier sur fda.gov.

Les guides, eux, recommandent. Le **PIC/S PI 041-1** (*Good Practices for Data Management and Integrity*, adopté le 1er juin 2021, en vigueur depuis le 1er juillet 2021) range la **formation du personnel** parmi les contrôles d'une gouvernance des données, et pose une phrase utile en réunion de projet : la validation seule ne suffit pas, les systèmes ont besoin de contrôles administratifs et physiques **et** de la formation des utilisateurs. La guidance **MHRA** *GXP Data Integrity Guidance and Definitions*, révision 1 de mars 2018, demande que la gouvernance des données inclue la formation aux principes d'intégrité des données et crée un environnement qui **encourage activement le signalement** des erreurs et résultats indésirables, sous la responsabilité de la direction. Statut à vérifier sur gov.uk : le site héberge aussi des versions retirées. **GAMP 5** 2e édition (ISPE, 2022) reste la référence méthode : son cadre et son approche du risque alignée sur ICH Q9 sont inchangés depuis la première édition.

Un point de calendrier, à ne pas confondre avec le texte en vigueur. La Commission a mis en consultation une **révision de l'annexe 11** qui traite la formation dans une section dédiée : formation **spécifique au système** correspondant aux responsabilités et privilèges d'accès assignés, et formation récurrente de sensibilisation à la sécurité, dont l'efficacité serait évaluée, par exemple par des tests simulés. C'est un **projet** : le texte applicable reste celui de 2011 tant que les pages EudraLex ne disent pas autre chose.

## La méthode : six étapes

1. **Partir de la matrice des rôles, pas de la liste des utilisateurs.** Pour chaque rôle du système (saisie, revue, approbation, administration), écrivez ce que la personne peut faire et ce qu'elle doit savoir faire. C'est le lien que l'annexe 11 établit entre qualification et niveau d'accès.
2. **Définir le besoin par différence.** Un opérateur qui connaît le process a besoin de la formation au système ; un administrateur IT, de l'inverse. Formez l'écart, pas le catalogue.
3. **Former sur l'environnement, pas sur les diapositives.** Une session utile se passe dans un environnement de formation, avec des données représentatives et les gestes réels : créer, corriger, justifier la correction, approuver, retrouver l'entrée dans la piste d'audit.
4. **Évaluer l'efficacité, et choisir comment.** Exercice évalué dans l'environnement de formation, observation sur poste, quiz ciblé sur les points critiques : les formes sont variées. Ce qui compte : que le critère de réussite soit écrit avant la session.
5. **Lier l'accès à la qualification.** La règle la plus efficace : pas de compte productif actif tant que l'enregistrement de formation n'est pas clos. Elle évite le cas le plus difficile à défendre, un accès donné « en attendant ».
6. **Prévoir le maintien.** Écrivez ce qui déclenche une nouvelle formation : changement de version avec impact utilisateur, changement de rôle, écart constaté, et une périodicité justifiée. La guidance FDA sur le procédé aseptique recommande que les procédures écrites précisent quand un recyclage ou une requalification est requis.

## Ce qu'un inspecteur regarde

Trois cohérences. Entre la **liste des comptes actifs** et les enregistrements de formation : un compte sans enregistrement est un constat facile. Entre le **rôle attribué** et la formation reçue : un droit d'approbation sans formation à l'approbation pose la même question. Entre les **déviations** et la formation, enfin : quand une investigation conclut « erreur humaine », une action de formation sans évaluation d'efficacité est une action faible.

## Ce qui bloque en pratique

**Le pic de fin de projet.** Former cent personnes en deux semaines avant une mise en production garantit des sessions trop courtes et des enregistrements incomplets. La formation se planifie au moment des tests, pas après.

**La formation « procédure » qui remplace la formation « système ».** Faire lire et émarger une procédure prouve une lecture, pas une compétence.

**Les intérimaires, prestataires et comptes de support.** Ce sont eux qui manquent dans les enregistrements, et souvent eux qui ont les droits les plus larges. Le point se traite dans le contrat ou l'accord technique, même logique qu'en interne.

## Par où commencer : six semaines

Semaines 1 et 2 : établir la matrice rôles / droits / compétences attendues sur **un** système, et la confronter à la liste réelle des comptes actifs. Semaine 3 : écrire le programme par rôle, avec le critère de réussite de chaque évaluation, et le faire approuver selon le chapitre 2. Semaine 4 : construire l'exercice d'évaluation. Semaine 5 : traiter les écarts de l'étape 1 par ordre de risque, en commençant par les droits d'approbation. Semaine 6 : écrire la règle de maintien dans la procédure et son déclencheur dans le change control.

Ce n'est pas un projet de formation, c'est une mise en cohérence entre ce que vos systèmes autorisent et ce que vous pouvez démontrer. Les points d'interprétation — forme de l'évaluation, périodicité retenue, traitement des prestataires — sont à confirmer avec votre Qualité.

---

*Benjamin de Bruijne est Digital Technology SME dans un groupe biopharmaceutique belge. Il aide les équipes Labs, Production et Qualité à cadrer et valider leurs projets digitaux en environnement GxP. [Profil et disponibilité](/biopharma/).*
