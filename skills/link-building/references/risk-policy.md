# Règles et gestion du risque

Ce que Google considère comme du spam de liens, comment vérifier un site avant de payer un placement, comment juger un vendeur de liens, et quoi faire si le profil de liens a déjà des problèmes. Règles vérifiées dans les consignes antispam de Google Search Central, mises à jour pour la dernière fois le 28 août 2026. Revérifie-les avant de conseiller sur un cas limite.

## Ce que dit Google

Google définit le spam de liens comme le fait de créer des liens « principalement dans le but de manipuler le classement dans les résultats de recherche ». Les exemples cités comprennent :

- L'achat ou la vente de liens qui transmettent du crédit de classement, y compris l'échange de biens ou de services contre des liens et l'envoi d'un produit contre un article avec un lien
- Les échanges de liens excessifs, et les pages partenaires créées uniquement pour s'échanger des liens
- Les programmes ou services automatisés qui créent des liens
- Les annonces textuelles ou les liens textuels qui ne bloquent pas le crédit de classement
- Les publirédactionnels ou les publicités natives contenant des liens payants qui transmettent du crédit de classement
- Les liens à ancre optimisée dans des articles, des articles invités ou des communiqués de presse diffusés sur d'autres sites

Google dit aussi qu'acheter et vendre des liens fait normalement partie de la publicité et du parrainage, et que ce n'est pas une infraction tant que les liens portent `rel="sponsored"` ou `rel="nofollow"`. Utilise `rel="ugc"` pour les contenus générés par les utilisateurs, comme les commentaires et les messages de forum.

Par ailleurs, la règle sur **l'abus de réputation de site** vise les contenus tiers placés sur un site fort principalement pour profiter de ses signaux de classement. Payer un article dans la rubrique « contenu partenaire » d'un grand média pour positionner une page commerciale en relève.

## Placements payants

Payer pour de la visibilité est légitime. La règle porte sur le crédit de classement et sur la transparence.

| Placement | Conforme aux règles de Google ? | Quoi dire à l'utilisateur |
|---|---|---|
| Référencement sponsorisé dans un annuaire ou une liste « meilleur X » | Oui | Il faut un lien `sponsored` ou `nofollow` et une mention visible |
| Sponsoring d'une newsletter ou d'un podcast | Oui | À signaler comme sponsorisé ; les liens dans un e-mail ne transmettent de toute façon pas de crédit de classement |
| Produit gratuit envoyé pour un test | Oui | Le testeur qualifie le lien et signale la relation (les règles de la FTC sur les recommandations s'appliquent aux États-Unis ; en France, mention claire du partenariat, voir le point de vigilance plus bas) |
| Article sponsorisé acheté sur une plateforme française (Paper Club, RocketLinks, Semjuice, Getfluence, Ereferer…) avec lien `sponsored` et mention visible | Oui | C'est un lien payant déclaré : juge-le sur l'audience et la valeur de citation, pas sur un gain SEO |
| Article invité payant avec un lien suivi | Non | Google le cite comme spam de liens. L'utilisateur décide ; applique les vérifications de site ci-dessous |
| Insertion payante dans un article existant (« niche edit », lien contextuel) | Non | Idem. Vérifie aussi que la phrase se lit naturellement et que la page est dans le sujet |
| Lien loué, payé au mois | Non | Idem. Le lien disparaît quand le paiement s'arrête : l'effet éventuel est donc temporaire |
| Lot de liens sur tout le site ou en pied de page | Non | Le schéma payant le plus facile à détecter. Risque plus élevé que des placements isolés |
| Liens de réseaux de blogs privés (PBN) | Non | À ne pas utiliser |

Un placement sponsorisé peut quand même valoir l'achat pour le trafic référent et la visibilité dans les IA. Les moteurs IA lisent la page, que le lien transmette ou non du crédit de classement. Juge-le sur l'audience et la valeur de citation, et ne promets jamais à l'utilisateur un gain SEO grâce à lui.

**Point de vigilance en France :** l'attribut `rel="sponsored"` répond à la règle de Google, pas à la loi. Le droit français demande en plus que le lecteur puisse identifier clairement un contenu publié contre rémunération comme publicitaire : mention visible du type « article sponsorisé », « publicité » ou « en partenariat avec [marque] ». Un publirédactionnel non signalé peut être qualifié de pratique commerciale trompeuse, et les créateurs de contenu rémunérés doivent afficher une mention de type « publicité » ou « collaboration commerciale ». Beaucoup de plateformes d'articles sponsorisés livrent par défaut un lien suivi sans mention : demande explicitement le lien `sponsored` et la mention, ou dis à l'utilisateur que le placement sort des règles de Google. Les secteurs réglementés (santé, finance, alcool) ont des contraintes publicitaires supplémentaires. Vérifie le cadre en vigueur ; ce n'est pas un avis juridique.

## Si l'utilisateur décide d'acheter des liens suivis

Énonce la règle et le risque une seule fois : un lien suivi payant sort des règles de Google, Google peut l'ignorer, et un schéma massif ou évident peut entraîner une action manuelle. Ensuite, aide l'utilisateur à acheter avec prudence. Sur une plateforme, chaque éditeur est un site distinct : applique donc ces vérifications à chaque site, pas à la plateforme dans son ensemble.

1. **Adéquation thématique.** Le site et la page traitent du sujet de l'utilisateur. Un lien hors sujet est le signe le plus net d'un achat.
2. **Trafic réel.** Un trafic naturel stable ou en hausse selon une estimation tierce. Un trafic plat ou en baisse sur un site qui publie tous les jours laisse penser que les articles sont le produit.
3. **Liens sortants.** Lis quelques articles récents. Des liens vers des casinos, des crédits ou des compléments alimentaires sans rapport signifient que le site vend à tout le monde.
4. **La page elle-même.** Pour une insertion : la page est indexée, reçoit des visites, et la nouvelle phrase s'accorde avec ce qui est déjà écrit.
5. **Texte d'ancre.** Des ancres de marque ou en langage courant. Les ancres en correspondance exacte avec un mot-clé sont le schéma que Google cite.
6. **Volume et rythme.** Quelques placements pertinents étalés dans le temps. Des dizaines en une semaine sur des sites similaires dessinent un schéma.
7. **Une trace.** Consigne l'URL, le prix, la date et l'attribut du lien de chaque placement, pour pouvoir qualifier ou retirer les liens plus tard.

Mesure le résultat sur les positions et le trafic de la page cible, pas sur le nombre de liens achetés.

## Évaluer un vendeur de liens

Quand l'utilisateur demande si une agence de link building ou une plateforme est sûre, vérifie :

1. **Vend-il des liens « dofollow » à un prix par lien ou selon le score d'autorité du domaine ?** C'est vendre du crédit de classement. Dis-le : ces liens sortent des règles de Google, et c'est à l'utilisateur de décider s'il l'accepte.
2. **Peut-il montrer les placements ?** Une vraie prise de contact produit des pages sur des sites qui ont leur propre audience et des auteurs nommés. Une liste de sites qui publient n'importe quoi contre paiement est un réseau.
3. **Les sites vendent-ils à tout le monde ?** Cherche une page « écrivez pour nous » sur tous les sujets, des liens sortants vers des casinos, des crédits ou des compléments alimentaires sans rapport, et un trafic plat ou en baisse.
4. **Le texte de l'ancre est-il à ton choix ?** Un vendeur qui te laisse choisir des ancres en correspondance exacte dans des articles invités propose le schéma que Google cite.
5. **Que contient son reporting ?** Des nombres de liens et des scores d'autorité seuls, sans positions ni trafic : les liens sont le produit.

Les agences qui vendent le travail (contenu, RP digitales, prise de contact en ton nom, et des placements qu'elles ne peuvent pas garantir) restent dans les règles.

## Si le profil a déjà des problèmes

- **Action manuelle dans la Search Console :** lis la notification dans la rubrique Sécurité et actions manuelles. Retire ou qualifie les liens que tu contrôles ou que tu as payés, documente ce que tu n'as pas pu retirer, puis dépose une demande de réexamen qui explique ce qui s'est passé et ce qui a changé.
- **Pas d'action manuelle, mais un passé d'achat de liens :** arrête d'acheter, demande le retrait ou un attribut `sponsored` là où tu as un contact, et concentre-toi sur les liens mérités. Google dit ignorer la plupart des liens de spam par ses algorithmes.
- **Désaveu :** Google ne recommande l'outil de désaveu que s'il y a une action manuelle, ou un grand nombre de liens payants ou de spam que tu as créés et qui risquent d'en provoquer une. Ne désavoue pas des liens simplement parce qu'un outil les note « toxiques ». Désavouer de bons liens peut nuire.
- **Crainte du negative SEO :** des liens de spam qui pointent au hasard vers un site sont courants et généralement ignorés. Surveille l'apparition d'une action manuelle au lieu de réagir à chacun.

## Transparence dans les recommandations de ce dépôt

Quand une recommandation implique de payer un site, un créateur ou un prestataire, dis-le clairement et nomme l'exigence (attribut du lien et information du public). Recommande plus d'une option, et signale quand un prestataire a une relation commerciale avec la personne qui le recommande.
