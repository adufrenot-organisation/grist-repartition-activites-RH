# V1.1 — Reporting

Ajout d'une rubrique **Reporting** pour les profils MANAGER et OWNER.

## Périmètre
- MANAGER : ressources de son `Equipe_Code` uniquement.
- OWNER : toutes les ressources et toutes les équipes.

## Sources de reporting
- **Affectations activités** : `AFFECTATIONS_ACTIVITES` enrichie avec `Ressources`, `PROJETS` et `ACTIVITES`.
- **Capacité de présence** : jours `JOUR_TRAVAILLE` issus de `PLANNING_PRESENCE` et `PARAM_MOTIFS_PRESENCE`.

## Constructeur de rapports
Filtres disponibles : période, équipe, ressource, projet et activité (selon la source).

Dimensions : projet, activité, ressource, équipe, mois.

Mesures : somme des jours, somme des pourcentages, nombre d'affectations, jours de présence.

Graphiques : barres, courbe, camembert.

Le résultat agrégé peut être exporté en CSV.
