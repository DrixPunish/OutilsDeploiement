# Catalogue d'intégration — Annuaire, identité et autres briques du SI client

> **Objet** : compléter les catalogues [ERP](catalogue-erp.md) et
> [SIRH/Paie](catalogue-sirh-paie.md) avec le reste du SI que nos applications
> rencontrent : annuaire/SSO, messagerie, GED, BI, CRM, informatique industrielle,
> middleware. Pour chaque brique : quand c'est utile, comment s'y prendre, quoi demander.

---

## 1. Annuaire & identité (SSO, provisioning) — l'intégration n°1

C'est la demande la plus fréquente des DSI, et celle qui améliore le plus l'adoption
(pas de mot de passe supplémentaire) et la sécurité (départs = accès coupés).

### 1.1 Ce que notre produit doit savoir faire (socle cible)

| Capacité | Standard | Usage |
|---|---|---|
| SSO | **OIDC** (OpenID Connect) et **SAML 2.0** | Authentification déléguée au client |
| Provisioning | **SCIM 2.0** et/ou création **just-in-time** à la 1re connexion | Création/désactivation automatique des comptes |
| Mapping des rôles | Groupes/claims → rôles applicatifs | Éviter la double administration |
| Mixte | SSO **et** comptes locaux simultanés | Intérimaires, externes, comptes de secours |

> Un compte de secours local (« break glass ») administrateur, MFA activé, doit toujours
> exister : si le SSO client tombe, on doit pouvoir entrer.

### 1.2 Fournisseurs d'identité courants

| IdP | Où on le voit | Intégration | Notes |
|---|---|---|---|
| **Microsoft Entra ID** (ex-Azure AD) | Partout où il y a Microsoft 365 — cas ultra-majoritaire en PME/ETI FR | OIDC/SAML (enterprise app dans le tenant client), SCIM, Graph API pour lire groupes/utilisateurs | Prévoir le **consentement administrateur** ; documenter pas-à-pas pour la DSI (redirect URIs, claims) |
| **Active Directory on-prem seul** | Industriels sans cloud | Pas d'accès direct depuis notre SaaS : passer par Entra ID (souvent déjà synchronisé via Entra Connect), par ADFS (SAML), ou LDAPS via agent local si produit on-premise | Interroger la DSI : « votre AD est-il synchronisé avec Entra ID ? » débloque presque toujours |
| **Google Workspace** | TPE/startups, certaines associations | OIDC/SAML, Directory API | |
| **Okta / Keycloak / autres** | ETI équipées IAM, secteur public (Keycloak) | OIDC/SAML standards | Keycloak = aussi notre option pour fédérer côté Synappli |
| **LemonLDAP::NG / Agents publics** | Secteur public FR | SAML/OIDC | Exigences RGAA/sécurité souvent associées |

### 1.3 Questions à poser

- [ ] Quel IdP ? Tenant unique ou multiple (groupe) ? Qui peut créer l'« enterprise app » ?
- [ ] Tous les futurs utilisateurs ont-ils un compte annuaire **et une licence/mail** ?
      (ouvriers, intérim → souvent non → stratégie mixte)
- [ ] Groupes existants utilisables pour les rôles ? Qui les maintient ?
- [ ] MFA imposé ? Accès conditionnel (localisations, appareils) qui pourrait bloquer nos accès ?
- [ ] Processus arrivées/départs : qui déclenche quoi ?

## 2. Messagerie & notifications

Nos applications envoient des notifications (relances d'actions, OT, validations…).

| Option d'envoi | Quand | Points d'attention |
|---|---|---|
| **Envoi par Synappli** depuis notre domaine (ex. `notifications@synappli-mail.fr`) | Défaut, zéro config client | Soigner SPF/DKIM/DMARC de **notre** domaine d'envoi ; nom d'expéditeur explicite (« GMAO Client X ») ; gérer les bounces |
| **Relais SMTP du client** ou envoi « au nom de » son domaine | Exigence d'image ou de filtrage interne | Le client doit autoriser (SPF/DKIM délégué, connecteur M365) ; support M365 : envoi via Graph API/SMTP OAuth2 — la config vit chez le client, la **documenter** dans le DAT |
| **Webhooks Teams/Slack** | Notifications d'équipe (ex. canal maintenance) | Simple, apprécié ; URL de webhook = secret à mettre au coffre |

À cadrer : qui reçoit quoi (grille notifications du cadrage), digest vs temps réel, et le
**domaine d'envoi** (sinon premier ticket du déploiement = « vos mails arrivent en spam »).
Mails entrants (créer une demande par mail) : adresse dédiée par client + traitement —
à traiter comme un flux (fiche FLX).

## 3. GED & documents

| Système | Intégration | Cas d'usage |
|---|---|---|
| **SharePoint Online / OneDrive** | Microsoft Graph API (app registration, permissions Sites.Selected de préférence) | ISO 9001 : documents restant dans SharePoint, liés/indexés chez nous ; export des éditions |
| **Serveur de fichiers on-prem (SMB)** | Pas d'accès direct depuis le SaaS → agent local, ou dépôt SFTP planifié | Reprise de plans machines (GMAO), archives |
| **GED métier (Zeendoc, DocuWare, Alfresco…)** | API REST selon produit | Liens croisés, dépôt des PDF générés (DUERP signé…) |

Question de cadrage clé (ISO 9001) : **la GED reste-t-elle maître des documents** (nous ne
gérons que le circuit qualité + liens) ou migre-t-on les documents chez nous ? Trancher au
cadrage, jamais pendant la recette.

## 4. BI & reporting

Quand le client veut consolider nos données dans **son** décisionnel (Power BI dans 80 %
des cas) :

1. **Exports planifiés** (CSV/Excel déposés ou envoyés) — simple, suffisant pour un
   reporting mensuel.
2. **API de notre application** (lecture) consommée par Power BI / l'ETL du client —
   fournir la doc API + un jeton dédié lecture seule, périmétré au client.
3. **Accès direct à une base répliquée en lecture** (instance dédiée/on-prem uniquement,
   jamais la base de prod mutualisée).

À poser : quels indicateurs, quelle fraîcheur, qui construit les rapports ? — sinon la
demande BI réapparaît en réserve de recette.

## 5. CRM & relation client (utile ISO 9001 / réclamations)

| CRM | Intégration |
|---|---|
| **Salesforce** | REST/Bulk API, OAuth2 (connected app) ; événements plateforme si temps réel |
| **HubSpot** | API REST (private app token) |
| **Dynamics 365 Sales** | Dataverse Web API, OAuth2 Entra ID |
| **Petits CRM FR (Sellsy, noCRM…)** | API REST généralement disponibles |

Cas type : une réclamation client créée dans le CRM ouvre une non-conformité chez nous
(webhook ou interrogation périodique), le statut remonte au CRM à la clôture.

## 6. Informatique industrielle (surtout GMAO)

| Source | Intégration | Usage |
|---|---|---|
| **Supervision/SCADA, MES** | **OPC UA** (via passerelle/agent local), export base historian (PI System, InfluxDB…), ou fichiers déposés | Compteurs machines → déclenchement du préventif ; alarmes → création d'OT |
| **Automates (Modbus, etc.)** | Jamais en direct depuis le SaaS : passerelle locale (agent, box IoT) qui pousse en HTTPS sortant | Relevés de compteurs |
| **Capteurs IoT (vibration, température)** | MQTT → broker → webhook/API vers nous | Maintenance conditionnelle |

Règles : le monde OT est cloisonné (à juste titre) — le pattern accepté est **une
passerelle côté client qui pousse en sortant** vers notre API (jamais de flux entrant vers
l'atelier). Commencer simple : un dépôt de fichier de compteurs quotidien suffit souvent à
lancer le préventif ; l'IoT temps réel vient en phase 2.

## 7. Comptabilité (au-delà de l'ERP)

- Export d'**écritures** (coûts de maintenance, provisions) au format du logiciel compta
  (souvent via fichier normé du logiciel, ex. formats d'import Sage/Cegid/Quadra) ;
  valider un échantillon avec le cabinet/DAF.
- Export **FEC** côté client = source possible pour initialiser des référentiels
  analytiques (axes, comptes) au cadrage.

## 8. Middleware / iPaaS / ETL

Quand le client possède déjà une plateforme d'intégration, **s'y brancher** plutôt que de
multiplier les flux point à point :

| Outil | Positionnement |
|---|---|
| **Talend, SSIS, Azure Data Factory** | ETL d'entreprise — la DSI construit le flux, nous fournissons API/SFTP + specs |
| **Azure Logic Apps / Power Automate** | Très courant avec M365 ; bien pour des flux simples pilotés par le client |
| **Make, Zapier, n8n** | PME ; rapide pour du léger — attention à la robustesse et à la localisation des données |
| **ESB/API management interne** (Boomi, MuleSoft, SAP CPI, Apigee…) | GC/ETI : passage obligé imposé par la DSI — prévoir leurs délais |

Notre position par défaut : **nous exposons/consommons des interfaces documentées et
stables** (API, SFTP) ; la logique d'orchestration appartient de préférence à la
plateforme du client quand elle existe — sinon nous portons le connecteur et l'assumons
au contrat (supervision comprise).

## 9. Récapitulatif : qui fournit quoi

| Brique | Le client fournit | Synappli fournit |
|---|---|---|
| SSO | Enterprise app dans son IdP, groupes | Métadonnées/redirect URIs, doc pas-à-pas, mapping rôles |
| SIRH/paie | Export ou accès API + contact opérateur | Format pivot, SFTP, import supervisé |
| ERP | Compte technique, vues/WS, sandbox | Connecteur, fiche de flux, supervision |
| Messagerie | (option) connecteur/délégation domaine | Envoi conforme SPF/DKIM, gestion bounces |
| BI | Outil BI et rapports | API lecture/exports + doc |
| OT/industriel | Passerelle locale, extractions | Endpoint d'ingestion + format |
