# Liste de contrôle d'audit SEO / GEO

Liste complète pour auditer et optimiser un site, pour le SEO classique et pour le GEO (visibilité dans les réponses des IA).

## Niveaux de priorité

| Niveau | Sens | Action |
|---|---|---|
| **P0** | Critique | À corriger tout de suite : bloque l'indexation ou cause un problème majeur |
| **P1** | Important | À corriger vite : effet net sur les positions |
| **P2** | Recommandé | Utile : améliore la visibilité et l'expérience |

Chaque point se note : conforme, non conforme, non applicable ou **non vérifié**. Un point non vérifié ne compte jamais comme conforme.

---

## SEO technique

### P0 - Critique

- [ ] **P0** Le `robots.txt` autorise les pages importantes
- [ ] **P0** Le site est accessible (pas d'erreurs 5xx)
- [ ] **P0** HTTPS activé (certificat SSL valide)
- [ ] **P0** Design adapté au mobile
- [ ] **P0** Aucune page clé bloquée par un `noindex`
- [ ] **P0** Le site est indexé par Google (vérifier : `site:domaine.fr` et la Search Console)

### P1 - Important

- [ ] **P1** Le `robots.txt` reflète un choix assumé pour les robots IA (recherche et entraînement)
- [ ] **P1** Un sitemap XML existe et est déclaré
- [ ] **P1** Le site est indexé par Bing (pour Copilot et d'autres assistants)
- [ ] **P1** Balises canonical correctement en place
- [ ] **P1** Pas de contenu dupliqué
- [ ] **P1** Temps de chargement inférieur à 3 secondes
- [ ] **P1** LCP inférieur à 2,5 s

### P2 - Recommandé

- [ ] **P2** INP inférieur à 200 ms
- [ ] **P2** CLS inférieur à 0,1
- [ ] **P2** Images optimisées (format WebP, chargement différé)
- [ ] **P2** CSS et JavaScript minifiés
- [ ] **P2** Compression GZIP ou Brotli activée
- [ ] **P2** CDN configuré
- [ ] **P2** Affichage mobile contrôlé (Lighthouse ou PageSpeed Insights)
- [ ] **P2** Pas d'avertissement de contenu mixte
- [ ] **P2** En-têtes de sécurité configurés
- [ ] **P2** `<html lang="fr">` présent

---

## SEO de la page

### P0 - Critique

- [ ] **P0** Balise `<title>` unique (50 à 60 caractères)
- [ ] **P0** Le title contient le mot-clé principal
- [ ] **P0** `<meta description>` unique (150 à 160 caractères)
- [ ] **P0** Un seul H1 par page
- [ ] **P0** Le H1 contient le mot-clé principal

### P1 - Important

- [ ] **P1** La description donne envie de cliquer et contient le mot-clé
- [ ] **P1** `<meta name="robots">` correctement réglée
- [ ] **P1** Hiérarchie logique des titres (H1 > H2 > H3)
- [ ] **P1** Toutes les images ont un attribut `alt`
- [ ] **P1** Liens internes vers les contenus proches
- [ ] **P1** Aucun lien cassé (404)
- [ ] **P1** Textes d'ancre descriptifs

### P2 - Recommandé

- [ ] **P2** `og:title`, `og:description`, `og:url`, `og:type` renseignés
- [ ] **P2** `og:image` renseignée (1200 x 630 px recommandé)
- [ ] **P2** `og:locale` réglée sur `fr_FR`
- [ ] **P2** Balises de carte X (Twitter) renseignées
- [ ] **P2** Paragraphes courts (2 ou 3 phrases)
- [ ] **P2** Listes à puces pour les énumérations
- [ ] **P2** Tableaux pour les comparaisons
- [ ] **P2** Texte alternatif avec mot-clé quand c'est naturel
- [ ] **P2** Noms de fichiers d'images descriptifs

---

## Balisage schema (données structurées)

### P1 - Important

- [ ] **P1** Schema Organization sur la page d'accueil
- [ ] **P1** Schema Article sur les articles de blog
- [ ] **P1** Schema Product sur les fiches produit (e-commerce)
- [ ] **P1** Schema LocalBusiness pour un commerce local
- [ ] **P1** Le schema passe le test des résultats enrichis de Google
- [ ] **P1** Aucune erreur dans les rapports « Améliorations » de la Search Console

### P2 - Recommandé

- [ ] **P2** Schema BreadcrumbList pour le fil d'Ariane
- [ ] **P2** datePublished et dateModified renseignés
- [ ] **P2** Informations sur l'auteur, avec ses qualifications
- [ ] **P2** Informations sur l'éditeur, avec son logo
- [ ] **P2** Le schema passe le validateur Schema.org
- [ ] **P2** FAQPage sur les questions-réponses visibles (facultatif : plus de résultat enrichi sur Google)

Pour le code, voir le skill **schema**.

---

## Optimisation GEO (recherche IA)

### P1 - Important - méthodes de l'étude de Princeton

- [ ] **P1** Le contenu cite des sources fiables
- [ ] **P1** Des statistiques et des données chiffrées, toutes sourcées
- [ ] **P1** Des citations d'experts, réelles et attribuées
- [ ] **P1** AUCUN bourrage de mots-clés
- [ ] **P1** AUCUN chiffre ni citation inventé

### P2 - Recommandé

- [ ] **P2** Ton assuré, fondé sur des faits
- [ ] **P2** Contenu facile à comprendre
- [ ] **P2** Vocabulaire technique approprié
- [ ] **P2** Vocabulaire varié
- [ ] **P2** Bonne fluidité de lecture

### Structure du contenu pour les IA

- [ ] Format « réponse d'abord »
- [ ] Paragraphes clairs, qui se comprennent seuls
- [ ] Questions-réponses pour les questions courantes
- [ ] Tableaux pour les comparaisons
- [ ] Listes pour les procédures par étapes

### Accès des robots

- [ ] Googlebot et Bingbot autorisés
- [ ] Robots de recherche des IA autorisés (OpenAI, Perplexity, Anthropic) : noms vérifiés dans la documentation de chaque éditeur
- [ ] Décision prise et notée pour les robots d'entraînement (GPTBot, ClaudeBot, Google-Extended, Applebot-Extended)

---

## SEO hors site

### Liens entrants

- [ ] Liens de qualité venant de sites du même univers
- [ ] Domaines référents variés
- [ ] Pas de liens toxiques ou de spam
- [ ] Mentions de la marque (même sans lien)

### Signaux E-E-A-T

- [ ] Biographies d'auteurs avec qualifications
- [ ] Page « À propos » avec les informations sur l'entreprise
- [ ] Coordonnées visibles
- [ ] Mentions légales complètes (éditeur, SIREN, hébergeur)
- [ ] Politique de confidentialité et conditions générales
- [ ] Labels et certifications s'il y en a (par exemple Qualiopi)
- [ ] Avis et témoignages clients authentiques

### Présence sociale

- [ ] Profils sociaux actifs
- [ ] Liens vers les profils depuis le site
- [ ] Identité cohérente d'une plateforme à l'autre

### Présence locale (commerce ou prestataire local)

- [ ] Fiche d'établissement Google complète et à jour
- [ ] Nom, adresse et téléphone identiques partout
- [ ] Présence dans les annuaires français utiles (Pages Jaunes, annuaires du métier)
- [ ] Réponses aux avis

---

## Stratégie de contenu

### Audit de contenu

- [ ] Chaque page a un contenu unique et utile
- [ ] Pas de contenu pauvre sur les pages principales
- [ ] Le contenu répond à l'intention de recherche
- [ ] Le contenu est à jour (mise à jour fréquente pour l'actualité et la technologie)
- [ ] Le contenu apporte quelque chose de plus que les concurrents

### Stratégie de mots-clés

- [ ] Un mot-clé principal par page
- [ ] Mots-clés secondaires attribués
- [ ] Longue traîne ciblée
- [ ] Pas de cannibalisation
- [ ] Les mots-clés correspondent à l'intention de l'utilisateur

---

## Suivi et mesure

### Installation

- [ ] Outil de mesure d'audience installé (Google Analytics, Matomo ou équivalent)
- [ ] Bandeau de consentement conforme : la mesure d'audience ne se déclenche qu'avec l'accord du visiteur, sauf configuration exemptée
- [ ] Google Search Console connectée
- [ ] Bing Webmaster Tools connecté
- [ ] Sitemap déclaré dans les deux

Les chiffres d'audience ne portent que sur les visiteurs qui ont accepté le suivi : la Search Console reste la source la plus fiable pour le trafic naturel.

### Contrôles réguliers

- [ ] Chaque semaine : erreurs de la Search Console
- [ ] Chaque semaine : Core Web Vitals
- [ ] Chaque mois : tendance du trafic naturel
- [ ] Chaque mois : pages les plus performantes
- [ ] Chaque mois : présence de la marque dans les réponses des IA sur les questions clés
- [ ] Chaque trimestre : audit SEO complet

---

## Commandes d'audit rapide

```bash
# Balises meta
curl -sL "https://exemple.fr" | grep -E "<title>|<meta"

# robots.txt
curl -s "https://exemple.fr/robots.txt"

# Sitemap
curl -s "https://exemple.fr/sitemap.xml" | head -30

# Vitesse (API PageSpeed Insights)
curl "https://www.googleapis.com/pagespeedonline/v5/runPagespeed?url=https://exemple.fr&strategy=mobile"

# Indexation dans Google (contrôle manuel)
# https://www.google.com/search?q=site:exemple.fr

# Validation du schema
# https://search.google.com/test/rich-results?url=https://exemple.fr
```

---

## Matrice des priorités

| Priorité | Tâche | Effet |
|---|---|---|
| **Critique** | Corriger les erreurs d'exploration | Bloque l'indexation |
| **Critique** | HTTPS activé | Confiance et positions |
| **Haute** | Core Web Vitals | Expérience et positions |
| **Haute** | Version mobile | La majorité du trafic |
| **Haute** | Contenu sourcé, format « réponse d'abord » | Citations par les IA |
| **Moyenne** | Meta descriptions | Taux de clic |
| **Moyenne** | Liens internes | Répartition de l'autorité |
| **Basse** | Balises sociales | Apparence des partages |
