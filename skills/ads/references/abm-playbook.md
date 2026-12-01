# Méthode ABM (publicité payante)

Le marketing des comptes stratégiques (ABM) par la publicité : cibler des comptes nommés sur LinkedIn et Meta, accélérer le pipeline ouvert et relier les canaux entre eux. Les annonces ABM servent à *influencer le pipeline*, pas à générer des leads : mesure-les en conséquence.

## Sommaire

- Quand faire de l'ABM (feu vert ou non)
- ABM sur LinkedIn
- ABM sur Meta
- Campagnes d'accélération (annonces sur le pipeline ouvert)
- Orchestration entre canaux
- Remarketing entre canaux par UTM
- Orchestration avec les commerciaux
- Mesurer l'ABM

## Quand faire de l'ABM (feu vert ou non)

Lance de l'ABM payant quand : la liste de comptes cibles compte environ 1 000 entreprises ou plus (ou tu acceptes l'économie du 1:1 ou du 1:few), la taille des contrats tourne autour de 25 000 € ou plus, le cycle de vente dépasse 60 jours, les équipes commerciale et marketing sont réellement d'accord sur la liste, et (pour Meta) tu disposes d'un enrichissement de contacts.

Passe ton tour quand : la liste de comptes cibles est sous les 500 environ sans enrichissement, tu n'as pas de données propriétaires, le budget est inférieur à 3 000 € par mois environ, ou le cycle est court et transactionnel. Un ciblage ICP classique fera mieux.

## ABM sur LinkedIn

Trois modes, selon la taille de la liste :

- **1:1** : ajoute l'entreprise par son nom ; créa entièrement personnalisée pour un seul compte.
- **1:few** : jusqu'à 10 à 20 comptes environ par campagne, avec un angle commun (même douleur ou même secteur).
- **1:many** : liste importée (ou ciblage natif), créa déclinée à grande échelle.

**Mécanique des listes :**
- LinkedIn exige **300 membres correspondants au minimum** pour diffuser ; vise 1 000 lignes ou plus (dupliquer des noms d'entreprises pour étoffer l'import ne pose pas de problème, la plateforme dédoublonne à la correspondance). Les listes de contacts correspondent mieux à grande échelle (LinkedIn suggère environ 10 000 e-mails) ; **les listes d'entreprises font mieux que les listes de contacts** pour la plupart des équipes : plus faciles à constituer, meilleurs taux de correspondance, moins d'entretien.
- Les audiences ABM froides ont besoin d'environ 15 000 membres pour une diffusion fiable.
- **Segmente les listes hétérogènes.** Laissée en une seule audience, la liste voit LinkedIn sur-diffuser auprès des plus grandes entreprises ; des comptes sont restés à 15 % de couverture de liste parce que l'algorithme s'était fixé sur quelques grands groupes. Découpe en tranches homogènes (par exemple grands comptes / ETI / PME), avec des campagnes et des budgets séparés.
- Le ciblage par liste achète en général la couverture nettement moins cher que le ciblage firmographique natif, avec un meilleur engagement des décideurs.
- Utilise le rapport d'engagement par entreprise (Audiences → clique sur la liste) pour repérer les comptes prioritaires sous-exposés, puis isole-les dans une campagne dédiée.

**Point de vigilance en France :** une liste d'entreprises (raisons sociales, numéros SIREN) n'est pas une donnée personnelle ; une liste de contacts (e-mails nominatifs, même professionnels) en est une. Son import sur une plateforme publicitaire est soumis au RGPD : information des personnes, base légale, droit d'opposition. C'est une raison de plus de préférer les listes d'entreprises. Pour les constituer, des sources publiques comme Pappers ou l'annuaire des entreprises suffisent souvent. Vérifie le cadre en vigueur.

**Pages par compte.** Pour le 1:1 et le 1:few, envoie le clic vers une page conçue pour ce compte ou ce segment, pas vers la page d'accueil générique. Plusieurs façons de les construire :
- **Couche de personnalisation sur le site existant** (Mutiny et outils comparables) : remplace les titres et les preuves selon l'entreprise visiteuse.
- **Modèle de CMS alimenté par une liste** (CMS de Webflow, WordPress ou Framer, avec Clay, Whalesync ou l'API du CMS qui remplit une entrée par compte).
- **Route dynamique codée à la main**, qui lit ton CRM ou une feuille de calcul.
- **Plateforme de site par IA** (Ploy ◆ documente une ligne Clay qui envoie des données à un webhook, lequel lance un Ploybook pour publier `/for/<company>` ; ◆ signale un [partenaire vérifié](https://github.com/coreyhaines31/marketingskills/blob/main/tools/REGISTRY.md#verified-partners) (en anglais) du dépôt d'origine ; c'est une mention de transparence, pas une recommandation).

Quelle que soit la méthode : garde les pages par compte en `noindex` et hors du sitemap, n'utilise que des faits publics ou propriétaires sur le compte, et fais relire par un humain avant toute publication.

**Créa 1:1 personnalisée :** mettre le nom ou le logo du compte cible dans la créa peut multiplier le CTR par 5 à 10 environ par rapport à des annonces génériques. **Exception juridique : ne diffuse pas d'annonces personnalisées avec le nom ou le logo d'une entreprise en Allemagne** ; c'est une question de droit de la vie privée, pas de règles de plateforme.

**Point de vigilance en France :** le nom et le logo d'une entreprise sont en général des marques déposées. Les reprendre dans une annonce sans accord peut poser un problème de droit des marques ou de parasitisme, et l'annonce ne doit pas laisser croire à un partenariat qui n'existe pas. En cas de doute, cite le secteur ou le métier plutôt que le logo, et fais valider par un juriste.

**Plafond de fréquence :** vise environ 3 impressions par personne et par semaine dans les comptes prioritaires. Mécanique : crée une audience d'engagement par entreprise avec les comptes qui ont dépassé environ 500 impressions sur les 7 derniers jours, et ajoute-la en *exclusion* ; les comptes en sortent d'eux-mêmes à mesure qu'ils refroidissent. Ajuste le seuil (300 si l'usure apparaît, 750 pour plus de pression).

## ABM sur Meta

Meta n'a pas de ciblage natif par entreprise. La méthode : **apporter ta propre audience appariée**.

- **Le problème du taux de correspondance :** les exports bruts d'e-mails professionnels du CRM correspondent à moins de 5 % environ sur Meta. Les fournisseurs d'enrichissement (des outils de graphe d'identité qui relient les identités professionnelles aux profils personnels, par exemple Primer, Metadata, ZoomInfo) font monter la correspondance à 40 à 85 % environ. Déroulé : critères firmographiques → appariement par graphe d'identité → import en audience personnalisée → ciblage direct ou base d'une audience similaire à 1 %.
- **Tailles minimales :** audiences de listes de comptes d'environ 1 000 entreprises (5 000 à 10 000 dans l'idéal) ; les tranches de retargeting fonctionnent dès 100 comptes environ ; les bases d'audiences similaires demandent 500 personnes ou plus.
- Advantage+ **entre en conflit avec un ABM strict** : il ne reste pas cantonné à ta liste. Diffuse les campagnes ABM en manuel (ou en hybride : manuel pour la liste, Advantage+ pour la couche large).
- Le rôle de Meta en ABM, c'est une **couverture bon marché et l'élargissement des contacts** (toucher le comité d'achat au-delà de ton interlocuteur principal), pendant que LinkedIn apporte la précision ; voir la répartition plus bas.

**Point de vigilance en France et en Europe :** relier des e-mails professionnels à des profils personnels au moyen d'un graphe d'identité tiers est l'étape la plus sensible de cette méthode au regard du RGPD. Les personnes concernées n'ont en général ni été informées ni consenti à cet appariement, et les plateformes demandent à l'annonceur de garantir qu'il a le droit d'importer ces données. Avant d'y recourir sur des contacts européens, demande au fournisseur sa base légale et l'origine de ses données, consulte ton DPO, et prévois l'alternative la plus sûre : le remarketing par UTM décrit plus bas, qui repose sur les visiteurs ayant accepté les cookies.

## Campagnes d'accélération (annonces sur le pipeline ouvert)

Des annonces dirigées vers les comptes déjà présents dans ton pipeline, pour accélérer les affaires plutôt que pour en trouver :

- Segmente le CRM par étape (évaluation / proposition / négociation), filtre les affaires qui valent la dépense, importe-les en audience, actualise chaque semaine.
- **Choisis un objectif de notoriété ou de couverture, pas de conversion** : tu maintiens le fournisseur présent à l'esprit du comité d'achat, tu ne demandes pas à des comptes déjà en pipeline de « réserver une démo » qu'ils ont déjà réservée.
- Créa : études de cas, preuves, réponses aux objections, adaptées à l'étape. Le budget suit la valeur de l'affaire (les grosses affaires ouvertes justifient 100 à 200 € par jour de couverture ; les affaires au point mort reçoivent une dose d'entretien).

## Orchestration entre canaux

Répartition par défaut pour l'ABM B2B : **environ 60 % LinkedIn / 30 % Meta / 10 % autres**. LinkedIn achète la précision (la bonne personne, la bonne entreprise) à des CPM de 40 à 70 € ; Meta achète la présence et la couverture du comité d'achat à 10 à 25 €. Commence par LinkedIn pour valider l'audience, puis étends à Meta. L'ABM sur plusieurs canaux fait régulièrement et nettement mieux que l'ABM sur un seul, en engagement comme en conversion : les canaux se cumulent, ils ne se concurrencent pas.

## Remarketing entre canaux par UTM

L'audience de qualité la moins chère que tu puisses construire : recibler sur une plateforme les cliqueurs validés d'une autre.

1. Marque tout le trafic payant avec des UTM cohérents (`utm_source=linkedin`, `utm_source=google&utm_medium=cpc`).
2. Sur Meta, crée une audience personnalisée de site web avec la règle **« l'URL contient `utm_source=linkedin` »** (ou `utm_source=google`).
3. Recible cette audience sur Meta : une qualité d'audience de niveau LinkedIn à des CPM de niveau Meta (une couverture en général 50 à 70 % moins chère).

Cela marche dans les deux sens (cliqueurs du search → remarketing LinkedIn, ce qui demande un volume de recherche significatif ; rentable à partir d'environ 30 000 € par mois de dépense en search). Il faut assez de trafic sur le canal source pour atteindre les tailles d'audience minimales. Mets un identifiant de compte ou de campagne cohérent dans les UTM pour que l'attribution survive au passage d'un canal à l'autre.

En France, cette audience ne contient que les visiteurs qui ont accepté les cookies publicitaires sur le bandeau. Elle sera donc plus petite que le nombre de clics payés : tiens-en compte pour les tailles minimales.

## Orchestration avec les commerciaux

Des annonces ABM sans relance commerciale, c'est de l'affichage à fonds perdus :

- Fais remonter les signaux d'engagement publicitaire dans le CRM (exports d'engagement par entreprise de LinkedIn, ou connecteurs qui synchronisent l'engagement par compte) et traite un pic d'engagement comme un déclencheur commercial : **prise de contact dans les 48 heures environ** après le pic.
- Envoie les nouveaux leads dans un canal partagé (webhook Slack), avec une réaction de qualité par campagne (pouce levé ou pouce baissé) : c'est la boucle de retour sur la qualité des leads la moins chère qui soit.
- Tiens une réunion mensuelle entre commerciaux et marketing sur la liste elle-même : qui s'engage, qui reste silencieux, qui a signé ; puis redécoupe la liste.
- Compte environ 7 à 10 points de contact sur plusieurs canaux avant un échange commercial ; c'est normal pour des contrats de taille ABM.

## Mesurer l'ABM

Juge l'ABM sur le mouvement des comptes, pas sur le CPL :

- **Pénétration des comptes** (part de la liste touchée) : vise environ 40 à 60 %.
- **Coût par compte engagé** (et non par clic) : une fourchette de 100 à 300 € environ est exploitable.
- **Taux de passage compte → opportunité :** environ 10 à 20 %.
- **Pipeline influencé :** vise 3 à 5 fois la dépense ; attends-toi à de meilleurs taux de signature et à une meilleure vélocité sur les comptes engagés par rapport aux comptes non engagés.
- **Incrémentalité :** garde environ 20 % de la liste hors des annonces et compare la formation de pipeline après 21 jours ou plus. C'est la seule réponse honnête à la question « les annonces ont-elles servi à quelque chose ? ».

---

*Origine du cadre : adapté (reformulé et restructuré) de méthodes de praticiens, notamment les ads-skills d'Ivan Falco. Les seuils sont des points de départ rapportés par des praticiens, exprimés en dollars dans la version d'origine et repris ici en euros à l'identique : recalibre-les sur tes propres comptes.*
