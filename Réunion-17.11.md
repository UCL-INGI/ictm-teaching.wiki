# App encadrement 17/11/2023

Présents : Céline Deknop, Lucile Dierckx, Anthony Gego, Narjis Laraki, Louis Navarre, Donatien Schmitz

Absents : on s'en fiche :-)

# Ordre du jour
1. Analyse schéma existant de la base de données
1. Organisation du travail

## Analyse du schéma existant de la DB

Donatien propose de repartir de la base de données précédente et de voir ce qui est bon à reprendre. On fait le tour des tables.

- `Assignment` : On propose de renommer `n_series`, correspondant au nombre de charges du cours en question associée à l'assistant, en `n_charges`. 
- `AssignmentConstraint`: à supprimer, utilisée pour le solveur.
- `Assistant` : Les champs `from_ucl`, `maj_epl`, `min_epl` et `comments` ne sont plus pertinents. `unavailable_q1`et `unavailable_q2` peuvent rester. `max_load` est à conserver.
- `AssistantMaster`, `Master`,`AssistantResearchField`, `ResearchField` : à supprimer.
-`AssistantOrganization`, `Organization`, , `AssistantStatus`, `AssistantSubOrganization`, `SubOrganization` : à remplacer par des énumérations hors base de données et intégrer les valeurs dans `Assistant`.
- `AssistantSelectedCourse` : il s'agit des préférences, à conserver. La position est l'ordre de priorité. On réfléchit à la pertinence d'un historique.
- `Building` : à supprimer.
- `Course` : Il manque une relation many to many entre `Course` et `Teachers` pour éviter de les encoder en texte. `language` est à conserver sans besoin de granularité. La plupart des champs `n_stud`, `n_tps`, `n_rooms`, `time_*` ne seraient plus nécessaire si on a juste besoin du nombres de charges nécessaires par cours.
- `CourseEvaluation`: utilité discutée. Lucile explique qu'un ensemble de questions équivalentes à celles de l'application sont envoyées via un MS Forms. S'il s'avère que le résultat du prochain MS Forms est suffisamment intéressant, la fonctionnalité d'évaluation pourrait être conservée (sous une autre forme éventuellement). Un commentaire libre semble pertinent dans cette évaluation pour récolter les remarques qui ne transparaissent pas dans les réponses aux questions.

On propose de discuter du restant des tables via Teams d'ici la prochaine réunion.

On réfléchit également au FGS. Anthony propose d'utiliser un indice autoincrémenté comme clé primaire pour les utilisateurs de sorte à pouvoir modifier les champs facilement pour les nouveaux arrivants. Il faudra probablement un champ en plus pour faire proprement le lien entre un compte créé avant l'arrivée de la personne et son compte UCLouvain une fois créé pour qu'il arrive sur le bon profil en se connectant à l'application.

# Organisation du travail

Au vu du temps moyen que les participants arrivent à consacrer à l'activité, et au calendrier (première itération attentue en avril), Anthony propose à Narjis de prendre le lead et de travailler sur le projet comme si elle était seule. Les réunions bihebdomadaires peuvent ainsi être vues comme du feedback (= clients) et contributions au projet dont on s'assure de l'avancement en parallèle aux réunions.

Ceci n'exclut pas la contribution des autres participants en dehors des réunions.

# Todo

Pour le 1er décembre : 

- Narjis : proposer au moins un premier schéma de DB pour commentaires.
- Anthony : documentation pour le squelette de l'application et l'utilisation d'un simulateur IdP SAML pour l'authentification.