---
title: "Analyse d'impact : quand brancher une IA l'oblige"
description: "Avant de brancher un assistant IA sur vos dossiers, l'article 35 du RGPD peut imposer une analyse d'impact. Quand, qui la fait, et ce qu'elle contient."
date: 2026-12-30
rubrique: ia
lang: fr
tags: [IA, RGPD, AIPD, PME, Conformité]
points:
  - "Article 35 RGPD : l'analyse se fait avant le traitement"
  - "Trois cas du règlement, plus la liste belge de l'APD"
  - "Quatre volets : traitement, nécessité, risques, mesures"
---

Une entreprise de trente personnes veut brancher un assistant IA sur ses dossiers clients, pour retrouver une information en dix secondes au lieu de dix minutes. La question arrive presque toujours dans le même ordre : d'abord l'outil, ensuite « est-ce qu'on a le droit ? ».

L'ordre inverse coûte moins cher. Pour certains traitements, le RGPD demande une analyse d'impact **avant** la mise en service, pas après. Voici comment je tranche, et sur quels textes je m'appuie.

## Ce qui est vrai en décembre 2026

Le texte de référence est le **règlement (UE) 2016/679**, le RGPD, et plus précisément son **article 35** : l'analyse d'impact relative à la protection des données, l'**AIPD**. Son principe, tel qu'il est écrit : lorsqu'un type de traitement, en particulier par le recours à de nouvelles technologies, est susceptible d'engendrer un **risque élevé** pour les droits et libertés des personnes, le responsable du traitement effectue, **avant le traitement**, une analyse de l'impact des opérations envisagées. Le texte précise aussi qu'une seule et même analyse peut porter sur un ensemble d'opérations similaires présentant des risques élevés similaires. Autrement dit : une AIPD par usage, pas une par document.

Trois familles de traitements sont visées nommément par l'article 35, paragraphe 3, et reprises par le considérant 91 du règlement :

- l'**évaluation systématique et approfondie** d'aspects personnels fondée sur un traitement automatisé, y compris le **profilage**, sur la base de laquelle sont prises des décisions à l'égard des personnes ;
- le traitement **à grande échelle** de catégories particulières de données (données de santé, opinions, convictions, orientation sexuelle), de données **biométriques** ou de données relatives aux condamnations pénales ;
- la **surveillance à grande échelle** d'une zone accessible au public.

Le même article, au paragraphe 4, charge chaque autorité de contrôle d'établir et de publier la **liste** des traitements soumis à AIPD sur son territoire ; le paragraphe 5 lui permet aussi de publier une liste de ceux qui en sont dispensés.

En Belgique, cette liste existe : c'est la **décision n° 01/2019 du 16 janvier 2019** du Secrétariat général de l'**Autorité de protection des données**, publiée au Moniteur belge du 22 mars 2019 et entrée en vigueur le 1er avril 2019. Elle vise notamment l'identification biométrique unique dans des lieux accessibles au public, la collecte auprès de tiers de données servant à refuser ou résilier un contrat de service, le traitement à grande échelle de données de télécommunication ou de localisation, l'observation à grande échelle du comportement des personnes (y compris à des fins publicitaires) et l'analyse ou la prédiction via des objets connectés. L'APD publie en parallèle un **guide AIPD** (version 4.0, 21 avril 2021) et un manuel pour la consultation préalable. Je n'ai pas trouvé de version plus récente de la liste que celle de 2019 : vérifiez son état sur le site de l'APD avant de vous appuyer dessus.

Un repère utile vient de la **CNIL**, qui n'est pas l'autorité compétente en Belgique mais publie des fiches pratiques détaillées sur l'IA. Dans sa fiche consacrée à l'analyse d'impact, elle considère que pour le développement de l'ensemble des systèmes à haut risque visés par le règlement européen sur l'IA, une AIPD est **présumée nécessaire** dès lors que des données personnelles sont en jeu ; pour les modèles de fondation et les systèmes à usage général, elle l'estime nécessaire dans la majorité des cas.

Et l'AI Act lui-même ? Il contient bien une analyse, mais ce n'est pas la même. L'**article 27** du règlement (UE) 2024/1689 prévoit une analyse d'impact sur les droits fondamentaux, et son périmètre est étroit : organismes de droit public, entités privées fournissant des services publics, et déployeurs de systèmes à haut risque visés aux points 5 b) et c) de l'annexe III. S'y ajoute une question de calendrier : le **règlement (UE) 2026/1744 du 8 juillet 2026**, publié au Journal officiel le 24 juillet 2026, a reporté les sections 1 à 3 du chapitre III de l'AI Act au **2 décembre 2027** pour les systèmes de l'annexe III, et au 2 août 2028 pour ceux de l'annexe I. Pour une PME ordinaire, l'obligation qui mord aujourd'hui est donc celle de l'article 35 du RGPD, pas celle de l'AI Act.

## Comment savoir si vous êtes concerné

1. **Écrivez le traitement en une phrase.** Qui utilise l'outil, sur quelles données, pour quelle finalité, et quelle décision en sort. Un assistant qui résume des contrats fournisseurs et un assistant qui trie des candidatures ne sont pas le même traitement, même si c'est la même licence.
2. **Passez les trois familles de l'article 35, paragraphe 3.** Un tri de candidatures qui classe des personnes coche la première. Un assistant branché sur des dossiers médicaux coche la deuxième. Un assistant qui résume vos propres procédures internes, sans données personnelles, ne coche rien.
3. **Passez la liste de l'APD.** Elle est plus concrète que le règlement et elle attrape des cas qu'on ne voit pas venir, l'observation du comportement à des fins publicitaires par exemple.
4. **S'il reste un doute, revenez au critère général** du paragraphe 1 : risque élevé, compte tenu de la nature, de la portée, du contexte et des finalités. Et demandez l'avis de votre délégué à la protection des données s'il y en a un : l'article 35 l'impose au responsable du traitement lorsqu'un DPO est désigné.

## Ce que contient l'analyse

L'article 35, paragraphe 7, fixe un contenu minimal. Quatre volets, dans cet ordre :

- une **description systématique** des opérations de traitement envisagées et des finalités du traitement, y compris, le cas échéant, l'intérêt légitime poursuivi ;
- une évaluation de la **nécessité et de la proportionnalité** des opérations au regard des finalités ;
- une évaluation des **risques pour les droits et libertés** des personnes concernées ;
- les **mesures envisagées** pour faire face à ces risques. Le considérant 90 les décrit comme les mesures, garanties et mécanismes prévus pour atténuer le risque, assurer la protection des données et démontrer la conformité au règlement.

Trois ajouts que l'on oublie souvent. Le paragraphe 9 prévoit que le responsable recueille, le cas échéant, l'avis des personnes concernées ou de leurs représentants — dans une entreprise, cela peut vouloir dire parler aux équipes avant de brancher l'outil sur leur travail. Le paragraphe 11 demande, si nécessaire, un **examen** pour vérifier que le traitement reste conforme à l'analyse, **au moins quand le risque change**. Et l'article 36 impose une **consultation préalable** de l'autorité de contrôle si l'analyse révèle un risque élevé que vous ne savez pas atténuer.

## Ce qui bloque en pratique

**Premier piège : confondre l'AIPD et la fiche sécurité du fournisseur.** Le document que vous envoie l'éditeur décrit son produit. L'AIPD décrit *votre* traitement : vos données, votre finalité, vos destinataires, votre durée de conservation. Le premier alimente le second, il ne le remplace pas.

**Deuxième piège : la faire après.** « On teste d'abord, on régularise ensuite » est confortable et contraire au texte, qui dit « avant le traitement ». Un pilote sur de vraies données clients est déjà un traitement.

**Troisième piège : croire que c'est fait une fois pour toutes.** Les outils d'IA changent vite : nouvelle version du modèle, nouvelle fonction qui envoie les documents ailleurs, périmètre qui passe de trois dossiers à quatre mille. Chacun de ces changements peut modifier le risque, et c'est exactement le déclencheur du paragraphe 11.

## Par où commencer

**Semaine 1.** Une page, pas dix. Le traitement en une phrase, les données concernées, la finalité, la décision produite. Puis les trois familles de l'article 35, paragraphe 3, et la liste de l'APD, cochées ou non. Verdict en bas de page : AIPD nécessaire, ou pas.

**Semaine 2.** Si elle est nécessaire, les quatre volets du paragraphe 7, dans un document unique, avec les mesures que vous prenez vraiment — accès limités, pas de données sensibles dans l'outil, relecture humaine avant toute décision. Si elle ne l'est pas, écrivez pourquoi, datez, classez. Le jour où la question revient, vous avez la réponse et son raisonnement.

Dès qu'il s'agit d'interprétation juridique, de données de santé ou de décisions qui touchent des personnes, faites confirmer par votre conseil ou votre DPO. Le cadre est public et lisible ; l'arbitrage, lui, se signe.

---

*Benjamin de Bruijne est consultant digital et IA indépendant en Belgique. Il automatise les tâches répétitives des PME et met l'IA là où elle enlève une corvée précise. [Astérisme : l’IA dans vos process](https://asterisme.ai/).*
