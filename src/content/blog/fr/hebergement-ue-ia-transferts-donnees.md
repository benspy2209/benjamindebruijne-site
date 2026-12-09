---
title: "Hébergement en Europe : ce que la mention garantit, et ce qu'elle ne dit pas"
description: "Des serveurs en Europe ne veut pas dire aucun transfert : ce que le chapitre V du RGPD impose avant de brancher un outil d'IA sur vos données."
date: 2026-12-09
rubrique: ia
lang: fr
tags: [IA, RGPD, Hébergement, PME, Transferts]
points:
  - "Héberger en Europe n'est pas une obligation du RGPD"
  - "Un accès à distance hors UE peut être un transfert"
  - "L'analyse des transferts se fait avant, pas après"
---

« Nos données restent en Europe. » C'est la phrase qui clôt le plus souvent la discussion quand une PME choisit un outil d'IA. C'est aussi celle qui laisse le plus de questions ouvertes.

La mention rassure parce qu'elle a l'air géographique : les fichiers sont là, pas ailleurs, dossier clos. Le règlement ne raisonne pas en kilomètres, mais en **transferts** : qui accède à quoi, depuis quel pays, sous quelles garanties.

## Ce qui est vrai en 2026

Le texte applicable est le **règlement (UE) 2016/679**, le RGPD. Son **chapitre V**, articles 44 à 50, porte sur les « transferts de données à caractère personnel vers des pays tiers ».

Première surprise : le RGPD **n'impose pas** de garder les données en Europe, et n'interdit pas de les en sortir. Il encadre. L'**article 44** fixe le principe général : un transfert, y compris un transfert ultérieur vers un autre pays, n'est possible que si les conditions du chapitre sont respectées, pour que le niveau de protection garanti par le règlement ne soit pas affaibli.

Deux voies principales, par ordre de confort décroissant. L'**article 45** permet à la Commission européenne de constater qu'un pays offre un niveau de protection **adéquat** : le transfert ne nécessite alors aucune autorisation spécifique. La Commission tient la liste sur ses pages consacrées aux décisions d'adéquation : la Suisse, le Royaume-Uni, le Japon, la Corée du Sud, le Brésil et une dizaine d'autres. Elle bouge.

Le cas des **États-Unis** mérite d'être lu lentement. La Commission a adopté le **10 juillet 2023** une décision d'adéquation au titre du **cadre de protection des données UE–États-Unis**, qui ne couvre pas « les États-Unis » mais les **organisations certifiées** au titre de ce cadre. Le premier réexamen, publié le **9 octobre 2024**, conclut que les autorités américaines ont mis en place les structures et procédures nécessaires à son bon fonctionnement. La décision n'a pas d'échéance fixe. Je n'ai pas trouvé d'état plus récent sur les domaines officiels : vérifiez sur les pages de la Commission consacrées aux transferts UE–États-Unis que la décision est en vigueur, et que **votre** fournisseur est bien certifié.

L'**article 46** couvre le reste : à défaut d'adéquation, il faut des **garanties appropriées**, assorties de droits opposables pour les personnes. L'outil courant est le jeu de **clauses contractuelles types** de la **décision d'exécution (UE) 2021/914 du 4 juin 2021**, construit en modules selon le scénario de transfert.

Dernier repère : l'AI Act ne remplace pas le RGPD. L'**article 2, paragraphe 7 du règlement (UE) 2024/1689** énonce que le droit de l'Union sur la protection des données, la vie privée et la confidentialité des communications s'applique aux données traitées en lien avec les droits et obligations du règlement.

## Ce que « hébergé en Europe » ne règle pas

**L'accès à distance.** Le point le plus souvent manqué. Dans la version finale de son guide pratique sur l'analyse d'impact des transferts (2025), la CNIL écrit que l'accès à distance, depuis un pays tiers, à des données stockées dans l'Espace économique européen constitue un transfert — à condition que l'activité soit réalisée par une entité juridiquement différente de l'exportateur. Une équipe de support qui intervient depuis un autre continent sur une base restée à Francfort, c'est un transfert, même si aucun fichier n'est copié. Le guide écarte à l'inverse le salarié qui consulte la base de son employeur en déplacement.

**La chaîne de sous-traitance.** Votre fournisseur a des fournisseurs. L'**article 28** prévoit qu'un sous-traitant ne recrute pas un autre sous-traitant sans autorisation écrite préalable du responsable du traitement, spécifique ou générale ; dans le second cas, il informe des changements prévus — ce qui laisse la possibilité de s'y opposer — et reste pleinement responsable envers vous des obligations du sous-traitant ultérieur.

**Les demandes d'autorités étrangères.** L'**article 48** prévoit qu'une décision d'une juridiction ou d'une autorité administrative d'un pays tiers exigeant la communication de données n'est ni reconnue ni exécutoire dans l'Union, sauf sur le fondement d'un accord international en vigueur comme un traité d'entraide judiciaire ; et que le responsable ou le sous-traitant doit en informer sans délai l'autorité de contrôle et obtenir son autorisation préalable. Le considérant 115 donne l'intention : l'application extraterritoriale de certaines lois peut entraver la protection du règlement. Même lecture dans l'arrêt **Schrems II (C-311/18)** : les garanties doivent assurer un niveau de protection substantiellement équivalent à celui de l'Union, en tenant compte de l'accès éventuel des autorités publiques du pays tiers.

## La méthode, en six étapes

1. **Dessiner le trajet de la donnée**, pas l'architecture technique. Une page : qui saisit, dans quel outil, où c'est stocké, qui a un accès d'administration, quels prestataires interviennent derrière.
2. **Qualifier les rôles, flux par flux.** L'Autorité de protection des données rappelle qu'un sous-traitant qui détermine les finalités et les moyens d'un traitement en est responsable, obligations comprises (article 28.10).
3. **Lister les pays d'hébergement et les pays d'accès**, séparément : deux colonnes, pas une. La CNIL recommande de vérifier les accès distants du fournisseur et de ses sous-traitants, et, au contrat, d'imposer un accord préalable en cas de changement de pays, en se réservant la possibilité de limiter les transferts à l'EEE ou aux pays adéquats.
4. **Choisir la base de transfert pour chaque flux** : adéquation (article 45) ou garanties appropriées (article 46, clauses de 2021/914), le contrat de sous-traitance couvrant par ailleurs l'article 28.
5. **Faire l'analyse avant le transfert, pas après.** La CNIL est nette : l'analyse d'impact des transferts doit être réalisée avant de transférer, dès qu'on s'appuie sur un outil de l'article 46. L'Autorité de protection des données demande (recommandation 01/2018) que l'analyse d'impact décrive les garanties applicables aux transferts internationaux.
6. **Inscrire le résultat au registre.** L'**article 30** demande d'y faire figurer les catégories de destinataires, y compris dans des pays tiers, et, le cas échéant, les transferts avec identification du pays.

## Ce qui bloque en pratique

**« Le fournisseur a répondu Europe, on a arrêté là. »** L'Autorité de protection des données rappelle que le responsable doit vérifier les garanties de son sous-traitant avant l'engagement et pendant, les audits réguliers étant l'un des moyens. Une décision de fond de sa Chambre contentieuse, la **278/2026 du 9 octobre 2026**, porte sur ce point à propos d'un outil de visioconférence : d'après la décision publiée sur autoriteprotectiondonnees.be, le constat central n'est pas l'usage de l'outil, mais l'absence d'analyse de risques des transferts malgré le recours aux clauses de 2021, au regard des articles 5.2 et 24 du RGPD et de Schrems II. Je n'ai eu accès qu'à des extraits : lisez le texte intégral avant de vous en servir.

**Les clauses prises pour un parapluie.** Les signer ne clôt pas l'analyse, c'est son point de départ. La CNIL écrit que, hors décision d'adéquation, les mesures contractuelles et organisationnelles ne suffisent pas à empêcher un accès éventuel des autorités locales et doivent être complétées par des mesures techniques. Pour les bases les plus sensibles, elle recommande l'absence de transfert hors UE et un hébergeur soumis exclusivement au droit européen ou certifié — point d'interprétation à confirmer avec votre conseil.

## Par où commencer, en deux semaines

**Semaine 1 : la carte.** Le trajet de la donnée pour les deux ou trois usages d'IA réellement en service, les deux colonnes hébergement et accès, et un courriel au fournisseur avec trois questions, pas trente : où les données sont-elles stockées, qui y accède et depuis quel pays, quels sont vos sous-traitants ultérieurs et leur lieu d'établissement. Le guide HAS-CNIL de 2026 sur l'IA en contexte de soins pose une règle utile au-delà de la santé : ne pas contractualiser si le circuit des données n'est pas documenté.

**Semaine 2 : l'écrit.** La base de transfert retenue pour chaque flux, l'analyse de risque datée, le registre à jour, et une charte interne d'usage — la CNIL la recommande dans ses questions-réponses sur l'IA générative, avec des clauses de réversibilité et de fin de contrat.

Deux demi-journées, une fois, puis une revue à chaque nouvel outil. L'intérêt n'est pas le dossier, c'est de pouvoir répondre en une minute, dans six mois, à « où vont nos données, et qui peut les lire ». Dans la plupart des PME que je vois, personne ne sait. Et c'est cette ignorance, pas la localisation du serveur, qui coûte cher le jour où quelqu'un demande.

---

*Benjamin de Bruijne est consultant digital et IA indépendant en Belgique. Il automatise les tâches répétitives des PME et met l'IA là où elle enlève une corvée précise. [Astérisme : l’IA dans vos process](https://asterisme.ai/).*
