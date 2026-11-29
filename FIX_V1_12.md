# V1.12 — Email clé d’import/export

- `Ressources.Email` est la clé métier obligatoire des imports d’activités.
- Le mapping `Ressource` est remplacé par `Email`.
- La résolution par nom ou UUID est supprimée pour l’import.
- Un email inconnu, hors périmètre ou dupliqué dans `Ressources` bloque la validation.
- Les extractions hebdomadaires CSV/Excel exportent systématiquement `Email` en première colonne, suivi du nom de la ressource.
