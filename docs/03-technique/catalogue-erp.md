# Catalogue d'intégration — ERP

> **Objet** : pour chaque ERP couramment rencontré chez nos clients, connaître **avant le
> cadrage** les options d'intégration réalistes, les prérequis à demander à la DSI et les
> pièges. À utiliser avec la [fiche de flux](../modeles/fiche-flux-integration.md) et la
> [gestion des connexions](connexions-et-authentification.md).
>
> ⚠️ **Avertissement** : les capacités dépendent fortement de la **version**, de l'édition
> et des **licences** détenues par le client. Les informations ci-dessous sont un point de
> départ éprouvé, à **valider systématiquement avec la DSI et/ou l'intégrateur ERP du
> client** au cadrage (c'est une question de la [fiche connexion DSI](../modeles/fiche-connexion-dsi.md)).

---

## 1. Ce qu'on échange typiquement avec un ERP (par produit Synappli)

| Produit | Données lues depuis l'ERP | Données écrites vers l'ERP (plus rare) |
|---|---|---|
| **GMAO** | Articles/pièces détachées, stocks & emplacements, fournisseurs, commandes d'achat, immobilisations/équipements, centres de coût | Demandes d'achat, sorties de stock, temps/coûts d'intervention |
| **ISO 9001** | Fournisseurs (évaluation), articles, lots (traçabilité NC), clients (réclamations) | Blocage fournisseur (rarement automatisé — souvent notification) |
| **Pilotaction** | Axes analytiques / centres de coût, indicateurs de gestion | — |
| **DUERP** | (rarement l'ERP ; plutôt le SIRH → voir [catalogue SIRH/Paie](catalogue-sirh-paie.md)) | — |

Règle de cadrage : définir pour chaque donnée **le système maître** (en général l'ERP est
maître sur articles/stocks/fournisseurs ; la GMAO est maître sur les interventions). On ne
fait jamais de double maîtrise.

## 2. Tableau récapitulatif

| ERP | Cible marché | Voies d'intégration principales | Authentification | Environnement de test |
|---|---|---|---|---|
| SAP S/4HANA / ECC | Grands comptes, ETI | OData/REST, BAPI/RFC, IDoc, middleware (CPI/PI) | OAuth2 (cloud), compte technique + SNC (on-prem) | Oui (DEV/QAS) |
| SAP Business One | PME | Service Layer (REST/OData), DI API | Compte B1 dédié | Base de test |
| Sage 100 | PME France | Objets Métiers (COM), lecture SQL Server, imports/exports fichiers | Compte SQL / licence OM | Copie de base |
| Sage X3 | ETI industrie/négoce | Web services SOAP & REST, modèles d'import/export | Compte X3 dédié | Dossier de test |
| Cegid (XRP Flex, Quadra, Loop…) | PME → ETI | API REST (selon produit), échanges fichiers | OAuth2 / clés selon produit | Selon produit |
| Microsoft Dynamics 365 BC | PME/ETI | API REST/OData v4, webhooks, extensions AL | OAuth2 Entra ID (app registration) | Sandbox native |
| Microsoft Dynamics 365 F&O | ETI/GC | OData, Data Management Framework, Dataverse | OAuth2 Entra ID | Sandbox |
| EBP | TPE/PME France | Imports/exports fichiers, lecture SQL, SDK selon gamme | Compte SQL / local | Copie de base |
| Divalto Infinity | PME/ETI industrie & négoce | Web services, échanges fichiers, via intégrateur | Compte dédié | Dossier de test |
| Odoo | TPE → ETI | API XML-RPC/JSON-RPC, modules Python | Clé API par utilisateur | Base de staging |
| Oracle NetSuite | ETI international | REST/SuiteQL, SuiteTalk SOAP, RESTlets | OAuth2 / Token-Based Auth | Compte sandbox (option payante) |
| Autres FR (Sylob, Proginov, Wavesoft, Axelor…) | PME industrie | Variable : WS, fichiers, SQL | Variable | Variable |

---

## 3. Fiches détaillées

### 3.1 SAP

**Identifier d'abord le produit réel** : « on a SAP » peut vouloir dire S/4HANA (cloud ou
on-premise), ECC 6 (ancienne génération, encore très répandu), ou Business One (PME) —
les approches n'ont rien à voir.

#### SAP S/4HANA et ECC

- **Voies d'intégration** (de la plus moderne à la plus ancienne) :
  - **API OData / REST** : S/4HANA expose des centaines d'API standard (catalogue public
    « SAP Business Accelerator Hub », api.sap.com) — ex. lecture des articles
    (`API_PRODUCT`), stocks, ordres de maintenance PM. C'est la voie à privilégier si le
    client est sur S/4HANA.
  - **BAPI / RFC** : appels de fonctions métiers (ex. `BAPI_MATERIAL_GET*`), utilisables
    via les connecteurs SAP (.NET Connector, JCo) — classique sur ECC. Nécessite un
    compte technique et souvent l'accord de l'équipe Basis.
  - **IDoc** : messages asynchrones type EDI (ex. MATMAS pour les articles) — robuste
    pour du batch d'ERP vers l'extérieur, historique de rejeu intégré côté SAP.
  - **Fichiers** : jobs ABAP d'extraction planifiés déposés sur un SFTP — la voie la plus
    simple à faire accepter, souvent suffisante pour nos besoins (référentiels, stocks).
  - **Middleware client** : beaucoup de clients SAP imposent le passage par leur
    plateforme d'intégration (SAP Integration Suite/CPI, ex-PI/PO, ou un ESB tiers) :
    dans ce cas nous consommons/exposons une interface convenue avec leur équipe
    intégration, pas SAP directement.
- **Authentification** : compte technique dédié (`svc-synappli`) avec rôles limités aux
  objets nécessaires ; OAuth2 sur les API cloud ; certificats/SNC possibles on-prem.
- **Points d'attention** :
  - **Licences « accès indirect » (Digital Access)** : l'accès aux données SAP par une
    application tierce peut avoir un impact de licence côté client. Ce n'est pas notre
    contrat, mais **le signaler au client** au cadrage (qu'il valide avec son commercial
    SAP) évite un blocage tardif.
  - **Jamais d'accès direct à la base** (HANA/Oracle) : non supporté, refusé par les DSI.
  - Gouvernance lourde : compter des **délais** (création de compte, transport entre
    mandants DEV→QAS→PRD). Intégrer ces délais au planning dès le cadrage.
  - Si le client utilise **SAP PM/EAM** (maintenance) : clarifier le partage GMAO/SAP
    (qui gère les OT ? souvent : GMAO Synappli pour l'atelier, remontée des coûts vers SAP).
- **Environnements** : demander l'accès au mandant de qualité (QAS) pour les tests.

#### SAP Business One (PME)

- **Service Layer** : API REST/OData moderne (sur HANA, et versions récentes SQL) — voie
  recommandée : CRUD sur articles, stocks, commandes, partenaires.
- **DI API** (COM) : historique, nécessite d'être exécuté près du serveur ; **B1if**
  (integration framework) pour des scénarios orchestrés.
- Base SQL Server ou HANA : la lecture SQL directe se voit sur le terrain, mais préférer
  le Service Layer (supporté, stable entre versions).
- Auth : utilisateur B1 dédié (consomme une licence — à vérifier avec le partenaire B1).

### 3.2 Sage (France)

« Sage » recouvre des produits très différents ; les plus fréquents chez nos clients :

#### Sage 100 (gestion commerciale, comptabilité — PME France)

- Architecture : client/serveur Windows, base **SQL Server** ; existe en version hébergée.
- **Voies d'intégration** :
  - **Objets Métiers (OM)** : bibliothèque COM officielle pour lire/écrire proprement
    (documents de vente/achat, articles, stocks, écritures). Nécessite une **licence
    spécifique** et un poste/serveur Windows où s'exécute notre connecteur. Voie
    recommandée pour **écrire** dans Sage.
  - **Lecture SQL directe** : très répandue pour **lire** (articles `F_ARTICLE`, stocks,
    tiers) — demander un **compte SQL en lecture seule** sur des **vues** dédiées créées
    avec l'intégrateur Sage. **Ne jamais écrire en SQL direct** (intégrité applicative).
  - **Imports/exports paramétrables** natifs (formats texte définis dans Sage) +
    planification : la voie simple pour du batch.
  - Selon millésime, des **API** éditeur existent (offres connectées Sage) : à vérifier
    avec le partenaire Sage du client.
- Auth : compte SQL dédié lecture seule ; compte Sage pour les OM.
- Points d'attention : versions (V15/V16/V17…) et vocabulaire de tables stables mais à
  confirmer ; l'**intégrateur Sage local** du client est un allié — l'impliquer tôt ;
  planifier les impacts de montée de version Sage sur nos vues/flux.

#### Sage X3 (ETI industrie/négoce)

- **Web services SOAP** (historiques) et **REST** (versions récentes) publiés depuis X3 :
  on expose côté X3 des objets ou des points d'entrée 4GL, consommés par notre
  application. Le paramétrage des web services est fait par l'intégrateur X3 du client.
- **Modèles d'import/export** natifs (fichiers plats planifiés) : robustes pour les
  référentiels et mouvements.
- Auth : compte X3 dédié ; dossiers (folders) de test disponibles chez la plupart des clients.
- Attention aux licences web services (nombre de sessions) côté client.

#### Sage Business Cloud / autres

- Gammes cloud TPE (compta/facturation) : **API REST publiques** documentées sur le
  portail développeur Sage (OAuth2). Peu fréquent dans notre cible, mais simple.
- **Sage Paie** : voir [catalogue SIRH/Paie](catalogue-sirh-paie.md).

### 3.3 Cegid

Groupe multi-produits — identifier lequel :

- **Cegid XRP Flex** (ERP cloud PME/ETI) : plateforme moderne avec **API REST/OData
  contractuelles** et webhooks ; comptes API dédiés. Bon terrain d'intégration.
- **Cegid Quadra** (compta, très présent via les cabinets) : échanges **fichiers**
  (formats ASCII Quadra) éprouvés ; API selon offres récentes (Cegid Loop). Souvent le
  cabinet comptable est dans la boucle.
- **Cegid XRP Ultimate / autres lignes** : capacités d'API variables — passer par le
  contact Cegid du client.
- **RH/Paie (Cegid Talent, Cegid Payroll…)** : voir [catalogue SIRH/Paie](catalogue-sirh-paie.md).

### 3.4 Microsoft Dynamics 365

#### Business Central (PME/ETI — très courant en remplacement de Navision)

- **API REST/OData v4 standard** (entités : items, inventory, vendors, purchase orders…)
  + **API custom** via extensions AL si besoin ; **webhooks** pour la notification de
  changements.
- Auth : **OAuth2 sur Microsoft Entra ID** — app registration dans le tenant du client,
  consentement admin, client credentials. Prérequis à mettre dans la fiche connexion DSI.
- **Sandbox natives** faciles à créer : exiger les tests dessus.
- Versions on-premise : mêmes API en général, mais exposition réseau à organiser (souvent
  via passerelle/reverse proxy du client).

#### Finance & Operations (ETI/GC)

- **OData** sur les data entities, **Data Management Framework** (imports/exports batch),
  intégration via **Dataverse**/Power Platform (dual-write). Auth Entra ID identique.
- Gouvernance proche de SAP (environnements, équipe intégration) : prévoir les délais.

### 3.5 EBP (TPE/PME France)

- Gamme **Open Line** : base **SQL Server** locale ou hébergée.
- Voies réalistes : **imports/exports CSV natifs** (planifiables), **lecture SQL** via
  compte dédié (mêmes précautions que Sage 100 : vues, lecture seule), SDK/COM sur
  certaines gammes. Pas d'API REST généralisée : prévoir du **fichier + SFTP** par défaut.
- Client type : petite structure sans DSI → passer par le revendeur EBP local.

### 3.6 Divalto (PME/ETI industrie & négoce — France)

- **Divalto Infinity** : ERP français fréquent en industrie. Intégration via **web
  services** exposés par l'ERP et/ou **échanges de fichiers** ; les développements côté
  Divalto passent quasi systématiquement par **l'intégrateur Divalto du client**.
- À cadrer tôt : qui développe quoi côté ERP, délais et coûts de l'intégrateur (souvent le
  chemin critique du flux).

### 3.7 Odoo

- **API externe XML-RPC / JSON-RPC** : accès complet au modèle (read/search/create/write)
  — simple et bien documentée. Auth par **clé API** liée à un utilisateur dédié.
- Odoo **on-premise / Odoo.sh** : possibilité de modules custom côté client ;
  **Odoo Online (SaaS)** : pas de module serveur custom → tout passe par l'API.
- Attention aux **versions** (une par an) : noter la version au cadrage ; le nom des
  champs/modèles peut évoluer.

### 3.8 Oracle NetSuite (ETI, groupes internationaux)

- **REST API** (records + **SuiteQL** pour requêter), **SuiteTalk** SOAP, **RESTlets**
  (endpoints custom en SuiteScript) pour les besoins non couverts.
- Auth : **OAuth2** ou Token-Based Authentication ; rôles/permissions fins à faire
  configurer par l'admin NetSuite du client.
- **Sandbox** : module payant — vérifier que le client en dispose.

### 3.9 Autres ERP rencontrés en France (industrie/PME)

| ERP | Note d'intégration |
|---|---|
| **Sylob** (Forterro) | ERP industrie PME ; échanges via web services/fichiers selon version — passer par Sylob ou l'intégrateur |
| **Proginov** | ERP + paie ; web services selon modules, échanges fichiers courants |
| **Wavesoft** | PME ; base SQL Server, imports/exports natifs, lecture SQL possible |
| **Axelor** | Open source moderne ; API REST complète |
| **Infor (M3, LN)** | GC/ETI ; passer par la plateforme **ION API** du client |
| **Fitnet, Karlia, Sellsy…** (gestion TPE SaaS) | API REST publiques généralement disponibles |

---

## 4. Questions à poser à la DSI pour TOUT ERP (checklist cadrage)

- [ ] Produit exact, **édition et version** ? Hébergé où (on-prem / cloud éditeur / infogéré) ?
- [ ] Qui est **l'intégrateur** / le partenaire ERP ? Peut-il être dans la boucle du projet ?
- [ ] Existe-t-il un **environnement de test** (sandbox, dossier, mandant) avec des données représentatives ?
- [ ] Quelles **voies d'intégration sont déjà utilisées** par d'autres applications ? (réutiliser ce qui marche)
- [ ] Contraintes de **licence** pour un accès tiers (accès indirect SAP, licence Objets Métiers Sage, sessions web services X3…) ?
- [ ] Comment obtenir un **compte technique** dédié moindre privilège ? Délai ?
- [ ] Fenêtres de **maintenance/gel** de l'ERP (clôtures, montées de version planifiées) ?
- [ ] Une **montée de version ERP** est-elle prévue pendant notre projet ? (si oui : risque majeur à tracer)
- [ ] Volumétrie des données concernées et fréquence de rafraîchissement acceptable ?
- [ ] Qui supervise les flux côté client et qui prévenir en cas d'échec ?

## 5. Patterns recommandés par défaut

À capacités égales, notre ordre de préférence (justification dans
[connexions-et-authentification.md](connexions-et-authentification.md)) :

1. **API officielle de l'éditeur** (REST/OData) avec compte technique dédié ;
2. **Export fichier planifié → SFTP → import** : simple, robuste, accepté partout —
   parfait pour référentiels et stocks (fraîcheur h-1 à j-1 suffisante) ;
3. **Lecture SQL sur vues dédiées** (ERP Windows/SQL Server on-prem type Sage/EBP) —
   lecture seule strictement ;
4. **Web services paramétrés par l'intégrateur** (X3, Divalto…) ;
5. En dernier recours : ressaisie assistée / import manuel périodique (à assumer
   explicitement dans le dossier de cadrage).
