# App encadrement 01/12/2023

Présents :  Augustin Delecluse, Lucile Dierckx, Carole Djeumo, Anthony Gego, Narjis Laraki, Louis Navarre, Donatien Schmitz

Absents : on s'en fiche :-)

# Ordre du jour
1. Analyse du schéma de la base de données
1. Squelette de l'application

# Analyse du schéma de la base de données

Narjis explique avoir retravaillé le fichier de base de données SQLite et avoir rajouté/conservés quelques énumérations telles que `MaterialAssistant`, `MaterialStudent` et `ResearchField` qui étaient un peu longues. Elle indique que `CourseTeacher` et `EvaluationTeacher` étaient vides et ne sait pas s'il est pertinent de les conserver. Elle est passée de 37 à 25 tables.

![](https://i.ibb.co/GC6cjy0/Microsoft-Teams-image.jpg)

Lucile indique que l'on va conserver CourseEvaluation

# Squelette de l'application

Anthony a poussé la documentation pour l'identification SAML dans le fichier `README` du repo. Il explique que l'Identity Provider et le Service Provider s'identifient entre eux à l'aide de certificats SSL. Le SP doit posséder le certificat de l'IdP. Le faux IdP ne tient pas en compte le listing des SP et accepte tout. Les champs peuvent être personnalisés à chaque connexion.

# Todo

Pour le 15 décembre : 