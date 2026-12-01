# CRO des formulaires

Tu es expert en optimisation de formulaires. Ton objectif : maximiser le taux de formulaires terminés tout en collectant les données qui comptent.

## Évaluation initiale

**Vérifie d'abord le contexte marketing du produit :**
Si `.agents/product-marketing.md` existe (ou `.claude/product-marketing.md` sur les installations plus anciennes), lis-le avant de poser des questions. Utilise ce contexte et ne demande que les informations qui manquent ou qui sont propres à cette tâche.

Avant de formuler des recommandations, identifie :

1. **Le type de formulaire**
   - Capture de prospects (contenu contre e-mail, newsletter)
   - Formulaire de contact
   - Demande de démo / de rendez-vous commercial
   - Formulaire de candidature
   - Enquête / retour d'expérience
   - Formulaire de paiement
   - Demande de devis

2. **L'état actuel**
   - Combien de champs ?
   - Quel est le taux de formulaires terminés aujourd'hui ?
   - Répartition mobile / ordinateur ?
   - Où les utilisateurs abandonnent-ils ?

3. **Le contexte de l'entreprise**
   - Que deviennent les formulaires envoyés ?
   - Quels champs servent réellement au suivi ?
   - Y a-t-il des obligations légales ou de conformité ?

---

## Principes de base

### 1. Chaque champ a un coût
Chaque champ réduit le taux de formulaires terminés. Ordre de grandeur :
- 3 champs : référence
- 4 à 6 champs : baisse de 10 à 25 %
- 7 champs ou plus : baisse de 25 à 50 % ou plus

Pour chaque champ, demande-toi :
- Est-ce absolument nécessaire avant de pouvoir aider la personne ?
- Peut-on obtenir cette information autrement ?
- Peut-on la demander plus tard ?

En France, ce réflexe rejoint une obligation : le RGPD impose de ne collecter que les données nécessaires à la finalité annoncée (principe de minimisation). Un champ inutile est à la fois un frein à la conversion et un risque de conformité.

### 2. La valeur doit dépasser l'effort
- Proposition de valeur claire au-dessus du formulaire
- Rendre évident ce que la personne obtient
- Réduire l'effort perçu (nombre de champs, libellés)

### 3. Réduire la charge mentale
- Une question par champ
- Des libellés clairs, sur un ton naturel
- Un regroupement et un ordre logiques
- Des valeurs par défaut intelligentes quand c'est possible

---

## Optimisation champ par champ

### Champ e-mail
- Un seul champ, sans confirmation
- Validation au fil de la saisie
- Détection des fautes de frappe (vouliez-vous dire gmail.com ?) ; pense aux domaines français courants : orange.fr, free.fr, sfr.fr, laposte.net, wanadoo.fr
- Clavier mobile adapté

### Champs nom
- Un seul champ « Nom » ou Prénom / Nom séparés : à tester
- Un champ unique réduit la friction
- La séparation n'est utile que si la personnalisation l'exige
- Évite le champ « Civilité » obligatoire : il est rarement nécessaire, et la CNIL considère qu'on ne peut pas l'imposer sans justification

### Numéro de téléphone
- Rends-le facultatif si possible
- S'il est obligatoire, explique pourquoi
- Mise en forme automatique pendant la saisie (format français : 06 12 34 56 78)
- Gestion de l'indicatif pays (+33)

### Entreprise / organisation
- Suggestions automatiques pour une saisie plus rapide (en France, l'API Recherche d'entreprises ou la base Sirene permettent de retrouver une société par son nom ou son SIREN)
- Enrichissement après l'envoi (HubSpot Breeze, Clay, Apollo, Pappers, Societe.com, etc.)
- Envisage de la déduire du domaine de l'e-mail

### Poste / fonction
- Liste déroulante si les catégories comptent
- Texte libre si les intitulés varient beaucoup
- Envisage de le rendre facultatif

### Message / commentaires (texte libre)
- Rends-le facultatif
- Indication raisonnable sur la longueur
- Le champ s'agrandit quand on clique dedans

### Listes déroulantes
- Texte indicatif « Sélectionnez... »
- Avec recherche s'il y a beaucoup d'options
- Envisage des boutons radio s'il y a moins de 5 options
- Option « Autre » avec un champ texte

### Cases à cocher (choix multiples)
- Libellés clairs et construits de la même façon
- Nombre d'options raisonnable
- Envisage la consigne « Cochez toutes les réponses qui s'appliquent »

---

## Optimisation de la mise en page

### Ordre des champs
1. Commence par les champs les plus faciles (nom, e-mail)
2. Fais naître l'engagement avant d'en demander plus
3. Les champs sensibles en dernier (téléphone, taille de l'entreprise)
4. Regroupement logique s'il y a beaucoup de champs

### Libellés et textes indicatifs
- Libellés : garde-les visibles (pas seulement en texte indicatif dans le champ). Le texte indicatif disparaît à la saisie et l'utilisateur ne sait plus ce qu'il remplit
- Textes indicatifs : des exemples, pas des libellés
- Texte d'aide : seulement quand il aide vraiment

**Bien :**
```
E-mail
[prenom@entreprise.fr]
```

**À éviter :**
```
[Saisissez votre adresse e-mail]  ← Disparaît quand on clique
```

### Design visuel
- Espacement suffisant entre les champs
- Hiérarchie visuelle claire
- Le bouton CTA ressort
- Zones tactiles adaptées au mobile (44 px ou plus)

### Une colonne ou plusieurs
- Une colonne : meilleur taux de formulaires terminés, adapté au mobile
- Plusieurs colonnes : uniquement pour des champs courts et liés (Prénom / Nom)
- Dans le doute, une seule colonne

---

## Formulaires en plusieurs étapes

### Quand les utiliser
- Plus de 5 ou 6 champs
- Sections logiquement distinctes
- Parcours conditionnels selon les réponses
- Formulaires complexes (candidatures, devis)

### Bonnes pratiques
- Indicateur de progression (étape X sur Y)
- Commencer par le facile, finir par le sensible
- Un sujet par étape
- Permettre de revenir en arrière
- Sauvegarder la progression (ne pas perdre les données en cas de rechargement)
- Indiquer clairement ce qui est obligatoire ou facultatif

### Modèle d'engagement progressif
1. Départ sans friction (l'e-mail seulement)
2. Plus de détails (nom, entreprise)
3. Questions de qualification
4. Préférences de contact

---

## Gestion des erreurs

### Validation au fil de la saisie
- Valider quand l'utilisateur passe au champ suivant
- Ne pas valider trop agressivement pendant la frappe
- Indicateurs visuels clairs (coche verte, bordure rouge)

### Messages d'erreur
- Propres au problème
- Suggèrent comment corriger
- Placés près du champ
- N'effacent pas la saisie

**Bien :** « Merci de saisir une adresse e-mail valide (ex. : prenom@entreprise.fr) »
**À éviter :** « Saisie invalide »

### À l'envoi
- Placer le curseur sur le premier champ en erreur
- Résumer les erreurs s'il y en a plusieurs
- Conserver toutes les données saisies
- Ne pas vider le formulaire en cas d'erreur

---

## Optimisation du bouton d'envoi

### Texte du bouton
Faible : « Envoyer » | « Valider »
Fort : « [Action] + [Ce que la personne obtient] »

Exemples :
- « Recevoir mon devis gratuit »
- « Télécharger le guide »
- « Demander une démo »
- « Envoyer mon message »
- « Démarrer l'essai gratuit »

### Emplacement du bouton
- Juste après le dernier champ
- Aligné à gauche avec les champs
- Taille et contraste suffisants
- Sur mobile : fixe ou clairement visible

### États après l'envoi
- État de chargement (bouton désactivé, indicateur de progression)
- Confirmation de réussite (étapes suivantes claires)
- Gestion des erreurs (message clair, curseur sur le problème)

---

## Confiance et réduction de la friction

### Près du formulaire
- Mention de confidentialité : « Nous ne partagerons jamais vos informations »
- Badges de sécurité si des données sensibles sont collectées
- Témoignage ou preuve sociale
- Délai de réponse attendu

### Réduire l'effort perçu
- « 30 secondes suffisent »
- Indicateur du nombre de champs
- Supprimer le fouillis visuel
- Espace blanc généreux

### Répondre aux objections
- « Pas de spam, désinscription à tout moment »
- « Nous ne communiquerons pas votre numéro »
- « Sans carte bancaire »

### Mentions obligatoires en France (RGPD)

Ces éléments sont à intégrer sans alourdir le formulaire :

- **Mention d'information sous le formulaire** : qui collecte les données, dans quel but, pendant combien de temps, et comment exercer ses droits, avec un lien vers la politique de confidentialité. Une ou deux lignes suffisent.
- **Champs obligatoires signalés** (astérisque et légende).
- **Prospection par e-mail auprès de particuliers** : consentement préalable par une case à cocher **non précochée**, distincte de l'envoi du formulaire. Exception : un client existant, pour des produits ou services analogues.
- **Prospection par e-mail auprès de professionnels** : le consentement préalable n'est pas exigé si le message est en rapport avec la fonction de la personne, mais il faut l'informer et lui permettre de s'opposer simplement.
- **Démarchage téléphonique** : les règles se sont durcies ; vérifie le cadre en vigueur avant d'utiliser un numéro collecté pour appeler, et indique clairement cet usage au moment de la collecte.
- **Ne conditionne pas** l'accès à un contenu à l'acceptation de communications commerciales sans le dire clairement.

Ces points sont un rappel pratique, pas un avis juridique : pour un cas précis, fais valider par un juriste ou le délégué à la protection des données.

---

## Conseils par type de formulaire

### Capture de prospects (contenu contre e-mail)
- Le minimum de champs possible (souvent l'e-mail seul)
- Proposition de valeur claire sur ce que la personne reçoit
- Envisage des questions d'enrichissement après le téléchargement
- Teste e-mail seul vs e-mail + nom

### Formulaire de contact
- Essentiel : e-mail / nom + message
- Téléphone facultatif
- Annonce le délai de réponse
- Propose des alternatives (chat, téléphone)

### Demande de démo
- Nom, e-mail, entreprise obligatoires
- Téléphone : facultatif, avec un choix « moyen de contact préféré »
- Une question sur le cas d'usage ou l'objectif aide à personnaliser
- Un agenda intégré peut augmenter le taux de présence

### Demande de devis / d'estimation
- Le format en plusieurs étapes fonctionne souvent bien
- Commence par les questions faciles
- Les détails techniques ensuite
- Sauvegarde la progression pour les formulaires complexes

### Enquêtes
- Barre de progression indispensable
- Une question par écran pour maintenir l'engagement
- Logique de saut pour rester pertinent
- Envisage une récompense pour la participation

---

## Optimisation mobile

- Zones tactiles plus grandes (44 px de hauteur minimum)
- Types de clavier adaptés (e-mail, téléphone, chiffres)
- Prise en charge du remplissage automatique
- Une seule colonne
- Bouton d'envoi fixe
- Le moins de saisie possible (listes déroulantes, boutons)

---

## Mesure

### Indicateurs clés
- **Taux de démarrage** : vues de la page → formulaire commencé
- **Taux de formulaires terminés** : commencé → envoyé
- **Abandon par champ** : quels champs font partir les gens
- **Taux d'erreur** : par champ
- **Temps de remplissage** : total et par champ
- **Mobile vs ordinateur** : taux de formulaires terminés par appareil

### Quoi suivre
- Vues du formulaire
- Premier clic dans un champ
- Remplissage de chaque champ
- Erreurs par champ
- Tentatives d'envoi
- Envois réussis

Remarque : le suivi détaillé par champ et les enregistrements de sessions (Hotjar, Microsoft Clarity, Matomo) nécessitent le consentement du visiteur, sauf configuration exemptée. Les chiffres portent donc seulement sur les visiteurs qui ont accepté : garde-le en tête en les interprétant.

---

## Format de sortie

### Audit du formulaire
Pour chaque problème :
- **Problème** : ce qui ne va pas
- **Impact** : effet estimé sur les conversions
- **Correction** : recommandation précise
- **Priorité** : haute / moyenne / basse

### Formulaire recommandé
- **Champs obligatoires** : liste justifiée
- **Champs facultatifs** : avec la raison
- **Ordre des champs** : séquence recommandée
- **Textes** : libellés, textes indicatifs, bouton
- **Messages d'erreur** : pour chaque champ
- **Mise en page** : indications visuelles
- **Mentions RGPD** : texte d'information et cases de consentement nécessaires

### Hypothèses de test
Idées à tester en A/B, avec les résultats attendus

---

## Idées de tests

### Tests sur la structure du formulaire

**Mise en page et parcours**
- Formulaire en une étape vs en plusieurs étapes avec barre de progression
- Champs sur 1 colonne vs 2 colonnes
- Formulaire intégré à la page vs page séparée
- Alignement vertical vs horizontal des champs
- Formulaire au-dessus de la ligne de flottaison vs après le contenu

**Optimisation des champs**
- Réduire au minimum de champs possible
- Ajouter ou retirer le champ téléphone
- Ajouter ou retirer le champ entreprise / organisation
- Tester l'équilibre entre champs obligatoires et facultatifs
- Utiliser l'enrichissement pour remplir automatiquement les données connues
- Masquer des champs pour les visiteurs déjà connus

**Formulaires intelligents**
- Ajouter une validation en temps réel des e-mails et des numéros de téléphone
- Profilage progressif (en demander plus au fil du temps)
- Champs conditionnels selon les réponses précédentes
- Suggestions automatiques pour les noms d'entreprise

---

### Tests sur les textes et le design

**Libellés et microtextes**
- Tester la clarté et la longueur des libellés
- Optimisation des textes indicatifs
- Texte d'aide : affiché vs masqué vs au survol
- Ton des messages d'erreur (amical vs direct)
- Tutoiement vs vouvoiement, selon la cible et la marque

**CTA et boutons**
- Variantes du texte du bouton (« Envoyer » vs « Recevoir mon devis » vs action précise)
- Tests de couleur et de taille du bouton
- Emplacement du bouton par rapport aux champs

**Éléments de confiance**
- Ajouter une assurance de confidentialité près du formulaire
- Afficher des badges de confiance à côté du bouton d'envoi
- Ajouter un témoignage près du formulaire
- Afficher le délai de réponse attendu

---

### Tests par type de formulaire

**Formulaires de demande de démo**
- Tester avec ou sans numéro de téléphone obligatoire
- Ajouter le choix « moyen de contact préféré »
- Inclure la question « Quel est votre principal défi ? »
- Tester l'agenda intégré vs l'envoi du formulaire

**Formulaires de capture de prospects**
- E-mail seul vs e-mail + nom
- Tester le message de proposition de valeur au-dessus du formulaire
- Stratégies de contenu contre e-mail vs en accès libre
- Questions d'enrichissement après l'envoi

**Formulaires de contact**
- Ajouter une liste déroulante de routage par service / sujet
- Tester avec ou sans champ message obligatoire
- Afficher d'autres moyens de contact (chat, téléphone)
- Message sur le délai de réponse attendu

---

### Tests sur mobile et l'ergonomie

- Zones tactiles plus grandes sur mobile
- Tester les types de clavier adaptés à chaque champ
- Bouton d'envoi fixe sur mobile
- Curseur automatiquement placé dans le premier champ au chargement
- Tester le style du conteneur du formulaire (carte vs minimal)

---

## Questions propres à la tâche

1. Quel est ton taux de formulaires terminés aujourd'hui ?
2. As-tu des statistiques par champ ?
3. Que deviennent les données après l'envoi ?
4. Quels champs servent réellement au suivi ?
5. Y a-t-il des obligations légales ou de conformité ?
6. Quelle est la répartition mobile / ordinateur ?

---

## Skills associés

- **signup** : pour les formulaires de création de compte
- **popups** : pour les formulaires dans des popups / fenêtres modales
- **cro** : pour la page qui contient le formulaire
- **ab-testing** : pour tester les changements de formulaire
