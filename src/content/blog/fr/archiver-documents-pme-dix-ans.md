---
title: "Archiver ses documents : dix ans, et sans y penser"
description: "Dix ans de conservation, trois garanties à tenir, un contrôleur qui télécharge : comment automatiser le classement dans une PME belge."
date: 2026-12-22
rubrique: automatisation
lang: fr
tags: [Automatisation, Archivage, Facturation, PME, Belgique]
points:
  - "Dix ans pour les factures, le compteur part du 1er janvier"
  - "Trois garanties : identité, intégrité, lisibilité"
  - "Classer à l'arrivée, pas au moment du contrôle"
---

Un cabinet comptable me raconte une matinée perdue : un client reçoit un courrier de contrôle, et il faut retrouver trente-deux factures d'un fournisseur sur trois exercices. Elles existent, quelque part. Dans une boîte mail, dans un logiciel de facturation dont l'abonnement a changé, et dans un dossier partagé où le même document apparaît trois fois sous trois noms différents.

Personne n'avait rien perdu. Simplement, personne n'avait jamais classé à l'arrivée. L'archivage est la corvée la plus facile à automatiser et la plus facile à remettre à plus tard, parce qu'elle ne fait mal que le jour où on en a besoin.

## Ce qui est vrai en 2026

Le SPF Finances est net sur la durée. Sa page « Comptabilité et facturation » indique que les factures, les copies de factures, les journaux et les autres documents doivent être conservés **dix ans**. Le point de départ compte autant que la durée : pour les factures et les autres documents, le délai court à partir du **1er janvier de l'année qui suit la date de délivrance** ; pour les journaux, à partir de l'année qui suit leur clôture. Une facture de mars 2026 est donc à garder jusqu'à fin 2036, pas jusqu'en mars 2036.

Côté impôt des sociétés, le même SPF Finances décrit une règle parallèle : les documents comptables se conservent jusqu'à l'expiration du dixième exercice comptable qui suit la période imposable.

Attention à une confusion fréquente : **le délai de conservation n'est pas le délai de contrôle**. La page « Contrôle » du SPF Finances décrit, en TVA, un délai général de trois ans, porté à quatre ans en cas de déclaration tardive ou absente, étendu à sept ans dans certains cas, et jusqu'à dix ans en cas de fraude ou d'intention de nuire (article 81bis du Code de la TVA). Autrement dit : vous gardez dix ans, mais l'administration ne remonte pas dix ans en temps normal. Si votre situation se joue sur un de ces délais, faites-la confirmer par votre comptable : c'est un point d'interprétation.

Enfin, depuis l'arrivée de la facture électronique structurée, une question revient : est-ce que ça change l'archivage ? Le portail officiel efacture.belgium.be répond non — les règles d'archivage ne changent pas. Ce qui change, c'est la matière : vous recevez désormais des fichiers, pas des feuilles.

## Les trois garanties, en clair

Le même portail résume ce qu'une facture doit garantir, quelle que soit sa forme, papier, PDF ou structurée : l'**identité du fournisseur**, l'**absence de modification du contenu**, et une **lecture claire**, sur papier ou à l'écran. Et il précise la fenêtre : ces trois garanties doivent tenir depuis l'émission de la facture jusqu'à la fin de sa période de conservation.

C'est cette phrase qui doit guider votre classement. Garder une capture d'écran d'une facture n'est pas garder la facture. Pour une facture structurée, la bonne pratique est simple : conserver **le fichier d'origine** et la version lisible qui va avec, pas l'une à la place de l'autre.

Le portail ajoute un point que les dirigeants entendent rarement : la sécurité d'une facture dépend de la technologie utilisée, des contrôles internes de l'entreprise et des accords entre les parties. Il n'y a pas de « format légal » magique à cocher. Il y a une organisation à tenir.

Dernier élément, concret celui-là. Pour les documents conservés sous forme électronique, le SPF Finances indique que le contrôleur TVA peut accéder aux fichiers, les télécharger et s'en faire remettre des copies dans le format de son choix. Il peut aussi demander un fichier BE SAF-T, que l'entreprise télécharge via MyMinfin. Votre archivage n'a donc pas à être beau : il doit être **lisible par quelqu'un d'autre que vous**.

## La méthode, étape par étape

1. **Lister les flux, pas les dossiers.** Où arrivent vos documents ? Boîte mail générale, point d'accès Peppol, logiciel de facturation, terminal de paiement, plateforme sociale, courrier papier scanné. Six à dix flux, rarement plus. Tant que cette liste n'existe pas, toute automatisation classe une partie du réel.
2. **Un seul endroit de dépôt.** Un dossier racine, une arborescence courte : année, puis type de document, puis mois. Trois niveaux suffisent. Chaque niveau supplémentaire est un endroit de plus où un document peut se cacher.
3. **Un nom de fichier normalisé.** Date au format AAAA-MM-JJ, émetteur, numéro de pièce, montant. Un nom qui se trie tout seul et se cherche en trois lettres vaut mieux qu'un système de tags que personne ne remplit.
4. **Automatiser le dépôt à l'arrivée.** Une règle de boîte mail qui copie les pièces jointes dans le dossier du mois. Un export planifié depuis le logiciel de facturation. Une copie du flux reçu par votre point d'accès. Le principe : le document est classé avant d'être regardé, pas après.
5. **Un index consultable.** Une ligne par pièce : date, émetteur, numéro, montant, type, chemin du fichier. Un tableur suffit au début. C'est l'index, pas l'arborescence, qui répond en deux minutes à « retrouvez-moi les factures de ce fournisseur sur trois ans ».
6. **Des sauvegardes testées.** Le RGPD, à son article 32, paragraphe 1, points b) et c), demande de garantir la disponibilité et la résilience des systèmes, et de disposer de moyens de rétablir l'accès aux données dans des délais appropriés après un incident. La CNIL, l'autorité française de protection des données, recommande dans son guide sécurité d'avoir plusieurs copies dont une sur un site distinct, d'en isoler une hors ligne, de la chiffrer, et surtout de tester la restauration. Ce sont des recommandations, pas une obligation chiffrée : l'obligation, c'est le résultat.
7. **Une purge datée.** Pour chaque type de document, une échéance de suppression. Les pièces soumises aux dix ans attendent ; les autres non.

## Ce qui bloque en pratique

**L'archivage « dans le logiciel ».** Tant que l'abonnement tourne, tout va bien. Le jour où il s'arrête, ou qu'un outil est remplacé, l'accès part avec. Un export régulier vers votre dossier racine coûte quelques minutes par mois et vous rend propriétaire de vos pièces.

**La sauvegarde jamais testée.** C'est le point que je vois échouer le plus souvent, et c'est aussi celui que la CNIL met en avant : ne jamais vérifier ses sauvegardes, c'est découvrir le jour de l'incident qu'elles sont inexploitables. Une restauration d'essai par trimestre, sur un seul dossier, suffit à savoir.

**La purge oubliée.** Le RGPD pose, à l'article 5, paragraphe 1, point e), un principe de limitation de la conservation : les données personnelles ne sont gardées sous une forme permettant l'identification que le temps nécessaire aux finalités du traitement. La CNIL rappelle que le règlement ne fixe aucune durée chiffrée et que la durée ne peut pas être indéfinie. Et la Cour de justice de l'Union européenne, dans l'affaire C-340/21, a jugé que c'est au responsable du traitement de prouver le caractère approprié de ses mesures de sécurité. Un archivage qui grossit indéfiniment n'est pas prudent : c'est un dossier de plus à défendre.

## Par où commencer, en deux semaines

Semaine 1 : la liste des flux, l'arborescence à trois niveaux et la règle de nommage, écrites sur une page. Puis un rattrapage limité : l'exercice en cours, pas dix ans d'histoire.

Semaine 2 : deux automatismes, pas cinq. Le dépôt automatique des pièces jointes de la boîte mail, et l'export mensuel du logiciel de facturation. Ajoutez une sauvegarde sur un site distinct et faites un test de restauration. À la fin de ces deux semaines, un contrôle ne vous coûtera plus une matinée.

---

*Benjamin de Bruijne est consultant digital et IA indépendant en Belgique. Il automatise les tâches répétitives des PME et met l'IA là où elle enlève une corvée précise. [Astérisme : l’IA dans vos process](https://asterisme.ai/).*
