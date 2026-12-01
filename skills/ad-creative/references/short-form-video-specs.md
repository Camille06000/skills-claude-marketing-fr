# Vidéo verticale courte : spécifications de production et formats créateurs

La couche de savoir-faire propre aux plateformes, sous toute vidéo 9:16 pour TikTok, Reels ou Shorts : les contraintes qui décident si une bonne idée survit au contact du fil. S'y ajoute une bibliothèque classée par niveaux de formats créateurs/UGC et fondateurs qui performent de façon régulière, en croissance organique comme en payant.

La partie 1 (les spécifications) s'applique à **toutes** les vidéos verticales produites par ce skill : les révélations iMessage de [imessage-video-ads.md](imessage-video-ads.md), les publicités en motion design de [motion-video-ads.md](motion-video-ads.md) et les formats créateurs ci-dessous. La partie 2 est la bibliothèque de formats.

---

## Partie 1 : les spécifications de la vidéo verticale

### Canevas
- **1080×1920 (9:16), 30 images par seconde, MP4.** Les séquences de toute résolution ou orientation sont recadrées au centre pour remplir le cadre (`object-fit: cover`) : mélanger des résolutions sources ne pose pas de problème.

### Zones de sécurité (la contrainte la plus souvent oubliée)
L'interface des plateformes recouvre les bords de l'image : la colonne d'actions, la pile de légendes, le bouton musique et la ligne du compte se placent *par-dessus* ta vidéo. Le texte ou les visuels clés situés dans ces bandes sont masqués. Garde tout à l'intérieur de la **bande de sécurité commune aux plateformes**, c'est-à-dire le pire cas des marges de TikTok et d'Instagram Reels sur un canevas 1080×1920 :

| Bord | À laisser libre | Pourquoi |
|---|---|---|
| **Haut** | 220px | Onglets TikTok + ligne du compte Instagram |
| **Bas** | 500px | Pile légende / musique / CTA (les deux plateformes) |
| **Gauche** | 180px | Symétrie avec la droite |
| **Droite** | 180px | Colonne d'actions (j'aime/commentaire/partage/musique) |

**Résultat : une bande de texte centrée de 720×1200, de y=220 à y=1420.** Compose toutes les légendes et tous les visuels porteurs de sens à l'intérieur. Avant une diffusion importante, contrôle l'aperçu avec un calque de zones de sécurité. (Ces chiffres bougent avec les mises à jour des applications : revérifie-les de temps en temps ; c'est un pire cas bien documenté, pas une loi définitive.)

### Style des légendes (TikTok classique)
Remplissage blanc, contour noir, **pas de pastille de fond** : le rendu natif, qui se lit comme du contenu organique et non comme une publicité :

```css
color: #fff;
font-family: "TikTok Sans", sans-serif;  /* or a close variable sans; embed it, don't assume it's installed */
font-weight: 700;
paint-order: stroke fill;                  /* stroke behind fill — keeps glyphs crisp */
-webkit-text-stroke: 8px #000;
text-shadow: 0 2px 10px rgba(0, 0, 0, 0.35);
```

Lecture des commentaires du code : ligne `font-family`, « ou une police variable sans empattement proche ; embarque-la, ne suppose pas qu'elle est installée » ; ligne `paint-order`, « le contour passe derrière le remplissage, ce qui garde des lettres nettes ». Vérifie aussi que la police embarquée contient bien les caractères accentués du français (é, è, à, ç, œ) et le symbole €.

- **Les légendes sont statiques** : aucune transition d'entrée ou de sortie. Une légende est pleinement visible dès la première image de sa fenêtre, et sa fenêtre correspond exactement à son segment vidéo (même début, même fin). Des légendes animées donnent l'impression d'un contenu « fait par une marque ».
- **Taille ajustée automatiquement à la bande.** Pars d'environ 58px et réduis par pas d'environ 2px jusqu'à ce que le texte tienne dans la bande de sécurité (boîte d'ajustement d'environ 1150px de haut), avec un plancher d'environ 26px. Ne déborde jamais de la bande, ne coupe jamais une lettre. Les hooks en long pavé de texte sont une entrée *prise en charge*, pas un cas d'échec : ils rétrécissent, c'est tout. Refais la mesure une fois la police réellement chargée (`document.fonts.ready`) pour que le calcul se fasse sur la vraie police et non sur une police de secours.

### Réglages audio par défaut (et le choix son natif ou son intégré)
- **Coupe le son des clips par défaut ; laisse une seule piste musicale porter le son.** Le son par clip s'active au cas par cas (par exemple garder la voix d'un créateur à plein volume, couper celui des plans d'illustration).
- **Fais un fondu de sortie de la musique sur les 0,8 dernière seconde environ** : une coupure sèche vers le silence donne l'impression d'un bug.
- **Le choix en organique :** pour du TikTok/Reels organique, publie souvent **sans musique intégrée** et ajoute le son en tendance *dans l'application*. L'algorithme de la plateforme récompense le son natif ou en tendance, et un son ajouté dans l'application peut être découvert et réutilisé par d'autres. **Intègre la musique au fichier** pour les publicités payantes et partout où tu ne peux pas attacher un son natif (certaines publications croisées, certaines plateformes). Cette seule décision pèse réellement sur la portée organique.

**Point de vigilance en France :** les sons en tendance de la bibliothèque grand public ne sont en général pas utilisables pour un contenu commercial. Pour un compte professionnel ou une publicité, utilise la bibliothèque musicale commerciale de la plateforme ou une musique dont tu détiens la licence, et vérifie les conditions en vigueur.

### Déterminisme (si tu génères par programme)
Les rendus doivent être reproductibles : pas d'horloge (`Date.now()`), pas de `Math.random()`, pas d'appel réseau au moment du rendu. Mêmes entrées → même MP4, à chaque fois. (Valable que tu sois sur Remotion, HyperFrames ou une chaîne ffmpeg ; voir le skill `video` pour le choix de l'outil.)

---

## Partie 2 : la bibliothèque de formats créateurs

Des formats courts portés par l'UGC et les créateurs, qui performent de façon fiable en organique comme en payant. Chacun est une *structure*, pas un script : alimente-le avec tes propres images et ton propre hook. Tous respectent la partie 1.

**Les niveaux** classent un format sur un seul axe : est-ce qu'il *fait passer à l'échelle une publicité à froid vers des audiences entièrement nouvelles* (un format « licorne » de passage à l'échelle), ou est-ce qu'il *convertit seulement des personnes déjà en milieu ou en bas de tunnel* (un format « second rôle ») ? **S** = les rares formats qui passent à l'échelle à froid et portent en même temps beaucoup de pédagogie. **A** = passe bien à l'échelle. **B** = second rôle solide dans les bonnes conditions. **C** = situationnel ou lourd sur le plan opérationnel (droits, talent particulier, ou plus simple à reconstituer qu'à capter). Construis un *portefeuille* réparti sur les niveaux : n'attends pas de chaque format qu'il passe à l'échelle. La diffusion par persona de Meta explique pourquoi les formats incarnés par un créateur (Yapper, Enquête, Autorité, VSL) sont classés si haut : ils atteignent les personas de façon native, par les créateurs que ces personas suivent déjà. Pour la taxonomie complète des 51 formats et la place de chacun, voir [meta-creative-formats.md](meta-creative-formats.md) (fiche compagne) et la logique de niveaux et de portefeuille dans [ads/references/meta-decision-system.md](../../ads/references/meta-decision-system.md).

**Point de vigilance en France (valable pour tous les formats ci-dessous) :** un créateur rémunéré ou qui a reçu le produit en échange d'un contenu fait une collaboration commerciale. Elle doit être signalée de façon claire et visible pendant toute la vidéo (« Publicité » ou « Collaboration commerciale »), en organique comme en publicité. Prévois aussi un contrat écrit avec le créateur, qui couvre les droits d'utilisation en publicité payante. Vérifie le cadre en vigueur sur l'influence commerciale.

### Format 1 : Réaction + démo (coupe franche) · A
**Forme :** clip de réaction d'un créateur avec une légende de hook → **coupe franche** vers un enregistrement d'écran de démo de l'application ou du produit. Environ 9 à 12 s au total.

```
[ réaction · ~3 s · légende de hook ] → [ démo · durée complète · légende de résultat facultative ]
```

- **Quand :** tu as (ou tu peux obtenir) une réaction de créateur qui sonne vrai et une démo nette. Le format UGC à tout faire pour les applications et les outils.
- **La légende de hook** accompagne le segment de réaction et fait tout le travail de vente : c'est elle, la publicité. Écris-la comme le monologue intérieur de la réaction (« j'allais craquer et cette appli m'a fait changer d'avis »), pas comme une promesse produit.
- **La coupe franche est le mécanisme** : aucune transition. La réaction gagne l'attention, la coupe livre la récompense. Une seconde légende facultative sur la démo ancre le résultat (« 12 envies sur 12 surmontées »).
- Approvisionnement : les vraies réactions UGC sont le goulot d'étranglement ; le format ne vaut que par l'authenticité de la réaction.

### Format 2 : Tutoriel en écran partagé « sans blabla » · B
**Forme :** tutoriel muet et rapide. Introduction en plein écran → **écran partagé 50/50** (la saisie ou l'action sur une moitié, le résultat en direct sur l'autre), légendes d'étapes sur la jointure. La promesse « …mais sans blabla » = de la valeur pure, aucune parole.

```
[ intro · plein écran · hook ] → [ écran partagé : entrée | sortie · légendes d'étapes ordonnées sur la jointure ]
```

- **Quand :** un tutoriel où *montrer* vaut mieux que *raconter* : parcours de configuration, démonstrations de prompts, tutoriels d'outils. Le silence est l'argument de vente (les gens regardent sans le son ; « sans blabla » filtre les personnes à forte intention).
- **Les légendes portent les étapes** : ordonnées, statiques, une par temps fort, placées sur la jointure pour que les deux moitiés restent visibles. Taille automatique selon la partie 1.
- Pas de voix off ; musique seule (voir la note sur le son organique). Rythme serré : les temps morts tuent la rétention.

### Format 3 : Réaction sur fond vert · A
**Forme :** une vidéo est lue en plein écran ; le créateur est **détouré de son arrière-plan** (fond vert ou segmentation) et incrusté par-dessus, en train de réagir au contenu ou de le commenter. En option, il démarre au centre, puis rétrécit et glisse dans un coin pour laisser la vidéo du dessous prendre toute la place.

```
[ vidéo plein écran (ex. un enregistrement d'écran / une autre publication) + créateur détouré en incrustation · texte de hook facultatif ]
```

- **Quand :** réagir à la publication d'un concurrent, à une tendance, à un enregistrement d'écran ou à ton propre produit : le format natif de TikTok « laissez-moi réagir à ça ». Il se lit comme un commentaire, que l'algorithme et l'audience traitent comme de l'organique.
- **Les deux bandes-son peuvent coexister** (vidéo du dessous + créateur), contrairement à la règle du son coupé par défaut : ici, la voix de la réaction est justement l'intérêt.
- Le glissement dans le coin (le créateur démarre en grand pour installer sa présence, puis rétrécit pour laisser respirer le contenu) est le geste signature.

**Point de vigilance en France :** réagir à la publication d'un concurrent dans une publicité touche à la publicité comparative et au dénigrement. Tiens-t'en à des faits exacts et vérifiables, sans moquerie sur la marque, et n'utilise pas la vidéo d'un tiers sans son accord.

### Format 4 : Yapper (face caméra) · A
**Forme :** un créateur parle directement à la caméra et raconte une histoire personnelle qui aboutit à ton produit. Aucune coupe n'est nécessaire : l'histoire *est* la publicité. Environ 20 à 60 s.

```
[ créateur face caméra · phrase de hook en premier · histoire personnelle → le produit comme dénouement ]
```

- **Quand :** tu as le *bon* créateur (une personne perçue comme un cran au-dessus du spectateur, enthousiaste et précise) et une histoire *scénarisée* avec un vrai arc narratif. Difficile à réussir, car il faut que créateur, script et décor fonctionnent ensemble, mais le format passe à l'échelle sur des audiences froides quand il prend.
- **Mécanique :** ouvre sur une prise de position forte ou un hook d'histoire (« j'ai failli résilier cette appli trois fois »), pas sur une promesse produit. Structure en hook → histoire → le produit qui entre comme le tournant, jamais comme une liste de fonctionnalités. Légendes activées (style de la partie 1) ; un décor sans apprêt (voiture, marche, un seul endroit) fait natif. Une énergie plate tue le format : c'est l'interprétation qui le porte.
- Le casting est le goulot d'étranglement : le format échoue bien plus souvent à cause du mauvais créateur qu'à cause du mauvais script.

### Format 5 : Enquête d'amateur · A
**Forme :** un créateur « enquête » sur ton produit, ta niche ou une question, au nom du spectateur : il se rend sur place, compare les options, teste les promesses. L'arc de la découverte est le moteur de rétention.

```
[ le créateur pose la question · part enquêter (images réelles) · arrive à ton produit comme conclusion ]
```

- **Quand :** ton produit gagne à la comparaison ou résiste à l'examen : l'enquête mérite la recommandation au lieu de l'affirmer. Le format passe à l'échelle à froid parce qu'il se regarde comme un contenu, pas comme une publicité.
- **Mécanique :** pose une vraie question (« les extensions de garantie des concessionnaires valent-elles vraiment le coup ? »), laisse le créateur faire le travail de terrain devant la caméra, et laisse ton produit apparaître comme la *conclusion à laquelle l'enquête est arrivée*, pas comme une case sponsor. La captation dans le monde réel (lieux, comparaisons) fait la crédibilité.

### Format 6 : David contre Goliath · A
**Forme :** positionne la marque comme l'outsider (David) face à une grande industrie, un acteur installé ou un statu quo défaillant (Goliath). Un récit où l'on prend parti pour toi.

```
[ nommer le Goliath (le méchant / la norme défaillante) · le combat de la marque contre lui · pourquoi tu gagnes / en quoi tu es différent ]
```

- **Quand :** tu as un véritable antagoniste : un acteur installé devenu trop lourd, une pratique du secteur qui arnaque les gens, un choix par défaut de la catégorie moins bon que le tien. L'histoire donne au spectateur *envie* que tu gagnes.
- **Mécanique :** rends le Goliath concret et l'enjeu émotionnel ; l'origine de la marque (« on a créé ça parce que X ne marchait pas ») en est le moteur. S'associe naturellement à une prise de parole du fondateur. Ne fabrique pas un méchant qui n'existe pas : le format tient ou s'effondre sur un antagoniste authentique.

**Point de vigilance en France :** vise une pratique ou un statu quo plutôt qu'un concurrent nommé. Citer une marque oblige à respecter les règles de la publicité comparative (comparaison objective, vérifiable, non trompeuse) et expose au reproche de dénigrement.

### Format 7 : Autorité · A
**Forme :** un expert diplômé (médecin, dermatologue, ingénieur, praticien) présente ou recommande le produit en s'appuyant sur son expertise.

```
[ expert face caméra (titres clairs) · le problème dans son domaine · pourquoi ce produit est la bonne réponse ]
```

- **Quand :** des niches ultra-concurrentielles où tout repose sur la confiance (compléments alimentaires, soins de la peau, santé, tout secteur réglementé), là où un titre convainc quand l'UGC n'y arrive pas. Apporte de la validation et de la diversité créative au-delà de l'UGC de créateurs.
- **Mécanique :** l'expert doit être réel, et les affirmations doivent être vraies et étayées : c'est le format le plus proche du risque réglementaire. Fais passer les allégations de santé, médicales ou financières par une relecture juridique ; n'invente jamais de titres et ne fais jamais dire à un expert ce qu'il n'a pas dit. Applique strictement les règles « Données vérifiées » du skill.

**Point de vigilance en France :** les professionnels de santé sont soumis à des règles déontologiques qui limitent fortement leur participation à une publicité, et les allégations de santé sur les aliments et les compléments alimentaires sont encadrées au niveau européen. Avant de tourner, fais vérifier que l'expert a le droit d'apparaître et que chaque allégation est autorisée.

### Format 8 : VSL (lettre de vente vidéo) · S
**Forme :** vidéo longue (de 60 s à plusieurs minutes) à réponse directe, qui éduque avant de vendre : problème → mécanisme → preuve → offre.

```
[ hook + problème · pourquoi ça arrive (le mécanisme) · la solution + la preuve · l'offre + le CTA ]
```

- **Quand :** la vente demande de la *pédagogie en amont* : santé, bien-être, forme, finance, tout ce pour quoi l'acheteur doit comprendre le mécanisme avant de convertir. L'un des rares formats qui passent à l'échelle à froid et portent en même temps beaucoup d'enseignement, d'où le niveau S.
- **Mécanique :** tout se joue dans le script : un hook de problème resserré, un mécanisme crédible, des preuves empilées et une offre claire. La rétention se construit temps fort par temps fort (boucles ouvertes, tournants en milieu de script qui apportent un fait nouveau). Légendes d'un bout à l'autre ; une vraie personne ou une voix off sur des plans d'illustration fonctionnent toutes les deux. C'est d'abord une discipline d'écriture : investis dans le script.

**Point de vigilance en France :** dans une VSL, l'offre finale concentre les risques : prix TTC pour les particuliers, réduction calculée sur le prix le plus bas des 30 derniers jours, pas de date limite ou de stock limité inventés, et les mentions obligatoires du secteur (finance, crédit, santé) à l'écran et lisibles.

### Format 9 : Commentaire sur fond vert · A
**Forme :** le créateur parle *par-dessus* des images en plein cadre (captures d'écran, plans du produit, graphiques, page d'un concurrent) et associe un propos pédagogique au visuel auquel il se réfère. (À distinguer de la réaction du format 3 : ici, c'est une incrustation qui *enseigne*, pas une réaction à une publication.)

```
[ créateur détouré + images de référence plein cadre derrière lui · narration pédagogique calée sur ce qui est à l'écran ]
```

- **Quand :** l'habillement, et tout ce qui a un angle pédagogique où *montrer la chose en l'expliquant* vaut mieux que parler seul. Se lit comme un commentaire ou un cours, que la diffusion traite comme de l'organique.
- **Mécanique :** change l'image de fond à chaque temps fort de la narration (le visuel doit toujours illustrer le point en cours). La voix du créateur porte l'ensemble ; garde un propos réellement utile, pas un argumentaire déguisé.

### Format 10 : Conversation · B
**Forme :** deux personnes dans un véritable échange (interview, dialogue, ping-pong) où le produit apparaît naturellement dans la conversation.

```
[ deux personnes qui discutent · un véritable échange de questions et de réponses · le produit entre dans le dialogue ]
```

- **Quand :** tu peux mettre en scène une dynamique à deux qui sonne vrai, et le produit s'insère dans un moment naturel de la conversation. Second rôle solide ; convertit plus qu'il ne passe à l'échelle à froid.
- **Mécanique :** difficile à exécuter : l'alchimie et le naturel font tout ; un dialogue qui sent le script tue le format. Il est à son meilleur quand l'échange fait émerger une vraie objection et y répond dans le fil de la discussion.

### Format 11 : Duo / Réaction · C (droits nécessaires)
**Forme :** réagis à la vidéo d'un autre créateur, fais un duo ou un collage (stitch) : ton commentaire à côté de son clip ou à la suite.

```
[ clip du créateur d'origine · ta réaction / ton duo / ton collage en réponse ]
```

- **Quand :** une publication précise mérite une réponse et te donne accès à des poches d'audience entièrement nouvelles. Situationnel.
- **Mécanique :** **il te faut les droits** du créateur d'origine pour utiliser ses images dans une publicité payante : c'est le verrou opérationnel, pas la création. Sans droits clairement obtenus, ne le diffuse pas en publicité.

### Format 12 : ASMR · C
**Forme :** vidéo centrée sur les sensations et guidée par le son (tapotements, déballage, application, texture), avec le produit comme objet sensoriel.

```
[ action sensorielle en gros plan · produit au premier plan · le son ASMR porte la vidéo (pas de voix off) ]
```

- **Quand :** produits pour animaux, beauté, alimentation ou produits tactiles, quand l'expérience sensorielle *est* l'attrait. Situationnel, et il faut le bon créateur natif de l'ASMR.
- **Mécanique :** déroge à la règle du son coupé par défaut : le son est justement l'intérêt ; capte-le proprement. Il faut un talent qui tourne réellement de l'ASMR ; un créateur généraliste ne peut pas imiter ce savoir-faire sensoriel.

### Format 13 : Micro-trottoir · C (« souvent mieux vaut le reconstituer »)
**Forme :** questions posées à des passants dans la rue, réelles ou reconstituées, pour saisir des réactions spontanées à ton produit ou à une question sur ta catégorie.

```
[ mise en place dans la rue · question aux passants · réponses spontanées → ton angle ]
```

- **Quand :** tu veux la crédibilité d'une réaction publique non scénarisée. Situationnel, et lourd à capter honnêtement sur le plan opérationnel.
- **Mécanique :** la captation honnête est pénible (autorisations, prises inutilisables, météo, chance), si bien que ce format est **souvent mieux mis en scène ou reconstitué** avec le même langage visuel : la version reconstituée est plus rapide, maîtrisable, et se lit de la même façon. Si tu le mets en scène, garde des affirmations vraies (les « Données vérifiées » s'appliquent toujours).

**Point de vigilance en France :** filmer des passants suppose leur autorisation écrite pour une diffusion publicitaire (droit à l'image). Si la scène est jouée par des comédiens, ne présente pas leurs répliques comme de vrais avis de clients : un faux témoignage peut relever de la pratique commerciale trompeuse.

### Structures de vlog fondateur / organique

Pour les **publicités vidéo incarnées par le fondateur** et les contenus de marque d'allure organique, quatre structures narratives (Oren John) donnent au fondateur quelque chose à *dire*, et un système de tournage et de montage rend la production rapide. Ce n'est pas un niveau à part : c'est l'arc narratif *à l'intérieur* d'un Yapper, d'une Enquête ou d'un vlog. Le contenu du fondateur est en général le *premier* contenu très performant d'une marque : raconter *pourquoi* tu as créé la marque crée d'emblée un lien avec les acheteurs qui ont le même problème.

**Les quatre structures (choisis l'arc, puis tourne en fonction) :**
- **Le voyage du héros** : fais passer ce qui se passe dans l'entreprise par cette trame : problème → contexte → tentative → échec → déclic → percée → suspense. Le changement de regard compte plus que les événements. Cela te permet de publier *moins* : un excellent vlog-récit par semaine peut battre du contenu quotidien, parce que les gens suivent le parcours. (Pour cet arc précisément, tu peux soumettre la situation brute à un LLM *pour le plan uniquement* : donne le contexte de marque et de persona, demande un plan de voyage du héros de 60 à 90 s, puis écris les mots toi-même.)
- **Les chiffres** : l'argent comme levier : un détail des coûts ou un défi à budget fixe (« J'ai dépensé 200 € en publicités Meta. Voici le détail. »). L'*étonnamment bon marché* fait mieux que le cher ; la question de l'accessibilité crée une curiosité intrinsèque. N'utilise pas le luxe comme hook : il ne passe pas à l'échelle et se lit comme de la frime.
- **L'objet qui brille** : appuie-toi sur quelque chose de visuellement inédit que le spectateur n'a jamais vu et auquel tu as *accès* (ton atelier, une machine, un procédé artisanal, un salon professionnel). Jamais l'argent ni le luxe comme objet qui brille.
- **Le guide de niche avec expertise** : commente le monde réel à travers ton regard de professionnel (« ce que j'éviterais en tant qu'architecte d'intérieur », filmé en magasin). Un point de vue d'*apprenant* fonctionne aussi : sois simplement honnête sur ce que tu es. Sortir sur le terrain est le raccourci, pendant que tout le monde parle dans sa voiture.

**Le système de tournage en trois valeurs de plan** (rend rapide tout ce qui précède) :
- Filme chaque moment **de trois façons : serré / moyen / large (0,5x)** pour tirer le maximum d'images utilisables de chaque moment.
- **Des clips de 2 à 3 secondes seulement** : beaucoup de petits clips, jamais de longues prises en balade (assemblage facile sur la timeline).
- **Règle du mouvement :** si le sujet bouge, tiens le téléphone immobile ; si rien ne bouge, ajoute une lente avancée ou un glissement latéral.
- Fais d'abord l'activité, puis repasse à la fin (environ 5 min) pour prendre trois angles de 10 à 12 choses : cela interrompt moins.
- Un dossier par sortie dans le téléphone ; **mets en favori ton meilleur « plan de hook »** pour que l'ouverture soit choisie d'avance. Prends **au moins 5 plans de toi** : tu es le fil conducteur.

**La formule des coupes de 0,5 à 1 s** (le montage) : chaque plan dure **0,5 à 1 seconde** ; une voix off de 45 secondes devient environ 45 plans d'une seconde. Enregistre d'abord la voix off ou la piste parlée, pose les clips dessous, réordonne, recoupe. Monte dans CapCut ou dans l'application Edits d'Instagram : inutile de sortir Premiere ou DaVinci. Cette cadence de coupe est la cousine, à vitesse de vlog, de la coupe franche du format 1, et c'est elle qui donne aux images une impression d'énergie plutôt que de lenteur.

---

*Les spécifications de la vidéo verticale (bande de sécurité, recette des légendes, taille automatique, son organique ou intégré) et les trois premiers formats créateurs sont condensés à partir de `reelclaw-templates` de Daniel Hangan (construit sur HyperFrames de HeyGen ; TikTok Sans redistribuée sous licence SIL OFL 1.1) : méthodes créditées, aucun code repris. La bibliothèque de formats classée par niveaux (Yapper, Enquête, David contre Goliath, Autorité, VSL, et la logique de niveaux) est adaptée du classement des types de créations Meta de Dara Denney ; les structures de vlog fondateur / organique, le système de tournage en trois valeurs de plan et la formule des coupes de 0,5 à 1 s sont adaptés des méthodes de vlog et de face caméra d'Oren John : sources créditées, formulation originale. Les chiffres des zones de sécurité sont un pire cas commun aux plateformes ; revérifie-les sur l'interface actuelle des applications. Pour le choix des outils qui servent à produire réellement ces vidéos, voir le skill `video`.*
