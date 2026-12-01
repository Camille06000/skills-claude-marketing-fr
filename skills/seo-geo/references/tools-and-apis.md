# Outils et API pour le SEO et le GEO

Sélection d'outils et d'API. Les tarifs changent souvent : vérifie toujours la page tarifaire de l'éditeur avant de citer un prix à un client.

---

## Outils gratuits

### Validation

| Outil | Adresse | Rôle |
|---|---|---|
| **Test des résultats enrichis (Google)** | search.google.com/test/rich-results | Tester le balisage schema pris en charge par Google |
| **Validateur Schema.org** | validator.schema.org | Valider n'importe quel schema |
| **PageSpeed Insights** | pagespeed.web.dev | Core Web Vitals et vitesse |
| **Lighthouse** (dans Chrome) | Outils de développement de Chrome | Performance, accessibilité, affichage mobile |

L'ancien test d'optimisation mobile de Google a été retiré : utilise Lighthouse ou PageSpeed Insights.

### Audit

| Outil | Adresse | Points forts |
|---|---|---|
| **Google Search Console** | search.google.com/search-console | Données officielles de Google : à ouvrir en premier |
| **Bing Webmaster Tools** | bing.com/webmasters | Indexation dans Bing |
| **Screaming Frog (version gratuite)** | screamingfrog.co.uk | Exploration jusqu'à 500 URL |

### Générateurs de schema

| Outil | Adresse |
|---|---|
| **TechnicalSEO.com** | technicalseo.com/tools/schema-markup-generator |
| **JSON-LD Generator** | jsonld.com |

---

## Outils payants

### Plateformes complètes

| Outil | Idéal pour |
|---|---|
| **Ahrefs** | Analyse de liens, recherche de mots-clés |
| **Semrush** | Suite tout-en-un SEO et visibilité IA |
| **SE Ranking** | Tout-en-un plus abordable |
| **Moz Pro** | Autorité de domaine, netlinking |

### Outils français (ajout pour le marché français)

| Outil | Idéal pour |
|---|---|
| **Haloscan** | Mots-clés et positions sur le marché français |
| **SEObserver** | Analyse des résultats Google et des liens |
| **Babbar** | Analyse sémantique des liens |
| **YourTextGuru** | Optimisation sémantique des contenus en français |
| **SEOQuantum** | Rédaction et optimisation sémantique |
| **Oncrawl** | Exploration et analyse de logs pour les gros sites |

Les bases de mots-clés des outils américains sont parfois moins précises sur les requêtes françaises : croise toujours avec la Search Console.

### Optimisation de contenu

| Outil | Idéal pour |
|---|---|
| **Surfer SEO** | Optimisation de contenu |
| **Clearscope** | Optimisation de contenu pour grandes équipes |
| **Frase** | Briefs de contenu assistés par IA |

---

## Outils GEO / visibilité IA

| Outil | Plateformes suivies |
|---|---|
| **Profound** | ChatGPT, Perplexity, Claude, Gemini |
| **Otterly.ai** | ChatGPT, Perplexity, réponses IA de Google |
| **Peec AI** | Visibilité et tonalité |
| **Semrush / SE Ranking** | Modules de visibilité IA intégrés |

### Ce qu'il faut attendre d'un outil de visibilité IA

- Suivi des citations sur plusieurs plateformes
- Analyse question par question
- Attribution des sources
- Analyse de tonalité
- Comparaison avec les concurrents
- Suivi **en français, depuis la France** : vérifie que l'outil le permet avant de t'abonner

---

## API pour automatiser

### API Google

| API | Rôle |
|---|---|
| **Search Console API** | État d'indexation, données de recherche |
| **PageSpeed Insights API** | Core Web Vitals |
| **Indexing API** | Demandes d'indexation (réservée à certains types de pages) |

### API de données SEO

| API | Rôle | Tarification |
|---|---|---|
| **DataForSEO** | Données SEO complètes | À l'usage |
| **Ahrefs API** | Liens, mots-clés | Selon l'abonnement |
| **SE Ranking API** | Positions, audits | Selon l'abonnement |
| **Firecrawl** | Exploration de sites, avec rendu JavaScript | À l'usage |

---

## Extensions de navigateur

| Extension | Points forts |
|---|---|
| **Detailed SEO Extension** | Contrôles techniques rapides |
| **Ahrefs SEO Toolbar** | Liens, mots-clés |
| **SEOquake** | Indicateurs SEO rapides |

---

## Ligne de commande

```bash
# Balises meta
curl -sL "https://exemple.fr" | grep -E "<title>|<meta"

# robots.txt
curl -s "https://exemple.fr/robots.txt"

# Sitemap
curl -s "https://exemple.fr/sitemap.xml"

# En-têtes HTTP
curl -I "https://exemple.fr"

# Chaîne de redirections
curl -sIL "https://exemple.fr" | grep -E "HTTP|Location"

# Poids de la page
curl -sL "https://exemple.fr" | wc -c

# Temps de chargement
curl -o /dev/null -s -w "Total : %{time_total}s\n" "https://exemple.fr"
```

### PageSpeed Insights

```bash
# Sans clé (usage limité)
curl "https://www.googleapis.com/pagespeedonline/v5/runPagespeed?url=https://exemple.fr"

# Avec clé (plus de requêtes)
curl "https://www.googleapis.com/pagespeedonline/v5/runPagespeed?url=https://exemple.fr&key=VOTRE_CLE"
```

---

## Modèle de robots.txt

```
# Moteurs de recherche
User-agent: Googlebot
Allow: /

User-agent: Bingbot
Allow: /

# Robots de recherche des IA (nécessaires pour être cité)
User-agent: OAI-SearchBot
Allow: /

User-agent: ChatGPT-User
Allow: /

User-agent: PerplexityBot
Allow: /

User-agent: Claude-SearchBot
Allow: /

# Robots d'entraînement : à autoriser OU à bloquer, selon le choix de l'éditeur
# User-agent: GPTBot
# User-agent: ClaudeBot
# User-agent: Google-Extended
# User-agent: Applebot-Extended

Sitemap: https://exemple.fr/sitemap.xml
```

Les noms de robots évoluent : vérifie-les dans la documentation de chaque éditeur avant de publier ce fichier. Ne remplace jamais le robots.txt d'un client sans lui montrer la différence avec l'existant.

---

## Scripts du skill

Scripts Python prêts à l'emploi, dans le dossier `scripts/`.

### Configuration (scripts DataForSEO)

```bash
export DATAFORSEO_LOGIN=votre_identifiant
export DATAFORSEO_PASSWORD=votre_mot_de_passe
```
Ne mets jamais ces identifiants dans un fichier versionné.

### seo_audit.py

Contrôle technique : balises meta, robots.txt, sitemap, temps de chargement, schema, accès des robots IA. Sans API.

```bash
python3 scripts/seo_audit.py "https://exemple.fr"
```

### keyword_research.py

Idées de mots-clés, volumes, difficulté. Code de localisation de la France : `2250`.

```bash
python3 scripts/keyword_research.py "logiciel de facturation" --location 2250 --limit 20
```

### serp_analysis.py

Les 20 premiers résultats Google pour un mot-clé.

```bash
python3 scripts/serp_analysis.py "meilleur logiciel de facturation" --depth 20
```

### backlinks.py

Profil de liens d'un domaine.

```bash
python3 scripts/backlinks.py "exemple.fr" --limit 20
```

### domain_overview.py

Indicateurs d'un domaine : trafic, mots-clés, positions.

```bash
python3 scripts/domain_overview.py "exemple.fr"
```

Les scripts sont fournis tels que dans la version d'origine. Leur langue de requête par défaut est l'anglais : vérifie le code langue (`fr`) avant de t'appuyer sur leurs résultats pour un site français.

---

## Idées d'automatisation

1. **Audit hebdomadaire** : contrôler le site et signaler les erreurs
2. **Surveillance du schema** : valider le balisage après chaque mise en ligne
3. **Suivi de la visibilité IA** : poser chaque mois les mêmes questions aux IA et noter les citations
4. **Fraîcheur du contenu** : signaler les contenus dont la date de mise à jour est ancienne
5. **Veille concurrentielle** : suivre les changements des concurrents

---

## Ressources

| Ressource | Adresse | Type |
|---|---|---|
| **Documentation Google Search Central** | developers.google.com/search/docs?hl=fr | Officielle, en français |
| **Étude GEO de Princeton** | arxiv.org/abs/2311.09735 | Recherche (en anglais) |
| **Abondance** | abondance.com | Actualité SEO en français |
| **Journal du Net, rubrique SEO** | journaldunet.com | Actualité en français |
| **Search Engine Journal** | searchenginejournal.com | Actualité (en anglais) |
