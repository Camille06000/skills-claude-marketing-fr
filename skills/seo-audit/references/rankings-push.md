# Poussée de positions

Un audit repère ce qui est cassé. Cette fiche couvre l'étape suivante : faire passer en première page des pages déjà positionnées, et mettre en ligne de nouvelles pages pour qu'elles démarrent bien. Les deux coûtent moins cher que de gagner une requête en partant de zéro, parce que Google a déjà jugé le site pertinent.

## Trouver les candidates

Dans la Search Console, extrais les paires requête + page sur les 28 derniers jours (compare avec la période précédente pour écarter les pics ponctuels) :

| Catégorie | Filtre | Type de correctif |
|--------|--------|----------|
| **À portée de main** | Position moyenne de 8 à 20, impressions au-dessus d'un seuil adapté au site (souvent 100 par mois ou plus) | Contenu et liens |
| **Taux de clics faible** | Position 1 à 5, CTR nettement inférieur à celui d'autres pages à des positions similaires | Title et meta description |
| **Près du sommet** | Position 4 à 7 sur une requête qui génère du chiffre d'affaires | Contenu, liens et format adapté à l'extrait optimisé (featured snippet) |

**Réserve sur les données :** une erreur d'enregistrement de la Search Console a faussé le nombre d'impressions du 13 mai 2025 au 27 avril 2026, ce qui a aussi touché le CTR et la position moyenne ; les clics n'ont pas été touchés. Ne compare pas les impressions, le CTR ni la position de part et d'autre du 27 avril 2026 : compare les clics, ou garde les deux périodes du même côté de cette date. (Page « Anomalies dans vos données » de la Search Console, avril 2026.)

Priorise selon la valeur business : une requête en 11e position qui amène des demandes de démo vaut mieux qu'un terme de glossaire en 9e position avec trois fois plus d'impressions. Par exemple, « logiciel de facturation artisan » en 11e position passe avant « définition facture d'acompte » en 9e position.

Avant de toucher une page, vérifie la **cannibalisation** : si deux de tes pages se positionnent sur la même requête, les positions font souvent le yo-yo entre les deux et aucune ne monte. Choisis une page propriétaire de la requête, fusionnes-y les parties utiles de l'autre, et redirige (301).

## Diagnostiquer face au top 3

Ouvre les trois résultats placés au-dessus de toi et note, pour chacun, la raison concrète pour laquelle il gagne. En général, c'est l'une de celles-ci :

- **L'intention.** Ils répondent à la question que pose l'internaute ; ta page répond à une question voisine. Une requête sur les prix à laquelle répond une page de fonctionnalités perd.
- **Une section manquante.** Ils traitent une sous-question que tu sautes. Le bloc « Autres questions posées » et les intertitres des premiers résultats montrent ce que les internautes attendent.
- **La fraîcheur.** Leurs faits, leurs captures d'écran ou leur année sont à jour, pas les tiens.
- **Le format.** Ils ont le tableau, les étapes ou l'outil que la requête appelle.
- **Les liens.** Ils reçoivent des liens de pages plus nombreuses et plus fortes, sur leur site et en dehors.

Si tu ne peux pas nommer de raison, ne tente pas une réécriture au hasard. L'écart vient plus probablement de l'autorité que du on-page, et le correctif passe par les liens (le skill **link-building**, lancé chaque semaine sous forme de boucle `backlink-prospecting` dans `marketing-loops`) plutôt que par le contenu.

## Faire le plus petit changement qui comble l'écart

- **Réponds à la requête dans les deux premières phrases**, puis développe. C'est aussi le passage que les AI Overviews et les assistants IA ont tendance à citer.
- **Ajoute la section manquante**, sans réécrire toute la page. Une page déjà positionnée a des signaux qui méritent d'être conservés.
- **Place la requête dans le title et le H1** si ça se lit naturellement. Si le title est déjà aligné, n'y touche pas.
- **Ajoute des liens internes vers la page** depuis tes pages liées les plus fortes, avec une ancre qui décrit la cible. C'est souvent le levier le plus puissant à lui seul, et le plus négligé.
- **Rafraîchis ce qui est périmé** : faits, captures d'écran, année, liens cassés.
- **Pour un taux de clics faible uniquement**, change le title et la meta description et rien d'autre, pour pouvoir attribuer le résultat. Modèles dans [title-tags.md](title-tags.md).

Note la position, les impressions et le CTR de départ, puis attends 3 à 4 semaines avant de juger ou de modifier à nouveau la page. Les positions mettent du temps à se stabiliser après une modification, et des changements empilés empêchent de savoir ce qui a marché.

Si deux séries de modifications ne font rien bouger, arrête de modifier. La page est probablement limitée par un décalage d'intention (Google veut un autre type de page) ou par l'autorité, et plus de travail on-page ne corrigera ni l'un ni l'autre.

## Mettre en ligne une nouvelle page

Une nouvelle page doit sortir avec tout ce qu'il lui faut pour être trouvée, pour ne pas passer des mois orpheline :

- [ ] Liens internes depuis au moins trois pages existantes pertinentes, avec des ancres descriptives
- [ ] Title et meta description uniques, alignés sur la requête visée
- [ ] Un seul H1, cohérent avec le title
- [ ] Canonical autoréférente
- [ ] Ajoutée au sitemap XML
- [ ] Données structurées quand le type de page s'y prête (voir `schema`)
- [ ] Contenu principal présent dans le HTML rendu côté serveur, pas seulement après l'exécution du JavaScript
- [ ] Indexable : pas de `noindex` oublié, pas de blocage dans le robots.txt
- [ ] Reliée au bon parcours de conversion (voir `cro`)

Une fois la page en ligne, demande son indexation une seule fois dans la Search Console. Redemander n'accélère rien. Si la page n'est toujours pas indexée après quelques semaines, cherche les causes dans la section Indexation de l'audit au lieu de la soumettre à nouveau.

## Le faire tourner régulièrement

La boucle de poussée des pages à portée de main, dans `marketing-loops`, lance cette méthode chaque semaine avec un suivi d'état, des délais d'attente et une règle d'arrêt. La recette « opérateur SEO » du même skill la combine avec les autres boucles SEO.
