# SEO international : preuves et sources

Preuves détaillées à l'appui de la section « SEO international et localisation » du skill d'audit SEO. Classées par sujet, avec les URL des sources et les citations clés. Les sources citées sont en anglais ; les citations sont traduites.

Pour un site français, le cas le plus fréquent est la francophonie : une même langue servie dans plusieurs pays (`fr-FR`, `fr-BE`, `fr-CH`, `fr-CA`). Les règles ci-dessous s'y appliquent telles quelles ; la section « Cas de la francophonie » en fin de fiche rassemble les points propres à ce cas.

---

## Hreflang

### Méthodes de déclaration

Google accepte trois méthodes équivalentes : balise HTML `<link>` dans le `<head>`, en-têtes HTTP `Link`, et éléments `<xhtml:link>` dans le sitemap XML. Google a confirmé qu'aucune méthode n'a la priorité sur une autre.

Google combine les signaux du HTML et des sitemaps. Si une même paire langue-région pointe vers des URL différentes selon la méthode, Google abandonne cette paire plutôt que de deviner.

- [Google Search Central : versions localisées](https://developers.google.com/search/docs/specialty/international/localized-versions)
- [SEJ : Google combine les signaux hreflang du HTML et des sitemaps](https://www.searchenginejournal.com/google-combines-hreflang-signals-from-html-sitemaps/389219/)

### Obligation de réciprocité

Documentation de Google : « Si la page X renvoie vers la page Y, la page Y doit renvoyer vers la page X. Sinon, ces annotations risquent d'être ignorées ou mal interprétées. »

Chaque page doit se citer elle-même (autoréférence) dans son jeu de hreflang. L'absence d'autoréférence est l'erreur n° 1 relevée par les audits Semrush. Une étude portant sur 374 756 domaines a montré que 67 % des mises en place de hreflang présentaient des problèmes.

- [Google Search Central : versions localisées](https://developers.google.com/search/docs/specialty/international/localized-versions)
- [Semrush : 9 erreurs de hreflang fréquentes](https://www.semrush.com/blog/hreflang-errors/)
- [SE Land : 31 % des sites internationaux contiennent des erreurs de hreflang](https://searchengineland.com/study-31-of-international-websites-contain-hreflang-errors-395161)

### x-default

C'est une page de repli recommandée pour les utilisateurs dont la langue ou la région ne correspond à aucune version, pas une condition obligatoire pour que les annotations de langue soient valides. Signale son absence comme une recommandation de conception quand une page de repli est utile, plutôt que de déclarer invalide toute la mise en place du hreflang.

Introduit en avril 2013. Désigne la page de repli pour les utilisateurs dont la langue ou la région ne correspond à aucune version déclarée. Peut pointer vers la même URL que l'une des versions linguistiques. Si tu l'utilises, inclus-le de façon cohérente dans le jeu d'annotations complet de chaque page.

- [Blog Google : x-default hreflang](https://developers.google.com/search/blog/2013/04/x-default-hreflang-for-international-pages)
- [Blog Google : comment x-default peut vous aider (2023)](https://developers.google.com/search/blog/2023/05/x-default)

### Codes de langue et de région

Langue : ISO 639-1 (2 lettres). Région : ISO 3166-1 alpha-2 (2 lettres). Format : `langue[-écriture][-région]`.

On ne peut pas indiquer une région seule. Erreurs fréquentes : `en-UK` (il faut `en-GB`), `es-419` (pas un code ISO 3166-1). Côté francophonie, les erreurs du même type sont `fr-BEL` au lieu de `fr-BE`, `fr-SUI` au lieu de `fr-CH`, ou `fr-QC` (le Québec n'est pas un pays : il faut `fr-CA`). Une étude a montré que 8,9 % des sites qui utilisent le hreflang contiennent des codes de langue invalides.

- [Google Search Central : versions localisées](https://developers.google.com/search/docs/specialty/international/localized-versions)
- [SE Land : l'étude des 31 %](https://searchengineland.com/study-31-of-international-websites-contain-hreflang-errors-395161)

### Hreflang à grande échelle (20 versions locales et plus)

Avec 20 versions locales, le hreflang dans le `<head>` HTML ajoute environ 1,5 Ko par page, sans aucun bénéfice pour l'utilisateur. Le hreflang dans le sitemap n'a aucun impact sur les performances à l'exécution. Les éléments enfants `<xhtml:link>` ne comptent PAS dans la limite de 50 000 URL par sitemap (seuls les éléments `<loc>` comptent).

John Mueller recommande de concentrer le hreflang sur les pages qui reçoivent du trafic dans la mauvaise langue, pas sur toutes les pages : « Je ne le ferais pour aucune des autres pages du site, parce que c'est très complexe et difficile à gérer. »

- [SERoundtable : les éléments enfants ne comptent pas](https://www.seroundtable.com/google-child-elements-dont-count-towards-sitemap-url-limit-34377.html)
- [SERoundtable : où concentrer le hreflang](https://www.seroundtable.com/using-hreflang-34127.html)
- [Yoast : le guide complet du hreflang](https://yoast.com/hreflang-ultimate-guide/)

### Google et Bing

Bing traite le hreflang comme un « signal faible ». Bing s'appuie sur la balise meta `content-language`, l'attribut HTML `lang`, les extensions nationales (ccTLD) et l'emplacement du serveur. Yandex prend en charge le hreflang comme Google.

Pour les deux moteurs : mets en place le hreflang (Google, Yandex) + `<html lang="...">` + `<meta http-equiv="content-language">` (Bing).

- [Digital Ready Marketing : Bing n'utilise pas l'annotation hreflang](https://digitalreadymarketing.com/bing-doesnt-use-hreflang-annotation-what-does-it-use/)
- [Yoast : le guide complet du hreflang](https://yoast.com/hreflang-ultimate-guide/)

---

## Canonicalisation et internationalisation

### Choisir les canonicals selon le contenu et la langue

Utilise des canonicals autoréférentes pour les pages locales distinctes, y compris le contenu réellement traduit. Ne regroupe pas des traductions dans des langues différentes sous une seule canonical au seul motif qu'elles décrivent le même produit.

Pour des pages régionales similaires ou en double dans la **même langue**, Google recommande de choisir une canonical préférée et d'utiliser des annotations `hreflang` cohérentes. Par exemple, un contenu allemand équivalent sur `example.de/` et `example.com/de/` peut partager une canonical préférée ; chaque URL régionale n'est pas tenue d'avoir une canonical vers elle-même. Le même raisonnement vaut pour un contenu français identique sur `exemple.fr/` et `exemple.be/` : c'est le cas typique de la francophonie.

- [Google : gérer les pages en double sur les sites multilingues ou multirégionaux](https://developers.google.com/search/docs/specialty/international/managing-multi-regional-sites#handling-duplicate-pages-with-multilingualmulti-regional-sites)
- [Google : regrouper les URL en double](https://developers.google.com/search/docs/crawling-indexing/consolidate-duplicate-urls)

### Aligner les signaux canonical et hreflang

Garde les cibles des canonicals et les groupes `hreflang` cohérents avec la stratégie de contenu et de langue choisie. Le `hreflang` identifie les versions localisées ; il n'oblige pas Google à indexer chaque URL séparément. Les canonicals sont des signaux pour le processus de sélection de Google, pas une garantie d'indexation.

La canonical préférée doit être une URL qui fait partie du groupe `hreflang`. Google ignore le `hreflang` d'une URL dont la canonical pointe vers une autre URL.

- [Google : regrouper les URL en double](https://developers.google.com/search/docs/crawling-indexing/consolidate-duplicate-urls)

### Versions régionales quasi identiques

Mueller (Office Hours 2023) : « Si le contenu est exactement le même et que nous ne voyons aucune différence, alors, par simplicité et pour l'expérience utilisateur, il se peut que nous n'affichions qu'une seule version, même si le hreflang est présent. »

Google peut regrouper un contenu régional identique ou quasi identique malgré le `hreflang`. Applique, quand c'est pertinent, la stratégie de canonical préférée dans la même langue décrite plus haut ; ne promets pas que des canonicals autoréférentes ou des différences cosmétiques garderont chaque URL régionale dans l'index.

- [International Web Mastery : pages en double dans la même langue](https://internationalwebmastery.com/blog/how-google-handles-canonicalization-of-same-language-duplicate-near-duplicate-pages/)
- [Google : gérer les sites multirégionaux](https://developers.google.com/search/docs/specialty/international/managing-multi-regional-sites)

### Pagination selon les versions locales

Google : « N'utilisez pas la première page d'une série paginée comme page canonique. Donnez plutôt à chaque page sa propre URL canonique. » Chaque page paginée de chaque version locale reçoit une canonical autoréférente. `rel="next/prev"` est abandonné depuis mars 2019.

- [Google : bonnes pratiques de pagination](https://developers.google.com/search/docs/specialty/ecommerce/pagination-and-incremental-page-loading)

---

## Sitemaps internationaux

### Structure

Chaque entrée `<url>` contient des alternatives `<xhtml:link>` pour toutes les versions locales. Elle nécessite l'espace de noms `xmlns:xhtml="http://www.w3.org/1999/xhtml"`.

Découpe les sitemaps par type de contenu, pas par version locale. Un découpage par version locale crée des problèmes de maintenance, car chaque sitemap local doit citer toutes les autres versions locales (obligation de réciprocité).

- [Google Search Central : versions localisées](https://developers.google.com/search/docs/specialty/international/localized-versions)
- [Lumar : comment Google traite le hreflang](https://www.lumar.io/office-hours/hreflang/)

### Limites de taille

50 000 URL ou 50 Mo non compressés par sitemap. Seuls les éléments `<loc>` comptent dans la limite des 50 000. Mais avec 20 alternatives hreflang par entrée, c'est la limite de 50 Mo qui devient le goulot d'étranglement. Prévois 2 000 à 5 000 URL par sitemap avec un hreflang complet.

- [Google : créer et envoyer un sitemap](https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap)
- [SERoundtable : la limite de 50 000 porte sur les URL `<loc>`, pas sur les alternatives](https://www.seroundtable.com/google-sitemap-50-000-limit-based-on-location-urls-not-alternative-urls-33843.html)

### Envoi

Envoie l'index de sitemaps dans la Search Console ET déclare-le dans le robots.txt. Les sitemaps enfants peuvent être envoyés séparément pour obtenir des rapports par sitemap.

- [Google : créer et envoyer un sitemap](https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap)

### Réserve pour Next.js

Dans Next.js, `alternates.languages` n'ajoute PAS automatiquement de `<xhtml:link>` autoréférent pour l'URL du `<loc>`. Il faut inclure explicitement la langue de l'URL du `<loc>` dans l'objet `languages`.

- [Documentation Next.js : sitemap.xml](https://nextjs.org/docs/app/api-reference/file-conventions/metadata/sitemap)

---

## Structure d'URL

### Comparaison des stratégies

Google traite les sous-répertoires et les sous-domaines de façon équivalente. Mueller : « De notre point de vue, […] les sous-domaines et les sous-répertoires sont pour l'essentiel équivalents. »

Les paramètres d'URL (`?lang=fr`) sont explicitement « Non recommandés » dans la documentation de Google.

- [Google : gérer les sites multirégionaux](https://developers.google.com/search/docs/specialty/international/managing-multi-regional-sites)

### Langue par défaut

Mueller recommande de déclarer `/` comme x-default et de placer chaque langue sous son propre préfixe. Si `/` n'est pas marqué comme x-default, « pour Google, `/` peut ressembler à une page distincte des autres ».

- [Blog Google : x-default](https://developers.google.com/search/blog/2023/05/x-default)
- [Blog Google : créer la bonne page d'accueil](https://developers.google.com/search/blog/2014/05/creating-right-homepage-for-your)

### Négociation de contenu et redirections par IP

Google déconseille fortement les pages adaptées automatiquement à la langue ou au pays. Googlebot explore depuis des IP américaines et n'envoie pas d'en-tête Accept-Language. Des URL distinctes + le hreflang sont indispensables.

Exemple côté francophonie : rediriger automatiquement un visiteur belge de `exemple.fr` vers `exemple.be` selon son IP empêche Googlebot (IP américaine) de voir correctement les versions. Propose plutôt un bandeau de suggestion de pays que l'utilisateur peut fermer.

- [Google : pages adaptées aux paramètres régionaux](https://developers.google.com/search/docs/specialty/international/locale-adaptive-pages)

### Cohérence de la barre oblique finale

Mueller : la barre oblique finale est « une partie importante de l'URL, qui change l'URL selon qu'elle est présente ou non ». Choisis un seul format pour tous les chemins des versions locales, les liens internes, les canonicals, le hreflang et les sitemaps.

Mueller (2025) : « La cohérence est le facteur de SEO technique le plus important. »

- [SERoundtable : la cohérence est le facteur de SEO technique le plus important](https://www.seroundtable.com/google-consistency-seo-40427.html)

### Ciblage géographique dans la Search Console

Le rapport Ciblage international est abandonné. Google s'appuie désormais entièrement sur le hreflang, l'analyse de la langue du contenu et les schémas de liens. Tu peux ajouter des propriétés par sous-répertoire pour obtenir des rapports par version locale (par exemple une propriété pour `exemple.com/fr-be/` et une autre pour `exemple.com/fr-ch/`).

- [Aide Google : abandon du ciblage international](https://support.google.com/webmasters/answer/12474899?hl=en)

### Modes de localisation des frameworks

Utilise `localePrefix: 'always'` (next-intl) ou l'équivalent. Ne masque jamais la version locale dans les URL : Google a besoin d'URL uniques par langue. Le mode `'never'` désactive complètement les liens alternatifs.

- [next-intl : configuration du routage](https://next-intl.dev/docs/routing/configuration)
- [Discussion Next.js n° 18419](https://github.com/vercel/next.js/discussions/18419)

---

## Qualité du contenu selon les versions locales

### Contenu traduit automatiquement (position de 2025)

À la mi-2025, Google a retiré ses consignes de longue date qui déconseillaient le contenu traduit automatiquement. Position actuelle : « Nos règles ne définissent pas strictement le contenu traduit par IA comme du spam. » La règle contre l'abus de contenu à grande échelle cite la traduction comme vecteur possible, mais ne l'interdit pas.

Reddit a étendu ses traductions par IA à plus de 35 langues, avec la connaissance de Google. La distinction clé porte sur l'intention et la qualité, pas sur la méthode.

- [Règles de Google relatives au spam](https://developers.google.com/search/docs/essentials/spam-policies)
- [Glenn Gabe : traduction automatique et abus de contenu à grande échelle](https://www.gsqi.com/marketing-blog/auto-translating-content-google-scaled-content-abuse/)
- [SE Land : les traductions IA de Reddit](https://searchengineland.com/google-comments-on-reddits-use-of-ai-to-translate-its-pages-456908)

### Pages locales pauvres

Google : « Les versions localisées d'une page ne sont considérées comme des doublons que si le contenu principal de la page reste non traduit. » Les pages dont seul l'habillage récurrent est traduit sont regroupées comme doublons.

N'utilise PAS le noindex pour les pages locales indésirables (gaspillage de budget de crawl). Ne pose pas de canonical d'une traduction distincte vers une autre langue dans le seul but de cacher un contenu pauvre. La meilleure approche : ne crée pas de pages locales que tu ne peux pas rendre vraiment utiles.

- [Google : versions localisées](https://developers.google.com/search/docs/specialty/international/localized-versions)
- [Google : gérer le budget de crawl](https://developers.google.com/search/docs/crawling-indexing/large-site-managing-crawl-budget)

### Impact du système « helpful content »

Intégré au classement principal en mars 2024. Signal à l'échelle du site : « tout contenu, et pas seulement le contenu peu utile, des sites jugés comme ayant une proportion relativement élevée de contenu peu utile a moins de chances de bien se positionner dans la recherche. »

Des pages traduites de faible qualité peuvent faire baisser tout le site. C'est l'argument le plus fort contre la création de pages locales qui ne sont pas vraiment utiles.

- [Blog Google : la mise à jour « helpful content »](https://developers.google.com/search/blog/2022/08/helpful-content-update)
- [Amsive : ce qui a changé en 2024](https://www.amsive.com/insights/seo/googles-helpful-content-update-ranking-system-what-happened-and-what-changed-in-2024/)

### Traduction partielle

Google : « Ne traduire que le texte récurrent de vos pages en gardant l'essentiel du contenu dans une seule langue […] peut créer une mauvaise expérience utilisateur. » Google se sert du contenu visible (et non de l'attribut lang) pour déterminer la langue d'une page.

Si tu crées une version locale, traduis TOUT le contenu de la page. Des métadonnées non traduites (title, description) dans la mauvaise langue font baisser le CTR.

- [Google : gérer les sites multirégionaux](https://developers.google.com/search/docs/specialty/international/managing-multi-regional-sites)

### Budget de crawl

Ce n'est un sujet que pour les sites de plus d'un million de pages, ou de plus de 10 000 pages qui changent chaque jour. Mais les URL alternatives (cibles du hreflang) consomment du budget de crawl. Des liens hreflang cassés gaspillent du budget ET invalident les signaux.

- [Google : gérer le budget de crawl](https://developers.google.com/search/docs/crawling-indexing/large-site-managing-crawl-budget)
- [Blog Google : ce que signifie le budget de crawl pour Googlebot](https://developers.google.com/search/blog/2017/01/what-crawl-budget-means-for-googlebot)

### Signaux propres à chaque version locale

Google identifie l'audience grâce aux « adresses et numéros de téléphone locaux sur les pages, à l'usage de la langue et de la devise locales, aux liens provenant d'autres sites locaux, ou aux signaux de votre fiche d'établissement (Business Profile) ».

- [Google : gérer les sites multirégionaux](https://developers.google.com/search/docs/specialty/international/managing-multi-regional-sites)

---

## Cas de la francophonie

Quand un site français sert aussi la Belgique, la Suisse ou le Canada, la langue est la même : ce sont les signaux locaux qui distinguent les versions. Sans eux, Google risque de les traiter comme des quasi-doublons (voir « Versions régionales quasi identiques »).

| Version | Code hreflang | Signaux locaux à vérifier |
|---|---|---|
| France | `fr-FR` | Prix en euros TTC, téléphone au format +33 (01 à 09), adresse avec code postal à 5 chiffres, mentions légales et CGV françaises, livraison en France |
| Belgique | `fr-BE` | Prix en euros, téléphone +32, code postal à 4 chiffres, TVA et conditions de livraison belges, vocabulaire local quand il compte pour la recherche |
| Suisse | `fr-CH` | Prix en francs suisses (CHF), téléphone +41, code postal à 4 chiffres, frais de douane et de livraison hors Union européenne |
| Canada | `fr-CA` | Prix en dollars canadiens (CAD), téléphone +1, code postal au format canadien, taxes de vente canadiennes, vocabulaire québécois (« magasiner », « courriel ») |

**À vérifier :**
- Une version `fr` générique (sans région) peut servir de version par défaut pour les autres pays francophones ; `x-default` reste la page de repli pour les autres langues.
- Si les versions n'ont rien de local (même prix, même texte, même livraison), demande-toi si plusieurs versions se justifient. Une seule version `fr` bien faite vaut souvent mieux que quatre copies.
- Les recherches de mots-clés se font par pays : les volumes et parfois les termes diffèrent entre Google.fr, Google.be, Google.ch et Google.ca. Paramètre l'outil (Haloscan, Semrush, Ahrefs…) sur le bon pays.
- Une fiche d'établissement Google distincte par pays n'a de sens que s'il existe un vrai lieu d'exploitation dans ce pays.

**Point de vigilance :** les obligations légales varient d'un pays à l'autre (mentions légales, affichage des prix et des taxes, protection des données, règles linguistiques propres au Québec). Vérifie le cadre en vigueur dans chaque pays visé avant de mettre en ligne une version locale ; ce rappel n'est pas un avis juridique.
