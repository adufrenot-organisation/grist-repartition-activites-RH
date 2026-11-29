# Répartition activités RH — V1.9

Module Grist de répartition prévisionnelle des jours de présence par projet et activité.

## Rubriques

- **Mon espace > Ma saisie** : répartition obligatoire à 100 %, saisie en pourcentage, stockage en jours entiers.
- **Mon espace > Mon suivi** : historique des affectations enregistrées.
- **Mon espace > Mes reports** : reports publiés selon le profil du lecteur.
- **Reporting** : visible aux MANAGER et OWNER ; constructeur de rapports, graphiques et export CSV.
- **Administration** : visible au OWNER ; gestion des projets, activités, associations et initialisation.

## Publication des reports

Le OWNER peut enregistrer une configuration de report dans `REPORTS_ACTIVITES`, puis la publier ou la dépublier avec une audience :
- Utilisateurs
- Managers
- Utilisateurs + Managers

Les données affichées dans **Mes reports** respectent toujours le périmètre du lecteur :
- collaborateur : lui-même ;
- manager : son équipe ;
- owner : toutes les ressources.

## Tables du module

`PROJETS`, `ACTIVITES`, `PROJETS_ACTIVITES`, `PROJETS_EQUIPES`, `AFFECTATIONS_ACTIVITES`, `REPORTS_ACTIVITES`.

## V1.5
Le package inclut désormais `REPORTS_ACTIVITES.csv` pour une création/import manuel de la table de reports.

## V1.6 — Personnalisation des menus
Le OWNER dispose de **Administration > Libellés menus**. Les intitulés sont stockés dans `PARAM_LIBELLES_APPLICATION` et peuvent être modifiés sans changer le code. L'initialisation crée et précharge la table. Le CSV `PARAM_LIBELLES_APPLICATION.csv` est également fourni pour une création manuelle.


## V1.7
Tous les textes de la sidebar sont administrables par le OWNER via PARAM_LIBELLES_APPLICATION, sauf le numéro de version technique.


## V1.8
Ajout du suivi collaborateurs pour MANAGER et OWNER.


## V1.9
- Menu Manager/OWNER renommé **Mon équipe**.
- Ajout des tableaux récapitulatifs Projet / Activités et Projet / Équipes.
- Cache-busting sur `app.js` et `styles.css` pour éviter le chargement d’une ancienne version via GitHub/Grist.
- La page Administration > Libellés menus reste accessible au OWNER.


## V1.11
- Import activités pour MANAGER / OWNER : Excel/CSV, choix feuille, mapping Ressource/Projet/Activité/%/Jours/Dates/Semaine/Année, conversion semaine ISO en dates et validation avant import.

## V1.12
- Email devient la clé métier obligatoire pour l’import et l’export des saisies.
- Import : mapping obligatoire de la colonne Email ; aucune résolution par nom ou UUID.
- Contrôle : email inconnu, hors périmètre ou dupliqué dans Ressources = erreur bloquante.
- Extraction hebdomadaire : colonne Email ajoutée et placée en tête des exports CSV/Excel.
- Extraction des saisies pour MANAGER / OWNER avec une ligne par semaine, numéro de semaine, dates de semaine, projet, activité, %, jours.
- Export CSV et Excel.
- Les droits restent limités au périmètre équipe du MANAGER et globaux pour OWNER.
