<p align="center">
  <img src="assets/banniere.png" alt="Skills Claude pour le marketing, en français" width="100%">
</p>

# Skills Claude pour le marketing, en français

Des **skills Claude** prêts à l'emploi pour le marketing : SEO, visibilité dans les IA, publicité Google et Meta, créations publicitaires, copywriting, conversion et acquisition. Ils fonctionnent avec **Claude Code** et tout agent IA compatible avec le format [Agent Skills](https://agentskills.io).

Chaque skill est rédigé en français et adapté au marché français : exemples en euros, requêtes de recherche françaises, rappels RGPD et CNIL, règles de consommation.

> Projet indépendant, non officiel : il n'est pas édité par Anthropic.

<p align="center">
  <img src="assets/demo.gif" alt="Démonstration : une question en français, le bon skill se déclenche" width="800">
</p>

<p align="center"><a href="assets/demo.mp4">▶ Voir la vidéo de démonstration avec la voix off (30 secondes)</a></p>

## C'est quoi, un skill Claude ?

Un skill est un fichier texte qui donne à l'agent un savoir-faire précis : une méthode, des règles, des listes de contrôle. Quand vous posez une question, l'agent reconnaît le sujet et charge le bon skill tout seul. Vous n'avez rien à programmer.

Exemple : vous écrivez « pourquoi ma page de devis ne convertit pas ? », le skill `cro` se charge et l'agent analyse la page avec une méthode d'optimisation de la conversion.

## Les skills disponibles

11 skills, tous en français et adaptés au marché français.

### Le socle

| Skill | À quoi il sert |
|---|---|
| [`product-marketing`](skills/product-marketing/) | Décrit votre produit, votre cible et votre positionnement. Les autres skills lisent ce fichier avant de travailler : lancez-le en premier. |

### SEO et visibilité dans les IA

| Skill | À quoi il sert |
|---|---|
| [`seo-audit`](skills/seo-audit/) | Diagnostic SEO complet : indexation, technique, balises, SEO local, international. Le point de départ quand « le SEO ne marche pas ». |
| [`seo-geo`](skills/seo-geo/) | Être trouvé sur Google et cité par les IA (ChatGPT, Perplexity, Gemini, Copilot, Claude). Avec scripts de recherche de mots-clés. |
| [`schema`](skills/schema/) | Données structurées JSON-LD : produit, commerce local, article, fil d'Ariane. |
| [`programmatic-seo`](skills/programmatic-seo/) | Pages SEO à grande échelle : pages par ville, comparatifs, annuaires, glossaires. |
| [`link-building`](skills/link-building/) | Obtenir des liens et des mentions sans risque de pénalité. |

### Publicité

| Skill | À quoi il sert |
|---|---|
| [`ads`](skills/ads/) | Google Ads, Meta, LinkedIn : stratégie, budget, audit de compte, décisions couper / garder / augmenter. |
| [`ad-creative`](skills/ad-creative/) | Créations publicitaires : accroches, visuels, vidéos courtes, formats par plateforme. |

### Conversion et acquisition

| Skill | À quoi il sert |
|---|---|
| [`copywriting`](skills/copywriting/) | Textes de pages de vente, sans tics d'écriture IA. |
| [`cro`](skills/cro/) | Optimisation du taux de conversion : pages, formulaires, idées de tests A/B. |
| [`lead-magnets`](skills/lead-magnets/) | Contenus offerts contre un e-mail (guides, check-lists, modèles), conformes au RGPD. |

## Installer les skills dans Claude Code

1. Téléchargez ce dépôt (bouton **Code**, puis **Download ZIP**) ou clonez-le :

   ```bash
   git clone https://github.com/Camille06000/skills-claude-marketing-fr.git
   ```

2. Copiez le contenu du dossier `skills/` :
   - dans `.claude/skills/` de votre projet, pour ce projet seulement ;
   - ou dans `~/.claude/skills/`, pour tous vos projets.

3. Lancez Claude Code et commencez par le contexte de base :

   ```text
   Crée le contexte marketing de mon entreprise
   ```

Le nom de chaque dossier doit rester identique au champ `name` de son fichier `SKILL.md`.

## Exemples de demandes

| Vous écrivez | Skill utilisé |
|---|---|
| « Pourquoi ma landing page ne convertit pas ? » | `cro` |
| « Mon formulaire de devis a trop de champs ? » | `cro` |
| « Ajoute le schema d'un commerce local à Grenoble » | `schema` |
| « Je veux une page par ville pour mon service » | `programmatic-seo` |
| « Comment être cité par ChatGPT ? » | `seo-geo` |
| « Mon trafic Google a chuté, pourquoi ? » | `seo-audit` |
| « Mon coût par lead Meta a doublé, je coupe ? » | `ads` |
| « Écris 10 accroches pour une pub TikTok » | `ad-creative` |
| « Réécris ma page d'accueil » | `copywriting` |
| « Un guide gratuit pour collecter des e-mails » | `lead-magnets` |
| « Comment obtenir des liens vers mon site ? » | `link-building` |
| « Mets à jour mon positionnement » | `product-marketing` |

## Ce qui est adapté à la France

- **Exemples** : euros, adresses, numéros de téléphone et fuseau horaire français.
- **Recherche** : requêtes d'exemple en français (« dentiste à grenoble », « modèle de CV »).
- **RGPD et CNIL** : mentions sous les formulaires, consentement, cookies, fiches sur des personnes.
- **Consommation** : avis en ligne, fausse urgence, prix de référence sur 30 jours, publicité comparative, affichage HT ou TTC.
- **Outils** : Avis Vérifiés, Pappers, base Sirene, Shopify, PrestaShop.

Les rappels juridiques sont des repères pratiques. Ils ne remplacent pas un avis juridique.

## Questions fréquentes

**Faut-il savoir coder ?**
Non. Il suffit de copier un dossier et d'écrire vos demandes en français.

**Est-ce gratuit ?**
Oui, sous licence MIT. Vous pouvez l'utiliser, le modifier et le redistribuer en conservant la licence.

**Ça marche avec d'autres outils que Claude Code ?**
Les fichiers suivent le format Agent Skills, lu par plusieurs agents (Codex, Cursor, Windsurf). Seul Claude Code a été visé ici.

**Les skills modifient-ils mes comptes ou mon site ?**
Non. Ce sont des fichiers texte : ils guident les réponses de l'agent. Ce que l'agent peut modifier dépend des outils que vous lui connectez.

## Crédits et licence

Ce dépôt est une version **modifiée et adaptée au marché français** de skills publiés par d'autres auteurs :

- `seo-audit`, `link-building`, `ads`, `ad-creative`, `copywriting`, `cro`, `lead-magnets`, `schema`, `programmatic-seo` : d'après [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) de Corey Haines (licence MIT).
- `seo-geo` : d'après [ReScienceLab/opc-skills](https://github.com/ReScienceLab/opc-skills) (licence Apache 2.0).
- `product-marketing` : rédaction originale en français.

Le détail des modifications est dans [CREDITS.md](CREDITS.md), les licences d'origine dans [`licences/`](licences/).

Traduction et adaptation : Webiaprod AI. Licence : voir [LICENSE](LICENSE).
