# Outils d'IA générative pour les créations publicitaires

Fiche de référence pour utiliser les générateurs d'images, les générateurs de vidéos et les outils de vidéo par le code afin de produire des visuels publicitaires en volume.

**Point de vigilance en France :** un visuel, une voix ou une vidéo générés par IA restent de la publicité, avec les mêmes règles que le reste. Trois réflexes avant de diffuser. Un : signale le contenu généré ou modifié par IA quand le cadre l'exige (règlement européen sur l'IA pour les contenus qui imitent une personne ou une scène réelle, règles d'étiquetage de Meta, TikTok et YouTube, mentions prévues pour les contenus d'influence). Deux : n'utilise jamais le visage ou la voix d'une personne réelle sans son accord écrit (droit à l'image et à la voix ; la voix est aussi une donnée personnelle au sens du RGPD). Trois : ne fabrique pas de faux témoignage ni de faux client avec un avatar ou une voix de synthèse. Ce sont des repères pratiques, pas un avis juridique : vérifie le cadre en vigueur.

---

## Quand utiliser les outils génératifs

| Besoin | Catégorie d'outil | Options adaptées |
|------|---------------|----------|
| Images publicitaires fixes (bannières, réseaux sociaux) | Génération d'images | GPT Image, Gemini image, Flux, Ideogram |
| Images publicitaires avec texte incrusté | Génération d'images (capable de rendre du texte) | Ideogram, Gemini image, Recraft |
| Publicités vidéo courtes (6 à 30 s) | Génération de vidéos | Veo, Kling, Runway, Seedance |
| Publicités vidéo avec voix off | Génération vidéo + voix | Veo (natif), ou Runway + ElevenLabs |
| Pistes de voix off pour les publicités | Génération de voix | ElevenLabs, OpenAI TTS, Cartesia |
| Versions d'une publicité en plusieurs langues | Génération de voix | ElevenLabs, Cartesia |
| Clonage de la voix de la marque | Génération de voix | ElevenLabs, Resemble AI |
| Maquettes et variantes de produit | Génération d'images + références | Flux (référence multi-images) |
| Publicités vidéo sur modèle, en volume | Vidéo par le code | Remotion, Hyperframes |
| Vidéo personnalisée (prénom, données) | Vidéo par le code | Remotion, Hyperframes |
| Variantes fidèles à la marque | Génération d'images + références de style | Flux, Ideogram, Gemini image |

---

## Génération d'images

Les modèles, versions et prix cités ici ont été vérifiés dans la documentation des éditeurs le 19/11/2026. Ils changent tous les quelques mois : suis les liens avant de figer un identifiant de modèle ou d'annoncer un prix. Les éditeurs facturent en dollars : les montants sont donc laissés en dollars, à convertir en euros au cours du jour (et à compter hors taxes).

### Gemini Image (« Nano Banana », Google)

Les modèles de génération d'images de Google, accessibles via l'API Gemini.

**Adapté pour :** images publicitaires, visuels produit, images avec un texte court, retouches d'images existantes
**API :** API Gemini (Google AI Studio, Vertex AI)
**Tarifs :** à l'image, selon le niveau du modèle et la résolution. Voir les [tarifs](https://ai.google.dev/gemini-api/docs/pricing)

**Ce que décrit la documentation :**
- Rendu de texte dans les images (logos, titres)
- Retouche d'image : modifier une image existante avec un prompt
- Jusqu'à 14 images de référence dans une seule requête
- Plusieurs niveaux, d'un modèle Lite à bas coût jusqu'au Pro

**Cas d'usage pour les créations publicitaires :**
- Générer des images de publicités pour les réseaux sociaux à partir de descriptions textuelles
- Créer des variantes de maquettes produit
- Retoucher des images publicitaires existantes (changer le fond, modifier les couleurs)
- Générer des images avec le titre intégré directement dans le visuel

**Comment l'appeler :** la documentation de Google présente désormais l'API Interactions (`POST /v1beta/interactions`) pour la génération d'images et classe `gemini-2.5-flash-image` parmi les anciens modèles. Copie la requête et l'identifiant de modèle à jour depuis la documentation plutôt que depuis un exemple figé ici.

**Documentation :** [Gemini Image Generation](https://ai.google.dev/gemini-api/docs/image-generation)

---

### Flux (Black Forest Labs)

Modèles d'images accessibles par API : celle de BFL, Replicate et fal.ai.

**Adapté pour :** images photoréalistes, variantes fidèles à la marque, génération à partir de plusieurs références
**API :** API BFL, Replicate, fal.ai
**Tarifs :** FLUX 3 Image est facturé à l'image selon la résolution ; FLUX.2 au mégapixel. Voir les [tarifs](https://docs.bfl.ai/quick_start/pricing)

**Gamme de modèles :**
| Modèle | Ce que c'est |
|-------|------------|
| FLUX 3 Image | La famille actuelle ; accepte jusqu'à dix images de référence |
| FLUX 3 Image Klein | Le niveau à moindre coût de la famille actuelle |
| FLUX.2 [pro], [max], [flex], [klein] | La famille précédente, toujours prise en charge |
| FLUX.2 [dev] | Poids ouverts pour un usage local et non commercial ; pas d'API hébergée |

**Ce que décrit la documentation :**
- Référence multi-images pour garder une identité constante d'une publicité à l'autre
- Constance du produit : le même produit dans des contextes différents
- Transfert de style à partir d'images de référence

**Cas d'usage pour les créations publicitaires :**
- Générer plus de 50 variantes de publicités avec un produit ou une personne à l'identité constante
- Créer des images du produit en situation (ton SaaS sur différents appareils)
- Reproduire le style des éléments de marque existants à l'aide d'images de référence
- Produire rapidement des variantes d'images pour des A/B tests

**Documentation :** [BFL API](https://docs.bfl.ai/), [Replicate Flux](https://replicate.com/black-forest-labs)

---

### Ideogram

Modèles d'images centrés sur la typographie et le rendu de texte dans l'image.

**Adapté pour :** bannières publicitaires avec texte, visuels de marque, images de publicités sociales avec titre
**API :** API Ideogram, Runware
**Tarifs :** à l'image, selon le modèle et le niveau de qualité. Voir les [tarifs](https://ideogram.ai/pricing/?pricing_tab=api)

**Ce que décrit la documentation :**
- Le texte et la typographie dans l'image comme priorité affichée
- Références de style (jusqu'à 10 images via l'API), styles prédéfinis et palettes de couleurs
- Magic Prompt, qui réécrit automatiquement le prompt sauf si on le désactive
- Les modèles 4.x sont les modèles actuels ; la version 3.0 reste disponible

**Cas d'usage pour les créations publicitaires :**
- Générer des bannières publicitaires avec le titre directement dans l'image
- Créer des visuels pour les réseaux sociaux avec un texte de marque incrusté
- Produire plusieurs variantes de design avec une typographie constante
- Générer des supports promotionnels sans mobiliser un graphiste à chaque itération

Avec du texte en français, relis toujours le rendu : accents, cédilles, apostrophes et espaces avant « ? », « ! » et « : » sont les erreurs les plus fréquentes des générateurs d'images.

**Documentation :** [Ideogram API](https://developer.ideogram.ai/), [Ideogram](https://ideogram.ai/)

---

### Autres outils d'images

| Outil | Adapté pour | Statut de l'API | Notes |
|------|------|------------|-------|
| **GPT Image** (OpenAI) | Génération et retouche d'images généralistes | API officielle | DALL-E 2 et 3 ont été arrêtés en mai 2026. Prends l'identifiant du modèle actuel dans la [documentation d'OpenAI](https://platform.openai.com/docs/guides/image-generation) |
| **Recraft** | Sortie vectorielle (SVG) et illustration | API officielle | V4.1 est le modèle par défaut |
| **Midjourney** | Images stylisées, à forte direction artistique | Pas d'API publique officielle | Discord et web ; des API non officielles existent, avec un risque de bannissement |
| **Stable Diffusion** | Auto-hébergé, personnalisable | Poids ouverts | Adapté aux équipes qui disposent d'une infrastructure GPU |

---

## Génération de vidéos

Les modèles, limites et prix cités ici ont été vérifiés le 19/11/2026. Ils changent tous les quelques mois : suis les liens avant de bâtir un plan sur une durée de clip ou d'annoncer un prix. Quand la documentation de l'éditeur ne s'est pas chargée, la ligne précise de quelle fiche l'information provient.

### Google Veo

Les modèles de génération de vidéos de Google.

**Adapté pour :** clips vidéo courts avec son généré, en vertical ou en paysage
**API :** Google Cloud (Vertex AI). Des tiers comme l'API de Runway l'hébergent aussi
**Tarifs :** à la seconde, selon le modèle. Voir les [tarifs Google Cloud](https://cloud.google.com/vertex-ai/generative-ai/pricing)

**Ce que décrit la documentation :**
- Veo 3.1 et Veo 3.1 Fast sont en disponibilité générale sur Google Cloud (`veo-3.1-generate-001`, `veo-3.1-fast-generate-001`)
- Des clips de 4, 6 ou 8 secondes : les publicités plus longues s'assemblent donc à partir de plusieurs clips
- 9:16 et 16:9 ; 720p et 1080p, plus la 4K sur le modèle standard
- Génération du son, texte vers vidéo, image vers vidéo, première et dernière image, extension et images de référence
- Les modèles Veo 3.1 en préversion dans l'API Gemini ont été arrêtés le 22 octobre 2026. La documentation de l'API Gemini renvoie désormais vers Gemini Omni Flash, qui produit des clips de 3 à 15 secondes avec audio

**Cas d'usage pour les créations publicitaires :**
- Générer des clips courts et les assembler en publicités de 15 à 30 secondes
- Créer des publicités vidéo verticales pour TikTok, Reels et Shorts
- Produire des clips produit avec son généré
- Générer plusieurs variantes du même prompt dans des styles différents

**Documentation :** [Veo on Vertex AI](https://cloud.google.com/vertex-ai/generative-ai/docs/video/overview), [Gemini API video](https://ai.google.dev/gemini-api/docs/video)

---

### Kling (Kuaishou)

Génération de vidéos avec audio et entrées de référence.

**Adapté pour :** clips plus longs en une seule prise, image vers vidéo, clips avec son
**API :** plateforme développeur de Kling. Des tiers comme Runway et fal.ai l'hébergent aussi
**Tarifs :** à la seconde, selon le modèle et la résolution. Vérifie auprès du fournisseur par lequel tu l'appelles

**Ce qui a pu être vérifié** (d'après la fiche des modèles chez Runway ; la documentation développeur de Kling ne s'est pas chargée) :
- Kling 4.0 produit des clips de 3 à 30 secondes en 720p ou 1080p, audio inclus
- Kling 3.0 produit des clips de 3 à 15 secondes, jusqu'en 4K
- En entrée : du texte, des images clés, et des références image ou vidéo

**Cas d'usage pour les créations publicitaires :**
- Clips produit plus longs en une seule prise
- Vidéos de marque avec audio synchronisé
- Animer des images produit pour en faire des publicités vidéo

**Documentation :** [Kling AI Developer](https://kling.ai/dev/model/video)

---

### Runway

Génération et montage de vidéos, avec une API qui héberge aussi les modèles d'autres laboratoires.

**Adapté pour :** texte et image vers vidéo, retouche de séquences existantes, comparaison de plusieurs modèles via une seule API
**API :** API Runway
**Tarifs :** des crédits à 0,01 $ l'unité, décomptés à la seconde selon le modèle. Voir les [tarifs de l'API](https://docs.dev.runwayml.com/guides/pricing/)

**Ce que décrit la documentation :**
- Gen-4.5 pour le texte et l'image vers vidéo, Gen-4 Turbo pour l'image vers vidéo, et Aleph pour la retouche de vidéo à vidéo
- Les modèles d'autres laboratoires via la même API, dont Veo, Kling et Seedance
- La durée, la résolution et les fonctions de contrôle varient selon le modèle ; consulte la page du modèle avant de planifier un plan

**Cas d'usage pour les créations publicitaires :**
- Générer des publicités vidéo à partir d'une image de référence
- Restyler ou retoucher des séquences existantes pour coller à l'esthétique de la marque
- Passer le même brief dans plusieurs modèles avec une seule clé

**Documentation :** [Runway API](https://docs.dev.runwayml.com/)

---

### Seedance (ByteDance)

Les modèles vidéo de ByteDance, qui génèrent l'audio et la vidéo ensemble et acceptent plusieurs types de références.

**Adapté pour :** clips avec son générés en une seule passe, génération guidée par des références image, vidéo et audio
**API :** BytePlus ModelArk (officielle). Des tiers comme Runway, Replicate et fal.ai l'hébergent aussi
**Tarifs :** à la seconde, selon le modèle et la résolution. Vérifie auprès du fournisseur par lequel tu l'appelles

**Ce qui a pu être vérifié :**
- ByteDance présente Seedance 2.0 comme une génération conjointe audio-vidéo qui accepte en entrée et en référence du texte, des images, de l'audio et de la vidéo
- Seedance 2.5 figure à côté de la version 2.0 sur BytePlus. La fiche de Runway lui attribue jusqu'à 30 secondes par clip et des résolutions jusqu'à la 4K
- Des niveaux Fast et Mini à moindre coût existent pour la version 2.0

**Cas d'usage pour les créations publicitaires :**
- Publicités vidéo avec voix off et effets sonores synchronisés en une seule passe
- Génération à partir de plusieurs références (images produit, éléments de marque, références de style)
- Itération rapide sur des concepts de publicités vidéo avec les niveaux à moindre coût

**Documentation :** [Seedance](https://seed.bytedance.com/en/seedance2_0)

---

### Higgsfield

Une application de création vidéo construite autour du contrôle des mouvements de caméra.

**Adapté pour :** publicités vidéo sociales où le mouvement de caméra est l'idée elle-même
**Plateforme :** [higgsfield.ai](https://higgsfield.ai/), web et mobile. Aucune API publique n'est annoncée ; le site mentionne un connecteur MCP pour Claude

**Ce que décrit le site :**
- Des mouvements de caméra choisis sous forme d'étiquettes (fixe, caméra à l'épaule, zoom, panoramique)
- Un espace de montage qui change l'angle, la lumière et la caméra d'une vidéo existante
- Cinema Studio : jusqu'à une minute par génération, en 4K
- Les modèles d'autres laboratoires disponibles dans l'application

**Cas d'usage pour les créations publicitaires :**
- Publicités vidéo pour les réseaux sociaux avec un mouvement de caméra voulu
- Animer des images produit en vidéo dynamique
- Plusieurs variantes d'un même plan avec des styles de caméra différents

---

### Comparatif des outils vidéo

| Outil | Durée du clip | Audio | API | Adapté pour |
|------|-------------|-------|-----|------|
| **Veo 3.1** | 4, 6 ou 8 s | Généré | Google Cloud ; tiers | Clips courts avec son, en vertical ou en paysage |
| **Kling 4.0** | 3 à 30 s (fiche de Runway) | Inclus | Kling ; tiers | Clips plus longs en une seule prise |
| **Runway Gen-4.5** | Voir la documentation | Voir la documentation | Officielle | Génération à partir d'une image de référence, retouche de vidéo à vidéo |
| **Seedance 2.5** | Jusqu'à 30 s (fiche de Runway) | Généré avec la vidéo | BytePlus ; tiers | Génération à partir de plusieurs références |
| **Higgsfield** | Jusqu'à 1 min (Cinema Studio) | Voir le site | Aucune annoncée | Contrôle des mouvements de caméra |

---

## Génération de voix et d'audio

Pour poser une voix off réaliste sur une publicité vidéo, ajouter une narration à une démo produit ou générer l'audio de vidéos rendues par le code. Ces outils transforment un script publicitaire en piste voix au rendu naturel.

### Quand utiliser les outils de voix

Beaucoup de générateurs vidéo (Veo, Kling, Seedance) intègrent désormais l'audio en natif. Utilise un outil de voix séparé quand il te faut :

- **Une voix off sur une vidéo muette** : ajouter une piste voix à des clips muets générés par IA ou à des modèles rendus par le code
- **Une voix de marque constante** : cloner une voix précise pour toutes les publicités
- **Des versions en plusieurs langues** : le même script publicitaire dans plus de 20 langues
- **Des itérations de script** : réenregistrer la voix off sans retourner la vidéo
- **Un contrôle précis** : timing, émotion et rythme au cordeau

**Point de vigilance en France :** ne clone la voix de quelqu'un (porte-parole, dirigeant, comédien, client) qu'avec son accord écrit, qui précise les usages, les supports et la durée. La voix est protégée au même titre que l'image, et c'est une donnée personnelle. Pour un comédien, prévois la cession de droits et la rémunération correspondantes. Vérifie aussi si la voix de synthèse doit être signalée sur la plateforme de diffusion.

---

### ElevenLabs

Plateforme de génération et de clonage de voix.

**Adapté pour :** voix off, clonage de la voix de marque, versions multilingues
**API :** API REST avec prise en charge du streaming
**Tarifs :** des formules avec crédits mensuels ; la synthèse vocale coûte environ 1 crédit par caractère. Voir les [tarifs](https://elevenlabs.io/pricing)

**Ce que décrit la documentation :**
- Plus de 90 langues sur les modèles v4 ; 29 sur Multilingual v2
- Clonage de voix à partir d'un court extrait (instantané) ou d'enregistrements plus longs (professionnel)
- Streaming pour la génération en temps réel
- Une bibliothèque de voix prêtes à l'emploi

**Cas d'usage pour les créations publicitaires :**
- Générer des pistes de voix off pour des publicités vidéo
- Cloner la voix du porte-parole de la marque pour toutes les variantes
- Produire la même publicité dans plus de 10 langues à partir d'un seul script
- Tester en A/B différents styles de voix (posé et expert, chaleureux, pressant)

**Exemple d'appel à l'API :**
```bash
curl -X POST "https://api.elevenlabs.io/v1/text-to-speech/{voice_id}" \
  -H "xi-api-key: $ELEVENLABS_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "text": "Fini les heures perdues à monter vos rapports à la main. Essayez DataFlow gratuitement pendant 14 jours.",
    "model_id": "eleven_multilingual_v2",
    "voice_settings": {"stability": 0.5, "similarity_boost": 0.75}
  }' --output voiceover.mp3
```

`eleven_multilingual_v2` est le modèle par défaut de l'API. La [page des modèles](https://elevenlabs.io/docs/models) de l'éditeur liste aussi les plus récents : `eleven_v4` pour la qualité et `eleven_v4_turbo` pour la faible latence. Pour une voix off en français, choisis une voix française dans la bibliothèque : une voix anglophone garde souvent un accent.

**Documentation :** [ElevenLabs API](https://elevenlabs.io/docs/api-reference/text-to-speech/convert)

---

### OpenAI TTS

La synthèse vocale de l'API OpenAI.

**Adapté pour :** voix off rapides et brouillons quand tu utilises déjà l'API OpenAI
**API :** API OpenAI (même SDK que les modèles GPT)
**Tarifs :** voir les [tarifs d'OpenAI](https://platform.openai.com/docs/pricing)

**Ce que décrit la documentation :**
- Des voix intégrées (le guide en liste 13)
- Des voix personnalisées créées à partir d'un enregistrement de consentement de la personne et d'un échantillon correspondant
- Streaming en temps réel
- **Une date d'arrêt :** `tts-1`, `tts-1-hd` et `gpt-4o-mini-tts` s'arrêtent le 6 janvier 2027. Consulte le guide pour connaître le modèle de remplacement avant de construire dessus

**Cas d'usage pour les créations publicitaires :**
- Voix off rapide pour les versions brouillon et les versions de test
- Narration en gros volume
- Maquetter l'audio d'une publicité avant d'investir dans une voix clonée

**Documentation :** [OpenAI TTS](https://platform.openai.com/docs/guides/text-to-speech)

---

### Cartesia Sonic

Génération de voix conçue pour les applications en temps réel.

**Adapté pour :** voix en temps réel et interactive, streaming
**API :** REST + streaming WebSocket
**Tarifs :** une offre gratuite et des formules payantes, facturées en crédits à raison d'environ 1 par caractère. Voir les [tarifs](https://cartesia.ai/pricing)

**Ce que décrit la documentation :**
- `sonic-3.6` est le modèle actuel
- 44 langues
- Clonage de voix instantané et professionnel
- Un rythme et une intonation qui suivent le contexte émotionnel du texte, sans balises
- Une API de streaming pour la génération en temps réel

**Cas d'usage pour les créations publicitaires :**
- Préécoute en temps réel de la publicité pendant l'itération créative
- Vidéos de démo interactives avec narration dynamique
- Voix off dans une voix de marque clonée

**Documentation :** [Cartesia Sonic](https://docs.cartesia.ai/build-with-cartesia/tts-models/latest)

---

### Voicebox (open source)

Un studio de synthèse vocale gratuit qui tourne sur ta propre machine, avec plusieurs moteurs de synthèse ouverts derrière.

**Adapté pour :** clonage de voix sans coût au caractère, contenus confidentiels ou d'avant-lancement qui ne doivent pas quitter la machine
**API :** API REST locale sur `http://127.0.0.1:17493`
**Tarifs :** gratuit (licence MIT). Tout tourne sur ta machine.
**Technologies :** Tauri (Rust) + React + FastAPI (Python)

**Ce que décrit le projet :**
- Huit moteurs de synthèse vocale, dont Qwen3-TTS, Chatterbox et Kokoro
- 23 langues tous moteurs confondus ; certains moteurs ne gèrent que l'anglais
- Clonage de voix à partir de courts échantillons audio
- Un éditeur multipiste avec ligne de temps pour composer des conversations
- Accélération GPU sur Apple Silicon, NVIDIA et AMD
- Aucune dépendance au cloud : tout le traitement se fait sur l'appareil

**Cas d'usage pour les créations publicitaires :**
- Cloner la voix d'un porte-parole de marque pour toutes les variantes de publicités
- Générer des voix off par lots sans coût au caractère
- Génération privée, en local, quand le contenu publicitaire est sensible ou d'avant-lancement
- Maquetter des variantes de voix avant de s'engager sur un service payant

**Exemple d'appel à l'API :**
```bash
curl -X POST http://127.0.0.1:17493/generate \
  -H "Content-Type: application/json" \
  -d '{"text": "Fini les heures perdues à monter vos rapports à la main.", "profile_id": "abc123", "language": "fr"}'
```

Avant de générer en français, vérifie que le moteur choisi gère bien cette langue (certains ne gèrent que l'anglais, voir plus haut).

**Installation :** applications de bureau pour macOS et Windows sur [voicebox.sh](https://voicebox.sh) ; sous Linux, compilation depuis les sources :
```bash
git clone https://github.com/jamiepine/voicebox.git
cd voicebox && make setup && make dev
```

**Documentation :** [GitHub](https://github.com/jamiepine/voicebox)

---

### Autres outils de voix

| Outil | Adapté pour | Ce qu'annonce l'éditeur | Site |
|------|------|------------------------|------|
| **Resemble AI** | Travaux de voix en entreprise qui doivent rester en interne | Déploiement sur site, en conteneurs | [resemble.ai](https://www.resemble.ai/) |
| **WellSaid Labs** | Voix sous licence pour un usage commercial | Voix enregistrées par des comédiens consentants et rémunérés ; plus de 55 langues et accents | [wellsaid.io](https://www.wellsaid.io/) |
| **Fish Audio** | Clonage de voix avec contrôle de l'émotion | Clonage à partir d'un court échantillon, balises d'émotion, plus de 30 langues | [fish.audio](https://fish.audio/) |
| **Murf AI** | Équipes non techniques | Studio dans le navigateur, plus de 200 voix, plus de 35 langues | [murf.ai](https://murf.ai/) |
| **Google Cloud TTS** | Équipes sur Google Cloud | Intégré à Google Cloud ; consulte sa liste de voix | [Google TTS](https://cloud.google.com/text-to-speech) |
| **Amazon Polly** | Équipes sur AWS | Contrôle par SSML ; plus de 100 voix dans plus de 40 langues et variantes | [Amazon Polly](https://aws.amazon.com/polly/) |

---

### Comparatif des outils de voix

Informations annoncées par les éditeurs, vérifiées le 19/11/2026. La qualité se juge à l'oreille : teste un script court dans deux ou trois outils.

| Outil | Clonage de voix | Langues | Fonctionne sur |
|------|---------------|-----------|------|
| **ElevenLabs** | Instantané et professionnel | Plus de 90 sur les modèles v4 | API cloud |
| **OpenAI TTS** | Voix personnalisées à partir d'un enregistrement de consentement | Voir le guide | API cloud |
| **Cartesia Sonic** | Instantané et professionnel | 44 | API cloud |
| **Fish Audio** | À partir d'un court échantillon | Plus de 30 | API cloud |
| **WellSaid** | Voix de comédiens sous licence | Plus de 55 langues et accents | API cloud |
| **Voicebox** | Oui, en local | 23 tous moteurs confondus | Ta machine (open source) |

### Options d'outils de voix selon le besoin

Ce sont des options à évaluer, pas un classement. Teste un script court dans deux ou trois outils et juge à l'oreille ; vérifie les tarifs et la liste de langues à jour chez chaque éditeur. Pour le marché français, fais écouter le résultat à une oreille francophone : liaisons, noms de marque, chiffres et sigles sont les pièges habituels.

```
Besoin d'une voix off pour des publicités ?
├── Cloner une voix de marque précise → options possibles : ElevenLabs, Cartesia, Fish Audio, Resemble AI (sur site)
├── Multilingue (même publicité, plusieurs langues) → options possibles : ElevenLabs, Cartesia, WellSaid Labs
├── Gratuit / open source / en local → options possibles : Voicebox
├── Déjà sur l'API OpenAI → options possibles : OpenAI TTS (vérifie la date d'arrêt du modèle)
├── Voix sous licence avec comédiens rémunérés → options possibles : WellSaid Labs
└── Temps réel / interactif → options possibles : Cartesia Sonic
```

### Workflow : voix + vidéo

```
1. Écris le script de la publicité (utilise le skill ad-creative pour le texte)
2. Génère la voix off avec ElevenLabs ou OpenAI TTS
3. Génère ou rends la vidéo :
   a. Vidéo muette (générée par IA ou rendue par le code) → ajoute la piste voix
   b. Ou utilise Veo/Seedance avec audio natif (pas de voix off séparée)
4. Assemble avec ffmpeg si la voix est ajoutée à part :
   ffmpeg -i video.mp4 -i voiceover.mp3 -c:v copy -c:a aac output.mp4
5. Génère les variantes (autres scripts, autres voix ou autres langues)
```

---

## Vidéo par le code

Pour des publicités vidéo sur modèle, pilotées par les données, rends la vidéo à partir de code plutôt que de prompts. Un générateur vidéo par IA produit une vidéo unique à chaque fois ; un framework de vidéo par le code rend, à partir de modèles et de données, une vidéo déterministe et strictement conforme à la marque. Deux options courantes : **Remotion** (composants React) et **Hyperframes** (fichiers HTML). Pour leurs différences et la façon de choisir, voir le skill `video` ; pour les licences et les fonctionnalités à jour, consulte la documentation de chaque projet ([remotion.dev](https://www.remotion.dev/docs), [hyperframes.heygen.com](https://hyperframes.heygen.com/introduction)).

**Adapté pour :** variantes de publicités sur modèle, vidéo personnalisée, production fidèle à la marque

### Pourquoi la vidéo par le code pour la publicité

| Générateurs vidéo par IA | Vidéo par le code |
|---------------------|----------|
| Résultat unique à chaque fois | Déterministe, au pixel près |
| Piloté par prompt, moins de contrôle | Contrôle total par le code sur chaque image |
| Difficile de coller exactement à la marque | Couleurs, polices et espacements exacts de la marque |
| Génération une par une | Rendu par lots de centaines de vidéos à partir de données |
| Pas d'insertion de données dynamiques | Personnalisation avec des prénoms, des prix, des chiffres |

### Cas d'usage pour les créations publicitaires

**1. Publicités produit dynamiques**
Fournis un tableau JSON de produits et rends une publicité vidéo unique pour chacun. Exemple avec Remotion (le même modèle fonctionne comme composition HTML dans Hyperframes) :
```tsx
// Composant Remotion simplifié pour des publicités produit
export const ProductAd: React.FC<{
  productName: string;
  price: string; // au format français, par exemple « 49,90 € »
  imageUrl: string;
  tagline: string;
}> = ({productName, price, imageUrl, tagline}) => {
  return (
    <AbsoluteFill style={{backgroundColor: '#fff'}}>
      <Img src={imageUrl} style={{width: 400, height: 400}} />
      <h1>{productName}</h1>
      <p>{tagline}</p>
      <div className="price">{price}</div>
      <div className="cta">J'en profite</div>
    </AbsoluteFill>
  );
};
```

Si tu affiches un prix barré ou une réduction, le prix de référence doit respecter les règles sur les annonces de réduction de prix (prix le plus bas pratiqué sur les 30 derniers jours) : alimente le modèle avec des données de prix fiables.

**2. Variantes vidéo pour A/B test**
Rends le même modèle avec des titres, des CTA ou des jeux de couleurs différents :
```tsx
const variations = [
  {headline: "-50 % aujourd'hui seulement", cta: "J'en profite", theme: "urgent"},
  {headline: "Déjà adopté par 10 000 équipes", cta: "Essayer gratuitement", theme: "social-proof"},
  {headline: "Conçu pour aller vite", cta: "Tester maintenant", theme: "benefit"},
];
// Rendre toutes les variantes par programme
```

Ces titres sont des exemples de structure. Une urgence (« aujourd'hui seulement ») ou un chiffre de preuve sociale (« 10 000 équipes ») ne s'emploient que s'ils sont vrais : une fausse urgence ou un chiffre inventé sont des pratiques commerciales trompeuses.

**3. Vidéos de prospection personnalisées**
Génère des vidéos qui s'adressent aux prospects par leur prénom, pour la prospection à froid ou la vente. Utiliser le prénom et les données d'un prospect est un traitement de données personnelles : reste dans le cadre RGPD de ta prospection (B2B ou B2C, information et droit d'opposition).

**4. Production par lots de publicités sociales**
Rends le même contenu dans chaque format d'image, avec une composition (mise en page) par format :
- 1:1 pour le fil d'actualité
- 9:16 pour les Stories et les Reels
- 16:9 pour YouTube

Chaque format a besoin de sa propre mise en page : un fichier Hyperframes ne se rend qu'à son propre format, et une photo produit cadrée pour le 9:16 est rognée en 16:9. Vérifie, pour chaque taille, l'image où le zoom est au maximum : produit, logo ou texte coupé (voir le [guide Hyperframes](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/hyperframes.md#product-photos), en anglais).

### Workflow de vidéo par le code pour les créations publicitaires

```
1. Conçois le modèle, avec une mise en page par format d'image (ou fais-le écrire par un agent IA)
2. Définis le schéma de données (produits, titres, CTA, images)
3. Injecte le tableau de données dans le modèle
4. Rends toutes les variantes par lots et vérifie les images dans chaque taille
5. Importe le tout dans la plateforme publicitaire
```

### Pour démarrer

Les commandes ci-dessous concernent Remotion ; pour l'installation de Hyperframes, voir le skill `video`.

```bash
# Créer un nouveau projet Remotion
npx create-video@latest

# Rendre une seule vidéo
npx remotion render src/index.ts MyComposition out/video.mp4

# Rendu par lots à partir de données
npx remotion render src/index.ts MyComposition --props='{"data": [...]}'
```

---

## Choisir le bon outil

### Options selon le besoin

Pars de l'approche (vidéo par le code ou génération par IA), puis choisis un outil. Les outils listés sont des options à évaluer, pas un classement : les modèles évoluent vite, alors passe le même brief dans deux ou trois d'entre eux et compare les résultats, puis vérifie les versions et les tarifs à jour sur le site de chaque éditeur.

```
Besoin de publicités vidéo ?
├── Sur modèle, pilotées par les données (même structure, données différentes)
│   └── Vidéo par le code (Remotion, Hyperframes ; voir le skill video)
├── Création unique à partir de prompts (exploratoire)
│   ├── Dialogue / voix off dans le clip → options possibles : Veo, Kling, Seedance
│   ├── Cohérence d'une scène à l'autre → options possibles : les modèles qui acceptent des images de référence (Veo, Seedance, Kling)
│   ├── Sortie verticale native (9:16) → options possibles : Veo
│   ├── Gros volume à bas coût → options possibles : les niveaux Fast, Lite ou Mini de Veo, Kling et Seedance
│   └── Travail de caméra cinématographique → options possibles : Higgsfield, Kling
└── Les deux → génération par IA pour la création phare, vidéo par le code pour les variantes

Besoin de publicités image ?
├── Texte / titres dans l'image → options possibles : Ideogram, Gemini image, Recraft
├── Constance du produit d'une variante à l'autre → options possibles : Flux et Gemini image (multi-références)
├── Itérations rapides sur des images existantes → options possibles : Gemini image, GPT Image
├── Visuels finaux soignés → options possibles : Flux, Midjourney
└── Gros volume à bas coût → options possibles : le niveau Klein de Flux, le modèle image Lite de Gemini
```

### Comparatif des coûts pour 100 variantes de publicités

Des ordres de grandeur pour comparer les approches, pas des devis. Les prix changent souvent : vérifie la page tarifs de chaque éditeur avant d'établir un budget. Montants en dollars, tels que publiés par les éditeurs.

| Approche | Outil | Coût approximatif |
|----------|------|-----------------|
| 100 images fixes | Une API d'images | ~3 à 25 $, sur la base des 0,03 à 0,25 $ par image publiés par les éditeurs vérifiés le 19/11/2026 |
| 100 vidéos de 15 s | Veo 3.1 Fast via l'API de Runway (0,15 $ par seconde avec audio, vérifié le 19/11/2026) | ~225 $ |
| 100 vidéos de 15 s | Vidéo par le code (sur modèle) | Uniquement le calcul du rendu (auto-hébergé) ; vérifie les conditions de licence |
| 10 vidéos phares + 90 sur modèle | Veo + vidéo par le code | ~22 $ + temps de rendu |

### Workflow de production publicitaire à grande échelle

1. **Génère la création phare** avec l'IA (Nano Banana, Flux, Veo) : haute qualité, exploratoire
2. **Construis des modèles** en code (Remotion ou Hyperframes) à partir des schémas créatifs gagnants
3. **Produis les variantes par lots** à partir de données (produits, titres, CTA)
4. **Itère** : les outils d'IA pour trouver de nouveaux angles, les modèles par le code pour le volume

Cette approche hybride te donne l'exploration créative des générateurs par IA, plus la constance et le volume du rendu par le code.

---

## Formats d'image par plateforme

Quand tu génères des images pour des publicités, demande les bonnes dimensions :

| Plateforme | Emplacement | Format d'image | Taille recommandée |
|----------|-----------|-------------|-----------------|
| Meta, fil d'actualité | Image seule | 1:1 | 1080x1080 |
| Meta Stories/Reels | Vertical | 9:16 | 1080x1920 |
| Meta, carrousel | Carré | 1:1 | 1080x1080 |
| Google Display | Paysage | 1.91:1 | 1200x628 |
| Google Display | Carré | 1:1 | 1200x1200 |
| LinkedIn, fil d'actualité | Paysage | 1.91:1 | 1200x627 |
| LinkedIn, fil d'actualité | Carré | 1:1 | 1200x1200 |
| TikTok, fil | Vertical | 9:16 | 1080x1920 |
| Twitter/X, fil | Paysage | 16:9 | 1200x675 |
| Twitter/X, carte | Paysage | 1.91:1 | 800x418 |

Indique ces dimensions dans tes prompts de génération pour éviter d'avoir à rogner ou à redimensionner ensuite.

**Exemple de prompt.** Les générateurs d'images répondent souvent mieux à un prompt en anglais ; garde alors le texte à afficher en français, entre guillemets.

```
Square 1080x1080 social ad, clean product photo of a stainless steel water bottle on a light wooden table, soft morning light, generous empty space at the top for a headline. Headline text in French, bold sans-serif: "Votre eau reste fraîche 24 h"
```

Traduction française du prompt : « Publicité carrée 1080x1080 pour les réseaux sociaux, photo produit épurée d'une gourde en inox posée sur une table en bois clair, lumière douce du matin, grand espace vide en haut pour un titre. Texte du titre en français, en linéale grasse : "Votre eau reste fraîche 24 h" ». Comme toujours, l'affirmation du titre doit être vraie pour le produit.
