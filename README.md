# Répartition activités RH — V1.2

Widget Grist de saisie prévisionnelle des temps par projet et activité.

## Rubriques
- **Mon espace** : saisie en pourcentage, obligatoire à 100 %, convertie en jours entiers.
- **Reporting** : MANAGER et OWNER, avec constructeur de rapports, graphiques et export CSV.
- **Administration** : OWNER uniquement, gestion des projets, activités, associations projets/activités et projets/équipes.

## Tables existantes utilisées
- `Ressources`
- `PLANNING_PRESENCE`
- `Motifs_RH`
- `PARAM_MOTIFS_PRESENCE`
- `ADMIN_PORTAIL` (si présent)

## Tables du module
- `PROJETS`
- `ACTIVITES`
- `PROJETS_ACTIVITES`
- `PROJETS_EQUIPES`
- `AFFECTATIONS_ACTIVITES`

L'initialisation peut être lancée par un OWNER depuis l'interface.


## V1.2
Le Reporting propose aussi des barres empilées avec une seconde dimension de regroupement.
