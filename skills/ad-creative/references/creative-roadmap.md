# La boucle de stratégie créative

La génération (Modes 1 à 3) répond à « fais-moi des annonces ». Cette fiche répond à la question qui vient avant : **quelles annonces méritent d'être produites, dans quel ordre, à quel coût de production**, et comment la rétrospective transforme les résultats de chaque mois en plan pour le mois suivant. C'est la boucle de travail permanente d'un stratège créatif, menée par un agent, avec un humain qui décide.

```
Signaux → Concepts (classés selon leurs preuves) → Feuille de route (par niveaux, vérifiée par rapport à la capacité) → Briefs → [production en Modes 1 à 3] → Rétrospective mensuelle → retour dans la réserve (icebox)
```

---

## Étape 1 : Lis les trois signaux

La direction créative naît de la synthèse de trois sources de signaux indépendantes. Une seule source induit en erreur : le compte te dit ce qui a marché *parmi ce que tu as essayé*, les clients te disent pourquoi ils achètent *avec leurs mots*, et le contenu organique te dit ce que l'audience *choisit de regarder quand personne ne paie*.

| Signal | Ce qu'il faut récupérer | Comment |
|---|---|---|
| **Performance du compte** | Gagnants et perdants par angle, hook, format ; métriques du funnel par concept (voir le funnel de diagnostic dans [hook-system.md](hook-system.md)) ; état de fatigue | CLI `google-ads` / `meta-ads` / `linkedin-ads` / `tiktok-ads` (voir « Intégrations d'outils » dans SKILL.md) |
| **Clients / marque** | Mots exacts de la douleur, du désir, de l'objection ; usages inattendus ; qui achète *vraiment* par rapport à qui est ciblé | Le corpus d'entrées ancrées (`inputs/reviews/`, `inputs/comments/`), notes d'appels commerciaux, thèmes du service client, selon **customer-research** |
| **Organique externe** | Ce que la niche regarde sans publicité : meilleurs contenus organiques, leurs hooks, formats, vocabulaire ; annonces concurrentes diffusées assez longtemps pour qu'on les suppose rentables | **scraping**, les outils d'écoute sociale du skill **social**, bibliothèques publicitaires (dont la Bibliothèque publicitaire de Meta), **competitor-profiling** |

**Rythme :** une analyse approfondie mensuelle (60 à 90 min, les trois sources, qui alimente la feuille de route du mois) et une mise à jour hebdomadaire d'environ 20 minutes (ce qui a changé : nouveaux gagnants et perdants, nouveaux thèmes dans les avis, tout ce qui décolle en organique). La recherche qui va au-delà de ce dont la prochaine décision a besoin est du travail pour rien : chaque séance de synthèse doit se terminer par des concepts, pas par des notes.

**Règle de confiance :** chaque enseignement que l'agent fait remonter doit porter son justificatif : quel avis, quelles métriques de quelle annonce, quelle publication organique. Un enseignement sans source n'entre pas dans la réserve. (Mêmes règles d'ancrage que partout ailleurs dans ce skill.)

**Point de vigilance en France :** les commentaires, avis et notes d'appels contiennent des données personnelles. N'en garde que les mots utiles, sans nom ni coordonnées, et respecte les règles RGPD de l'annonceur sur leur conservation. Ce que tu récupères d'une bibliothèque publicitaire ou d'un compte organique sert à comprendre un angle, jamais à copier une annonce.

---

## Étape 2 : Transforme les signaux en concepts classés selon leurs preuves

Un **concept** est une hypothèse créative testable : *segment × motivation × angle × format*, avec ses preuves jointes. « De l'UGC pour les mamans » n'est pas un concept ; « jeunes parents privés de sommeil (d'après plus de 40 avis qui parlent des biberons de 3 h du matin) × « assez silencieux pour ne pas réveiller le bébé » × démo avant / après × vidéo POV tournée de nuit » en est un.

Classe chaque concept selon la preuve la plus solide qui le soutient :

| Niveau | Preuve | Poids |
|---|---|---|
| 1 | Ton propre compte : une annonce qui convertit avec le même angle ou le même segment | Le plus fort : itère et prolonge |
| 2 | Les mots exacts de tes clients : un vocabulaire qui revient dans les avis ou les appels | Fort : construis de nouvelles créations dessus |
| 3 | Une création concurrente diffusée depuis plus de 60 jours (supposée rentable) | Bon : adapte l'angle, jamais l'annonce |
| 4 | Engagement organique dans la niche (vues et enregistrements non payés sur le thème) | Moyen : valide d'abord à petit prix |
| 5 | Schéma venu d'une autre niche (a marché dans une catégorie voisine) | Faible : en réserve jusqu'à confirmation |
| 6 | Intuition de l'équipe, sans signal externe | Le plus faible : test basse fidélité ou abandon |

Plus la preuve est forte, plus le concept gagne en *priorité* dans la feuille de route : une place plus tôt dans la sélection. Le niveau de production est une décision à part, fixée par la solidité de la validation, les éléments existants, la capacité et le risque : même un concept de niveau 2 fondé sur les mots des clients commence en basse fidélité tant qu'il n'a pas montré de signal dans le funnel. Les intuitions ne sont pas interdites : elles passent simplement en dernier, et à petit prix.

---

## Étape 3 : Adapte-toi à l'état du compte

Le bon mélange créatif dépend de l'état dans lequel se trouve le compte, parmi deux. Pose le diagnostic avant de bâtir la feuille de route : un plan construit pour le mauvais état gâche le mois.

**État d'exploration** : rien ne marche (ou rien de nouveau) :
- Va **large, pas profond** : surtout des concepts entièrement nouveaux, sur des segments et des angles différents ; garde les itérations en petite minorité, car itérer sur des perdants multiplie les perdants
- **Redéfinis la « victoire » métrique par métrique** : faute de gagnant sur tout le funnel, une amélioration sur une seule métrique (hausse du taux de rétention, baisse du CPC, hausse du CVR) dans n'importe quel test est une piste à creuser ; voir le funnel de diagnostic
- N'itère **que sur les pistes** qui ont montré un signal ; tout le reste reste exploratoire
- Causes profondes fréquentes à vérifier pendant les tests : la création est ennuyeuse (prudente, déjà vue), le message est trop compliqué, l'offre ou la proposition de valeur unique n'est pas claire, ou les CPM pénalisent une audience trop étroite

**État de montée en charge** : un ou plusieurs concepts convertissent de façon rentable :
- Va **en profondeur sur le gagnant** tant que la fenêtre est ouverte : une sélection menée par le gagnant, faite de variations visuellement distinctes du concept gagnant (même message, nouvelle exécution ; les quasi-doublons cannibalisent surtout la portée de l'original et ne t'apprennent rien de neuf, donc les variations doivent être visiblement différentes), plus une voie de remix (réexécutions du même concept sur un autre ton ou un autre registre émotionnel) et des sondages de sous-angles qui creusent *à l'intérieur* du segment gagnant ; ajuste la répartition au budget, à la vitesse de fatigue et à la cadence de production
- Garde une petite part d'exploration, même en pleine montée en charge : les gagnants s'usent, et le prochain gagnant est rarement une itération de l'actuel
- La vitesse compte davantage dans cet état : une fenêtre de montée en charge a une fin

---

## Étape 4 : Le document de feuille de route

Tiens un seul document vivant (suggestion : `roadmap.md` à côté du corpus d'entrées ancrées) avec trois horizons :

```
## Réserve (icebox) : tous les concepts, avec niveau de preuve + source, rien de planifié
## Ce trimestre     : 2 à 4 thèmes choisis dans la réserve (les paris), avec le « pourquoi maintenant »
## Ce mois-ci       : la sélection : concept | niveau de preuve | niveau de production | responsable | statut
```

Chaque concept de la sélection du mois reçoit un **niveau de production** :

| Niveau | Coût | Ce que c'est | À utiliser pour |
|---|---|---|---|
| **T1 : Itération** | Quelques heures | Nouveau hook, nouvelle légende ou nouveau recadrage sur un élément existant | Prolonger des gagnants confirmés |
| **T2 : Remix** | Quelques jours | Nouvelle création à partir d'images, de rushes ou d'éléments existants, ou de génération par IA | Les concepts avec des preuves correctes ou un premier signal en basse fidélité |
| **T3 : Production** | Quelques semaines | Tournage entièrement nouveau, créateurs, réalisation complète | Uniquement les angles prouvés sur ton propre compte ou qui ont déjà montré un signal dans le funnel en basse fidélité (échelle de fidélité dans [hook-system.md](hook-system.md)) |

**Vérification de la capacité, la règle qui garde les feuilles de route honnêtes :** compte ce que l'équipe (ou le pipeline d'IA) peut produire *avec la qualité voulue* ce mois-ci, et bâtis la feuille de route sur ce nombre. Une sélection de 20 concepts face à une vraie capacité de 8 ne produit pas 20 annonces ; elle en produit 20 bâclées et une équipe épuisée. Coupe selon le classement des preuves jusqu'à ce que la sélection rentre.

À partir de la sélection, rédige **un brief par concept** (segment, motivation + source mot pour mot, angle, format, lignes de la matrice de hooks, niveau de production, métrique de réussite) et confie chacun aux Modes 1 à 3 pour la production. Si le concept fait intervenir un créateur, le brief précise aussi la mention de partenariat commercial et l'accord sur le droit à l'image ; s'il repose sur des images ou des voix générées par IA, il indique comment elles seront signalées quand le cadre l'exige.

---

## Étape 5 : La rétrospective créative mensuelle

Dernière étape de la boucle, première entrée de la suivante. Un document par mois (suggestion : `retros/YYYY-MM.md`) :

```
## Gagnants          : concept, chiffres du funnel, et le POURQUOI (quel élément a fait la différence)
## Perdants          : concept, endroit du funnel où il est mort, hypothèse sur la raison
## Victoires métrique : perdants sur tout le funnel mais forts sur une métrique (ce sont des pistes, pas des échecs)
## Enseignements     : notes sur les schémas → réinjectées dans la réserve sous forme de concepts nouveaux ou révisés
## Abandons          : concepts retirés de la réserve, avec la raison
## Prochaine sélection : premier jet du mois suivant, classements de preuves mis à jour
```

Règles de la rétrospective :

- **Juge les concepts, pas les annonces.** Trois exécutions d'un même concept qui échouent disent que le concept est mauvais ; une seule qui échoue dit que l'exécution l'était.
- **Lis le funnel, pas la colonne ROAS.** Le funnel de diagnostic dit *quoi* corriger ; le ROAS seul dit seulement *que* quelque chose ne va pas.
- **Assez de données avant de trancher** : respecte les seuils d'impressions et de dépenses des « Erreurs fréquentes » et les systèmes de décision du skill **ads** ; une lecture sur deux jours, c'est pile ou face.
- **Chaque enseignement atterrit quelque part** : mise à jour de la réserve, nouveau classement des preuves, ou abandon. Une rétrospective qui ne change rien à la feuille de route était une réunion, pas une rétrospective.

Pour faire tourner cette boucle à un rythme fixe (rétrospective le 1er du mois, mise à jour le lundi, lots quotidiens en Mode 3), voir les boucles créatives du skill **marketing-loops**.

---

## Pièges à éviter

- **Bâtir la feuille de route sans diagnostic** : une sélection construite avant d'avoir lu les trois signaux est une liste de souhaits ; tester sans diagnostic n'est pas une stratégie
- **Des sélections chargées en itérations en état d'exploration** : on peaufine des perdants pendant que le vrai problème (angle, offre, audience) reste non testé
- **Ignorer la capacité** : un plan que l'équipe ne peut pas produire avec la qualité voulue est un plan pour produire du remplissage
- **Des concepts sans preuve qui passent devant** : l'intuition de la personne la plus bruyante part en tournage T3 pendant que les mots des clients (niveau 2) dorment dans la réserve
- **La rétrospective pour la forme** : on célèbre les gagnants, rien n'est reclassé, la réserve n'est pas touchée
- **L'autosatisfaction en montée en charge** : 100 % de la sélection sur des variations du gagnant ; quand le gagnant s'use, le pipeline est vide
