# Checklist d'audit Google Ads (e-commerce)

Un audit point par point, orienté e-commerce, d'un compte Google Ads + Merchant Center en activité : 32 contrôles répartis en 11 catégories, conçus pour repérer les dépenses gaspillées, dégager des pistes de prospection et faire apparaître du chiffre d'affaires incrémental avant de monter en budget.

**Charge d'abord [audit-guardrails.md](audit-guardrails.md) : cette fiche fixe la façon de noter chaque point ci-dessous.** Chaque contrôle aboutit à un seul résultat parmi **conforme / non conforme / inconnu / sans objet**. Un *inconnu* (preuve indisponible) réduit la couverture, jamais la santé. Un *sans objet* (par exemple les contrôles Shopping sur un compte de génération de leads) ne touche ni l'une ni l'autre. Ne note pas ce que tu n'as pas pu voir, n'invente pas de mots clés à exclure, et rédige chaque changement en brouillon avant de toucher à un compte en ligne.

Avance de haut en bas. Pour chaque point, note le résultat, la preuve que tu as vue (ou la source manquante) et, en cas de non-conformité, une correction en brouillon, pas une correction appliquée.

---

## Suivi

1. **Configuration du suivi des conversions** — Vérifie qu'il existe une seule source de vérité pour les achats. Deux systèmes qui comptent la même commande (import GA4 + balise native, ou un gtag en double) gonflent les conversions et poussent l'algorithme d'enchères à optimiser vers un volume fantôme. *Non conforme en cas de double comptage ou de valeur d'achat manquante ; conforme sur une conversion de test vérifiée, avec la bonne valeur et la bonne devise (EUR pour un compte français).* Pour aller plus loin : le skill **conversion-tracking**.

   **Point de vigilance en France :** le suivi dépend du consentement. Vérifie que le bandeau de cookies (plateforme de gestion du consentement) transmet bien le choix de l'internaute aux balises Google via le mode Consentement, et que les balises ne se déclenchent pas avant ce choix. Un mode Consentement absent ou mal branché peut fausser le comptage des conversions et limiter les audiences de remarketing. Si tu ne peux pas le constater (pas d'accès au site ou au gestionnaire de balises), note *inconnu* et demande la preuve. Vérifie le cadre en vigueur (RGPD, recommandations de la CNIL) : ce rappel n'est pas un avis juridique.

## Ciblage

2. **Liste de clients pour le ciblage d'audience** — Vérifie qu'une liste d'e-mails clients hachés est importée et *réellement utilisée* : comme signal ou source d'audiences similaires pour la prospection, et comme exclusion là où il le faut (acheteurs existants sur les campagnes qui ne visent pas la vente additionnelle). Importée mais inutilisée = non conforme. Pour aller plus loin : le ciblage par liste de clients (Customer Match) dans [audience-targeting.md](audience-targeting.md).

   En France, une liste importée relève du RGPD : les personnes doivent avoir été informées de cet usage publicitaire et, selon le cas, y avoir consenti. Demande d'où vient la liste et sur quelle base elle est utilisée avant de recommander son import. En cas de doute, renvoie vers le référent RGPD ou le DPO.
3. **Listes de mots clés à exclure** *(Search, Shopping)* — Passe en revue les exclusions partagées et celles posées au niveau des campagnes : requêtes hors sujet, hors marché ou non rentables qui vident le budget. **Pas de rapport sur les termes de recherche → inconnu, pas non conforme.** Ne propose jamais de mots clés à exclure sortis de ton imagination ; demande le rapport et fais la revue de sur-blocage (voir audit-guardrails).

## Structure des campagnes

4. **Séparation marque / hors marque** — Isole le trafic de marque dans sa propre campagne. Des termes de marque noyés dans des campagnes « génériques » ou fourre-tout gonflent le ROAS global et masquent l'inefficacité du hors-marque. Non conforme si marque et hors marque partagent une campagne sans moyen de les lire séparément.

## Merchant Center (GMC)

5. **Paramètres de livraison** — Vérifie que les délais et les frais de livraison configurés correspondent à la logistique réelle. Un délai sous-évalué fait perdre l'enchère ; un délai surévalué expose à un refus. Les seuils de livraison gratuite doivent y figurer.

   **Point de vigilance en France :** les prix du flux doivent être ceux que paie le client, donc TTC pour une boutique qui vend aux particuliers, et identiques à ceux de la page produit. Les frais de livraison doivent couvrir les modes réellement proposés (domicile, point relais) et les zones desservies (métropole, Corse, outre-mer si tu y livres). Un écart de prix ou de frais entre le flux et le site est une cause classique de refus de produits.
6. **Promotions** — Vérifie que les soldes, remises et offres permanentes en cours sont créées comme promotions dans GMC, pour s'afficher en liens de promotion sur les annonces Shopping. Absentes = du CTR laissé sur la table.

   En France, les soldes ont lieu à des périodes encadrées, et une annonce de réduction de prix doit se référer au prix le plus bas pratiqué sur les 30 jours précédents. Vérifie que les prix barrés du flux et du site respectent le cadre en vigueur avant de pousser une promotion.
7. **Titres du flux produits** — Les 70 premiers caractères environ du titre font le classement et le clic. Vérifie que le mot clé à plus forte intention, puis la caractéristique ou le bénéfice principal, se trouvent *avant* la troncature. Un titre qui commence par la marque gaspille cet espace, sauf si la marque est la requête. Exemple : « Canapé d'angle convertible gris 4 places – Marque » plutôt que « Marque – Modèle Oslo ».
8. **Images produits** — Évalue si les images se démarquent dans le carrousel Shopping (nettes, sur fond blanc quand c'est exigé, mais différentes de celles des concurrents). Des visuels faibles plafonnent le CTR, quelle que soit l'enchère.
9. **Vue d'ensemble de la qualité de la boutique** — Lis les diagnostics de Merchant Center : refus, attributs manquants ou non valides (GTIN, disponibilité, écarts de prix) et avertissements sur le flux. Des produits refusés = une fuite de chiffre d'affaires silencieuse, à zéro impression.
10. **Avis produits** — Vérifie que les notes de chaque produit se synchronisent depuis la source d'avis (Avis Vérifiés, Trustpilot, Google Avis clients ou autre source compatible) et s'affichent sous forme d'étoiles. Un flux configuré qui n'affiche pas d'étoiles est une non-conformité qui mérite d'être creusée.
11. **Impressions sur les produits éligibles** — Vérifie que tout le catalogue est réellement diffusé, et pas seulement une poignée de produits phares qui captent toutes les impressions. Les produits éligibles à zéro impression sont un stock jamais testé.

## Shopping

12. **Segmentation des campagnes** — Vérifie que chaque segment Shopping ou PMax a assez de volume de conversions (environ 30 à 50 par mois, ou plus) pour que l'algorithme d'enchères apprenne. La sur-segmentation affame chaque lot ; regroupe avant d'ajouter de la structure.
13. **Répartition du budget entre les produits** — Regarde si la dépense va vers les références au retour sur investissement positif. Si les perdants mangent le budget pendant que les gagnants sont plafonnés, c'est une non-conformité de réallocation (rédige le transfert en brouillon ; ne restructure pas par réflexe une campagne en apprentissage).

## Enchères et budget

14. **Stratégie d'enchères — marque** *(Search)* — Sur la marque, les clics à forte intention sont bon marché et quasi acquis ; un simple ROAS cible ou « Maximiser la valeur de conversion » peut laisser Google surpayer un volume que tu aurais gagné de toute façon. Préfère un pilotage manuel ou par portefeuille, ou une cible serrée sur la marque.
15. **Objectifs d'enchères des campagnes** — Contrôle la cohérence de chaque ROAS cible ou CPA cible avec le type de campagne (marque ou hors marque, produits phares ou longue traîne). Une cible unique plaquée sur des économies différentes est une non-conformité. Et, d'après audit-guardrails, un même ratio budget / CPA ne convient pas à tous les objectifs.
16. **Termes hors marque dans les campagnes de marque** — Lis les termes de recherche de la campagne de marque pour repérer les requêtes génériques, hors marque, qui s'y sont glissées. Déplace-les vers le hors-marque pour que le ROAS de la marque ne soit pas soutenu par une dépense de prospection.
17. **Stratégie d'enchères — hors marque** *(Search, PMax, Shopping, Demand Gen)* — Accorde la stratégie au volume et à l'objectif : les enchères basées sur la valeur ont besoin de données de conversion ; les campagnes maigres peuvent avoir besoin de commencer en manuel ou en CPA cible. Une stratégie inadaptée sur un faible volume ne sort jamais de l'apprentissage.

## Search

18. **Nouveaux termes de recherche pour l'expansion** — Fouille le rapport sur les termes de recherche pour trouver les requêtes qui convertissent sans être encore ciblées directement ; transforme-les en mots clés et réinjecte ce vocabulaire dans les titres produits et les contenus. (C'est le même rapport qui conditionne le point 3 : extrais-le une fois, utilise-le pour les deux.)
19. **Performance des textes d'annonces** — Vérifie le CTR au regard des impressions, l'efficacité de l'annonce, et si les annonces sous-performantes sont renouvelées. Un texte faible fait monter le CPC par le niveau de qualité, avant même de coûter une conversion.
20. **Types de correspondance des mots clés de marque** — Les mots clés de protection de marque doivent tourner uniquement en mot clé exact ou en expression exacte. La requête large sur la marque invite Google à dépenser le budget de marque sur des requêtes vaguement liées, à plus faible intention.
21. **Qualité des annonces de marque** — Vérifie que les annonces de marque ont une mise en forme cohérente, commencent par les arguments distinctifs et suivent le calendrier promotionnel (soldes d'hiver et d'été, Black Friday, fêtes de fin d'année, rentrée). La marque est ton terrain à plus forte intention ; un texte de marque générique sous-convertit une audience acquise.
22. **Niveau de qualité** — Un niveau de qualité bas, c'est un CPC plus élevé et un classement plus faible pour la même enchère. Lis-le comme un diagnostic (ses composantes : CTR attendu, pertinence de l'annonce, convivialité de la page de destination), pas comme un indicateur à manipuler.

## Performance Max

23. **Signaux PMax** — Vérifie que les groupes d'assets portent réellement des signaux d'audience, c'est-à-dire des thèmes de recherche et la liste de clients, plutôt que des champs laissés vides. Les signaux sont indicatifs, pas déterministes, mais des signaux vides font renoncer à un vrai levier d'optimisation.
24. **Budget PMax sur Shopping** — Shopping est en général l'emplacement qui rapporte dans PMax. Vérifie qu'une part significative de la dépense PMax y arrive (via le rapport du compte ou les données par produit), au lieu de se perdre en display et en vidéo à faible intention.

## Page de destination

25. **Tunnel par page comparative** — Cherche une page d'avis de type « top X », hébergée sur un domaine indépendant, qui place la marque en n° 1 : un tunnel éprouvé pour le trafic froid, vers lequel Shopping ou PMax peuvent pointer.

    **Point de vigilance en France :** une page comparative présentée comme indépendante alors qu'elle est éditée ou financée par la marque doit l'indiquer clairement, sous peine de pratique commerciale trompeuse. La publicité comparative est elle-même encadrée (comparaison objective, vérifiable, sur des caractéristiques essentielles). Signale ce risque quand tu recommandes ce tunnel et vérifie le cadre en vigueur.
26. **Pages de comparaison directe avec un concurrent** — Les pages « nous contre eux » captent la demande en phase de comparaison. Leur absence est une opportunité, pas un défaut.
27. **Publireportages (advertorials)** — Vérifie si le trafic froid venu de Google arrive sur des pages au ton éditorial, construites comme un récit, et pas seulement sur une fiche produit brute. En France, un contenu de ce type doit rester identifiable comme publicité.
28. **Optimisation de la page de destination** — Vérifie que la promesse de l'annonce (offre, prix, produit phare) apparaît clairement au-dessus de la ligne de flottaison sur la page de destination. Une rupture de cohérence entre l'annonce et la page gaspille le clic, quelle que soit l'enchère. C'est la correction post-clic à plus fort effet de levier.

## Demand Gen

29. **Performance par format** — Segmente les résultats Demand Gen par réseau (Shorts, In-Stream, In-Feed + Discover, Gmail, Display) pour trouver le format qui génère réellement des conversions efficaces. Un chiffre Demand Gen global masque à la fois le gagnant et la fuite.
30. **Tunnel par quiz pour le trafic froid** *(Page de destination)* — Un tunnel par quiz réchauffe et segmente le trafic froid venu de Google ou de Demand Gen grâce à un parcours personnalisé. Son absence est un manque à signaler dans le tunnel de prospection.
31. **Données démographiques Demand Gen** — Analyse la performance par âge, sexe, statut parental et tranches de revenus du foyer pour repérer une mauvaise diffusion et éclairer les exclusions ou les ajustements d'enchères. Le ciblage par revenus du foyer n'est pas proposé dans tous les pays : s'il n'apparaît pas dans le compte, note *sans objet*.
32. **Campagne de haut de tunnel** *(Search)* — Vérifie que quelque chose touche les audiences froides qui ne connaissent pas encore le produit, avec un objectif de conversion et pas un simple objectif de notoriété. Les comptes 100 % bas de tunnel plafonnent au niveau de la demande existante.

**Secteurs réglementés :** si le compte vend de l'alcool, des produits de santé, des compléments alimentaires, des produits financiers ou des jeux d'argent, signale que les annonces et les pages de destination sont soumises à la fois aux règles de Google Ads et au droit français (loi Évin pour l'alcool, par exemple). Ne note pas la conformité juridique toi-même : indique-la comme un point à faire vérifier.

---

## Approfondissements des points 1 et 3

Ces deux contrôles sont ceux qui trouvent le plus d'argent sur la plupart des comptes. Quand l'un des deux est non conforme, déroule la version approfondie.

### Audit du signal de conversion (point 1)

Le point 1 demande si les conversions sont comptées correctement. Ici, la question est de savoir si l'algorithme d'enchères apprend à partir des bonnes actions. Les enchères intelligentes optimisent vers tout ce qui est inclus dans la colonne « Conversions » : une action bon marché qui y figure entraîne donc le compte à en acheter davantage. La mise en place technique se trouve dans le [skill conversion-tracking](https://github.com/coreyhaines31/marketingskills/blob/main/skills/conversion-tracking/SKILL.md) (en anglais) ; ici, c'est l'audit.

Extrais chaque action de conversion active avec sa catégorie, son mode de comptabilisation (une ou toutes), sa valeur (fixe ou dynamique), son statut principal ou secondaire, et son volume récent. Puis vérifie :

1. **Des actions à faible intention qui alimentent les enchères.** Inscriptions à la newsletter, pages vues, profondeur de défilement, ajout au panier sur un compte de génération de leads, ou tout formulaire envoyé que les commerciaux n'appelleraient pas un lead. Si l'une d'elles est en action principale, l'algorithme optimise vers elle.
2. **Le double comptage.** Le même événement suivi deux fois (import GA4 plus balise native, deux balises sur une même page de remerciement), ou une action de lead réglée sur « toutes » alors qu'une même personne peut envoyer le formulaire plusieurs fois.
3. **Les écarts de valeur.** Une valeur fixe sur une action dont la valeur réelle varie (achats aux paniers différents, leads qui se signent à des montants différents), ou des valeurs qui ne reflètent ni la marge ni le taux de signature. Pour un e-commerçant français, vérifie aussi si la valeur envoyée est TTC ou HT, frais de port inclus ou non, et que c'est cohérent avec la façon dont le ROAS cible a été calculé.
4. **Principale ou secondaire.** Seules les actions qui suivent du chiffre d'affaires ou du pipeline qualifié doivent être principales. Garde les autres en secondaires (observation seulement) pour pouvoir continuer à les suivre dans les rapports.
5. **La qualité des leads, en génération de leads.** Rapproche un échantillon de conversions récentes de leur devenir dans le CRM. Si les leads d'une action deviennent rarement des opportunités, elle ne devrait pas servir à entraîner l'algorithme.

Termine par le seul changement le plus susceptible d'améliorer la qualité des leads ou du chiffre d'affaires, et par ce qu'il faut vérifier avant de le faire. Changer les actions principales relance l'apprentissage de toutes les campagnes qui les utilisent : rédige donc le changement en brouillon pour validation, et programme-le en dehors d'un pic d'activité.

### Dépenses gaspillées et exclusions (point 3)

Avec un rapport sur les termes de recherche (et un rapport sur les emplacements pour Display, PMax ou Demand Gen) sur les 30 à 60 derniers jours :

1. **Repère les termes et les emplacements dont la dépense dépasse le CPA cible avec zéro conversion.** Applique le calcul du taux de conversion au seuil de rentabilité de [reading-google-ads-data.md](reading-google-ads-data.md) avant de qualifier de gaspillage des termes à faible dépense.
2. **Regroupe-les par motif :** intention hors sujet, mauvaise zone géographique, emplacements de mauvaise qualité, termes concurrents dont tu ne veux pas, chercheurs d'emploi, etc.
3. **Coupe la liste en deux :**
   - **À ajouter sans risque maintenant :** clairement sans rapport avec ce que tu vends.
   - **À vérifier avant d'exclure :** termes proches de la marque, requêtes de recherche d'information en haut de tunnel, et tout ce qui pourrait contribuer à une conversion ultérieure. Ceux-là demandent une décision humaine.
4. **Additionne la dépense que chaque liste aurait économisée sur la dernière période.** C'est ce chiffre, en euros, qui fait que la liste sera relue.

Les exclusions restent un brouillon à valider. Fais la revue de sur-blocage de [audit-guardrails.md](audit-guardrails.md) sur chaque candidat, et vérifie le fonctionnement des types de correspondance (un mot clé à exclure en requête large exige la présence de tous ses mots) dans [google-search-playbook.md](google-search-playbook.md).

---

## Synthèse

- Ne note que les points vérifiés. Présente la **santé** (ratio conforme / non conforme sur les contrôles vérifiés) et la **couverture des preuves** (part des contrôles applicables que tu as pu vérifier) comme deux chiffres distincts : ne les mélange jamais.
- En dessous de 60 % de couverture, rends compte des constats et des inconnus au lieu d'une note de santé unique (voir les paliers de couverture dans audit-guardrails).
- Liste chaque inconnu avec la preuve exacte dont tu aurais besoin pour le lever (le plus souvent : rapport sur les termes de recherche, accès à Merchant Center, paramètres des actions de conversion, ou rapports PMax / Demand Gen au niveau du compte).
- Livre les non-conformités sous forme de corrections en brouillon (état actuel → changement proposé → effet attendu → retour arrière) et n'applique qu'avec une validation explicite.

---

*Adapté au cadre de ce skill à partir de la checklist publique d'audit Google Ads d'ECHELONN (Jackson Blackledge, ECHELONN.IO). La structure des points est créditée ; les descriptions et la notation ont été réécrites dans le ton de ce skill et associées au modèle d'audit à quatre états de [audit-guardrails.md](audit-guardrails.md). Les approfondissements des points 1 et 3 reformulent l'audit du signal de conversion et la recherche de dépenses gaspillées de « The Paid Ads Operator's Guide to Claude » de Marek Dąbrowski (Adlume, 16/07/2026). Les rappels propres à la France (consentement, Merchant Center, RGPD, promotions, secteurs réglementés) ont été ajoutés dans cette version française.*
