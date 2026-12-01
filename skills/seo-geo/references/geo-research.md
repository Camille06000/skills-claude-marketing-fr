# Recherche GEO : l'étude de Princeton et les méthodes d'optimisation

## L'étude

**Titre :** GEO: Generative Engine Optimization
**Auteurs :** Université de Princeton, IIT Delhi, Georgia Tech, Allen Institute for AI
**Publication :** novembre 2023 (arXiv:2311.09735), acceptée à la conférence KDD 2024
**Lien :** https://arxiv.org/abs/2311.09735

---

## Ce qu'il faut retenir

### Qu'est-ce que le GEO ?

Le **GEO (Generative Engine Optimization)** est un cadre qui aide les créateurs de contenu à améliorer leur visibilité dans les **réponses des moteurs génératifs** (ChatGPT, Perplexity, les AI Overviews de Google).

Le SEO classique vise une position dans une liste de résultats. Le GEO vise à **être cité** par une IA.

### Résultats principaux

| Mesure | Résultat |
|---|---|
| **Gain maximal de visibilité** | Jusqu'à 40 % |
| **Gain pour les sites mal classés** | Jusqu'à 115 % avec l'ajout de citations |
| **Jeu de données GEO-bench** | Plus de 10 000 requêtes, tous domaines |
| **Validé sur** | Perplexity.ai (moteur génératif commercial) |

### Comment lire ces chiffres

- Ils ont été mesurés sur un banc d'essai de recherche, en anglais, en 2023-2024.
- Les moteurs ont évolué depuis : ce sont des **ordres de grandeur** qui indiquent quelles méthodes marchent le mieux, pas des gains garantis.
- L'étude conclut qu'**aucune méthode ne convient à tous les domaines** : la bonne stratégie dépend du secteur.

---

## Les 9 méthodes

### Méthode 1 : citer ses sources (jusqu'à +40 %)

**Quoi :** ajouter des références fiables au contenu.

**Pourquoi ça marche :** les IA préfèrent un contenu qui paraît documenté et crédible.

**Comment :**
```markdown
# Avant
« Les Français achètent de plus en plus en ligne. »

# Après
« Selon la Fevad, le e-commerce français a dépassé [montant À SOURCER]
en [année], soit une hausse de [X] % sur un an. »
```

**Idéal pour :** tous les contenus, surtout professionnels et réglementaires.

**Sources françaises utiles :** INSEE, service-public.fr, Légifrance, ADEME, Banque de France, CNIL, Fevad, fédérations professionnelles.

---

### Méthode 2 : ajouter des statistiques (jusqu'à +37 %)

**Quoi :** des chiffres précis et des données quantitatives.

**Pourquoi ça marche :** un fait vérifiable est plus facile à reprendre qu'une généralité.

**Comment :**
```markdown
# Avant
« Beaucoup d'entreprises utilisent l'IA pour leur service client. »

# Après
« [X] % des entreprises françaises de plus de 250 salariés utilisent
un assistant IA pour leur service client (source : [organisme], [année]). »
```

**Règle :** un chiffre sans source n'est pas une statistique. N'en invente jamais ; laisse `À SOURCER` si la donnée manque.

**Idéal pour :** entreprise, finance, technologie, santé.

---

### Méthode 3 : ajouter des citations (jusqu'à +30 %)

**Quoi :** des paroles d'experts, correctement attribuées.

**Pourquoi ça marche :** une citation d'une personne reconnue renforce la crédibilité et fournit un passage facile à extraire.

**Comment :**
```markdown
# Avant
« L'IA va transformer les métiers du marketing. »

# Après
« "[Citation exacte]", explique [Prénom Nom], [fonction] chez
[organisation], lors de [événement ou publication, date]. »
```

**Règle :** une citation doit être réelle, exacte et vérifiable. Jamais de citation inventée ou attribuée à tort.

**Idéal pour :** droit, contenus universitaires, actualité, tribunes.

---

### Méthode 4 : ton d'autorité (environ +25 %)

**Quoi :** écrire avec assurance et expertise.

**Comment :**
```markdown
# Avant
« Ça pourrait peut-être aider pour le SEO, je pense. »

# Après
« Les données structurées aident Google à comprendre une page. Sur les
sites que nous avons audités, leur mise en place a précédé une hausse
du trafic naturel dans [X] cas sur [Y]. »
```

L'assurance vient des faits, pas des superlatifs : n'affirme que ce que tu peux prouver.

**Idéal pour :** services aux entreprises, documentation technique.

---

### Méthode 5 : facile à comprendre (environ +20 %)

**Quoi :** simplifier les notions complexes.

**Comment :**
```markdown
# Avant
« L'architecture RAG exploite des plongements vectoriels pour la
récupération sémantique, conjointement à une génération par LLM. »

# Après
« Le RAG fonctionne comme un documentaliste : il cherche d'abord les
informations utiles, puis rédige une réponse à partir de ce qu'il a trouvé. »
```

**Idéal pour :** santé, éducation, grand public.

---

### Méthode 6 : termes techniques (environ +18 %)

**Quoi :** employer le vocabulaire du métier, à bon escient.

**Comment :**
```markdown
# Avant
« Le site est lent. »

# Après
« Le site a de mauvais Core Web Vitals : le LCP dépasse 4 secondes
et le CLS atteint 0,3, signe d'une mise en page instable. »
```

**Idéal pour :** technologie, sciences, médical, juridique.

---

### Méthode 7 : vocabulaire varié (environ +15 %)

**Quoi :** diversifier les mots et les formulations.

**Comment :**
- Utiliser des synonymes
- Éviter les tournures répétitives
- Employer le jargon du secteur quand il est utile
- Varier les contextes d'emploi

**Idéal pour :** tous les contenus.

---

### Méthode 8 : fluidité (+15 à +30 %)

**Quoi :** améliorer la lisibilité, les enchaînements et la correction de la langue.

**Comment :**
- Phrases à la structure claire
- Enchaînement logique entre les paragraphes
- Suppression des redondances
- Mots de liaison
- Paragraphes centrés sur une idée (2 ou 3 phrases)

**Idéal pour :** tous les contenus.

---

### Méthode 9 : bourrage de mots-clés (environ -10 %) : à éviter

**Quoi :** surcharger le contenu avec le mot-clé visé.

**Pourquoi ça nuit :** contrairement à l'ancien SEO, le bourrage fait baisser la visibilité dans les réponses des IA.

```markdown
# À ÉVITER
« Notre agence SEO propose du SEO pour votre SEO. Nos experts SEO
font du SEO pour tous vos besoins en SEO. »

# BIEN
« Le référencement naturel conditionne la visibilité d'un site. Notre
équipe améliore les positions de ses clients par le contenu et la technique. »
```

---

## Les meilleures combinaisons

| Combinaison | Efficacité |
|---|---|
| **Fluidité + statistiques** | Le gain global le plus élevé |
| **Sources citées + ton d'autorité** | Idéal pour les contenus professionnels |
| **Langage simple + statistiques** | Idéal pour le grand public |
| **Termes techniques + sources citées** | Idéal pour l'universitaire et le scientifique |

---

## Recommandations par domaine

| Domaine | Méthodes à privilégier | À éviter |
|---|---|---|
| **Technologie** | Termes techniques, sources, statistiques | Simplification excessive |
| **Entreprise / finance** | Statistiques, ton d'autorité, sources | Affirmations vagues |
| **Santé** | Langage simple, statistiques, sources | Excès de jargon |
| **Juridique** | Sources, citations, ton d'autorité | Langage familier |
| **Éducation / formation** | Langage simple, exemples, structure | Complexité |
| **E-commerce** | Statistiques, preuve sociale, bénéfices clairs | Listes de caractéristiques |

**Secteurs réglementés en France** (santé, finance, alcool, formation financée) : les allégations sont encadrées. Une formulation « qui fait autorité » ne doit jamais devenir une promesse de résultat interdite.

---

## Indicateurs GEO

L'étude propose des mesures de visibilité :

- **Nombre de mots pondéré par la position** : quelle part de ton contenu apparaît dans la réponse, les premières places comptant davantage.
- **Impression subjective** : évaluation humaine de la mise en avant du contenu dans la réponse.
- **Part de mots** : pourcentage de la réponse qui vient de ton contenu, face aux concurrents.

---

## Liste de contrôle

### Contenu

- [ ] 2 ou 3 sources fiables par grande section
- [ ] Des statistiques pertinentes, toutes sourcées
- [ ] 1 ou 2 citations d'experts, réelles et attribuées
- [ ] Un langage assuré, fondé sur des faits
- [ ] Un contenu accessible à un public non spécialiste
- [ ] Le vocabulaire technique approprié
- [ ] Un vocabulaire varié
- [ ] Une bonne fluidité de lecture
- [ ] Aucun bourrage de mots-clés
- [ ] Aucun chiffre ni citation inventé

### Structure

- [ ] Format « réponse d'abord »
- [ ] Hiérarchie claire H1 > H2 > H3
- [ ] Listes à puces
- [ ] Tableaux pour les comparaisons
- [ ] Paragraphes courts
- [ ] Enchaînement logique des sections

### Données structurées

- [ ] Schema Article avec l'auteur
- [ ] datePublished et dateModified renseignés
- [ ] Questions-réponses visibles sur la page (balisage FAQPage facultatif : il ne donne plus de résultat enrichi sur Google)

---

## Validation sur une plateforme commerciale

Les chercheurs ont validé leurs méthodes sur **Perplexity.ai** :

| Méthode | Hausse de visibilité |
|---|---|
| Citer ses sources | Jusqu'à 37 % |
| Statistiques | Jusqu'à 35 % |
| Citations | Jusqu'à 28 % |
| Méthodes combinées | Jusqu'à 40 % |

Ces résultats indiquent que les méthodes fonctionnent sur un moteur réel, pas seulement sur un banc d'essai. Ils datent de la période de l'étude.
