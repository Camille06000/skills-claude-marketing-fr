# La page de revue créative

Une page web autonome et partageable qui présente les concepts d'annonces générés pour qu'un client ou un décideur les **passe en revue et choisisse** : c'est la version visuelle d'`INDEX.md`. Les sorties markdown sont faites pour l'opérateur ; la page de revue est faite pour la personne qui valide la dépense. Elle montre chaque concept sous forme de maquette dans le fil de la plateforme, découpe les carrousels en storyboard image par image avec des libellés, permet de basculer entre les variantes de texte, et indique ce qui repose sur de vrais éléments.

Le gabarit est livré dans [assets/creative-review-template.html](../assets/creative-review-template.html). C'est un seul fichier : CSS et JS intégrés, sans compilation, sans dépendance, sans appel réseau. Ouvre-le en local, héberge-le sur n'importe quel hébergeur statique (Vercel, Netlify, GitHub Pages), ou transmets directement le fichier `.html`.

## Quand en produire une

- **Présenter un lot pour validation** : après une génération en Mode 1 ou Mode 3, regroupe les meilleurs concepts dans une page de revue au lieu d'`INDEX.md` (ou en plus). Choisir 5 concepts sur 50 est une décision *visuelle* ; un client ne devrait pas avoir à lire du markdown pour la prendre.
- **Présenter un partenariat en whitelisting ou en co-branding** : c'est le format pour lequel le modèle d'origine a été conçu. Montre au partenaire exactement à quoi ressemble l'annonce sous chaque compte, avec le déroulé de la diffusion expliqué noir sur blanc.
- **Une revue mensuelle de la sélection** (Mode 4) : affiche les concepts de la sélection pour que le diagnostic de l'état du compte et le choix se fassent à partir d'un seul lien.

N'en produis pas pour la retouche d'un seul titre ou pour un avis rapide en interne : la sortie markdown va plus vite. Sors la page de revue quand une personne autre que toi doit choisir.

## Comment elle est construite

Le gabarit s'affiche entièrement à partir d'un bloc JSON placé en haut du fichier : `<script type="application/json" id="review-data">`. Remplis-le à partir des concepts générés et tout le reste s'affiche : onglets, aperçus, storyboard, panneau de textes. Tu ne modifies pas le code d'affichage situé sous le bloc de données. Le modèle annoté ci-dessous est présenté avec des commentaires `//` pour la lisibilité ; **le fichier lui-même est du JSON strict** : pas de commentaires, pas de virgule finale (voir « Remplir les données sans risque »).

### Modèle de données

```jsonc
{
  project: {
    brand: "Truvani",              // obligatoire
    agency: "Light Labs",          // facultatif : ajoute la ligne de co-branding + le compte affiché par défaut (libellé et initiales du partenaire)
    date: "2026-07-12",            // facultatif
    note: "contexte en une ligne"  // facultatif
  },
  platforms: ["instagram", "facebook"],   // aperçus proposés ; le premier est affiché par défaut. Pris en charge : instagram, facebook
  concepts: [                              // chaque concept est un ANGLE stratégique (voir « Définis tes angles » dans SKILL.md)
    {
      name: "La preuve métaux lourds",     // obligatoire : le nom de l'angle
      tagline: "Visuel lifestyle d'abord, puis les résultats du labo",   // une ligne : ce qui rend ce concept distinct
      handles: [                            // facultatif. 1 entrée = publication normale ; 2 = bascule entre les comptes en whitelisting
        { name: "truvani", partner: "Partenariat rémunéré avec lightlabs", initials: "TV" },
        { name: "Light Labs", partner: "Partenariat rémunéré avec truvani", initials: "LL" }
      ],
      frames: [                             // 1 image = annonce simple ; plusieurs = storyboard de carrousel
        {
          label: "Hook",                    // le rôle de l'image dans l'arc narratif
          prompt: "Sachet du produit en héros sur fond rose poudré, motif dentelle dorée en surimpression",  // description de l'image (affichée en espace réservé s'il n'y a pas d'image)
          image: "images/heavy-metal-01.png",   // facultatif : chemin local / URL de fichier ou data URI ; à omettre pour les concepts sans image
          headline: "Enfin une protéine végétale testée par un labo indépendant pour les métaux lourds.",  // facultatif : texte en surimpression sur cette image
          headlineTheme: "dark"             // facultatif : "dark" (par défaut, texte blanc) ou "light" (texte foncé sur image claire)
        }
        // … un objet par image
      ],
      headlines: [                          // variantes au choix ; celle qui est sélectionnée s'affiche sur l'image 1 de l'aperçu
        "Enfin une protéine végétale testée par un labo indépendant pour les métaux lourds.",
        "On a fait tester notre protéine pour les métaux lourds. Voici ce qu'a trouvé le labo.",
        "La plupart des protéines en poudre ne sont jamais testées pour les métaux lourds. La nôtre, si."
      ],
      primaryText: "La légende / le texte principal.",
      likes: "6 240",                       // facultatif : nombre de mentions J'aime sur Instagram ; à omettre pour n'afficher aucun nombre
      destination: { url: "shop.truvani.com", cta: "Acheter", offer: "-72 % sur le kit découverte protéines" },
      rollout: {                            // facultatif : le déroulé de la diffusion (whitelisting, plan de lancement)
        title: "Comment se déroule le whitelisting",
        steps: ["étape 1", "étape 2", "…"]
      },
      grounding: "Ce qui est réel dans ce concept : la mention de transparence obligatoire. Voir ci-dessous."
    }
    // … 2 à 4 concepts, c'est l'idéal ; au-delà, les onglets ne servent plus à décider
  ]
}
```

Dans les exemples d'offre, une réduction affichée (« -72 % ») doit partir d'un vrai prix de référence : vérifie la règle en vigueur sur les annonces de réduction de prix avant de mettre ce texte dans une maquette montrée au client.

### Le storyboard = l'arc narratif d'un carrousel

Les `frames` d'un concept forment son storyboard. Donne à chaque image un libellé qui décrit *son rôle*, pas son contenu : `Hook`, `Le problème`, `Les résultats`, `L'appel à l'action`. C'est la même logique d'arc narratif que dans les cadres de carrousel : un concept fondé sur la preuve suit littéralement Hook → Problème → Mécanisme → Résultats → Contexte → Appel à l'action. Pour les cinq arcs de carrousel réutilisables (Value-Stack, Problem-Proof, Hack List, Rant Callout, Demo Walkthrough), voir `carousel-frameworks.md` dans le skill **social**, et choisis l'arc adapté à l'angle avant d'écrire les images.

### Images ou espaces réservés

Chaque image s'affiche de l'une de ces deux façons :
- **`image` renseigné** : la vraie création (tirée du dossier `images/` du Mode 3 ou d'une data URI) remplit l'image.
- **`image` omis** : un espace réservé mis en forme affiche le `label` et le `prompt` de l'image. C'est l'état prévu pour les concepts qui ont un texte et un prompt d'image mais pas encore d'image générée : la page de revue est utile *avant* que les images existent, et le reste à mesure qu'elles arrivent.

Les URL d'images distantes et les URL relatives au protocole sont bloquées, y compris les écritures d'URL que le navigateur normalise. Télécharge les visuels autorisés dans le dossier local `images/` et garde des chemins relatifs quand tu héberges ou partages la page ; une fois hébergés, les visuels en chemin relatif se chargent toujours depuis cet hébergeur. Cette restriction porte sur les sources d'images fournies : ce n'est ni un bac à sable contre des modifications arbitraires du HTML, ni une garantie sur le serveur d'hébergement.

Livre sans hésiter des pages de revue avec des espaces réservés : elles transmettent le concept. Remplace-les par les images à mesure qu'elles sont générées.

## Ancrage : le bloc de transparence est obligatoire

Chaque concept doit porter une ligne `grounding`, et elle doit être vraie. C'est la même règle que pour le corpus d'entrées ancrées, rendue visible pour le client : indique précisément ce qui est réel (quelle analyse de laboratoire, quel avis, quelles photos produit) et, par omission, ce qui est illustratif. La ligne du modèle d'origine sert de référence : *« Les résultats sont ceux de la vraie analyse Light Labs de Truvani (Vanille, testée le 13 novembre 2025). Les visuels sont les photos produit et lifestyle de Truvani. »*

Ne présente jamais des statistiques inventées, des résultats de test fabriqués ou des images de banque d'images comme appartenant à la marque. Si la preuve d'un concept n'existe pas encore, la ligne d'ancrage le dit (« Résultats affichés à titre d'illustration, en attente de l'analyse du laboratoire ») : une page de revue qui fait passer de la fiction pour des faits est pire que pas de page de revue du tout.

**Point de vigilance en France :** la ligne d'ancrage doit aussi dire si une image ou une voix est générée par IA, si une personne est un comédien ou un vrai client, et si le contenu d'un créateur est une collaboration commerciale (qui devra être signalée comme telle à la diffusion). Pour toute personne reconnaissable, vérifie que l'annonceur a son accord écrit (droit à l'image). Ce sont des repères pratiques, pas un avis juridique : vérifie le cadre en vigueur.

## Remplir les données sans risque

Les données `DATA` se trouvent dans un bloc `<script type="application/json" id="review-data">` : ce sont des données inertes (lues avec `JSON.parse`), pas du code exécutable, donc une valeur ne peut jamais s'exécuter comme un script. Deux règles quand tu l'écris :

- **Uniquement du JSON valide** : clés et chaînes entre guillemets doubles, pas de commentaires, pas de virgule finale. (La page affiche un bandeau d'erreur clair si le JSON est mal formé : une faute de frappe échoue de façon visible, pas en silence.)
- **Remplace `<` par `<` dans toutes les valeurs texte.** Une valeur contenant littéralement `</script>` fermerait sinon le bloc de données trop tôt. Comme ce sont des agents qui écrivent le JSON, applique cet échappement de façon systématique à toutes les chaînes. Toutes les valeurs sont de nouveau échappées en HTML à l'affichage, c'est donc une défense en profondeur, mais c'est l'échappement dans la source qui compte : fais-le.

Les guillemets français (« ») et les apostrophes typographiques peuvent rester tels quels dans les chaînes JSON ; seuls les guillemets doubles droits (`"`) à l'intérieur d'une valeur doivent être échappés en `\"`.

## La produire et la livrer

1. Copie `assets/creative-review-template.html` dans le dossier de sortie du lot sous le nom `review.html` (par exemple `outputs/YYYY-MM-DD/review.html`).
2. Remplace l'objet `DATA` par le vrai projet : concepts, images, textes, ancrage. Renseigne les chemins `image` des images déjà générées (garde-les relatifs au fichier html pour que le dossier reste transportable).
3. Vérifie l'affichage : ouvre-la dans un navigateur, clique sur chaque onglet de concept, sur les deux bascules (plateforme et compte) et sur chaque image du storyboard.
4. Livre : transmets le dossier (html + `images/`), ou héberge-le. Pour un lien client, `vercel deploy` ou n'importe quel hébergeur statique fait l'affaire : c'est une seule page avec des fichiers locaux.

Garde la page de revue à côté des sorties markdown, pas à leur place : `INDEX.md` et les fichiers par concept restent le registre de l'opérateur et la trace d'audit de l'ancrage ; `review.html` est la surface de validation construite par-dessus.

## Erreurs fréquentes

- **Trop de concepts** : 2 à 4 onglets, c'est une décision ; 10, c'est un menu que personne ne finit. Fais le tri avant de présenter.
- **Images sans libellé ou libellées par leur contenu** : libelle selon le rôle narratif (`La preuve`), pas selon ce qu'on voit (`Capture du tableau`).
- **Ancrage absent ou malhonnête** : chaque concept indique ce qui est réel ; une preuve illustrative est signalée comme illustrative.
- **Modifier le code d'affichage** : tout est piloté par les données ; si quelque chose ne s'affiche pas, c'est un champ de `DATA`, pas le JS.
- **Chemins d'images absolus** : garde des chemins relatifs pour que le dossier de sortie puisse être zippé, déplacé ou hébergé tel quel.
