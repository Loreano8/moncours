# MonCours · consignes pour les agents (Claude, Codex…)

Ce fichier est la source de vérité commune à tous les agents qui travaillent sur ce dépôt.
Claude Code le lit via `CLAUDE.md`, Codex le lit directement. Si vous changez une règle ou une
décision, mettez à jour ce fichier dans le même commit.

## Le projet en une phrase

MonCours met gratuitement à disposition des élèves du Bénin les cours conformes au programme
officiel, avec exercices, quiz et outils d'organisation, sur le web puis sur Android
(l'iPhone passe d'abord par le site installable).

- Fondateur : **Loreano** (francophone : écrire en français, ton simple et direct).
- Public : élèves de collège et de lycée au Bénin, y compris les **cours du soir**, et leurs parents.
- Statut : **maquette et présentation terminées, pas encore de code de production.**

## Ce qui est dans le dépôt

| Dossier | Contenu |
|---|---|
| `maquette/index.html` | Maquette cliquable (un seul fichier HTML, sans dépendance à installer). C'est la référence du design et des parcours. |
| `presentation/` | Présentation pour les enseignants (12 diapositives) : `deck.json` (ordre, polices) et `slides/*.html` (une diapositive par fichier, canevas 1920×1080, styles en ligne). |
| `founder/` | Analyses business : fiche de l'idée, conseil d'administration, concurrents. |
| `docs/charte-editoriale.md` | Comment écrire chaque chapitre (structure, style, exercices, relecture). |

Versions publiées (privées, accessibles au fondateur) :
- Maquette : https://claude.ai/artifact/4SYCEGMdTQduYSem3QdNrY
- Présentation : https://claude.ai/artifact/VcKRyf6uyUpsPpkHdh6Cv7

## Classes, séries et matières

Toutes les classes de la 6e à la Terminale sont affichées. **Seules la 3e et la Terminale sont
disponibles** au lancement ; les autres portent l'étiquette « Bientôt ».

| Matière | 3e | Tle A1 / A2 | Tle B | Tle C / D |
|---|:-:|:-:|:-:|:-:|
| Communication écrite | oui | | | |
| Lecture | oui | | | |
| Français | | oui | oui | oui |
| Philosophie | | oui | oui | oui |
| Mathématiques | oui | oui | oui | oui |
| PCT (physique-chimie-technologie) | oui | | | oui |
| SVT | oui | oui | oui | oui |
| Histoire-Géographie | oui | oui | oui | oui |
| Économie | | | oui | |
| LV1 | anglais | au choix | au choix | anglais |
| LV2 | espagnol ou allemand | écrite au BAC | orale seulement | |

- LV1 et LV2 au choix entre anglais, espagnol et allemand (la LV2 différente de la LV1).
- A1 et A2 ont les mêmes matières, C et D aussi : seuls les coefficients changent.
- Séries G1 et G2 : affichées « Bientôt ». Pas d'EPS pour l'instant.
- L'élève voit d'abord sa série, mais peut consulter les cours de toutes les autres (onglet Explorer).

## Fonctions, par version

- **Version 1** : cours + exercices + quiz ; compte à rebours BEPC/BAC (dates mises à jour chaque
  année) ; emploi du temps modifiable (cours du jour ou du soir) ; notes et moyennes ; livres au
  programme (titres et auteurs seulement) ; fiches résumés payantes (à l'unité ou Premium) ;
  Premium par Mobile Money ; « Nous contacter » ; site web puis Android et iPhone.
- **Version 2** : vidéos d'explication (à l'unité ou Premium) ; annales corrigées ; examens blancs ;
  espace parent (Premium, application parent séparée, plusieurs enfants, notifications tirées de
  l'emploi du temps) ; achat de livres officiels avec livraison ; annonces locales par zone ;
  mode concentration.
- **Version 3** : questions payantes à un enseignant (dans l'app, visibles des parents, modérées) ;
  répétiteurs à domicile (identités vérifiées des deux côtés, notes réciproques) ; notes et absences
  transmises par les écoles partenaires ; autres classes et pays.
- **Plus loin** : partenariat avec le ministère, référent par collège, téléphone verrouillé sur
  MonCours, enseignement supérieur avec un « cartable » strictement privé.

Ne pas ajouter à la maquette une fonction d'une version ultérieure sans que le fondateur le demande.

## Monétisation (prix indicatifs, à valider)

Cours gratuits avec publicité discrète. Premium : 200 FCFA/semaine, 1 000 FCFA/mois, 5 000 FCFA
« Pass examen ». Fiche résumé : 100 FCFA. Paiement MTN MoMo, Moov Money, Celtiis, carte à code
(agrégateur type FedaPay ou KkiaPay).

## Design

- Polices : **Fredoka** (titres, 500/600) et **Nunito Sans** (texte), via Google Fonts.
- Couleurs (clair) : papier `#F5F3EA`, surface `#FFFEF9`, encre `#17322A`, texte secondaire
  `#56665F`, filets `#E1DCCB`, vert `#0B6E4F`, jaune `#F2C230` (texte sombre dessus), rouge `#B83A33`.
  Un thème sombre existe (voir les variables CSS de la maquette).
- Inspiration : drapeau béninois (vert, jaune, rouge) utilisé avec retenue.
- Toujours tester en largeur téléphone (≈ 400 px) : c'est l'usage principal.
- Couleur de chaque matière : voir l'objet `SUBJ` dans `maquette/index.html`.

## Règles à respecter

- **Droit d'auteur** : aucun contenu copié de manuels ou de sites. Les cours sont écrits par des
  enseignants sous contrat, selon le programme officiel.
- **Mineurs** : collecter le minimum de données ; consentement parental ; pas de publicité ciblée.
- **Ne jamais inventer** de chiffres, de prix de concurrents ou d'avis : écrire « à vérifier ».
- Pas de logo ni de mention « officiel » du ministère sans partenariat.
- Tout le texte visible par les utilisateurs est en français.

## Façon de travailler à plusieurs agents

- Une branche par tâche, nommée `claude/…` ou `codex/…`, puis une pull request vers `main`.
  Le fondateur valide les fusions. (Le tout premier commit a été poussé directement sur `main`.)
- Décrire dans la pull request ce qui change et pourquoi, en français simple.
- Avant de modifier la maquette, la rouvrir dans un navigateur et vérifier qu'il n'y a pas d'erreur
  JavaScript dans la console.
- Garder ce fichier à jour : c'est la mémoire commune entre les sessions et entre les agents.

## Review guidelines (consignes de relecture)

Elles s'appliquent à Codex quand il relit une pull request, et à Claude quand il relit celle de Codex.

- **Écrire la relecture en français**, en phrases simples : le fondateur la lit.
- Commencer par un **avis global** en une ou deux phrases : à fusionner, à fusionner après corrections,
  ou à revoir.
- Classer chaque remarque : **bloquant** (erreur, risque juridique, règle de ce fichier non respectée),
  **important** (amélioration nette) ou **suggestion** (au choix).
- Vérifier en priorité : le respect des règles ci-dessus (droit d'auteur, mineurs, rien d'inventé),
  la cohérence avec les classes, séries et la feuille de route décrites ici, l'usage sur un petit
  téléphone, et le français du texte visible par les élèves.
- Critiquer franchement, mais proposer une correction concrète pour chaque problème.
- Celui qui a écrit la pull request répond à chaque remarque : il corrige, ou explique pourquoi il ne
  corrige pas. Le fondateur tranche les désaccords qui restent.
