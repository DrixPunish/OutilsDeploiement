# Dossier technique client (DAT) — MODÈLE

> **Mode d'emploi** : copier dans `CLIENT-XXXX/02-technique/`, compléter au fil du
> cadrage technique (atelier A-TECH) et de la réalisation. C'est le document que doit
> pouvoir lire un nouveau développeur ou l'exploitation pour comprendre **comment cette
> instance client est branchée** — sans fouiller les mails.
> Les choix génériques (architecture produit, hébergeur…) restent dans les documents de
> référence ; ici on ne note que **ce qui est propre au client**.

| | |
|---|---|
| **Client** | |
| **Produit(s)** | |
| **Modèle d'hébergement** | SaaS mutualisé / SaaS dédié / on-premise (justification en §3) |
| **Référent technique Synappli** | |
| **Contact DSI client** | |
| **Version / statut** | v0.1 — en rédaction |

---

## 1. Synthèse d'architecture

> Schéma (mermaid ou image) : l'application, les systèmes client connectés, les sens de
> flux, les points d'authentification. Exemple :

```mermaid
flowchart LR
    subgraph Client
      AD[Entra ID<br/>SSO + groupes]
      ERP[Sage 100 V16<br/>on-prem]
      SFTP[Serveur SFTP client]
    end
    subgraph Synappli - SaaS
      APP[App GMAO<br/>client.gmao.synappli.fr]
      DB[(Base dédiée client)]
    end
    U[Utilisateurs] -- OIDC --> AD
    U --> APP
    AD -. SSO .-> APP
    ERP -- export stocks 4h --> SFTP
    SFTP -- SFTP pull --> APP
    APP --> DB
```

## 2. Environnements

| Environnement | URL | Usage | Données | Ouvert le / fermé le |
|---|---|---|---|---|
| Recette client | https://recette-client.xxx.synappli.fr | Cadrage, recette, formation | Reprise d'essai | |
| Production | https://client.xxx.synappli.fr | Exploitation | Réelles | |

- Domaine personnalisé client éventuel (CNAME, certificat) : voir
  [hébergement §DNS](hebergement.md).
- Comptes d'administration Synappli sur l'instance : qui, avec quel niveau.

## 3. Hébergement — spécificités client

> Le standard est décrit dans [hebergement.md](hebergement.md). Ne noter ici que les
> écarts/choix propres au client.

- Modèle retenu et justification (exigence client, volumétrie, charte DSI…).
- Localisation des données : (ex. UE — France, région …).
- Sauvegardes : standard / exigence particulière (RPO/RTO contractuels si dérogatoires).
- SLA contractuel : (report de la proposition commerciale).
- Si **on-premise** : remplir l'annexe prérequis & responsabilités
  ([hebergement.md §on-premise](hebergement.md)) — serveur, OS, accès télémaintenance,
  contact exploitation client.

## 4. Authentification des utilisateurs

| Question | Réponse |
|---|---|
| Mode | Comptes locaux / SSO OIDC / SSO SAML |
| Fournisseur d'identité | ex. Microsoft Entra ID, tenant `client.onmicrosoft.com` |
| Provisioning | Manuel / import / SCIM / just-in-time à la 1re connexion |
| Mapping rôles ← groupes | ex. groupe `APP-GMAO-ADMIN` → rôle Administrateur |
| Comptes hors annuaire | ex. intérimaires → comptes locaux, MFA exigé O/N |
| MFA / politique mdp (comptes locaux) | |
| Référence fiche de flux | FLX-xxx (SSO/provisioning) |

## 5. Intégrations — récapitulatif des flux

> Une ligne par flux, le détail vit dans les [fiches de flux](../modeles/fiche-flux-integration.md)
> stockées dans `02-technique/flux/`.

| ID | Flux | Systèmes | Sens | Pattern (API/fichier/agent…) | Fréquence | Statut |
|---|---|---|---|---|---|---|
| FLX-001 | | | | | | Cadré / Développé / Testé / **En prod** |

## 6. Matrice des flux réseau

> Tout ce qui doit être ouvert/déclaré de part et d'autre. À faire valider par la DSI
> cliente (souvent exigé pour leurs pare-feu).

| Source | Destination | Port / protocole | Sens | Usage | Ouvert le |
|---|---|---|---|---|---|
| Postes client | `client.xxx.synappli.fr` | 443/HTTPS | sortant client | Accès application | |
| IP sortantes Synappli (…) | SFTP client `sftp.client.fr` | 22/SFTP | entrant client | Dépôt exports ERP | |

- IP publiques Synappli à déclarer côté client : *(liste tenue par l'exploitation)*.
- Proxy client : oui/non, authentifié ?, impact sur les agents locaux éventuels.

## 7. Comptes techniques et secrets

> **Aucun secret dans ce document.** On référence l'entrée du coffre, jamais la valeur.
> Règles : [connexions-et-authentification.md](connexions-et-authentification.md).

| Compte / secret | Système | Usage | Détenteur | Entrée coffre | Expiration / rotation |
|---|---|---|---|---|---|
| `svc-synappli-gmao` | Sage 100 (SQL) | Lecture vues stocks | DSI client | coffre://clients/CLIENT/sage-svc | |
| Clé API SIRH | Lucca | Sync salariés | Synappli | coffre://clients/CLIENT/lucca-api | 12 mois |

## 8. Données

- Classification des données hébergées pour ce client (cf. [RGPD](../04-securite-rgpd.md)) :
  personnelles O/N, sensibles (santé…) O/N → mesures particulières.
- Durées de conservation paramétrées : …
- Volumétrie constatée / prévue (Go, docs) : …

## 9. Reprise de données — volet technique

- Outils/scripts d'import utilisés, emplacement des mappings et des rapports de
  chargement (`03-donnees/`).
- Date du dernier essai à blanc, taux de rejet, date de chargement final.

## 10. Exigences sécurité spécifiques du client

- Questionnaire / charte sécurité reçu ? → référence du document et de notre réponse
  (dossier de réponse standard : [04-securite-rgpd.md](../04-securite-rgpd.md) §6).
- Exigences dérogatoires acceptées (ex. rotation 90 j, log forwarding, pentest annuel) et
  qui les assume.

## 11. Exploitation de cette instance

| Sujet | Valeur |
|---|---|
| Supervision spécifique (sondes, seuils) | |
| Fenêtre de maintenance convenue | ex. standard (voir hébergement) / dérogatoire |
| Contacts d'astreinte / escalade client | |
| Particularités de sauvegarde/restauration | |
| Jobs planifiés propres au client (imports, purges) | tableau : job, horaire, alerte si échec vers… |

## 12. Historique des changements techniques

| Date | Changement | Par | Référence |
|---|---|---|---|
| | ex. Mise en service FLX-003 stocks | | fiche FLX-003 v1.2 |
