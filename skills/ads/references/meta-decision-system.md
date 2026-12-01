# Système de décision Meta (B2B)

Un moteur chiffré pour couper, garder ou augmenter les annonces Meta. Chaque seuil découle d'un seul chiffre d'ancrage : les décisions deviennent un calcul au lieu d'une impression. Il complète la méthode Meta de niveau stratégique du SKILL.md (la créa comme ciblage, le volume de créas) : cette fiche en est la couche *opérationnelle*.

## Sommaire

- TCPL : la variable d'ancrage
- Le plafond du nombre d'annonces
- Structure à deux campagnes (montée en charge / test)
- Test des destinations (une CBO par persona, un ensemble de publicités par destination)
- Étape 1 : contrôle de diffusion (jour 7)
- Étape 2 : évaluation de la qualité (chaque semaine)
- Critères de promotion
- Détection de l'usure
- Règles de remplacement
- Le calcul de la production créative
- Protocole de montée en charge
- Rythme hebdomadaire
- Formulaires de leads et amnésie sociale
- Passage à Advantage+
- Annonces en partenariat (le levier de la couverture nouvelle)
- La couverture glissante comme signal de santé
- Repères et saisonnalité

## TCPL : la variable d'ancrage

TCPL = **Target Cost Per Qualified Lead**, le coût cible par lead qualifié (qualifié = qui correspond à ton ICP, pas un simple formulaire rempli). Fixe-le de l'une de ces trois façons :

1. **À partir du calcul des ventes (le mieux) :** TCPL = coût cible par démo × taux de passage de lead qualifié à démo. (2 000 € par démo × 0,28 = 560 €.)
2. **À partir de l'historique :** TCPL = CPL (qualifié) des 30 derniers jours × 0,80. Une amélioration de 20 % s'obtient par le seul ménage opérationnel (couper les annonces à zéro lead qualifié, promouvoir les gagnantes). Quand tu as les deux méthodes, retiens la valeur la plus exigeante.
3. **Nouveau compte :** CAC cible × taux de passage de lead qualifié à client, ou une valeur provisoire tirée de ta tranche de valeur annuelle des contrats (ACV) ; remplace-la par la méthode 2 au bout de 30 jours.

Toutes les règles ci-dessous s'expriment en multiples du TCPL. Revois le TCPL chaque mois.

**Point de vigilance en France :** le TCPL se calcule à partir des leads réellement qualifiés dans ton CRM, pas des conversions affichées par Meta. Si le pixel perd du signal à cause des refus sur le bandeau de cookies, la plateforme sous-compte ; l'API de conversions de Meta (CAPI) et le renvoi des statuts de leads depuis le CRM limitent l'écart, à condition de respecter le RGPD (information des personnes, base légale, consentement quand il est requis). Vérifie le cadre en vigueur ; pour la mise en place, voir le skill **conversion-tracking**.

## Le plafond du nombre d'annonces

Plus d'annonces actives que ton budget ne peut en nourrir = chaque annonce est affamée et aucune n'obtient une lecture juste.

**Plafond = (budget quotidien × 14) / (2 × TCPL)**, c'est-à-dire que, sur une fenêtre d'évaluation de 14 jours, chaque annonce doit dépenser au moins 2 × TCPL pour être jugée.

1 000 € par jour avec un TCPL de 500 € → plafond de 14 annonces ; fais-en tourner **6 à 10** (les gagnantes + 2 ou 3 emplacements de test). Au plafond, lancer un nouveau test oblige d'abord à couper quelque chose.

## Structure à deux campagnes (montée en charge / test)

Fais tourner deux campagnes CBO sur la **même audience** :

- **Campagne de montée en charge (environ 80 % du budget)** : elle ne contient que des annonces promues et éprouvées.
- **Campagne de test (environ 20 %)** : elle contient les nouveaux concepts et les itérations, avec son propre budget protégé.

Pourquoi : dans une seule CBO, les annonces éprouvées affament toujours les nouvelles, et les tests ne dépensent jamais assez pour être jugés. Pourquoi pas l'ABO pour les tests : une répartition égale et forcée continue de dépenser sur des annonces que Meta a déjà reléguées. La séparation sert à *protéger le budget*, pas à segmenter l'audience.

**Valider d'abord en image :** lance les nouveaux concepts en visuels statiques ; ne produis la version vidéo, carrousel ou UGC qu'une fois que l'image a passé les contrôles ci-dessous. Exception : les concepts qui sont par nature des vidéos (témoignage, démo, UGC).

## Test des destinations (une CBO par persona, un ensemble de publicités par destination)

Une structure complémentaire pour quand **la page d'arrivée, et non la créa, est la plus grande inconnue** : une CBO par persona ; à l'intérieur, un ensemble de publicités par type de destination (fiche produit, article de type liste ou publireportage, quiz, page de démo), avec **les mêmes créas dans chaque ensemble de publicités**. Garder la créa constante rend la lecture propre : tout écart de CPM ou de performance entre les ensembles de publicités vient de la destination.

Pourquoi ça marche : la destination est un axe de test du même rang que la créa. Un tunnel perdant peut cacher une créa gagnante, et des personas différents convertissent par des tunnels de formes différentes. La CBO répartit le budget entre les destinations comme elle le répartit entre les annonces, et les praticiens qui appliquent cette méthode rapportent de forts écarts de CPM et de performance entre destinations, ainsi que des gains notables de couverture nouvelle (environ 30 %) grâce à la variété ajoutée.

Articulation avec la structure à deux campagnes : traite un test de destination comme un test de concept. Fais-le tourner dans la campagne de test avec un budget protégé, juge chaque ensemble de publicités par rapport au TCPL aux paliers de dépense habituels, puis promeus la paire créa × destination gagnante. *Schéma rapporté par un praticien (Alexander Pauwelyn, 2026), pas un mécanisme documenté par la plateforme : valide-le sur les données de ton propre compte.*

## Étape 1 : contrôle de diffusion (jour 7)

La répartition des dépenses par la CBO est en soi un signal : Meta présélectionne tes annonces. Au jour 7, pour chaque annonce en test :

- **Test de la part équitable :** dépense minimale attendue = (budget quotidien de la campagne ÷ nombre d'annonces actives) × 7 × 0,5. En dessous → **coupe** (Meta l'a activement reléguée). Dépense nulle → coupe immédiatement.
- **En continu :** si une annonce a dépensé au moins 1 × TCPL depuis son lancement ET a dépensé en moyenne moins d'environ 10 € par jour sur les 7 derniers jours → coupe. (Le seuil de dépense cumulée évite de couper des annonces que la CBO n'a simplement pas encore explorées.)

Quand tu itères sur une annonce coupée pour défaut de diffusion, ne change **que le hook, le visuel ou le format** : l'audience n'est jamais allée assez loin pour que le texte ou le CTA comptent.

## Étape 2 : évaluation de la qualité (chaque semaine, données glissantes sur 14 jours)

Applique ces points dans l'ordre ; arrête-toi à la première action déclenchée :

1. **Seuil de données :** dépense < 3 × TCPL → **attends** (pas assez de signal). Si le vrai coût par lead qualifié est égal à la cible, une dépense de 3 × TCPL devrait produire environ 3 leads qualifiés ; obtenir zéro lead qualifié à ce niveau de dépense a une probabilité d'environ 5 %. Juger à 3 × donne donc environ 95 % de confiance sans gaspiller de budget (à 2 ×, le taux de faux négatifs est de 13 % ; à 5 ×, tu paies trop cher la certitude).
2. **Zéro lead côté pixel** à 3 × TCPL ou plus → **remplace et abandonne le concept** (n'itère pas sur un concept mort).
3. **Contrôle de la qualité** (la couche que Meta ne voit pas, qui exige ton CRM) :
   - Des leads côté pixel mais aucun qualifié → remplace ; garde le format, change l'angle.
   - Taux de qualification < 40 % → remplace ; l'annonce attire les mauvaises personnes. Ajoute un vocabulaire qui filtre selon l'ICP. (Avec un taux de qualification de 40 %, le vrai coût par lead qualifié vaut 2,5 × le CPL pixel affiché dans le Gestionnaire de publicités : deux annonces identiques dans la plateforme peuvent différer de 60 % ou plus en coût réel.)
   - De 40 à 60 % → surveille une semaine de plus. 60 % ou plus → continue.
4. **Contrôle du coût :** coût par lead qualifié ≤ TCPL → gagnante potentielle. De 1 à 1,5 × TCPL → surveille (variance normale). > 1,5 × TCPL → remplace (sous-performance structurelle, pas du bruit).

## Critères de promotion (du test vers la montée en charge)

Ne promeus une annonce que si **toutes** ces conditions sont réunies : au moins 5 leads qualifiés · taux de qualification d'au moins 60 % · coût par lead qualifié ≤ TCPL · au moins 14 jours de diffusion · au moins 1 lead qualifié sur les 7 derniers jours.

## Détection de l'usure

Fourchettes de fréquence par type de campagne (sûr / alerte / critique) :

| Type de campagne | Sûr | Alerte | Critique |
|---|---|---|---|
| Prospection à froid | 1,0 à 2,5 | 2,5 à 4,0 | > 4,0 |
| Retargeting | 2,0 à 4,0 | 4,0 à 6,0 | > 6,0 |
| ABM (petites audiences) | 2,0 à 5,0 | 5,0 à 8,0 | > 8,0 |

Autres signaux, par ordre d'urgence : CTR en baisse de 20 % ou plus par rapport à la référence sur 7 jours ; CPM en hausse de 30 % ou plus sur 2 semaines (indicateur avancé : il bouge avant le CTR) ; classements de pertinence de l'annonce « inférieurs à la moyenne » ; CPA en hausse alors que le ciblage est stable.

Pour les **annonces de la campagne de montée en charge**, applique volontairement un seuil plus strict que les fourchettes générales : ces annonces portent environ 80 % de la dépense, donc leur usure coûte le plus cher. Alerte à une fréquence de 3,0 à 3,5 ou à un coût en hausse de 20 % → lance 2 itérations tout de suite (elles mettent environ 14 jours à être prêtes) ; remplace au-delà de 3,5, à un coût en hausse de 40 %, ou au-delà de 1,5 × TCPL pendant 2 semaines.

**Durées de vie attendues (B2B) :** visuels statiques 14 à 28 jours ; vidéos courtes et carrousels 21 à 35 ; UGC et témoignages 28 à 42. Les petites audiences B2B font monter la fréquence vite : prévois un renouvellement tous les 14 à 21 jours.

**Retire (n'itère pas)** quand le CTR baisse de 30 % ou plus par rapport à son pic, ou quand la fréquence franchit la fourchette critique du type de campagne ci-dessus : c'est le concept qui est épuisé, pas l'exécution.

**Faire tourner sans relancer l'apprentissage :** ne modifie jamais la créa d'une annonce performante, cela relance la phase d'apprentissage. Lance de nouvelles annonces à côté des existantes, ou crée un nouvel ensemble de publicités avec le même ciblage. Mettre en pause ne relance pas l'apprentissage ; modifier, si.

## Règles de remplacement

**Ne mets jamais en pause sans remplaçante.** Garde 2 ou 3 itérations prêtes ; la remplaçante doit être en ligne sous 7 jours, et immédiatement en cas d'usure critique. Si le réservoir est vide, renvoie le budget vers les annonces éprouvées plutôt que de laisser tourner un zombie. Ce qu'il faut changer dépend de la cause de la mort : coupe pour diffusion → hook et visuel ; coupe pour qualité → angle et vocabulaire ICP ; coupe pour coût → offre et audience ; usure → nouvelle exécution du même concept éprouvé.

## Le calcul de la production créative

- **Capacité de test** ≈ (budget mensuel × 0,20) ÷ (3 × TCPL), par mois. Les coupes pour diffusion libèrent du budget tôt, donc la capacité réelle tourne autour de 1,5 à 2 × le rythme de base.
- **Taux de réussite :** itérations sur des gagnantes environ 25 % ; concepts entièrement nouveaux environ 10 % ; en moyenne environ 1 sur 6. Pour obtenir N gagnantes, prévois environ 6 × N tests.
- **Stock minimal d'annonces éprouvées** ≈ budget mensuel ÷ 5 000 € : chaque annonce B2B éprouvée absorbe environ 5 000 € par mois avant de s'user. **Tu ne peux pas augmenter le budget plus vite que la production de créas** ; si le nombre d'annonces éprouvées est sous le minimum, comble le déficit créatif avant de monter le budget.
- **Priorité des itérations** quand tu renouvelles une gagnante (classées par impact) : 1. le hook (il change qui s'arrête) → 2. le traitement visuel → 3. le format → 4. le corps du texte et le CTA.

## Protocole de montée en charge

N'augmente que si toutes ces conditions sont réunies : le nombre d'annonces éprouvées atteint le minimum du palier de budget suivant ; fréquence du compte < 3,0 ; coût par lead qualifié ≤ TCPL pendant au moins 2 semaines consécutives ; au moins 3 remplaçantes prêtes.

- **Rythme :** + 20 % tous les 5 jours. Jamais + 30 % ou plus d'un coup : cela relance l'apprentissage.
- **Déclencheur de retour en arrière :** coût par lead qualifié > 1,5 × TCPL après une hausse → baisse le budget de 20 à 30 % immédiatement, stabilise 2 semaines, puis reprends à + 10 % par semaine.
- **Atteindre le mur** (fréquence moyenne > 3,5 sur l'ensemble du compte : un garde-fou de *montée en charge* au niveau du compte, distinct des fourchettes d'usure par annonce ci-dessus) : élargis les audiences similaires de 1 % à 2-3 %, ajoute de nouvelles audiences sources, teste le ciblage large, active des audiences multicanales fondées sur les UTM (voir la [méthode ABM](abm-playbook.md)), rouvre le remarketing.

## Rythme hebdomadaire

- **Lundi, jour des décisions :** récupère les données glissantes sur 14 jours ; applique l'étape 2 à chaque annonce en test ; fais le contrôle d'usure sur chaque annonce de montée en charge.
- **Mercredi, jour des lancements :** lance de nouveaux tests dans les emplacements libérés ; applique l'étape 1 aux annonces qui atteignent le jour 7.
- **Vendredi, jour de la montée en charge :** applique les hausses ou les retours en arrière.
- **Chaque mois :** audit de la bibliothèque de créas et révision du TCPL.

## Formulaires de leads et amnésie sociale

Le problème n° 1 de qualité des leads Meta en B2B : des formulaires préremplis et sans friction produisent des leads qui ne se souviennent pas d'avoir converti (« amnésie sociale »). **Friction volontaire = attention = qualité :**

- Utilise le type de formulaire **Intention plus élevée** (Higher Intent, qui ajoute une étape de vérification), pas Volume plus important (More Volume).
- **Exige l'e-mail professionnel** : il ne peut pas être prérempli depuis le profil Facebook, ce qui oblige à un geste conscient. C'est le plus gros levier de qualité, à lui seul.
- Ajoute 1 à 3 questions de qualification à choix multiples (à partir de 4, l'abandon explose), de la plus facile à la plus difficile.
- Le message de confirmation annonce ce qui va se passer ensuite (cela combat l'amnésie au moment de la relance).

Formulaire de leads ou landing page : landing page qui convertit à 5 % ou plus → utilise la landing page ; landing page sous les 2 % environ → formulaire de leads ; offres de démo ou d'essai → landing page ; contenu ou webinaire → formulaire.

**Point de vigilance en France :** un formulaire de leads Meta collecte des données personnelles. Indique le lien vers ta politique de confidentialité, explique à quoi serviront les données et qui recontactera la personne, et ne coche pas d'avance les cases de consentement. La relance par e-mail ou par téléphone obéit à des règles différentes en B2B et en B2C : vérifie le cadre en vigueur et les recommandations de la CNIL avant de brancher le formulaire sur une séquence automatique.

## Passage à Advantage+

Le manuel, c'est là où tu apprends ; Advantage+, c'est là où tu gagnes. Ne fais passer une campagne en Advantage+ qu'une fois réunis : une offre éprouvée, une audience validée et **environ 50 conversions par semaine** sur l'événement d'optimisation (le seuil de sortie de la phase d'apprentissage ; budget nécessaire ≈ CPA cible × 50 ÷ 7 par jour). Si tu n'atteins pas 50 par semaine sur l'événement cible, optimise sur un événement plus haut dans le tunnel, plus fréquent, et recible ceux qui convertissent. Advantage+ ne fait pas bon ménage avec l'ABM strict (tu ne peux pas le verrouiller sur une liste) : voir la [méthode ABM](abm-playbook.md). Suis le score de campagne (Campaign Score) à titre indicatif (70 ou plus = sain, moins de 50 = tu te bats contre l'algorithme), mais ne sacrifie jamais la qualité des leads au score.

**Point de vigilance en France :** avec les refus sur le bandeau de cookies, Meta voit moins de conversions que tu n'en fais réellement. Avant de conclure que tu n'atteins pas les 50 conversions par semaine, compare avec ton CRM et vérifie que l'API de conversions (CAPI) est en place, dans le respect du RGPD.

## Annonces en partenariat (le levier de la couverture nouvelle)

Tout ce qui précède optimise *la conversion dans une audience que Meta te fait déjà toucher*. Les annonces en partenariat sont le moyen d'en toucher une **entièrement nouvelle**. Andromeda cible par **persona**, pas par listes de centres d'intérêt, et l'audience d'un créateur *est* un persona déjà constitué. Diffuser une annonce en partenariat (contenu de marque publié depuis le compte du créateur) hérite de cette audience source : l'algorithme élargit à partir de personnes qui font déjà confiance au créateur mis en avant. C'est aujourd'hui le levier le plus puissant sur Meta ; un compte sérieux sans annonces en partenariat part au combat avec un couteau à beurre.

**Place dans le système de décision :** les annonces en partenariat sont une manœuvre de *montée en charge*, pas un gadget de test. Quand le compte atteint le mur (fréquence > 3,5, couverture glissante qui stagne : voir plus bas), l'étape « ajoute de nouvelles audiences sources » du [protocole de montée en charge](#protocole-de-montée-en-charge) consiste en grande partie à *ça*. Juge-les par rapport au TCPL comme n'importe quelle autre annonce, mais attends-toi à un autre mode d'échec : une annonce en partenariat faible vient en général du mauvais *créateur*, pas du mauvais hook.

**Méthode pour les annonces en partenariat :**

1. **Teste avant de promouvoir.** Ne paie pas pour pousser la publication d'un créateur sur la foi d'une intuition. Laisse d'abord son contenu tourner en organique (ou dans un petit test de trafic ou d'engagement) ; ne promeus que les contenus qui obtiennent déjà des enregistrements, des partages et des visionnages complets. La dépense payante amplifie ce qui marche ; elle ne sauve pas un créateur qui ne prend pas.
2. **Choisis selon le recoupement de persona, pas le nombre d'abonnés.** L'audience source n'aide que si les abonnés du créateur *sont* ton ICP. Un créateur à 15 000 abonnés dont l'audience est exactement ton acheteur bat un généraliste à 500 000. Vérifie l'audience, pas l'indicateur de vanité.
3. **Bases du contrat :** obtiens l'**accès en whitelisting / partenaire de contenu de marque** (diffuser des annonces *depuis le compte du créateur*, pas seulement des republications : c'est ce qui débloque l'audience source), avec des **droits d'utilisation** sur une période définie (en général 3 à 6 mois, renouvelables) plus des **droits de diffusion payante**. Paie un forfait pour le contenu ; ajoute un prix par livrable pour les déclinaisons supplémentaires. Évite le pur partage de revenus avec des créateurs encore inconnus de ton compte : tu ne peux pas encore attribuer proprement.
4. **Tactique associée : commande des visuels statiques bruts à chaque créateur.** Quand tu contractes avec un créateur pour la vidéo en partenariat, commande-lui *aussi* quelques visuels statiques rapides et bruts (façon capture d'écran, « comme il le publierait dans sa propre story »). Chaque créateur devient alors un **mini-tunnel** : la vidéo en partenariat perce la couverture nouvelle à froid, les visuels bruts soutiennent la conversion en milieu de tunnel sous le même visage de confiance. C'est peu coûteux à ajouter, et cela multiplie le rendement de la relation avec le créateur.

**Point de vigilance en France :** une annonce diffusée avec ou depuis le compte d'un créateur doit afficher clairement son caractère commercial (mention « Publicité » ou « Collaboration commerciale », en plus de l'étiquette de partenariat de Meta). Prévois-le dans le contrat, avec la durée des droits d'utilisation de l'image du créateur, et vérifie le cadre en vigueur sur l'influence commerciale.

Les recommandations sur *quels* formats portés par des créateurs utiliser (contenu de fondateur, face caméra bavard, autorité, enquête amateur, visuels statiques bruts de créateurs, etc.) se trouvent dans la taxonomie des formats du skill ad-creative : [meta-creative-formats.md](../../ad-creative/references/meta-creative-formats.md).

## La couverture glissante comme signal de santé

La **couverture glissante d'un mois sur l'autre** (personnes uniques touchées, comparées au mois précédent) est la jauge d'audience nouvelle du compte : ce que les indicateurs de conversion ne peuvent pas te dire. Le CPL et le ROAS peuvent sembler bons pendant que tu recycles en silence le même vivier qui rétrécit ; le signe, c'est une couverture qui stagne ou baisse d'un mois sur l'autre alors que la dépense se maintient.

- **Suis-la chaque mois**, en même temps que la révision du TCPL. Une couverture glissante en baisse est un indicateur *avancé* du mur de fréquence (elle bouge avant que la fréquence ne franchisse 3,5 et avant que les CPM ne s'envolent).
- **Déclencheur :** couverture glissante en baisse d'un mois sur l'autre → **lance des annonces en partenariat** pour retrouver de la couverture nouvelle (de nouvelles audiences sources), avant que les fourchettes d'usure ne t'y forcent. Traite-la comme un garde-fou de la même classe que le plafond de fréquence du [protocole de montée en charge](#protocole-de-montée-en-charge) : un signal de montée en charge au niveau du compte, pas une lecture d'usure par annonce.

## Repères et saisonnalité

Fourchettes Meta pour le SaaS B2B (rapportées par des praticiens ; recalibre-les sur tes 30 premiers jours) : CTR de 1,0 à 1,5 % (signal d'alerte < 0,8 %) ; CPM de 10 à 20 € (signal d'alerte > 25 €) ; CPL (formulaire) de 20 à 50 € (signal d'alerte > 75 €) ; taux de conversion de la landing page de 8 à 12 %. Saisonnalité : les CPM du premier trimestre sont les plus bas de l'année (monte en charge franchement) ; le quatrième trimestre tourne à + 60 à 80 % (envisage de réduire la dépense B2B et de mettre du budget de côté pour janvier).

**Point de vigilance en France :** ces repères viennent surtout de comptes nord-américains et sont convertis tels quels en euros ; les coûts sur le marché français peuvent être différents. Tes propres données font foi. Côté calendrier, tiens compte aussi des creux propres à la France en B2B (ponts de mai, mois d'août, fin décembre) en observant tes propres historiques.

---

*Origine du cadre : ce système de décision est adapté (reformulé, réconcilié et restructuré) à partir de systèmes opérationnels de praticiens, notamment les ads-skills d'Ivan Falco. Tous les seuils sont des points de départ : recalibre-les sur ton propre compte.*
