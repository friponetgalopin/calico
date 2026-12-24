# Prompt : Calico

Fais-moi une appli qui part d'une photo et donne à un débutant une suite de gestes à recopier pour en faire un bon
croquis, et surtout une peinture d'esprit impressionniste. Le gros du travail est dans l'algorithme.

## Ce que je cherche

- Le principe : ce qui compte, ce sont les zones et les aplats, pas les contours.
- Ma référence : @lucas.f.johnson sur Instagram. En cinq ou six traits, trois pinceaux et une minute, il a une oie qui
  ressemble vraiment à une oie.
- Ce que je veux éviter : la peinture à numéros qu'on achète chez Cultura. Je vise l'entre-deux, pas la maîtrise.
- Le sujet doit être beau et reconnaissable avec peu de gestes. Mes trois tests : les pommes (50 touches au plus), le
  renard, les baskets (blanches, trois bandes noires, dans l'herbe).
- Une bonne peinture garde le détail quand on réduit ses couleurs : la photo et la peinture ramenées à 3 ou 4 couleurs
  doivent rester proches. Ça compte dans l'erreur à minimiser.
- Changer de couleur prend bien plus de temps que faire des traits, quelle que soit leur taille. Le nombre de couleurs
  est donc le vrai réglage ; le nombre de traits compte de moins en moins.

## La méthode

1. **Des polygones, sans penser au pinceau.** Réduis la photo à K couleurs et découpe-la en zones polygonales simples.
   L'exactitude de la forme n'est pas importante. Une petite zone qui tranche fort (une bande noire sur une basket
   blanche) passe avant une grande nuance que personne ne voit (vert clair sur vert foncé).
   Choisis les K couleurs en OKLab et évite celles qui se ressemblent : un rose sombre vaut mieux qu'un deuxième marron
   presque noir.
2. **Une suite de couleurs.** D'abord une couleur de fond sur toute la toile, puis les autres, dans l'ordre qui réduit
   l'erreur le plus vite. Chaque couleur ne sert qu'une fois. Une couche peut passer sous ce qui sera peint plus tard :
   le ciel et l'herbe se peignent sans laisser la place de l'oie. Une couleur peut très bien n'avoir que des traits
   très fins.
3. **Des gestes.** Convertis chaque zone en quelque chose qui ressemble vaguement à un trait ou à un zigzag, avec une
   direction. Le trait redéfinit le contour de la zone, quitte à le rendre approximatif : on doit voir un coup de
   pinceau, pas un ovale rempli d'un motif.

## Les gestes

- Une zone se remplit en allers-retours, avec des demi-tours arrondis. Pas de ronds, pas d'angles droits.
- Les touches d'une même couleur se suivent, et se rejoignent quand c'est possible.
- La forme est libre et l'épaisseur peut varier, comme un pinceau pris de côté.
- L'épaisseur dépend de la zone. Ne force pas le pinceau à rétrécir au fil des touches.
- Pas de touche qui ne change rien, comme du bleu sur du bleu. À la fin, retire les traits que les suivants recouvrent,
  et réunis en un seul geste les traits proches de même couleur.
- Pas de petits traits qui corrigent le bord d'un gros, ni plusieurs traits de même taille au même endroit.
- Si tu utilises la transparence : trois niveaux fixes, pas plus.

## L'interface

- Un seul fichier HTML, sans tenir compte de l'architecture du dépôt.
- Ça doit marcher tout de suite : un mode croquis, un mode peinture, peu de réglages. Quelques curseurs pour tester, d'accord.
- Une bascule entre les aplats unis, plus faciles à copier, et une simulation du pinceau avec du relief, pour voir ce
  que ça donnera une fois fini.
- Les curseurs du nombre de couleurs et du détail vont très loin, dans les deux sens.
- L'utilisateur peut choisir où est le sujet.
- On suit la peinture geste par geste. Garde les hachures qui montrent le sens, le contour, le point de départ et la
  flèche : c'est parfait tel quel.
- Si le nombre de touches reste un réglage : jusqu'à 500, avec une répartition claire entre fond et sujet, même 2 et 498.

## Ta façon de travailler

- Juge à l'œil, comme un bon peintre. Aide-toi de peintures impressionnistes ou très simples.
- Montre-moi des résultats : pommes, renard et baskets, avec plusieurs nombres de couleurs, et les étapes.

## Déjà essayé, à ne pas refaire

- Faire comme si chaque touche était la dernière.
- Forcer le pinceau à rétrécir jusqu'au stylo.
- Flouter la photo et pénaliser les touches voisines de même taille : tout était moins bien qu'avant.
- Chercher les touches une par une, ou couleur par couleur, par descente de gradient : moins bon que les polygones.
