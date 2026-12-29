---
title: "Facture électronique : préparer 2030 sans refaire le chantier"
description: "L'obligation belge est en place depuis janvier 2026. Ce que la directive européenne ViDA ajoute en 2030, et les décisions à prendre maintenant."
date: 2026-12-29
rubrique: automatisation
lang: fr
tags: [Automatisation, Facturation, Peppol, TVA, Belgique]
points:
  - "Depuis 2026, la facture structurée circule sur Peppol"
  - "En 2030, l'UE ajoute une déclaration par transaction"
  - "Ce qui compte maintenant : la qualité des données"
---

Depuis janvier, une entreprise belge assujettie à la TVA envoie et reçoit ses factures entre professionnels dans un format structuré. Beaucoup de dirigeants considèrent le sujet comme réglé : le logiciel a été mis à jour, les factures partent, on n'en parle plus.

C'est réglé pour l'obligation belge. Ça ne l'est pas pour ce qui suit. L'Union européenne a adopté en mars 2025 un paquet qui ajoute, à l'horizon 2030, une déclaration par transaction pour les opérations transfrontalières. Les décisions prises maintenant — par où passent les factures, quelles données sortent du logiciel, où le fichier est archivé — décident si ce rendez-vous sera un non-événement ou un deuxième chantier.

## Ce qui est vrai en 2026

**L'obligation belge est entrée en vigueur le 1er janvier 2026.** Le portail officiel e-facture (efacture.belgium.be) indique que les entreprises belges assujetties à la TVA doivent, depuis cette date, utiliser entre elles des factures électroniques structurées. La facturation vers le secteur public (B2G) s'applique, elle, depuis le 1er mars 2024.

**Une facture électronique n'est pas un PDF.** Le même portail décrit le format attendu : une facture structurée, échangeable via le réseau Peppol, au format Peppol BIS, qui suit la norme européenne EN 16931. Une facture envoyée en PDF par courriel n'entre pas dans cette définition. Il reste possible de s'écarter du réseau Peppol, mais seulement si les deux parties en conviennent.

**Tout n'est pas couvert.** Les factures vers des particuliers (B2C) ne le sont pas, pas plus que la facturation internationale : le PDF y reste valable. Certaines catégories sont par ailleurs dispensées de l'obligation d'émettre — le portail cite notamment les assujettis en faillite, les non-établis sans établissement stable en Belgique et les assujettis soumis au régime forfaitaire de l'article 56 du Code de la TVA — avec une échéance de fin annoncée au plus tard au 1er janvier 2028.

**Le réseau a une mécanique précise.** OpenPeppol (peppol.org) décrit un modèle à quatre coins : chaque entreprise passe par un point d'accès certifié, et un seul suffit pour envoyer et recevoir. Le point d'accès émetteur interroge les annuaires du réseau pour trouver celui du destinataire et vérifier ce qu'il sait recevoir, puis transmet le document via le protocole AS4. Peppol BIS Billing 3.0 est la version que tout destinataire doit au minimum accepter, et le point d'accès émetteur valide les messages sortants avant envoi.

**Le paquet européen est adopté, pas en projet.** La directive (UE) 2025/516 du Conseil du 11 mars 2025 modifie la directive TVA 2006/112/CE « en ce qui concerne les règles relatives à la TVA à l'ère numérique ». Elle a été publiée au Journal officiel le 25 mars 2025, avec le règlement 2025/517 et le règlement d'exécution 2025/518. La Commission (taxation-customs.ec.europa.eu) estime que l'ensemble pourrait permettre aux États membres de percevoir jusqu'à 18 milliards d'euros de TVA supplémentaires par an sur dix ans, dont 11 milliards attribués aux mesures contre la fraude.

**Une conséquence s'applique déjà.** L'article 232 réécrit prévoit que l'émission d'une facture électronique conforme à la norme européenne, adressée à un assujetti ou à une personne morale non assujettie, n'est plus soumise à l'acceptation du destinataire. Le considérant 12 en donne la raison : la facture électronique ne peut pas devenir la méthode par défaut si le destinataire peut la refuser. Les formats non conformes et le papier, eux, restent soumis à acceptation, sauf décision contraire de l'État membre.

## Ce que la déclaration numérique ajoutera

À partir du 1er juillet 2030, selon la page ViDA de la Commission, les opérations transfrontalières entre entreprises basculent dans un régime de déclaration numérique quasi en temps réel, construit sur la facture électronique.

Trois changements concrets, tels que les textes les décrivent :

- **Les états récapitulatifs disparaissent.** Le listing intracommunautaire, déclaré par période, laisse place à une transmission de données opération par opération, que la directive présente comme plus détaillée et plus rapide.
- **Le délai d'émission se resserre.** Le considérant 10 fixe à dix jours après le fait générateur le délai d'émission de la facture pour les opérations transfrontalières. Le nouvel article 263 ajoute un délai de transmission des données, de l'ordre de quelques jours selon le texte consulté sur EUR-Lex.
- **Les données demandées s'élargissent.** La directive impose de fournir des données supplémentaires, dont les coordonnées bancaires, pour permettre de suivre les flux financiers autant que les flux de marchandises.

Deux nuances à garder en tête. D'abord, le calendrier est échelonné et certaines modifications d'articles sont rattachées au 1er juillet 2029 dans les tables de concordance d'EUR-Lex, d'autres au 1er juillet 2030 : vérifiez la date applicable à votre cas dans le texte publié. Ensuite, le 1er janvier 2035 n'est pas une date de bascule générale, mais l'échéance à laquelle les États membres disposant déjà d'une déclaration nationale en temps réel doivent aligner leur système sur le modèle européen. À partir du 1er juillet 2030, la directive permet par ailleurs aux États membres de conditionner la déduction de la TVA en amont à la détention d'une facture électronique.

## La méthode, en six étapes

1. **Sachez par où passent vos factures.** Nommez votre point d'accès, qui gère le contrat, et ce que vous récupérez si vous changez de logiciel. Beaucoup de PME ne savent pas répondre : le prestataire a été activé par le comptable, et personne n'a noté lequel.
2. **Nettoyez les identifiants avant d'automatiser.** Numéro de TVA valide, identifiant Peppol du client, référence de commande quand l'acheteur l'exige. Une facture structurée est rejetée pour une donnée manquante, là où un PDF serait passé.
3. **Traitez la réception, pas seulement l'envoi.** Désignez la personne qui ouvre le flux entrant chaque matin et ce qu'elle fait d'un rejet. Un installateur qui facture correctement mais ne regarde jamais ses factures d'achat entrantes a déplacé le problème, il ne l'a pas résolu.
4. **Automatisez le rapprochement, gardez la validation humaine.** Facture entrante structurée, rapprochement avec la commande, écriture proposée en comptabilité, validation par une personne. L'avantage du format structuré est là : il n'y a plus rien à ressaisir.
5. **Prenez le cas transfrontalier maintenant.** Si vous facturez des clients établis dans d'autres États membres, listez-les, vérifiez que vous savez émettre dans un délai court et que vos données bancaires sont correctes dans le logiciel. C'est exactement ce que 2030 demandera.
6. **Archivez le fichier structuré.** Le document qui fait foi est le fichier, pas son aperçu lisible. Vérifiez que votre outil conserve l'original et qu'il est exportable sans l'abonnement.

## Ce qui bloque en pratique

**Confondre « on envoie des PDF » et « on est conforme ».** C'est le malentendu le plus fréquent. L'écart au réseau Peppol existe, mais il suppose l'accord des deux parties ; ce n'est pas le régime par défaut.

**Le point d'accès reste un impensé.** Tant que tout fonctionne, personne ne sait qui il est. Le jour d'un rejet en série ou d'un changement de logiciel, la question devient urgente. Écrivez-le une fois, dans une page.

**Croire qu'une dispense est définitive.** Les catégories dispensées d'émission le sont pour un temps, avec une échéance annoncée au plus tard début 2028. Construire son organisation sur une dispense revient à programmer le chantier deux ans plus tard.

## Par où commencer, en deux semaines

Semaine 1 : écrivez une page qui répond à quatre questions — quel logiciel émet, quel point d'accès transporte, qui surveille les factures entrantes, où sont stockés les fichiers structurés. Testez une facture vers un client et une facture reçue d'un fournisseur, de bout en bout.

Semaine 2 : prenez la liste de vos clients assujettis dans d'autres pays de l'Union et vérifiez, pour chacun, que les données d'identification sont complètes. Puis automatisez une seule chose : le rapprochement des factures d'achat entrantes avec vos commandes, validation humaine comprise. Le reste suivra ; ce point précis est celui qui fait gagner des heures chaque mois, et c'est aussi celui qui vous mettra en position d'absorber 2030 sans rien refaire.

Pour toute question d'interprétation — périmètre exact de l'obligation, dispense applicable, régime d'une opération transfrontalière — faites confirmer le texte en vigueur par votre comptable ou votre conseil.

---

*Benjamin de Bruijne est consultant digital et IA indépendant en Belgique. Il automatise les tâches répétitives des PME et met l'IA là où elle enlève une corvée précise. [Astérisme : l’IA dans vos process](https://asterisme.ai/).*
