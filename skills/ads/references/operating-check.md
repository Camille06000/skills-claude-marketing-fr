# Le contrôle opérationnel : une revue hebdomadaire du compte qui se termine par une décision

Un contrôle récurrent de compte n'est utile que s'il se termine par une décision sur laquelle quelqu'un peut agir. Une liste d'indicateurs sans décision, c'est du reporting de façade : tout le monde la lit, rien ne change, et le problème qu'elle laissait deviner continue de coûter de l'argent.

Fais ce contrôle chaque semaine sur tous les comptes, et chaque jour sur les comptes qui ont des tests en cours, des lancements récents ou une grosse dépense quotidienne. Il prend environ 15 minutes une fois les données extraites. Associe-le à [audit-guardrails.md](audit-guardrails.md), qui définit ce qui compte comme une preuve.

## Données d'entrée

Extrais les mêmes données à chaque fois, sur la même fenêtre de comparaison (cette période contre la période comparable précédente, ou aujourd'hui contre les 7 derniers jours pour un contrôle quotidien). Extrais aussi les mêmes indicateurs sur les **6 à 8 périodes précédentes** (des semaines pour un contrôle hebdomadaire, les mêmes jours de la semaine pour un contrôle quotidien). Cette plage représente la variance normale du compte, et la décision HOLD ci-dessous en dépend :

- Dépense, budget et rythme de diffusion par campagne
- Impressions, clics, CPC, CTR, CPM, et taux d'impressions perdues à cause du budget et à cause du classement
- Conversions, taux de conversion, CPA ou ROAS, et valeur de conversion, chacun avec sa fenêtre d'attribution nommée
- Qualité des leads ou résultat en aval issu du CRM, si le compte fait de la génération de leads
- Fréquence et évolution du CTR pour les annonces qui dépensent le plus
- Taux de conversion de la landing page par appareil, issu de l'outil d'analyse d'audience
- Historique des modifications sur la période (qui a changé quoi, et quand)

Si une donnée n'est pas disponible, marque-la **MANQUANT** (MISSING) et continue. Ne l'estime pas.

**Point de vigilance en France :** ajoute le **taux de consentement** aux données d'entrée. Les conversions mesurées par les plateformes dépendent du consentement recueilli par le bandeau de cookies ; avec le mode Consentement de Google, une partie des conversions affichées peut être modélisée et non observée. Une variation du taux de consentement fait bouger les conversions sans que la performance réelle ait changé. Recoupe toujours avec le CRM ou le back-office.

## Le contrôle, dans l'ordre

Avance de haut en bas. L'ordre compte : un problème situé plus haut dans la liste explique les symptômes situés plus bas. Arrête-toi donc à la première vraie cause au lieu de courir après ses effets.

| N° | Question | Ce qu'il faut regarder | Cause typique quand ça a bougé |
|---|---|---|---|
| 1 | **La dépense a-t-elle bougé ?** | Rythme de diffusion par rapport au budget, plafonds quotidiens atteints, limites de diffusion, taux d'impressions perdues à cause du budget | Changement de budget, plafond atteint, campagne limitée, problème de facturation |
| 2 | **Le trafic a-t-il changé ?** | Clics, CPC, CTR, CPM, nouveaux termes de recherche ou nouveaux emplacements | Pression sur les enchères, nouveau concurrent, dérive des types de correspondance, pic sur un emplacement |
| 3 | **Les conversions ont-elles changé ?** | Taux de conversion, CPA ou ROAS, valeur de conversion, qualité des leads | Changement d'offre, saisonnalité, baisse de la qualité des leads, délai d'attribution sur les derniers jours |
| 4 | **Les créas sont-elles usées ?** | Fréquence, CTR comparé au pic de l'annonce elle-même, dépense concentrée sur quelques annonces vieillissantes | Saturation de l'audience, pas de nouveau concept en rotation |
| 5 | **La landing page est-elle cassée ?** | Vitesse de la page, erreurs de formulaire ou de paiement, écart de taux de conversion entre mobile et ordinateur | Une mise en production, un formulaire cassé, un script de suivi qui bloque l'affichage |
| 6 | **Le suivi est-il cassé ?** | Nombre de conversions comparé à l'outil d'analyse et au CRM, qualité de correspondance des événements, taux de consentement, imports hors ligne | Balise supprimée, déclenchement en double, modification du bandeau de consentement, échec de la tâche d'import |

Confronte l'historique des modifications à chaque mouvement. Un indicateur qui a bougé le lendemain d'une modification de budget, d'un changement de stratégie d'enchères ou du lancement d'une nouvelle annonce a probablement bougé à cause de cela.

Les derniers jours sous-comptent les conversions sur tout compte qui a un délai de conversion. Lis les derniers jours comme incomplets, et ne conclus jamais à une tendance à partir d'eux seuls.

**Une période comparée à une période, ce n'est pas une tendance.** Une semaine qui paraît mauvaise par rapport à la précédente, c'est souvent que la précédente était exceptionnellement bonne. Avant de prendre une autre décision que HOLD sur un indicateur de performance, regarde où cette période se situe par rapport aux 6 à 8 périodes précédentes : à l'intérieur de cette plage, c'est de la variance normale ; en dehors, ou avec trois périodes ou plus qui vont dans le même sens, c'est un mouvement qui mérite un FIX, un TEST ou un INVESTIGATE. Les problèmes de dépense, de suivi et de page cassée font exception : ce sont des faits, pas des tendances, et ils n'ont pas besoin de référence. Il en va de même pour les seuils d'arrêt explicites mesurés par rapport à une cible, comme un coût par lead qualifié supérieur à 1,5 × TCPL dans le [système de décision Meta](meta-decision-system.md) : ils se déclenchent par rapport à la cible même quand l'indicateur reste dans sa propre plage de 6 à 8 périodes, parce qu'une annonce durablement mauvaise est normale par rapport à elle-même. Les fourchettes d'usure créative du système de décision Meta (fréquence, coût et CTR par rapport à leurs propres fenêtres) et son garde-fou de couverture glissante sont exemptés pour la même raison : ils mesurent déjà sur plusieurs semaines, pas sur une seule période.

## La décision

Chaque contrôle se termine par **une seule et unique** décision pour le compte (et, en option, une par campagne qui a bougé) :

| Décision | Signification | Quand l'utiliser |
|---|---|---|
| **HOLD** (ne rien toucher) | Ne change rien ; recontrôle dans 24 heures ou au prochain contrôle prévu | Le mouvement reste dans la plage des 6 à 8 périodes précédentes (variance normale) sans être une série de trois périodes ni un seuil exempté, l'échantillon est trop petit, la campagne est en phase d'apprentissage, ou la cause est un délai d'attribution |
| **FIX** (corriger) | Un problème connu et nommé, avec une correction connue | Un formulaire cassé, un budget plafonné sur une campagne gagnante, une annonce refusée, une balise de suivi qui ne se déclenche plus |
| **TEST** (tester) | Une hypothèse qui vaut la peine de dépenser de l'argent pour y répondre | Une usure créative avec un nouveau concept à essayer, un changement de stratégie d'enchères avec assez de volume, une variante de landing page |
| **INVESTIGATE** (enquêter) | On ne peut pas encore se fier aux données : aucune décision sur la performance n'est possible | Les conversions ne concordent pas entre la plateforme, l'outil d'analyse et le CRM ; les chiffres ont bondi sans explication côté activité ; une source est MANQUANTE |

Règles pour la décision :

- **INVESTIGATE l'emporte sur tout.** Si le suivi est douteux, aucune décision sur la performance n'est valable tant que ce n'est pas résolu.
- **FIX nomme le problème et la correction.** « La performance baisse » n'est pas un FIX.
- **TEST nomme l'hypothèse, l'indicateur et la règle d'arrêt.** Un test sans règle d'arrêt devient un changement permanent que personne n'a choisi.
- **HOLD exige quand même une raison.** Dis pourquoi tu ne touches à rien et ce qui ferait changer la décision.
- **Aucune décision ne déplace de l'argent toute seule.** Les changements de budget, d'enchère, de statut et de suivi sont transmis à un humain sous forme de proposition (état actuel → changement → effet attendu → retour arrière) pour validation.

Chaque décision se termine par trois courtes listes : les **faits** (présents dans les données), les **hypothèses** (déduites) et les **données manquantes** (ce qui ferait changer la décision).

## Le point du vendredi

Clôture la semaine avec un point qu'un décideur peut lire en une minute.

1. **Résultats par rapport à la cible.** Une ligne par compte ou par programme, notée vert, orange ou rouge par rapport au CPA cible, au ROAS cible ou à l'objectif de pipeline.
2. **Ce qui a bougé et pourquoi.** Les deux ou trois plus gros mouvements, chacun avec une cause probable et un niveau de confiance (élevé, moyen, faible).
3. **Décisions pour la semaine suivante.** Chacune étiquetée HOLD, FIX, TEST ou INVESTIGATE, avec une ligne d'explication.

Laisse de côté les indicateurs sur lesquels personne n'agira. Si un chiffre figure dans le point, il doit appuyer un résultat, une cause ou une décision. Nomme toute donnée manquante qui limite une conclusion, et précise bien que tout changement qui déplace de l'argent attend une validation.

## En faire une habitude

Fais le contrôle à la main pendant deux semaines avant d'en automatiser la moindre partie. Les passages manuels montrent quelles données sont difficiles à obtenir et quelles décisions tu prends sans cesse : c'est exactement ce que l'automatisation devra gérer. Quand tu le planifies, le skill **marketing-loops** explique comment exécuter des contrôles récurrents en conservant un état d'un passage à l'autre.

---

*Origine du cadre : le contrôle ordonné, la décision à quatre issues et le point destiné aux décideurs sont repris, reformulés, de « The Paid Ads Operator's Guide to Claude » de Marek Dąbrowski (Adlume, 16/07/2026), et adaptés aux garde-fous de ce skill.*
