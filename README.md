# TP1- biblio-xml


## Représentation graphique de l'arbre XML

```
┌────────┐
│ biblio │
└───┬────┘
    │        ┌──────────┐
    └──(+)───┤ etudiant │
             └────┬─────┘
                  ├── @code
                  ├── @nom
                  ├── @prenom
                  ├── @age
                  │
                  │        ┌───────┐
                  └──(+)───┤ livre │
                           └───┬───┘
                               ├── @id
                               ├── @titre
                               ├── @dateEmprunt
                               └── @rendu (oui | non)
```

`(+)` : l'élément peut apparaître une ou plusieurs fois.

## Resultat

![Aperçu de la page HTML générée](images/apercu.png)

