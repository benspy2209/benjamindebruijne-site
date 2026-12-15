---
title: "Un CRM qui se remplit tout seul : automatiser le suivi commercial"
description: "Automatiser le suivi commercial d'une PME sans transformer le CRM en fichier ingérable : la méthode en six étapes, les règles et les pièges."
date: 2026-12-15
rubrique: automatisation
lang: fr
tags: [Automatisation, CRM, RGPD, PME, Prospection]
points:
  - "Un CRM se remplit par les traces, pas par la saisie"
  - "L'opposition au marketing direct se respecte sans discuter"
  - "Un score automatique trie, il ne décide jamais seul"
---

Un installateur me résume son suivi commercial en une phrase : les devis sont dans la boîte mail, les relances sont dans sa tête. Il a signé une douzaine de chantiers cette année et il est sûr d'en avoir laissé filer trois, sans savoir lesquels.

Le réflexe, à ce stade, est de prendre un CRM — un logiciel de gestion de la relation client — et d'y recopier tout le monde. Six semaines plus tard, le CRM est à moitié rempli, plus personne ne le met à jour, et les relances se font toujours de mémoire. L'outil n'était pas le problème : le remplir était devenu une corvée de plus, en concurrence avec le travail facturable.

Un CRM qui tient est un CRM que personne ne remplit à la main. Voici comment j'y arrive, et ce que le cadre belge impose au passage.

## Ce qui est vrai en 2026

**Prospecter par e-mail en Belgique est réglementé.** Le SPF Économie (economie.fgov.be), dans sa foire aux questions sur le spamming, rappelle que l'article XII.13, §1er du Code de droit économique interdit l'utilisation du courrier électronique à des fins de publicité sans le consentement préalable, libre, spécifique et informé du destinataire : c'est le principe d'opt-in. Le SPF décrit deux exceptions. La première vise vos propres clients, à trois conditions cumulatives : coordonnées obtenues directement lors d'une vente ou d'une prestation, publicité portant sur des produits ou services analogues, possibilité de refus offerte à la collecte. La seconde vise les destinataires personnes morales — un message adressé à une entreprise ne pouvant pas partir vers l'adresse personnelle d'un employé sans son consentement. Deux points pèsent lourd ici : la preuve du consentement incombe à l'expéditeur, et chaque message publicitaire doit comporter une adresse permettant de s'opposer. La page du SPF a quelques années ; le texte consolidé du livre XII est à vérifier avec votre conseil.

**Le RGPD encadre la fiche elle-même, pas seulement l'envoi.** Le règlement (UE) 2016/679, publié sur EUR-Lex, autorise un traitement fondé sur l'intérêt légitime du responsable (article 6, paragraphe 1, point f). La Cour de justice de l'Union européenne rappelle que l'article 6 énumère de façon exhaustive les motifs de licéité et doit recevoir une interprétation restrictive, et qu'un intérêt commercial peut en principe constituer un intérêt légitime, mais dans les limites du strict nécessaire et après pondération des intérêts en présence. L'article 13, paragraphe 1, point d) impose d'indiquer cet intérêt au moment de la collecte.

**L'opposition à la prospection est inconditionnelle.** L'article 21, paragraphe 2 du RGPD donne le droit de s'opposer à tout moment au traitement à des fins de prospection, y compris au profilage lié à celle-ci, sans motiver sa demande. L'Autorité de protection des données (autoriteprotectiondonnees.be) qualifie ce droit d'inconditionnel et écrit qu'il doit être pris en compte à tout moment, sans justification. L'article 21, paragraphe 4 exige qu'il soit porté à l'attention de la personne au plus tard lors de la première communication, de façon claire et séparée.

**Il existe un ordre de grandeur pour les durées.** La CNIL, en France, a publié un référentiel relatif à la gestion des activités commerciales et une foire aux questions associée : les données de prospects peuvent y être conservées trois ans à compter de leur collecte ou du dernier contact émanant du prospect, un clic sur un lien comptant comme contact alors que la simple ouverture d'un courriel ne devrait pas l'être. Pour les clients, elle court pendant la relation puis trois ans après sa fin. La CNIL recommande de garder au minimum trois ans les informations permettant de tenir compte d'une opposition. Durées indicatives, et une recommandation française n'est pas une obligation belge : à confirmer avec votre conseil.

## La méthode en six étapes

1. **Écrivez les trois questions auxquelles le CRM doit répondre.** En général : qui attend un devis, qui n'a pas répondu depuis plus de X jours, et combien je peux signer ce trimestre. Tout champ qui ne sert à aucune de ces réponses sort du formulaire de création. L'article 5, paragraphe 1, point c) du RGPD impose la minimisation, et la Cour de justice y voit une expression de la proportionnalité ; en pratique, c'est ce qui rend la fiche remplissable.

2. **Remplissez par les traces, jamais par la saisie.** Un formulaire de contact, un e-mail entrant sur l'adresse générique, un devis émis : chacun est une trace horodatée qui existe déjà. C'est elle qui crée la fiche, pas une personne. Chez un cabinet, la règle « tout e-mail d'un expéditeur inconnu crée une fiche *à qualifier* » a suffi à faire exister le CRM ; la qualification reste humaine.

3. **Une personne, un enregistrement.** Définissez une clé de rapprochement unique — l'adresse e-mail en minuscules, ou le numéro d'entreprise — et faites-la appliquer à l'import comme à la création automatique. Sans elle, le même prospect existe en trois exemplaires et reçoit trois relances. L'exactitude est un principe à part entière, à l'article 5, paragraphe 1, point d).

4. **Une seule place pour l'étape suivante.** Chaque fiche active porte deux informations : la prochaine action et sa date. L'automatisation ne fait qu'une chose — remonter chaque matin les fiches dont la date est dépassée. Pas d'e-mail parti tout seul vers un prospect : une liste, lue par quelqu'un, qui décide d'appeler ou de classer.

5. **Un score trie, il ne décide pas.** Donner des points à une fiche selon l'ancienneté, le montant du devis ou le secteur aide à ordonner les appels. Mais l'article 22 du RGPD donne le droit de ne pas faire l'objet d'une décision fondée exclusivement sur un traitement automatisé produisant des effets juridiques ou un impact significatif similaire. Dans son arrêt SCHUFA du 7 décembre 2023 (affaire C-634/21), la Cour de justice a jugé que l'établissement automatisé d'une valeur de probabilité peut constituer une telle décision lorsqu'un tiers en dépend de manière déterminante pour nouer ou rompre une relation contractuelle. Un score qui ordonne des appels n'est pas un score qui refuse automatiquement une offre. Si votre automatisation glisse du premier vers le second, c'est un point à confirmer avec votre conseil.

6. **Faites nettoyer le CRM par le CRM.** Inscrivez une durée de conservation par catégorie de contact, et faites tourner une tâche qui, chaque mois, sort de la prospection les fiches dormantes et signale celles qui approchent de l'échéance. Gardez la liste des oppositions à part : elle doit survivre à toute purge, sinon un contact qui s'était opposé réapparaît au prochain import. L'article 30 du RGPD impose un registre des activités de traitement, et l'article 5, paragraphe 2 met sur le responsable la charge de prouver qu'il respecte ces principes.

## Ce qui bloque en pratique

**Le fichier acheté ou récupéré.** Tentant, et risqué. Dans sa décision 25/2020, la Chambre contentieuse de l'Autorité de protection des données a retenu qu'une société ne pouvait pas valablement invoquer l'intérêt légitime pour prospecter une personne qui n'était pas son utilisateur et dont les coordonnées venaient d'un tiers, et a conclu à une violation de l'article 6.1.f. Un import massif ne se rattrape pas après coup.

**L'opposition enregistrée au mauvais endroit.** Un contact se désinscrit d'une newsletter ; l'outil d'envoi le note, le CRM l'ignore, et six semaines plus tard quelqu'un le rappelle. Un seul système a pris l'opposition en compte ; du point de vue de la personne — et de l'article 21 — elle ne l'a pas été. L'opposition vit sur la fiche, pas dans l'outil qui l'a reçue.

**Le CRM devenu deuxième source de vérité.** Si un montant existe à la fois dans la facturation et dans le CRM et que les deux divergent, l'équipe cesse de croire les deux. Décidez quel outil fait foi pour chaque donnée, et faites circuler l'information dans un seul sens.

## Par où commencer en deux semaines

Semaine 1 : écrivez les trois questions et les champs qui y répondent, puis branchez une seule trace — le formulaire du site, ou l'adresse générique — sur la création automatique de fiche *à qualifier*. Rédigez au passage la mention d'information de l'article 13 et le mécanisme d'opposition exigé par l'article 21, paragraphe 4.

Semaine 2 : ajoutez la prochaine action, sa date et la liste du matin. Reprenez à la main les trente derniers contacts pour vérifier que la clé de rapprochement ne crée pas de doublon. N'importez aucun fichier ancien tant que ces trente-là ne tournent pas proprement. Une corvée à la fois, avec quelqu'un qui valide.

---

*Benjamin de Bruijne est consultant digital et IA indépendant en Belgique. Il automatise les tâches répétitives des PME et met l'IA là où elle enlève une corvée précise. [Astérisme : l’IA dans vos process](https://asterisme.ai/).*
