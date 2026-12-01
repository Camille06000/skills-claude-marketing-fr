# Publicités vidéo en motion design (sans visage, entièrement générées)

> Format popularisé par Borja ([@borjafat](https://x.com/borjafat)) et par la recette ouverte de collage animé `super-video-maker` de [Bomx](https://github.com/Bomx/super-video-maker-skill) (en anglais) ; ce guide est une reformulation originale de la méthode, enrichie d'une bibliothèque de plusieurs styles et de leçons de production tirées de sa mise en œuvre de bout en bout.

Produis une publicité vidéo ou une vidéo explicative sans visage de 15 à 45 s à partir d'un simple concept : une affiche fixe stylisée (modèle d'image) → animée par un mouvement discret (modèle image-vers-vidéo) → narrée (synthèse vocale) → sous-titrée mot à mot. Pas de tournage, pas de présentateur, pas de monteur. Le coût par vidéo terminée est d'environ 3 à 6 $ d'appels API (les API sont facturées en dollars) ; durée réelle : environ 15 minutes.

Le format fonctionne parce que l'*image fixe* porte l'idée (un visuel littéral, légèrement surréaliste, par temps fort) et que le *mouvement* ne fait que la faire respirer. Résiste à l'envie de confier la narration à la vidéo : c'est de l'affiche animée, pas du cinéma.

## Quand l'utiliser

- Publicités de concept ou explicatives : une idée rendue concrète (« ton CRM est un tiroir fourre-tout »)
- Vidéo sociale de haut de tunnel (9:16 pour Reels/Shorts/TikTok, 4:5 et 1:1 pour le fil)
- Formats hybrides marque + performance, quand un style propre et reconnaissable bat l'UGC générique
- À NE PAS utiliser pour : les publicités de démo ou de preuve (les captures d'écran vidéo gagnent), les formats témoignage/UGC, tout ce qui exige un vrai plan du produit comme preuve

## Chaîne de production (indépendante du fournisseur)

1. **Script** : 3 à 6 temps forts, 20 à 45 s de voix off. Une idée par temps fort. Le calme et le précis battent le survolté. Termine sur une seule phrase de CTA.
2. **Affiches fixes** : une par temps fort, à partir d'une *formule de style* (ci-dessous). Génère le temps fort 1, valide-le, puis passe-le comme image de référence pour tous les suivants, afin que l'ensemble se lise comme une série. Si le texte d'une étiquette sort illisible, régénère avec une formule plus courte.
3. **Animation** : anime chaque image validée avec un modèle image-vers-vidéo (5 à 8 s par temps fort). Le mouvement appartient aux objets du cadre ; la composition ne doit pas changer.
4. **Voix off + sous-titres** : une seule prise continue en synthèse vocale, transcrite avec un horodatage mot à mot (whisper) ; coupe les temps forts aux fins de phrase, incruste des groupes de 2 à 3 mots.
5. **Assemblage** : concatène les temps forts recoupés sur leur portion de voix off (fige la dernière image pour combler), normalise le volume à `I=-16:TP=-1.5:LRA=11`, exporte au format de chaque emplacement.

**Choix de fournisseurs** (toutes les combinaisons fonctionnent ; la recette ne dépend d'aucun modèle) :

| Étape | Parcours Gemini avec une seule clé | Alternatives |
|---|---|---|
| Images fixes | Nano Banana Pro (`gemini-3-pro-image`), utilisé ici pour la typographie des étiquettes | GPT-Image, Flux, Ideogram |
| Mouvement | Veo 3.1 fast image-vers-vidéo (attention : le 1080p impose des clips de 8 s) | Seedance via fal.ai, Kling, Runway |
| Voix off | Gemini TTS (voix calmes : Charon/Kore) | ElevenLabs, OpenAI TTS |
| Sous-titres | horodatage mot à mot de whisper + incrustation PIL/ASS | CapCut, sous-titres automatiques des plateformes |

**Pour une voix off en français :** vérifie que la voix choisie prononce correctement le français (liaisons, noms de marque, chiffres, « € ») et demande à whisper une transcription en français. Les étiquettes des affiches (`<ÉTIQUETTE>`) s'écrivent en français : contrôle les accents et les apostrophes sur chaque image générée, c'est là que les modèles se trompent le plus.

## La bibliothèque de styles

Cinq rendus éprouvés. Chacun est une formule de prompt à trous ; garde UN seul style par campagne pour que le compte construise une identité visuelle reconnaissable. Les cinq s'animent bien.

Les formules sont données en français, les modèles d'image récents les comprennent. Si un rendu déçoit, teste la même formule traduite en anglais avant de changer de style.

### A. Collage sérigraphié (éditorial, énergie de documentaire « en bref »)
> Affiche en collage sérigraphié à plat, fond uni `<COULEUR>` saturé, léger grain de papier journal. Élément central : une découpe en similigravure noir et blanc de `<SUJET EN TRAIN DE FAIRE LE CONCEPT AU SENS LITTÉRAL>`, traitée comme un autocollant en papier avec un fin contour blanc de découpe, des bords légèrement déchirés et une ombre portée douce. Trame de points visible, rendu de photo éditoriale ancienne, sujet en niveaux de gris. Découpes d'accent : 2 à 4 formes plates (soleil rond crème, zigzag noir, points dispersés). Une étiquette en papier déchiré près du bas avec les mots « `<ÉTIQUETTE>` » en capitales grasses et étroites de type journal. Esthétique risographie imprimée mate, palette limitée. Pas de dégradés, pas de halo, pas de 3D, pas de photoréalisme, pas d'autre texte.

### B. Explicatif vectoriel à plat (net, tech, adaptable à toutes les marques)
> Illustration explicative vectorielle à plat dans le style d'une chaîne scientifique animée haut de gamme : un `<SUJET>` simplifié et sympathique, formes plates franches aux bords nets et arrondis, fond uni `<COULEUR DE MARQUE>`, palette limitée à `<2-3 ACCENTS>`, accents géométriques plats, longues ombres douces, design 2D entièrement plat. Un bandeau rectangulaire net près du bas porte la mention « `<ÉTIQUETTE>` » en capitales grasses sans empattement géométriques. Pas de contours, pas de 3D, pas de photoréalisme, pas de texture, pas d'autre texte.

### C. Diorama en papier découpé (chaleureux, tactile, artisanal haut de gamme)
> Diorama en papier découpé à plusieurs couches : `<SUJET>`, chaque élément découpé à la main dans du papier cartonné de couleur, avec l'épaisseur du papier visible et de vraies ombres portées entre les couches, fond en papier `<COULEUR>` avec des accents en papier découpé, rendu artisanal tactile fait main, avec des coups de ciseaux légèrement imparfaits. Une banderole en papier découpé près du bas porte la mention « `<ÉTIQUETTE>` » en grosses lettres de papier découpé. Éclairage de studio doux sur les couches de papier. Pas de dégradés numériques, pas d'humains photoréalistes, pas d'autre texte.

### D. Bande dessinée pop art (bruyant, arrête le défilement, parfait pour les promos)
> Case de bande dessinée pop art vintage : `<SUJET>`, contours épais à l'encre noire, ombrage en points Ben-Day, aplats de couleurs d'impression (`<PALETTE>`), éclats en étoile de bande dessinée, bordure de case épaisse, texture de papier journal vieilli. Un cartouche de bande dessinée près du bas porte la mention « `<ÉTIQUETTE>` » en lettrage gras de bande dessinée. Esthétique de bande dessinée imprimée des années 1960, léger décalage d'encrage. Pas de 3D, pas de photoréalisme, pas de dégradés, pas d'autre texte.

### E. Pâte à modeler (attachant, forte rupture de schéma)
> Scène en pâte à modeler animée image par image : un `<SUJET>` attachant en pâte à modeler fait main, empreintes de doigts et texture de la pâte visibles, fond et sol en pâte `<COULEUR>`, accessoires massifs en pâte, éclairage de studio chaud et doux comme sur un plateau de film en volume, faible profondeur de champ. Un petit panneau en pâte près du bas porte la mention « `<ÉTIQUETTE>` » en lettres de pâte modelées à la main. Rendu de miniature artisanale. Pas d'illustration 2D, pas d'humains photoréalistes, pas d'autre texte.

## Styles adaptables à la marque (pilotés par des variables)

Les cinq rendus ci-dessus ont du *caractère* : ils imposent leur propre palette. Ce second niveau part *de la marque* : chaque style est défini par des *emplacements*, si bien que les variables de n'importe quelle entreprise s'y glissent et que le résultat se lit comme le système graphique de cette marque.

**Le contrat des emplacements de marque.** Avant de générer, renseigne-les à partir de la charte de la marque (ou de `.agents/product-marketing.md`) :

- `FOND` : le terrain neutre (blanc ou blanc cassé de la marque, ou sombre de la marque)
- `ENCRE` : la couleur du dessin et du texte (gris ou anthracite de la marque, presque noir)
- `ACCENT` : UNE couleur ou UN dégradé de marque, utilisé avec parcimonie (un filet, un faisceau, un carré)
- `ESPRIT TYPO` : la voix typographique de la marque (« grotesque moderne et nette sans empattement », « géométrique sans empattement », « légendes en chasse fixe »)
- Toutes les contraintes propres à la marque (par exemple « dégradés uniquement sur les bordures et les arêtes, jamais en aplat »)

Garde l'accent vraiment rare : un seul élément par image. C'est cette rareté qui donne l'impression d'un travail de design et non d'une image générée.

### F. Trait unique éditorial (le plus universellement adaptable)
> Affiche d'illustration éditoriale minimaliste au trait unique : `<SUJET>`, dessiné entièrement en fines lignes élégantes `<ENCRE>` d'épaisseur constante sur un fond `<FOND>` net, dans le style d'une illustration de blog d'entreprise tech haut de gamme. Composition épurée avec beaucoup d'espace blanc, quelques petits détails d'accent au trait, et UN seul élément `<ACCENT>` discret : `<un fin soulignement d'accent en balayage / un petit arc d'accent>`. Une petite légende près du bas porte la mention « `<ÉTIQUETTE>` » en `<ESPRIT TYPO>`, `<ENCRE>`, capitales espacées, avec un fin soulignement `<ACCENT>`. Précis, technique, raffiné. Pas d'aplat hormis l'accent unique, pas de dégradés, pas de 3D, pas de photoréalisme, pas de texture, pas d'autre texte.

### G. Typographie suisse (la typo EST le visuel : toute marque qui a une police et une couleur)
> Affiche de style typographique international suisse : les mots « `<ÉTIQUETTE>` » composés en très grand dans un `<ESPRIT TYPO>` gras, `<ENCRE>` sur fond `<FOND>`, occupant les deux tiers supérieurs avec un interlignage serré et des bords rognés. Une petite découpe photographique noir et blanc de `<SUJET>` repose sur une fine grille de lignes de base dans le tiers inférieur, alignée sur une grille asymétrique, avec un fin filet `<ACCENT>` et un petit carré `<ACCENT>` pour seule couleur. Lignes de grille légèrement visibles, marges précises, composition mathématique. Plat, imprimé, mat. Pas de dégradés, pas de 3D, pas de décoration, pas d'autre texte que l'étiquette et une petite ligne de légende en capitales espacées.

### H. Filaire lumineux (keynote sombre : outils pour développeurs, marques en mode sombre)
> Affiche sombre et minimaliste de keynote tech : `<SUJET>` rendu comme un élégant dessin filaire en fines lignes gris clair sur un fond `<FOND>` presque noir avec un léger grain de pellicule. De `<l'objet central>` émane un faisceau étroit et doux de lumière en dégradé `<ACCENT>`, seule couleur de l'image, diffus et atmosphérique. De fins cercles concentriques de construction géométrique, à peine visibles. Une légende près du bas porte la mention « `<ÉTIQUETTE>` » en `<ESPRIT TYPO>`, gris clair, capitales espacées, avec un filet en dégradé très fin en dessous. Sobre, haut de gamme, technique. Pas de photoréalisme, pas d'aspect de rendu 3D, pas d'éléments chargés, pas d'autre texte.

### I. Sérigraphie bichromie (marques à forte image photo : du punch éditorial avec deux variables)
> Affiche photo en sérigraphie bichromie franche : une photographie spectaculaire de `<SUJET>`, reproduite en sérigraphie deux couleurs, `<ENCRE>` pour les ombres et `<ACCENT>` pour les hautes lumières, sur un fond de papier `<FOND>` blanc cassé avec un gros grain de trame visible et un léger décalage d'encrage. Composition en forte diagonale, personnage grand et recadré. Une large barre pleine `<ENCRE>` près du bas porte les mots « `<ÉTIQUETTE>` » en réserve, en capitales `<ESPRIT TYPO>` grasses et étroites, avec une petite puce carrée `<ACCENT>`. Énergie d'affiche éditoriale, rendu imprimé mat. Pas de dégradés au-delà de la bichromie, pas de 3D, pas d'autre texte.

**Notes de mouvement pour ce niveau** : F et G s'animent comme des gestes de dessin (les lignes se prolongent, le balayage d'accent se trace tout seul, le texte se cale de quelques pixels) ; H s'anime par une pulsation du faisceau et une impression de rotation lente du filaire ; I par un scintillement du grain et une lente avancée. Les mêmes règles strictes s'appliquent : le mouvement appartient aux éléments existants, la composition ne change jamais.

## Formule du prompt de mouvement

> Mouvement discret et vivant de style `<style>`, uniquement sur les éléments existants. `<UN mouvement littéral lié au concept : la pile gonfle / la flèche grimpe lentement / le mégaphone tremble à chaque cri>`. `<Mouvement d'ambiance secondaire : les accents dérivent, légère avancée de caméra>`. Les éléments visibles maintenant sont les seuls qui apparaîtront jamais ; la composition reste exactement telle qu'elle est. Tout reste `<descripteur de style : un collage imprimé à plat / du vectoriel 2D à plat / du papier découpé / une bande dessinée imprimée / de la pâte à modeler faite main>`. Pas de mouvement de caméra brusque, pas de changement de scène, pas de morphing, pas de texte ajouté.

## Pièges appris à la dure

- **Les modèles vidéo adorent ajouter des « mains d'artisan » photoréalistes** qui entrent dans le cadre, surtout sur les mouvements de pression ou de manipulation, et *les prompts négatifs aggravent le problème* (« pas de mains » est un piège à attention). Ne mentionne jamais les mains ; décris le mouvement comme appartenant aux objets, et ajoute « la composition reste exactement telle qu'elle est ».
- **Contrôle toujours les 2 dernières secondes de chaque clip** : c'est là qu'apparaissent les objets intrus et la dérive de style. Coupe avant ou régénère ; ne publie jamais une image « devenue réaliste ».
- **Un seul mouvement dominant par temps fort.** Deux mouvements, c'est du chaos à la vitesse du fil.
- **La synthèse vocale et whisper divergent sur les mots qui se ressemblent à l'oreille** (en français : « cent » / « sans », « vingt » / « vin », un nom de marque transcrit en mot courant). Relis la transcription en regard du script avant d'incruster les sous-titres ; pour le CTA, préfère une formulation sans ambiguïté phonétique.
- **Garde les sous-titres à l'écart de la bande de l'étiquette** (sous-titres à environ 60 % de la hauteur, étiquette à environ 80 %). Borne les groupes de sous-titres pour que deux ne se chevauchent jamais ; réduis la taille des groupes longs pour qu'ils tiennent.
- **Spécifique à la publicité** : mets la marque ou l'étiquette dans l'affiche elle-même (elle survit à la lecture automatique sans le son), place le concept dès le temps fort 1 (le hook des 3 premières secondes, c'est l'affiche), et exporte en 9:16, 4:5 et 1:1 à partir des mêmes temps forts en régénérant les images fixes pour chaque format plutôt qu'en recadrant.

## Conformité

Personnages entièrement synthétiques : pas de problème de droit à l'image ni de mention UGC, mais vérifie les obligations de signalement des contenus générés par IA sur chaque plateforme (Meta et TikTok étiquettent les médias générés par IA).
N'invente ni statistiques ni témoignages dans la voix off ; appuie chaque affirmation sur un fait vérifiable.

**Point de vigilance en France :** une affirmation chiffrée ou un avis inventé dans une publicité peut relever de la pratique commerciale trompeuse. Si la vidéo annonce un prix ou une réduction, applique les mêmes règles que pour une annonce fixe : prix TTC pour les particuliers, réduction calculée sur le prix le plus bas des 30 derniers jours, pas de fausse urgence. Dans les secteurs encadrés (alcool, santé, finance, crédit), les mentions obligatoires doivent aussi figurer dans la vidéo, de façon lisible. Le cadre européen sur la transparence des contenus générés par IA évolue : vérifie les règles en vigueur avant de diffuser. Ces repères ne remplacent pas un avis juridique.
