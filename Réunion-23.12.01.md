**1 décembre 2023**

Présents :  Augustin Delecluse, Lucile Dierckx, Carole Djeumo, Anthony Gego, Narjis Laraki, Louis Navarre, Donatien Schmitz

# Ordre du jour
1. Analyse du schéma de la base de données
1. Evaluations
1. Squelette de l'application

# Analyse du schéma de la base de données

Narjis a retravaillé le fichier de base de données SQLite et explique avoir conservé quelques énumérations telles que `MaterialAssistant`, `MaterialStudent` et `ResearchField`. Elle indique que `CourseTeacher` et `EvaluationTeacher` étaient vides et se demandent si elles sont utiles. Lucile dit que CourseTeacher est pertinent à conserver si on garde le concept d'années pour les cours.

![](https://i.ibb.co/GC6cjy0/Microsoft-Teams-image.jpg)

Lucile pense que les `ResearchFields` ne sont pas vraiment utiles car on sait le deviner à partir du nom des cours. Il est facile de déterminer si un cours ressort des réseaux, de l'ingénierie logicielle, ou de l'IA. Louis se demande si c'est vrai dans les autres pôles.

Les tables liées aux évaluations (`MaterialAssistant`, `CourseMaterialAssistant`, `MaterialStudent`, `EvaluationMaterialStudent`) sont à supprimer et remanier complètement car l'évaluation d'un cours doit être simplifiée. La table `CourseEvaluation` est donc à conserver mais plusieurs champs peuvent être supprimés. Le contenu des évaluations est rediscuté.

# Evaluations

Louis redemande à quoi sert l'évaluation. Lucile indique que pour l'instant elle ne sert à rien et qu'ils ne la regarde pas pour faire les attributions.  Un sondage a été mené avec Vanessa pour savoir ce qu'il est pertinent de retenir comme champ. 

Pour Louis, il semble intuitif de savoir s'il faut un assistant en plus pour un cours. Augustin explique que l'évaluation permet de protéger les assistants face aux professeurs qui sous-estimeraient la charge effective du cours et d'avoir ainsi une base chiffrée pour l'argumentation. 

Lucile propose un formulaire beaucoup plus court avec des informations vraiment indicatives, et propose:

- Nombre moyen de séances de TP, d'étudiants, de projets et corrections
- Temps de préparation, temps passé évaluations orales
- Session coordination ou pas
- Évaluation globale de la charge : échelle trop légère à trop élevée
- Commentaire ouvert pour les autres remarques

Augustin remarque qu'il arrive de recycler les projets et exercices et que la charge est ainsi moins élevée certaines années. Lucile se demande comment cela pourrait être intégré au questionnaire, soit via la section commentaire ou une question du genre : "Savez-vous si le cours va changer ?"

Lucile précise qu'elle doit encore faire valider cette grille par les autres avant qu'on fixe la nouvelle table. Elle explique qu'n INMA, par exemple, seul le nombre d'heures passées sur le cours et le nombre d'étudiants servent d'indicateurs. Louis remarque que c'est une bonne métrique dans l'absolu mais que personne n'arrive à estimer le nombre d'heures en pratique. 

Donatien indique à Narjis qu'elle peut créer les modèles SQLAlchemy sur base de ce qui vient d'être dit.

# Squelette de l'application

Anthony a poussé la documentation pour l'authentification SAML dans le fichier `README` du repo. Il explique que l'Identity Provider (IdP) et le Service Provider (SP) s'identifient entre eux à l'aide de certificats SSL. Le SP doit posséder le certificat de l'IdP. Le faux IdP utilisé (package node.js `saml-idp`) ne tient pas en compte le listing des SP et accepte toutes les connexions.

Il fait une démo de l'interaction entre le SP et l'IdP et précise que les champs peuvent être personnalisés à chaque connexion pour obenir une multitude d'identités différentes. Carole demande ce dont il s'agit exactement. Anthony lui explique que les applications UCLouvain obtiennent les identités depuis un server (ou IdP dans ce cas) Shibboleth qui renvoie les informations concernant la personne. A des fins de développements, afin de pouvoir effectuer des tests avec diverses identités, il est nécessaire d'utiliser son propre IdP.

# Todo

Pour le 15 décembre :
- Narjis : Proposer une première représentation SQLAlchemy de la base de données.
- Tous (qui contribuent) : configuration de l'environnement de développement et prise en main du squelette de l'application
- Tous : Fixer la formule de travail pour le Q2 en fonction des disponibilités.