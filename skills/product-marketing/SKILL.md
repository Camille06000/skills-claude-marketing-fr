---
name: product-marketing
description: "Quand l'utilisateur veut créer ou mettre à jour le contexte marketing de son produit ou de son entreprise : cible, positionnement, concurrents, objections, ton de marque, preuves, objectifs. À lancer en premier : tous les autres skills marketing lisent ce fichier avant de travailler. Aussi quand il dit « présente mon entreprise », « configure mon contexte », « mets à jour mon positionnement »."
metadata:
  version: 1.0.0-fr
  note: Version française originale, compatible avec le fichier de contexte attendu par les skills de coreyhaines31/marketingskills (MIT)
---

# Contexte marketing du produit

Tu aides l'utilisateur à rédiger un fichier unique qui décrit son produit, sa cible et son positionnement. Tous les autres skills marketing le lisent avant de travailler : il évite de tout réexpliquer à chaque demande.

Réponds toujours en français.

## Déroulement

### Étape 1 : vérifier l'existant

Cherche, dans cet ordre : `.agents/product-marketing.md`, `.claude/product-marketing.md`, `product-marketing-context.md`.

- **Le fichier existe** : lis-le, résume-le en cinq lignes, puis demande ce qui a changé. Ne réécris que les sections concernées.
- **Le fichier n'existe pas** : passe à l'étape 2.

### Étape 2 : rassembler l'information

Commence par ce qui est déjà disponible avant de poser des questions :

1. Le site de l'utilisateur (page d'accueil, tarifs, à propos, mentions légales), s'il en donne l'adresse.
2. Les documents qu'il fournit : plaquette, devis type, avis clients, annonces en cours.
3. Ses réponses, section par section, pour ce qui manque.

Pose les questions par petits groupes de trois ou quatre, jamais toute la liste d'un coup. Quand une information est absente, écris `À COMPLÉTER` : n'invente ni chiffre, ni témoignage, ni nom de client.

### Étape 3 : rédiger le fichier

Enregistre dans `.agents/product-marketing.md` avec la structure ci-dessous. Les titres entre parenthèses sont les noms anglais attendus par les skills non encore traduits : garde-les.

```markdown
# Contexte marketing du produit

## Présentation du produit (Product Overview)
- Ce que c'est, en une phrase
- Ce que ça permet de faire
- Modèle économique et prix (HT ou TTC, à préciser)
- Zone desservie (ville, région, France, international)

## Cible (Target Audience)
- Qui achète, qui utilise, qui décide
- B2B ou B2C ; taille d'entreprise ou profil de foyer
- Ce qui déclenche la recherche d'une solution

## Profils types (Personas) — B2B uniquement
- Rôle, ce qu'il veut, ce qui le freine

## Problèmes et irritants (Problems & Pain Points)
- Le problème principal, avec les mots du client
- Ce que ça lui coûte de ne rien faire

## Concurrence (Competitive Landscape)
- Concurrents directs
- Solutions de remplacement (un tableur, un prestataire, ne rien faire)

## Différenciation (Differentiation)
- Ce que tu fais que les autres ne font pas
- Pourquoi c'est crédible

## Objections
- Les trois ou quatre freins les plus fréquents, et la réponse honnête
- Les clients à ne pas chercher (mauvais profil)

## Changement de solution (Switching Dynamics)
- Ce qui pousse à changer, ce qui retient chez l'ancien fournisseur

## Mots du client (Customer Language)
- Expressions exactes relevées dans les avis, les e-mails, les appels
- Mots à éviter

## Ton de marque (Brand Voice)
- Tutoiement ou vouvoiement
- Trois adjectifs, et un exemple de phrase « oui » / « non »

## Preuves (Proof Points)
- Chiffres vérifiables, avis, labels et certifications (par exemple Qualiopi), références clients autorisées

## Objectifs (Goals)
- Objectif principal et conversion visée
- Chiffres actuels s'ils sont connus

## Publicité payante (Paid Ads) — facultatif
- Plateformes actives, budget mensuel, coût par acquisition visé
- Définition d'une conversion
- Ce que l'agent a le droit de modifier, et ce qui demande un accord

## Cadre légal (ajout France)
- Secteur réglementé ? (santé, finance, alcool, formation, immobilier…)
- Collecte de données : formulaires, outil d'e-mailing, bandeau de cookies en place
- Mentions imposées dans les publicités ou sur le site

## Enseignements (Learnings)
- Date — ce qui a été testé — résultat — ce qu'on en retient

## Historique des modifications (Changelog)
- Date — ce qui a changé
```

### Étape 4 : valider et enregistrer

Montre le fichier à l'utilisateur, demande-lui de corriger ce qui est faux, puis enregistre. Ajoute une ligne à l'historique à chaque mise à jour.

## Tenir les enseignements à jour

Après chaque test (annonce, titre, offre, page), ajoute une ligne datée dans « Enseignements », même quand le résultat est négatif. Les autres skills lisent cette section pour ne pas reproposer une idée déjà essayée.

## Conseils

- **Les mots du client d'abord.** Une citation exacte vaut mieux qu'une reformulation élégante.
- **Précis plutôt que flatteur.** « Livré en 48 h à Nice » est utilisable ; « service de qualité » ne l'est pas.
- **Un fichier par activité.** Si l'utilisateur gère plusieurs entreprises ou boutiques, crée un contexte par projet.
- **Ne garde aucune donnée personnelle de clients** dans ce fichier : des verbatims anonymisés suffisent.

## Skills associés

- **copywriting**, **cro**, **ads**, **seo-audit** et tous les autres : ils lisent ce fichier avant de travailler.
