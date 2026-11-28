# Schéma V1

## PROJETS
Code_Projet (Text), Libelle (Text), Actif (Bool), Date_Debut (Date), Date_Fin (Date), Commentaire (Text)

## ACTIVITES
Code_Activite (Text), Libelle (Text), Actif (Bool), Commentaire (Text)

## PROJETS_ACTIVITES
Projet (Ref:PROJETS), Activite (Ref:ACTIVITES), Actif (Bool)

## PROJETS_EQUIPES
Projet (Ref:PROJETS), Equipe_Code (Text), Actif (Bool)

## AFFECTATIONS_ACTIVITES
Ressource (Ref:Ressources), Date_Debut (Date), Date_Fin (Date), Projet (Ref:PROJETS), Activite (Ref:ACTIVITES), Pourcentage (Int), Nb_Jours (Int), Date_Saisie (DateTime:UTC), Commentaire (Text)
