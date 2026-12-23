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

## 2026-12-23 — Premier prototype : calico.html (Claude)

- Fait : une page unique qui transforme une photo en suite de coups de pinceau (peinture ou croquis), à suivre trait
  par trait, en traits unis ou avec relief. Aucune table, aucune route : la photo reste dans le navigateur.
- Décision : un seul fichier HTML autonome, hors des règles de STACK.md (JS et CSS dans la page, plus de 400 lignes),
  à la demande de l'auteur du projet, pour juger l'algorithme avant toute architecture.
- Décision : le trait remplace le polygone. Chaque trait est cherché au hasard puis amélioré par petites mutations ;
  on garde celui qui enlève le plus d'erreur, pondérée par l'importance du sujet. Pas de descente de gradient ni d'IA.
- Photos d'exemple : café et chat en CC0, pagode en CC BY 2.0 (crédit affiché). Police Bricolage Grotesque, OFL.
- Question ouverte : le rendu est-il recopiable par un débutant ? À essayer avec de vrais pinceaux.

