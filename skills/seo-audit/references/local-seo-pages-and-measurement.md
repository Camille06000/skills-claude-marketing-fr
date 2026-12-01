# Pages d'établissement et mesure

Utilise cette fiche quand la demande porte sur des pages locales, du schema ou un rapport de performance.

## Un contenu de page qui aide un client local

Pour un vrai établissement ouvert au public, indique des coordonnées et une localisation exactes, les horaires, les prestations disponibles sur place, les liens de réservation ou d'appel, les indications d'accès et de stationnement quand elles sont connues, des éléments qui montrent l'équipe ou le lieu, et des informations utiles sur les environs ou le service. Fais un lien vers cette page depuis un index des établissements et depuis les pages de prestation concernées.

En France, écris l'adresse et le téléphone au format habituel, à l'identique de la fiche Google et des annuaires :

```
Plomberie Durand
12 rue des Alpes
38000 Grenoble
04 65 71 00 00
```

Dans le code (lien `tel:`, schema), utilise le format international : `+33465710000`. Précise les transports en commun (arrêt de tram, de métro ou de bus), les jours de fermeture habituels et les horaires des jours fériés quand ils sont connus.

Pour une zone desservie sans local, explique la disponibilité réelle, les contraintes, les règles de déplacement ou d'intervention, des exemples de chantiers locaux pertinents quand il y en a, et un moyen clair de faire une demande. Dis bien que c'est une zone d'intervention. N'affiche pas de fausse adresse et ne laisse pas croire à une agence avec du personnel.

Exemple de décision : un plombier a une seule base d'exploitation, à Grenoble, et intervient dans deux communes voisines, Échirolles et Meylan. Une seule page de couverture honnête peut suffire. Des pages séparées par commune ne se justifient que par des informations ou des preuves utiles en plus ; aucune des deux communes ne mérite automatiquement une autre fiche d'établissement.

Avant de passer à l'échelle, confirme une source de données stable et des différences réelles d'une page à l'autre. Vérifie la [règle sur les pages satellites (doorway abuse)](https://developers.google.com/search/docs/essentials/spam-policies#doorway-abuse) en vigueur. Renvoie les modèles justifiés vers programmatic-seo et la hiérarchie vers site-architecture ; regroupe les pages quand les variantes proposées n'apportent rien.

## Données structurées locales

Utilise le sous-type LocalBusiness exact le plus précis et un identifiant stable pour chaque établissement réel. Reprends les informations visibles sur la page ; relie l'URL de l'établissement, le téléphone public, les horaires et les coordonnées géographiques quand elles s'appliquent. Ne balise pas les villes desservies comme des agences inventées et ne publie pas une adresse de domicile masquée dans le JSON-LD.

Pour une adresse française : `streetAddress` (« 12 rue des Alpes »), `postalCode` (« 38000 »), `addressLocality` (« Grenoble »), `addressCountry` (« FR »), et `telephone` au format international. Le numéro de TVA intracommunautaire peut aller dans `vatID`, s'il est déjà public dans les mentions légales.

Distinction importante : Schema.org peut décrire une entreprise sans que les exigences de Google pour les résultats enrichis soient remplies. La [documentation LocalBusiness](https://developers.google.com/search/docs/appearance/structured-data/local-business) de Google exige une adresse pour cette fonctionnalité de recherche. Pour une entreprise qui ne peut pas en publier, préserve la confidentialité et explique que l'exigence du résultat enrichi n'est pas remplie ; ne fabrique pas d'adresse et ne promets pas l'éligibilité avec `areaServed` seul.

Un balisage d'avis LocalBusiness posé par l'entreprise sur elle-même ne donne pas droit aux étoiles du seul fait qu'elle affiche des témoignages. N'importe pas la note de la fiche dans le balisage comme raccourci vers les étoiles.

Utilise le skill schema pour la mise en œuvre. Valide la page une fois rendue avec les outils de test adaptés, puis vérifie que le balisage en ligne correspond au contenu public. Une récupération de texte sans les scripts ne suffit pas à prouver l'absence d'un JSON-LD injecté par JavaScript. La validation ne garantit ni l'affichage ni un changement de position dans le pack local.

## Mesure les résultats côté clients

Tiens une référence de départ par établissement et par période :

| Indicateur | Preuve | Limites d'interprétation |
|---|---|---|
| Appels, réservations, leads qualifiés | CRM ou résultats confirmés par le gérant | Dédoublonner ; l'attribution peut être incomplète |
| Interactions avec la fiche | Export de performances de la fiche d'établissement disponible | Une interaction n'est pas une vente conclue |
| Requêtes et pages locales en naturel | Rapports requêtes / pages de la Search Console | Les seuils de confidentialité et l'agrégation limitent le détail |
| Actions sur le site depuis les liens de la fiche | Outil de mesure d'audience avec un marquage de campagne cohérent | Le consentement, les bloqueurs et le marquage peuvent fausser les chiffres |
| Visibilité locale | Observations comparables par requête et par lieu | La distance, la personnalisation et la volatilité comptent |

**Point de vigilance en France :** le suivi des actions sur le site dépend du consentement aux cookies (recommandations de la CNIL). Attends-toi à un écart entre les clics vus dans la fiche Google et les sessions mesurées sur le site, et ne le lis pas comme une perte de trafic. Vérifie le cadre en vigueur.

Adopte une convention de marquage constante pour les liens de la fiche vers le site, tout en gardant stable l'URL canonique de l'établissement. Teste que les redirections et les parcours de réservation conservent l'attribution nécessaire. Pour le suivi des appels, garde un vrai numéro joignable de l'entreprise et vérifie les règles téléphoniques en vigueur sur la plateforme ; ne remplace pas à l'aveugle les numéros de référence des citations.

Analyse les évolutions par rapport à une période comparable, à la saisonnalité, aux changements d'horaires et à la capacité de service. Note ce qui a changé et quand. Traite une hausse de visibilité comme une observation, pas comme la preuve d'une cause ni d'un chiffre d'affaires supplémentaire. Fixe le calendrier de suivi avec l'utilisateur plutôt que de promettre un délai de rétablissement universel.
