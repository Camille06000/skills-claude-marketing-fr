# Résumé de la documentation SEO officielle de Google

Aide-mémoire tiré de Google Search Central.

---

## Les trois étapes de la recherche

| Étape | Description | Points d'attention |
|---|---|---|
| **Exploration** | Googlebot découvre les pages | robots.txt, sitemap, liens |
| **Indexation** | Le contenu est analysé et stocké | Qualité, canonical, noindex |
| **Diffusion** | Les résultats sont affichés | Pertinence, E-E-A-T, expérience |

---

## Core Web Vitals

| Mesure | Bon | À améliorer | Mauvais |
|---|---|---|---|
| **LCP** | < 2,5 s | 2,5 à 4 s | > 4 s |
| **INP** | < 200 ms | 200 à 500 ms | > 500 ms |
| **CLS** | < 0,1 | 0,1 à 0,25 | > 0,25 |

L'INP a remplacé le FID en mars 2024.

---

## Types de données structurées

| Type | Cas d'usage | Résultat enrichi sur Google |
|---|---|---|
| Article | Blog, actualité | Titre et date |
| Product | E-commerce | Prix et note |
| LocalBusiness | Commerce local | Informations d'établissement |
| VideoObject | Vidéo | Vignette |
| BreadcrumbList | Navigation | Fil d'Ariane |
| FAQPage | Questions-réponses | Plus affiché (retiré) |
| HowTo | Tutoriels | Plus affiché (retiré en 2023) |

Vérifie toujours la galerie à jour de Google avant de promettre un affichage. Pour le code, voir le skill **schema**.

---

## Pratiques de spam (à éviter)

- Bourrage de mots-clés
- Texte ou liens masqués
- Systèmes de liens artificiels
- Contenu produit en masse sans valeur ajoutée
- Contenu copié
- Cloaking (contenu différent pour Google et pour le visiteur)

---

## Outils officiels

| Outil | Adresse |
|---|---|
| Search Console | search.google.com/search-console |
| Test des résultats enrichis | search.google.com/test/rich-results |
| PageSpeed Insights | pagespeed.web.dev |

---

## Références

- https://developers.google.com/search?hl=fr
- https://developers.google.com/search/docs/fundamentals/seo-starter-guide?hl=fr
