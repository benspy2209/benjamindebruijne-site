---
title: "Sauvegardes d'un site : ce qui compte, c'est la restauration"
description: "Périmètre, copies hors ligne, délais, test de restauration : la méthode en six étapes pour qu'une sauvegarde serve vraiment le jour de l'incident."
date: 2026-12-24
rubrique: construire
lang: fr
tags: [Construire, Sauvegardes, RGPD, PME, Belgique]
points:
  - "Une sauvegarde jamais restaurée n'est pas une sauvegarde"
  - "Le RGPD demande de rétablir l'accès et de tester"
  - "Périmètre, copies, hors ligne, test, délais, preuve"
---

Un vendredi après-midi, une mise à jour tourne mal sur le site d'une entreprise. Le formulaire de contact n'enregistre plus rien, et la table des demandes du mois est vide. Personne ne sait depuis combien de temps.

La question posée à l'hébergeur arrive toujours dans le même ordre : « vous avez bien des sauvegardes ? ». La réponse est oui presque partout. La question utile vient après : qu'est-ce qui est sauvegardé exactement, jusqu'à quand on peut remonter, qui lance la restauration, et combien de temps elle prend. C'est là que les projets se séparent en deux catégories.

## Ce qui est vrai en 2026

**Le RGPD ne parle pas de « sauvegardes », il parle de rétablir l'accès.** Le règlement (UE) 2016/679, article 32 (texte officiel sur eur-lex.europa.eu), demande au responsable du traitement et à son sous-traitant des mesures adaptées au risque, dont « la capacité de rétablir la disponibilité des données à caractère personnel et l'accès à celles-ci dans des délais appropriés en cas d'incident physique ou technique ». Le même article impose, au point d, « une procédure visant à tester, à analyser et à évaluer régulièrement l'efficacité des mesures ». Autrement dit : la copie ne suffit pas, le test fait partie de l'obligation.

**Cette obligation ne dépend pas de la taille du site.** L'article 32 s'applique dès qu'il y a des données personnelles — et un formulaire de contact, une liste de clients ou un espace membre en contiennent. Le texte module les moyens selon l'état des connaissances, les coûts et les risques, pas le principe.

**Si les données partent, il y a une horloge.** L'article 33 du RGPD prévoit la notification de la violation à l'autorité de contrôle dans les meilleurs délais et, si possible, 72 heures au plus tard après en avoir pris connaissance, sauf si la violation n'est pas susceptible d'engendrer un risque pour les droits et libertés des personnes. En Belgique, l'Autorité de protection des données (autoriteprotectiondonnees.be) met à disposition des formulaires électroniques de notification, avec un mode d'emploi ; les formulaires remplis à la main ne sont pas acceptés par son portail. Nuance utile : une page de l'APD évoque un délai recommandé plus court que les 72 heures légales, en précisant qu'il s'agit d'une recommandation et non d'une obligation. Les dates de ces pages varient, donc vérifiez le formulaire et le délai en vigueur sur autoriteprotectiondonnees.be avant d'en faire une procédure interne.

**Il existe un état de l'art écrit, et il est public.** La CNIL (cnil.fr), dans son guide pratique de la sécurité des données personnelles, consacre une fiche aux sauvegardes. Elle conseille des sauvegardes fréquentes, une combinaison de sauvegardes incrémentales quotidiennes et de sauvegardes complètes à intervalles réguliers, au moins une copie sur un site géographiquement distinct, au moins une copie hors ligne déconnectée du réseau, une protection des copies au même niveau que les serveurs de production, et des tests réguliers de l'intégrité des sauvegardes et de la capacité à les restaurer. Elle y présente la règle dite « 3-2-1 » — trois copies, sur deux supports différents, dont une hors ligne — comme l'état de l'art. C'est un guide : il recommande, il n'impose pas. L'obligation, elle, vient de l'article 32.

**Votre hébergeur est un sous-traitant.** L'article 28 du RGPD impose un contrat écrit qui fixe l'objet, la durée, la nature et la finalité du traitement, les types de données et les catégories de personnes concernées, et qui prévoit que le sous-traitant n'agit que sur instruction documentée du responsable et met à disposition les informations nécessaires pour démontrer sa conformité, audits compris. Au terme de la prestation, les données sont renvoyées ou supprimées au choix du responsable, sauf obligation légale de conservation — c'est ce que reprennent les clauses contractuelles types de la Commission européenne (décision d'exécution (UE) 2021/915, sur eur-lex.europa.eu). Ce qui veut dire, très concrètement, que « l'hébergeur s'en occupe » est une affirmation qui doit se lire dans un document, pas dans un e-mail commercial.

## La méthode en six étapes

1. **Lister ce qui doit revivre.** Un site, ce n'est pas un seul bloc. Il y a la base de données, les fichiers déposés par les utilisateurs (pièces jointes, images, PDF), le code, la configuration et les secrets (clés d'API, variables d'environnement), la zone DNS, et les comptes qui donnent accès à tout cela. Beaucoup de sauvegardes couvrent la base et oublient les fichiers déposés. Écrivez la liste avant de parler d'outils : c'est elle qui définit le périmètre.

2. **Fixer deux chiffres, en français.** Combien de données l'entreprise accepte de perdre (une heure ? une journée ?) et combien de temps elle accepte de rester à l'arrêt (deux heures ? un jour ouvré ?). Ces deux chiffres décident de la fréquence des copies et du type de restauration, et ils se décident avec le dirigeant, pas avec le technicien. Sans eux, on achète une option de sauvegarde au hasard.

3. **Appliquer le 3-2-1.** Trois copies, deux supports différents, une hors ligne, et au moins une sur un site géographiquement distinct, comme le conseille la CNIL. Pour un site d'entreprise, cela ressemble souvent à : la copie automatique de l'hébergeur, une copie dans un espace de stockage séparé avec ses propres identifiants, et une copie périodique récupérée ailleurs, déconnectée.

4. **Protéger les copies comme la production.** Chiffrement des sauvegardes, stockage dans un lieu sécurisé, chiffrement du transfert quand la copie sort de l'organisation : ce sont les mesures listées par le guide de la CNIL. Et une copie qui vit dans le même compte, sur le même serveur et derrière le même mot de passe que le site n'est pas une copie : c'est le même risque, en double.

5. **Restaurer pour de vrai, chronomètre en main.** C'est la seule étape qui prouve quelque chose. On prend la dernière sauvegarde, on la remonte sur un environnement séparé, on ouvre le site, on se connecte, on vérifie trois enregistrements récents et un fichier déposé. On note le temps que ça a pris. Dans mes propres produits (BibliPulse, Service-Volée, Observatory), c'est ce test qui m'a appris ce qui manquait : les fichiers déposés, une fois, et les variables d'environnement, une autre fois. Aucune documentation ne me l'aurait dit.

6. **Écrire la preuve et le plan.** Une page suffit : date du test, durée réelle de la restauration, ce qui manquait, ce qui a été corrigé. La CNIL recommande aussi de rédiger un plan de continuité et de reprise d'activité, même sommaire, avec la liste des intervenants. C'est ce document qu'on cherche à 17 h un vendredi, et c'est celui qu'on montre si l'autorité pose la question.

## Ce qui bloque en pratique

**« L'hébergeur sauvegarde. »** Souvent vrai, et souvent insuffisant. Les points à vérifier par écrit : ce qui est inclus (base seule ou fichiers aussi), la profondeur de rétention, qui peut déclencher une restauration, le délai annoncé, et si la restauration écrase l'existant ou crée une copie. Une sauvegarde faite pour protéger l'infrastructure du prestataire ne protège pas forcément l'entreprise d'une erreur humaine commise en interne.

**La fausse sécurité du rançongiciel.** La CNIL déconseille explicitement de conserver les sauvegardes sur les mêmes systèmes que les données, parce qu'une menace de type rançongiciel s'attaquerait aussi bien aux données qu'à leurs copies. C'est pour cela que la copie hors ligne figure dans la règle 3-2-1. Un disque branché en permanence sur le même réseau n'est pas hors ligne.

**Le test fait une fois, à la livraison.** Un projet change : nouveaux champs, nouveau stockage de fichiers, migration d'hébergement. Une restauration réussie en janvier ne dit rien de novembre. Deux tests par an, notés au calendrier, suffisent pour la plupart des sites d'entreprise.

## Par où commencer : deux semaines

Semaine 1 : écrivez la liste de ce qui doit revivre, demandez à l'hébergeur ou au prestataire ce qui est sauvegardé, à quelle fréquence et jusqu'à quand il est possible de remonter, et posez les deux chiffres (perte acceptable, arrêt acceptable) avec la direction.

Semaine 2 : faites une restauration complète sur un environnement séparé, chronomètre en main, et notez le résultat sur une page. Ajoutez la copie manquante — presque toujours celle qui est hors ligne ou hors du compte principal. Mettez deux rappels dans l'agenda pour l'année.

Ce n'est pas un chantier d'infrastructure. C'est une demi-journée qui transforme une case cochée en capacité réelle, et le reste du temps, cela ne sert à rien. C'est exactement le but.

---

*Benjamin de Bruijne est consultant digital et IA indépendant en Belgique. Il construit des sites, des applications métier et des produits, et les pilote jusqu'en production. [Astérisme : concevoir et mettre en place](https://asterisme.ai/).*
