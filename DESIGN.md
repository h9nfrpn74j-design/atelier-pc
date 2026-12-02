# DESIGN.md · Atelier PC

## 1. Thème visuel & atmosphère
Un atelier d'architecte calme et lisible : panneau de saisie à gauche, planches du dossier à droite, toujours noir sur blanc pour l'impression. Ton rassurant et précis, pour un particulier qui n'est pas du métier. Chaque partie est bien séparée ; rien ne flotte sur les plans.

## 2. Palette (variables CSS)
| Rôle | Clair | Sombre |
|---|---|---|
| Fond de l'appli `--paper` | #EEF0EC | #0F1513 |
| Surface, cartes `--panel` | #FFFFFF | #171F1D |
| Surface douce `--soft` | #F5F7F4 | #1D2725 |
| Texte `--ink` | #18211F | #E4EAE7 |
| Texte secondaire `--muted` | #5A6863 | #9AA8A3 |
| Traits `--line` | #D3D9D5 | #2C3835 |
| Action principale `--accent` | #1E5A56 (vert sapin) | #7FC4BA |
| Fond d'accent `--accent-soft` | #DDEAE7 | #1E3A36 |
| Liseré décoratif `--lis` | #B8322A (rouge brique) | à définir |
| Conforme `--ok` | #2C7A4B | #6CC08C |
| À vérifier `--warn` | #A8701A | #E0AE55 |
| Bloquant `--bad` | #AE3328 | #EE8577 |

Feu : vert #2F9E5B, orange #E0A021, rouge #D2493B, toujours accompagnés d'un texte.

## 3. Typographie
- Interface : Archivo 400/500/600/700.
- Cartouches et cotes : Archivo Narrow.
- Valeurs techniques (échelle, cotes NGF) : IBM Plex Mono.
- Échelle : titre d'étape 21 px · titre de section 14,5 px gras · texte 13 px · aide 12 px · étiquette 11 px en capitales espacées.

## 4. Espacements & grille
- Desktop : panneau gauche 420 px, plans à droite. Mobile (≤ 820 px) : une vue à la fois, barre du bas.
- Base 4 px. Marges de carte 16 px (12 px sur mobile), écart entre cartes 12 px, gouttière mobile 16 px.

## 5. Formes
- Rayons : champs et boutons 8 px · cartes 14 px · feu 12 px · pastilles 999 px.
- Bordures 1 px `--line` ; liseré gauche 4 px `--lis` sur les cartes.
- Ombre unique et légère sur les cartes (0 1px 2px). Pas d'ombre lourde hors fenêtres flottantes.

## 6. Composants
- **Carte de section** : en-tête grisé avec pastille rouge et titre en gras, puis le contenu.
- **Boutons** : principal plein `--accent` ; secondaire contour `--line` ; lien souligné pour les actions mineures.
- **Feu** : compact dans le panneau (verdict, zone, 2 raisons, lien) ; complet dans « Suivi du dossier ».
- **Stepper** : 4 étapes, état ✓, étape courante soulignée de `--lis`.
- **Barre d'outils du plan** : au-dessus de la planche, jamais par-dessus.
- **Message (toast)** : en bas, avec un bouton « Annuler » après toute action automatique.

## 7. Mouvement & interactions
- Transitions courtes (150–200 ms), pas d'animation décorative.
- Toute modification automatique est annulable. Le feu se met à jour en direct.
- Cibles tactiles ≥ 40 px sur mobile.

## 8. Do / Don't
- Do : une section = une carte titrée ; une couleur = un sens (vert action/OK, rouge brique décor, rouge vif bloquant).
- Do : n'utiliser que les variables ci-dessus, pour que le thème sombre suive.
- Don't : coder une couleur en dur dans un composant ; empiler plusieurs encadrés de couleur ; poser des boutons sur la planche.
- Don't : faire apparaître un outil d'écran dans le PDF ou l'impression.

## 9. Prompt résumé pour agent
Interface claire d'atelier d'architecte, Archivo, fond #EEF0EC, cartes blanches à liseré gauche rouge brique #B8322A et en-tête grisé.
Accent vert sapin #1E5A56 pour les actions, feu vert/orange/rouge toujours avec texte.
Parcours en 4 étapes, une carte titrée par section, rien qui flotte sur les plans.
N'utiliser que les variables CSS (--paper, --panel, --soft, --ink, --muted, --line, --accent, --lis) pour rester compatible avec le thème sombre.
Planches toujours noir sur blanc, outils d'écran exclus de l'impression.
