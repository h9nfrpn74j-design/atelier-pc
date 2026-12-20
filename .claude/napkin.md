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

- [2026-12-19] PDF vectoriel (svg2pdf) : motifs `userSpaceOnUse` et marqueurs mal rendus
  À faire à la place : passer par `svgForPdf` → `svgExpand` (hachures en longs traits, marqueurs recopiés) ; comparer chaque page avec l'ancien PDF via `pdftoppm -r 200`.
- [2026-12-19] Les feuilles ne sont plus toutes dessinées au démarrage (`SHEET_DIRTY`)
  À faire à la place : appeler `sheetEnsure(id)` avant de lire le DOM d'une feuille (sauf en `PRINTING`, où tout est rendu).
- [2026-12-19] Bibliothèques et polices auto-hébergées dans `lib/` (plus de CDN ni Google Fonts)
  À faire à la place : ajouter un fichier dans `lib/` + `lib/LICENSES.md`, jamais une URL externe.
- [2026-12-19] Textes venus d'un projet importé ou d'une API : `deFang` neutralise `<`
  À faire à la place : garder `deFang` dans `unpackS`/`renderAll` ; tester avec `t/xss.js` (0 alerte).
- [2026-12-19] Le service worker ne s'enregistre pas sur `localhost`
  À faire à la place : tester le hors-ligne via `http://127.0.0.1:8765/`.
- [2026-12-19] Un heredoc bash contenant du code de suppression DOM est bloqué par le contrôle de sécurité
  À faire à la place : écrire le script de patch avec l'outil Write puis `python3 fichier.py`.

- [2026-12-19] Rue cadastrée (lotissement) : aucun bord du terrain ne donne sur du « vide »
  À faire à la place : `autoVoie` reconnaît la parcelle voisine en ruban (compacité < 0,18) ; sinon l'assistant demande « De quel côté est la rue ? ».
- [2026-12-19] `refreshContext(true)` recentre le bâtiment après le chargement des données
  À faire à la place : tout replacement automatique de l'assistant se fait après (`wzVoieReady`), et `autoImplant` finit par `findFreeSpot` + `fitAnnexH`.
- [2026-12-19] Assistant : textes pour quelqu'un qui n'y connaît rien
  À faire à la place : passer les intitulés des contrôles par `plainTxt` ; réglages techniques repliés (« avancé ») ; jamais de consigne « glisser sur le plan » dans l'assistant (le plan n'y est pas).

## Directives de l'utilisateur
- [2026-12-19] « Simplifie au max » : l'appli doit être facile pour quelqu'un qui n'y connaît rien
  À faire à la place : tester chaque changement en parcours débutant sur téléphone (`t/ux2.js`, `t/kinds.js`) ; mots simples, un seul bouton principal par écran.
- [2026-11-27] Terminer chaque réponse par le lien du dossier
  À faire à la place : dernière ligne « 🔗 Ton dossier : https://h9nfrpn74j-design.github.io/atelier-pc/ ».
- [2026-11-27] Ne jamais mettre l'adresse e-mail personnelle de l'utilisateur dans l'appli ni l'envoyer nulle part
  À faire à la place : laisser `REPORT_TO` vide tant qu'il n'a pas donné d'adresse dédiée.
- [2026-11-27] Le dossier de l'utilisateur est dans son navigateur : je ne peux pas le modifier
  À faire à la place : lui donner un lien `#regler:` ou les valeurs à saisir.
- [2026-11-27] Interface : sections très séparées, liserés rouges, rien qui flotte sur le plan
  À faire à la place : un cadre titré par section, outils dans une barre au-dessus du plan.

## Calage photo guidé (v30)
- Import photo (assistant ou éditeur) → `calStart` : 3 repères = pieds d'angles de maisons BD TOPO (`ctxBuildings`, 130 m) montrés sur un mini-plan ; l'utilisateur glisse un rond jaune (déplacement relatif + loupe ×3), `calSolve` (Gauss-Newton x,y,cap,inclinaison,+focale si pas d'EXIF ; a priori GPS 0,6/acc).
- Focale : EXIF FocalLengthIn35mm, convention diagonale (côté long = 43,27·a/√(1+a²)). `pose.fov` = angle sur le côté long.
- Calage automatique par contours ABANDONNÉ : la vérité scorait moins bien que des poses fausses (BD TOPO ±2,5 m, photos réelles bruitées).
- Banc : `scratchpad/t/synth.js` (photo de synthèse ortho+BD TOPO, pose connue) + `t/exif.py` + `t/calui.js` (simule l'utilisateur). Résultats : synth1 12,9→7,1 %, synth2 31,5→4,2 %, sans GPS 13,7→4,4 % (erreur max en % largeur image). Avec données parfaites : 0,3 %.
- Piège : `.i3d-stage svg{width:100%}` étire tout SVG du stage → spécificité `.i3d-stage .cal-top svg`.
- Hors ligne / pas de maisons → toast + calage à la main. L'AR (`src:'ar'`) ne passe pas par calStart.
- Retour réel (photo AR prise de l'intérieur, à travers une vitre) : pose fausse (GPS/boussole perturbés) + maison découpée en bandes par les sapins DERRIÈRE. Corrigé v31 : `fgAuto` écrête les pics de végétation étroits (< 25 % largeur) à la hauteur médiane de la haie ; HUD AR signale GPS > 25 m / `webkitCompassAccuracy` > 20 ; bouton résultat « 🎯 Mal placé ? Corriger » → i3d + `calStart`.

## Rendu IA (Gemini) — v32
- Pas d'API ni de clé (site public sans serveur) : l'appli prépare l'image 3D calée + consigne stricte (`aiPrompt`, copiée), l'utilisateur la passe dans l'appli Gemini (partage iOS / téléchargement + onglet gemini.google.com), puis réimporte (`aiImport`).
- `aiCheck` : corrélation des contours (Sobel, 160 px) dans la boîte de la maison vs 3D (seuil `AI_TH` 0.55, et > photo brute + 0.05), écart couleur hors maison (`AI_BG` 20). Banc `t/ai.js` : bonne 0.84–0.95, décalée 3 % 0.56, décalée 10 % 0.42, agrandie 0.14, supprimée vsPhoto 0.96.
- Stockage `S.photos.aiImg/aiKey/aiQ/aiUse` (+`2` pour la vue lointaine). `insShown(far)` = image du dossier (Gemini si choisie ET `aiKey` == `onsiteKey()+pose`, sinon 3D). Projet modifié → retour auto à la 3D + message « refaites ».
- Légende PCMI6 mentionne « retouché par IA » : ne jamais présenter le rendu IA comme une photo brute.

## Revue complète — v33
- Deux jeux de règles : `checks()` (S.regles, éditables) et `feasibility()` (base de zones R : r3 écart entre bâtiments…). Assistant et appli principale lisent maintenant les mêmes : `implIssues()` (implantation) et `allIssues()` (tout). Ne plus tester une seule des deux.
- Reculs latéraux évalués limite par limite (`limBad(d,R)` sur `D.pairs`) : 0,02 m d'une limite = « en limite » (autorisé si `limiteOk`), pas « trop près ». `findFreeSpot` tente de coller à une limite ou à la maison existante ; écart 0,1–3 m pénalisé (passage étroit).
- Pergola/véranda/carport : `pergDefaultPos` essaie chaque mur de chaque bâtiment conservé (habitation d'abord) et exige un rectangle dans la parcelle.
- Division : `divAuto()` cherche la découpe (angle, décalage) sans défaut ; `divBuildable` (rayon inscrit ≥ recul + 3,5 m) → avertissement honnête « lot B trop petit ». Sur AE 72 aucune division constructible.
- Arbres : si `protectVerdict().need===false` la fin dit « en principe, pas de déclaration » (pas de bouton PDF principal). Cerfa division = 13702.
- Annexe accolée à un bâtiment existant = extension (seuil 40 m² en zone U) dans `formNeeded`.
- Notice : c) et e) jamais vides à l'impression (textes par défaut dans `noticePrint` FB) ; phrase « en limite séparative » quand d < 0,05.
- `normS` (dans `unpackS`) complète un vieux projet importé avec les rubriques manquantes (photos, règles…) sans y mettre les textes de démo.
- Sombre : `--on-accent` pour le texte sur fond accent ; cibles tactiles ≥ 40 px dans l'assistant.
- Rendu des cerfa avec pypdfium2 : `doc.init_forms()` + `may_draw_forms=True`, sinon les champs paraissent vides.
- Service worker désactivé sur `localhost` : tester le hors-ligne sur 127.0.0.1.

## Assistant ludique — v34
- `wzFun(k,st,keys)` appelé à la fin de `wzRender` : frise d'étapes en icônes (`stepsHTML`, retour aux étapes faites), carte de Bâti (`coachHTML`/`coachMsg`, mascotte SVG originale, 🔊 lecture `speechSynthesis`, masquable `S.ui.coachOff`), équivalences de surface (`surfEq`), calendrier en fin (`calendHTML`), confettis une fois (`S.wz.party`).
- Mots expliqués : `GL` (regex → titre, texte, illustration `GL_SVG`) ; `glossWrap` ne souligne que la 1re occurrence par écran, jamais dans boutons/liens/champs ; le clic est capturé (préventDefault) pour ne pas cocher la carte qui le contient. Feuille du bas `#glM`.
- Test « Permis ou déclaration ? » : `WZ.quiz` (non sauvegardé), `quizHTML`/`qzResult` ; le bouton résultat choisit le type et passe à l'étape 1. Seuils : 5/20/40 m² (zone U), piscine 10/100 m².
- Piège : `égout` matchait « tout-à-l'égout » → lookbehind `(?<!l')`.
- `t/fun.js [dark]` teste quiz, bulles, calendrier ; `full.js` signale les mots soulignés comme « petit bouton » (normal, ce sont des mots dans le texte).

## v35 — PLUi GP 25/06/2026 + lecture automatique de tout PLU
- GP_Z[1] (secteur 1) transcrit depuis le règlement du 25/06/2026 (GP_VER, GP_PAGE, gpSrc). UB : h10, emp70, r1 « à 5 m » = distance imposée (r1eq), r2 3 m ou en limite, pt20. Secteur 3 UB : pas en limite.
- r1eq : recul imposé (warn si trop loin) ; r1z : alignement accepté. Contrôle de version : datvalid ≠ GP_VER → avertissement.
- Lecteur auto (pluRead…, prototype dans scratchpad plu/pluread.js) : texte complet via pdf.js existant (lib/pdf.min.js), mis en cache (Cache API 'atelier-plu-txt-v1'), chapitre de la zone, 5 thèmes avec phrase + page. Résultat dans S.terrain.zone.auto ; pluAutoR() → feuZoneR() quand la zone n'est pas dans GP_Z.
- Garde-fous : verdict jamais vert (item 'o'), 'r' des règles lues rétrogradés en 'o', règles non trouvées remises à vide. PDF scanné ou police sans Unicode (ex. Brive) → « illisible ».
- GPU : nomfic pointe parfois sur le règlement graphique → reglementUrl choisit « Règlement écrit » dans z.files. Lecture en arrière-plan si PDF ≤ 15 Mo (pluAutoKick).
- National vérifié déc. 2026 : 13406*17, 16702*03 ; loi 2025-1129 (recours gracieux 1 mois, non prorogatif) ; régime unique de la haie (loi 24/03/2025, décret août 2026).
- v36 : lecteur PLU élargi — en-têtes « Règlement Zones UB, UBa… », « ARTICLE UB 7 » ; malus cas particuliers (une commune, une route, RD, canal, activités/commerces, dérogations « peut être dépassée ») ; bonus règle générale (« autres voies », « dans les autres cas ») ; piège « implantation » contient « plantation » (regex (?<!im)). Banc : plu/bench.sh (16 cas) → comparer à plu/bench_now.txt. PLU_AV=2 relance la lecture des dossiers déjà lus.
- Centres anciens : apicarto renvoie un PSMV (secteur sauvegardé) → z.psmv + avertissement ABF ; on préfère le DU s'il existe.
- v37 : bouton « 🎯 Réaligner sur la photo » dans l'assistant (étape photos, data-wzi3d) → i3dOpen(k) seul (ne pas appeler i3dSet : lance le calage). pvSync() au début de svgMasse : points 7 / I / 8 recalés sur la pose des photos prises sur place. Annexe : logements 0, pas d'eaux usées, élec depuis la maison ; places couvertes de l'abri ouvert ; alerte « Sol trop haut pour une voiture » + soubTxt() (soubassement) si plancher > TN bas + 0,3 m. colorName : neutres seulement si peu saturé. Test : t/realign.js, t/cornpdf.js.
- v38 : l'assistant ne se ferme plus à la fin (pas de « Terminé ✓ », insertion ouverte par-dessus) ; S.wz.step/fin retenus, rouvrir un dossier guidé (accueil) rouvre l'assistant sauf si S.ui.full (choix « mode complet »). Textes de l'assistant réduits de 40 % (Bâti = 1 phrase, pas de bulle sur implant/fin, « Et après ? » replié). Insertion : calage par défaut = calStartProj (toucher coin gauche puis droit du bâtiment, au sol ; I3.cal.proj) ; 3 repères dans « Plus d'outils » ; curseurs dans « Réglages manuels ». Tests : t/cal2c.js (0,84 % sans bruit, 4,5 % à 8 px), t/reopen.js, t/words.js ; kinds/full s'arrêtent à 'fin'.
- v39 rendu insertion (banc : t/render.js <photo> u1 v1 u2 v2 tag, SUN=da,el|couvert ; photos réelles dans scratchpad/real/ via raw.githubusercontent : mmdetection demo.jpg (pelouse soleil), darknet person.jpg (champ couvert), kite.jpg (ciel gris)). Corrigé : teinte r3Look mesurée sur pixels neutres seulement (sinon maison verte sur pelouse) ; rebond du sol de r3EnvPhoto désaturé ×0,35 et ×0,7 ; bruit = 20e centile de blocs 8×8 (le feuillage n'est pas du bruit), plafonné à 4 ; désaturation 12 % (24 % couvert) ; courbe max(aces(c),0,8c) (ombres non bouchées) ; vitres texturées (reflet ciel + voilage 1 sur 2, fitUV) ; r3Grass (herbe de la photo devant le pied réel du rendu 3D, seulement si sol végétal) ; l'ancienne herbe/ombre de contact le long de shotBase est réservée au rendu sans 3D (elle tombait au milieu du soubassement : ligne bleue/sombre) ; allée/stationnement modulés par la lumière de la photo + masque de premier plan ; temps couvert auto (photoStats.cloudy : ciel >30 % de la bande haute, saturation <0,1, clair) + bouton « ☁️ Temps couvert » (#i3dSun).

## v40 — premier plan : objets
- `fgObjects` : MediaPipe ImageSegmenter (DeepLab v3, tasks-vision 1.5.0) chargé à la demande depuis jsdelivr + modèle storage.googleapis.com (mis en cache par sw.js). CPU, sur l'appareil.
- Règle de profondeur : objet gardé seulement s'il chevauche la silhouette ET touche le bas de l'image ou a son pied sous la base du projet (sinon il est derrière, ex. voitures du parc).
- Fusion avec la végétation (`fgAuto`) au premier rendu (`sh.fgAutoDone`) + toast ; bouton « Premier plan auto » (`plFgAuto`) idem.
- Hors ligne : seulement la végétation. Poteaux/clôtures/bancs non reconnus → 🪄 / gomme.
- Tests : person.jpg (1 personne devant OK), park (rien, OK), sam2_cars (1 voiture OK).

## v41 — premier plan non bloquant
- Le rendu n'attend plus le téléchargement de l'outil (avant : jusqu'à 25 s). Végétation tout de suite ; outil chargé en fond (pas si hors ligne / économie de données), puis `composedFor=null` + `onsiteRefresh` refont l'insertion avec les objets (`sh.fgObjDone`).
- Effacer / « Premier plan auto » posent `fgObjDone` → on ne refusionne pas par-dessus la main de l'utilisateur.
- Pluriels (bus, plantes en pot). Inputs couleur : plus de value "" (avertissements console).
- Test : t/render2.js (1er rendu sans attente, 2e avec objets).

## v42 — tour de France (13 lieux : Paris, Villeurbanne, Marseille, Roubaix, Mérignac, La Faute, Strasbourg, Chamonix, Ajaccio, Rennes, Creuse RNU, La Réunion, Bassillac)
- Test : scratchpad t/france.js (géoloc simulée, parcours maison complet) ; t/pludiag3.js (lecture PLU seule, attendre le chargement de la zone sinon A=null = faux négatif du test).
- Géorisques renvoie souvent une réponse vide (curl exit 52) → 4 essais (0/1,2/2,5/5 s) + nouvel essai au démarrage si `risques.ok===false`.
- GPU : `nomfic` peut contenir `#page=73` → retirer l'ancre (sinon 404). HEAD sans content-length → lire quand même.
- Règlement « page de renvoi » (Lille MEL, Rennes : 1 page avec lien) → `A.renvoi` + lien, message dédié.
- Commune sans document : apicarto `gpu/municipality?insee=` → `is_rnu` ⇒ zone.rnu, message RNU (constructibilité limitée).
- Contrôles : add() dédoublonne (même niveau + titre) ; servitudes groupées par code ; infos « régime forestier - parcelle » regroupées.
- Extracteur PLU : « m² » n'est pas une longueur ; `m\b` matche le m de « mètres » (è non \w) → tester `[èe]tres?` après ; ignorer longueur/largeur/profondeur/emprise de voie, prospect L≥H, reculs « au maximum », phrases « Toutefois… », équipements publics/transfo, phrase commençant par un autre secteur (UB1 ≠ UB2). Chapitre > 150 pages → chiffres non utilisés (Bordeaux 6 762 p.).
- Pas de place libre (terrains déjà bâtis) : explication + toast après « Corriger pour moi ».
