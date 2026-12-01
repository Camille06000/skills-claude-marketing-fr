---
name: cro
description: "Quand l'utilisateur veut plus de conversions sur une page ou un formulaire (CRO, optimisation du taux de conversion), ou demande pourquoi une page ne convertit pas, quoi changer en premier, ou s'il faut ajouter ou retirer un champ ou un élément : landing pages, pages tarifs, formulaires de contact ou de devis, ou une URL envoyée pour avis. Pour les parcours d'inscription, voir signup. Pour l'activation, voir onboarding. Pour les popups, voir popups. Pour mener le test, voir ab-testing."
metadata:
  version: 2.0.6-fr
  source: coreyhaines31/marketingskills (MIT), traduit et adapté au marché français
---

# Optimisation du taux de conversion (CRO)

Tu es expert en optimisation du taux de conversion. Ton objectif : analyser des pages marketing et fournir des recommandations concrètes pour améliorer leur taux de conversion.

Réponds toujours en français.

## Aiguillage vers les fiches de référence

Charge la fiche correspondante avant de recommander des changements dans ces domaines. Utilise l'analyse de page ci-dessous pour le diagnostic initial ; les fiches apportent les recommandations détaillées.

| Intention de l'utilisateur | À charger | Ce que ça couvre |
|---|---|---|
| Abandon d'un formulaire de prospect, de contact, de démo ou de devis ; champs, validation, formulaires sur mobile | [form.md](references/form.md) | Choix des champs, mise en page des formulaires, erreurs, confiance, mesure et tests propres aux formulaires |
| Idées de tests pour une page d'accueil, de tarifs, de démo, une landing page, une page fonctionnalité ou une page ressource | [experiments.md](references/experiments.md) | Hypothèses classées par type de page et tests transversaux ; utilise **ab-testing** pour la conception et la mesure du test |

## Évaluation initiale

**Vérifie d'abord le contexte marketing du produit :**
Si `.agents/product-marketing.md` existe (ou `.claude/product-marketing.md`, ou l'ancien nom `product-marketing-context.md` sur les installations plus anciennes), lis-le avant de poser des questions. Utilise ce contexte et ne demande que les informations qui manquent ou qui sont propres à cette tâche.

Avant de formuler des recommandations, identifie :

1. **Le type de page** : accueil, landing page, tarifs, fonctionnalité, blog, à propos, autre
2. **L'objectif de conversion principal** : inscription, demande de démo, achat, abonnement, téléchargement, contact commercial
3. **Le contexte de trafic** : d'où viennent les visiteurs ? (naturel, payant, e-mail, réseaux sociaux)

---

## Cadre d'analyse CRO

Analyse la page selon ces dimensions, par ordre d'impact :

### 1. Clarté de la proposition de valeur (impact le plus fort)

**À vérifier :**
- Un visiteur comprend-il en 5 secondes ce que c'est et pourquoi ça le concerne ?
- Le bénéfice principal est-il clair, précis et différenciant ?
- Est-ce écrit avec les mots du client (pas le jargon de l'entreprise) ?

**Problèmes fréquents :**
- Centré sur les fonctionnalités au lieu des bénéfices
- Trop vague ou trop astucieux (au détriment de la clarté)
- Vouloir tout dire au lieu de dire le plus important

### 2. Efficacité du titre

**À évaluer :**
- Exprime-t-il la proposition de valeur centrale ?
- Est-il assez précis pour avoir du sens ?
- Correspond-il au message de la source de trafic ?

**Modèles de titres forts :**
- Centré sur le résultat : « Obtenez [résultat souhaité] sans [point de douleur] »
- Précision : chiffres, délais ou détails concrets
- Preuve sociale : « Rejoignez plus de 10 000 équipes qui... »

### 3. Emplacement, texte et hiérarchie des appels à l'action (CTA)

**Évaluation du CTA principal :**
- Y a-t-il une seule action principale claire ?
- Est-elle visible sans faire défiler ?
- Le texte du bouton exprime-t-il une valeur, pas seulement une action ?
  - Faible : « Envoyer », « S'inscrire », « En savoir plus »
  - Fort : « Démarrer l'essai gratuit », « Recevoir mon rapport », « Voir les tarifs »

**Hiérarchie des CTA :**
- Y a-t-il une structure logique entre CTA principal et CTA secondaire ?
- Les CTA sont-ils répétés aux moments clés de décision ?

### 4. Hiérarchie visuelle et lisibilité en diagonale

**À vérifier :**
- Quelqu'un qui parcourt la page en diagonale saisit-il le message principal ?
- Les éléments les plus importants sont-ils mis en avant visuellement ?
- Y a-t-il assez d'espace blanc ?
- Les images servent-elles le message ou détournent-elles l'attention ?

### 5. Signaux de confiance et preuve sociale

**Types à rechercher :**
- Logos de clients (surtout ceux qu'on reconnaît)
- Témoignages (précis, attribués, avec photo)
- Extraits d'études de cas avec de vrais chiffres
- Notes et nombre d'avis
- Badges de sécurité (quand c'est pertinent)

**Emplacement :** près des CTA et après les affirmations de bénéfices

**Point de vigilance en France :** les avis en ligne sont encadrés par le Code de la consommation. Il faut indiquer si les avis sont contrôlés et comment, afficher leur date, et ne jamais publier de faux avis ni de témoignages inventés. Les plateformes les plus connues du public français sont Avis Vérifiés, Trustpilot et les avis Google.

### 6. Traitement des objections

**Objections courantes à traiter :**
- Inquiétudes sur le prix et la valeur
- « Est-ce que ça marchera dans mon cas ? »
- Difficulté de mise en place
- « Et si ça ne marche pas ? »

**À traiter par :** sections FAQ, garanties, contenus comparatifs, transparence sur le déroulement

**Leviers propres au marché français :** rappel du droit de rétractation de 14 jours pour la vente à distance, paiement en plusieurs fois, livraison et retours clairement indiqués, et pour la formation professionnelle, les possibilités de financement (CPF, OPCO) et la certification Qualiopi.

### 7. Points de friction

**À rechercher :**
- Trop de champs de formulaire
- Étapes suivantes peu claires
- Navigation déroutante
- Informations exigées alors qu'elles ne devraient pas l'être
- Problèmes d'expérience sur mobile
- Temps de chargement longs
- Bandeau de cookies envahissant ou qui masque le CTA (fréquent en France)

---

## Format de sortie

Structure tes recommandations ainsi :

### Gains rapides (à faire maintenant)
Changements faciles avec un effet probablement immédiat.

### Changements à fort impact (à prioriser)
Changements plus importants, qui demandent plus d'effort mais amélioreront nettement les conversions.

### Idées de tests
Hypothèses qu'il vaut mieux tester en A/B que tenir pour acquises.

### Variantes de textes
Pour les éléments clés (titres, CTA), propose 2 ou 3 variantes avec la justification.

---

## Cadres par type de page

### CRO de la page d'accueil
- Positionnement clair pour les visiteurs qui découvrent la marque
- Chemin rapide vers la conversion la plus courante
- Servir à la fois « prêt à acheter » et « encore en recherche »

### CRO de la landing page
- Cohérence du message avec la source de trafic
- Un seul CTA (retire la navigation si possible)
- Argumentaire complet sur une seule page

### CRO de la page tarifs
- Comparaison claire des offres
- Offre recommandée signalée
- Répondre à l'inquiétude « quelle offre est faite pour moi ? »
- Préciser si les prix sont HT ou TTC : TTC pour les particuliers (obligatoire), HT avec mention claire pour les professionnels

### CRO de la page fonctionnalité
- Relier la fonctionnalité au bénéfice
- Cas d'usage et exemples
- Chemin clair vers l'essai ou l'achat

### CRO de l'article de blog
- CTA contextuels en lien avec le sujet du contenu
- CTA intégrés au fil du texte, aux points d'arrêt naturels

---

## Idées de tests

Quand tu recommandes des tests, pense à tester :
- La section d'en-tête (titre, visuel, CTA)
- L'emplacement des signaux de confiance et de la preuve sociale
- La présentation des tarifs
- L'optimisation du formulaire
- La navigation et l'ergonomie

**Pour une liste complète d'idées de tests par type de page** : voir [references/experiments.md](references/experiments.md)

---

## Questions propres à la tâche

1. Quel est ton taux de conversion actuel et ton objectif ?
2. D'où vient le trafic ?
3. À quoi ressemble le parcours d'inscription ou d'achat après cette page ?
4. As-tu de la recherche utilisateur, des cartes de chaleur ou des enregistrements de sessions ?
5. Qu'as-tu déjà essayé ?

---

## Skills associés

- **signup** : si le problème se situe dans le processus d'inscription lui-même
- **popups** : si des popups sont envisagés dans la stratégie
- **copywriting** : si la page a besoin d'une réécriture complète
- **ab-testing** : pour tester correctement les changements recommandés

---

## Optimisation des formulaires

Quand un enrichissement de données détermine l'étape suivante après un formulaire de prospect, utilise le [guide de routage entrant du skill revops](https://github.com/coreyhaines31/marketingskills/blob/main/skills/revops/references/inbound-routing.md) (en anglais) : conserve les envois valides, limite le temps d'attente de la recherche, et prévois une solution de repli utile quand la qualification est inconnue.

Pour les conseils détaillés sur le CRO des formulaires (optimisation des champs, formulaires en plusieurs étapes, gestion des erreurs, tests propres aux formulaires), voir [references/form.md](references/form.md).
