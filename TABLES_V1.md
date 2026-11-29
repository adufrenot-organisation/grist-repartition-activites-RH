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

## REPORTS_ACTIVITES
- Nom Text
- Description Text
- Source Text
- Date_Debut Date
- Date_Fin Date
- Dimension Text
- Mesure Text
- Type_Graphique Text
- Regroupement Text
- Filtre_Equipe Text
- Filtre_Ressource Ref -> Ressources
- Filtre_Projet Ref -> PROJETS
- Filtre_Activite Ref -> ACTIVITES
- Publie Bool
- Audience_Utilisateurs Bool
- Audience_Managers Bool
- Date_MAJ DateTime
- Cree_Par Text

## PARAM_LIBELLES_APPLICATION
- `Cle` Text
- `Libelle` Text
- `Actif` Bool
- `Commentaire` Text

Cette table contient les libellés configurables des sections et entrées du menu de l'application.


## IMPORTS_ACTIVITES
- Fichier_Nom Text
- Date_Import DateTime
- Importe_Par Text
- Nb_Lignes Integer
- Nb_Groupes Integer
- Statut Text
- Message Text
