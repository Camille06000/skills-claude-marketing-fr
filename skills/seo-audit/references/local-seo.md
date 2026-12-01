# SEO local

Utilise cette fiche quand l'audit ou la demande porte sur un commerce local : fiche d'établissement Google (Google Business Profile), pack local, citations, avis ou pages par zone.

Aide les clients du coin à trouver la bonne entreprise, et transforme les recherches en appels, réservations et visites qualifiés. Diagnostique l'établissement et le contexte de recherche précis avant de prescrire des changements.

## Commence par le modèle d'activité

Lis le contexte produit existant dans `.agents/product-marketing.md` (ou `.claude/product-marketing.md`, y compris les anciennes installations en `product-marketing-context.md`). Ne demande que les faits manquants utiles à la demande :

- Type d'activité : les clients viennent dans un local, l'équipe se déplace chez les clients, les deux, ou tout se passe en ligne.
- Lieux d'exploitation réels, horaires avec du personnel présent, zone desservie, prestations et capacité.
- URL du site et des fiches ; propriété, validation, doublons, suspensions ou déménagements récents.
- Résultat attendu et preuves disponibles : appels qualifiés, réservations, visites, performances de la fiche, Search Console, données de conversion par établissement.

En France, demande aussi le numéro SIRET de chaque établissement : il identifie un lieu d'exploitation précis et sert de référence pour le nom, l'adresse et l'activité déclarés (vérifiables sur l'Annuaire des Entreprises ou sur Pappers).

Respecte le périmètre demandé. Une demande de description de fiche appelle une description, pas un audit complet imposé. Sans accès, fournis un plan provisoire et indique les preuves nécessaires ; ne rapporte jamais de constats inventés sur une fiche.

Pour l'éligibilité de la fiche, l'affichage de l'adresse, les doublons, les catégories et les fonctionnalités actuellement disponibles, lis [profile-and-citations.md](local-seo-profile-and-citations.md). Une activité 100 % en ligne demande un autre plan SEO. Une zone de chalandise n'est pas une collection de points de vente supplémentaires.

## Diagnostique le problème de recherche locale

Garde les deux surfaces séparées :

| Surface | À inspecter | Preuves à conserver |
|---|---|---|
| Maps / pack local | Bonne fiche, pertinence pour la requête, distance du chercheur, réputation | Requête, date d'observation, lieu de la recherche, appareil / contexte, URL de la fiche |
| Résultats naturels du site | Indexation, page d'établissement ou de prestation pertinente, contenu, liens internes | Requête, URL de la page, données Search Console si disponibles |

Google décrit le classement local par la pertinence, la distance et la notoriété. La distance varie selon la position du chercheur ; déclarer une zone desservie plus large ne crée pas un lieu physique plus proche. Ne promets ni une place dans les trois premiers ni un gain de positions chiffré.

Compare ce qui est comparable : mêmes requêtes, mêmes lieux, même méthode d'observation, même période. Une seule recherche faite depuis le bureau du gérant ne prouve pas la visibilité dans toute une ville. Sépare la demande de marque de la demande hors marque, et étiquette ce qui est estimation, fait observé ou hypothèse.

Exemples de requêtes locales françaises à observer : « plombier grenoble », « serrurier ouvert dimanche lyon 3 », « restaurant italien près de moi », « garage contrôle technique 38000 ». Pense aux arrondissements (Paris, Lyon, Marseille) et aux codes postaux, que les Français tapent souvent.

Traite en priorité le blocage que les preuves confirment :

1. Fiche erronée, non éligible, en double, non validée ou suspendue : règle le vrai problème avant d'ajouter du contenu promotionnel.
2. Les clients ne peuvent pas contacter l'entreprise ou s'y rendre correctement : corrige les informations de lieu, les horaires, les liens de destination et les parcours de conversion.
3. La demande pertinente n'est pas couverte : améliore l'exactitude des catégories, les informations sur les prestations et des pages par établissement utiles.
4. Confiance ou découverte faibles : travaille les vrais retours clients, les citations pertinentes et les mentions locales obtenues.

## Améliore la fiche et le référentiel de citations

Utilise [profile-and-citations.md](local-seo-profile-and-citations.md) pour le travail demandé sur la fiche ou les annuaires. Produis des modifications champ par champ, fondées sur des faits réels de l'entreprise, avec la valeur actuelle, la valeur proposée, la raison et les vérifications manquantes.

Construis une fiche de référence par établissement : nom réel, coordonnées publiques, horaires d'ouverture au public, identifiant de la fiche et URL de la page d'établissement correspondante. En France, ajoute le SIRET et l'adresse telle qu'elle figure au répertoire Sirene, pour vérifier la cohérence NAP (nom, adresse, téléphone). Garde à part une adresse d'exploitation privée quand les clients n'y viennent pas. Ne publie jamais une adresse de domicile masquée juste pour cocher une check-list de citations.

Le nettoyage des citations doit résoudre les identités contradictoires et les informations destinées aux clients. Donne la priorité aux cartes, aux annuaires locaux ou consulaires (CCI, chambre de métiers, mairie, office de tourisme) et aux annuaires sectoriels que les clients utilisent vraiment. En France, cela veut dire en premier lieu Pages Jaunes, Apple Plans, Bing Places et Waze, puis les plateformes du métier. Corrige les fiches existantes et fusionne les vrais doublons par les procédures prévues avant de créer d'autres fiches. Pour une campagne d'inscription d'un logiciel dans des annuaires de produits, utilise directory-submissions ; ses prérequis de lancement et ses règles sur les incitations ne sont pas une politique d'avis locaux Google.

## Obtiens des avis et réponds-y

Demande aux clients qui ont une vraie expérience un retour honnête, par une sollicitation neutre et avec le lien d'avis du bon établissement. Ne sélectionne pas que les clients satisfaits, n'achète pas d'avis, n'offre pas de contrepartie, n'impose pas de formulation et ne promets pas le retrait des critiques. Les règles de Google diffèrent de celles des autres plateformes d'avis (voir la fiche sur les programmes d'avis du skill referrals) ; lis la [politique d'avis Maps](https://support.google.com/contributionpolicy/answer/7400114?hl=fr) en vigueur.

**Point de vigilance en France :** publier ou faire publier de faux avis, ou présenter des avis comme authentiques sans pouvoir le justifier, relève des pratiques commerciales trompeuses, contrôlées par la DGCCRF. Une entreprise qui affiche des avis sur son propre site doit aussi informer sur la façon dont ils sont collectés et contrôlés. Vérifie le cadre en vigueur ; ceci n'est pas un avis juridique.

Exemple de demande : « Merci d'avoir fait appel à [entreprise]. Si vous souhaitez partager votre expérience, vous pouvez laisser un avis ici : [lien d'avis de l'établissement]. Votre retour sincère nous est utile, qu'il soit positif ou non. »

Réponds de façon précise et courtoise. Face à une réclamation, prends acte du problème et propose un moyen de contact privé adapté, sans dévoiler d'informations sur le client, sa santé, ses finances ou le chantier. En France, la réponse publique à un avis ne doit pas révéler de données personnelles (RGPD) ; les professions soumises au secret professionnel (santé, droit) doivent être encore plus prudentes. Signale une infraction aux règles par la procédure de la plateforme ; une opinion sincère défavorable n'est pas automatiquement supprimable.

Suis les retours récurrents et les améliorations de service en même temps que le volume et la fraîcheur des avis. Un objectif de note ne doit pas devenir un quota imposé aux équipes pour obtenir des avis au contenu dicté.

## Construis des pages d'établissement et de prestation utiles

Lis [location-pages-and-measurement.md](local-seo-pages-and-measurement.md) quand il s'agit de créer des pages, de préparer le schema local ou de mesurer les résultats.

Donne à chaque établissement réel une page de destination utile. Une page de zone desservie décrit une couverture vérifiée ; elle ne doit pas laisser croire à une agence qui n'existe pas. Publie une page ville seulement si elle apporte une information locale, une preuve ou une utilité réelle pour le client. Remplacer le nom de la ville dans un texte dupliqué ne crée pas cette valeur.

Renvoie les détails de mise en œuvre vers le skill existant concerné :

- **Le reste de ce skill (seo-audit) :** crawl, indexation, redirections, vitesse et diagnostic technique.
- **site-architecture :** hiérarchie des établissements, navigation et liens internes.
- **programmatic-seo :** passage à l'échelle d'un modèle de page justifié, appuyé sur des données réelles.
- **schema :** mise en place du balisage, une fois choisis des faits exacts et publics sur l'entreprise.
- **seo-geo :** visibilité dans les réponses des IA, quand cela fait partie de la demande.

## Rends une décision et un livrable exploitable

Pour un audit ou un plan, rends :

1. Le modèle d'activité, et l'établissement ou la surface de recherche précisément évalués.
2. Les constats, avec la source, la date, l'impact pour le client, le niveau de confiance et les preuves manquantes.
3. Les changements priorisés, avec un responsable et un moyen de vérifier que c'est fait.
4. Le livrable demandé : modifications de champs, tableau de nettoyage des citations, brouillons de réponses aux avis, plan de page d'établissement ou plan de mesure.
5. Des indicateurs de suivi liés aux actions de clients qualifiés, et pas seulement aux positions.

Pour une demande ciblée, livre directement le document et n'énonce que les hypothèses utiles. Rédiger un plan n'autorise pas en soi à modifier une fiche, à envoyer des messages aux clients ni à s'inscrire dans des annuaires ; pour l'exécution, tiens-toi aux autorisations que l'utilisateur a déjà données.

## Sources

Vérifie les règles en vigueur de la plateforme quand une recommandation en dépend. Les fiches renvoient directement à la documentation Google concernée, y compris sur la fonction Questions-réponses retirée et sur la différence entre validité Schema.org et éligibilité aux résultats enrichis Google.
