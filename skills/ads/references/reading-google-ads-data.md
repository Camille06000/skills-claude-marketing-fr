# Lire les données Google Ads sans tirer de fausses conclusions

Charge cette fiche avant d'analyser un compte Google Ads, de l'auditer ou d'en faire un rapport, ou avant de décider de mettre en pause, de garder ou de développer quoi que ce soit dans ce compte. [audit-guardrails.md](audit-guardrails.md) explique comment *évaluer* ce que tu trouves. Cette fiche explique comment les données te *trompent* avant même que tu en arrives là.

Les rapports Google Ads sont partiels par conception et plausibles par accident. Les vues par défaut omettent des données sans le dire, les noms des ressources laissent supposer un contenu qu'elles n'ont pas, et les petits comptes produisent des chiffres qui ressemblent à des constats. La plupart des conclusions fausses viennent du fait de l'ignorer, pas d'un mauvais raisonnement.

Les modèles de requêtes et les pièges de l'API se trouvent dans [google-ads.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/google-ads.md) (en anglais).

## Ce que les données cachent

### Les termes de recherche sont un échantillon, pas le total

Google masque toute requête saisie par trop peu de personnes. Sur les comptes à faible volume, **50 à 65 % des clics n'ont couramment aucun terme de recherche communiqué.** Les termes visibles forment un échantillon non aléatoire, biaisé vers les recherches courantes.

- Toute affirmation sur « ce que cette campagne achète » doit donner le ratio : *sur les 13 clics que Google communique, pour 33 au total.*
- Extrais le rapport **d'abord sans filtre**. Filtrer sur `clicks > 0` écarte aussi tous les termes qui n'ont eu que des impressions, et, combiné à un `LIMIT` bas, cela cache l'essentiel du tableau.
- **Rien ne permet de récupérer les requêtes masquées.** La requête n'est jamais transmise au site : GA4, PostHog ou un CRM peuvent donc montrer ce que chaque session *a fait* (jointure sur le gclid), jamais ce qui *a été tapé*.

```
clics communiqués = SUM(clics du rapport sur les termes de recherche)
clics totaux      = clics de la campagne sur la même fenêtre
masqués           = totaux - communiqués
```

### Les noms décrivent des intentions, pas des contenus

Un groupe d'annonces appelé « Concurrents - Commercial » peut ne contenir que des mots-clés informationnels. Une campagne nommée d'après un thème peut en cibler un autre. Lis la liste des mots-clés et les termes de recherche ; traite chaque nom comme une étiquette que quelqu'un a tapée un jour.

### « Conversions », c'est plusieurs choses dans une seule colonne

`metrics.conversions` compte les actions marquées comme principales, plus toute action secondaire qu'un objectif personnalisé de campagne fait entrer. `metrics.all_conversions` ajoute le reste. Vérifie les objectifs des campagnes autant que les réglages des actions. Les conversions d'une même campagne peuvent mélanger une page vue servant d'indicateur indirect, une inscription à un essai et une démo réservée.

- Segmente par action de conversion avant d'appeler quoi que ce soit un lead ou une démo.
- Profites-en pour vérifier le modèle d'attribution et la fenêtre de clic de chaque action.
- L'attribution basée sur les données fonctionne aussi à faible volume, mais avec peu de conversions, ses attributions de crédit individuelles sont fragiles. N'accorde pas trop de poids à la part d'une seule campagne.

**Point de vigilance en France :** les conversions affichées dépendent aussi du consentement. Avec un bandeau de cookies conforme et le mode Consentement de Google, les visiteurs qui refusent ne sont pas mesurés directement ; une partie des conversions de la colonne peut être modélisée par Google, et pas observée. Avant de comparer deux périodes, vérifie si le bandeau, la plateforme de gestion du consentement ou le taux de consentement ont changé entre-temps. Recoupe avec le CRM ou le back-office.

### Un groupe d'annonces peut envoyer du trafic vers plusieurs pages

Les annonces portent leur propre URL finale, et d'anciennes pages restent en rotation longtemps après la mise en ligne d'une nouvelle landing page. Avant de conclure quoi que ce soit sur la performance d'une landing page, vérifie quelles destinations sont diffusées et comment le trafic se répartit entre elles.

### Les dates sont des dates de clic

Les conversions sont rattachées au clic d'origine. Une conversion enregistrée aujourd'hui peut apparaître datée d'une semaine plus tôt. Quand un client dit « on a eu une conversion aujourd'hui » et que ton extraction dit le 11, les deux ont raison. Dis « clic du 11 ».

### Des campagnes au nom identique sont en général des variantes d'expérience

Les variantes d'expérience expirées héritent du nom de la campagne de base et peuvent garder un statut ENABLED sans rien diffuser. Vérifie `campaign.experiment_type` et `campaign.serving_status` avant de croire à un doublon.

### L'historique des modifications est court : 30 jours avec le détail, 90 sans

`change_event` (avant et après, champ par champ) couvre 30 jours. `change_status` couvre 90 jours, mais indique seulement quelle ressource a changé, pas ce qui a changé. Au-delà, l'API n'a rien. Une variation de performance vieille de quatre mois peut n'avoir aucune explication récupérable : dis-le au lieu d'en deviner une.

### D'autres personnes modifient le compte

Les équipes du client, les règles automatiques, les scripts et les agents laissent tous des modifications. Dans `change_event`, `client_type` indique quel client a effectué la modification : `GOOGLE_ADS_WEB_CLIENT` (l'interface), `GOOGLE_ADS_API`, `GOOGLE_ADS_SCRIPTS`, `GOOGLE_ADS_AUTOMATED_RULE`, `GOOGLE_ADS_BULK_UPLOAD`, `GOOGLE_ADS_RECOMMENDATIONS`, `INTERNAL_TOOL` (outils internes de Google), et d'autres valeurs de l'énumération. Rapporte le client, pas une supposition sur qui ou pourquoi : une modification par API peut venir d'un outil d'agence comme d'un script. Les modifications faites avec Google Ads Editor ne sont pas renvoyées du tout : l'absence d'une modification ne veut donc pas dire que personne n'en a fait. Un schéma qui se répète le même jour de la semaine et à la même heure sous un même utilisateur, c'est une tâche planifiée, pas une personne.

## La fenêtre n'est pas le tableau complet

Une extraction sur 30 jours d'une campagne qui tourne depuis le printemps est une tranche d'une série plus longue. Le CPA récent peut différer nettement du CPA depuis l'origine.

- **Établis depuis combien de temps l'élément tourne** avant de citer un chiffre d'efficacité. Cite le chiffre récent et le chiffre depuis l'origine quand ils divergent.
- **Ne regroupe pas des périodes séparées par des changements de configuration.** Si les enchères, les mots-clés, le budget, les annonces ou le ciblage ont changé au milieu de la fenêtre, la période est une moyenne de plusieurs expériences.
- **Les changements qui ne touchent que les enchères sont un cas à part.** Ils invalident les comparaisons de coût et de volume, mais laissent lisibles les questions d'intention et d'audience.
- **Les stratégies d'enchères en phase d'apprentissage sont illisibles.** `primary_status = LEARNING` signifie : ne juge pas la performance et n'optimise pas dessus. Corriger une panne vérifiée (suivi en panne, mauvaise URL) passe quand même en premier ; voir [audit-guardrails.md](audit-guardrails.md).

## Les petits nombres

Dans les petits comptes, la plupart des faux constats sont des erreurs de taille d'échantillon qui ressemblent à des enseignements. Le scepticisme vaut dans les deux sens : une conversion sur un clic ne prouve pas plus que zéro conversion sur cinq clics ne réfute.

Zéro conversion sur N clics permet seulement d'exclure les taux de conversion supérieurs ou égaux aux valeurs suivantes (confiance de 95 %) :

| Clics | Exclut un taux de conversion ≥ | Ce que tu peux dire |
|---|---|---|
| 5 | 45 % | Rien. Zéro est le résultat attendu |
| 10 | 26 % | Toujours rien d'utile |
| 30 | 10 % | On peut commencer à douter d'un taux de conversion élevé |
| 50 | 6 % | Significatif pour de la recherche à forte intention |
| 100 | 3 % | Sous-performance si le taux de conversion au seuil de rentabilité dépasse 3 % |

Avant de qualifier une dépense de gaspillée, calcule à quel taux elle devrait convertir pour mériter d'être conservée :

```
taux de conversion au seuil de rentabilité = CPC ÷ CPA cible
```

Si ce taux est inférieur à la fourchette plausible pour ce trafic, le terme n'est pas en échec, il n'est pas mesuré. Estime ensuite combien de temps il faut pour obtenir un échantillon lisible au volume de clics actuel. « Laisse tourner » n'est une réponse honnête que si elle s'accompagne d'une date à laquelle tu sauras vraiment. À cinq clics par mois, la réponse honnête est parfois que tu ne sauras jamais.

## Les documents décrivent un jour ; les comptes bougent

Les audits, les documents de suivi et les propositions étaient vrais au moment de leur rédaction. Chaque chiffre de performance qu'ils contiennent est périmé tant qu'il n'a pas été extrait de nouveau. Les affirmations qu'on répète le plus volontiers avec assurance (« zéro conversion », « dépense gaspillée », « mauvaise intention ») sont précisément celles qui changent. Garde la date avec l'affirmation : *à la date de l'audit du 2*.

## Formuler les constats

Sache à laquelle de ces catégories appartient chaque affirmation :

- **Vérifié** : extrait en direct pendant cette session, sans filtre, et rapproché d'un total
- **Déduit** : raisonné à partir de données vérifiées, peut être faux
- **Périmé** : issu d'un document, d'une session antérieure ou du client, avec sa date

Garde les affirmations périmées hors des phrases destinées au client, sauf si elles sont signalées comme telles.

**Le test avant que quoi que ce soit n'arrive chez un client : peut-il le réfuter en une minute avec son propre accès au compte ?** Il a les mêmes rapports. Annonce les limites en premier (le ratio de clics communiqués, la taille de l'échantillon, les changements de configuration). Cela ne coûte rien, puisqu'il les trouverait de toute façon, et c'est ce qui rend le reste crédible.

Si une affirmation porte sur une landing page, ouvre-la. Ne décris pas une page à partir de son URL, d'un document de suivi ou de ce que le client dit qu'elle contient. Les agendas intégrés et les fenêtres de chat se chargent en JavaScript et n'apparaissent pas dans une récupération statique : leur absence n'y prouve donc rien.

Quand un client conteste un constat et qu'il a raison, reconnais-le clairement sur le fond et passe à la suite. Les rétractations en cascade coûtent plus de crédibilité que l'erreur initiale.

## Des conclusions qui sonnent juste

| Ça ressemble à | En général |
|---|---|
| « Cette campagne a zéro conversion » | Vrai le jour où le document a été écrit |
| « Les termes de recherche sont mauvais » | Tu vois environ 40 % des clics |
| « Ce groupe d'annonces vise la mauvaise intention » | Il *s'appelle* comme ça ; les mots-clés disent autre chose |
| « X € gaspillés sur ces termes » | En dessous de toute taille d'échantillon lisible |
| « Ça a converti, donc le terme marche » | Une conversion sur un clic, c'est du bruit |
| « La performance a baissé en août » | Les enchères ont changé trois fois ce mois-là |
| « Le trafic arrive sur la nouvelle page » | Deux annonces sont diffusées ; l'une pointe vers l'ancienne page |
| « Ça a généré une démo » | Ça a généré une conversion ; vérifie quelle action |
| « Il y a des campagnes en double » | Des variantes d'expérience expirées qui portent le nom de base |
| « Personne n'y a touché le trimestre dernier » | L'historique des modifications ne couvre que 30 jours |
| « Les conversions ont chuté ce mois-ci » | Le bandeau de cookies ou le taux de consentement a changé |
