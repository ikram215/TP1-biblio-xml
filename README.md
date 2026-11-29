# biblio-xml

Petit projet XML de gestion d'une bibliothèque : des étudiants et les livres qu'ils ont empruntés.

## Fichiers

| Fichier | Rôle |
|---|---|
| `biblio.xml` | Les données : étudiants et livres empruntés |
| `biblio.dtd` | La DTD qui définit la structure du fichier XML |
| `biblio1.xsl` | La feuille XSLT qui transforme le XML en page HTML |
| `test1.html` | Le résultat HTML généré par la transformation |

## Structure des données

- `biblio` contient un ou plusieurs `etudiant` (attributs : `code`, `nom`, `prenom`, `age`)
- chaque `etudiant` contient un ou plusieurs `livre` (attributs : `id`, `titre`, `dateEmprunt`, `rendu` = `oui` ou `non`)

La page HTML affiche chaque étudiant avec le tableau de ses livres **non rendus**.

## Utilisation

Appliquer la feuille `biblio1.xsl` à `biblio.xml` avec un processeur XSLT 2.0 (par exemple Saxon) pour obtenir la page HTML.
