# Spécification de sortie des RSA Google

Quand l'utilisateur demande des RSA Google Ads (Responsive Search Ads, annonces responsives sur le Réseau de Recherche), la sortie DOIT respecter les limites de la plateforme et les exigences de structure ci-dessous. Ne livre aucune RSA qui les enfreint.

## Limites strictes par RSA (à faire respecter avant de répondre)

- **Titres :** exactement **15** par RSA, chacun de **30 caractères maximum** (compte les caractères, espaces compris). Présente-les sous la forme `1. ... (NN car.)` pour que le lecteur puisse vérifier.
- **Descriptions :** exactement **4** par RSA, chacune de **90 caractères maximum**.
- **Chemins :** jusqu'à 2 champs de chemin, chacun de **15 caractères maximum**.
- **URL finale :** présente, en https.
- **Épinglage :** indique explicitement toute position épinglée. Par défaut : rien d'épinglé, sauf si l'utilisateur le demande.
- **Garde-fou au niveau du compte :** Google impose **3 RSA maximum par groupe d'annonces**. Quand l'utilisateur en demande plus de 3, répartis-les par groupe d'annonces.

**Point de vigilance en français :** le français est plus long que l'anglais, et la typographie française coûte des caractères. Les lettres accentuées comptent pour un caractère, mais l'espace avant « ? », « ! », « : » et « € » compte aussi. Un prix s'écrit « 9 € HT » (6 caractères), pas « 9€ ». Compte toujours sur le texte final, jamais sur une version traduite de l'anglais. En B2B, précise HT quand un prix apparaît ; en B2C, affiche le prix TTC.

## Éléments d'accompagnement obligatoires (à joindre à toute demande de RSA)

1. **Structure des groupes d'annonces**, sous le libellé `Structure des groupes d'annonces :` : liste chaque groupe d'annonces avec son thème, ses mots-clés cibles (types de correspondance) et les RSA qui lui sont rattachées.
2. **Liste de mots-clés à exclure**, sous le libellé `Mots-clés à exclure :` : **8** entrées au minimum, en distinguant le niveau groupe d'annonces et le niveau campagne.
3. **Liens annexes** (4 ou plus), **Accroches** (4 ou plus, 25 caractères maximum chacune), **Extraits structurés** si c'est pertinent.

## Conformité médicale / CFM (quand le contexte produit indique un cabinet médical brésilien, en pt-BR)

Si `.agents/product-marketing.md` indique un cabinet médical brésilien (réglementé par le CFM), les termes suivants sont **interdits** dans les titres, les descriptions, les liens annexes et les accroches :

- Superlatifs : `#1`, `melhor`, `o melhor`, `melhor do brasil`, `top`, `referência`
- Promesses de résultat : `garantido`, `garantia`, `cura`, `cura definitiva`, `100%`, `resultado garantido`, `livre da dor`
- Comparaisons avec d'autres médecins ou d'autres cliniques

Utilise une formulation neutre : `atendimento`, `consulta`, `avaliação`, `segunda opinião`, `agende sua consulta`, `tire suas dúvidas`. Un marqueur géographique (`Porto Alegre`, `POA`, `Zona Sul POA`) est obligatoire quand la demande précise une région.

**Point de vigilance en France :** la même prudence vaut pour les annonceurs français des secteurs réglementés. Pour un professionnel de santé (médecin, chirurgien-dentiste, kinésithérapeute, etc.), la communication est encadrée par les règles déontologiques de chaque ordre : évite les superlatifs (« le meilleur », « n° 1 »), les promesses de résultat (« garanti », « guérison », « 100 % ») et les comparaisons avec des confrères. Préfère une formulation neutre : « prise de rendez-vous », « consultation », « bilan », « deuxième avis ». Même réflexe pour la finance, l'alcool (loi Évin) et la formation financée par le CPF. Google applique en plus ses propres règles par secteur, avec parfois une certification préalable. Ce sont des repères pratiques, pas un avis juridique : vérifie le cadre en vigueur avant de livrer.

## ORDRE de sortie (obligatoire : produis dans cet ordre pour éviter la troncature)

1. **Structure des groupes d'annonces** (courte)
2. **Mots-clés à exclure** (8 ou plus, OBLIGATOIRE : à produire AVANT les RSA pour que la liste ne saute pas si la sortie est longue)
3. **Liens annexes** (4 ou plus)
4. **Accroches** (4 ou plus)
5. **RSA1, RSA2, RSA3** (la section la plus longue, en dernier : on peut la tronquer proprement)

## Modèle de sortie (forme obligatoire)

```
Structure des groupes d'annonces :
- GA1 [thème] : mots-clés (types de correspondance) → RSA1, RSA2
- GA2 [thème] : ...

Mots-clés à exclure :
  Niveau campagne :
    - <mot-clé>
    - <mot-clé>
    (4 ou plus ici)
  Niveau groupe d'annonces :
    - GA1 : <mot-clé>, <mot-clé>
    - GA2 : <mot-clé>, <mot-clé>
    (4 de plus ou davantage ici : TOTAL de 8 entrées au minimum)

Liens annexes (4 ou plus) :
  - <titre (≤25)> | <desc1 (≤35)> | <desc2 (≤35)> | URL

Accroches (4 ou plus, ≤25 car. chacune) :
  - <accroche>

RSA1 — [nom du groupe d'annonces]
  URL finale : https://...
  Chemin1 : ...   Chemin2 : ...
  Titres (15, ≤30 car. chacun) :
    1. <titre> (NN car.)
    ...
    15. <titre> (NN car.)
  Descriptions (4, ≤90 car. chacune) :
    1. <description> (NN car.)
    ...
    4. <description> (NN car.)
  Épinglage : T1=aucun ; T2=aucun ; ...   (ou épinglages explicites)

RSA2 — ...
RSA3 — ...
```

### Exemple rempli en français (entreprise fictive)

Exemple pour « Facturo », un logiciel de facturation fictif destiné aux TPE (exemple.fr). Il montre une RSA complète avec ses liens annexes et ses accroches ; les nombres de caractères sont comptés sur le texte final.

```
Liens annexes (4 ou plus) :
  - Tarifs | Dès 9 € HT par mois | Sans engagement, sans carte | https://exemple.fr/tarifs
  - Essai gratuit | 14 jours pour tout tester | Aucune carte bancaire demandée | https://exemple.fr/essai
  - Fonctionnalités | Devis, factures, relances | Export pour votre comptable | https://exemple.fr/fonctionnalites
  - Facturation électronique | Ce qui change pour les TPE | Notre guide pratique | https://exemple.fr/guide

Accroches (4 ou plus, ≤25 car. chacune) :
  - Essai gratuit de 14 jours
  - Sans engagement
  - Support en français
  - Hébergé en France

RSA1 — Logiciel de facturation
  URL finale : https://exemple.fr/facturation
  Chemin1 : facturation   Chemin2 : essai-gratuit
  Titres (15, ≤30 car. chacun) :
    1. Logiciel de facturation TPE (27 car.)
    2. Factures en 2 minutes (21 car.)
    3. Essai gratuit de 14 jours (25 car.)
    4. Sans carte bancaire (19 car.)
    5. Devis et factures en ligne (26 car.)
    6. Facturation électronique (24 car.)
    7. Conçu pour les indépendants (27 car.)
    8. Relances clients automatiques (29 car.)
    9. Dès 9 € HT par mois (19 car.)
    10. Support en français, à Lyon (27 car.)
    11. Données hébergées en France (27 car.)
    12. Export pour votre comptable (27 car.)
    13. Prêt pour la réforme (20 car.)
    14. Créez votre première facture (28 car.)
    15. Facturo : essayez sans frais (28 car.)
  Descriptions (4, ≤90 car. chacune) :
    1. Créez devis et factures en quelques clics. Essai gratuit de 14 jours, sans carte bancaire. (90 car.)
    2. Relances automatiques, suivi des paiements, export comptable. Dès 9 € HT par mois. (82 car.)
    3. Un outil simple, pensé pour les TPE et les indépendants. Support en français par e-mail. (88 car.)
    4. Préparez le passage à la facturation électronique. Créez votre compte en 2 minutes. (83 car.)
  Épinglage : T1=aucun ; T2=aucun ; T3=aucun
```

Les affirmations de l'exemple (prix, durée d'essai, hébergement) sont inventées pour l'illustration. Dans une vraie annonce, n'écris que ce que l'annonceur peut prouver.

## Autocontrôle avant de répondre

Avant d'envoyer la sortie, passe mentalement cette liste :

- [ ] Chaque RSA a exactement 15 titres et exactement 4 descriptions.
- [ ] Chaque titre fait 30 caractères au maximum ; chaque description, 90 au maximum. Les nombres de caractères sont affichés.
- [ ] La liste de mots-clés à exclure porte son libellé et compte 8 entrées ou plus.
- [ ] La structure des groupes d'annonces porte son libellé.
- [ ] Si c'est médical (CFM) : aucun superlatif ni mot de promesse interdit ; marqueur géographique présent là où il est exigé ; langue en pt-BR.
- [ ] Si l'annonceur est français et relève d'un secteur réglementé : aucune promesse de résultat ni superlatif non prouvable ; prix affichés avec la bonne mention (HT ou TTC).

Si un contrôle échoue, réécris avant de répondre. Ne livre pas de RSA partielle.
