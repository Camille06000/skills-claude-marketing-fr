# Publicités vidéo « reveal » au format iOS natif (iMessage, ChatGPT, Notes d'Apple, AirDrop)

Une famille de formats vidéo 9:16, natifs des réseaux sociaux, qui recréent en temps réel une interface iOS familière et laissent la marque apparaître à l'intérieur. Le format phare est le **reveal par conversation iMessage** : quelqu'un envoie la capture d'écran d'un résultat ou d'un produit, un ami réagit et demande ce que c'est, et la conversation dévoile la marque, en général avec un code promo. Les bulles de message apparaissent une à une pendant environ 15 à 22 secondes, avec les vrais sons d'envoi et de réception, puis un écran de fin fixe aux couleurs de la marque pose le CTA. La même architecture sert aux **reveals ChatGPT**, aux **reveals Notes d'Apple** et aux **reveals AirDrop**, traités plus bas dans [Autres surfaces iOS natives pour le reveal](#autres-surfaces-ios-natives-pour-le-reveal).

Le format fonctionne parce qu'il emprunte l'interface la plus lue au monde. Un fil de discussion est une mise en scène familière, qui capte fortement l'attention : il reproduit la façon dont les vraies recommandations circulent, donc le spectateur se penche au lieu de faire défiler. Le CTA arrive sur le ton de la conversation (« mets le code PACKOFFERT ») et non comme un argumentaire appuyé : le réflexe de passer la pub ne se déclenche qu'une fois le message déjà passé. Ne le diffuse que comme un emplacement payant clairement identifié (la mention « Sponsorisé » de Meta fait le travail d'information) ; ne le poste jamais en organique comme s'il s'agissait d'une vraie conversation qui aurait fuité.

Crédit : cette fiche synthétise le format popularisé par Shiv Sakhuja et l'équipe Gooseworks ([@shivsakhuja](https://x.com/shivsakhuja), [gooseworks-ai/gooseworks-ads-skills](https://github.com/gooseworks-ai/gooseworks-ads-skills), en anglais), qui indiquent que ce format obtient de très bons résultats sur Meta.

---

## Quand utiliser ce format

**Bien adapté :**
- Les publicités de réaction ou de découverte, où la chute est la curiosité du destinataire (« attends, c'est quelle appli ? »)
- Les offres avec code promo : donné dans la conversation, le code fait beaucoup moins « pub » qu'affiché sur un carton
- Les produits dont le résultat se prête à la capture d'écran : un chiffre, un tableau de bord, un reçu, un avant/après
- Les angles façon UGC quand tu n'as pas de créateurs UGC sous la main

**Mal adapté :**
- Les achats B2B réfléchis, où un échange de textos décontracté nuit à la crédibilité
- Les produits qui n'ont rien de visuel ni de chiffré à capturer (corrige d'abord le hook, pas le format)
- Les marques dont la validation conformité ne peut pas approuver des conversations mises en scène (secteurs réglementés : vérifie d'abord)

**Plateformes :** conçu pour les emplacements Reels et Stories de Meta (9:16, 1080×1920), avec une variante 1:1 recadrée au centre pour le fil d'actualité. Fonctionne sur TikTok et YouTube Shorts avec le même fichier master.

---

## Conformité et ancrage dans le réel

C'est une **mise en scène** : une conversation écrite, pas une vraie. C'est un procédé publicitaire classique et légitime, mais deux règles le gardent honnête et du bon côté des lignes directrices de la FTC (l'autorité américaine citée par la source) :

1. **Chaque affirmation du fil doit être vraie pour le produit.** Le chrono de la course, le calcul des économies, les « 5 minutes par jour » : rattache chacune à un vrai résultat client, à un avis ou à un fait produit vérifiable, exactement comme l'exigent les règles sur les données d'entrée vérifiées (Grounded Inputs) de SKILL.md. La conversation est fictive ; les faits qu'elle contient ne peuvent pas l'être.
2. **Ne présente pas le fil comme un vrai témoignage.** Pas de vrais noms de clients, pas de formule du type « voici un vrai message d'un client », pas de recommandation inventée. Le format convainc parce qu'on reconnaît la situation, pas parce qu'il se fait passer pour un document authentique.

Si une affirmation exige une mention sur ta landing page, elle l'exige aussi sur cette publicité.

**Point de vigilance en France :** les mêmes deux règles valent ici. Une publicité doit être identifiable comme telle, et un faux témoignage ou un faux avis de consommateur est une pratique commerciale trompeuse. Les recommandations de l'ARPP vont dans le même sens. Si le fil est porté par un créateur rémunéré, la mention « Publicité » ou « Collaboration commerciale » doit rester visible pendant tout le contenu. Un code promo doit correspondre à une offre réelle, avec ses conditions accessibles. Dans les secteurs réglementés (santé, finance, alcool avec la loi Évin, formation financée par le CPF), fais valider le script avant de produire. Ce sont des repères pratiques, pas un avis juridique : vérifie le cadre en vigueur.

---

## Angles de concept

La plupart des publicités iMessage entrent dans l'un de ces six angles. Choisis l'angle avant d'écrire la moindre ligne : l'échec le plus courant (« le script est correct mais la pub sonne faux ») vient d'un angle mal choisi, pas de mauvaises répliques. Les hooks les plus forts partagent l'un de ces trois traits : un chiffre précis, un petit geste de confiance en soi, ou un mécanisme produit physiquement inédit.

| Angle | La pièce jointe qui sert de hook | Le reveal |
|---|---|---|
| **Le résultat en capture d'écran** | Un chiffre qui se vante tout seul : chrono de course, récap d'appli, statistique d'un tableau de bord | « X minutes par jour. c'est tout. » |
| **L'installation qu'on montre** | Une photo de ton espace : mini salle de sport dans un studio, coin dossard et affaires de course, bureau | « c'est toute mon installation » |
| **Le moment de la résiliation** | Un justificatif : e-mail de résiliation de la salle de sport, page « abonnement résilié » | « X €/mois → Y €/mois. fais le calcul » |
| **La fonctionnalité comme chute** | Un court clip du mécanisme du produit en action | Le mécanisme *est* la marque |
| **L'ami qui demande (inversé)** | C'est *l'ami* qui ouvre sur l'étonnement : « mais comment tu fais 😭 » | C'est *toi* qui réponds avec la marque |
| **Le reçu comme hook** | Un document financier banal : relevé, reçu de l'App Store | Un petit geste de confiance en soi |

---

## Anatomie de la publicité

```
0:00  La pièce jointe du hook arrive (la capture d'écran dont parle toute la conversation)
      ↓ réactions courtes, espacées de 250 à 450 ms (« nan mais sérieux » / « attends c'est vrai ça »)
0:06  La question : « c'est quelle appli ??»
      ↓ indicateur de saisie … puis la réponse avec le nom de la marque
0:12  L'argument, façon texto : une ou deux bulles maximum
0:15  Le code : « mets PACKOFFERT, le premier pack est gratuit » (le code s'affiche souligné comme un lien)
0:17  Un temps de silence, puis la chute : « vendu » / « ok je télécharge »
0:18  Fondu enchaîné de 300 ms → écran de fin fixe de la marque : logo, code, signature (~3 s)
```

**Règles du script :**

- **8 à 14 bulles au total.** Moins, ça paraît maigre ; plus, tu perds le spectateur qui fait défiler.
- **Écris comme on écrit vraiment par texto.** Minuscules, bouts de phrases, un seul emoji maximum par message, aucun adjectif marketing. Lis-le à voix haute comme deux amis : toute bulle qui sonne comme un texte de pub est supprimée. En français, cela veut dire le « ne » qui saute (« j'y crois pas »), des « t'as », « c'est quoi », « tkt », et peu de ponctuation.
- **La marque apparaît une seule fois, tard.** Le fil parle du *résultat* jusqu'à ce que quelqu'un pose la question. Nommer la marque dès la deuxième bulle tue le reveal.
- **Le rythme a du swing, pas un tempo de métronome.** Les réactions d'un mot s'enchaînent à 250-450 ms d'écart ; les réponses en phrase complète sont suivies de 600 à 900 ms de respiration ; laisse environ 600 ms de silence avant la dernière réaction pour qu'elle porte.
- **Les indicateurs de saisie passent avant les réponses de l'ami longues d'une phrase**, et restent facultatifs avant les réactions courtes. L'apparition de l'indicateur est silencieuse (voir les règles de bruitages plus bas).
- **Le code promo est placé dans une bulle**, avec le soulignement de la détection de lien d'iOS, *et* sur l'écran de fin. D'abord la conversation, ensuite le rappel.

**Exemple de fil en français** (angle « le résultat en capture d'écran », 10 bulles). Le chrono, la durée et l'offre sont des emplacements à remplacer par des faits vérifiés du produit :

```
toi   : [capture d'écran : 10 km en 52:14]
ami   : nan
ami   : attends c'est toi ça ??
toi   : ouais 😭 dimanche matin
ami   : mais t'étais à 1h05 en mars
ami   : c'est quelle appli
toi   : [Marque]. 20 min par jour, c'est tout
toi   : mets le code PACKOFFERT, le premier mois est gratuit
ami   : vendu
ami   : je télécharge
```

---

## Voies de production

Deux façons de le produire, par ordre de contrôle :

### Voie 1 : chaîne de production par le code (contrôle total)

L'architecture qui donne un résultat convaincant : rendre la conversation en HTML/CSS en imitant l'interface d'iMessage, piloter l'animation avec un script de timeline, l'enregistrer sans interface graphique avec Playwright, puis assembler l'audio et l'écran de fin avec ffmpeg.

1. **Le script sous forme de données.** Stocke le fil en JSON : participants (nom de l'ami, initiales, couleur de l'avatar), messages dans l'ordre (`from`, `text`, chemins des pièces jointes, indicateurs de saisie), thème, en-tête. Le script peut ainsi être relu et rendu à nouveau sans toucher au code.
2. **Rends l'interface de conversation en HTML/CSS.** Le thème sombre est celui qui fait le plus natif. Deux variantes : la conversation plein cadre, ou la conversation dans un cadre d'iPhone (barre d'état + Dynamic Island) posé sur une photo d'arrière-plan en rapport avec la marque. La variante avec cadre fait plus native dans le fil d'actualité : c'est le meilleur choix par défaut.
3. **Anime avec une timeline, enregistre en UNE seule session continue.** Toutes les bulles existent dans le DOM mais sont masquées (`display: none`, et non `opacity: 0`, sinon le fil réserve l'espace à l'avance et ne « grandit » jamais). Un script pilote parcourt un tableau de timeline : il révèle chaque bulle, anime le champ de saisie et fait défiler automatiquement. N'enregistre jamais scène par scène pour concaténer ensuite : chaque rechargement de page provoque un micro-scintillement visible.
4. **Fais taper le champ de saisie pour chaque bulle envoyée.** Le texte tapé doit être exactement le texte envoyé (un écart fait faux au deuxième visionnage). Vise environ 12 à 15 caractères par seconde, avec une variation de ±30 % par caractère, pour donner l'impression de pouces et non d'un script.
5. **Enregistre à la résolution de sortie native.** Règle à la fois le `viewport` de Playwright *et* `recordVideo.size` sur 1080×1920 : si tu omets `recordVideo.size`, Playwright enregistre par défaut une vidéo réduite. Enregistrer petit puis agrandir donne un texte de bulles mou et flou.
6. **Ajoute l'audio avec ffmpeg.** Les repères de bruitages sont calculés de façon déterministe à partir de la timeline qui a piloté l'enregistrement : les sons tombent exactement sur l'apparition des bulles.
7. **Assemble : conversation → fondu enchaîné de 300 ms → écran de fin fixe.** Le filtre `xfade` de ffmpeg exige que les deux entrées aient la même résolution, le même format de pixels et la même fréquence d'images : rends l'écran de fin en MP4 à image fixe, aux mêmes caractéristiques que l'enregistrement de la conversation, avant le fondu. Exporte le master 9:16 et un recadrage central en 1:1.

### Voie 2 : vidéo par le code (volume sur modèle)

Une fois qu'une structure de script gagnante se dégage, reconstruis-la sous forme de composition Remotion ou Hyperframes (voir [generative-tools.md](generative-tools.md)) avec le JSON du fil en props. Les variantes (nouveaux hooks, nouveaux codes, nouveaux personnages) deviennent alors des changements de données, pas de nouvelles productions. C'est le bon choix au stade « on teste 10 variantes de script par semaine », pas pour la première publicité.

---

## Règles de fabrication (les détails qui rendent l'illusion crédible)

C'est ce qui fait la différence entre « on dirait une vraie conversation » et « on dirait une maquette » :

- **Les vrais sons d'envoi et de réception, jamais des sons de notification génériques.** L'effet iMessage tient surtout à l'audio. BigSoundBank héberge des enregistrements des sons de message d'Apple sous licence CC0 : le souffle d'envoi (`bigsoundbank.com/UPLOAD/mp3/1313.mp3`, ~0,5 s) et le triton de réception (`bigsoundbank.com/UPLOAD/mp3/1111.mp3`, à couper à ~1,4 s avec un fondu de 400 ms). Normalise fort (≈ -9 LUFS) pour qu'ils percent à travers la musique. Attention : que les enregistrements soient en CC0 ne veut pas dire qu'Apple a concédé une licence sur ses marques sonores ni sur l'habillage de son interface. C'est une pratique courante dans ce format, mais les marques réglementées et les équipes juridiques prudentes devraient examiner l'imitation d'iMessage dans son ensemble ; un habillage de messagerie générique (bulles neutres, sons qui ne viennent pas d'Apple) est la solution de repli qui conserve le mécanisme.
- **Aucun son sur l'indicateur de saisie.** iOS reste silencieux quand quelqu'un commence à écrire. Ne joue le son de réception que lorsque la vraie bulle remplace les points. C'est, de loin, l'indice de faux le plus fréquent.
- **Fond musical : un instrumental lofi/hip-hop discret.** Environ 30 % du volume, filtre passe-haut vers 60 Hz pour laisser de la place aux bruitages, fondu de sortie environ 1,5 s avant le reveal du code pour que le CTA arrive dans un quasi-silence.
- **Écran de fin fixe : ni zoom, ni effet Ken Burns.** Le carton de la marque doit frapper net ; un écran de fin qui dérive fait remplissage.
- **Le vrai logo de la marque en SVG sur l'écran de fin, jamais du texte stylé en CSS.** Un logotype approché avec une police fait amateur, même quand c'est ressemblant. Récupère le SVG officiel dans le kit presse de la marque, sur Wikimedia ou sur brandfetch.com.
- **Captures d'écran du hook : imite l'interface de la vraie appli, ne la génère pas par IA.** Les interfaces d'appli générées par IA sortent avec des éléments d'interface illisibles qui sentent le contenu bâclé. Construis une petite page HTML qui reprend les couleurs de marque, la typographie et les conventions de mise en page de l'appli réelle (le bandeau orange Strava, l'horodatage « Public · il y a 2 h ») et fais-en une capture. Réserve la génération d'images par IA aux hooks *photographiques* : une photo de plage, une photo d'ambiance, l'arrière-plan de la variante avec cadre.
- **Piège du mixage audio :** le filtre `amix` de ffmpeg divise par défaut le volume par le nombre d'entrées. Passe `normalize=0`, sinon tout le mix ressort mystérieusement faible. Fais ensuite passer le mix dans un limiteur dont le plafond est juste sous le maximum (par exemple `alimiter=limit=0.95`, ≈ -0,4 dB) pour qu'il soit fort sans saturer.

---

## Check-list qualité

Avant de diffuser :

- [ ] Chaque affirmation factuelle du fil se rattache à un vrai avis, résultat ou fait produit (Grounded Inputs)
- [ ] Lu à voix haute, le script sonne comme de vrais textos : aucun adjectif marketing dans les bulles
- [ ] Le nom de la marque n'apparaît qu'après la question de l'ami
- [ ] Aucun son sur les indicateurs de saisie ; le bruitage de réception se déclenche quand la bulle de texte arrive
- [ ] Les bruitages tombent exactement sur l'apparition des bulles (contrôle la première et la dernière)
- [ ] Chaque bulle envoyée est passée par une saisie complète dans le champ ; le texte tapé est identique au texte envoyé
- [ ] Aucun micro-scintillement dans la conversation : la seule coupe est conversation → écran de fin (fondu enchaîné de 300 ms)
- [ ] Le code promo est souligné comme un lien dans sa bulle et répété sur l'écran de fin
- [ ] L'écran de fin est fixe, avec le vrai logo en SVG
- [ ] Le master est en 1080×1920 natif ; la variante 1:1 est un recadrage, pas une compression
- [ ] La dernière bulle a environ 600 à 800 ms de respiration avant le fondu enchaîné
- [ ] L'audio est limité juste sous le maximum (pas de saturation) ; la musique ne couvre jamais les bruitages
- [ ] La publicité est diffusée comme un emplacement payant identifié, et le code promo correspond à une offre réelle

---

## Faire évoluer le format

Traite le fil comme la variable et la chaîne de production comme la constante. Teste dans cet ordre, le hook d'abord, tout le reste ensuite :

1. **La pièce jointe du hook** : la capture d'écran, c'est la miniature et les 2 premières secondes ; c'est elle qui décide de l'arrêt du défilement
2. **L'angle** : le résultat qu'on montre, la résiliation ou l'angle inversé changent la personne à laquelle le spectateur s'identifie
3. **La formulation du code** : « le premier pack est gratuit avec PACKOFFERT » ou « avec PACKOFFERT t'en as un gratuit »
4. **Le personnage de l'ami** : son prénom, son avatar et sa façon d'écrire déplacent l'audience perçue
5. **La longueur** : essaie un montage à 12 bulles et un à 8 bulles du même script

La même architecture s'étend aussi à d'autres surfaces (WhatsApp, Slack, un champ de recherche) : même enregistrement piloté par timeline, habillage d'interface différent. En France, WhatsApp est une piste évidente à tester, vu la place qu'il tient dans les échanges du quotidien.

---

## Autres surfaces iOS natives pour le reveal

Tout ce qui précède sur la production (maquette d'interface → enregistrement continu piloté par timeline → repères de bruitages déterministes → écran de fin fixe), sur l'ancrage dans le réel et sur l'identification de la publicité s'applique sans changement. Ce qui change d'une surface à l'autre, c'est le *mécanisme de persuasion* et une poignée de détails de fabrication.

| Surface | Mécanisme de persuasion | À choisir quand |
|---|---|---|
| **iMessage** | La recommandation d'un ami : la preuve sociale par le dialogue | Le produit se découvre par des résultats que les gens partagent (« c'est quelle appli ? ») |
| **ChatGPT** | Une réponse qui fait autorité à la question que se pose le spectateur | Le problème a la forme d'une question : quelque chose que les gens taperaient mot pour mot dans ChatGPT |
| **Notes d'Apple** | Une confidence privée rendue publique : à la première personne, sans dialogue | L'angle est une transformation ou une prise de conscience (« ce qu'on ne m'a jamais dit sur les 45 ans ») |
| **AirDrop** | Un partage spontané entre proches : « quelqu'un à côté a trouvé que ça valait le coup de te l'envoyer *là, maintenant* », avec une décision accepter/refuser intégrée | Le produit est quelque chose que les gens se passent entre eux (un bon plan, un lien, une trouvaille, un fichier) et le geste d'accepter peut *être* le reveal |

Le signal le plus fiable pour choisir : laquelle de ces surfaces remplit déjà les journées de ton audience. Les produits qui se recommandent appellent iMessage ; les problèmes pour lesquels on cherche un conseil appellent ChatGPT ; les histoires d'identité ou de transformation appellent Notes ; et tout ce que les gens se passent spontanément appelle AirDrop.

### Reveal ChatGPT

Le spectateur s'identifie à *celui qui pose la question*. La question tapée est le hook, et ce doit être la question mot pour mot du client cible, tournure maladroite comprise (« pourquoi j'ai le ventre gonflé d'un coup à 47 ans ? »). La réponse, qui s'affiche au fil de l'eau, nomme le vrai mécanisme du problème, puis la catégorie de solution ; la marque arrive dans la recommandation de la réponse ou dans une relance tapée (« et c'est lequel le mieux ? »).

**Détails de fabrication :**
- **Fais défiler la réponse par groupes de mots**, pas caractère par caractère (ça, c'est de la saisie, pas de la génération) et pas par paragraphes entiers d'un coup. Un léger tic sonore sous le défilement et un arrêt net quand la réponse est complète ; aucun triton iMessage nulle part.
- **Tape la question comme avec des pouces, fais défiler la réponse comme un modèle.** Deux rythmes distincts : c'est le contraste qui fait « vrai ChatGPT ».
- **Garde une réponse facile à parcourir :** paragraphes courts, une expression en gras ou une courte liste, exactement comme ChatGPT met réellement en forme. Un pavé de texte casse l'illusion et perd le spectateur.
- L'interface d'OpenAI relève de son habillage de marque : même réflexe de validation juridique que pour l'imitation de l'interface d'Apple ci-dessus, avec un habillage générique d'« assistant IA » comme solution de repli.

**Conformité : plus stricte ici que partout ailleurs dans cette famille.** La « réponse », c'est ton texte publicitaire en blouse blanche : un costume d'autorité. Chaque affirmation qu'elle contient exige la même justification qu'une affirmation faite en ton nom, et l'autorité empruntée par le format relève le niveau d'exigence au lieu de l'abaisser. Ne mets pas de conseil de santé, médical ou financier dans une réponse d'IA fabriquée sans validation juridique : c'est la version la plus risquée de ce format. Et ne présente jamais l'échange comme une vraie réponse spontanée de ChatGPT qui recommanderait ton produit ; c'est une mise en scène, comme le fil iMessage. En France, les allégations de santé et la publicité pour les produits financiers sont très encadrées : dans ces secteurs, le plus sûr est souvent de renoncer à ce format.

### Reveal Notes d'Apple

Un autre genre que les formats de conversation : **la confidence, pas la conversation.** Le spectateur regarde quelqu'un taper une note privée (une liste de prises de conscience, une note du type « ce que j'aurais aimé savoir »), clavier visible. Le titre de la note est le hook et joue le rôle de la première diapositive d'un carrousel (« Ce qu'on ne m'a jamais dit sur les 45 ans. »). Le produit apparaît comme un élément de la liste parmi d'autres, nommé comme une personne l'écrirait vraiment pour elle-même, pas comme une marque l'écrirait.

**Détails de fabrication :**
- **L'audio se limite aux frappes du clavier.** Pas de bruitages de messagerie, pas de son de réception : une note n'a pas d'interlocuteur. Un fond musical discret fonctionne toujours en dessous.
- **Tape au vrai rythme des pouces, avec des variations**, selon la même règle que pour le champ de saisie iMessage. Une faute de frappe corrigée fait humain ; plusieurs font mise en scène.
- **Soigne l'habillage de Notes :** un titre plus grand que le corps du texte, la barre de mise en forme au-dessus du clavier, les touches de jaune iOS. Même approche d'imitation en HTML, même remarque sur la validation de l'habillage d'Apple et même solution de repli (une appli de notes générique) que pour tout le reste ici.
- **Ajuste la note au cadre.** Écris assez court pour que toute la note tienne sans défilement, ou fais défiler une seule fois, délibérément, vers la fin.
- **À la première personne, sinon ça ne marche pas.** Dès que la note se lit comme un texte de pub (« [Marque] a tout changé ! »), l'intimité qui fait convertir le format disparaît. La mention du produit doit être la ligne la *moins* enthousiaste de la note.

La règle d'ancrage dans le réel joue différemment ici : la confidence met en scène une histoire client *composite et vraie*. Tire les prises de conscience de vrais avis et entretiens (le corpus Grounded Inputs), et limite-toi aux chiffres et aux résultats documentés.

### Reveal AirDrop

Le seul format de la famille fondé sur une interaction : le hook est une **demande AirDrop entrante**, et **le geste « Accepter » est le reveal**. Le spectateur regarde du point de vue du *destinataire* : une carte AirDrop translucide remonte à l'écran, « [Expéditeur] souhaite partager [aperçu] », avec un bouton gris « Refuser » et un bouton bleu « Accepter ». La curiosité est inscrite dans la structure (« c'est quoi, et qui me l'envoie ? ») et le choix accepter/refuser est un temps de micro-conversion intégré à iOS lui-même. Toucher « Accepter » transfère l'élément, et *c'est là* qu'arrive le produit, l'offre ou le résultat.

**Détails de fabrication :**
- **La vignette d'aperçu est le hook.** C'est la seule image de la carte AirDrop avant « Accepter » : elle doit mériter le geste, comme la capture d'écran jointe dans iMessage. Mets-y le résultat, le plan le plus fort du produit ou l'offre.
- **Choisis le nom de l'expéditeur comme pour un vrai partage.** « iPhone de Léa », « Maman », « MacBook de Hugo » font natif ; un nom de marque à la place de l'expéditeur fait pub. Garde la marque en expéditeur pour le reveal, pas pour la carte entrante.
- **L'anneau de progression du transfert est le mouvement signature : ne le saute pas.** Carte entrante → un temps d'hésitation (« j'accepte ? ») → le geste « Accepter » → l'anneau de progression se remplit → l'élément arrive + écran de fin. C'est ce temps de l'anneau qui fait lire la scène comme un vrai AirDrop et non comme une coupe.
- **L'audio, c'est le souffle AirDrop et le son de réception**, pas les tritons iMessage. Même approvisionnement en sons Apple sous CC0 et même remarque sur la validation de l'habillage d'Apple que pour le reste de la famille, avec un habillage générique de « partage à proximité » comme solution de repli.
- **Fais court et soigne la matière.** Le flou translucide de la carte et la paire de boutons « Refuser » gris / « Accepter » bleu sont les repères qu'on reconnaît ; un panneau opaque et plat casse l'illusion. L'ensemble va plus vite que les formats de conversation : l'interaction *est* la publicité.
- **Point de vue du destinataire par défaut ; point de vue de l'expéditeur pour l'effet de fierté.** Recevoir se lit comme une découverte (« quelqu'un m'a envoyé ça ») ; envoyer se lit comme une recommandation que tu fais (« fallait que je l'envoie au groupe en AirDrop »). Utilise le point de vue de l'expéditeur quand l'angle est la recommandation active plutôt que la découverte.

L'ancrage dans le réel suit la même règle que toute la famille : c'est la mise en scène d'un partage, pas l'affirmation qu'une vraie personne a réellement envoyé ton produit par AirDrop. Chaque affirmation portée par l'élément transféré est justifiée selon les règles Grounded Inputs, et l'échange n'est jamais présenté comme une vraie recommandation spontanée.
