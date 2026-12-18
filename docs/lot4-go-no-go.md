# Lot 4 : décision Go / No-Go (identity)

Candidats évalués le 18/12/2026 avec la matrice Go / No-Go : absents du catalogue Elastic (525 packages) et sans PR ouverte sur elastic/integrations (404 PR vérifiées). 3 retenu(s) (APPROVE), 0 en réserve ou en attente de preuve. Aucune intégration n'est encore construite.

| Package | Produit | Décision | Preuve de demande | Collecte envisagée | Lien de preuve |
|---|---|---|---|---|---|
| `openldap` | OpenLDAP | APPROVE | Datadog openldap ; Google SecOps : parser OpenLDAP | syslog / filestream : slapd stats (bind, search, modify) | [lien](https://docs.datadoghq.com/integrations/openldap/) |
| `cayosoft_guardian` | Cayosoft Guardian | APPROVE | Sentinel : Cayosoft Guardian ; Google SecOps CAYOSOFT_AUDIT_LOGS / GUARDIAN_ALERTS | CEL / syslog : changements AD/Entra + alertes | [lien](https://github.com/Azure/Azure-Sentinel/tree/master/Solutions/Cayosoft%20Guardian) |
| `hashicorp_boundary` | HashiCorp Boundary | APPROVE | Datadog boundary | filestream : event sink JSON (audit, observation) | [lien](https://docs.datadoghq.com/integrations/boundary/) |
