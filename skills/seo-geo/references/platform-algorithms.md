# Ce qui compte sur chaque plateforme

Critères de visibilité sur les moteurs IA et sur Google.

**À lire avant d'utiliser cette fiche.** Aucun éditeur ne publie son algorithme. Les chiffres ci-dessous viennent d'études d'outils SEO et d'observations publiques, souvent menées en anglais et sur des périodes passées. Présente-les comme des tendances, jamais comme des règles ni comme des résultats garantis, et vérifie les points techniques dans la documentation de l'éditeur.

---

## 1. ChatGPT

### Fonctionnement

Deux sources de réponses :
1. **Connaissances d'entraînement** : issues de vastes corpus (encyclopédies, livres, web).
2. **Recherche en temps réel** : navigation web pour l'information récente.

### Ce que les études observent

| Constat | Détail |
|---|---|
| **Domaines référents** | Le meilleur indicateur : plus un site reçoit de liens de domaines différents, plus il est cité |
| **Confiance du domaine** | Les domaines à très forte confiance obtiennent nettement plus de citations |
| **Fraîcheur** | Un contenu mis à jour récemment (de l'ordre d'un mois) est cité plusieurs fois plus souvent |
| **Site de la marque** | Le site officiel d'une marque est davantage cité que les sites tiers qui en parlent |
| **Adéquation à la réponse** | Le contenu qui ressemble à la réponse attendue (clair, direct, structuré) l'emporte sur la seule autorité |

Sources les plus citées dans ces études : Wikipédia loin devant, puis Reddit et les grands médias. En France, pense aussi aux médias et aux sites institutionnels francophones.

### Liste de contrôle

- [ ] Profil de liens solide (la qualité avant la quantité)
- [ ] Contenus clés mis à jour régulièrement, avec une date visible
- [ ] Structure claire H1 / H2 / H3
- [ ] Statistiques vérifiables et sourcées
- [ ] Réponse directe et conversationnelle à la question
- [ ] Robots de recherche d'OpenAI autorisés dans le robots.txt

---

## 2. Perplexity

### Fonctionnement

Perplexity repose sur la **génération augmentée par la recherche (RAG)** : il récupère des pages, les reclasse en plusieurs passes, puis rédige une réponse avec ses sources.

### Ce que les études observent

| Constat | Détail |
|---|---|
| **Domaines de confiance** | Certains sites réputés bénéficient d'un avantage |
| **Fraîcheur** | Le contenu récent est évalué vite et favorisé |
| **Pertinence sémantique** | La proximité de sens avec la question compte plus que la répétition de mots-clés |
| **Paragraphes autonomes** | Des blocs courts, qui se comprennent seuls, sont plus faciles à citer |
| **Questions-réponses** | Les pages avec des blocs de questions-réponses sont souvent reprises |
| **Documents PDF** | Les PDF publics peuvent être cités |

### Exigences techniques

```
# robots.txt : autoriser PerplexityBot
User-agent: PerplexityBot
Allow: /

# Fournir un sitemap propre
Sitemap: https://exemple.fr/sitemap.xml
```

### Liste de contrôle

- [ ] PerplexityBot autorisé dans le robots.txt
- [ ] Questions-réponses visibles sur les pages clés
- [ ] Schema Article avec les dates
- [ ] Pertinence sémantique plutôt que mots-clés
- [ ] Autorité thématique construite dans sa niche

---

## 3. Google : AI Overviews et mode IA

### Fonctionnement

Les réponses IA de Google s'appuient sur son index et sur ses modèles Gemini. Les sources passent par plusieurs filtres : récupération, pertinence, adéquation au contexte, évaluation de la fiabilité, puis synthèse avec citations.

### Ce qui compte

| Critère | Détail |
|---|---|
| **E-E-A-T** | Expérience, expertise, autorité, fiabilité |
| **Données structurées** | Le balisage schema aide à comprendre le contenu |
| **Knowledge Graph** | Une entité reconnue par Google est mieux identifiée |
| **Autorité thématique** | Grappes de contenus reliées par des liens internes |
| **Multimédia** | Images et vidéos peuvent être reprises dans les réponses |
| **Sources citées** | Un contenu qui cite des références fiables est mieux considéré |

**Le SEO classique reste la base :** liens de qualité, contenu original et utile, vitesse, compatibilité mobile, HTTPS. Une page absente de l'index de Google ne sera pas citée dans ses réponses IA.

**En France :** la disponibilité et la forme des réponses IA de Google ont évolué différemment selon les pays. Vérifie ce qui s'affiche réellement en France sur les requêtes du client avant de bâtir une stratégie dessus.

### Liste de contrôle

- [ ] Balisage schema complet et valide
- [ ] Autorité thématique par grappes de contenus
- [ ] Références fiables citées
- [ ] Signaux E-E-A-T : biographie de l'auteur, qualifications
- [ ] Google Merchant Center à jour (e-commerce)
- [ ] Requêtes informationnelles (« comment », « pourquoi ») ciblées

---

## 4. Microsoft Copilot / Bing

### Fonctionnement

Copilot est intégré à Edge, à Windows, à Microsoft 365 et à Bing. Il s'appuie sur **l'index de Bing**.

### Ce qui compte

| Critère | Détail |
|---|---|
| **Index de Bing** | Indispensable : une page non indexée par Bing ne sera pas citée |
| **Écosystème Microsoft** | Une présence sur LinkedIn et GitHub aide |
| **Exploration** | Bingbot doit avoir accès aux pages |
| **Vitesse** | Viser un chargement rapide (moins de 2 secondes) |
| **Balisage schema** | Aide Copilot à comprendre le contenu |
| **Clarté des entités** | Définitions nettes des notions et des entités |

### Exigences techniques

```
# robots.txt
User-agent: Bingbot
Allow: /

# Déclarer le site dans Bing Webmaster Tools
# Utiliser IndexNow pour une indexation plus rapide
```

### Liste de contrôle

- [ ] Site déclaré dans Bing Webmaster Tools
- [ ] Bingbot peut explorer toutes les pages
- [ ] IndexNow activé pour les nouveaux contenus
- [ ] Vitesse optimisée
- [ ] Définitions claires des entités
- [ ] Présence sur LinkedIn (et GitHub si pertinent)

**Pourquoi Bing compte plus qu'on ne le croit :** sa part de marché en France est faible, mais son index alimente plusieurs assistants IA. Être bien indexé par Bing est une étape GEO à part entière.

---

## 5. Claude

### Fonctionnement

Claude décide de lancer une recherche web selon la fraîcheur requise, la précision de la question et l'intention de l'utilisateur. Il reformule souvent la question avant de chercher.

Le fournisseur de recherche utilisé par Claude n'est pas Google ; des observations publiques ont pointé vers Brave Search. Ce point n'est pas garanti dans la durée : vérifie-le avant d'en faire un argument.

### Ce qui compte

| Critère | Détail |
|---|---|
| **Indexation large** | Être présent dans plusieurs index, pas seulement Google |
| **Densité de faits** | Les contenus riches en données sont préférés |
| **Clarté de structure** | Information facile à extraire |
| **Autorité de la source** | Contenu fiable et bien sourcé |

Les IA explorent énormément de pages pour très peu de citations : la qualité et la pertinence font la différence.

### Liste de contrôle

- [ ] Robots de recherche d'Anthropic autorisés dans le robots.txt (vérifier leurs noms à jour)
- [ ] Site indexé dans d'autres moteurs que Google
- [ ] Contenu dense en faits vérifiables
- [ ] Structure claire, facile à extraire
- [ ] Sources fiables citées

---

## 6. Google : SEO classique

### Les principaux systèmes

| Système | Rôle |
|---|---|
| **PageRank** | Autorité fondée sur les liens (toujours d'actualité) |
| **BERT** | Compréhension du langage naturel |
| **RankBrain** | Classement par apprentissage automatique |
| **Contenu utile** | Valorise le contenu écrit pour les personnes |
| **Lutte contre le spam** | Filtre le contenu de faible qualité |

### Les 10 critères principaux

| Rang | Critère | Détail |
|---|---|---|
| 1 | **Liens entrants** | Domaines référents de qualité |
| 2 | **E-E-A-T** | Expérience, expertise, autorité, fiabilité |
| 3 | **Qualité du contenu** | Original, complet, utile |
| 4 | **Expérience de page** | Core Web Vitals (LCP, INP, CLS) |
| 5 | **Mobile d'abord** | Google indexe la version mobile |
| 6 | **Intention de recherche** | Le contenu répond à l'intention de la requête |
| 7 | **Fraîcheur** | Les mises à jour régulières signalent un site vivant |
| 8 | **SEO technique** | Explorable, indexable, HTTPS |
| 9 | **Signaux d'usage** | Taux de clic, engagement |
| 10 | **Données structurées** | Balisage schema pour les résultats enrichis |

Cet ordre est une synthèse d'observations, pas un classement officiel de Google.

### Core Web Vitals

| Mesure | Bon | À améliorer | Mauvais |
|---|---|---|---|
| **LCP** (affichage du plus grand élément) | < 2,5 s | 2,5 à 4 s | > 4 s |
| **INP** (réactivité aux interactions) | < 200 ms | 200 à 500 ms | > 500 ms |
| **CLS** (stabilité de la mise en page) | < 0,1 | 0,1 à 0,25 | > 0,25 |

L'INP a remplacé le FID comme mesure de réactivité en mars 2024.

### Consignes E-E-A-T

| Signal | Comment le montrer |
|---|---|
| **Expérience** | Vécu de première main, études de cas |
| **Expertise** | Qualifications de l'auteur, connaissances détaillées |
| **Autorité** | Liens, mentions, citations |
| **Fiabilité** | Information exacte, transparence, site sécurisé |

En France, les mentions légales (éditeur, SIREN, hébergeur), les certifications (par exemple Qualiopi pour un organisme de formation) et les avis vérifiés sont des signaux de fiabilité concrets.

### Liste de contrôle

- [ ] Liens de qualité (relations presse, études originales, partenariats)
- [ ] Contenu complet et original
- [ ] Core Web Vitals optimisés
- [ ] Design adapté au mobile
- [ ] HTTPS
- [ ] Balisage schema
- [ ] Contenu aligné sur l'intention de recherche
- [ ] Mises à jour régulières
- [ ] Biographies d'auteurs avec qualifications

---

## Synthèse

| Plateforme | Index principal | Critère clé | Exigence particulière |
|---|---|---|---|
| ChatGPT | Web (recherche propre et partenaires) | Autorité du domaine | Adéquation à la réponse |
| Perplexity | Propre index et sources tierces | Pertinence sémantique | Paragraphes autonomes |
| Google (réponses IA) | Google | E-E-A-T | Knowledge Graph |
| Copilot | Bing | Index de Bing | Écosystème Microsoft |
| Claude | Recherche tierce (à vérifier) | Densité de faits | Indexation hors Google |
| Google (classique) | Google | Liens | Core Web Vitals |

### Bonnes pratiques communes

1. **Décider en connaissance de cause** quels robots autoriser dans le robots.txt
2. **Mettre en place un balisage schema** (Article, Organization, Product, LocalBusiness)
3. **Obtenir des liens de sites qui font autorité**
4. **Mettre à jour régulièrement** les contenus clés
5. **Structurer clairement** (H1 > H2 > H3, listes, tableaux)
6. **Inclure des statistiques et des sources**, toutes vérifiables
7. **Optimiser la vitesse**
8. **Soigner la version mobile**
