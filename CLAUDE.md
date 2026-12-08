# CLAUDE.md

Ce fichier guide Claude Code (claude.ai/code) pour travailler dans ce dépôt.

## Le projet

**Fontesque** est une application web mobile (PWA « ajoutée à l'écran d'accueil » sur iPhone) de suivi de musculation et de street workout : programmes, séances en direct avec minuteur de repos, records (PR), poids de corps, photos de progression et « roadmaps » de figures (muscle-up, handstand, front lever, drapeau).

Toute l'application tient dans **un seul fichier** : `fontesque (4).html` (~460 Ko, ~3300 lignes). Pas de build, pas de dépendances, pas de framework, pas de tests. Le HTML, le CSS et le JS sont inline.

## Fichiers du dépôt

| Fichier | Rôle |
|---|---|
| `fontesque (4).html` | **L'application.** C'est le fichier qu'on modifie. Le nom (avec espace et parenthèses) est référencé ailleurs : ne pas le renommer sans mettre à jour `apercu-iphone.html`. |
| `apercu-iphone.html` | Outil de dev : affiche l'app dans un cadre d'iPhone via une `<iframe>` pointant sur `fontesque%20(4).html`. |
| `Historique des PR – tableaux.html`, `Progression allégée.html` | Maquettes/exports « bundlés » (polices et assets encodés dedans, 1–2 Mo). Ce sont des références de design, pas du code de l'app. Ne pas les lire en entier ni les éditer. |
| `.claude/launch.json` | Serveur de prévisualisation `apercu-iphone` (`python -m http.server 8766`). |

## Artefact « Fontesque (test) »

L'app est aussi publiée comme artefact claude.ai : **Fontesque (test)** — https://claude.ai/artifact/R1DLaStB8p8h8zSqnckVkw. C'est là que l'utilisateur teste sur iPhone.

- **Après chaque correction de `fontesque (4).html`, mettre aussi à jour l'artefact** (sans attendre qu'on le demande).
- Méthode : lire l'artefact (`Artifact` action `read`, avec `path: "index.html"` pour récupérer la copie locale), appliquer **les mêmes modifications** à cette copie, puis republier avec `url`. Ne pas republier directement `fontesque (4).html` : la version de l'artefact a une ligne d'enveloppe en tête et le titre `Fontesque (test)`, à conserver.
- Capacités déclarées : `sample` (utilisé par l'écran Coach via `claude.use("sample")`). Omettre `capabilities` lors d'un republish pour les conserver.

## Revue critique par Gemini et Codex (après chaque modification)

**Après chaque modification de `fontesque (4).html`**, faire relire le changement par **Gemini** (via la CLI d'Antigravity, `agy`) et **Codex** (CLI `codex`), sans attendre qu'on le demande. Leur rôle est **critique** : proposer d'autres façons de faire, repérer les bugs, simplifications et cas oubliés — pas valider.

Règles pour les relecteurs :
- Ils ne regardent **que `fontesque (4).html`** : le diff du changement, plus le code autour si besoin. Ils ne lisent **pas** `CLAUDE.md`, ni `apercu-iphone.html`, ni `index.html`, ni les autres fichiers.
- Lecture seule : ils ne modifient jamais le code.
- Ils reçoivent dans la demande ce bref contexte (à la place de `CLAUDE.md`) : app mobile iPhone (PWA) en un seul fichier HTML sans build ni framework, code compact volontaire ; UI en français avec traduction anglaise (`I18N_EN`/`I18N_RX`) ; données utilisateur dans `localStorage` qui ne doivent jamais casser (migrations dans `mig()`). Ne pas proposer React, un build ou un découpage en fichiers.

Procédure :
1. Écrire dans le scratchpad un fichier de demande : le bref contexte + la consigne critique (« propose d'autres approches, signale bugs, cas limites, simplifications ; classe par importance ; réponds en français ») + le diff (`git diff -- "fontesque (4).html"`, ou le diff du commit si déjà commité).
2. Lancer les deux **en parallèle**, en lecture seule, depuis le dossier du projet :
   - `codex exec -s read-only --skip-git-repo-check -o <rapport-codex.md> - < <demande.txt>`
   - `"$USERPROFILE/.gemini/bin/agy.exe" --mode plan --print-timeout 600s --add-dir <scratchpad> --add-dir "C:/Users/eth3c/fontesque" -p="Lis le fichier <demande.txt> et suis exactement ses consignes. Ne modifie aucun fichier. N'exécute jamais de commande terminal : utilise uniquement tes outils intégrés de lecture et de recherche de fichiers." > <rapport-gemini.md>` (`--mode plan` = lecture seule ; garder `-p=` collé à sa valeur et en dernier). En mode non interactif, `agy` refuse toute commande terminal (les règles `permissions.allow` ne s'appliquent pas) : d'où la consigne de n'utiliser que ses outils de fichiers.
   - Dans la demande, donner le **chemin absolu** `C:/Users/eth3c/fontesque/fontesque (4).html` (sinon `agy` cherche dans le scratchpad).
3. Lire les deux rapports et en faire **un résumé à l'utilisateur** : chaque suggestion, avec mon avis (bonne idée ou non, et pourquoi).
4. **L'utilisateur décide** de ce qui est appliqué : ne rien appliquer automatiquement.
5. Ensuite seulement, mettre à jour l'artefact (et GitHub si demandé).

Si un outil échoue (non connecté, quota), le dire dans le résumé et continuer avec l'autre. Les deux réutilisent les connexions des applications bureau (Codex : compte ChatGPT ; `agy` : compte Antigravity). En cas de déconnexion : `codex login`, ou lancer `agy` dans un terminal. La CLI `gemini` (npm) ne marche plus avec un compte Google personnel : ne pas l'utiliser.

## Lancer / vérifier

- Prévisualisation : `preview_start` avec le nom `apercu-iphone`, puis ouvrir `http://127.0.0.1:8766/apercu-iphone.html` (cadre iPhone) ou `http://127.0.0.1:8766/fontesque%20(4).html` (app seule).
- Tester en viewport mobile (375×812) : l'UI est pensée pour le tactile (swipe-to-delete, bottom sheets, `safe-area-inset`).
- Les données vivent dans le `localStorage` du navigateur : pour repartir de zéro, vider la clé `fontesque-v3`.

## Lire et éditer le fichier

Le code est **minifié à la main** : beaucoup de lignes font plusieurs milliers de caractères (CSS lignes ~12–575, données d'exercices ligne ~585, etc.).

- Chercher avec `Grep` (nom de fonction, classe CSS, texte affiché) plutôt que lire le fichier entier.
- Pour les lignes très longues, utiliser `Edit` avec une chaîne `old_string` courte et unique ; ne jamais réécrire le fichier complet avec `Write`.
- Respecter le style existant : noms courts (`S`, `pf`, `po`, `ap`, `cr`…), fonctions fléchées, templates littéraux, pas de point-virgule superflu, pas de retours à la ligne ajoutés dans les blocs compacts.
- Le texte de l'interface est en **français** (tutoiement). Toute nouvelle chaîne visible doit aussi être ajoutée à la traduction anglaise (voir i18n).

## Architecture

Ordre approximatif du fichier :

1. `<head>` + `<style>` — tout le CSS. Variables de thème : `--bg`, `--c` (carte), `--b` (bordure), `--t` (texte), `--m` (texte atténué), `--p` (violet principal), `--ok`, `--wn`. Thème via `data-theme` sur `<html>`.
2. Squelette DOM : `#t` (toast), `#undo` (annuler), `#app` (vue courante), `#mini` (minuteur de repos), `#n` (barre d'onglets).
3. `<script>` :
   - **Constantes & données** : `K3` (clé de stockage), `IC` (icônes SVG), `LIB`, `EXM` (métadonnées d'exercices : muscle principal `m1`, secondaires `m2`, équipement `eq`), `EX_GUIDE` (descriptions/étapes), `CAT`, `MUS_GRID`, `ME_MUSCLES` (carte musculaire SVG), roadmaps `RM`/`RH`/`RF`/`RDR`.
   - **État** : objet global `S`, créé par `init()` puis passé par `mig()` (migrations) au chargement. `save()` sérialise `S` dans `localStorage["fontesque-v3"]` (avec reprise de `fontesque-v2`/`v1`). Les photos sont dans IndexedDB (`fontesque-photos`).
   - **Navigation** : variables `tab` (`prog`, `sess`, `oth`, `ana`) et `view` (`run`, `pf`, `pday`, `po`, `exdet`, `exlib`, `bw`, `ph`, `prt`, `set`, `coach`…). `go(tab, view)` change d'écran ; `render()` reconstruit `#app.innerHTML` à partir de la fonction `xxxV()` correspondante, puis superpose popups/sheets/modales.
   - **Rendu** : fonctions `…V()` qui renvoient des chaînes HTML ; les événements sont des `onclick="…"` inline appelant des fonctions globales. Après chaque mutation : modifier `S`, `save()`, `render()`.
   - **Interactions globales** en fin de fichier : swipe-to-delete (`.sw-fg`), import/export JSON (`im`), etc.

### Modèle de données (clés principales de `S`)

- `P` : programmes. Plusieurs programmes peuvent être `Actif` en même temps ; un programme est « lancé » (`lc`, posé par `startProgWorkout`) à sa première séance et n'apparaît dans l'onglet Séances (carrousel `.pgc` avec un point par programme) qu'à partir de là. `lcProgs()` les liste ; `ap` : id du programme lancé affiché (`ap()` renvoie celui-ci ou le premier lancé). Un programme a `days` (jours → `ex` exercices → `sets` {min, max, rpe…}), `wk` (nb de semaines), `org` (`Semaines répétées`, `Progression par bloc`, `Semaines personnalisées`, `Cycle A / B`), `wks` (semaines personnalisées), `single` (séance unique), `st` (`Brouillon`/`Actif`/`Archivé`). Supersets via `e.ss` (id de groupe).
- `cur` : séance en cours (null sinon). `sess` : historique des séances terminées (`fin()` les enregistre).
- `pr` (clé `cycle|exercice|reps`) et `prh` : records et leur historique.
- `bw` : pesées `{d, v}`. `bands` : élastiques `{id, n, c, kg}` (défaut `BAND_DEF`) ; une série d'exercice à élastique (`isBand`) porte `b` : ids séparés par `+` pour combiner plusieurs élastiques (ex. `"b+b"` = 2 bleus, total via `bandKg`), en séance comme dans `sess`. `roads` : roadmaps de progression. `cust` : exercices personnalisés.
- Réglages : `th` (thème), `lang`, `unit` (`kg`/`lb`), `rest` (repos par défaut), `rmax`, `ui` (dernier écran restauré au lancement).

**Toute modification de la forme de `S`** doit être rétrocompatible : ajouter une valeur par défaut dans `init()` et/ou une étape dans `mig()` (ou un `rdMigN` pour les roadmaps, avec un drapeau `S.rdMigN` pour ne l'exécuter qu'une fois). Ne jamais casser les données existantes de l'utilisateur.

### Programmes et semaines

Les helpers `getProgWeekDays(p, w)` (lecture) et `ensureEditableWeekDays(p, w)` (copie avant édition) gèrent les semaines personnalisées et le cycle A/B (`isCyc`, `cycA`, `cycB`, `cycPos`, `cycLbl`). Toujours passer par eux plutôt que d'accéder directement à `p.days`/`p.wks`.

En **Cycle A / B**, `ca` et `cb` valent 1 à 3 chacun et la durée `p.wk` doit toujours être égale à `cycLen(p)` (= `ca + cb`, 6 max). C'est garanti par `savePf()` et par `mig()` (programmes anciens). Le sélecteur de durée est masqué dans ce mode : ne pas réintroduire de valeur par défaut (`wk:12`) qui ne serait pas recalculée.

### i18n

L'UI est écrite en français ; l'anglais est produit à l'affichage par `tr(s)` (et `trDom` sur le DOM) quand `S.lang === "en"`, à partir de :
- `I18N_EN` : dictionnaire phrase FR → EN exacte ;
- `I18N_RX` : regex pour les phrases avec variables ;
- `I18N_FRAG` : remplacements de fragments.

Quand on ajoute ou modifie un texte français visible, ajouter l'entrée correspondante dans `I18N_EN` (ou une regex dans `I18N_RX`).

## Conventions UX

- Confirmations via `ask(msg, cb, {ok})` / `cf(...)`, pas `confirm()`. Notifications via `toast(msg)`. Suppressions réversibles via `undoToast(msg, restore)`.
- Mobile d'abord : cibles tactiles ≥ 40px, respecter `env(safe-area-inset-*)`, bottom sheets (`.sh`) plutôt que pop-ups desktop.
- Accessibilité : `aria-label` sur les boutons-icônes, `role="dialog"`/`aria-modal` sur les modales.

## Git

Branche principale : `main`. Ne committer que sur demande.
