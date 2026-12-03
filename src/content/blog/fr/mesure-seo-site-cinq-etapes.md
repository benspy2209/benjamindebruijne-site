---
title: "Mesure et SEO d'un site : cinq étapes avant de changer le design"
description: "Consentement, Search Console, sitemap, hreflang, conversions : le socle en cinq étapes pour mesurer un site d'entreprise et le rendre trouvable."
date: 2026-12-03
rubrique: construire
lang: fr
tags: [Construire, SEO, Mesure, RGPD, Belgique]
points:
  - "Sans consentement, il n'y a pas de mesure d'audience"
  - "Search Console dit ce qu'aucun analytics ne montre"
  - "Une conversion comptée vaut cent visites regardées"
---

« Le site est en ligne, mais on ne sait pas s'il sert à quelque chose. » J'entends cette phrase à chaque reprise de projet, et la cause est presque toujours la même : un outil de mesure a été branché avant que quelqu'un décide ce qu'il fallait mesurer.

La réaction classique est de refaire le design : la dépense la plus visible, et la moins informée. Avant d'y toucher, il y a un socle de cinq étapes, qui se règle en deux semaines et tient ensuite tout seul. Voici celui que j'installe, avec ses sources à chaque étape.

## Ce qui est vrai en 2026

**Le site est un équipement, plus un projet.** Statbel (statbel.fgov.be, enquête sur l'usage des TIC et le commerce électronique dans les entreprises) indique qu'en 2025, neuf entreprises belges sur dix disposent d'un site web pour présenter leurs activités et leurs services. La part de celles de dix salariés et plus qui reçoivent des commandes via un site web ou une application tourne autour d'un quart, les enquêtes récentes la situant entre 24 et 27 % selon l'année. Avoir un site ne distingue donc plus personne. Savoir ce qu'il produit, oui.

**La mesure d'audience passe par le consentement.** L'article 5, paragraphe 3, de la directive 2002/58/CE (EUR-Lex, version consolidée après la directive 2009/136/CE) ne permet le stockage d'informations, ou l'accès à des informations déjà stockées, dans l'équipement terminal de l'utilisateur qu'avec son consentement, donné après une information claire et complète. Seule échappe à la règle la conservation strictement nécessaire à la fourniture d'un service expressément demandé par l'utilisateur. Dans l'arrêt Planet49 (C-673/17), la Cour de justice de l'Union européenne précise qu'une case cochée par défaut ne vaut pas consentement, et que la protection couvre toute information stockée sur l'équipement, qu'il s'agisse ou non de données à caractère personnel.

**En Belgique, l'analytics n'est pas exempté.** L'Autorité de protection des données (autoriteprotectiondonnees.be, FAQ sur les cookies) écrit qu'il n'existe pas d'exemption de consentement pour les cookies de mesure d'audience, même « first party », et signale elle-même que des autorités d'autres États membres admettent l'inverse sous conditions strictes. La CNIL (cnil.fr) publie ces conditions : mesure pour le seul compte de l'éditeur, pas de suivi entre plusieurs sites, pas de recoupement ni de transmission à des tiers, information et possibilité de s'opposer, dernier octet de l'adresse IP tronqué, traceur limité à treize mois et données conservées vingt-cinq mois au maximum. Les deux positions coexistent et ne disent pas la même chose : c'est un point d'interprétation, à confirmer avec votre conseil. En attendant, je règle les sites pour fonctionner dans l'hypothèse la plus stricte.

## Étape 1 — Décider ce qu'on mesure

Une visite ne décide rien. Trois chiffres suffisent, choisis avant l'outil : les demandes de contact envoyées, les rendez-vous pris, les devis demandés. Pour une boutique, les commandes. Pour un installateur, le clic sur le numéro de téléphone.

Écrivez les trois noms sur une feuille, avec pour chacun l'endroit exact du site où l'événement se produit. Ces dix lignes valent mieux qu'un tableau de bord : elles diront, dans six mois, si la page de services sert à quelque chose.

## Étape 2 — Régler le consentement avant d'installer l'outil

Dans l'ordre : le bandeau d'abord, le script de mesure ensuite. Trois règles, issues des textes cités plus haut : rien ne se déclenche avant le choix de la personne ; refuser est aussi simple qu'accepter, sans case pré-cochée ; le choix est conservé pour pouvoir le prouver.

Conséquence à accepter tout de suite : vos chiffres d'audience deviennent partiels, parfois nettement. Ce n'est pas une perte de trafic, c'est la fin du comptage des personnes qui ont dit non. Restent complets les chiffres de l'étape 1, mesurés côté serveur, et Search Console.

## Étape 3 — Brancher Search Console

C'est la seule source qui donne les requêtes tapées par les visiteurs. Aucun outil d'analytics ne les voit. L'aide de Search Console (support.google.com) définit ses quatre métriques : une impression est comptée quand un lien vers le site a été vu dans les résultats, un clic quand il a été cliqué, le CTR est le rapport des deux, et la position est la position la plus haute occupée par le lien, moyennée sur les requêtes où il est apparu.

Deux limites à connaître. Certaines requêtes sont anonymisées et n'apparaissent pas en ligne : la somme des lignes du tableau peut donc être inférieure au total affiché par le graphique, comme l'explique le blog Google Search Central (developers.google.com). Et les données les plus récentes sont préliminaires : elles bougent encore quelques heures après.

## Étape 4 — Rendre le site lisible pour un robot

Quatre réglages, tous documentés par Google Search Central (developers.google.com).

1. **Le sitemap.** Déclarez-le par une ligne dans `robots.txt`, ou envoyez-le via le rapport Sitemaps de Search Console, qui indique en retour quand il a été lu et les erreurs rencontrées. Limites communes à tous les formats : 50 Mo non compressé et 50 000 URL.
2. **`robots.txt` contrôle l'exploration, pas l'indexation.** Une URL bloquée peut encore apparaître dans les résultats, sans extrait.
3. **`noindex` ne se met pas dans `robots.txt`** : Google ne prend pas cette règle en charge à cet endroit. Elle passe par une balise meta ou un en-tête HTTP, et la page ne doit pas être bloquée par `robots.txt`, sinon la règle n'est jamais lue. Même logique pour les pages supprimées : ne les bloquez pas, laissez le robot voir le code 404 ou 410.
4. **Titres et extraits.** Google construit le lien de titre à partir de plusieurs sources, dont l'élément `title` et les titres visibles de la page, et peut retenir un autre texte s'il détecte une incohérence. L'extrait affiché vient d'abord du contenu de la page ; la balise `meta description` n'est utilisée que dans certains cas.

Sur un de mes produits, Service-Volée, le sitemap couvre plus de 76 000 joueurs indexés : à cette échelle, la question devient « quelles pages méritent d'y figurer ». Sur un site d'entreprise de trente pages, tout y va.

## Étape 5 — FR et EN sont deux pages, pas deux copies

Un site bilingue se casse presque toujours ici. La documentation Google est explicite : des versions en langues différentes ne sont considérées comme des doublons que si le contenu principal reste dans la même langue. Deux pages réellement traduites sont donc deux pages indexables.

Deux conséquences pratiques. N'utilisez pas `rel="canonical"` pour pointer de la version anglaise vers la version française : les annotations de langue ne servent pas à la canonisation. Et les annotations `hreflang` doivent être réciproques — si la page FR désigne la page EN, la page EN doit désigner la page FR, faute de quoi elles risquent d'être ignorées.

## Ce qui bloque en pratique

**Le bandeau arrive en dernier.** Il est posé après la mise en ligne, sur un site où les scripts se déclenchent au chargement. Le bandeau est conforme, le site ne l'est pas. Il faut reprendre l'ordre de chargement, pas le texte du bandeau.

**On mesure ce que l'outil propose.** Les visites et le temps passé sont offerts par défaut ; les trois chiffres de l'étape 1 demandent dix minutes de configuration que personne ne fait. Au bout d'un an : des courbes, aucune décision possible.

**On confond « absent de Google » et « bloqué ».** Les deux causes les plus fréquentes que je trouve : une page en `noindex` oubliée depuis la recette, et une règle `robots.txt` qui empêche le robot de lire ce `noindex` ou un 404. Le rapport d'indexation de Search Console distingue les deux cas en une minute.

## Par où commencer : deux semaines

**Semaine 1.** Écrivez les trois conversions et l'endroit où elles se produisent. Vérifiez l'ordre : bandeau, choix, puis scripts. Revendiquez la propriété dans Search Console et déclarez le sitemap.

**Semaine 2.** Cherchez un `noindex` oublié. Contrôlez que chaque page a un titre correspondant à son contenu visible. Si le site est bilingue, vérifiez la réciprocité des `hreflang`. Puis fixez un rendez-vous mensuel d'un quart d'heure : les trois conversions et les requêtes qui ont gagné des clics.

Le design se discute ensuite, avec des faits.

---

*Benjamin de Bruijne est consultant digital et IA indépendant en Belgique. Il construit des sites, des applications métier et des produits, et les pilote jusqu'en production. [Astérisme : concevoir et mettre en place](https://asterisme.ai/).*
