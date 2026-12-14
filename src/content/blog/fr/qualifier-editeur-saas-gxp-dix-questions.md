---
title: "Qualifier un éditeur SaaS en GxP : les dix questions à poser"
description: "Le cloud n'enlève rien à la responsabilité du titulaire. Dix questions à poser à un éditeur SaaS avant de signer, et ce que les textes exigent vraiment."
date: 2026-12-14
rubrique: gxp
lang: fr
tags: [GxP, CSV, GAMP 5, Annexe 11, Cloud]
points:
  - "Le cloud déplace le travail, jamais la responsabilité"
  - "Accord écrit, documentation montrable, accès aux données"
  - "La décision d'auditer se justifie par le risque"
---

Un métier arrive avec un outil SaaS déjà choisi, démonstration faite, budget prêt. La question qui tombe ensuite sur l'IT et la Qualité est toujours la même : qu'est-ce qu'on demande à l'éditeur, et jusqu'où va notre responsabilité quand le système tourne chez lui ?

La réponse courte tient en une phrase : le cloud déplace le travail, il ne déplace pas la responsabilité. Voici les dix questions que je pose avant signature, et le texte derrière chacune.

## Ce que le cadre demande déjà

Côté européen, le texte applicable est l'**annexe 11 d'EudraLex volume 4** (*Computerised Systems*), révision de janvier 2011. Sa **section 3** traite des fournisseurs et prestataires : des accords écrits sont nécessaires avec tout tiers qui fournit, configure, valide, maintient ou héberge un système informatisé BPF, et ces accords doivent préciser les responsabilités de chaque partie. La compétence et la fiabilité d'un fournisseur sont des facteurs clés du choix d'un produit ou d'un prestataire. La nécessité d'un audit, elle, se décide **sur la base d'une analyse de risque**. Et les informations de système qualité et d'audit relatives aux fournisseurs ou développeurs doivent être mises à disposition des inspecteurs sur demande.

Le **chapitre 7 d'EudraLex volume 4**, *Outsourced Activities* (révision 1, applicable depuis le 31 janvier 2013), complète le tableau pour toute activité sous-traitée. Un contrat écrit établit clairement les devoirs de chaque partie. Le donneur d'ordre (*contract giver*) reste **responsable en dernier ressort** de s'assurer que des processus existent pour maîtriser les activités sous-traitées ; il évalue la légalité, l'aptitude et la compétence du prestataire avant de sous-traiter, lui fournit les informations nécessaires, surveille sa performance et revoit les enregistrements. Le prestataire (*contract acceptor*) ne peut pas sous-traiter sans évaluation et accord préalables du donneur d'ordre, ni introduire de changement non autorisé susceptible d'affecter la qualité. Le contrat doit permettre au donneur d'ordre d'auditer les activités sous-traitées, y compris chez les sous-traitants approuvés.

Côté intégrité des données, le **MHRA** (*GxP Data Integrity Guidance and Definitions*, révision 1 de mars 2018) est le document le plus directement utile sur le cloud. Il vise explicitement les fournisseurs IT et prestataires, cloud inclus (SaaS, PaaS, IaaS), et demande d'être attentif au service fourni, à la **propriété, la récupération, la rétention et la sécurité** des données. Il demande de considérer la localisation géographique des données et l'impact des lois qui s'y appliquent.

Côté américain, le **21 CFR Part 11** est une réglementation, pas un guide. Son **§ 11.10(b)** exige la capacité de générer des copies exactes et complètes des enregistrements, sous forme lisible par l'humain **et** sous forme électronique, adaptées à l'inspection, la revue et la copie par la FDA. Son **§ 11.10(e)** veut des pistes d'audit conservées au moins aussi longtemps que les enregistrements concernés et disponibles pour revue et copie par la FDA. Nuance que la FDA a posée elle-même dans *Part 11 — Scope and Application* (2003) : elle y annonce une discrétion d'application sur ces deux points, tout en rappelant que les réglementations sous-jacentes continuent de s'appliquer. Une discrétion d'application n'efface pas l'exigence.

Deux repères de registre, à ne pas confondre. **GAMP 5** 2e édition (ISPE, 2022) **recommande** : son annexe M2 porte sur l'évaluation des fournisseurs (raisons de l'évaluation, conduite et rapport d'audit, acceptation ou rejet, actions correctives, ré-évaluation, audits conjoints et partagés, certification du fournisseur), et la 2e édition a étendu ces annexes de management à l'évaluation des prestataires cloud. Le guide **PIC/S PI 041-1**, *Good Practices for Data Management and Integrity in Regulated GMP/GDP Environments*, est en vigueur depuis le 1er juillet 2021. Enfin, un point de statut à écrire tel quel : la révision de l'annexe 11 est passée en consultation publique, et le projet va plus loin sur la surveillance des prestataires. Aucun texte révisé n'est publié à ce jour ; le plan de travail du groupe d'inspecteurs vise un texte final pour le quatrième trimestre 2026. Le texte opposable reste celui de janvier 2011 : vérifiez le statut en vigueur sur health.ec.europa.eu.

## Les dix questions

1. **Que couvre exactement l'accord écrit, et qui fait quoi ?** Hébergement, configuration, validation, maintenance, support : l'annexe 11 veut des responsabilités précisées, le chapitre 7 veut des devoirs clairement établis. Un contrat commercial qui parle de disponibilité et de licences, sans annexe qualité, ne répond ni à l'un ni à l'autre.

2. **Qu'est-ce qui reste à ma charge dans la validation ?** S'appuyer sur la qualification faite par l'éditeur est légitime, mais le donneur d'ordre reste responsable en dernier ressort. Ce qui ne se délègue jamais : l'usage prévu, les exigences, les tests de cet usage, la formation, les procédures.

3. **Quelle documentation puis-je montrer à un inspecteur ?** Pas « avez-vous de la documentation », mais : laquelle, sous quelle forme, dans quel délai, et avec quelle assistance de votre part pendant une inspection. L'annexe 11 demande que les informations de système qualité et d'audit soient disponibles sur demande.

4. **Où sont physiquement les données, et sous quelle juridiction ?** Le MHRA demande de considérer la localisation et les lois applicables. Une réponse du type « dans l'Union européenne » mérite la question suivante : dans quel pays, et qu'en est-il des sauvegardes et du support hors zone ?

5. **Qui possède les données, et comment les récupère-t-on ?** Propriété, format d'export, complétude, coût, délai, et ce qui se passe à la fin du contrat. Personne ne regarde ce point à la signature ; tout le monde le découvre trois ans plus tard.

6. **L'accès aux données, métadonnées et pistes d'audit est-il garanti dans les délais ?** Pour vous **et** pour l'autorité compétente sur demande. À confronter avec le § 11.10(b) si le système est dans le périmètre Part 11 : copies exactes et complètes, lisibles et électroniques.

7. **Qui change quoi, et avec quel accord ?** Dans un SaaS, les versions sont imposées. Le chapitre 7 interdit au prestataire d'introduire un changement non autorisé susceptible d'affecter la qualité : traduisez-le en préavis, en notes de version exploitables, en environnement de test disponible avant mise en production, et en droit de refus pour les changements à impact BPF.

8. **Qui sont les sous-traitants, et puis-je les auditer ?** Hébergeur, support offshore, sous-traitant d'infogérance. Le chapitre 7 impose votre évaluation et votre accord préalables à toute sous-traitance, et demande que le contrat permette l'audit des activités sous-traitées, y compris chez les sous-traitants approuvés.

9. **Sauvegarde, restauration, archivage : écrit et testé ?** Le MHRA demande que les dispositions de continuité d'activité figurent dans le contrat **et** soient testées, et que les responsabilités d'archivage et de lisibilité continue des données soient définies sur toute la durée de rétention. Un engagement de sauvegarde sans restauration démontrée ne vaut rien.

10. **Audit sur pièces, sur site, ou partagé ?** La décision se justifie par le risque, pas par l'habitude. GAMP 5 décrit la conduite d'audit, les audits conjoints et partagés et la certification du fournisseur : pour un éditeur qui refuse l'audit sur site, un questionnaire documenté plus un rapport d'audit tiers récent peuvent suffire, si l'analyse de risque le dit et si c'est écrit.

## Ce qui bloque en pratique

**Le questionnaire envoyé après la signature.** Les dix questions n'ont de valeur que tant qu'il reste un levier commercial. Après signature, un refus d'audit ou une absence d'export devient votre problème, pas celui de l'éditeur.

**La confusion entre certification et qualification.** Une certification ISO/IEC du prestataire renseigne sur son système de management ; elle ne vaut pas évaluation de votre usage ni qualification de votre instance. Elle alimente le dossier, elle ne le remplace pas.

**Le « c'est validé » du commercial.** Un éditeur ne valide pas votre système : il qualifie son produit et son infrastructure. La validation est l'adéquation à votre usage prévu, dans votre environnement, avec vos données. Ce point relève de votre Qualité, à confirmer avec elle.

## Par où commencer : six semaines

Semaines 1-2 : écrivez l'usage prévu et l'impact BPF en une page, puis classez le système. Sans cela, aucune des dix questions n'a de niveau de réponse attendu.

Semaines 3-4 : envoyez les dix questions à l'éditeur, par écrit, avec les pièces attendues. Notez les réponses manquantes, elles valent information.

Semaines 5-6 : tranchez la décision d'audit par l'analyse de risque, rédigez l'annexe qualité (responsabilités, accès aux données, changements, sous-traitants, continuité, rétention, sortie) et faites-la signer avec le contrat, pas après.

---

*Benjamin de Bruijne est Digital Technology SME dans un groupe biopharmaceutique belge. Il aide les équipes Labs, Production et Qualité à cadrer et valider leurs projets digitaux en environnement GxP. [Profil et disponibilité](/biopharma/).*
