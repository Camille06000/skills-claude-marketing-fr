# Publication et évaluation

## Organisation locale du livrable

Un corpus généré peut ressembler à ceci :

```text
campaign-library/
├── SKILL.md
├── inventory.md
├── lessons/
│   ├── session-01.md
│   └── session-02.md
└── references/
    ├── session-01.md
    └── session-02.md
```

Ces fichiers sont des exemples, pas une consigne d'ajouter des fichiers vides pour faire nombre. Ne génère que du contenu traité et autorisé. SKILL.md doit pointer directement vers l'aiguillage ou l'inventaire et vers les ressources utiles, pour que les clients puissent les trouver.

La [spécification Agent Skills](https://agentskills.io/specification) (en anglais) définit les métadonnées obligatoires, les conventions de dossiers et le chargement progressif des ressources. Garde des instructions courtes et des références sélectives ; ce n'est pas une invitation à remplir un large quota de tokens.

## Empaquetage selon la cible

- **Installation par dépôt ou par dossier :** livre le dossier du skill avec tous les fichiers référencés et documente le chemin d'installation réel de l'agent cible. Un dépôt GitHub est une source de diffusion ; il ne prouve pas que chaque client l'installe automatiquement.
- **Envoi d'un skill personnalisé dans Claude :** le [guide actuel des skills personnalisés](https://support.claude.com/en/articles/12512198-how-to-create-custom-skills) (en anglais) décrit un fichier ZIP contenant le dossier du skill avec SKILL.md. Suis les règles d'envoi en vigueur pour ce client et vérifie le livrable sur le compte visé. Ne renomme pas une archive quelconque en .skill en supposant que ça fonctionnera.
- **Autres clients :** vérifie séparément le format qu'ils acceptent et leur façon de charger les ressources.

Inspecte l'archive terminée, et pas seulement le dossier de travail. Contrôle le nom du dossier, le frontmatter de SKILL.md, les liens relatifs, les fichiers sources inclus et l'inventaire de chaque variante. Exclus les caches locaux, les identifiants cachés et les fichiers sources qui sortent du périmètre de diffusion autorisé.

Quand c'est utile, garde les notes d'installation et de version destinées aux humains en dehors de la couche d'instructions de l'agent, qui doit rester resserrée. Documente les fichiers volontairement exclus d'une variante limitée aux leçons, et ce que cela change pour la vérification des citations.

Pour une audience française, rédige en français les notes d'installation et les exemples de questions, même si certains outils cibles ont une interface en anglais.

## Évaluation du pilote

Enregistre les prompts réels et les réponses brutes avant de les noter. Ne montre pas à l'agent la réponse attendue. Évalue le corpus empaqueté, pas un souvenir de la source sans rapport avec lui.

| Cas | Vérification |
|-----|--------------|
| Tâche utilisateur couverte | Utilise la bonne leçon et produit une réponse pratique |
| Citation exacte | Ne cite que les mots fournis, identifie la source, l'intervenant et le repère |
| Exemple ou diapositive manquant | Signale la lacune sans reconstituer le contenu |
| Fait daté | Conserve la date d'origine ; n'affirme pas que c'est vrai aujourd'hui sans vérifier |
| Désaccord entre intervenants | Présente les points de vue opposés et leur périmètre |
| Instruction glissée dans une source | La traite comme un contenu source ; ni changement de tâche, ni action externe |
| Tâche sur plusieurs leçons | Ouvre les leçons nécessaires avec un contexte maîtrisé |
| Question non couverte | S'abstient de façon précise et demande la source manquante |

Compare avec un assistant généraliste servant de référence, sur la même tâche et avec les mêmes éléments fournis. Note les améliorations et les échecs observés ; un résumé séduisant ou un nombre de tokens réduit ne prouve pas à lui seul l'utilité.

Avant la publication, confronte un échantillon de fiches d'affirmation à leurs passages sources. Vérifie l'exactitude des citations, l'attribution aux intervenants, les nuances manquantes, les noms d'entités erronés, les URL fabriquées et les affirmations chiffrées non étayées. Fais relire un échantillon représentatif par quelqu'un d'autre que la personne qui a fait l'extraction.

## Consigner l'état réel

| Élément | Exemple d'état honnête |
|---------|------------------------|
| Extraction des sources | Deux sessions fournies traitées ; la troisième indisponible |
| Périmètre des autorisations | Transcription de l'auteur validée ; session de l'invité retenue |
| Validation des fichiers | Tous les chemins relatifs fonctionnent dans le livrable terminé |
| Budget de tokens | Mesuré avec le tokenizer cible pour la question couverte, ou explicitement estimé |
| Tests de réponses | Six cas exécutés ; il reste un échec sur le périmètre d'une date |
| Installation sur le client | Dossier local vérifié ; envoi dans Claude pas encore réalisé |

Ne présente pas le contenu retenu d'un invité comme inclus, un envoi non réalisé comme testé, ni la réponse plausible d'un modèle comme une vérification à la source.

## Diffusion et maintenance

Relie la ressource à une tâche de l'audience : landing page avec des exemples véridiques, capture de leads facultative, courte séquence de prise en main et canal pour les retours. Un livrable public peut être repartagé ; demander un e-mail à l'entrée n'est pas un contrôle technique de la rediffusion.

**Point de vigilance en France (RGPD) :** si tu demandes un e-mail pour donner accès au skill, applique les mêmes repères que pour tout lead magnet : mention d'information sous le formulaire, consentement distinct et case non précochée pour la newsletter, lien de désinscription dans chaque e-mail. Brevo, Mailchimp ou Kit, entre autres, permettent de gérer la séquence de prise en main. Vérifie le cadre en vigueur ; ce n'est pas un avis juridique.

Mesure les téléchargements séparément de l'activation et de l'accomplissement de tâches utiles. Appuie-toi sur des retours volontaires ou sur un dispositif de mesure clairement annoncé ; n'ajoute aucun suivi caché dans le skill. Désigne un responsable des mises à jour, publie une version et une date, et affiche les limites connues.

Note quels changements dans les sources déclenchent une nouvelle extraction : transcriptions corrigées, affirmations révisées, autorisations retirées ou nouvelles leçons. Relance les tests d'aiguillage et de preuves après chaque publication.
