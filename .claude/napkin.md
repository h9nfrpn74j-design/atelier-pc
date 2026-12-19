# Napkin

## Règles de curation
- Max 10 entrées par catégorie ; on supprime les moins prioritaires.
- Chaque entrée a une action « À faire à la place ».
- Uniquement du réutilisable, pas d'historique.
- Fichier public (GitHub Pages sert les dossiers en « . » à cause de .nojekyll) : aucune donnée personnelle.

## Exécution & validation (priorité max)
- [2026-11-27] Un patch Python qui ne trouve pas sa chaîne casse silencieusement l'appli
  À faire à la place : remplacer avec `assert s.count(a)==1`, puis extraire le dernier `<script>` et lancer `node --check`.
- [2026-11-27] Les tests Playwright écrivent leurs captures dans le dossier courant, donc dans le dépôt
  À faire à la place : lancer les tests depuis le dossier de scratch et vérifier `git status --short` avant chaque commit.
- [2026-11-27] Le navigateur de test n'a pas accès à l'IGN, au cadastre ni au Géoportail
  À faire à la place : simuler `S.terrain` dans les tests, et valider sur de vraies adresses dans le navigateur intégré avec `?essai`.
- [2026-11-27] `plOpen()` renvoie une promesse : `page.evaluate` attend et bloque
  À faire à la place : `void plOpen(...)` dans les tests.
- [2026-11-27] L'outil de lecture d'image garde en cache un fichier relu sous le même nom
  À faire à la place : copier la capture sous un nouveau nom avant de la relire.
- [2026-11-27] Un élément `position:absolute` sans ancêtre positionné fait défiler toute la page (bande grise)
  À faire à la place : donner `position:relative` au conteneur (aside, cartes) et vérifier `scrollHeight <= innerHeight`.
- [2026-11-27] Une couleur codée en dur dans un nouveau CSS casse le thème sombre
  À faire à la place : n'utiliser que les variables `--panel`, `--soft`, `--line`, `--ink`, `--accent`, `--lis`.

## Shell & commandes
- [2026-11-27] `curl` vers github.io est bloqué depuis le conteneur
  À faire à la place : vérifier la mise en ligne dans le navigateur intégré, pas avec curl.
- [2026-11-27] `sleep` long au premier plan refusé
  À faire à la place : boucle `until` en arrière-plan, ou vérifier plus tard.
- [2026-11-27] Publication
  À faire à la place : incrémenter le cache de `sw.js`, puis `git push origin main` et `git push origin main:gh-pages`.

## Garde-fous métier / domaine
- [2026-11-27] Une correction automatique qui écrase le projet de l'utilisateur est inacceptable
  À faire à la place : `bakTake()` avant toute modification automatique, et un bouton « Annuler » dans le message.
- [2026-11-27] Règles PLU transcrites à la main = risque d'erreur
  À faire à la place : citer l'article et la source dans chaque ligne du feu ; orange (jamais vert) quand la règle n'est pas transcrite.
- [2026-11-27] Ne jamais présenter un feu vert comme une autorisation
  À faire à la place : rappeler le certificat d'urbanisme opérationnel.

- [2026-12-19] Géorisques ne dit pas « moyen / fort » pour les argiles mais « modéré / important »
  À faire à la place : tester les libellés réels de l'API (essai sur Bassillac AE 72) avant d'écrire une regex de niveau.
- [2026-12-19] Le choix PC / DP ne doit pas dépendre du seul mode Guidé
  À faire à la place : appeler `autoForm()` (ou `autoFormSoon()`) partout où la surface change : modèles, dimensions, nature.

- [2026-12-19] Visée en réalité augmentée (`arOpen`) : la vue en direct et l'insertion doivent coïncider
  À faire à la place : même modèle de caméra que `shotView` (focale sur le grand côté, vidéo en `cover`, roulis = rotation de l'image autour du centre) ; vérifier en superposant capture en direct et insertion (banc Playwright, fausse caméra .y4m, `window.oriHandle=()=>{}` puis `ORI` réglé à la main).
- [2026-12-19] Chromium récent expose `DeviceOrientationEvent.requestPermission` et peut refuser
  À faire à la place : poser les écouteurs d'orientation avant de demander l'autorisation (sinon plus aucun capteur).
- [2026-12-19] Soleil bas (hiver) ou photo au ciel brûlé : façades blanches dans l'insertion
  À faire à la place : normaliser le soleil sur la façade qui lui fait face, exposition automatique sur les hautes lumières, cible plafonnée et épaule douce dans `r3Match`.
- [2026-12-19] En thème sombre, `--ink` est clair : jamais `color:#fff` sur `background:var(--ink)`
  À faire à la place : `color:var(--panel)` ; fonds « ok » en `color-mix(... var(--panel))`.

## Directives de l'utilisateur
- [2026-11-27] Terminer chaque réponse par le lien du dossier
  À faire à la place : dernière ligne « 🔗 Ton dossier : https://h9nfrpn74j-design.github.io/atelier-pc/ ».
- [2026-11-27] Ne jamais mettre l'adresse e-mail personnelle de l'utilisateur dans l'appli ni l'envoyer nulle part
  À faire à la place : laisser `REPORT_TO` vide tant qu'il n'a pas donné d'adresse dédiée.
- [2026-11-27] Le dossier de l'utilisateur est dans son navigateur : je ne peux pas le modifier
  À faire à la place : lui donner un lien `#regler:` ou les valeurs à saisir.
- [2026-11-27] Interface : sections très séparées, liserés rouges, rien qui flotte sur le plan
  À faire à la place : un cadre titré par section, outils dans une barre au-dessus du plan.
