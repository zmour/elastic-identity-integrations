# Elastic integrations : Identity, IAM and PAM

3 intégrations Elastic Agent / Fleet pour les sources d'identité, d'IAM et de PAM, prêtes à installer sur une stack Elastic.
Ce dépôt fait partie d'un ensemble de 8 dépôts par famille (liste en bas de page).

> ⚠️ Statut : version 0.1.0, contribution personnelle réalisée avec l'aide de l'IA. Chaque intégration est proposée à Elastic dans une PR sur [elastic/integrations](https://github.com/elastic/integrations) ; aucune n'est encore acceptée. Les tests `elastic-package` sur une stack réelle n'ont tourné que pour `webex`.

## Installer

Les paquets construits (`<nom>.zip` + `all-integrations.zip`) sont publiés dans la [release *latest*](../../releases/latest), reconstruite par GitHub Actions à chaque push sur `main`.

**Une seule intégration (interface Kibana)** : *Integrations → Upload integration*, puis choisir `<nom>.zip`.

**Toutes, ou une sélection (API Fleet)** :

```bash
export KIBANA_URL=https://mon-kibana:5601
export KIBANA_API_KEY=<clé API avec droits Fleet / Integrations>
./install.sh all
./install.sh onelogin netwrix_privilege_secure
```

**Développeurs** : `cd packages/<nom> && elastic-package build`, puis `elastic-package install` sur une stack locale.
Le workflow *test-package* (Actions → Run workflow) lance les tests `elastic-package` d'un package sur une stack Elastic éphémère.

## Intégrations

| Package | Titre | Description | Kibana | PR Elastic |
|---|---|---|---|---|
| `onelogin` | OneLogin | Collect events from OneLogin with Elastic Agent. | `^8.19.0 \|\| ^9.1.0` | [#23160](https://github.com/elastic/integrations/pull/23160) |
| `netwrix_privilege_secure` | Netwrix Privilege Secure | Receive Netwrix Privilege Secure (PAM) activity sessions, logins and credential events (CEF over syslog) with Elastic Agent. | `^8.19.0 \|\| ^9.1.0` | [#23189](https://github.com/elastic/integrations/pull/23189) |
| `netwrix_threat_manager` | Netwrix Threat Manager | Receive Netwrix Threat Manager threat detections (CEF over syslog) with Elastic Agent. | `^8.19.0 \|\| ^9.1.0` | [#23190](https://github.com/elastic/integrations/pull/23190) |

## À venir

Intégrations retenues pour cette famille dans le [lot 3 (décision Go / No-Go)](https://github.com/zmour/elastic-integrations/blob/main/docs/lot3-go-no-go.md), pas encore construites :

| Package | Produit | Décision | Preuve de demande |
|---|---|---|---|
| `semperis_dsp` | Semperis Directory Services Protector | APPROVE | Sentinel ; Splunkbase ; Google SecOps ; XSIAM |
| `silverfort` | Silverfort | APPROVE | Sentinel ; Sekoia |
| `one_identity_safeguard` | One Identity Safeguard | APPROVE | Sentinel ; Google SecOps (Identity Manager, TPAM) |
| `tenable_identity_exposure` | Tenable Identity Exposure (ex-Tenable.ad) | APPROVE | Sentinel (TenableAD) |
| `transmit_security` | Transmit Security | APPROVE | Sentinel (TransmitSecurity) |
| `entrust_idaas` | Entrust Identity as a Service | APPROVE (réserve) | Sentinel |
| `nordpass` | NordPass Business | APPROVE (réserve) | Sentinel (NordPass) |

Lot 4 ([décision Go / No-Go détaillée](docs/lot4-go-no-go.md)) :

| Package | Produit | Décision | Preuve de demande |
|---|---|---|---|
| `openldap` | OpenLDAP | APPROVE | Datadog openldap ; Google SecOps : parser OpenLDAP |
| `cayosoft_guardian` | Cayosoft Guardian | APPROVE | Sentinel : Cayosoft Guardian ; Google SecOps CAYOSOFT_AUDIT_LOGS / GUARDIAN_ALERTS |
| `hashicorp_boundary` | HashiCorp Boundary | APPROVE | Datadog boundary |

## Autres familles

- [elastic-threat-intel-integrations](https://github.com/zmour/elastic-threat-intel-integrations) : la threat intelligence, la déception et la surface d'attaque
- [elastic-cloud-saas-integrations](https://github.com/zmour/elastic-cloud-saas-integrations) : les plateformes cloud, le CNAPP et l'audit des applications SaaS
- [elastic-devsecops-integrations](https://github.com/zmour/elastic-devsecops-integrations) : le CI/CD, la sécurité du code, les dépôts d'artefacts et les passerelles d'API
- [elastic-infrastructure-integrations](https://github.com/zmour/elastic-infrastructure-integrations) : la virtualisation, les équipements réseau, les bases de données et les serveurs d'applications
- [elastic-data-protection-integrations](https://github.com/zmour/elastic-data-protection-integrations) : la sauvegarde et le stockage
- [elastic-endpoint-email-integrations](https://github.com/zmour/elastic-endpoint-email-integrations) : les postes, les mobiles, la messagerie et la sensibilisation
- [elastic-network-security-integrations](https://github.com/zmour/elastic-network-security-integrations) : les pare-feu, proxys, NDR, VPN et la micro-segmentation

## Licence

Elastic License 2.0 (`source.license` de chaque manifest).
