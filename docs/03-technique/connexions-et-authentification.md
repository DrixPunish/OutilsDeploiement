# Gestion des connexions et de l'authentification

> **Objet** : règles Synappli pour établir, sécuriser et exploiter dans la durée les
> connexions entre nos applications et le SI des clients — quel pattern choisir, comment
> gérer comptes techniques et secrets, comment rendre les flux robustes et gouvernés.
> Documents liés : catalogues [ERP](catalogue-erp.md) / [SIRH-Paie](catalogue-sirh-paie.md) /
> [Annuaire & SI](catalogue-annuaire-si.md), [fiche de flux](../modeles/fiche-flux-integration.md),
> [fiche connexion DSI](../modeles/fiche-connexion-dsi.md).

---

## 1. Choisir le bon pattern d'intégration

### 1.1 Les patterns

| # | Pattern | Principe | Quand l'utiliser | Limites |
|---|---|---|---|---|
| P1 | **API temps réel** | Notre app appelle l'API du système client (ou l'inverse) à la demande | Donnée nécessaire à l'acte (dispo stock au moment de réserver) | Dépendance à la dispo du système client ; latence |
| P2 | **Webhook / événement** | Le système émetteur notifie à chaque changement | Réactivité sans polling (réclamation CRM → NC) | Tous les systèmes ne savent pas émettre ; gérer la perte d'événements (rattrapage) |
| P3 | **Batch fichier (SFTP)** | Export planifié → dépôt SFTP → import avec rapport | Référentiels, effectifs, stocks — fraîcheur h-1/j-1 suffisante | Pas de temps réel ; qualité du fichier |
| P4 | **Lecture SQL sur vues** | Compte lecture seule sur vues dédiées (ERP on-prem SQL Server) | Sage 100/EBP etc. quand pas d'API ; lecture uniquement | Fragile aux montées de version ; **jamais d'écriture** |
| P5 | **Agent local (connecteur sortant)** | Petit service installé chez le client qui pousse/tire en HTTPS **sortant** vers notre SaaS | Toucher l'on-prem (AD, SQL, OPC UA, fichiers) sans ouvrir de flux entrant chez le client | Un composant à déployer/mettre à jour chez le client |
| P6 | **iPaaS/ETL du client** | La plateforme d'intégration du client orchestre | Quand elle existe (voir [catalogue SI §8](catalogue-annuaire-si.md)) | Délais/gouvernance de l'équipe intégration cliente |

### 1.2 Règles de choix

1. **Le besoin de fraîcheur décide** : ne faites pas du temps réel quand le métier vit
   très bien avec un batch quotidien (90 % des cas : référentiels → P3).
2. **Toujours un seul système maître par donnée** (défini dans la fiche de flux). Les
   conflits bidirectionnels sont interdits sauf conception explicite champ par champ.
3. **SaaS → on-prem client : jamais de flux entrant chez le client** si évitable.
   Préférence : P5 (agent sortant) ou dépôt SFTP chez nous. Le VPN site-à-site est
   l'exception (exigence client), pas la règle — coût d'exploitation élevé.
4. **Réutiliser ce qui existe** : si un export tourne déjà pour un autre outil, dupliquer
   ce mécanisme plutôt qu'en inventer un deuxième.
5. Chaque flux retenu = **une fiche FLX validée par la DSI cliente avant développement.**

## 2. Authentification machine-à-machine (M2M)

Ordre de préférence (du mieux au pis-aller) :

| Rang | Méthode | Notes |
|---|---|---|
| 1 | **OAuth2 client credentials** (± mTLS) | Standard cloud (Entra ID, ADP, NetSuite…) ; jetons courts, scopes restreints |
| 2 | **Clé API dédiée** | Acceptable si périmétrable et révocable ; une clé **par client et par usage** |
| 3 | **Certificat client (mTLS)** | Exigé par certains (ADP…) ; gérer l'expiration au registre §5 |
| 4 | **Compte de service + mot de passe** (SFTP, SQL, SOAP) | Souvent imposé par les systèmes legacy : mot de passe fort géré au coffre, rotation planifiée ; SFTP par **clé** plutôt que mot de passe |
| ✗ | Compte personnel d'un salarié du client | **Interdit** : il partira, tout cassera |

**Règles comptes de service** :
- un compte **dédié par client et par système**, nommage explicite : `svc-synappli-<produit>`
  (visible dans les logs du client — assumé, traçable) ;
- **moindre privilège** : lecture seule si le flux ne fait que lire ; périmètre restreint
  (vues dédiées, scopes API, dossier SFTP chrooté) ;
- propriétaire identifié **côté client** (la DSI le crée et le possède ; nous n'exigeons
  jamais un compte admin) ;
- date d'expiration/rotation connue et suivie (§5) — première cause de panne de flux à
  froid : « le mot de passe a expiré ».

## 3. Authentification des utilisateurs (rappel)

Traitée au [catalogue annuaire §1](catalogue-annuaire-si.md) : OIDC/SAML pour le SSO,
SCIM/JIT pour le provisioning, comptes locaux résiduels avec MFA, compte de secours
« break glass ». Côté produit : politique de mots de passe conforme aux recommandations
CNIL/ANSSI, MFA disponible, verrouillage après échecs, journal des connexions.

## 4. Gestion des secrets

- **Coffre-fort chiffré centralisé** (gestionnaire d'équipe type Vault/gestionnaire de
  mots de passe pro) : **tout** secret client y vit (comptes de service, clés API,
  certificats, URL SFTP). Structure : une entrée par client et par système, taguée
  (client, système, flux FLX-xxx, date de rotation).
- **Jamais** de secret : dans le code ou la config versionnée (utiliser variables
  d'environnement/coffre), dans un mail, un ticket, un Excel, un doc projet. Les
  documents référencent l'**entrée du coffre** (voir [DAT §7](dossier-technique.md)).
- **Échange avec le client** : lien à usage unique/expirant ou coffre partagé — si le
  client envoie un mot de passe par mail malgré tout : le changer, puis le ranger.
- **Rotation** : à l'échéance prévue, au départ d'une personne clé ayant eu accès, et
  immédiatement en cas de doute. Tester le flux après rotation (procédure dans la fiche FLX).
- Accès au coffre : nominatif, MFA, revue trimestrielle des accès.

## 5. Registre des connexions (vision transverse)

Tenir un registre global (tableur/outil interne) — une ligne par connexion active tous
clients confondus :

| Client | Flux (FLX) | Système | Méthode d'auth | Entrée coffre | Expiration | Dernier test | Contact DSI |
|---|---|---|---|---|---|---|---|

Usage : anticiper les expirations (alerte à J-30), auditer qui a accès à quoi, réagir vite
si un client signale un incident de sécurité, préparer l'offboarding (§8).

## 6. Réseau

- **Chiffrement en transit partout** : TLS 1.2 minimum (1.3 souhaité), SFTP/FTPS (jamais
  FTP), vérification des certificats (pas de `verify=false`, même « temporairement »).
- **Matrice des flux réseau** par client dans le [DAT §6](dossier-technique.md) : source,
  destination, port, sens — validée par la DSI cliente.
- **IP sortantes fixes** côté Synappli (liste publiée, stable) pour que les clients
  puissent restreindre leurs pare-feu/allowlists.
- Proxys clients : détecter au cadrage (fiche connexion DSI) — un agent local derrière un
  proxy authentifié doit le supporter.
- **Télémaintenance on-premise** : accès nominatif via bastion/VPN fourni par le client,
  MFA, sessions tracées ; jamais de TeamViewer « partagé » permanent ni de compte générique.

## 7. Robustesse des flux (conception obligatoire)

Chaque flux développé doit répondre à ces exigences (reprises comme critères de recette) :

1. **Idempotence** : rejouer le même fichier/message ne crée pas de doublon
   (clés naturelles, upsert).
2. **Reprise sur erreur** : nouvelles tentatives avec backoff sur erreurs transitoires ;
   les échecs définitifs sont tracés ligne à ligne, jamais silencieux.
3. **Journal des échanges consultable** : pour chaque exécution — date, volume, succès/
   rejets et motifs ; consultable par le support N1 (et idéalement par l'admin client)
   sans lire les logs serveur.
4. **Alerte sur échec** : échec technique ou taux de rejet anormal → notification à
   l'exploitation Synappli (et contact client si convenu dans la fiche FLX). Une absence
   d'exécution (fichier attendu non reçu) **est** une alerte : surveiller le « silence ».
5. **Mode dégradé documenté** : l'application reste utilisable si le flux tombe (données
   figées avec date de dernière synchro affichée, saisie manuelle de secours…).
6. **Contrats d'interface versionnés** : le format (colonnes, schéma API) est décrit dans
   la fiche FLX ; tout changement = nouvelle version coordonnée avec le client.

## 8. Cycle de vie d'une connexion

| Étape | Actions |
|---|---|
| **Cadrage** | Fiche connexion DSI remplie ; fiche FLX rédigée et validée (méthode, auth, contacts) |
| **Mise en service** | Checklist §9 ; entrée au coffre + au registre ; test bout-en-bout en recette puis en prod |
| **Exploitation** | Supervision (§7), revue **annuelle** : comptes utilisés ? privilèges toujours minimaux ? rotations à jour ? contacts DSI valides ? |
| **Changement côté client** | Migration ERP/SIRH, changement de cabinet paie, montée de version → traiter comme un mini-projet : re-cadrage de la fiche FLX (clause à prévoir au contrat) |
| **Offboarding (fin de contrat)** | Couper les flux, demander la suppression des comptes `svc-synappli-*` côté client, révoquer nos jetons/clés, purger les secrets du coffre, solder le registre — tracé dans le dossier de réversibilité ([05-recette-golive-mco.md](../05-recette-golive-mco.md)) |

## 9. Checklist de mise en service d'un flux

- [ ] Fiche FLX validée (client + Synappli), système maître défini
- [ ] Compte de service créé par la DSI, moindre privilège vérifié (test en lecture seule refusé en écriture, etc.)
- [ ] Secrets au coffre, référencés dans le DAT ; rien dans les mails/tickets
- [ ] Registre des connexions mis à jour (expiration, contacts)
- [ ] Flux réseau ouverts et testés (matrice DAT §6)
- [ ] Test bout-en-bout sur **environnement de test client** (ou stratégie dégradée actée)
- [ ] Idempotence testée (double exécution), cas d'erreur testés (fichier corrompu, API indisponible)
- [ ] Alerting actif et testé (provoquer un échec volontaire)
- [ ] Journal des échanges visible et compréhensible par le support
- [ ] Fréquence/horaires validés avec le client (fenêtres de charge de SON système)
- [ ] Documentation : fiche FLX finalisée v1.0, DAT mis à jour
