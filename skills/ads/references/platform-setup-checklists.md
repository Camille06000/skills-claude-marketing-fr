# Check-lists de configuration des plateformes

Check-lists complètes de mise en place pour les principales plateformes publicitaires.

## Sommaire
- Configuration Google Ads (fondations du compte, suivi des conversions, intégration analytics, audiences, préparation des campagnes, extensions d'annonce, protection de la marque)
- Configuration Meta Ads (fondations du Business Manager, pixel et suivi, domaine, audiences, catalogue, éléments créatifs, conformité)
- Configuration LinkedIn Ads (fondations du Campaign Manager, Insight Tag et suivi, audiences, formulaires Lead Gen, annonces document, éléments créatifs, budget)
- Configuration Twitter/X Ads (fondations du compte, suivi, audiences, créa)
- Configuration TikTok Ads (fondations du compte, pixel et suivi, audiences, créa)
- Check-list universelle avant lancement

## Configuration Google Ads

### Fondations du compte

- [ ] Compte Google Ads créé et validé
- [ ] Informations de facturation ajoutées
- [ ] Fuseau horaire et devise correctement réglés (pour la France : fuseau de Paris et euro ; la devise ne peut plus être changée une fois le compte créé)
- [ ] Accès au compte donnés aux membres de l'équipe

### Suivi des conversions

- [ ] Balise Google (Google tag) installée sur toutes les pages
- [ ] Actions de conversion créées (achat, lead, inscription)
- [ ] Valeurs de conversion attribuées (le cas échéant)
- [ ] Conversions améliorées (enhanced conversions) activées
- [ ] Conversions de test qui se déclenchent correctement
- [ ] Import des conversions depuis GA4 (facultatif)
- [ ] Spécifique à la France et à l'Europe : mode Consentement de Google (Consent Mode v2) configuré avec une plateforme de gestion du consentement (CMP), et balises testées dans les deux cas (consentement accepté et refusé). Les conversions améliorées envoient des données hachées : vérifie que ta politique de confidentialité et le bandeau de cookies le couvrent

### Intégration analytics

- [ ] Google Analytics 4 associé
- [ ] Marquage automatique (auto-tagging) activé
- [ ] Audiences GA4 disponibles dans Google Ads
- [ ] Suivi interdomaines configuré (s'il y a plusieurs domaines)

### Configuration des audiences

- [ ] Balise de remarketing vérifiée
- [ ] Audiences de visiteurs du site créées :
  - Tous les visiteurs (180 jours)
  - Visiteurs des pages clés (tarifs, démo, fonctionnalités)
  - Personnes ayant converti (pour exclusion)
- [ ] Listes Customer Match importées (en France, uniquement des contacts informés de cet usage publicitaire, et sans ceux qui s'y sont opposés : vérifie le cadre RGPD en vigueur)
- [ ] Audiences similaires activées (Google a retiré les audiences similaires en 2023 au profit de l'extension d'audience et des signaux d'audience ; utilise l'équivalent disponible dans ton compte)

### Préparation des campagnes

- [ ] Listes de mots-clés négatifs créées :
  - Négatifs universels (en France : gratuit, emploi, recrutement, offre d'emploi, stage, alternance, salaire, avis, arnaque, réclamation, tuto, pdf)
  - Négatifs concurrents (si besoin)
  - Termes de secteurs sans rapport
- [ ] Ciblage géographique réglé (inclusions et exclusions ; par exemple France métropolitaine seule, ou avec les DROM, la Belgique, la Suisse et le Luxembourg selon ta zone de livraison ou de service)
- [ ] Ciblage linguistique réglé
- [ ] Calendrier de diffusion configuré (en B2B, heures de bureau)
- [ ] Ajustements d'enchères par appareil envisagés

### Extensions d'annonce (composants)

- [ ] Liens annexes (4 à 6 pages pertinentes)
- [ ] Accroches (bénéfices clés, offres)
- [ ] Extraits structurés (fonctionnalités, types, services)
- [ ] Extension d'appel (si les leads par téléphone ont de la valeur)
- [ ] Extension de formulaire pour prospects (si tu l'utilises)
- [ ] Extensions de prix (le cas échéant ; en B2C, affiche des prix TTC)
- [ ] Extensions d'image (là où elles sont disponibles)

### Protection de la marque

- [ ] Campagne de marque active (protéger les requêtes sur la marque)
- [ ] Campagnes sur les concurrents envisagées (en France, la publicité comparative et l'usage de la marque d'un concurrent dans le texte d'annonce sont encadrés : vérifie le cadre en vigueur avant de citer un concurrent)
- [ ] Termes de marque dans les listes de négatifs des campagnes hors marque

---

## Configuration Meta Ads

### Fondations du Business Manager

- [ ] Business Manager (portefeuille business) créé
- [ ] Entreprise vérifiée (exigé pour certains types d'annonces)
- [ ] Compte publicitaire créé dans le Business Manager
- [ ] Moyen de paiement ajouté
- [ ] Accès de l'équipe configurés avec les bons rôles

### Pixel et suivi

- [ ] Pixel Meta installé sur toutes les pages
- [ ] Événements standard configurés :
  - PageView (automatique)
  - ViewContent (pages produit ou fonctionnalité)
  - Lead (envois de formulaire)
  - Purchase (conversions)
  - AddToCart (en e-commerce)
  - InitiateCheckout (en e-commerce)
- [ ] API de conversions (CAPI) configurée pour le suivi côté serveur
- [ ] Score de qualité de correspondance des événements (Event Match Quality) > 6
- [ ] Événements testés dans le Gestionnaire d'événements
- [ ] Spécifique à la France et à l'Europe : le pixel ne se déclenche qu'après consentement sur le bandeau de cookies ; l'API de conversions envoie des données personnelles hachées (e-mail, téléphone) : vérifie qu'une base légale RGPD couvre cet envoi, que ta politique de confidentialité le mentionne, et que la déduplication entre pixel et CAPI fonctionne (même `event_id`)

### Domaine

- [ ] Domaine validé dans le Business Manager (cela contrôle qui peut modifier les aperçus de liens ; Meta a indiqué en 2023 que ce n'était plus obligatoire pour la configuration des événements, et le recommande toujours)
- [ ] Pas de priorisation des événements à configurer : Meta a annoncé en 2023 que la limite de 8 événements et leur priorisation ne seraient plus nécessaires. Vérifie dans le Gestionnaire d'événements, qui a évolué depuis (voir **conversion-tracking**)

### Configuration des audiences

- [ ] Audiences personnalisées créées :
  - Visiteurs du site (tous, 30/60/90/180 jours)
  - Visiteurs des pages clés
  - Spectateurs des vidéos (25 %, 50 %, 75 %, 95 %)
  - Personnes ayant interagi avec la Page ou le compte Instagram
  - Liste de clients importée (contacts informés de cet usage, sans ceux qui s'y sont opposés)
- [ ] Audiences similaires créées (1 %, 1 à 3 %)
- [ ] Audiences enregistrées pour les ciblages courants

### Catalogue (e-commerce)

- [ ] Catalogue produits connecté (depuis Shopify, PrestaShop, WooCommerce ou un flux)
- [ ] Flux produits qui se met à jour correctement
- [ ] Campagnes de ventes catalogue activées
- [ ] Publicités dynamiques produits configurées

### Éléments créatifs

- [ ] Images aux bonnes dimensions :
  - Fil : 1080x1080 (1:1)
  - Stories et Reels : 1080x1920 (9:16)
  - Paysage : 1200x628 (1,91:1)
- [ ] Vidéos aux bons formats
- [ ] Variantes de texte d'annonce prêtes
- [ ] Paramètres UTM dans toutes les URL de destination

### Conformité

- [ ] Catégories spéciales de publicité déclarées (logement, crédit, emploi, politique). Dans l'UE, la publicité politique et sur des sujets de société relève d'un nouveau règlement, et plusieurs plateformes ont annoncé ne plus l'accepter : vérifie l'état actuel avant toute campagne sur ces sujets
- [ ] Landing page conforme aux règles de Meta
- [ ] Aucun contenu interdit dans les annonces
- [ ] Spécifique à la France : secteurs réglementés repérés avant le lancement (alcool et loi Évin, santé et produits de santé, crédit et produits financiers, formations éligibles au CPF), mentions légales et politique de confidentialité accessibles depuis la landing page. Vérifie le cadre en vigueur pour ton secteur

---

## Configuration LinkedIn Ads

### Fondations du Campaign Manager

- [ ] Compte Campaign Manager créé
- [ ] Page entreprise connectée
- [ ] Informations de facturation ajoutées
- [ ] Accès de l'équipe configurés

### Insight Tag et suivi

- [ ] LinkedIn Insight Tag installé sur toutes les pages (déclenché après consentement sur le bandeau de cookies)
- [ ] Balise vérifiée et qui se déclenche
- [ ] Suivi des conversions configuré :
  - Conversions par URL
  - Conversions par événement
- [ ] Valeurs de conversion définies (le cas échéant)

### Configuration des audiences

- [ ] Matched Audiences créées :
  - Audiences de retargeting du site
  - Liste d'entreprises importée (pour l'ABM)
  - Liste de contacts importée
- [ ] Audiences similaires créées
- [ ] Audiences enregistrées pour les ciblages courants

### Formulaires Lead Gen (si tu les utilises)

- [ ] Modèles de formulaires Lead Gen créés
- [ ] Champs du formulaire choisis (au minimum, pour la conversion)
- [ ] URL de la politique de confidentialité ajoutée
- [ ] Message de remerciement configuré
- [ ] Intégration CRM configurée (ou procédure d'export CSV)
- [ ] En France : finalité de la collecte expliquée, cases de consentement facultatives et non précochées pour les communications marketing, et délai de conservation des leads défini (vérifie le cadre RGPD en vigueur)

### Annonces document (si tu les utilises)

- [ ] Documents importés (PDF, PowerPoint)
- [ ] Accès conditionné configuré (accès entièrement conditionné ou aperçu)
- [ ] Formulaire Lead Gen connecté

### Éléments créatifs

- [ ] Annonces image unique : 1200x627 (1,91:1) ou 1080x1080 (1:1)
- [ ] Images du carrousel prêtes
- [ ] Spécifications vidéo respectées (si vidéo)
- [ ] Texte d'annonce dans les limites de caractères :
  - Texte d'introduction : 600 maximum, 150 recommandés
  - Titre : 200 maximum, 70 recommandés

### Budget

- [ ] Budget réaliste au regard des CPC LinkedIn (8 à 15 € ou plus en général)
- [ ] Taille de l'audience validée (50 000 personnes ou plus recommandées ; en France, sur une cible B2B de niche, la taille minimale est vite atteinte : élargis par fonction ou par secteur si besoin)
- [ ] Budget quotidien ou budget total décidé
- [ ] Stratégie d'enchères choisie

---

## Configuration Twitter/X Ads

### Fondations du compte

- [ ] Compte publicitaire créé
- [ ] Moyen de paiement ajouté
- [ ] Compte vérifié (si exigé)

### Suivi

- [ ] Pixel Twitter (X Pixel) installé (déclenché après consentement)
- [ ] Événements de conversion créés
- [ ] Balise du site vérifiée

### Configuration des audiences

- [ ] Audiences personnalisées (tailored audiences) créées :
  - Visiteurs du site
  - Listes de clients
- [ ] Audiences similaires aux abonnés de comptes repérés
- [ ] Centres d'intérêt et mots-clés de ciblage recherchés (en français, avec les termes employés par ta cible)

### Créa

- [ ] Texte du post dans les 280 caractères
- [ ] Images : 1200x675 (1,91:1) ou 1200x1200 (1:1)
- [ ] Spécifications vidéo respectées (si vidéo)
- [ ] Cartes configurées (site web, application, etc.)

---

## Configuration TikTok Ads

### Fondations du compte

- [ ] Compte TikTok Ads Manager créé
- [ ] Vérification de l'entreprise effectuée
- [ ] Moyen de paiement ajouté

### Pixel et suivi

- [ ] Pixel TikTok installé (déclenché après consentement)
- [ ] Événements configurés (ViewContent, Purchase, etc.)
- [ ] Events API configurée (recommandé)

### Configuration des audiences

- [ ] Audiences personnalisées créées
- [ ] Audiences similaires créées
- [ ] Catégories de centres d'intérêt repérées

### Créa

- [ ] Vidéo verticale (9:16) prête
- [ ] Contenu au rendu natif (pas trop léché)
- [ ] Les 3 premières secondes sont un hook accrocheur
- [ ] Sous-titres ajoutés (la plupart regardent sans le son)
- [ ] Musique et sons choisis (sous licence si nécessaire ; pour une annonce, utilise la bibliothèque de sons libres de droits commerciaux de TikTok)

---

## Check-list universelle avant lancement

Avant de lancer n'importe quelle campagne :

- [ ] Suivi des conversions testé avec une vraie conversion
- [ ] Landing page qui charge vite (< 3 s)
- [ ] Landing page adaptée au mobile
- [ ] Paramètres UTM qui fonctionnent
- [ ] Budget correctement réglé (quotidien ou total)
- [ ] Dates de début et de fin correctes
- [ ] Ciblage conforme à l'audience visée
- [ ] Créa approuvée
- [ ] Équipe prévenue du lancement
- [ ] Tableau de bord de reporting prêt
- [ ] Spécifique à la France et à l'Europe : bandeau de cookies en place et testé (accepter et refuser), balises publicitaires déclenchées seulement après consentement, mode Consentement de Google configuré, API de conversions de Meta dédupliquée avec le pixel, mentions légales et politique de confidentialité à jour (vérifie le cadre RGPD et les recommandations de la CNIL en vigueur)
- [ ] En B2C : prix affichés TTC, promotions calculées à partir d'un vrai prix de référence, et aucune fausse urgence dans l'annonce ni sur la landing page
