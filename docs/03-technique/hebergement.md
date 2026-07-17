# Gestion de l'hébergement

> **Objet** : politique d'hébergement Synappli — modèles proposés aux clients, critères de
> choix, architecture de référence, exploitation (sauvegardes, supervision, SLA),
> spécificités on-premise, et checklist d'ouverture d'un environnement client.
> Les engagements contractuels (SLA, réversibilité) doivent refléter ce document.

---

## 1. Modèles d'hébergement proposés

| Modèle | Description | Pour qui | Avantages | Contreparties |
|---|---|---|---|---|
| **SaaS mutualisé** (défaut) | Instance multi-tenant opérée par Synappli, isolation logique des données par client | 90 % des clients | Coût, mises à jour continues, supervision incluse, mise en service en heures | Personnalisation d'infra limitée, fenêtres de maintenance communes |
| **SaaS dédié** | Instance et base dédiées au client, opérées par Synappli | ETI/GC exigeants (isolation, SLA renforcé, région imposée, VPN dédié) | Isolation forte, fenêtres négociables, options réseau (VPN, IP dédiées) | Surcoût récurrent, mise en service en jours |
| **On-premise client** | Application installée sur l'infrastructure du client | Exigence forte (industrie sensible, défense, politique interne) | Données chez le client, intégration réseau locale facile (AD, SQL, OT) | Le client exploite (voir §8) ; montées de version planifiées ; télémaintenance à organiser ; coût projet + support supérieur |

**Position commerciale par défaut** : SaaS mutualisé. Le on-premise n'est proposé que si
le client l'exige et accepte la matrice de responsabilités §8.2 — un on-premise mal
exploité (pas de sauvegardes, serveur obsolète) devient **notre** problème d'image.

**Critères de bascule vers le dédié** : > N utilisateurs / volumétrie forte, exigence de
localisation ou de réseau spécifique (VPN site-à-site), SLA ou fenêtres dérogatoires,
charte sécurité incompatible avec le mutualisé.

## 2. Hébergeurs et localisation

Critères de choix (et de réponse aux appels d'offres) :

- **Localisation UE — France de préférence** : prérequis RGPD et argument commercial fort
  (voir [04-securite-rgpd.md](../04-securite-rgpd.md) sur les transferts hors UE).
- **Certifications** de l'hébergeur : ISO 27001 minimum ; selon marché visé : HDS
  (données de santé), SecNumCloud (exigences souveraineté/secteur public).
- Réversibilité, tarification prévisible, services managés (base de données, stockage
  objet compatible S3, sauvegardes).

| Hébergeur | Notes |
|---|---|
| **OVHcloud** | FR ; large gamme, certifications selon offres (ISO 27001, HDS…) ; bon rapport souveraineté/coût |
| **Scaleway** | FR ; cloud moderne, régions Paris/Amsterdam |
| **Outscale (Dassault)** | FR ; SecNumCloud — pour dossiers à forte exigence souveraineté |
| **Microsoft Azure** (régions France) | Riche en services ; rassure les DSI Microsoft ; attention au débat transferts/« Cloud Act » chez certains clients — argumentaire à préparer |
| **AWS** (région Paris) | Idem Azure |
| Offres « cloud de confiance » (Bleu, S3NS…) | À surveiller pour le secteur public/OIV |

> Quel que soit l'hébergeur : **nous restons responsables** de l'exploitation applicative
> vis-à-vis du client. L'hébergeur est un sous-traitant ultérieur déclaré au DPA.

## 3. Architecture de référence SaaS

```mermaid
flowchart TB
    U[Utilisateurs] --> WAF[Reverse proxy + WAF<br/>TLS 1.2+, anti-DDoS]
    WAF --> APP[Serveurs applicatifs<br/>sans état, redondés]
    APP --> DB[(Base de données<br/>1 base ou schéma par client)]
    APP --> S3[(Stockage objet<br/>documents, chiffré)]
    APP --> Q[File de jobs<br/>imports, notifications]
    DB --> BKP[Sauvegardes chiffrées<br/>site secondaire]
    S3 --> BKP
    SUP[Supervision & alertes] -.-> WAF & APP & DB
```

Principes non négociables :

- **Isolation par client** : au minimum une séparation stricte par identifiant de tenant
  appliquée au niveau applicatif **et** de préférence une base/un schéma par client
  (facilite export, restauration ciblée, réversibilité — un client restauré sans toucher
  les autres).
- **Chiffrement** : TLS en transit ; chiffrement au repos des bases, stockages et
  sauvegardes ; clés gérées (KMS) et rotation documentée.
- **Environnements séparés** : production / préproduction interne / recette client. Les
  environnements de recette client vivent pendant le déploiement (données de reprise
  réelles → mêmes règles de sécurité que la prod), puis sont purgés ou recyclés en
  environnement de formation à la demande.
- **Aucune donnée de production dans les environnements de dev** ; jeux anonymisés pour
  les tests.
- Horloge NTP, journaux horodatés centralisés (traçabilité exigée par les DSI).

## 4. Nommage, DNS et certificats

| Sujet | Standard |
|---|---|
| URL client | `<client>.<produit>.synappli.fr` (ex. `dupont.gmao.synappli.fr`) |
| Certificats | Wildcard ou ACME/Let's Encrypt automatisé — surveillance d'expiration |
| Domaine personnalisé client (option) | CNAME du client vers nous + émission du certificat ; documenter dans le DAT ; prévoir le délai DSI côté client |
| Environnements | préfixe `recette-` (ex. `recette-dupont.gmao.synappli.fr`) — bandeau visuel « RECETTE » dans l'app |
| IP sortantes | plages fixes publiées (pour allowlists clients, cf. [connexions §6](connexions-et-authentification.md)) |

## 5. Sauvegardes, PRA et continuité

| Élément | Standard Synappli (à refléter au contrat) |
|---|---|
| Sauvegardes | Quotidiennes complètes + journaux/incréments ; règle **3-2-1** (3 copies, 2 supports, 1 hors site/région) ; chiffrées |
| Rétention | ex. 30 jours glissants + 12 mensuelles (à aligner sur le contrat) |
| **Tests de restauration** | Trimestriels, tracés (une sauvegarde non testée n'existe pas) |
| **RPO** (perte de données max) | ex. ≤ 24 h en standard (≤ 1 h en dédié option) |
| **RTO** (durée de rétablissement) | ex. ≤ 4 h ouvrées en standard |
| PRA | Scénario de reconstruction sur site/région secondaire documenté et **testé annuellement** ; ordre de restauration des services |
| Restauration ciblée client | Possible grâce à l'isolation par base/schéma (§3) — facturable si l'origine est une erreur client (fausse manip d'import) |

Communiquer RPO/RTO en termes clairs au client : « au pire, vous perdez X heures de
saisies et l'application revient sous Y heures ».

## 6. Supervision, maintenance et mises à jour

- **Supervision** : sonde de disponibilité externe (hors de notre infra), métriques
  système (CPU/RAM/disque/latence), erreurs applicatives (APM/collecteur d'erreurs),
  certificats et expirations, **jobs et flux clients** (voir
  [connexions §7](connexions-et-authentification.md)) ; alerting avec niveaux (jour /
  astreinte selon contrats).
- **Page de statut** (statut.synappli.fr) : incidents et maintenances planifiées —
  désamorce les tickets « c'est lent chez vous ? ».
- **Patching** : OS et middlewares mensuel ; correctifs de sécurité critiques en
  procédure accélérée (< 72 h).
- **Mises à jour applicatives** : SaaS mutualisé = trains de release réguliers, notes de
  version envoyées aux admins clients, fenêtre de maintenance standard (ex. mardi ou
  jeudi 21 h–23 h, annoncée à J-5) ; dédié/on-premise = planifiées avec le client
  (politique de support : versions N et N-1 supportées).
- Gestion des vulnérabilités : veille (dépendances, CVE), scan régulier, pentest
  périodique (voir [sécurité](../04-securite-rgpd.md)).

## 7. SLA et réversibilité (cadre contractuel)

**SLA type** (à décliner selon offre — ces chiffres sont le cadre à faire valider) :

| Engagement | Mutualisé | Dédié |
|---|---|---|
| Disponibilité mensuelle (hors maintenance annoncée) | 99,5 % | 99,8 % |
| Plage de support | jours ouvrés 9 h–18 h | extensible (option astreinte) |
| GTI incident bloquant (S1) | 2 h ouvrées | 1 h |
| GTR cible S1 | 8 h ouvrées | 4 h |

(Grille des sévérités et processus support : [05-recette-golive-mco.md](../05-recette-golive-mco.md).)

**Réversibilité** — à préparer dès l'avant-vente, c'est une question systématique des DSI :
- export complet des données du client dans un **format ouvert documenté** (CSV/JSON +
  dictionnaire de données) + restitution des documents (arborescence native) ;
- délai de restitution (ex. 30 jours après demande), assistance optionnelle facturable ;
- **destruction certifiée** des données (prod + sauvegardes à l'expiration de leur
  rétention) avec attestation écrite ;
- (voir aussi l'offboarding des connexions : [connexions §8](connexions-et-authentification.md)).

## 8. On-premise : cadrage spécifique

### 8.1 Prérequis techniques types (à adapter par produit, joindre au devis)

| Élément | Prérequis indicatif |
|---|---|
| Serveur | VM dédiée — 4 vCPU, 16 Go RAM, 100 Go SSD (à dimensionner selon volumétrie) |
| OS | Linux (Debian/Ubuntu LTS, distribution supportée) ou Windows Server selon produit ; **Docker/Compose recommandé** (standardise l'installation et les mises à jour) |
| Base de données | PostgreSQL fourni dans la pile / SQL Server client (préciser qui porte la licence) |
| Réseau | HTTPS interne (certificat fourni par le client), accès sortant vers nos dépôts de mise à jour et notre supervision (URL/IP listées) |
| Sauvegardes | **À la charge du client** (procédure fournie) — dump quotidien + fichiers |
| Accès télémaintenance | VPN ou bastion **fourni par le client**, comptes nominatifs Synappli, MFA (cf. [connexions §6](connexions-et-authentification.md)) |

### 8.2 Matrice de responsabilités on-premise (à signer avec le contrat)

| Tâche | Synappli | Client |
|---|---|---|
| Installation initiale, configuration applicative | **R** | assiste |
| Matériel, OS, patching système, antivirus | | **R** |
| Sauvegardes + tests de restauration | procédure fournie | **R** |
| Supervision système (disque plein, etc.) | (option sonde) | **R** |
| Mises à jour applicatives | **R** (via télémaintenance, planifiées) | ouvre l'accès |
| Sécurité réseau interne, exposition éventuelle | conseil | **R** |
| Support applicatif | **R** | N1 interne souhaité |

⚠️ Sans engagement écrit du client sur les lignes « client », refuser le on-premise ou
vendre l'option d'infogérance. Un serveur client sans sauvegarde testée = sinistre assuré.

## 9. Dimensionnement et coûts (aide au chiffrage)

À estimer au cadrage pour choisir l'offre et anticiper la croissance :

- utilisateurs actifs simultanés (≠ comptes) ;
- volumétrie documentaire : la GMAO (photos d'interventions) et l'ISO 9001 (documents)
  génèrent l'essentiel du stockage — compter en dizaines de Go/an pour un site industriel
  actif ; prévoir quotas et politique de purge/archivage au contrat ;
- flux : fréquence × volume des imports (impact jobs/stockage des journaux) ;
- rétention des sauvegardes dérogatoire éventuelle.

## 10. Checklist d'ouverture d'un environnement client

- [ ] Choix du modèle validé (mutualisé/dédié/on-prem) et reflété au contrat
- [ ] Tenant/base créé, isolation vérifiée
- [ ] URL + certificat en place (`recette-<client>…` puis `<client>…`)
- [ ] Comptes admin initiaux créés (transmis via canal sécurisé), MFA activé
- [ ] Sauvegardes actives et **vérifiées** sur ce tenant (restauration d'essai)
- [ ] Supervision et alerting actifs (sonde, jobs)
- [ ] SSO configuré si prévu (test avec un compte pilote client)
- [ ] Paramétrage de rétention/purge conforme au contrat
- [ ] Entrées créées : DAT (§2 environnements), registre des connexions, page de statut si dédié
- [ ] Environnement de recette : bandeau « RECETTE » + plan de purge en fin de projet
