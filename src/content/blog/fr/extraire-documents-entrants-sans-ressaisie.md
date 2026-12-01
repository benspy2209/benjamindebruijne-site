---
title: "Documents entrants : extraire les données sans les ressaisir"
description: "Factures fournisseurs, bons de livraison, relevés : quoi extraire, comment contrôler, et ce que Peppol vous enlève déjà depuis 2026."
date: 2026-12-01
rubrique: automatisation
lang: fr
tags: [Automatisation, Documents, Peppol, RGPD, PME]
points:
  - "Peppol enlève la ressaisie des factures, pas du reste"
  - "Six champs par type de document, pas vingt"
  - "Un seuil de confiance, une file de contrôle, un humain"
---

Un installateur reçoit une trentaine de documents par semaine : factures de grossistes, bons de livraison signés sur le chantier, relevés de son terminal de paiement. Tout atterrit dans un classeur, puis dans un tableur, recopié à la main le dimanche soir.

La ressaisie est la corvée la plus facile à automatiser, et celle où une erreur se voit le moins. Un montant mal lu ne fait rien planter : il entre dans la comptabilité et ressort trois mois plus tard dans un rapprochement bancaire qui ne tombe pas juste. Un flux d'extraction se juge donc moins sur ce qu'il lit que sur ce qu'il refuse de laisser passer tout seul.

## Ce qui est vrai en 2026

**Une partie de la ressaisie a disparu par la loi.** Le portail officiel e-facture (SPF Finances, efacture.belgium.be) l'indique : depuis le 1er janvier 2026, les entreprises belges assujetties à la TVA doivent s'échanger des factures électroniques structurées, qui passent directement d'un logiciel à l'autre. Un PDF envoyé par e-mail ne suffit plus. Le format est le Peppol BIS, conforme à la norme européenne EN 16931. Le même portail précise que les factures sortantes vers des clients particuliers ne sont pas visées par l'obligation, mais qu'il faut pouvoir **recevoir** des factures structurées de ses fournisseurs. Des régimes particuliers existent, notamment les opérations exemptées par l'article 44 du Code de la TVA ; une tolérance ciblée reste en vigueur pour le self-billing jusqu'au 30 juin 2026 inclus. Vérifiez votre cas sur efacture.belgium.be.

**Ce que le réseau fait à votre place.** OpenPeppol (peppol.org) décrit un réseau « à quatre coins » : acheteurs et fournisseurs se raccordent une fois, via n'importe quel prestataire accrédité, et échangent ensuite des documents normalisés avec tous les autres participants. Traduit en langage de terrain : une facture structurée arrive dans votre logiciel sous forme de **données**, pas d'image. Il n'y a rien à lire et rien à corriger.

**Ce que ça ne couvre pas.** Tout le reste : bons de livraison, notes de frais, contrats, relevés, factures de fournisseurs étrangers, pièces encore reçues en PDF faute d'être dans le périmètre. Et l'archivage ne bouge pas. Le portail e-facture écrit que les règles d'archivage ne changent pas, et rappelle que l'authenticité de l'origine, l'intégrité du contenu et la lisibilité d'une facture doivent être assurées depuis son émission jusqu'à la fin de sa période de conservation. Sur la **durée** exacte, je n'ai pas trouvé de confirmation explicite sur les pages officielles consultées : une présentation du SPF Finances mentionne sept ans pour les pièces justificatives, sans viser l'article 60 du Code de la TVA. À confirmer avec votre comptable.

## Trier avant d'extraire : trois piles

Avant de brancher un outil, j'étale un mois de documents reçus sur une table, en trois piles.

**Pile 1 — déjà structuré.** Les factures arrivées par Peppol. Rien à extraire : un raccordement à vérifier. Si cette pile est vide alors que vos fournisseurs sont belges et assujettis, le chantier n'est pas l'extraction, c'est la réception.

**Pile 2 — répétitif et stable.** Le même grossiste, le même format, chaque semaine. C'est là que l'extraction est rentable : le volume est là, la forme ne bouge pas, et vous connaissez l'allure normale du document.

**Pile 3 — rare ou unique.** Un contrat, un courrier d'avocat, une pièce de litige. Deux par mois. Automatiser coûte plus cher que la corvée, et c'est là qu'une erreur de lecture fait le plus de dégâts. Cette pile reste humaine.

Dans les cas que je vois, la pile 2 pèse l'essentiel du volume pour trois ou quatre types de documents. C'est tout le périmètre du premier chantier.

## Six champs, pas vingt

L'erreur classique est de tout extraire parce que l'outil le propose. Pour une facture d'achat, six champs suffisent à faire disparaître la ressaisie : fournisseur et son numéro de TVA, numéro de facture, date, total hors TVA, montant de TVA, total à payer. Plus une référence de commande quand elle existe.

Les lignes de détail, les codes articles, les remises : plus tard. Elles multiplient les cas particuliers et déplacent la corvée au lieu de la supprimer. Quand les six champs tournent sans surprise depuis deux mois, on en rediscute.

## La méthode, étape par étape

1. **Un seul point d'entrée.** Une adresse e-mail dédiée, ou un dossier unique. Tant que les pièces arrivent sur trois boîtes personnelles, aucune automatisation ne tiendra.
2. **Classer avant d'extraire.** Quel type de document, de quel fournisseur ? Un document mal classé produit une extraction parfaite au mauvais endroit : l'erreur la plus difficile à repérer ensuite.
3. **Extraire les champs décidés, avec un indice de confiance par champ.** Un outil incapable de dire « ce montant, je l'ai lu à 60 % » ne se contrôle pas.
4. **Rapprocher de ce que vous savez déjà.** Le fournisseur existe-t-il dans votre liste ? Le total correspond-il au bon de commande ? La TVA est-elle cohérente avec le hors TVA ? Un bon rapprochement vaut mieux qu'une lecture parfaite.
5. **Une file de contrôle, pas une alerte.** Ce qui échoue à un seuil ou à un test de cohérence part dans une liste que quelqu'un vide chaque matin. Un mail d'alerte se perd ; une file se vide.
6. **Écrire dans la comptabilité après le contrôle**, en gardant le document d'origine lié à l'écriture, lisible et intact.
7. **Mesurer trois chiffres** : la part passée sans intervention, la part corrigée dans la file, et les erreurs arrivées jusqu'en comptabilité. Seul le troisième compte vraiment.

## Les données personnelles passent par là

Un bon de livraison porte un nom de signataire ; une note de frais un nom, une date, un lieu. Le RGPD (règlement (UE) 2016/679, EUR-Lex) s'applique, et deux articles suffisent à cadrer le sujet.

L'article 5, paragraphe 1, point c) pose la minimisation : les données doivent être adéquates, pertinentes et limitées à ce qui est nécessaire au regard des finalités. C'est un argument de plus pour les six champs — ce qu'on n'extrait pas, on ne le conserve pas.

L'article 28 encadre le recours à un prestataire. Un outil d'extraction externe est un sous-traitant : il faut un contrat qui fixe l'objet, la durée, la nature et la finalité du traitement, les types de données et les catégories de personnes concernées, le traitement sur instruction documentée, la suppression ou la restitution des données en fin de prestation, et la mise à disposition des informations nécessaires aux audits. L'Autorité de protection des données (APD) ajoute trois précisions utiles : l'obligation contractuelle pèse sur les deux parties, les garanties du prestataire se vérifient avant la mise en place de la sous-traitance et pendant celle-ci, et un sous-traitant ne peut pas recourir à un sous-traitant ultérieur sans votre autorisation écrite préalable — point à relire dans les conditions de l'outil.

## Ce qui bloque en pratique

**On extrait trop, trop tôt.** Vingt champs dès la première semaine, et une file de contrôle plus longue que la saisie manuelle. Le flux est abandonné au bout d'un mois, et la conclusion qui reste est fausse : « ça ne marche pas ».

**Il n'y a pas de file de contrôle.** L'outil écrit directement dans la comptabilité, avec un taux de lecture annoncé très haut. Quelques pour cent d'erreurs silencieuses dans des écritures, c'est pire que la ressaisie : on ne sait plus lesquelles.

**Le lien avec l'original se perd.** Les données sont dans le système, le PDF dans un dossier daté que plus personne ne retrouve. Le jour d'un contrôle, c'est le document qui compte.

## Par où commencer en deux semaines

Semaine 1 : étalez un mois de documents, faites les trois piles, comptez. Vérifiez d'abord que la réception Peppol fonctionne : la pile 1 ne demande aucun développement. Choisissez **un** type de document dans la pile 2 et écrivez ses six champs sur une feuille.

Semaine 2 : faites passer trente documents déjà traités, dont vous connaissez les bonnes valeurs, et comparez champ par champ. Fixez le seuil au-dessus duquel une pièce passe seule, installez la file de contrôle, et laissez tourner avant d'ajouter le deuxième type. Une corvée à la fois, avec quelqu'un qui valide.

---

*Benjamin de Bruijne est consultant digital et IA indépendant en Belgique. Il automatise les tâches répétitives des PME et met l'IA là où elle enlève une corvée précise. [Astérisme : l’IA dans vos process](https://asterisme.ai/).*
