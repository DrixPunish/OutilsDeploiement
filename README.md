# Outils de déploiement Synappli

Kit de référence pour déployer les applications Synappli (Pilotaction, DUERP, GMAO,
ISO 9001, …) chez les clients : **cadrer vite et bien, éviter les allers-retours,
industrialiser la technique** (intégrations SI, connexions, hébergement) et sécuriser la
mise en production.

## Comment l'utiliser

1. **Nouveau projet client** → suivre le [processus de déploiement](docs/01-processus-deploiement.md)
   et créer l'espace projet avec son arborescence type (§8 du processus).
2. **Copier les modèles** dans l'espace du client et les remplir au fil des phases :
   dossier de cadrage, dossier technique, fiches de flux, fiche connexion DSI.
3. **S'appuyer sur les référentiels** (grilles de questions, catalogues ERP/SIRH,
   règles connexions & hébergement) pendant les ateliers — ils existent pour ne rien
   oublier au premier passage.
4. **Après chaque projet** : bilan et mise à jour du kit
   ([recette & MCO §5](docs/05-recette-golive-mco.md)) — c'est un outil vivant.

## Sommaire

### Processus
| Document | Contenu |
|---|---|
| [01 — Processus de déploiement](docs/01-processus-deploiement.md) | Phases, jalons/PV, rôles & RACI, instances, plannings types, risques, gestion des demandes de changement, arborescence documentaire |

### Cadrage (éviter les allers-retours)
| Document | Contenu |
|---|---|
| [Dossier de cadrage — modèle](docs/02-cadrage/dossier-de-cadrage.md) | LE référentiel du projet : exigences (EXG), règles métier (RM), habilitations, flux, exigences non fonctionnelles, PV de validation |
| [Grilles de recueil des besoins](docs/02-cadrage/grilles-recueil-besoins.md) | Méthode d'atelier + questionnaires : grille générique et grilles par produit (Pilotaction, DUERP, GMAO, ISO 9001) |
| [Reprise de données](docs/02-cadrage/reprise-de-donnees.md) | Méthode en 6 étapes, responsabilités, modèle de mapping, formats pivots, essais à blanc |

### Technique
| Document | Contenu |
|---|---|
| [Dossier technique client — modèle](docs/03-technique/dossier-technique.md) | Comment l'instance du client est branchée : environnements, SSO, flux, réseau, comptes, exploitation |
| [Catalogue ERP](docs/03-technique/catalogue-erp.md) | SAP (S/4HANA, ECC, B1), Sage (100, X3), Cegid, Dynamics 365, EBP, Divalto, Odoo, NetSuite… : voies d'intégration, auth, pièges, questions DSI |
| [Catalogue SIRH / Paie / GTA](docs/03-technique/catalogue-sirh-paie.md) | Silae, PayFit, ADP, Lucca, Kelio, SuccessFactors, Workday…, la DSN en secours, minimisation RGPD des flux RH |
| [Catalogue annuaire & autres SI](docs/03-technique/catalogue-annuaire-si.md) | SSO/provisioning (Entra ID, AD, Google, Okta), messagerie, GED, BI, CRM, informatique industrielle (OPC UA…), iPaaS |
| [Gestion des connexions & authentification](docs/03-technique/connexions-et-authentification.md) | Choix du pattern d'intégration, comptes de service, secrets & coffre, réseau, robustesse des flux, cycle de vie, checklist de mise en service |
| [Gestion de l'hébergement](docs/03-technique/hebergement.md) | SaaS mutualisé/dédié/on-premise, hébergeurs & localisation, architecture de référence, sauvegardes/PRA (RPO/RTO), supervision, SLA, réversibilité, prérequis on-prem |

### Transverse & fin de projet
| Document | Contenu |
|---|---|
| [Sécurité & RGPD](docs/04-securite-rgpd.md) | Posture sous-traitant (DPA), données par produit, mesures (TOM), violations, AIPD, dossier de réponse aux DSI, checklist conformité |
| [Recette, go-live & MCO](docs/05-recette-golive-mco.md) | Cahier de recette, anomalies, PV VABF/VSR, formation, checklist go-live, support (sévérités/GTI-GTR), comités de suivi, fin de contrat |

### Modèles à copier par client
| Document | Usage |
|---|---|
| [Fiche de flux d'intégration](docs/modeles/fiche-flux-integration.md) | Une par échange (FLX-xxx) : contrat d'interface, technique, erreurs, contacts, tests |
| [Fiche de connexion DSI](docs/modeles/fiche-connexion-dsi.md) | Formulaire envoyé à la DSI cliente au kick-off : SI en place, réseau, sécurité, comptes, calendrier |

## Conventions

- Identifiants traçables : exigences `EXG-xxx`, règles métier `RM-xxx`, flux `FLX-xxx`,
  spécifiques `SPE-xxx`, anomalies `ANO-xxx` — traçabilité besoin → spécification → test.
- Documents versionnés (`v0.x` en travail, `v1.0` à la validation) ; un document validé
  ne change que par nouvelle version.
- **Aucun secret dans les documents** : toujours une référence au coffre
  (voir [connexions §4](docs/03-technique/connexions-et-authentification.md)).
- ⚠️ Les capacités d'intégration des éditeurs (catalogues ERP/SIRH) dépendent des
  versions et licences du client : **à valider systématiquement au cadrage** ; mettre à
  jour les catalogues après chaque projet.
