# App encadrement 01/12/2023

Présents :  Augustin Delecluse, Lucile Dierckx, Carole Djeumo, Anthony Gego, Narjis Laraki, Louis Navarre, Donatien Schmitz

Absents : on s'en fiche :-)

# Ordre du jour
1. Analyse du schéma de la base de données
1. Squelette de l'application

# Analyse du schéma de la base de données

Narjis explique avoir retravaillé le fichier de base de données SQLite et avoir rajouté/conservés quelques énumérations telles que `MaterialAssistant`, `MaterialStudent` et `ResearchField` qui étaient un peu longues. Elle indique que `CourseTeacher` et `EvaluationTeacher` étaient vides et ne sait pas s'il est pertinent de les conserver. Elle est passée de 37 à 25 tables.

![](https://i.ibb.co/GC6cjy0/Microsoft-Teams-image.jpg)

Les `ResearchFields` ne sont pas vraiment utile car on sait l'extraire du nom des cours. Réseaux, software, IA peuvent etre devinés depuis le titre. Louis se demande si c'est vrai en ELEN.

On se demande ce qu'est `MaterialAssistant`. Cela sert aux évaluation. Lucile explique que ça ne servira plus car l'évaluation doit être simplifiée. On peut ainsi se passer de cette table et de `CourseMaterialAssistant`. Lucile suppose que d'autres tables ont la même utilité et peuvent être supprimée. C'est le cas de `MateriaStudent`et `EvaluationMaterialStudent`. Lucile indique qu'on peut remettre en question toutes les tables liées à l'évaluation.

Lucile indique que l'on va conserver CourseEvaluation mais que plusieurs champs peuvent être supprimés. Le contenu des évaluations est rediscuté.





# Evaluations

Louis redemande  quoi sert l'évaluation. Lucile indique que pour l'instant elle ne sert à rien et qu'ils ne la regarde pas pour faire les attributions. Avec Vanessa, sondage pour savoir ce qu'il est pertinent de retenir comme champ. Pour Louis, intuitif de savoir s'il faut un assistant en plus. Augustin explique que ça permet de protéger les assistants face aux professeurs qui sous-estimeraient la charge effective du cours, d'avoir une base chiffrée pour l'argumentation. Lucile, formulaire beaucoup plus court avec des informations vraiment indicatives, elle propose:

- Nombre moyen de tp, d'étudiants, de projets et corrections, temps de préparation, temps passé évaluations orales
- Session coordination ou pas
- Comment évaluer la charge : trop légère/élevée
- Commentaire ouvert

Augustin indique qu'il arrive de recycler les projets et exercices et que la charge est ainsi moins élevée certaines années. Lucile dmande comment on intégre cette question: "savez-vous si le cours va changer ?"

# Squelette de l'application

Anthony a poussé la documentation pour l'identification SAML dans le fichier `README` du repo. Il explique que l'Identity Provider et le Service Provider s'identifient entre eux à l'aide de certificats SSL. Le SP doit posséder le certificat de l'IdP. Le faux IdP ne tient pas en compte le listing des SP et accepte tout. Les champs peuvent être personnalisés à chaque connexion.

# Todo

Pour le 15 décembre : 