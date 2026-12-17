---
title: "Réversibilité : ce qu'il faut pouvoir récupérer avant d'en avoir besoin"
description: "Domaine, hébergement, code, données, contrats, documentation : les six accès à tenir pour quitter un prestataire ou un outil sans perdre son produit."
date: 2026-12-17
rubrique: construire
lang: fr
tags: [Construire, Réversibilité, RGPD, PME, Belgique]
points:
  - "Le domaine et l'hébergement au nom de l'entreprise"
  - "Un export jamais rechargé ne prouve rien"
  - "La clause de sortie s'écrit avant la signature"
---

Un dirigeant m'appelle parce que son prestataire ne répond plus depuis six semaines. Le site tourne, l'application de devis tourne, et personne chez lui ne sait où sont le nom de domaine, les sauvegardes ni le code.

Ce n'est presque jamais un litige. C'est une boîte mail devenue inaccessible, un indépendant qui change de métier, un outil qui ferme son offre. La question n'est pas de se méfier de quelqu'un : c'est de savoir ce que vous pourriez récupérer demain matin, sans l'aide de personne.

## Ce qui est vrai en 2026

**La dépendance est devenue la norme.** Statbel (statbel.fgov.be, enquête TIC auprès des entreprises) indique pour son édition 2025 que trois entreprises belges sur cinq achètent des services informatiques en nuage, et neuf sur dix parmi celles de plus de 250 salariés. Autrement dit : la majorité des sites et des applications métier tournent chez quelqu'un d'autre, sous un contrat.

**Changer de fournisseur de services cloud est désormais encadré.** Le règlement (UE) 2023/2854, dit règlement sur les données (texte officiel sur eur-lex.europa.eu), est applicable depuis le **12 septembre 2025**. Son chapitre VI porte sur le changement de services de traitement de données : il oblige les fournisseurs à lever les obstacles, y compris contractuels, qui empêchent un client de partir. L'article 25 fixe des bornes de temps qui méritent d'être connues : un délai de préavis pour engager la migration **plafonné à deux mois**, une période de transition d'au maximum **30 jours civils** pendant laquelle le contrat reste applicable et le fournisseur doit assister le client, et une période de récupération des données d'au moins 30 jours civils après la transition. Si ces 30 jours sont techniquement impossibles, le fournisseur doit le notifier dans les 14 jours ouvrables suivant la demande, le motiver, et proposer une période alternative pouvant aller jusqu'à sept mois.

**Les frais de sortie sont en voie de disparition.** Le même règlement prévoit leur suppression progressive : à partir du **12 janvier 2027**, aucun frais de changement de fournisseur ne peut être imposé pour le processus de migration, frais de transfert de données sortantes compris. Les frais de service courants, eux, restent dus. Nuance à écrire telle quelle : une proposition de modification du règlement a été présentée par la Commission (référence COM(2025) 837 sur eur-lex.europa.eu) et je n'ai pas pu confirmer son statut ni son contenu final ; vérifiez le texte en vigueur sur eur-lex.europa.eu avant de vous appuyer sur une exemption.

**La fin d'un traitement de données, elle, est réglée depuis 2018.** Le règlement (UE) 2016/679 (RGPD) impose à son article 28 un contrat écrit avec chaque sous-traitant — et votre hébergeur, votre prestataire et l'éditeur de votre outil en ligne en sont. L'Autorité de protection des données (autoriteprotectiondonnees.be) rappelle que ce contrat est toujours obligatoire, que les mentions de l'article 28.3 doivent figurer dans le contrat lui-même et non dans une annexe à la valeur juridique incertaine, qu'un sous-traitant ne peut en recruter un autre sans votre accord préalable, et que vous restez responsable quoi qu'il arrive. Sur la sortie, le considérant 81 est explicite : à l'issue du traitement, le sous-traitant renvoie ou supprime les données **au choix du responsable**, sauf obligation légale de conservation.

## Les six accès, dans l'ordre

1. **Le nom de domaine et sa zone DNS.** C'est l'actif qui vaut le plus et qui coûte le moins. Le SPF Économie (economie.fgov.be) rappelle que les extensions belges s'enregistrent via un bureau d'enregistrement accrédité, pour une durée d'un à dix ans, avec priorité au titulaire lors du renouvellement et une quarantaine avant le retour au domaine public. Le conseil qu'il donne et que personne ne suit : vérifier que le domaine est bien enregistré **au nom de l'entreprise** et pas à celui d'un intermédiaire. Vérifiez aussi qui peut modifier la zone DNS : c'est la clé qui déplace votre site et vos e-mails.

2. **Les comptes d'infrastructure.** Hébergement, base de données, stockage, envoi d'e-mails, nom de domaine : chaque compte doit être ouvert avec une adresse de l'entreprise, payé par l'entreprise, et protégé par une authentification à deux facteurs dont les codes de secours ne vivent pas dans un seul téléphone. Le prestataire reçoit un accès ; il n'est pas propriétaire du compte. Si le compte est à lui, vous ne louez pas un service : vous êtes locataire de votre propre produit.

3. **Le code et son historique.** Le dépôt de code (Git) appartient à l'organisation, pas au développeur. Demandez-y trois choses : l'historique complet, les fichiers de configuration d'exemple, et la procédure de mise en production écrite. Un code sans la commande qui le déploie est un classeur de plans sans l'adresse du chantier. Côté droits, la cession des droits patrimoniaux sur les développements spécifiques s'écrit dans le contrat — point d'interprétation à confirmer avec votre conseil.

4. **Les données et un export réellement testé.** Exigez un export complet dans un format ouvert (CSV, JSON, dump SQL), fichiers joints compris. Puis faites le seul test qui compte : rechargez cet export ailleurs et ouvrez-le. La CNIL (cnil.fr, guide de la sécurité des données personnelles) recommande de tester régulièrement l'intégrité des sauvegardes et la capacité à les restaurer — pas seulement leur existence. Un export jamais rechargé est une hypothèse, pas une sauvegarde.

5. **Les clauses de sortie.** La CNIL, dans ses recommandations aux entreprises qui souscrivent des services d'informatique en nuage, détaille ce qu'une clause de réversibilité doit contenir : les éléments concernés, les formats et modalités de restitution, le calendrier et les délais, l'assistance du fournisseur pendant la transition, les modalités de suppression des données résiduelles, les coûts, et la preuve de la suppression chez le fournisseur. Ajoutez le périmètre de cette suppression : base active, sauvegardes, archives intermédiaires et journaux. C'est le point le plus souvent oublié.

6. **La documentation d'exploitation.** Deux pages suffisent : où tourne quoi, qui facture quoi et quand, comment redéployer, qui prévenir en cas de panne. Je la tiens pour mes propres produits (BibliPulse, Service-Volée, Observatory) parce que le jour où j'en ai besoin, je n'ai ni le temps ni le calme de la reconstituer.

## Ce qui bloque en pratique

**Les accès transitent par une adresse qui n'est pas la vôtre.** Les e-mails de création de compte, les liens de réinitialisation et les codes à deux facteurs arrivent chez le prestataire. Tant que la boîte mail de récupération n'est pas une adresse de l'entreprise, consultée par deux personnes, vous n'avez pas les accès : vous avez une promesse.

**L'export existe, personne ne l'a jamais rechargé.** Les exports partiels sont la règle : les enregistrements sortent, les pièces jointes restent. On s'en aperçoit le jour de la migration, c'est-à-dire trop tard.

**Le contrat parle de livraison, jamais de sortie.** Un devis de refonte décrit ce qui sera construit. Il dit rarement ce qui se passe à la fin : sous quel délai les données sortent, dans quel format, avec quelle assistance, à quel coût. Cette clause se négocie avant la signature, quand tout le monde est de bonne humeur — jamais pendant une rupture.

## Par où commencer : deux semaines

Semaine 1, l'inventaire. Un tableau de six lignes : domaine, hébergement, dépôt de code, données, contrats, documentation. Pour chacune, trois colonnes : au nom de qui, qui a l'accès, où est la preuve. Les lignes vides sont votre liste de travail.

Semaine 2, deux actions seulement. Transférez le nom de domaine et les comptes d'infrastructure au nom de l'entreprise. Puis demandez un export complet, rechargez-le ailleurs, et notez la date du test dans le tableau. Le reste — clauses, documentation, droits — s'ajoute au prochain renouvellement de contrat.

La réversibilité ne se décrète pas le jour du départ. Elle s'installe pendant que tout va bien, en une demi-journée par an.

---

*Benjamin de Bruijne est consultant digital et IA indépendant en Belgique. Il construit des sites, des applications métier et des produits, et les pilote jusqu'en production. [Astérisme : concevoir et mettre en place](https://asterisme.ai/).*
