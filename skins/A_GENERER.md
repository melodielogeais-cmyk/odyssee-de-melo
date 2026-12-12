# Skins Side Quest : images à générer

Dépose chaque image dans ce dossier `skins/`, avec **exactement** le nom de fichier indiqué.
Elle apparaît automatiquement dans le dressing (recharge la page).

## Règles pour toutes les images (à coller en début de prompt)

> Full-body photo of the SAME person as the reference image (same face, same hair, same body), standing, facing camera, relaxed natural pose, arms slightly away from the body, whole body visible from head to shoes, centered, **transparent background (PNG)**, soft warm studio light, photorealistic fashion catalog style, vertical format 1:4 (about 220 × 860 px or larger).

- Référence femme : `dressing/model_f.webp` · Référence homme : `dressing/model_m.webp`
- Même cadrage pour toutes : tête en haut, chaussures en bas, rien de coupé.
- Fond **transparent** (sinon détoure-la avant de la déposer).

## Déjà en place (11/12/2026)

`f_base` `m_base` · `f_aventure` `m_aventure` · `f_travailleur` `m_travailleur` · `f_gamer` `m_gamer` · `f_oldmoney` `m_oldmoney`

## Idées pour les prochains skins

| Clé | Skin | Tenue à demander |
|---|---|---|
| `soiree` | Soirée | black outfit, leather jacket, gold chains, boots |
| `sport` | Sportif | running jacket, joggers, trail shoes, cap, smartwatch |
| `fun` | Licorne | pastel rainbow unicorn hood (face visible), pastel hoodie |
| `legende` | Légende dorée | gold satin suit, small gold crown, gold chains |
| `chef` | Chef cuistot | white chef jacket, apron, checked trousers (pour les quêtes Maison) |

## Ajouter d'autres skins plus tard

Dans `index.html`, ligne `const STYLES={…}` : ajoute une entrée `cle:['Nom','Style',prix]`
(prix `null` = exclusif aux paliers), puis dépose `f_cle.png` et `m_cle.png`.
