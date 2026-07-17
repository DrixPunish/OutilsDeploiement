# Dossier de cadrage — MODÈLE

> **Mode d'emploi** : copier ce fichier dans l'espace projet du client
> (`CLIENT-XXXX/01-cadrage/`), remplir toutes les sections, supprimer les aides en
> citation (`>`). Ce document est **LE** référentiel du projet : ce qui n'y figure pas
> n'est pas au périmètre. Il est signé via le PV de cadrage (§13) et ensuite gelé —
> toute modification passe par une demande de changement.

| | |
|---|---|
| **Client** | |
| **Produit(s) / modules** | ex. GMAO + module stocks |
| **Chef de projet Synappli** | |
| **Chef de projet client** | |
| **Version du document** | v0.1 |
| **Statut** | En rédaction / En relecture client / **Validé (PV du JJ/MM/AAAA)** |

**Historique des versions**

| Version | Date | Auteur | Modifications |
|---|---|---|---|
| v0.1 | | | Création |

---

## 1. Contexte et objectifs

> 5 à 10 lignes : activité du client, situation actuelle (outil remplacé ? Excel ?
> papier ?), déclencheur du projet (obligation réglementaire, audit, croissance…).

**Objectifs mesurables** (serviront de critères de succès au bilan) :

| # | Objectif | Indicateur de succès | Cible |
|---|----------|----------------------|-------|
| O1 | ex. Fiabiliser le suivi des actions correctives | % d'actions soldées dans les délais | > 80 % à 6 mois |
| O2 | | | |

## 2. Périmètre

### 2.1 Périmètre organisationnel

| Élément | Valeur |
|---|---|
| Entités juridiques concernées | |
| Sites / établissements | (liste + effectifs par site) |
| Langues requises | FR / EN / … |
| Nombre d'utilisateurs (par profil) | ex. 5 admins, 40 contributeurs, 200 consultation |
| Fuseaux horaires | |

### 2.2 Périmètre fonctionnel

> Lister les modules/fonctions **inclus** ET **exclus**. L'exclu explicite évite 80 %
> des malentendus de recette.

**Inclus** :
- …

**Exclus (hors périmètre)** :
- …

### 2.3 Phasage éventuel

> ex. Lot 1 : site de Colmar ; Lot 2 : déploiement groupe. Sinon : « déploiement en un lot ».

## 3. Organisation du projet

> Reprendre les rôles définis dans le [processus de déploiement](../01-processus-deploiement.md) §4.

| Rôle | Nom | Entité | Mail / tél. | Disponibilité |
|---|---|---|---|---|
| Sponsor client | | | | |
| CP client | | | | ex. 1 j/sem. |
| Référent métier — … | | | | |
| Contact DSI | | | | |
| Référent données | | | | |
| CP Synappli | | | | |
| Consultant Synappli | | | | |
| Référent technique Synappli | | | | |

**Planning macro** (jalons) :

| Jalon | Date cible |
|---|---|
| PV de cadrage | |
| Environnement paramétré | |
| Début de recette | |
| PV VABF | |
| Formation | |
| Mise en production | |
| PV VSR (fin de projet) | |

## 4. Exigences fonctionnelles

> Une ligne par exigence, formulée du point de vue du besoin (« L'application doit… »).
> Priorité MoSCoW : M = Must (indispensable), S = Should (important), C = Could
> (souhaitable), W = Won't (explicitement hors périmètre).
> Couverture : **STD** = standard produit, **PAR** = paramétrage, **SPE** = développement
> spécifique (→ chiffrage), **NC** = non couvert (arbitrage nécessaire).

| ID | Exigence | Priorité | Couverture | Commentaire / référence atelier |
|---|---|---|---|---|
| EXG-001 | | M | STD | |
| EXG-002 | | S | PAR | |
| EXG-003 | | M | SPE | → spec SPE-001 |

**Développements spécifiques retenus** (récapitulatif — chaque SPE fait l'objet d'une
spécification d'une page validée avant développement) :

| ID | Description | Charge estimée | Statut |
|---|---|---|---|
| SPE-001 | | | À spécifier |

## 5. Règles métier

> Le cœur de l'anti-aller-retour : chaque règle est énoncée SANS ambiguïté, avec un
> **exemple chiffré**, sa source (qui l'a donnée) et sa validation. Une règle non
> illustrée par un exemple n'est pas une règle validée.

| ID | Règle | Exemple concret | Source (atelier/personne) | Validée le |
|---|---|---|---|---|
| RM-001 | ex. Une action dont l'échéance est dépassée de plus de 7 jours passe au statut « En retard » et notifie le responsable + son N+1 | Action au 01/03 non soldée → le 09/03 : statut « En retard », mail à J. Dupont et M. Martin | Atelier n°2 — Mme X | |
| RM-002 | ex. Cotation du risque = Gravité (1–4) × Fréquence (1–4) ; risque « prioritaire » si ≥ 9 | G3 × F3 = 9 → prioritaire | | |

## 6. Structure organisationnelle et référentiels

> Ce qui structure l'application : à recueillir tel quel (fichiers sources en annexe).

- **Organigramme / arborescence** retenue dans l'application (sites → services → équipes,
  ou processus, ou lignes de production selon le produit) : *schéma ou tableau*.
- **Référentiels à initialiser** (listes de valeurs) :

| Référentiel | Source (fichier / système) | Volumétrie | Responsable client |
|---|---|---|---|
| ex. Unités de travail | Export SIRH | 45 | |
| ex. Familles d'équipements | Fichier Excel maintenance | 12 | |

## 7. Utilisateurs, rôles et habilitations

> Remplir la grille d'habilitations : une colonne par rôle applicatif, une ligne par
> fonction. C = Créer, L = Lire, M = Modifier, S = Supprimer, V = Valider, — = aucun droit.

| Fonction \ Rôle | Administrateur | Responsable [métier] | Contributeur | Consultation |
|---|---|---|---|---|
| ex. Créer une action | C L M S | C L M | C L M (les siennes) | L |
| ex. Valider une clôture | V | V | — | — |
| Paramétrage | C L M S | — | — | — |

- **Provenance des comptes** : création manuelle / import fichier / SSO avec provisioning
  (voir §9 et [connexions](../03-technique/connexions-et-authentification.md)).
- **Règle d'attribution des rôles** : ex. par groupe d'annuaire, par service…
- **Arrivées / départs** : qui gère, selon quel processus ?

## 8. Données

### 8.1 Reprise de données

> Détail méthodologique : [reprise-de-donnees.md](reprise-de-donnees.md). Résumer ici.

| Donnée | Source | Volumétrie | Profondeur d'historique | Responsable nettoyage |
|---|---|---|---|---|
| ex. Équipements | ERP Sage 100 | 1 200 | N/A | Client |
| ex. Historique interventions | Excel | 8 000 lignes | 3 ans | Client |

### 8.2 Données de fonctionnement

- Catégories de données personnelles traitées : *(voir [04-securite-rgpd.md](../04-securite-rgpd.md))*
- Durées de conservation demandées : …
- Volumétrie prévisionnelle (documents, photos, lignes/an) : …

## 9. Intégrations avec le SI du client

> Une ligne par flux ; chaque flux fait l'objet d'une
> [fiche de flux détaillée](../modeles/fiche-flux-integration.md) référencée ici.
> S'appuyer sur les catalogues : [ERP](../03-technique/catalogue-erp.md),
> [SIRH / Paie](../03-technique/catalogue-sirh-paie.md),
> [Annuaire & autres SI](../03-technique/catalogue-annuaire-si.md).

| ID | Flux | Système client (éditeur, version) | Sens | Fréquence | Fiche |
|---|---|---|---|---|---|
| FLX-001 | ex. Référentiel salariés | Silae (via cabinet X) | Client → Synappli | Quotidien | FLX-001-salaries.md |
| FLX-002 | ex. SSO utilisateurs | Microsoft Entra ID | — | Temps réel | FLX-002-sso.md |
| FLX-003 | ex. Pièces détachées & stocks | Sage 100 V16 | Client → Synappli | Toutes les 4 h | FLX-003-stocks.md |

**Fiche de connexion DSI** : envoyée le … / reçue le … / validée le …
(→ [modèle](../modeles/fiche-connexion-dsi.md))

## 10. Exigences non fonctionnelles

| Thème | Exigence |
|---|---|
| Hébergement | SaaS mutualisé / SaaS dédié / on-premise → justification (voir [hébergement](../03-technique/hebergement.md)) |
| Disponibilité attendue | ex. heures ouvrées, SLA contractuel 99,5 % |
| Performances / volumétrie | ex. 200 utilisateurs simultanés, 50 000 équipements |
| Mobile / hors-ligne | ex. techniciens en atelier sans Wi-Fi → mode hors-ligne requis ? |
| Accessibilité / navigateurs | navigateurs supportés, RGAA si exigé |
| Sécurité | MFA, SSO, exigences de la charte DSI (questionnaire reçu O/N) |
| Réglementaire | ex. DUERP : conformité C. trav. R4121 ; agroalim : traçabilité |
| Sauvegarde / réversibilité | attentes spécifiques au-delà du standard |

## 11. Contraintes et hypothèses

**Contraintes** : dates impératives (audit, échéance réglementaire), fenêtres de gel côté
client (clôture comptable, saison haute), budget, ressources.

**Hypothèses** (si elles tombent, le planning tombe — les écrire ici les rend opposables) :
- ex. La DSI fournit la sandbox Sage avant le …
- ex. Les fichiers de reprise nettoyés sont livrés avant le …

## 12. Risques identifiés

| Risque | Probabilité | Impact | Parade | Porteur |
|---|---|---|---|---|
| | | | | |

## 13. Validation — PV de cadrage

Le présent dossier (version ___) constitue le périmètre de référence du projet.
Toute évolution ultérieure suivra le processus de gestion des demandes de changement.

| | Client | Synappli |
|---|---|---|
| Nom, fonction | | |
| Date | | |
| Signature | | |

**Réserves éventuelles** (points restant à trancher, avec date limite et porteur) :

| # | Réserve | Porteur | Échéance |
|---|---|---|---|
| | | | |
