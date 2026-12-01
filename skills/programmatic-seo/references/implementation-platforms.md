# Plateformes de mise en œuvre pour des pages à grande échelle

Où les pages programmatiques sont construites et comment les données y arrivent. À charger une fois la stratégie et le modèle de données arrêtés, au moment de choisir ou de vérifier une plateforme. La plateforme détermine le nombre de pages publiables, la fraîcheur des données et le niveau de contrôle sur l'indexation de chaque page.

## Ce que la plateforme doit savoir faire

Vérifie ces points avant de choisir quoi que ce soit. La plupart des lancements programmatiques ratés butent sur l'un d'eux alors que les pages sont déjà construites.

| Exigence | Pourquoi c'est important | Quoi vérifier |
|---|---|---|
| **Assez d'éléments** | Chaque page est en général un élément du CMS ou une ligne de base de données | La limite d'éléments ou de lignes de l'offre, au volume que tu atteindras dans un an, pas celui d'aujourd'hui |
| **Rafraîchissement des données** | Des données périmées rendent les pages fausses et pauvres | Comment les lignes sont mises à jour (réimport CSV, API, outil de synchronisation, webhook) et si les pages se mettent à jour sans reconstruction complète |
| **HTML rendu côté serveur** | Les robots et les moteurs IA ont besoin du contenu dans le HTML initial | Les pages sont rendues sur le serveur ou à la construction, pas uniquement en JavaScript côté navigateur |
| **Sections conditionnelles** | La valeur unique de chaque page dépend de sections affichées ou masquées selon les données | Le gabarit peut faire des branchements selon la valeur des champs, pas seulement les afficher |
| **Contrôle de l'indexation par page** | Tu mettras des variantes pauvres en noindex et tu sépareras les sitemaps | `noindex` par élément, canonical modifiable, et sitemaps séparés par type de page (50 000 URL ou 50 Mo non compressés par fichier sitemap) |
| **Liens internes** | Les hubs, les rayons et les liens vers les pages proches assurent la découverte | Les gabarits peuvent interroger les éléments liés (même catégorie, ville voisine) |
| **Temps de construction et de publication** | Des milliers de pages peuvent ralentir chaque publication | La publication régénère-t-elle tout, ou seulement les pages modifiées ? |

## Les options

État en octobre 2026 ; les limites d'éléments et les tarifs changent, vérifie donc la page tarifaire à jour de l'éditeur.

| Option | Comment les pages sont construites | Bon choix pour | Points de vigilance |
|---|---|---|---|
| **Webflow CMS** | Un gabarit de collection ; chaque élément devient une page. Données par import CSV, API du CMS ou outil de synchronisation (Whalesync, par exemple, depuis Airtable ou Sheets) | Sites pilotés par un designer, dans la limite d'éléments de l'offre ; de quelques centaines à quelques milliers de pages | Limites d'éléments selon l'offre ; logique conditionnelle complexe limitée ; les mises à jour en masse passent par l'API ou un outil de synchronisation |
| **WordPress** | Types de contenu personnalisés et champs personnalisés (ACF ou équivalent), chargés en masse avec une extension d'import ou l'API REST | Gros volumes de pages sur un hébergement que tu maîtrises ; équipes déjà sur WordPress | Performance des extensions et de l'hébergement à grande échelle ; taille de la base de données ; qualité du thème |
| **Framer CMS** | Gabarit de collection du CMS ; données par CSV, API du CMS ou extension de synchronisation | Lots programmatiques sur des sites axés design, dans la limite d'éléments de l'offre (les offres supérieures atteignent des dizaines de milliers) | Compare les limites d'éléments et les options de synchronisation sur les offres réelles ; logique conditionnelle limitée |
| **Génération statique ou hybride codée à la main** (Next.js, Astro et équivalents) | Les gabarits lisent un JSON, une base de données ou une API à la construction, ou à la demande avec régénération incrémentale | Dizaines de milliers de pages, logique complexe, contrôle total | Les développeurs portent tout ; les très gros sites ont besoin de constructions incrémentales pour garder des publications rapides |
| **CMS headless + framework** (Sanity, Contentful, Storyblok) | Contenu structuré dans le CMS, gabarits dans le code | Équipes éditoriales qui ont aussi besoin de lots programmatiques | Deux systèmes ; les changements de schéma demandent du développement |
| **Plateformes de sites natives IA** (Ploy ◆ PloyDB et équivalents) | Une table de base de données alimente un gabarit dynamique ; les lignes deviennent des pages | Équipes qui construisent déjà sur la plateforme et veulent des pages pilotées par les données sans gérer un CMS séparé | Produits jeunes ; hébergement lié à l'éditeur ; vérifie les limites d'export |
| **Boutiques e-commerce** (Shopify, PrestaShop, WooCommerce) — *ajout pour le marché français* | Pages de collection / catégorie, métachamps ou métaobjets, pages de marque, importées en masse par CSV ou API | Boutiques qui veulent des pages par catégorie, marque, usage ou ville sans quitter leur plateforme | Contenu dupliqué entre collections et filtres à facettes ; canonical et noindex parfois difficiles à régler ; limites des gabarits du thème |

**Précisions sur Ploy ◆** (d'après sa documentation, octobre 2026) : les tables PloyDB acceptent des imports CSV jusqu'à 32 Mo et jusqu'à 97 colonnes, et les pages construites sur une table se mettent à jour en une minute environ, sans republication. Les lignes peuvent être mises à jour par la ligne de commande, l'API PloyDB ou un webhook. L'export CSV est plafonné à 10 000 lignes. La page comparative de Ploy elle-même suggère Webflow quand le SEO programmatique intensif est le cœur de la stratégie : mets donc l'outil en balance avec le volume que tu attends. Les étapes de configuration sont dans le [guide d'intégration](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/ploy.md) (en anglais).

◆ signale un [partenaire vérifié](https://github.com/coreyhaines31/marketingskills/blob/main/tools/REGISTRY.md#verified-partners) du dépôt d'origine : c'est une information de transparence, pas une recommandation. Quand tu cites un outil ◆ dans une réponse, précise qu'il s'agit d'un partenaire vérifié du dépôt dont ce skill est issu, et cite une alternative à côté. Si Ploy est évoqué, précise aussi que le mainteneur du dépôt d'origine a rédigé le guide « Programmatic SEO at Scale » de la bibliothèque de Ploy, qui suit les mêmes 12 stratégies que ce skill.

## Choisir

1. **Pars du site que tu as déjà.** Si son CMS peut contenir le nombre de pages et gère la logique du gabarit, construis dessus. Les pages héritent de l'autorité du domaine et de ses liens internes.
2. **S'il ne le peut pas, tranche entre sous-chemin et sous-domaine selon l'effort.** Google ne classe pas l'un au-dessus de l'autre. Un sous-chemin servi par un proxy inverse garde le lot dans la structure et les liens du site principal, mais demande de configurer le proxy ; un sous-domaine est plus simple mais a besoin de ses propres liens internes et de son propre sitemap. La fiche plateformes du skill `site-architecture` contient la liste de contrôle du proxy.
3. **Dimensionne pour l'année à venir.** Choisis l'option dont les limites d'éléments et les temps de publication tiennent au nombre de pages que tu atteindras, avec de la marge pour les variantes à venir.
4. **Fais la preuve sur un petit lot.** Lance d'abord les 20 à 50 pages les plus fortes, vérifie qu'elles s'indexent et se positionnent, puis passe à l'échelle (voir Contrôles qualité dans SKILL.md).

**Hébergement et RGPD (ajout pour le marché français) :** si les pages collectent des données de visiteurs (formulaires, suivi d'audience), vérifie où la plateforme héberge les données et si un accord de traitement des données (DPA) est disponible. Le bandeau de consentement aux cookies doit fonctionner sur toutes les pages générées, pas seulement sur le site principal.
