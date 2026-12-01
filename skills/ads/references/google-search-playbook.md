# Playbook Google Search (B2B)

Des règles de pilotage de Google Ads qui partent de l'intention : où dépenser en premier, comment structurer le compte, quand assouplir les types de correspondance, et comment garder les enchères intelligentes braquées sur le chiffre d'affaires plutôt que sur des formulaires sans valeur. Pour la mécanique de génération des annonces responsives (RSA), voir [rsa-output-spec.md](rsa-output-spec.md).

## Sommaire

- L'échelle d'intention
- Enchérir sur sa marque (et le test de la pause)
- Capter avant de créer
- Structure du compte
- Mots clés et types de correspondance
- Mots clés à exclure
- Le rituel hebdomadaire des termes de recherche
- Enchères selon le volume de conversions
- Conversions hors connexion
- Niveau de qualité et pages de destination
- PMax en B2B
- Repères et tableau de bord hebdomadaire

## L'échelle d'intention

La dépense s'ouvre barreau par barreau. Chaque niveau ne se débloque qu'une fois que celui du dessous a prouvé qu'il se transforme en *pipeline* :

1. **Marque** : « ils te veulent, toi » (nom de marque, marque + tarifs / connexion). Les clics les moins chers, la conversion la plus forte. Toujours actif.
2. **Hors marque à forte intention** : prêt à acheter (« logiciel de prospection par e-mail », « meilleur CRM pour agence »). Le centre de profit ; l'essentiel du budget vit ici.
3. **Concurrents** : en train d'évaluer des alternatives (« alternative à [concurrent] », « [concurrent] vs »). CPC plus élevé, taux de conversion plus bas ; à utiliser de façon sélective, avec des pages de comparaison dédiées.
4. **Conscient du problème** : a le problème, n'est pas en phase d'achat (« comment développer sa prospection commerciale »). Retour sur investissement plus long ; seulement quand les niveaux 1 et 2 fonctionnent.
5. **Génération de demande / notoriété** : requête large, Display, YouTube. En dernier, et seulement avec le budget restant.

**Ne saute pas de barreau.** Dépenser large avant d'avoir la preuve sur la forte intention, c'est ainsi que les comptes B2B brûlent leur budget sans rien dans le CRM.

**Point de vigilance en France (niveau 3) :** enchérir sur le nom d'un concurrent comme mot clé est une pratique courante, mais l'usage de sa marque dans le texte de l'annonce est restreint par Google quand la marque a fait l'objet d'une réclamation, et une annonce qui crée la confusion ou dénigre le concurrent expose à un risque juridique. Les pages de comparaison doivent rester objectives et vérifiables. Vérifie le cadre en vigueur ; ce n'est pas un avis juridique.

## Enchérir sur sa marque (et le test de la pause)

Enchéris sur ta marque par défaut : si tu ne le fais pas, tes concurrents le feront, et tu paieras en contrats perdus plutôt qu'en clics. L'exception : si tu es le seul enchérisseur et que le référencement naturel occupe toute la page de résultats, teste la mise en pause de la marque et surveille le **total des conversions de marque (payant + naturel)**, pas seulement le payant. Si le total tient, tu te cannibalisais ; s'il baisse, réactive. Plafonne le budget de marque : il en faut rarement beaucoup, et les budgets partagés laissent la marque tout manger (voir plus bas).

## Capter avant de créer

Le Search **récolte la demande existante** ; il ne peut pas en créer. Si ta catégorie n'a quasiment aucun volume de recherche, dis-le, et place le budget en amont (LinkedIn, Meta, YouTube) au lieu de forcer des mots clés que personne ne tape. La demande se crée sur les réseaux sociaux ; le Search est l'endroit où tu l'attrapes quand elle retombe.

En France, les volumes de recherche B2B sont souvent bien plus faibles que sur les marchés anglophones. Vérifie les volumes sur le ciblage France et en français (Outil de planification des mots clés, Haloscan ou équivalent) avant de bâtir la structure : cela renforce la règle de consolidation ci-dessous.

## Structure du compte

Le découpage minimum viable, chaque campagne ayant un **budget indépendant** :

- **Marque** (son propre budget, jamais partagé)
- **Hors marque à forte intention** (une campagne, des groupes d'annonces thématiques par solution)
- **Concurrents** (budget et messages propres : son économie CPC / taux de conversion est différente)
- **Remarketing** (séparé du Search)

Pourquoi des budgets indépendants : dans un budget partagé, la campagne la moins chère et la plus convertissante (toujours la marque) affame celles dont tu as vraiment besoin de tirer des données. Le compte paraît rentable sur le papier et reste aveugle partout où ça compte.

- **Des groupes d'annonces thématiques, pas des SKAG** (un seul mot clé par groupe) : 5 à 15 mots clés étroitement liés, qui partagent une même intention et auxquels une seule promesse peut répondre. Si deux mots clés demandent des pages de destination ou des propositions de valeur différentes, scinde le groupe. 2 à 3 RSA par groupe d'annonces.
- **Règle de consolidation :** une campagne qui ne peut pas atteindre environ 15 à 30 conversions par mois ne peut pas nourrir les enchères intelligentes. Fusionne-la. En B2B à faible volume, des campagnes moins nombreuses et mieux alimentées battent les structures élaborées.
- **Réglages par défaut à inverser sur toute nouvelle campagne Search :** décoche les partenaires du Réseau de Recherche et le Réseau Display tant qu'ils n'ont pas fait leurs preuves ; règle le ciblage géographique sur **« Présence »** (les personnes qui se trouvent physiquement dans la zone ciblée ; l'option par défaut, « Présence ou intérêt », diffuse aussi auprès de personnes qui s'y intéressent seulement) ; souviens-toi que le ciblage linguistique se fonde sur la langue de l'interface Google de l'utilisateur, pas sur la langue de la requête. Pour une cible France, pense aussi à préciser si tu veux inclure ou non les départements et régions d'outre-mer, et à traiter à part la Belgique, la Suisse et le Luxembourg francophones si tu y vends.
- **Ne te fais pas concurrence :** le même mot clé, au même type de correspondance, dans plusieurs groupes d'annonces, divise tes données et enchérit contre ton propre compte. Utilise les exclusions pour que chaque requête n'ait qu'une seule destination.

## Mots clés et types de correspondance

Tire tes mots clés de la façon dont **les acheteurs décrivent le problème** (les mots des appels commerciaux, ton propre rapport sur les termes de recherche, les annonces des concurrents), pas de la façon dont tu décris le produit. Un mot clé à 50 recherches par mois et à l'intention claire bat un mot clé à 5 000 recherches et à l'intention floue. Étiquette chaque mot clé par niveau d'intention.

Rappel de notation, avec un exemple en français :

| Type de correspondance (interface française) | Notation | Exemple |
|---|---|---|
| Mot clé exact | `[mot clé]` | `[logiciel de facturation]` |
| Expression exacte | `"mot clé"` | `"logiciel de facturation"` |
| Requête large | `mot clé` | `logiciel de facturation` |

**Progression des types de correspondance, dans cet ordre :**

1. Lance les termes à forte intention en **expression exacte + mot clé exact** (l'exact correspond quand même aux variantes proches ; l'expression exacte est le cheval de trait du B2B), en CPC manuel ou en « Maximiser les conversions » tant que le volume est faible.
2. Fouille le rapport sur les termes de recherche chaque semaine (rituel ci-dessous).
3. N'introduis la **requête large qu'après** : 30 conversions par mois ou plus dans la campagne, ET des enchères intelligentes actives, ET une liste d'exclusions serrée. La requête large sans ces trois conditions est un don à Google.

**AI Max pour les campagnes sur le Réseau de Recherche** obéit au même verrou. La fonctionnalité fait correspondre des recherches au-delà de ta liste de mots clés, peut réécrire le texte de l'annonce pour coller à la recherche, et peut envoyer les clics vers une autre page de ton site (extension d'URL finale). Elle est conçue pour les questions plus longues et plus précises que les acheteurs tapent désormais, mais en B2B elle peut aussi faire atterrir un acheteur sur une page carrières ou un article de blog. Si tu la testes : exclus les URL qui ne doivent pas recevoir de trafic publicitaire, passe en revue les termes de recherche et les pages de destination qu'elle a choisis lors du rituel hebdomadaire, et compare avec une campagne qui ne l'utilise pas.

## Mots clés à exclure

Listes de départ à appliquer dès la création :

- **Parasites universels :** gratuit, pas cher, emploi, salaire, recrutement, carrière, stage, alternance, étudiant, cours, tuto, formation, certification, pdf, modèle, exemple gratuit, forum, wikipédia, connexion (sauf dans les campagnes de marque)
- **Intention de recherche d'information :** « c'est quoi », « qu'est-ce que », « comment faire », « exemples », « signification », « définition »
- **Collisions de catégorie :** les termes que ta catégorie partage avec une catégorie sans rapport (tu vends de l'engagement commercial ? exclus « engagement collaborateur » ; tu vends un logiciel de paie ? exclus « fiche de paie gratuite »)
- **Ta marque en exclusion dans les campagnes hors marque** : cela renvoie le trafic de marque vers la campagne de marque, là où il doit aller

Attention à « formation » et « certification » : si tu es un organisme de formation, ces termes sont ton cœur de cible, pas des parasites. Adapte la liste au métier avant de l'appliquer.

**Le piège du fonctionnement des types de correspondance :** un mot clé à exclure en requête large exige la présence de TOUS ses mots (dans n'importe quel ordre). L'exclusion en requête large « essai gratuit » ne bloque **pas** « gratuit » seul. L'exclusion en expression exacte bloque les expressions dans l'ordre ; l'exclusion en mot clé exact ne bloque que cette requête précise. La plupart des sur-blocages et sous-blocages accidentels viennent de là. Autre piège propre au français : les mots clés à exclure ne couvrent pas automatiquement les variantes proches. Ajoute toi-même le pluriel, le féminin et les formes sans accent (« gratuit », « gratuite », « gratuits » ; « carrière », « carriere »).

**N'exclus pas à l'excès :** chaque exclusion réduit la couverture, et l'effet se cumule vite aux volumes du B2B. Exclus ce qui est clairement faux, pas ce qui est seulement incertain : un terme ambigu mérite plus de données avant d'être coupé.

## Le rituel hebdomadaire des termes de recherche

Une fois par semaine et par campagne, trois passages :

1. **Gaspillage :** termes avec de la dépense (3 clics ou plus) et zéro conversion → exclus ceux qui sont hors sujet.
2. **Gagnants :** termes de recherche qui convertissent et qui ne sont pas encore des mots clés → ajoute-les en mot clé exact ou en expression exacte dans le bon groupe d'annonces.
3. **Dérive :** correspondances en requête large ou en expression exacte qui attirent des sens voisins mais faux → resserre le type de correspondance ou exclus la dérive.

## Enchères selon le volume de conversions

| Conversions par mois (campagne) | Stratégie |
|---|---|
| 0–15 | CPC manuel ou « Maximiser les conversions » (sans cible) |
| 15–30 | « Maximiser les conversions » |
| 30 et plus, stable | CPA cible : fixé au niveau de ton CPA réel des 30 derniers jours, ou légèrement au-dessus |
| Vraies valeurs de chiffre d'affaires remontées | ROAS cible |

Règles pratiques : les enchères intelligentes ont besoin d'environ 30 conversions en 30 jours par campagne pour apprendre. Fixe le CPA cible près du réel : une cible trop agressive étouffe la diffusion (Google arrête simplement d'enchérir). Modifie les cibles par **paliers de ±10 à 15 % et attends 1 à 2 semaines** ; chaque changement relance l'apprentissage, donc pas de modification sous le coup de la panique pendant la période d'apprentissage. Fonctionnement du budget : une campagne peut dépenser jusqu'à **2 fois son budget quotidien** dans une journée (Google équilibre sur le mois ; un dépassement sur un jour est normal). Une campagne limitée par son budget et qui convertit voit souvent son CPA *baisser* quand tu augmentes le budget, parce que des enchères intelligentes contraintes sous-performent.

## Conversions hors connexion

Le geste au plus fort impact dans un compte Google B2B : **réimporter les résultats du CRM** (lead qualifié par les ventes ou SQL, opportunité, affaire gagnée) dans Google, via le GCLID et l'importation des conversions hors connexion ou via une intégration native du CRM, avec les vrais montants des affaires. Tant que ce n'est pas fait, les enchères intelligentes optimisent vers les formulaires envoyés et t'achètent des leads sans valeur (voir le piège de l'optimisation vers la qualité dans [b2b-paid-playbook.md](b2b-paid-playbook.md)). En B2B, les clics se transforment en contrats en 60 à 180 jours : les conversions comptées dans la plateforme ne diront jamais la vérité à elles seules. Rapproche avec le CRM chaque mois ; c'est le CRM qui a raison.

**Point de vigilance en France :** le GCLID et les données de leads renvoyées à Google (e-mail ou téléphone hachés pour le suivi avancé des conversions) sont des données personnelles. Leur collecte dépend du consentement recueilli par le bandeau de cookies, et le mode Consentement de Google doit refléter ce choix. Attends-toi donc à ce qu'une partie des clics ne puisse pas être rapprochée du CRM. Mentionne cet usage dans la politique de confidentialité et fais valider le montage par le référent RGPD. Vérifie le cadre en vigueur.

## Niveau de qualité et pages de destination

Le niveau de qualité (de 1 à 10, par mot clé) = CTR attendu + pertinence de l'annonce + convivialité de la page de destination. Un niveau de qualité bas, c'est payer plus cher pour la même position : **corrige la composante faible avant de monter l'enchère.** Les règles de page de destination qui le font bouger : la cohérence du message (le titre de la page reprend la promesse de l'annonce et la requête, pas une page d'accueil générique) ; une seule mission et un seul CTA par page ; la vitesse ; la preuve au-dessus de la ligne de flottaison. **La longueur du formulaire est un filtre d'intention :** les formulaires courts achètent du volume de moindre qualité, les formulaires plus longs et qualifiants achètent moins de leads mais meilleurs. Accorde-la à l'événement de conversion que tu renvoies à Google.

## PMax en B2B

Classement par valeur : **Search marque > Search hors marque à forte intention > remarketing > PMax > génération de demande large.** PMax ne mérite du budget qu'une fois les gains moins chers et plus lisibles exploités à fond. Ne le lance jamais comme première campagne, ni sur un suivi fragile, ni sur de tout petits budgets.

Garde-fous quand tu le lances : **exclusions de marque** au niveau du compte (sinon il cannibalise le Search de marque et s'en attribue le mérite) ; signaux d'audience issus de tes données first-party ; mots clés à exclure dès le premier jour ; conversions hors connexion importées *avant* de monter en budget ; contrôle de la qualité CRM des leads PMax par campagne. S'ils se transforment en pipeline deux fois moins souvent que les leads Search, PMax a l'air bon marché et coûte cher en réalité. Google génère automatiquement une mauvaise vidéo si tu n'en fournis pas. En France, des signaux d'audience first-party supposent une liste de clients ou de prospects collectée et importée dans le respect du RGPD.

Vérifie par principe le recoupement avec le Search. Dans une étude de février 2025 portant sur 503 comptes qu'il gère, Optmyzr (éditeur d'un outil PPC) a constaté que 91 % présentaient un recoupement exact de mots clés entre Search et PMax, touchant 56 % de 5 768 campagnes Search. Cela mesure la fréquence du recoupement ; cela ne dit rien de la dépense qu'il coûte. Pour l'évaluer sur ton compte, compare les insights sur les termes de recherche de PMax avec tes mots clés Search, et cherche les termes de marque et à forte intention que le Search remporterait à moindre coût.

## Repères et tableau de bord hebdomadaire

Fourchettes Search pour le SaaS B2B (volontairement larges ; cale-toi sur tes 30 premiers jours) : marque, CTR de 8 à 20 %, taux de conversion de 15 à 40 % ; hors marque à forte intention, CTR de 2 à 6 %, taux de conversion de 3 à 10 %, CPC de 8 à 40 € et plus, coût par lead de 80 à 400 € et plus ; les termes concurrents ont un CPC plus élevé et un taux de conversion plus bas que le hors-marque. Ces fourchettes viennent de praticiens américains et étaient exprimées en dollars : prends-les comme des ordres de grandeur. Sur le marché français, les CPC sont souvent différents ; ce sont tes propres chiffres qui font foi.

Tableau de bord hebdomadaire, exactement huit chiffres : dépense · leads · coût par lead · taux de passage lead → SQL (depuis le CRM) · SQL · coût par SQL · taux d'impressions sur le Réseau de Recherche · principaux termes de recherche gaspillés. Diagnostic : le **taux d'impressions perdues sur le Réseau de Recherche (budget)** comparé au **taux d'impressions perdues (classement)** te dit si tu es limité par l'argent ou par le classement de l'annonce (Ad Rank). Problèmes différents, corrections différentes. Si les huit chiffres sont sains et vont dans le bon sens, le compte est sain.

---

*Filiation du cadre : adapté (reformulé et restructuré) à partir de playbooks de praticiens, notamment les ads-skills d'Ivan Falco. Les repères chiffrés sont des points de départ rapportés par des praticiens : recalibre-les sur ton propre compte.*
