# Projet pour le Trophee de NSI 2027.
Equipe MALABO

C'est une simulation jouable de propagation de maladies endémiques.


# Instructions simples pour utiliser git/github

## Cloner le projet sur son pc (dans le dossier que l'on veut)
Cliquer sur le bouton vert `<>Code` puis l'url html ou ssh.
```bash
git clone [URL_du_github]
```
URL en SSH si clé ssh sur github et pc, sinon html (html ne pourra pas push, il faudra se connecter avec `gh`)

## Modifier les fichiers que l'on veut
Modifier les fichers de code, etc... puis suivre le reste des instructions

## Faire en sorte qu'on fichier soit suivit/suivre ses nouvelles modifications

Pour ajouter seulement une selection de fichers
```bash
git add [NOM_FICHIER] [NOM_AUTRE_FICHIER] [REPERTOIRE/NOM_ENCORE_AUTRE_FICHIER]
```

Pour ajouter TOUS les fichiers modifiés/ajoutés/supprimés
```bash
git add .
```

## Faire un commit avec tous les changements
```bash
git commit -m "[RESUME DES MODIFS]"
```

## Envoyer sur github
```bash
git push
```

## Récupérer les changements des autres
```bash
git pull
```
