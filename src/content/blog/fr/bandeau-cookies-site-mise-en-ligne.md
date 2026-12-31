---
title: "Bandeau cookies : ce qu'il faut régler avant la mise en ligne"
description: "Consentement préalable, refus aussi simple que l'acceptation, mesure d'audience en Belgique : la méthode en six étapes avant d'ouvrir un site."
date: 2026-12-31
rubrique: construire
lang: fr
tags: [Construire, Cookies, RGPD, PME, Belgique]
points:
  - "Le consentement se demande avant de déposer le traceur"
  - "Refuser doit être aussi simple qu'accepter, par finalité"
  - "En Belgique, la mesure d'audience n'est pas exemptée"
---

Un site d'entreprise est prêt à partir. Il reste « le bandeau cookies à brancher », et tout le monde a compris la même chose : un module à installer, dix minutes, la veille de la mise en ligne.

Ce n'est pas un module. C'est une décision sur ce que le site dépose dans le navigateur des visiteurs, et elle se prend avant d'écrire le code du bandeau. J'ai vu des sites irréprochables dans la fenêtre affichée et non conformes trois lignes plus haut, parce qu'un script partait avant le choix. Voici ce que je règle, dans l'ordre.

## Ce qui est vrai en 2026

**La règle ne vient pas du RGPD, mais de la directive ePrivacy.** La directive 2002/58/CE, article 5, paragraphe 3, telle que modifiée en 2009 (texte officiel sur eur-lex.europa.eu), prévoit que le stockage d'informations dans l'équipement terminal d'un utilisateur, ou l'accès à des informations déjà stockées, n'est permis qu'à condition que l'utilisateur ait donné son accord, après avoir reçu une information claire et complète, notamment sur les finalités du traitement. La même disposition excepte le stockage ou l'accès strictement nécessaire à la transmission d'une communication, ou à un service de la société de l'information expressément demandé par l'utilisateur.

**Le texte vise les informations, pas seulement les données personnelles.** Dans l'arrêt Planet49 (affaire C-673/17, 1er octobre 2019, sur eur-lex.europa.eu), la Cour de justice a jugé qu'une case pré-cochée ne recueille pas un consentement valable : il doit résulter d'un comportement actif de l'utilisateur. Elle a aussi précisé que la protection vise l'ingérence dans la sphère privée, que l'information stockée soit ou non une donnée personnelle. Autrement dit, « ce ne sont pas des données personnelles » ne sort pas un traceur du champ.

**En Belgique, la règle est portée par la loi relative aux communications électroniques.** L'Autorité de protection des données (autoriteprotectiondonnees.be) fonde ses décisions sur la loi du 13 juin 2005 : la règle du consentement préalable figurait à l'article 129, et des décisions récentes de sa Chambre Contentieuse la citent sous l'article 125. La numérotation a bougé : si vous devez citer l'article, vérifiez le texte consolidé en vigueur.

**Le RGPD donne la symétrie du retrait.** Le règlement (UE) 2016/679, article 7, paragraphe 3 (eur-lex.europa.eu), prévoit que la personne peut retirer son consentement à tout moment, qu'elle en est informée avant de le donner, et qu'« il est aussi simple de retirer que de donner son consentement ». L'article 13 impose de fournir, au moment où les données sont obtenues, l'identité du responsable du traitement, les finalités et la base juridique. Ces deux articles décident de l'ergonomie du bandeau plus que n'importe quel guide de design.

**Ce que l'APD écrit noir sur blanc.** Sur ses pages consacrées aux cookies, l'Autorité indique que la poursuite de la navigation ne vaut pas consentement, qu'un « cookie wall » bloquant l'accès au site en cas de refus n'est pas autorisé, que le choix doit être granulaire par finalité, que le retrait doit être aussi simple que le consentement, et qu'une politique cookies doit détailler finalités, durées et droits, y compris celui d'introduire une plainte. Même pour les cookies exemptés, elle demande une information claire sur leur finalité.

**Le point qui surprend le plus : la mesure d'audience.** L'APD indique qu'il n'existe pas d'exemption pour les cookies de mesure d'audience, y compris internes au site. En France, la CNIL (cnil.fr) a prévu une exemption, mais sous conditions strictes : traceurs servant uniquement à mesurer l'audience pour le compte exclusif de l'éditeur, pas de suivi global de la navigation, pas de recoupement ni de transmission à des tiers, durée de vie limitée (l'exemple donné est treize mois) et données conservées vingt-cinq mois au maximum. Deux autorités, deux lectures : pour un site belge, prévoyez le consentement pour vos statistiques, ou une solution qui ne dépose rien.

**Refuser aussi simple qu'accepter.** La CNIL, dans sa recommandation adoptée en 2020, propose deux boutons présentés au même niveau et dans le même format, par exemple « tout accepter » et « tout refuser », et elle a mis en demeure une vingtaine d'organismes en mai 2021 sur ce motif. C'est une recommandation d'une autorité française, pas une loi belge ; l'exigence d'un consentement libre et univoque, elle, vient du RGPD.

**Le cadre bouge, mais le droit applicable reste celui de 2009.** La Commission européenne a retiré sa proposition de règlement ePrivacy ; son document de travail SWD(2025) 836 note que ce retrait laisse en vigueur les règles de 2009 sur le stockage et l'accès aux informations sur un appareil. Le paquet « digital omnibus » (COM(2025) 837) propose de faire passer les règles cookies dans le cadre du RGPD, avec des finalités à faible risque considérées comme licites et des signaux de préférence lisibles par le navigateur. Le volet intelligence artificielle de ce paquet a été adopté — règlement (UE) 2026/1744 du 8 juillet 2026 — mais je n'ai pas pu confirmer le statut du volet données et cookies : vérifiez le dossier 2025/0360 (COD) sur eur-lex.europa.eu avant d'en tirer une décision.

## La méthode en six étapes

1. **Inventorier ce que le site dépose.** Ouvrez le site dans une fenêtre privée et listez les cookies et le stockage local créés à la première visite. Pour chaque entrée : qui la dépose, pour quoi faire, combien de temps. Les sources sont peu nombreuses et toujours les mêmes — une vidéo embarquée, une carte, une police chargée depuis un autre domaine, un module de chat, un pixel publicitaire, l'outil de statistiques.

2. **Trier par finalité, pas par nom technique.** Trois familles suffisent : strictement nécessaire au service demandé (session, panier, sécurité), mesure d'audience, publicité et partage. Le visiteur décide famille par famille. Un nom de cookie ne dit rien à personne ; une finalité, si.

3. **Supprimer avant de demander.** Le meilleur bandeau est celui qui a peu à demander. Une vidéo remplacée par une image cliquable, des polices servies depuis votre propre domaine, un chat chargé seulement au clic : chaque suppression retire une case à cocher, une ligne de politique et un risque. C'est l'étape la plus rentable et la plus négligée.

4. **Écrire le bandeau comme une question, pas comme un mur.** Information claire sur les finalités au premier niveau, deux actions de même poids visuel pour accepter et pour refuser, un réglage par finalité, aucun accès bloqué en cas de refus, et surtout : aucun dépôt non essentiel avant le choix.

5. **Garder la trace et rendre le retrait possible.** Conservez l'enregistrement du choix, et placez en pied de page un lien permanent qui rouvre le réglage. Publiez la politique cookies demandée par l'APD : liste, finalités, durées, tiers, droits, plainte. Sans le lien de retrait, le reste ne tient pas.

6. **Tester, pas supposer.** Trois vérifications, navigateur ouvert : rien de non essentiel n'est déposé avant acceptation ; refuser ne dépose rien ; le retrait supprime ce qui avait été accepté. Je refais ce test après chaque ajout de script, parce que c'est toujours un ajout qui casse l'ensemble.

## Ce qui bloque en pratique

**Le script chargé trop tôt.** La fenêtre est irréprochable, mais la balise de statistiques est écrite en dur dans le gabarit et part au chargement de la page. C'est le défaut le plus fréquent et le plus invisible : il ne se voit que dans l'onglet réseau, jamais à l'écran.

**La configuration recopiée d'ailleurs.** Reprendre les réglages d'un site français amène l'exemption de mesure d'audience là où l'APD dit qu'il n'y en a pas. Sur ce point précis, le copier-coller ne traverse pas la frontière.

**Personne ne possède la liste.** Six mois après la mise en ligne, un outil marketing est ajouté et l'inventaire ne bouge pas. Nommez une personne responsable et mettez une revue trimestrielle au calendrier, dix minutes. Plusieurs de ces points relèvent de l'interprétation : faites-les confirmer par votre conseil si le site traite des données sensibles.

## Par où commencer en deux semaines

Semaine 1 : l'inventaire, puis les suppressions. Vous saurez à la fin de la semaine combien de traceurs restent vraiment nécessaires. Semaine 2 : le bandeau à deux actions, la politique cookies, les trois tests, le lien de retrait en pied de page et la revue trimestrielle au calendrier.

Ce n'est pas un chantier juridique. C'est une demi-journée de ménage technique suivie d'une demi-journée d'écriture, faite avant la mise en ligne plutôt qu'après une plainte.

---

*Benjamin de Bruijne est consultant digital et IA indépendant en Belgique. Il construit des sites, des applications métier et des produits, et les pilote jusqu'en production. [Astérisme : concevoir et mettre en place](https://asterisme.ai/).*
