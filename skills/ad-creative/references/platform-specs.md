# Fiche de référence : spécifications des plateformes

Limites de caractères, exigences de format et bonnes pratiques complètes pour chaque plateforme publicitaire.

Les limites se comptent en caractères, espaces compris. Le français est en moyenne plus long que l'anglais : écris directement en français dans la limite, ne traduis pas une annonce anglaise en espérant qu'elle tienne.

---

## Google Ads

### Annonces responsives sur le Réseau de Recherche (RSA)

| Élément | Limite de caractères | Obligatoire | Notes |
|---------|----------------|----------|-------|
| Titre | 30 caractères | 3 minimum, 15 maximum | 3 titres quelconques peuvent s'afficher ensemble |
| Description | 90 caractères | 2 minimum, 4 maximum | 2 descriptions quelconques peuvent s'afficher ensemble |
| Chemin à afficher 1 | 15 caractères | Facultatif | Apparaît après le domaine dans l'URL |
| Chemin à afficher 2 | 15 caractères | Facultatif | Apparaît après le chemin 1 |
| URL finale | Pas de limite | Obligatoire | URL de la landing page |

**Règles de combinaison :**
- Google sélectionne jusqu'à 3 titres et 2 descriptions à afficher
- Les titres apparaissent séparés par « | » ou empilés
- N'importe quel titre peut apparaître à n'importe quelle position, sauf s'il est épinglé
- L'épinglage réduit la capacité d'optimisation de Google : à utiliser avec parcimonie

**Stratégie d'épinglage :**
- Épingle le nom de la marque en position 1 si la charte de marque l'exige
- Épingle ton CTA le plus fort en position 2 ou 3
- Laisse la plupart des titres non épinglés pour l'apprentissage automatique

**Répartition recommandée des titres (15 titres) :**
- 3-4 centrés sur le mot-clé (répondre à l'intention de recherche)
- 3-4 centrés sur le bénéfice (ce que la personne obtient)
- 2-3 de preuve sociale (chiffres, récompenses, clients)
- 2-3 centrés sur le CTA (l'action à faire)
- 1-2 différenciateurs (pourquoi toi plutôt que les concurrents)
- 1 titre avec le nom de la marque

**Répartition recommandée des descriptions (4 descriptions) :**
- 1 bénéfice + élément de preuve
- 1 fonctionnalité + résultat
- 1 preuve sociale + CTA
- 1 urgence/offre + CTA (si pertinent)

**Exemples en français qui tiennent dans 30 caractères :** « Devis gratuit en 2 minutes » (26), « Livraison offerte dès 50 € » (26), « Essai gratuit de 14 jours » (25), « Plombier à Lyon 7j/7 » (20). Le symbole € et l'espace qui le précède comptent chacun pour un caractère.

### Performance Max

| Élément | Limite de caractères | Notes |
|---------|----------------|-------|
| Titre | 30 caractères (5 obligatoires) | Titres courts pour divers emplacements |
| Titre long | 90 caractères (5 obligatoires) | Utilisé en display, vidéo, Discover |
| Description | 90 caractères (1 obligatoire, 5 maximum) | Accompagne divers formats d'annonce |
| Nom de l'entreprise | 25 caractères | Obligatoire |

### Annonces display

| Élément | Limite de caractères |
|---------|----------------|
| Titre | 30 caractères |
| Titre long | 90 caractères |
| Description | 90 caractères |
| Nom de l'entreprise | 25 caractères |

---

## Meta Ads (Facebook et Instagram)

### Image unique / Vidéo / Carrousel

| Élément | Recommandé | Maximum | Notes |
|---------|-------------|---------|-------|
| Texte principal | 125 caractères | 2 200 caractères | Texte au-dessus de l'image ; tronqué après environ 125 |
| Titre | 40 caractères | 255 caractères | Sous l'image ; tronqué après environ 40 |
| Description | 30 caractères | 255 caractères | Sous le titre ; peut ne pas s'afficher |
| Lien à afficher | 40 caractères | N/A | URL d'affichage personnalisée, facultative |

**Notes par emplacement :**
- **Fil** : tous les éléments s'affichent ; le texte principal est le plus visible
- **Stories/Reels** : texte principal en surimpression ; reste sous 72 caractères
- **Colonne de droite** : seul le titre est visible ; ignore la description
- **Audience Network** : variable selon l'éditeur

**Bonnes pratiques :**
- Place le hook au début du texte principal (125 premiers caractères)
- Utilise des retours à la ligne pour la lisibilité dans un texte principal plus long
- Emojis : à tester, sans en abuser, 1 à 2 par annonce au maximum
- Les questions dans le texte principal augmentent l'engagement
- Le titre doit être un CTA clair ou une affirmation de valeur

### Publicités à formulaire (formulaire instantané)

| Élément | Limite |
|---------|-------|
| Titre d'accueil | 60 caractères |
| Description d'accueil | 360 caractères |
| Texte de politique de confidentialité | 200 caractères |

**Point de vigilance en France :** un formulaire instantané collecte des données personnelles. Le lien vers la politique de confidentialité doit être réel et à jour, la finalité doit être annoncée clairement, et la prospection par e-mail auprès de particuliers suppose en principe un consentement recueilli par une case non précochée (cadre RGPD et CNIL, à vérifier pour ton cas).

---

## LinkedIn Ads

### Annonce à image unique

| Élément | Recommandé | Maximum | Notes |
|---------|-------------|---------|-------|
| Texte d'introduction | 150 caractères | 600 caractères | Au-dessus de l'image ; tronqué après environ 150 |
| Titre | 70 caractères | 200 caractères | Sous l'image |
| Description | 100 caractères | 300 caractères | Ne s'affiche que sur l'Audience Network |

### Annonce carrousel

| Élément | Limite |
|---------|-------|
| Texte d'introduction | 255 caractères |
| Titre de la carte | 45 caractères |
| Nombre de cartes | 2-10 cartes |

### Message Ad (InMail)

| Élément | Limite |
|---------|-------|
| Objet | 60 caractères |
| Corps du message | 1 500 caractères |
| Bouton CTA | 20 caractères |

### Annonce textuelle

| Élément | Limite |
|---------|-------|
| Titre | 25 caractères |
| Description | 75 caractères |

**Consignes propres à LinkedIn :**
- Ton professionnel, mais pas ennuyeux
- Utilise le vocabulaire métier que l'audience reconnaît
- Les statistiques et les données chiffrées fonctionnent bien
- Évite les superlatifs de la publicité grand public (« Incroyable ! », « Exceptionnel ! »)
- Les témoignages à la première personne venant de pairs touchent juste
- En France, le vouvoiement reste la norme en B2B sur LinkedIn ; le tutoiement se teste sur des audiences start-up ou créateurs

---

## TikTok Ads

### Annonces In-Feed

| Élément | Recommandé | Maximum | Notes |
|---------|-------------|---------|-------|
| Texte de l'annonce | 80 caractères | 100 caractères | Au-dessus de la vidéo |
| Nom affiché | N/A | 40 caractères | Nom de la marque |
| Bouton CTA | Options de la plateforme | Prédéfini | À choisir parmi les options de TikTok |

### Spark Ads (contenu organique sponsorisé)

| Élément | Notes |
|---------|-------|
| Légende | Reprend la légende de la publication d'origine |
| Bouton CTA | Ajouté par l'annonceur |
| Nom affiché | Identifiant du créateur d'origine |

**Consignes propres à TikTok :**
- Le contenu natif fait mieux que les publicités léchées
- Les 2 premières secondes décident si la personne regarde
- Utilise les sons et les formats en tendance
- Le texte à l'écran est indispensable (la plupart regardent sans le son)
- Vidéo verticale uniquement (9:16)

**Point de vigilance en France :** une Spark Ad qui s'appuie sur la publication d'un créateur rémunéré reste une collaboration commerciale. Elle doit être signalée clairement (« Publicité » ou « Collaboration commerciale »), en plus des outils de divulgation de la plateforme. Vérifie le cadre en vigueur sur l'influence commerciale.

---

## Twitter/X Ads

### Tweets sponsorisés

| Élément | Limite | Notes |
|---------|-------|-------|
| Texte du tweet | 280 caractères | Tweet complet avec image/vidéo |
| Titre de la carte | 70 caractères | Carte de site web |
| Description de la carte | 200 caractères | Carte de site web |

### Cartes de site web

| Élément | Limite |
|---------|-------|
| Titre | 70 caractères |
| Description | 200 caractères |

**Consignes propres à Twitter/X :**
- Ton conversationnel, décontracté
- Les phrases courtes fonctionnent le mieux
- Un seul message clair par tweet
- Hashtags : 1 à 2 au maximum (0 est souvent préférable pour les publicités)
- Les fils (threads) peuvent fonctionner pour les contenus de phase de considération

---

## Conseils pour compter les caractères

- **Les espaces comptent** comme des caractères sur toutes les plateformes
- **Les emojis** comptent pour 1 à 2 caractères selon la plateforme
- **Les caractères spéciaux** (|, &, etc.) comptent pour 1 caractère
- **Les URL** dans le corps du texte sont décomptées de la limite
- **L'insertion dynamique de mots-clés** (`{KeyWord:default}`) peut dépasser les limites : définis des valeurs par défaut sûres
- **En français**, les lettres accentuées (é, è, à, ç) comptent pour 1 caractère ; les espaces avant « ? », « ! », « : » et « ; », ainsi que les guillemets « » et leurs espaces, comptent aussi. Dans un titre de 30 caractères, chaque signe compte
- Vérifie toujours dans l'aperçu d'annonce de la plateforme avant de lancer

---

## Adaptation des créations à plusieurs plateformes

Quand tu crées pour plusieurs plateformes en même temps, pars du format le plus contraignant :

1. **Titres Google Search** (30 caractères) : imposent le message le plus resserré
2. **Élargis aux titres Meta** (40 caractères) : ajoute un mot ou deux
3. **Élargis au texte d'introduction LinkedIn** (150 caractères) : ajoute du contexte et de la preuve
4. **Élargis au texte principal Meta** (125 caractères et plus) : hook complet et proposition de valeur

Cette approche en cascade garantit que ton message central fonctionne partout, puis s'enrichit sur les plateformes qui laissent plus de place.

---

## Mentions et règles à prévoir en France

Les limites de caractères ne dispensent pas des règles de fond. Avant de valider une annonce destinée au marché français, vérifie ces repères pratiques (ils ne remplacent pas un avis juridique) :

- **Prix** : affiche un prix TTC quand l'annonce s'adresse à des particuliers ; en B2B, précise « HT » si le prix est hors taxes.
- **Réductions** : un prix barré ou un « -30 % » se calcule par rapport au prix le plus bas pratiqué au cours des 30 derniers jours.
- **Urgence** : pas de compte à rebours, de « dernières pièces » ou de « offre qui se termine ce soir » si ce n'est pas vrai.
- **Secteurs encadrés** : alcool (cadre de la loi Évin, message sanitaire), santé et compléments alimentaires (allégations encadrées), finance et crédit (mentions obligatoires, avertissement sur l'endettement), formation financée par le CPF (démarchage très encadré). Les mentions obligatoires prennent de la place : réserve-la dès le début, dans le visuel si le texte ne suffit pas.
- **Règles des plateformes** : Google, Meta, LinkedIn et TikTok ajoutent leurs propres restrictions par secteur. Vérifie les deux niveaux.
