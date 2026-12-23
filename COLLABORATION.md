# COLLABORATION

Journal de tout ce qui est fait sur le projet, en particulier les décisions techniques. Il sert à ne jamais se
poser deux fois la même question : le lire avant de commencer une session, ajouter une entrée à la fin.
La plus récente en haut. Une décision qui s'écarte d'un défaut de STACK.md (§5) est obligatoirement notée ici.

Format d'une entrée :

```
## AAAA-MM-JJ — sujet (qui)

- Fait : ce qui a changé, du point de vue de l'utilisateur puis des données (tables, routes, tâches).
- Décision : ce qui a été choisi — pourquoi — ce qui a été écarté.
- Question ouverte : ce qui reste à trancher, et par qui.
- À suivre : → TODO.md
```

<!-- entrées -->

## 2026-12-23 — Finir au stylo, trois transparences, demi-tours souples (Claude)

- Décision : quand le pinceau passe sous 1,5 % de la largeur environ, le calcul continue sur la photo deux fois plus
  fine et à peine simplifiée. Avant, les petits reflets étaient effacés avant de peindre. Le dernier trait fait 0,45 %
  du petit côté (environ 3 px sur l'image affichée), sans texture de brosse.
- Décision : une touche doit changer nettement la couleur sur les deux tiers de sa surface, et plus encore si elle est
  petite. Touches ternes sur quatre photos à 80 touches : 14 avant, 0 après, pour une fidélité équivalente.
- Décision : trois dosages fixes (opaque, 65 %, 35 %), les petits pinceaux toujours opaques, et un malus pour la
  transparence. Le curseur « Transparence » devient une case à cocher.
- Demi-tours : premier passage d'au moins 1,5 largeur de pinceau, suivants d'au moins 0,9 ; virages et bouts arrondis.
  Les zigzags trop courts, en chapelet de perles, sont écartés.

## 2026-12-23 — Allers-retours du pinceau, une touche = un vrai changement (Claude)

- Bug : à 500 touches, 134 touches sur 473 (café) changeaient moins de 30 pixels sur 240 000. Une touche est maintenant
  refusée si plus de la moitié de sa surface ne change pas de couleur. Mesuré ensuite : aucune sous ce seuil.
- Décision : plus de masses de forme libre ni de fusion (remplace l'entrée ci-dessous). Une touche est un chemin suivi
  par un pinceau de largeur constante ; une zone se couvre en allers-retours, demi-tour permis après un passage d'au
  moins 2,2 largeurs de pinceau.
- Décision : la largeur du pinceau ne remonte jamais d'une touche à la suivante, dans le fond comme dans le sujet.
- Décision : chaque touche est choisie comme si c'était la dernière, sur la toile telle qu'elle est. L'ordre de
  recherche est l'ordre de peinture ; un grand aplat traverse les détails, repris ensuite.
- Les touches que le fond n'utilise pas reviennent au sujet.

## 2026-12-23 — Masses de forme libre, fusion, erreur en 3 et 4 couleurs (Claude)

- Fait : jusqu'à 500 touches, répartition fond / sujet chiffrée, hachures du sens de la brosse, case « Réduire à
  4 couleurs » pour comparer photo et peinture.
- Décision : les masses remplacent les taches rondes. Pour chaque couleur et transparence, on calcule la carte de ce
  qu'on gagnerait à en mettre partout ; ses îlots deviennent des masses. Les traits ne servent plus qu'aux détails.
- Décision : deux touches voisines de même couleur et de transparence proche fusionnent, si rien n'est peint entre les
  deux. Les places libérées servent à d'autres touches.
- Décision : l'erreur compte aussi l'écart entre photo et peinture réduites à 3 puis 4 couleurs (LAMBDA = 0,45).
  Mesuré à 80 touches, part de pixels identiques en 4 couleurs, sans puis avec : pagode 83 → 87 %, café 89 → 91 %,
  chat 68 → 75 %, lac 85 → 90 %.

## 2026-12-23 — Aplats transparents, fond peint sous le sujet (Claude)

- Fait : en plus des traits, des aplats (taches rondes à 8 points, trois transparences). Deux réglages : part d'aplats
  et transparence. 8 couleurs par défaut au lieu de 10.
- Décision : sous le sujet, l'erreur du fond compte pour zéro, et une forme tourmentée est pénalisée. Le fond reste
  donc simple et passe sous le sujet. De même, les masses du sujet ignorent les détails posés ensuite.
- Décision : l'écart de clarté ajouté autour du sujet est réduit, il dessinait un halo.
- À savoir : le moteur s'arrête quand plus aucune touche n'améliore l'image ; le total peut être sous le maximum choisi.

## 2026-12-23 — Premier prototype : calico.html (Claude)

- Fait : une page unique qui transforme une photo en suite de coups de pinceau (peinture ou croquis), à suivre trait
  par trait, en traits unis ou avec relief. Aucune table, aucune route : la photo reste dans le navigateur.
- Décision : un seul fichier HTML autonome, hors des règles de STACK.md (JS et CSS dans la page, plus de 400 lignes),
  à la demande de l'auteur du projet, pour juger l'algorithme avant toute architecture.
- Décision : le trait remplace le polygone. Chaque trait est cherché au hasard puis amélioré par petites mutations ;
  on garde celui qui enlève le plus d'erreur, pondérée par l'importance du sujet. Pas de descente de gradient ni d'IA.
- Photos d'exemple : café et chat en CC0, pagode en CC BY 2.0 (crédit affiché). Police Bricolage Grotesque, OFL.
- Question ouverte : le rendu est-il recopiable par un débutant ? À essayer avec de vrais pinceaux.

