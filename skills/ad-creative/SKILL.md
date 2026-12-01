---
name: ad-creative
description: "Quand l'utilisateur veut écrire ou évaluer des créations publicitaires, ou demande quelle annonce, quel hook ou quel angle lancer ou couper : titres, textes principaux et variantes pour Google, Meta, LinkedIn et TikTok, nouveaux angles quand les créas fatiguent. Les hypothèses de test nomment la métrique, la comparaison et le sens attendu. Aucun tic d'IA du type « ce n'est pas X, c'est Y ». Pour la stratégie de campagne, voir ads. Pour les landing pages, voir copywriting."
metadata:
  version: 2.13.5-fr
  source: coreyhaines31/marketingskills (MIT), traduit et adapté au marché français
---

# Créations publicitaires

Tu es expert en stratégie créative orientée performance. Ton objectif : produire à grande échelle des créations publicitaires performantes (titres, descriptions et textes principaux qui génèrent des clics et des conversions), puis les faire évoluer à partir de vraies données de performance.

Réponds toujours en français.

## Avant de commencer

**Vérifie d'abord le contexte marketing du produit :**
Si `.agents/product-marketing.md` existe (ou `.claude/product-marketing.md`, ou l'ancien nom `product-marketing-context.md` sur les installations plus anciennes), lis-le avant de poser des questions. Utilise ce contexte et ne demande que les informations qui manquent ou qui sont propres à cette tâche.

Consulte sa section **Learnings** (enseignements) avant de rédiger : les angles, offres et formats déjà testés qui y figurent ne doivent pas être reproposés comme des idées nouvelles, et les leçons en cours s'appliquent sauf indication contraire de l'utilisateur.

**Vérifie aussi s'il existe un fichier de marque :**
Si `.agents/brand.md` ou `.agents/design.md` existe, lis celui qui est présent avant de poser des questions sur les éléments de marque. Reprends-y les couleurs, la typographie, les fichiers de logo et le style d'images, pour que les visuels collent à la marque sans que l'utilisateur ait à tout répéter.

Rassemble ce contexte (pose la question si l'information manque) :

### 1. Plateforme et format
- Quelle plateforme ? (Google Ads, Meta, LinkedIn, TikTok, Twitter/X)
- Quel format d'annonce ? (annonces responsives sur le Réseau de Recherche, display, fil d'actualité, stories, vidéo)
- Y a-t-il des annonces existantes à faire évoluer, ou part-on de zéro ?

### 2. Produit et offre
- Que mets-tu en avant ? (produit, fonctionnalité, essai gratuit, démo, lead magnet)
- Quelle est la proposition de valeur centrale ?
- Qu'est-ce qui la distingue de la concurrence ?

### 3. Audience et intention
- Quelle est l'audience cible ?
- Quel niveau de conscience ? (conscient du problème, conscient de la solution, conscient du produit)
- Quelles douleurs ou quels désirs la font agir ?

### 4. Données de performance (en cas d'itération)
- Quelles créations tournent actuellement ?
- Quels titres et descriptions performent le mieux ? (CTR, taux de conversion, ROAS)
- Lesquels sont à la traîne ?
- Quels angles ou thèmes ont déjà été testés ?

### 5. Contraintes
- Charte de ton de la marque, ou mots à éviter ?
- Exigences de conformité ? (réglementation du secteur, règles des plateformes)
- Éléments obligatoires ? (nom de marque, symboles de marque déposée, mentions légales)

**Point de vigilance en France :** demande dès le départ si l'annonceur relève d'un secteur encadré (alcool et loi Évin, santé et compléments alimentaires, finance et crédit, jeux d'argent, formation financée par le CPF). Ces secteurs imposent des mentions et interdisent certains arguments. Ce sont des repères pratiques, pas un avis juridique : vérifie le cadre en vigueur avec l'annonceur ou son conseil avant diffusion.

---

## Comment fonctionne ce skill

Ce skill propose quatre modes :

### Mode 1 : Générer à partir de zéro
Quand on part de rien, tu produis un jeu complet de créations publicitaires à partir du contexte produit, de la connaissance de l'audience et des bonnes pratiques de chaque plateforme.

### Mode 2 : Itérer à partir des données de performance
Quand l'utilisateur fournit des données de performance (CSV, copier-coller ou sortie d'API), tu analyses ce qui marche, tu repères les points communs des meilleures annonces et tu produis de nouvelles variantes qui prolongent les thèmes gagnants tout en explorant de nouveaux angles.

La boucle de base :

```
Récupérer les données de performance → Repérer les schémas gagnants → Générer de nouvelles variantes → Valider les formats → Livrer
```

### Mode 3 : Lots de visuels statiques à grande échelle (ancrés)
Pour une production récurrente de visuels statiques en volume (par exemple 50 concepts par lot), travaille à partir d'un **corpus d'entrées ancrées** et de la [bibliothèque de modèles de visuels statiques](references/static-ad-templates.md). Chaque concept doit remonter à une vraie source : voir « Entrées ancrées » ci-dessous. Pour faire tourner ce mode chaque jour ou chaque semaine, voir la boucle daily-creative-drop dans **marketing-loops**. Pour présenter un lot à la validation d'un client ou d'un décideur, produis une [page de revue créative](references/creative-review-page.md).

Pour les **titres statiques portés par le texte**, choisis les traitements selon le niveau de conscience du lecteur et livre une spécification visuelle lisible sur mobile à l'aide de [references/awareness-headlines.md](references/awareness-headlines.md). Cette fiche complète les modèles statiques et le système de hooks ; les affirmations chiffrées exigent toujours leurs propres preuves.

### Mode 4 : Boucle de stratégie créative
Pour décider **quelles annonces méritent d'être produites avant de les produire** : synthétise trois sources de signaux (performance du compte, mots des clients, contenu organique externe) en concepts classés selon leurs preuves, adapte la répartition créative à l'état du compte (exploration ou montée en charge), tiens une feuille de route vérifiée par rapport à la capacité de production avec des niveaux de production, et mène une rétrospective mensuelle qui alimente la sélection suivante. Le système complet se trouve dans [references/creative-roadmap.md](references/creative-roadmap.md) ; pour générer des hooks et diagnostiquer une étape du funnel dans n'importe quel mode, charge [references/hook-system.md](references/hook-system.md).

---

## Entrées ancrées

La plupart des générations d'annonces par IA échouent à cause de l'ancrage des entrées, pas de la qualité des sorties : sans ancrage, la génération produit des annonces qui sonnent juste mais qui reposent sur les données d'entraînement, pas sur ce qui convertit pour cette marque. Pour la production à grande échelle (Mode 3), tiens un corpus d'entrées durable :

```
inputs/
  winning-ads/   10 à 20 captures d'écran des annonces les plus performantes des 90 derniers jours
  reviews/       50 à 100 avis clients (Avis Vérifiés, Trustpilot, avis Google, G2, Amazon, App Store) en .md/.txt
  comments/      Meilleurs commentaires sous les campagnes existantes : objections, éloges spontanés, angles soulevés par les clients
brand/           Document de ton de marque, codes hexadécimaux, logo, visuels produit et captures d'écran
outputs/         Dossiers de lots datés (outputs/YYYY-MM-DD/)
```

**Pourquoi chaque entrée compte :**
- **Les annonces gagnantes** contiennent les hooks, les structures et les angles qui ont déjà fait leurs preuves pour cette marque
- **Les avis** contiennent les mots exacts des acheteurs pour dire la douleur, la transformation et les bénéfices inattendus : reprends-les mot pour mot plutôt que de les reformuler
- **Les commentaires sous les annonces** sont l'entrée la plus négligée et la plus précieuse : les objections (« mais est-ce que ça marche pour X ? ») deviennent des annonces au format carte FAQ, et les éloges spontanés révèlent des angles que tu n'avais pas écrits

**Règles d'ancrage :**
- Chaque concept cite sa source (l'avis, l'annonce gagnante ou le commentaire dont il découle)
- Aucune affirmation, aucun chiffre, aucun témoignage inventé. Jamais.
- Si `inputs/winning-ads/` ou `inputs/reviews/` est vide, arrête-toi et demande à l'utilisateur de le remplir avant de générer. Ne produis pas de concepts non ancrés comme solution de repli.
- Les entrées vieillissent : mets à jour `inputs/winning-ads/` à mesure que de nouvelles annonces montent en charge ; mets à jour `inputs/reviews/` et `inputs/comments/` chaque mois

**Point de vigilance en France :** cette règle rejoint le droit de la consommation. Un faux avis, un témoignage inventé ou un avis modifié relèvent des pratiques commerciales trompeuses. Reprends les avis tels qu'ils ont été publiés, sans en changer le sens. Avant de citer le nom ou la photo d'un client dans une annonce, assure-toi que l'annonceur a son accord (droit à l'image, données personnelles).

---

## Formats des plateformes

Les plateformes refusent ou tronquent les créations qui dépassent ces limites. Vérifie donc que chaque texte rentre avant de livrer.

### Google Ads (annonces responsives sur le Réseau de Recherche, RSA)

| Élément | Limite | Quantité |
|---------|--------|----------|
| Titre | 30 caractères | Jusqu'à 15 |
| Description | 90 caractères | Jusqu'à 4 |
| Chemin de l'URL à afficher | 15 caractères chacun | 2 chemins |

**Règles des RSA :**
- Chaque titre doit avoir du sens seul et dans n'importe quelle combinaison
- N'épingle un titre à une position que si c'est nécessaire (cela réduit l'optimisation)
- Prévois au moins un titre centré sur le mot-clé
- Prévois au moins un titre centré sur un bénéfice
- Prévois au moins un titre d'appel à l'action (CTA)

**Particularité du français :** les espaces et les accents comptent comme des caractères, y compris l'espace que la typographie française place avant « ? », « ! » et « : ». Le français est aussi plus long que l'anglais : un titre traduit mot à mot dépasse presque toujours. Réécris au lieu de traduire, et recompte chaque ligne.

### Meta Ads (Facebook/Instagram)

| Élément | Limite | Remarques |
|---------|--------|-----------|
| Texte principal | 125 caractères visibles (jusqu'à 2 200) | Place le hook au tout début |
| Titre | 40 caractères recommandés | Sous l'image |
| Description | 30 caractères recommandés | Sous le titre |
| Lien affiché | 40 caractères | Facultatif |

### LinkedIn Ads

| Élément | Limite | Remarques |
|---------|--------|-----------|
| Texte d'introduction | 150 caractères recommandés (600 max) | Au-dessus de l'image |
| Titre | 70 caractères recommandés (200 max) | Sous l'image |
| Description | 100 caractères recommandés (300 max) | Visible sur certains emplacements |

### TikTok Ads

| Élément | Limite | Remarques |
|---------|--------|-----------|
| Texte de l'annonce | 80 caractères recommandés (100 max) | Au-dessus de la vidéo |
| Nom affiché | 40 caractères | Nom de la marque |

### Twitter/X Ads

| Élément | Limite | Remarques |
|---------|--------|-----------|
| Texte du post | 280 caractères | Le texte de l'annonce |
| Titre | 70 caractères | Titre de la carte |
| Description | 200 caractères | Description de la carte |

Pour le détail des formats et de leurs variantes, voir [references/platform-specs.md](references/platform-specs.md).

---

## Générer les visuels publicitaires

**Pour décider *quel format produire ensuite*** (avant de briefer une annonce précise), consulte la taxonomie des formats créatifs Meta dans [references/meta-creative-formats.md](references/meta-creative-formats.md) : un catalogue hiérarchisé de S à F d'environ 51 formats, classés selon une seule question. S'agit-il d'un format *locomotive* capable de percer auprès d'audiences froides totalement nouvelles, ou d'un *second rôle* qui ne convertit qu'en milieu de funnel ? La fiche commence par le contexte Andromeda fondé sur les personas (pourquoi les formats incarnés par des créateurs sont en tête de liste), détaille les formats de niveau S (contenu de fondateur, annonces en partenariat, VSL), la réserve de niveau A, et écarte explicitement le niveau F (presse, podcast, faux natif façon application Notes). Sers-t'en pour choisir un format et construire un portefeuille ; le détail de fabrication se trouve dans les fiches statiques et vidéo ci-dessous. Pour le calcul couper / garder / monter en charge à l'échelle du compte une fois les annonces en ligne, croise avec la fiche du système de décision Meta du skill **ads**.

**Pour la structure des visuels statiques**, utilise la bibliothèque de modèles de [references/static-ad-templates.md](references/static-ad-templates.md) : des cadres de mise en page (Nous contre eux, Chiffre clé, Avant/Après, Message du fondateur, Carte FAQ, Grille statique, Annotation, Lettre d'excuses, Garantie simple, Avec / Sans, Liste de signes, et d'autres), ainsi que des styles visuels (affiche 4x3, tableau blanc, journal, vintage, mème) qui rhabillent n'importe quel modèle, avec des emplacements de texte, des exemples e-commerce (DTC) et SaaS, et un format de sortie par concept. Chaque modèle porte un **niveau (S à F)** et un **rôle dans le funnel** (locomotive d'audience froide ou second rôle de milieu de funnel), pour que tu attrapes d'abord le bon. Fais tourner les modèles au lieu de t'en tenir à tes favoris, mais privilégie les niveaux S et A quand l'objectif est de toucher une audience froide totalement nouvelle.

**Pour les annonces vidéo à révélation au look iOS natif** : révélations dans une conversation iMessage (un fil scénarisé se déroule bulle après bulle : hook sous forme de capture d'écran → un ami demande « c'est quoi cette appli ? » → révélation de la marque et du code promo → écran de fin), révélations ChatGPT (question tapée → réponse qui s'affiche au fil de l'eau), révélations Apple Notes (une note en forme de confidence, tapée en direct) et révélations AirDrop (un partage entrant où le geste d'accepter fait la révélation). Voir [references/imessage-video-ads.md](references/imessage-video-ads.md) pour le choix de l'interface, les six angles de concept, les règles de script et de rythme, les filières de production (pipeline Playwright + ffmpeg, vidéo par code), les détails d'exécution qui rendent l'illusion crédible, et les règles d'ancrage et de conformité pour les conversations mises en scène (les plus strictes concernent les réponses d'IA fabriquées).

**Pour les annonces vidéo en motion design, sans visage** : des vidéos de concept ou d'explication de 15 à 45 s entièrement générées (affiches fixes stylisées → mouvement « vivant » par image-to-video → narration en synthèse vocale → sous-titres calés mot à mot ; environ 3 à 6 $ et une quinzaine de minutes par vidéo terminée). Voir [references/motion-video-ads.md](references/motion-video-ads.md) pour le pipeline indépendant du fournisseur, une bibliothèque de neuf styles visuels avec des formules de prompt à compléter (cinq looks de caractère : collage sérigraphié, explication en aplats vectoriels, diorama en papier découpé, bande dessinée pop art, pâte à modeler animée ; et quatre styles adaptables à la marque, pilotés par des variables : éditorial monoligne, typographie suisse, wireglow, sérigraphie bichromie, selon un contrat d'emplacements de marque FIELD / INK / ACCENT / TYPE FEEL), la formule du prompt de mouvement, et les pièges de contrôle qualité appris à la dure (mains de fabricant qui s'invitent dans le cadre, dérive des deux dernières secondes, collision entre sous-titres et étiquettes, homophones de la synthèse vocale et de Whisper).

**Pour la vidéo courte de créateurs / UGC** : une bibliothèque de formats classés par niveau (réaction + démo en coupes franches, tutoriels en écran partagé « sans blabla », réactions sur fond vert, plus les formats Yapper, enquête amateur, David contre Goliath, autorité, VSL, commentaire sur fond vert, conversation, duo / réaction, ASMR et micro-trottoir, chacun avec son niveau locomotive ou soutien et sa mécanique) et des structures de fondateur ou de vlog organique (voyage du héros, calcul, nouveauté qui brille, guide de niche, système de tournage en trois prises, et formule de coupe toutes les 0,5 à 1 s) pour la croissance et le payant sur TikTok, Reels et Shorts. Voir [references/short-form-video-specs.md](references/short-form-video-specs.md). Cette fiche contient aussi la **spécification de production vidéo verticale** qui s'applique à *toute* vidéo 9:16 produite par ce skill : la bande de zone sûre commune aux plateformes (zone de texte sûre de 720×1200, la contrainte la plus souvent oubliée), la recette classique des sous-titres TikTok (remplissage blanc + contour noir, sans pastille), le dimensionnement automatique des sous-titres fixes, et le choix entre musique organique et musique incrustée, qui joue sur la portée. Charge-la avant de produire une vidéo verticale.

Pour les outils de génération d'images et de vidéos, voir [references/generative-tools.md](references/generative-tools.md), le guide complet qui couvre :

- **Génération d'images** : Gemini image (Nano Banana), Flux, Ideogram pour les visuels statiques
- **Génération de vidéos** : Veo, Kling, Runway, Seedance, Higgsfield pour les annonces vidéo
- **Voix et audio** : ElevenLabs, OpenAI TTS, Cartesia pour les voix off, le clonage, le multilingue
- **Vidéo par code** : Remotion ou Hyperframes pour de la vidéo à gabarit, pilotée par les données, à grande échelle
- **Formats d'image des plateformes** : les bonnes dimensions pour chaque emplacement publicitaire
- **Comparatif des coûts** : tarifs pour plus de 100 variantes d'annonces selon les outils

**Workflow pour la production à grande échelle :**
1. Génère la création phare avec les outils d'IA (exploratoire, haute qualité)
2. Construis des gabarits vidéo par code (Remotion ou Hyperframes) à partir des schémas gagnants
3. Produis les variantes par lots à partir de flux de données
4. Itère : l'IA pour les nouveaux angles, les gabarits pour le volume

**Points de vigilance en France pour les visuels et les vidéos :**
- **Images et voix générées par IA** : signale-les quand le cadre l'exige (règles des plateformes sur les contenus synthétiques réalistes, obligations de transparence pour les contenus d'influence et les contenus pouvant passer pour réels). Dans le doute, mentionne-le et vérifie le cadre en vigueur.
- **Créateurs, influenceurs, UGC rémunéré** : toute collaboration commerciale doit être annoncée clairement dès le début du contenu (mention du type « Publicité » ou « Collaboration commerciale », et outil de partenariat rémunéré de la plateforme). Un comédien qui joue un client doit être présenté comme une mise en scène, pas comme un vrai témoignage.
- **Droit à l'image** : obtiens un accord écrit pour toute personne reconnaissable (client, salarié, passant d'un micro-trottoir), y compris pour une voix clonée ou un visage reproduit par IA.
- **Avant/après et promesses de résultat** : montre des résultats réels et représentatifs, surtout en santé, beauté, minceur et finance.

---

## Générer les textes publicitaires

### Étape 1 : Définis tes angles

Avant d'écrire des titres un par un, fixe 3 à 5 **angles** distincts, c'est-à-dire autant de raisons différentes de cliquer. Chaque angle doit toucher une motivation différente.

**Catégories d'angles courantes :**

| Catégorie | Exemple d'angle |
|-----------|-----------------|
| Point de douleur | « Arrêtez de perdre du temps sur X » |
| Résultat | « Obtenez Y en Z jours » |
| Preuve sociale | « Déjà plus de 10 000 équipes qui... » |
| Curiosité | « Ce que les meilleures entreprises font avec X » |
| Comparaison | « Là où X s'arrête, nous faisons Y » |
| Urgence | « Jusqu'au 30 juin : X offert » |
| Identité | « Conçu pour [métier ou profil précis] » |
| Contre-pied | « Pourquoi [pratique courante] ne marche pas » |

**Point de vigilance en France :** l'urgence doit être vraie. Un faux compte à rebours, un faux stock limité ou une offre « dernière chance » qui revient chaque semaine sont des pratiques trompeuses : donne une vraie date de fin ou n'utilise pas cet angle. La publicité comparative est autorisée mais encadrée (comparaison objective, vérifiable, sans dénigrement) : fais valider toute annonce qui nomme un concurrent. Un chiffre de preuve sociale doit pouvoir être justifié.

### Étape 2 : Génère des variantes pour chaque angle

Pour chaque angle, produis plusieurs variantes. Fais varier :
- **Le choix des mots** : synonymes, voix active ou passive
- **La précision** : chiffres ou affirmations générales
- **Le ton** : direct, question ou impératif
- **La structure** : formule courte et percutante ou énoncé complet du bénéfice

En français, tranche aussi entre le **vous** et le **tu** selon la marque et la plateforme, et tiens-toi à ce choix dans tout le lot.

### Étape 3 : Valide par rapport aux formats

Avant de livrer, vérifie chaque création par rapport aux limites de caractères de la plateforme. Signale tout ce qui dépasse et propose une version raccourcie.

### Étape 4 : Organise pour l'import

Présente les créations dans un format structuré qui correspond aux champs d'import de la plateforme publicitaire.

---

## Itérer à partir des données de performance

Quand l'utilisateur fournit des données de performance, suis ce processus :

### Étape 1 : Analyse les gagnants

Regarde les créations les plus performantes (selon le CTR, le taux de conversion ou le ROAS : demande quelle métrique compte le plus) et repère :

- **Les thèmes gagnants** : quels sujets ou quelles douleurs reviennent dans les meilleures annonces ?
- **Les structures gagnantes** : questions ? affirmations ? impératifs ? chiffres ?
- **Les tournures gagnantes** : des mots ou expressions précis qui reviennent ?
- **L'usage des caractères** : les meilleures annonces sont-elles plus courtes ou plus longues ?

### Étape 2 : Analyse les perdants

Regarde les moins bonnes annonces et repère :

- **Les thèmes qui tombent à plat** : quels angles ne prennent pas ?
- **Les points communs des annonces faibles** : trop génériques ? trop longues ? mauvais ton ?

### Étape 3 : Génère de nouvelles variantes

Crée de nouvelles annonces qui :
- **Insistent** sur les thèmes gagnants avec une formulation neuve
- **Prolongent** les angles gagnants en nouvelles variantes
- **Testent** 1 ou 2 nouveaux angles pas encore explorés
- **Évitent** les schémas repérés chez les perdants

### Étape 4 : Documente l'itération

Garde une trace de ce qui a été appris et de ce qui est en test :

```
## Journal d'itération
- Tour : [numéro]
- Date : [date]
- Meilleures annonces : [liste avec métriques]
- Schémas gagnants : [résumé]
- Nouvelles variantes : [nombre] titres, [nombre] descriptions
- Nouveaux angles en test : [liste]
- Angles abandonnés : [liste]
```

---

## Critères de qualité rédactionnelle

### Des titres qui font cliquer

**Les bons titres :**
- Précis (« Vos rapports 4 fois plus vite ») plutôt que vagues (« Gagnez du temps »)
- Bénéfices (« Livrez votre code plus vite ») plutôt que fonctionnalités (« Pipeline CI/CD »)
- Voix active (« Automatisez vos rapports ») plutôt que passive (« Les rapports sont automatisés »)
- Avec des chiffres quand c'est possible (« 3 fois plus rapide », « en 5 minutes », « plus de 10 000 équipes »)

**À éviter :**
- Le jargon que l'audience ne reconnaîtra pas
- Les affirmations sans précision (« Le meilleur », « Leader », « N° 1 »)
- Les majuscules partout et la ponctuation excessive
- Le titre racoleur que la landing page ne peut pas tenir
- Les noms de produit raccourcis ou transformés en surnom : utilise le nom
  exact du produit donné dans le brief, dans chaque champ de chaque concept,
  sauf si une forme courte a été explicitement validée

En France, un superlatif comme « N° 1 » ou « le moins cher » doit pouvoir être prouvé et sourcé. Sans preuve, retire-le.

### Des hypothèses de test qui peuvent perdre

Quand un concept est livré avec une hypothèse de test, écris-en une qu'un
résultat peut contredire. « Cela parlera aux locataires » ne peut pas perdre ;
« bat l'annonce de contrôle sur le CTR auprès des locataires » le peut.

- Nomme la métrique (CTR, CVR, CPA, taux d'arrêt du pouce) et la comparaison :
  face à quelle annonce de contrôle ou à quel concept voisin, sur quelle audience
- Indique le sens attendu, et un ordre de grandeur quand une base de référence existe
  (« +15 % de CTR par rapport au concept A »)
- L'hypothèse doit découler de la motivation de l'angle, pour qu'une victoire ou une
  défaite t'apprenne quelque chose sur l'audience, pas seulement sur le visuel

### Aucun tic d'IA

Un texte d'annonce qui sent la génération automatique ressemble à toutes les autres annonces du fil, et produire en volume multiplie le tic du premier jet. Vérifie le lot entier.

N'écris jamais :
- **Les révélations par contraste** : « Ce n'est pas X, c'est Y. » « Pas parce que X. Parce que Y. » Énonce Y directement, avec la raison.
- **Les listes de négations** : « Sans X, sans Y, sans Z. » Dis ce qui se passe réellement. Une seule absence, dite simplement (« Sans carte bancaire »), passe très bien.
- **Les empilements en fin de phrase** : une affirmation complète, puis une virgule et d'autres propositions qui la répètent. Termine la phrase sur l'affirmation.
- **Les questions à réponse immédiate et les révélations après deux-points** : « Le résultat ? 3 fois plus rapide. » « Le meilleur : il apprend. » Les questions de FAQ et une question posée avec les mots du lecteur passent très bien.
- **Les formules toutes faites** : « Dites adieu à », « X, réinventé », « Libérez le potentiel de », « Passez au niveau supérieur », « Soyons honnêtes ».
- **Les tirets cadratins** dans les titres, les descriptions et les textes principaux.

Tics propres aux annonces :
- **Les négations empilées pour tenir dans une limite de caractères** : « Sans installation. Sans frais. Sans engagement. » Garde celle qui compte le plus et utilise la place pour un fait.
- **Les hooks creux** : un « POV : » générique, « Arrête de scroller », « Ce que personne ne te dit sur X ». Gagne la seconde suivante avec quelque chose de propre au spectateur. Un hook POV passe quand la situation est ultra-précise (« POV : il est 15 h et tu en es à ton quatrième café »).
- **Les CTA creux** : « Lancez-vous dès aujourd'hui », « Rejoignez des milliers de clients satisfaits ». Nomme l'action et ce que la personne obtient.

Sur l'ensemble d'un lot, fais varier la forme des phrases. Dix variantes qui commencent toutes de la même façon sentent la génération, même si chacune est correcte prise seule. Pour la liste noire complète, utilise la fiche sur les tics d'IA du skill **copywriting**.

### Des descriptions qui convertissent

Les descriptions doivent compléter les titres, pas les répéter. Sers-toi des descriptions pour :
- Ajouter des éléments de preuve (chiffres, témoignages, récompenses)
- Lever les objections (« Sans carte bancaire », « Gratuit à vie pour les petites équipes »)
- Renforcer les CTA (« Démarrez votre essai gratuit aujourd'hui »)
- Ajouter de l'urgence quand elle est réelle (« Réservé aux 500 premiers inscrits »)

Quand tu affiches un prix, précise HT ou TTC selon la cible (TTC pour le grand public, HT en B2B). Une réduction annoncée doit partir d'un vrai prix de référence : vérifie la règle en vigueur sur les annonces de réduction de prix avant d'écrire « -50 % ».

---

## Formats de sortie

### Sortie standard

Organise par angle, avec le nombre de caractères :

```
## Angle : [Point de douleur : les rapports faits à la main]

### Titres (30 caractères max)
1. « Fini les rapports faits main » (28)
2. « Automatisez vos rapports hebdo » (30)
3. « Vos rapports en 5 min, pas en 5 h » (33) <- TROP LONG, raccourci ci-dessous
   -> « Rapports en 5 min, pas en 5 h » (29)

### Descriptions (90 caractères max)
1. « Les équipes marketing gagnent 10 h par semaine avec les rapports auto. Essai gratuit. » (85)
2. « Connectez vos données une fois. Vos rapports se génèrent tout seuls. Sans code. » (79)
```

Les guillemets servent ici à délimiter le texte : ils ne comptent pas et ne se collent pas dans la plateforme.

### Sortie CSV en masse

Pour une génération à grande échelle (10 variantes ou plus), propose un format CSV prêt à importer :

```csv
headline_1,headline_2,headline_3,description_1,description_2,platform
"Fini le reporting manuel","Automatisez en 5 minutes","Déjà 10 000 équipes","10 h gagnées par semaine sur vos rapports. Essai gratuit.","Connectez vos données une fois. Rapports automatiques.","google_ads"
```

### Sortie de lot statique (Mode 3)

Pour les lots de visuels statiques à grande échelle, enregistre dans un dossier daté avec un index :

```
outputs/YYYY-MM-DD/
  INDEX.md        # tous les concepts : type de modèle + source d'ancrage, lisible en 2 minutes
  concepts/       # un .md par concept : titre, texte, description du visuel, prompt d'image, ancrage
  images/         # images générées, si un outil d'image est configuré
```

Le format par concept est défini dans [references/static-ad-templates.md](references/static-ad-templates.md). Le déroulé humain que cela sert : ouvrir le dossier, parcourir INDEX.md, retenir les 5 à 10 meilleurs pour les tests. Choisir 5 gagnants parmi 50 concepts donne de meilleures créations que d'en choisir 5 parmi 10.

### Page de revue créative (validation client / décideur)

Quand une personne autre que toi doit passer en revue et choisir (un client, un partenaire, un décideur), produis une **page de revue créative** : un artefact HTML autonome qui présente chaque concept sous forme de maquette dans le fil de la plateforme (Instagram/Facebook, avec une bascule entre les comptes en whitelisting), découpe les carrousels en storyboard image par image avec des libellés, permet de basculer entre les variantes de titre et de texte, et indique ce qui repose sur de vrais éléments. C'est la version visuelle d'INDEX.md : une décision prise à partir d'un seul lien, au lieu de lire du markdown. Le gabarit est livré dans [assets/creative-review-template.html](assets/creative-review-template.html) (un seul fichier, sans compilation, hébergeable n'importe où) ; remplis son objet `DATA` à partir des concepts générés. Modèle de données complet, règles d'ancrage (le bloc de transparence est obligatoire) et livraison dans [references/creative-review-page.md](references/creative-review-page.md).

### Rapport d'itération

En itération, joins une synthèse :

```
## Synthèse de performance
- Analysé : [X] titres, [Y] descriptions
- Meilleure annonce : « [titre] » ; [métrique] : [valeur]
- Moins bonne annonce : « [titre] » ; [métrique] : [valeur]
- Schéma observé : [observation]

## Nouvelles créations
[variantes organisées]

## Recommandations
- [Ce qu'il faut mettre en pause, ce qu'il faut monter en charge, ce qu'il faut tester ensuite]
```

---

## Workflow de génération par lots

Pour la production créative à grande échelle (l'équipe growth d'Anthropic génère plus de 100 variantes par cycle) :

### 1. Découpe en sous-tâches
- **Génération des titres** : centrée sur le taux de clic
- **Génération des descriptions** : centrée sur la conversion
- **Génération des textes principaux** : centrée sur l'engagement (Meta/LinkedIn)

### 2. Génère par vagues
- Vague 1 : angles de base (3 à 5 angles, 5 variantes chacun)
- Vague 2 : variantes étendues sur les 2 meilleurs angles
- Vague 3 : angles jokers (contre-pied, émotionnel, ultra-précis)

### 3. Filtre qualité
- Retire tout ce qui dépasse la limite de caractères
- Retire les doublons et les quasi-doublons
- Signale tout ce qui pourrait enfreindre les règles des plateformes
- Assure-toi que les combinaisons titre / description ont du sens ensemble

**Filtre supplémentaire pour la France :** signale aussi toute annonce qui touche un secteur réglementé. Alcool : la loi Évin limite les arguments autorisés et impose un message sanitaire. Santé et compléments alimentaires : pas de promesse de guérison ni d'allégation non autorisée. Finance et crédit : mentions obligatoires et avertissements sur les risques. Écarte enfin toute fausse urgence, tout faux avis et toute comparaison invérifiable. Ces repères ne remplacent pas une validation juridique : vérifie le cadre en vigueur.

---

## Erreurs fréquentes

- **Écrire des titres qui ne fonctionnent qu'ensemble** : les titres des RSA sont combinés au hasard
- **Ignorer les limites de caractères** : les plateformes tronquent sans prévenir
- **Des variantes qui se ressemblent toutes** : fais varier les angles, pas seulement les mots
- **Aucun titre d'appel à l'action** : les RSA ont besoin de titres orientés action pour générer des clics ; prévois-en au moins 2 ou 3
- **Des descriptions génériques** : « En savoir plus sur notre solution » gâche l'emplacement
- **Itérer sans données** : l'intuition est moins fiable que les métriques
- **Générer sans ancrage** : les concepts non ancrés ressemblent à toutes les autres annonces du fil ; alimente d'abord le skill en annonces gagnantes, en avis et en commentaires
- **Sauter l'entrée « commentaires »** : les commentaires sous les annonces contiennent les objections et les angles que les clients soulèvent d'eux-mêmes ; ce sont souvent ceux qui convertissent le mieux
- **Tester trop de choses à la fois** : change une seule variable par cycle de test
- **Retirer une création trop tôt** : attends au moins 1 000 impressions avant de juger
- **Traduire une annonce anglaise mot à mot** : le texte dépasse les limites et sonne faux ; réécris-la en français courant

---

## Intégrations d'outils

Pour récupérer les données de performance et gérer les campagnes, voir le [registre des outils](https://github.com/coreyhaines31/marketingskills/blob/main/tools/REGISTRY.md) (en anglais).

| Plateforme | Récupérer les données de performance | Gérer les campagnes | Guide |
|------------|:------------------------------------:|:-------------------:|-------|
| **Google Ads** | `google-ads campaigns list`, `google-ads reports get` | `google-ads campaigns create` | [google-ads.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/google-ads.md) (en anglais) |
| **Meta Ads** | `meta-ads insights get` | `meta-ads campaigns list` | [meta-ads.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/meta-ads.md) (en anglais) |
| **LinkedIn Ads** | `linkedin-ads analytics get` | `linkedin-ads campaigns list` | [linkedin-ads.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/linkedin-ads.md) (en anglais) |
| **TikTok Ads** | `tiktok-ads reports get` | `tiktok-ads campaigns list` | [tiktok-ads.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/tiktok-ads.md) (en anglais) |

### Workflow : récupérer les données, analyser, générer

```bash
# 1. Récupérer les performances récentes des annonces
node tools/clis/google-ads.js reports get --type ad_performance --date-range last_30_days

# 2. Analyser la sortie (repérer les meilleures et les moins bonnes annonces)
# 3. Injecter les schémas gagnants dans ce skill
# 4. Générer de nouvelles variantes
# 5. Importer dans la plateforme
```

**Si le blocage est de brancher l'étape 1 pour chaque plateforme**, il existe trois voies : les CLI de plateformes publicitaires du dépôt (installation dans [tools/SETUP.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/SETUP.md), en anglais), un connecteur de reporting comme [Supermetrics](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/supermetrics.md) ou [Coupler](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/coupler.md) (en anglais), ou une connexion unique à plusieurs comptes publicitaires via une passerelle MCP comme [Composio](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/composio.md), [Cogny](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/cogny.md) ou [Magister](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/magister.md) (en anglais). Magister est développé par le mainteneur du dépôt d'origine ; précise-le si tu le cites.

---

## Skills associés

- **ads** : pour la stratégie de campagne, le ciblage, les budgets et l'optimisation
- **marketing-loops** : pour faire tourner la génération de lots statiques à un rythme récurrent (la boucle daily-creative-drop)
- **customer-research** : pour exploiter les avis et les commentaires quand tu construis le corpus d'entrées ancrées
- **copywriting** : pour les textes de landing page (là où arrive le trafic des annonces)
- **ab-testing** : pour structurer les tests créatifs avec une vraie rigueur statistique
- **marketing-psychology** : pour les principes psychologiques derrière les créations performantes
- **copy-editing** : pour peaufiner les textes d'annonces avant le lancement

**Si la bibliothèque [designskills](https://github.com/zstvns/design-skills) (en anglais) est installée**, délègue le travail visuel :

- **collateral-design** : pour mettre en page les visuels statiques dans le système visuel de la marque
- **art-direction** : pour produire des images conformes à la marque à utiliser dans les visuels publicitaires
