---
title: "Intégrations entre outils : sept règles avant de brancher le premier flux"
description: "Connecter deux logiciels sans créer de panne invisible : sept règles de terrain, les pièges classiques et un premier flux en deux semaines."
date: 2026-12-08
rubrique: automatisation
lang: fr
tags: [Automatisation, Intégrations, RGPD, PME, Peppol]
points:
  - "Un flux sans journal est une panne invisible"
  - "Rejouer un flux ne doit jamais créer de doublon"
  - "Un contrat par outil qui voit vos données"
---

Un cabinet comptable a branché son outil de prise de rendez-vous sur sa facturation. Pendant six semaines, tout a marché. La septième, un client a reçu quatre fois la même facture, et personne n'a su dire depuis quand le flux tournait de travers.

C'est la particularité des intégrations : elles ne tombent pas en panne bruyamment. Un e-mail qui ne part pas, ça se voit. Un flux qui recopie deux fois la même ligne, ou qui s'arrête à 3 h du matin sur une erreur de réseau, ça ne se voit qu'au moment où un client ou un comptable vous le fait remarquer. Une intégration mal posée ne vous enlève pas une corvée : elle la remplace par une corvée de vérification, plus lente et plus stressante.

Voici les sept règles que j'applique avant de brancher quoi que ce soit.

## Ce qui est vrai en 2026

**Votre première intégration est peut-être déjà imposée.** Le portail officiel e-facture (SPF Finances, efacture.belgium.be) indique que depuis le 1er janvier 2026, les entreprises belges assujetties à la TVA doivent s'échanger des factures électroniques structurées, et que ces factures doivent pouvoir être envoyées et reçues via le réseau Peppol, sauf accord contraire des deux parties ; le format de référence est le Peppol BIS, conforme à la norme européenne EN 16931. OpenPeppol (peppol.org) décrit un réseau « à quatre coins » où chacun se raccorde une fois, via un prestataire accrédité, et atteint ensuite tous les autres participants. C'est ce qu'une bonne intégration fait : des données normalisées qui passent d'un logiciel à l'autre, sans relecture.

**Dès qu'un flux transporte des données personnelles, trois articles du RGPD entrent en jeu.** Le règlement (UE) 2016/679, publié sur EUR-Lex, prévoit à l'article 28 que le traitement effectué par un sous-traitant est régi par un contrat précisant l'objet, la durée, la nature et la finalité du traitement, les types de données et les catégories de personnes concernées, et qu'un sous-traitant ne peut en recruter un autre sans autorisation écrite préalable du responsable. La Commission européenne a adopté par la décision d'exécution (UE) 2021/915 des clauses contractuelles types pour ces contrats : un point de départ documenté plutôt qu'un contrat à rédiger de zéro.

**L'article 32 demande des mesures proportionnées au risque**, en tenant compte de l'état des connaissances et des coûts de mise en œuvre ; il cite en exemple le chiffrement et la pseudonymisation, la capacité à rétablir l'accès aux données en cas d'incident, et des tests réguliers de l'efficacité des mesures. L'article 30 impose un registre des activités de traitement. L'Autorité de protection des données (autoriteprotectiondonnees.be) écrit que les dispenses à cette obligation sont très limitées, recommande à tous les responsables et sous-traitants d'en tenir un même quand ce n'est pas strictement obligatoire, et ajoute que pour une PME avec un nombre limité de traitements, ce n'est pas une tâche insurmontable.

**Pour les journaux, il existe une référence chiffrée.** La CNIL, autorité française, a adopté le 14 octobre 2021 une recommandation relative aux mesures de journalisation : elle y recommande de conserver les journaux d'accès et d'actions des utilisateurs entre six mois et un an, et accepte jusqu'à trois ans dans les cas les plus courants quand le besoin est documenté. Une recommandation française n'est pas une obligation belge, mais elle donne un ordre de grandeur défendable. À confirmer avec votre conseil.

## Avant de brancher : trois décisions

**Règle 1 — nommer le système maître, donnée par donnée.** Pour chaque information qui va circuler, un seul outil détient la vérité. L'adresse du client : le CRM (l'outil de suivi commercial) ou la facturation, pas les deux. Le statut « payé » : la comptabilité. Le numéro de téléphone : l'outil où quelqu'un le corrige réellement. Cette liste tient sur une demi-page et règle à l'avance la plupart des disputes futures entre deux logiciels.

**Règle 2 — choisir une clé stable.** Deux systèmes ne se parlent que s'ils désignent la même chose par la même étiquette. Le nom du client ne convient pas : il change de casse, gagne une virgule, passe de « SPRL » à « SRL ». Le numéro d'entreprise ou l'identifiant interne du système maître, oui. Et cette clé doit être stockée des deux côtés, dans un champ prévu pour elle.

**Règle 3 — décider du sens et de la fréquence, et les écrire.** Un sens unique (A écrit dans B) est bien plus simple à dépanner qu'un double sens. Pour la fréquence, demandez à quoi sert le délai : si personne ne regarde avant le lendemain matin, un passage de nuit suffit, et il se surveille mieux qu'un déclenchement à chaque clic.

## Un exemple : devis accepté, facture créée

Un installateur veut qu'un devis accepté crée la facture, sans ressaisie. Le système maître du devis est l'outil commercial ; celui de la facture, la comptabilité. La clé est le numéro de devis, recopié dans une référence de la facture. Le sens est unique : le commercial écrit vers la comptabilité, jamais l'inverse. Le déclencheur est un seul changement d'état, « accepté ». Le flux tourne toutes les heures et vérifie d'abord si une facture porte déjà ce numéro de devis. S'il en trouve une, il ne fait rien et l'écrit dans son journal. Cette dernière phrase est la moitié du travail.

## Quand ça tourne : quatre règles

**Règle 4 — un flux doit pouvoir être rejoué sans créer de doublon.** C'est l'idempotence : passer deux fois le même message produit le même résultat qu'une fois. En pratique, on cherche avant d'écrire, sur la clé stable. Tous les flux sont rejoués un jour, après une coupure ou une reprise manuelle ; ceux qui n'ont pas prévu ce cas envoient quatre fois la même facture.

**Règle 5 — journaliser chaque passage, succès compris.** Date, nombre d'éléments lus, créés, ignorés, en erreur, et l'identifiant des éléments concernés. Un flux qui ne journalise que ses erreurs ne vous dit pas qu'il n'a rien traité depuis onze jours. La durée de conservation se fixe sur une référence écrite, comme la recommandation de la CNIL citée plus haut.

**Règle 6 — prévoir l'échec autant que le succès.** Un réseau qui coupe, un outil en maintenance, un champ obligatoire vide : ce sont des événements normaux. Trois réessais espacés, puis mise de côté dans une file d'erreurs, puis un message à une personne nommée. Et une règle simple : en cas de doute, le flux s'arrête, il n'invente pas.

**Règle 7 — inscrire le flux au registre, avec son contrat.** Dès qu'un outil tiers voit passer des données personnelles, il agit comme sous-traitant : contrat de l'article 28, vérification de ses propres sous-traitants, lieu d'hébergement, et une entrée au registre de l'article 30. Une ligne par flux : quoi, d'où, vers où, quelles données, quel outil au milieu, qui est responsable chez vous.

## Ce qui bloque en pratique

**Les deux outils se croient maîtres.** Chacun corrige l'autre et la donnée oscille entre deux valeurs, sans que personne comprenne pourquoi. C'est la règle 1 qui n'a pas été écrite.

**L'éditeur change quelque chose sans vous le dire.** Un champ renommé, une version d'interface retirée : le flux casse un mardi matin. On ne l'évite pas, on le détecte — par la règle 5, en surveillant l'absence de passage réussi autant que les erreurs.

**Personne ne lit le journal.** Un journal que personne ne regarde équivaut à pas de journal. Une revue de cinq minutes le lundi, dans l'agenda de quelqu'un : combien de passages, combien d'erreurs, quoi dans la file.

## Par où commencer : deux semaines

Semaine 1 : choisissez un seul flux, celui de la corvée la plus répétitive, et écrivez une page. Le système maître de chaque donnée, la clé stable, le sens, le déclencheur, la fréquence, ce que fait le flux quand il échoue, qui reçoit le message. Vérifiez aussi votre raccordement Peppol sur efacture.belgium.be : si des factures passent encore à la main, c'est ce flux-là qui mérite la première place.

Semaine 2 : faites tourner le flux en lecture seule, qui journalise ce qu'il aurait écrit sans rien écrire. Comparez son journal à la réalité sur une vingtaine de cas, dont deux que vous savez problématiques. Puis activez l'écriture, gardez la revue du lundi, et ne branchez pas le deuxième flux avant que le premier ait tourné un mois sans surprise. Une corvée à la fois, avec quelqu'un qui valide.

---

*Benjamin de Bruijne est consultant digital et IA indépendant en Belgique. Il automatise les tâches répétitives des PME et met l'IA là où elle enlève une corvée précise. [Astérisme : l’IA dans vos process](https://asterisme.ai/).*
