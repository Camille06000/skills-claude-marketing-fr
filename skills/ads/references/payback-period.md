# Budgéter avec le délai de récupération (Payback Period)

Le filtre à passer avant toute décision de canal : **est-ce que j'ai les moyens de ce canal ?** La publicité doit être **déterministe** : 1 € investi, plus de 1 € récupéré, dans un délai que tu peux nommer. Le délai de récupération (Payback Period) sert à fixer ce délai.

## D'abord, enterrer le ratio LTV:CAC

**Le ratio LTV:CAC est un indicateur inutile, souvent destructeur.** Il a l'air rigoureux et il ment la plupart du temps. Quatre défauts :

1. **Il suppose que tous les clients partent.** La LTV prévoit une fin pour chaque compte. Tes meilleurs clients ne partent pas : ils grossissent. Un indicateur qui écrit d'avance la nécrologie de tout le monde sous-évalue ta base réelle.
2. **Il suppose que le churn est réparti dans le temps.** Ce n'est pas le cas. Les données de Baremetrics montrent que **le churn est plus fort pendant les 3 premiers mois que sur n'importe quelle autre période** : il est concentré au début, pas lissé. La LTV moyennée étale ce pic en une moyenne plate et cache le vrai risque (et le vrai calcul de récupération).
3. **Il cache les écarts entre offres derrière un ARPU moyen.** Une offre à 9 €/mois et une offre à 999 €/mois se retrouvent fondues dans un chiffre qui ne décrit ni l'une ni l'autre. Les canaux, les créas et le délai de récupération qui marchent pour l'acheteur à 9 € n'ont rien à voir avec ceux de l'acheteur à 999 €. Mais le LTV:CAC moyen dit « 3:1, tout va bien », et tu développes la mauvaise chose.
4. **Il ignore le décalage du revenu.** Essais gratuits, offres gratuites et cycles de vente longs font que l'argent arrive des semaines ou des mois après la dépense d'acquisition. Le LTV:CAC traite l'acquisition et le revenu comme simultanés. Ils ne le sont pas. C'est dans cet écart que les startups tombent à court de trésorerie.

Un LTV:CAC « sain » de 3:1 peut reposer sur un canal qui te met en faillite, parce que le ratio ne demande jamais *quand la trésorerie revient*.

## Le remplaçant : le délai de récupération

**Ratio sur le chiffre d'affaires seul = CAC / ARPU mensuel.** Pour mesurer la récupération du coût d'acquisition, utilise le **délai de récupération sur marge brute = CAC / (ARPU mensuel × marge brute)**, la marge brute étant exprimée en fraction. Le ratio sur le chiffre d'affaires seul suppose une marge brute de 100 % : il laisse de côté les coûts de service. Voir [la définition du CAC payback](https://chartmogul.com/saas-metrics/cac-payback/) (en anglais).

Le ratio simplifié s'exprime en **mois** et suppose une marge brute mensuelle stable, sans churn ni délai d'encaissement. **Une cible de 3 à 12 mois est un repère de planification.** Choisis ta cible à partir de ta trésorerie disponible (runway), de tes marges et de la récupération observée par cohorte ; un ratio plus court ou plus long ne suffit pas, à lui seul, à justifier un changement de budget.

Comme il se calcule par cohorte et par offre (et non en moyenne), il met au jour exactement ce que le LTV:CAC cache.

**Point de vigilance en France :** fais tous les calculs **hors taxes**. L'ARPU et la marge brute se calculent sur le chiffre d'affaires HT : la TVA collectée n'est pas un revenu. En B2C, où les prix sont affichés TTC, repars du prix HT avant de calculer. Les dépenses publicitaires se comptent aussi HT quand l'entreprise récupère la TVA.

### Exemple chiffré : même CAC, délais de récupération très différents

Prenons un canal où **acquérir un client coûte 300 €** (CAC = 300 €). Le tableau ci-dessous porte sur le chiffre d'affaires seul, avant coûts de service et churn ; c'est une comparaison, pas une autorisation de monter le budget :

| Offre | ARPU (mensuel, HT) | Ratio sur CA seul = CAC / ARPU | Verdict |
|------|---------------|----------------------|---------|
| Starter | 9 € | 300 / 9 = **33,3 mois** | Ne finance pas d'acquisition payante pour cette offre. 33,3 mois avant coûts et churn, et davantage une fois la marge prise en compte. |
| Pro | 99 € | 300 / 99 = **3,0 mois** | Vérifie d'abord la marge. À 80 % de marge brute, c'est 3,8 mois ; à 20 %, c'est 15,2 mois, trop lent pour passer à l'échelle. |
| Entreprise | 999 € | 300 / 999 = **0,3 mois** | Passe à l'échelle, après avoir confirmé le moment où l'argent est réellement encaissé (factures annuelles, paiement à 60 jours). |

Un même CAC ne signifie pas une même capacité à payer. À 20 % de marge brute, l'offre à 99 € demande 300 / (99 × 0,20) = **15,2 mois** avant même le churn, malgré son ratio de 3,0 mois sur le chiffre d'affaires seul. Compare les offres séparément et vérifie les coûts de service avant de valider un budget.

En pratique : calcule la récupération **par offre (ou par cohorte)** à partir de la marge, de la rétention et du calendrier d'encaissement mesurés. Utilise la cible de 3 à 12 mois comme une hypothèse de planification à comparer à ta trésorerie disponible, pas comme une règle de validation universelle.

## Récupération par cohorte : tenir compte du moment où le churn arrive

`CAC / (ARPU × rétention annuelle)` n'est pas un délai de récupération actualisé. Un pourcentage unique de rétention en fin d'année ne permet pas de retrouver le chemin de récupération mois par mois. L'actualisation au sens financier exige un taux d'actualisation explicite ; la rétention, elle, décrit la survie des clients.

Pour une cohorte, cherche le premier mois où la marge brute cumulée par client acquis à l'origine couvre le CAC :

```
Récupération cumulée jusqu'au mois n = somme(ARPU_t × marge_brute_t × fraction_retenue_t)
```

Si tu disposes du revenu retenu mesuré par client d'origine, utilise-le à la place ; ne le multiplie pas une seconde fois par la rétention. Intègre le délai d'encaissement quand tu évalues la récupération de trésorerie. Si la cohorte observée n'a pas encore récupéré son CAC, dis-le plutôt que d'inventer une date de récupération.

Exemple : CAC de 300 €, ARPU de 99 € et marge brute de 80 %. Deux cohortes conservent toutes les deux 70 % de leurs clients au 12e mois :
- Perte précoce : 70 % de clients retenus chaque mois, du mois 1 au mois 12 → 55,44 € de marge brute mensuelle par client d'origine ; la récupération franchit 300 € pour la première fois au **mois 6**.
- Perte tardive : 100 % de clients retenus du mois 1 au mois 11, 70 % au mois 12 → 79,20 € pendant les onze premiers mois ; la récupération franchit 300 € au **mois 4**.

L'ancien ratio à rétention unique donne le même résultat de 4,3 mois aux deux cohortes et ignore la marge brute. Leur récupération réelle diffère, alors que leur rétention de fin d'année est identique.

## S'en servir comme filtre de canal

1. Calcule le CAC du canal (tout compris : dépenses / clients, y compris la création et la gestion).
2. Calcule le délai de récupération sur marge brute et vérifie le chemin de récupération mesuré par cohorte, calendrier d'encaissement compris.
3. Compare la récupération à ta trésorerie disponible et à la cible que tu as choisie (la fourchette de 3 à 12 mois est un repère de planification). Ne passe pas à l'échelle sur la base d'un ratio sur chiffre d'affaires seul ou d'un multiplicateur de rétention annuelle.
4. Refais le calcul tous les mois : le CAC grimpe à mesure que tu montes en budget, et le filtre bouge avec lui.

Ce calcul se combine avec celui du CPL et du CPC au seuil de rentabilité dans [b2b-paid-playbook.md](b2b-paid-playbook.md) : le seuil de rentabilité te dit *le maximum* que tu peux payer par lead ; le délai de récupération te dit *combien de temps ta trésorerie reste immobilisée*. Il te faut les deux pour grandir sans tomber à sec.

**Point de vigilance en France :** le CAC et les conversions qui l'alimentent viennent de plateformes dont la mesure dépend du consentement aux cookies. Si une partie des conversions n'est pas mesurée, le CAC affiché par la plateforme est surévalué. Recoupe avec les clients réellement signés dans le CRM ou la facturation avant de trancher.

## Deux règles voisines

**L'affichage sans amplification sur les réseaux sociaux, c'est de l'argent gaspillé.** L'affichage extérieur ou OOH (panneaux, transports, presse papier) n'a ni clic, ni pixel, ni boucle déterministe à lui seul. Il ne se rembourse que s'il est conçu pour être photographié, publié et amplifié sur les réseaux sociaux : l'affichage achète le moment, les réseaux achètent la portée. Faire de l'affichage sans plan social, c'est acheter une notoriété que tu ne peux ni mesurer ni faire fructifier.

**L'élan narratif** (texte d'annonce) : les annonces les plus performantes font avancer une histoire au lieu de répéter un argumentaire. Chaque ligne amène la suivante et fait monter la tension jusqu'au CTA, au lieu d'aligner les fonctionnalités dès le début. Associe-le à la discipline du **test d'une seule variable à la fois** (le texte, puis la créa, puis l'audience), pour savoir ce qui a vraiment fait bouger le délai de récupération. Le détail de ces deux points se trouve dans le skill **ad-creative** ; ce fichier les signale seulement comme des leviers qui modifient ton CAC.

---

*Source : Corey Haines, *Founding Marketing*, ch. 7 (« Spend budget where customers spend their time », soit « Dépense ton budget là où tes clients passent leur temps »). Les cibles de délai de récupération et le constat de Baremetrics sur le churn des 3 premiers mois sont rapportés par des praticiens : recalibre-les sur les données de tes propres cohortes. Pour l'attribution des données qui alimentent le CAC, voir le skill **attribution** ; pour fixer l'ARPU et la structure des offres, voir le skill **pricing**.*
