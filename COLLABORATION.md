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

## 2026-12-24 — Relire le tableau fini, et une palette plus variée (Claude)

- Retour d'usage : des traits sont recouverts en entier par les suivants, des traits voisins devraient n'en faire qu'un,
  et la palette contient deux marrons presque noirs là où un rose sombre aurait mieux servi.
- Décision : une fois tout posé, on relit le tableau en comptant, point par point, ce qui se voit encore. Un trait dont le
  retrait ne change presque rien s'en va. Deux traits proches de même couleur sont refaits en un seul si l'image y perd
  peu, et jamais plus du quart de ce que ces deux traits apportaient. Une couleur sans trait sort de la palette.
- Décision : on compte ce qu'un trait apporte, presque sans déduire ses débordements. Sinon une patte du renard sautait.
- Palette : elle était déjà en OKLab. Désormais, on part de 32 à 160 nuances et on marie les deux plus proches jusqu'au
  nombre voulu. La surface compte peu, la teinte beaucoup, et les écarts entre presque-noirs sont réduits (courbe « toe »
  d'Ottosson).
- Écarté : resserrer la palette une seconde fois pendant le découpage, sans aucun effet sur neuf images.
- Mesuré sur pommes, renard, baskets, trois à la fois. Détail 50 : 30 à 50 traits à 4 couleurs, 40 à 56 à 8 (77 à 113
  avant), 57 à 72 à 16. Curseurs au maximum : 591 à 1207 traits au lieu de 1812 à 2942.
- Vérifié ensuite sur la photo du retour (chat tigré, gilet rose), 12 couleurs : trois marrons sombres deviennent deux,
  un rose sombre et un bleu franc apparaissent.
- Prix à payer : 5 à 12 s de calcul au détail 50 (3 à 7 avant), 52 à 62 s au maximum (32 à 36 avant).

## 2026-12-23 — Peinture : c'est le trait qui fait la forme (Claude)

- Retour d'usage : les zones ressemblaient à « des ovales avec des motifs dedans ».
- Décision : le trait n'est plus découpé au bord de son polygone (remplace cette règle de l'entrée suivante). Le
  polygone est une cible. Pour chaque zone, plusieurs gestes sont essayés (un trait appuyé, des zigzags de plusieurs
  largeurs), et on garde celui qui rapproche le plus de la photo. Mordre sur une zone finie coûte cher ; déborder là où
  une couleur passera ensuite ne coûte presque rien.
- Décision : les couleurs du fond passent avant celles du sujet, sinon la neige mangeait la tête du renard.
- Décision : si aucun geste ne convient à une zone, elle est coupée en deux, trois fois au plus. Sans cela, la basket
  avant n'était pas peinte à 4 couleurs. En coupant plus souvent, les pommes montaient à 170 traits.
- Curseurs : couleurs de 2 à 64, détail de 3 à 3000, par crans de plus en plus espacés. Au-delà de 13 couleurs, l'ordre
  n'est plus le meilleur de tous : à chaque fois, la couleur qui réduit le plus l'erreur.
- Mesuré sur pommes, renard, baskets, trois à la fois. Détail 50 : 40 à 55 traits à 4 couleurs, 77 à 113 à 8, 93 à 135
  à 16, en 3 à 7 s. Détail 5 et 8 couleurs : 18 à 29 traits. Curseurs au maximum : 1800 à 2900 traits, 32 à 36 s.
- Prix à payer : plus de traits qu'avant (43 à 47 à 8 couleurs), et des formes moins exactes avec peu de couleurs.

## 2026-12-23 — Peinture : des zones de couleur d'abord, le geste ensuite (Claude)

- Décision : la peinture est réécrite selon l'idée de l'utilisateur. Photo → K couleurs en polygones → ordre des
  couleurs → un zigzag par zone. Le croquis garde l'ancien calcul, au pixel près. PROMPT.md rassemble toutes les demandes.
- Ordre des couleurs : toutes les suites possibles sont comparées, on garde celle dont l'erreur baisse le plus vite.
  Chaque couleur ne sert qu'une fois. Une couche déborde sous les suivantes, jamais sur une zone finie.
- Une petite zone est absorbée par sa voisine, sauf si elle tranche fort : les bandes noires des baskets restent.
- Le trait s'arrête au bord de son polygone. Sans cette règle, les bouts de pinceau mangeaient les formes.
- Interface, en peinture : « Nombre de couleurs » (3 à 16, 8 par défaut) et « Détail » remplacent le nombre de touches,
  la répartition fond et sujet, la transparence et « Autre version ». Tout cela reste en croquis.
- Mesuré, réglage « Détail » par défaut, sur pommes, renard et baskets : 22 à 28 traits à 4 couleurs, 43 à 47 à 8,
  54 à 75 à 16. Calcul de 4 à 8 s, trois à la fois.
- Remplace « Formes plus libres… » (refusée : tout était mieux avant) et un essai intermédiaire de touches ajustées
  ensemble (commit précédent). Essayés aussi : une couleur à la fois par descente de gradient, et une erreur plus forte
  que le carré, qui abîmait les contours. L'erreur était déjà au carré ; c'est la petite surface des bandes qui les perdait.

## 2026-12-23 — Formes plus libres, moins de petites touches de correction (Claude)

- Retour d'usage : trop de traits courts qui corrigent le bord d'une grosse touche, plusieurs traits pour une seule forme.
- Décision : une forme n'a pas à être exacte. Un bord déplacé de 0,8 à 2,5 % du petit côté (selon la taille du sujet)
  ne compte plus comme une erreur. Un détail absent, lui, compte toujours.
- Décision : repasser au même endroit avec une largeur voisine rapporte 60 % de moins ; une touche longue rapporte plus
  qu'une courte ; une touche qui rattrape trop peu n'est pas posée. Calico s'arrête donc plus souvent avant le nombre
  demandé, et le dit (« 237 touches suffisent »).
- Décision : la photo est floutée avant de peindre, fort dans le fond, un peu dans le sujet. Restent nets les points
  touchés et ce qui tranche franchement sur le fond.
- Corrigé : l'écart de clarté autour du sujet s'appliquait à tout le fond, qui était peint puis repeint.
- Mesuré sur 20 photos (150 touches, 16 couleurs) : 149 → 128 touches, 26 → 14 % de touches courtes, 64 → 56 % de
  touches posées contre une autre de largeur voisine. Mieux : oie, ours, avion, pommes. Moins bien : éléphant, museau
  du renard, surfeur. Girafes toujours ratées. Calcul plus long, environ 12 s au lieu de 8 (quatre calculs à la fois).

## 2026-12-23 — Peindre comme un peintre : couvrir, puis affiner vite (Claude)

- Méthode : le calcul est jugé à l'œil sur des peintures, plus seulement sur des chiffres. « Impression, soleil levant »
  et « Les Dindons » de Monet, et une oie de référence en 26 touches connues.
- Décision : abandon de « chaque touche comme si c'était la dernière » (remplace l'entrée des allers-retours). D'abord
  une ébauche qui couvre la toile, puis les grandes masses du sujet, puis fond et sujet ensemble, le fond finissant avant.
- Décision : largeur du pinceau de 17 % à 4,5 % du petit côté sur les dix premières touches, puis jusqu'à 0,45 %.
- Décision : une touche suit la courbe de la forme et revient parallèlement à elle-même. Plus le pinceau est fin, moins
  il y a de passages ; un seul à la fin. Virages limités : ni spirale, ni tremblement.
- Décision : la direction vient des bords nets et de l'allure générale, pas des textures (gravier, herbe).
- Décision : deux couleurs de la palette sont réservées aux accents (le soleil rouge dans la brume). 12 couleurs par
  défaut au lieu de 8.
- Décision : relecture en cours de calcul : une touche enterrée ou nuisible est retirée et sa place réutilisée.
- Le réglage « Façon de peindre » disparaît : il n'avait plus d'effet.
- Mesuré à 80 touches sur quatre photos : aucune touche invisible, terne ou plus large que la précédente. Part identique
  en 4 couleurs, version précédente puis celle-ci : pagode 77 → 75 %, café 84 → 82 %, chat 66 → 57 %, lac 82 → 81 %.
  Accepté : les gestes sont plus justes à l'œil.
- Temps, seul sur la machine de test : 3 à 4 s à 80 touches, 10 à 20 s à 500.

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

