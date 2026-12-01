# Fiche de référence : ciblage des audiences

Stratégies de ciblage détaillées pour chaque grande plateforme publicitaire.

## Sommaire
- Audiences Google Ads (ciblage des campagnes Search, ciblage Display et YouTube)
- Audiences Meta (audiences principales, audiences personnalisées, audiences similaires)
- Audiences LinkedIn (ciblage par poste, ciblage par entreprise, combinaisons performantes)
- Audiences Twitter/X
- Audiences TikTok
- Repères de taille d'audience
- Stratégie d'exclusion

## Audiences Google Ads

### Ciblage des campagnes Search

**Mots-clés :**
- Mot-clé exact : [mot-clé], le plus précis, volume plus faible (exemple : [logiciel de facturation])
- Expression exacte : "mot-clé", précision et volume moyens (exemple : "logiciel de facturation")
- Requête large : mot-clé, le volume le plus élevé, à associer aux enchères intelligentes (exemple : logiciel de facturation)

En France, pense aux variantes que les gens tapent vraiment : avec ou sans accents, singulier et pluriel, termes du quotidien (« devis », « pas cher », « près de chez moi », nom de ville) et anglicismes du métier.

**Superposition d'audiences :**
- Ajoute d'abord les audiences en mode « observation »
- Analyse la performance par audience
- Passe en mode « ciblage » pour les audiences les plus performantes

**RLSA (listes de remarketing pour les annonces du Réseau de Recherche) :**
- Enchéris plus haut sur les anciens visiteurs qui cherchent tes termes
- Montre des annonces différentes aux internautes qui reviennent
- Exclus les personnes qui ont déjà converti des campagnes de prospection

**Point de vigilance en France :** les listes de remarketing ne se remplissent qu'avec les visiteurs qui ont accepté les cookies publicitaires sur le bandeau. Avec le mode Consentement de Google, les visiteurs qui refusent n'alimentent pas ces listes. Attends-toi à des listes plus petites qu'aux États-Unis, et vérifie que le bandeau et le mode Consentement sont bien configurés avant de juger une campagne RLSA.

### Ciblage Display et YouTube

**Audiences d'intention personnalisées :**
- Fondées sur les recherches récentes
- À créer à partir de tes mots-clés qui convertissent
- Forte intention, intéressantes pour la prospection

**Audiences sur le marché (in-market) :**
- Des personnes qui recherchent activement une solution
- Construites à l'avance par Google
- À croiser avec des critères démographiques pour plus de précision

**Audiences d'affinité :**
- Fondées sur les centres d'intérêt et les habitudes
- Plus adaptées à la notoriété
- Larges, mais on peut exclure ce qui n'est pas pertinent

**Customer Match (ciblage par liste de clients) :**
- Importe des listes d'e-mails
- Recible tes clients existants
- Crée des audiences similaires à partir de tes meilleurs clients

**Audiences similaires (lookalikes) :**
- Fondées sur tes listes Customer Match
- Élargissent la couverture tout en restant pertinentes
- Meilleures quand la liste source est faite de clients de qualité

Remarque : Google a retiré les « audiences similaires » en tant que telles en 2023. Leur rôle est aujourd'hui repris par l'extension de ciblage (ciblage optimisé) et par les signaux d'audience de Performance Max et Demand Gen, où ta liste de clients sert de point de départ. Le principe reste le même : la qualité de la liste source fait la qualité du résultat.

**Point de vigilance en France (RGPD) :** importer une liste de clients dans Google Ads est un traitement de données personnelles, même si les adresses sont hachées. Les personnes doivent en avoir été informées (politique de confidentialité) et, le plus souvent, y avoir consenti ; retire de la liste celles qui se sont opposées à la prospection ou qui se sont désinscrites. Pour les utilisateurs de l'Espace économique européen, Google demande aussi de transmettre les signaux de consentement (`ad_user_data`, `ad_personalization`). Vérifie les exigences en vigueur et les recommandations de la CNIL avant chaque import.

---

## Audiences Meta

### Audiences principales (centres d'intérêt et démographie)

**Conseils pour le ciblage par centres d'intérêt :**
- Croise les centres d'intérêt avec une logique ET pour plus de précision
- Utilise les statistiques d'audience pour explorer les centres d'intérêt
- Commence large, laisse l'algorithme optimiser
- Exclus toujours les clients existants

**Ciblage démographique :**
- Âge et sexe (si le produit le justifie)
- Lieu (jusqu'au code postal)
- Langue
- Formation et emploi (données désormais limitées)

En France, cibler par code postal ou par rayon autour d'une ville (par exemple 20 km autour de Lyon) est utile pour un commerce local ou une zone de livraison. Pour un produit vendu dans toute la francophonie, pense à la langue « français » plutôt qu'au seul pays.

**Ciblage par comportements :**
- Comportements d'achat
- Appareils utilisés
- Habitudes de voyage
- Événements de vie

**Point de vigilance en France :** Meta a déjà retiré de nombreuses options de ciblage détaillé liées à des sujets sensibles (santé, religion, orientation sexuelle, opinions politiques, origine), et certains comportements disponibles aux États-Unis ne le sont pas en Europe. Dans l'Union européenne, le règlement sur les services numériques (DSA) interdit aussi la publicité ciblée sur les mineurs fondée sur le profilage, ainsi que celle fondée sur les catégories particulières de données. Vérifie ce que le compte propose réellement avant de bâtir une stratégie.

### Audiences personnalisées

**Visiteurs du site :**
- Tous les visiteurs (180 derniers jours au maximum)
- Visiteurs de pages précises
- Seuils de temps passé sur le site
- Fréquence (a visité X fois)

**Liste de clients :**
- Importe des e-mails et des numéros de téléphone
- Taux de correspondance habituel : 30 à 70 %
- Mets-la à jour régulièrement pour rester précis

Pour les numéros français, importe-les au format international (+33 6 12 34 56 78 devient 33612345678) ; sinon, le taux de correspondance chute. Les mêmes règles RGPD que pour Customer Match s'appliquent : information des personnes, consentement le plus souvent, retrait des personnes opposées.

**Audiences d'interaction :**
- Spectateurs de vidéos (25 %, 50 %, 75 %, 95 %)
- Personnes ayant interagi avec la page ou le profil
- Personnes ayant ouvert un formulaire
- Personnes ayant interagi sur Instagram

**Activité dans l'application :**
- Personnes ayant installé l'application
- Événements dans l'application
- Événements d'achat

**Point de vigilance en France :** les audiences de visiteurs du site et d'activité dans l'application dépendent du pixel ou du SDK, qui ne doivent se déclencher qu'après consentement. Les audiences d'interaction (vidéo, page, Instagram) n'en dépendent pas : elles restent fiables même quand le taux de consentement du site est faible.

### Audiences similaires

**La qualité de l'audience source compte :**
- Utilise les clients à forte LTV, pas tous les clients
- Acheteurs > leads > tous les visiteurs
- Minimum 100 personnes dans la source, idéalement 1 000 ou plus

**Recommandations de taille :**
- 1 % : la plus proche de la source, la plus petite couverture
- 1 à 3 % : bon équilibre dans la plupart des cas
- 3 à 5 % : plus large, adaptée à la montée en charge
- 5 à 10 % : très large, à réserver à la notoriété

En France, une audience similaire à 1 % représente une population bien plus petite qu'aux États-Unis : le pourcentage s'applique au pays ciblé. Si la diffusion peine, passe à une tranche plus large ou ajoute la Belgique, la Suisse et le Luxembourg si l'offre s'y vend.

**Stratégies de superposition :**
- Audience similaire + centre d'intérêt = plus de précision au départ
- Teste l'audience similaire seule quand tu montes en charge
- Exclus l'audience source

---

## Audiences LinkedIn

### Ciblage par poste

**Intitulés de poste :**
- Sois précis (« Directeur marketing » plutôt que « Marketing »)
- LinkedIn normalise les intitulés, mais vérifie
- Empile les intitulés proches
- Exclus les intitulés sans rapport

En France, les mêmes fonctions s'écrivent de plusieurs façons : « Directeur marketing », « Directrice marketing », « Responsable marketing », « Head of Marketing », « CMO ». Empile les variantes en français, en anglais et au féminin, puis contrôle la taille d'audience estimée.

**Fonctions :**
- Plus larges que les intitulés
- À combiner avec le niveau hiérarchique
- Adaptées aux campagnes de notoriété

**Niveaux hiérarchiques :**
- Débutant, Confirmé, Manager, Directeur, Vice-président, CXO, Associé (Entry, Senior, Manager, Director, VP, CXO, Partner dans l'interface en anglais)
- À croiser avec la fonction pour plus de précision

**Compétences :**
- Déclarées par les membres, donc moins fiables
- Utiles pour les profils techniques
- À utiliser comme couche d'élargissement

### Ciblage par entreprise

**Taille de l'entreprise :**
- 1-10, 11-50, 51-200, 201-500, 501-1 000, 1 001-5 000, 5 000+
- Filtre clé en B2B

Pour parler le langage des clients français : les tranches 1-10 correspondent à peu près aux TPE, 11-200 aux PME, 201-5 000 aux ETI et 5 000+ aux grandes entreprises. Les définitions officielles reposent aussi sur le chiffre d'affaires et les tranches LinkedIn ne s'alignent pas exactement : prends ces correspondances comme un repère.

**Secteur :**
- Fondé sur la classification de l'entreprise
- Peut être large : à croiser avec d'autres critères

**Noms d'entreprises (ABM) :**
- Importe ta liste de comptes cibles
- Minimum recommandé : 300 entreprises
- Le taux de correspondance varie

Pour constituer la liste en France, tu peux partir de Pappers, Societe.com ou de l'API Recherche d'entreprises (SIREN, code NAF, effectif). Une liste de noms d'entreprises seule ne contient pas de données personnelles ; une liste de contacts nominatifs, si : les règles RGPD s'appliquent alors.

**Croissance de l'entreprise :**
- Recrute vite = budget disponible
- Bon signal pour le bon moment

### Combinaisons performantes

| Cas d'usage | Combinaison de ciblage |
|----------|----------------------|
| Vente aux grands comptes | Taille 1 000+ + VP/CXO + Secteur |
| Vente aux PME | Taille 11-200 + Manager/Directeur + Fonction |
| Outils pour développeurs | Compétences + Fonction + Type d'entreprise |
| Campagnes ABM | Liste d'entreprises + Intitulés de décideurs |
| Notoriété large | Secteur + Niveau hiérarchique + Zone géographique |

---

## Audiences Twitter/X

### Options de ciblage :
- Audiences similaires aux abonnés (comptes proches des abonnés de X)
- Catégories de centres d'intérêt
- Mots-clés (présents dans les posts)
- Sujets de conversation
- Événements
- Audiences personnalisées (tes listes)

### Bonnes pratiques :
- Les audiences similaires aux abonnés de comptes pertinents fonctionnent bien
- Le ciblage par mots-clés capte les conversations en cours
- CPM plus bas que sur LinkedIn et Meta
- Moins précis, mieux adapté à la notoriété

En France, cible des mots-clés et des comptes francophones (médias, personnalités, comptes de ton secteur), et vérifie la taille réelle de l'audience : elle est souvent plus petite que ne le laisse penser l'audience mondiale de la plateforme.

---

## Audiences TikTok

### Options de ciblage :
- Démographie (âge, sexe, lieu)
- Centres d'intérêt (catégories de TikTok)
- Comportements (interactions avec les vidéos)
- Appareil (iOS ou Android, type de connexion)
- Audiences personnalisées (pixel, fichier clients)
- Audiences similaires

### Bonnes pratiques :
- Audience plutôt jeune (surtout 18-34 ans)
- Le ciblage par centres d'intérêt est large
- La créa compte plus que le ciblage
- Laisse l'algorithme optimiser avec un ciblage large

**Point de vigilance en France :** dans l'Union européenne, TikTok ne propose pas de publicité personnalisée aux utilisateurs mineurs, et les règles sur les produits réglementés (alcool, jeux d'argent, crédit) y sont strictes. Pour l'alcool, la loi Évin limite aussi le contenu de l'annonce. Vérifie le cadre en vigueur avant de lancer.

---

## Repères de taille d'audience

| Plateforme | Minimum recommandé | Fourchette idéale |
|----------|-------------------|-------------|
| Google Search | 1 000+ recherches par mois | 5 000 à 50 000 |
| Google Display | 100 000+ | 500 000 à 5 millions |
| Meta | 100 000+ | 500 000 à 10 millions |
| LinkedIn | 50 000+ | 100 000 à 500 000 |
| Twitter/X | 50 000+ | 100 000 à 1 million |
| TikTok | 100 000+ | 1 million+ |

Trop étroite = cher, apprentissage lent
Trop large = budget gaspillé, faible pertinence

Sur le marché français, plus petit que le marché américain, un ciblage très précis (un intitulé de poste rare, une petite ville, une niche B2B) passe vite sous ces minimums. Dans ce cas, élargis d'abord la zone ou les intitulés plutôt que d'empiler des critères, et mise davantage sur la créa pour faire le tri.

---

## Stratégie d'exclusion

À exclure systématiquement :
- Les clients existants (sauf vente additionnelle)
- Les personnes qui viennent de convertir (7 à 14 jours)
- Les visiteurs qui ont rebondi (moins de 10 s)
- Les salariés (par entreprise ou par liste d'e-mails)
- Les visiteurs de pages sans rapport (recrutement, support)
- Les concurrents (si on peut les identifier)

En France, ajoute à cette liste les personnes qui se sont opposées à la prospection ou désinscrites : elles ne doivent plus figurer dans les listes importées sur les plateformes. Tiens ta liste d'exclusion à jour à partir de ton outil d'e-mailing (Brevo, Mailchimp…) ou de ton CRM.
