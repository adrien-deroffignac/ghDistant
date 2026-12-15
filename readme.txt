=== Hook de suivi des commits ===

Le dossier hooks/ contient un hook 'pre-commit' qui, a chaque commit,
demande si l'on veut ajouter le fichier suivi/commitInfo.txt contenant
"commit vérifié le <date et heure>".

Installation (a faire une fois apres le clone du depot) :

  Option 1 (recommandee, Git >= 2.9) :
      git config core.hooksPath hooks

  Option 2 : copier le hook dans .git/hooks
      cp hooks/pre-commit .git/hooks/pre-commit
      chmod +x .git/hooks/pre-commit

Utilisation :
  Lors d'un commit, repondre 'y' pour ajouter le fichier de suivi,
  'n' ou Entree pour ne rien ajouter.
