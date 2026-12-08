# Paranoize — wiki non officiel

Wiki de fan pour le jeu **Paranoize** : les 143 personnages et 54 boss (attributs, compétences, passifs, éveil, illustrations, chibis), les 41 épisodes de l'histoire, l'équipement, les objets et un lexique.

**Site :** https://rmkvf.github.io/paranoize-card/

Site statique en une page (`index.html`), sans dépendance ni étape de build : il suffit de servir le dossier.

## Mise à jour

Le site est généré à partir des fichiers du jeu, hors de ce dépôt :

```sh
python3 construire.py        # régénère site-wiki/
python3 publier-github.py    # copie ici, convertit les images en WebP
git add -A && git commit -m "Mise à jour" && git push
```

## Mentions

Site de fan **non officiel**, sans lien avec l'éditeur du jeu. Les images, noms et textes de Paranoize appartiennent à leurs ayants droit.

Police des titres : Noto Sans Condensed, sous licence SIL Open Font License (voir `polices/LICENCE-NotoSans.txt`).
