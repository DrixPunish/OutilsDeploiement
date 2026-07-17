# Fiche de flux d'intégration — MODÈLE (une fiche par flux)

> **Mode d'emploi** : copier dans `CLIENT-XXXX/02-technique/flux/FLX-00X-<nom>.md` dès
> qu'un échange est envisagé au cadrage. La fiche est **validée par la DSI cliente et par
> Synappli avant tout développement**. C'est le contrat d'interface du flux : si ce n'est
> pas dans la fiche, ce n'est pas dans le flux.
> Références : [gestion des connexions](../03-technique/connexions-et-authentification.md),
> catalogues [ERP](../03-technique/catalogue-erp.md) /
> [SIRH-Paie](../03-technique/catalogue-sirh-paie.md) /
> [Annuaire & SI](../03-technique/catalogue-annuaire-si.md).

| | |
|---|---|
| **ID / nom** | FLX-00X — ex. Synchronisation des pièces détachées |
| **Client** | |
| **Version / statut** | v0.1 — Cadré / Validé / Développé / Testé / **En production** / Retiré |
| **Rédacteur / date** | |
| **Validé par (client, DSI)** | Nom, date |
| **Validé par (Synappli)** | Nom, date |

## 1. Description fonctionnelle

- **Besoin** (référence exigence) : EXG-xxx — ex. les magasiniers voient le stock ERP à
  jour dans la GMAO pour réserver les pièces.
- **Systèmes** : source → cible (éditeur, produit, **version**, hébergement).
- **Sens** : unidirectionnel / bidirectionnel (si bidirectionnel : règle de maîtrise
  champ par champ obligatoire).
- **Système maître** : ex. l'ERP est maître sur articles/stocks ; la GMAO ne modifie rien.
- **Déclenchement / fréquence** : planifié (cron : …) / événementiel (webhook) / manuel.
- **Fraîcheur acceptée par le métier** : ex. 4 h.
- **Volumétrie** : initiale et par exécution (ex. 12 000 articles, ~200 modifiés/jour).

## 2. Données échangées (contrat d'interface)

> Le mapping détaillé complet peut vivre dans un onglet dédié ; ici au minimum :

| Champ source | Champ cible | Type / format | Obligatoire | Transformation / règle |
|---|---|---|---|---|
| `AR_Ref` | Code article | texte(18), unique | oui | trim, majuscules |
| `AR_Design` | Libellé | texte(120) | oui | |
| `Stock réel` (vue V_STOCK) | Quantité disponible | décimal | oui | par dépôt → magasin GMAO (table de corr.) |

- **Filtre de périmètre** : ex. familles « PIECES* » uniquement, dépôt 01 et 03.
- **Suppressions** : comment sont-elles signalées et traitées ? (flag inactif recommandé —
  jamais de suppression physique en cascade)
- **Table(s) de correspondance** : où maintenues, par qui ?

## 3. Technique

| | |
|---|---|
| **Pattern** ([choix §1](../03-technique/connexions-et-authentification.md)) | API / webhook / fichier SFTP / vue SQL / agent local / iPaaS client |
| **Protocole & format** | ex. SFTP, CSV UTF-8 `;` — ou REST JSON |
| **Endpoint / emplacement** | ex. `sftp://sftp.synappli.fr/clients/DUPONT/in/` ; nommage `DUPONT_articles_AAAAMMJJHHMM.csv` |
| **Authentification** | ex. clé SSH dédiée / OAuth2 client credentials — compte `svc-synappli-gmao` |
| **Secrets** | entrée coffre : `coffre://clients/DUPONT/...` (⚠ jamais la valeur ici) |
| **Réseau** | flux à ouvrir (source, destination, port) → reporté à la matrice du [DAT §6](../03-technique/dossier-technique.md) |
| **Environnement de test** | ex. base de test Sage « DUPONT_TEST », SFTP dossier `/test/` |

## 4. Gestion des erreurs et supervision

- **Contrôles à l'intégration** : (unicité, référentiels, formats — liste)
- **Comportement en rejet** : ligne rejetée tracée + poursuite / arrêt complet si > N %.
- **Idempotence** : rejeu du même fichier sans doublon (clé : …).
- **Alerte en cas d'échec ou d'absence d'exécution** : destinataires Synappli + client.
- **Journal des échanges** : où le consulter, rétention.
- **Mode dégradé** : que fait le métier si le flux est KO 3 jours ? (ex. stock affiché
  avec bandeau « données du JJ/MM », saisie manuelle possible O/N)
- **Procédure de rejeu** : qui, comment.

## 5. Contacts et exploitation

| Rôle | Nom | Contact |
|---|---|---|
| Responsable du flux côté client (métier) | | |
| Contact technique client (DSI / intégrateur ERP) | | |
| Responsable Synappli | | |
| Qui prévenir en cas de maintenance du système source | | |

## 6. Tests de mise en service (avant passage « En production »)

- [ ] Cas nominal bout-en-bout sur environnement de test
- [ ] Cas d'erreur : fichier corrompu / API indisponible / valeur inconnue
- [ ] Double exécution (idempotence)
- [ ] Volumétrie réelle (chargement complet initial)
- [ ] Alerte déclenchée volontairement et reçue
- [ ] Checklist complète : [connexions §9](../03-technique/connexions-et-authentification.md)

## 7. Historique

| Date | Version | Changement | Par |
|---|---|---|---|
| | v0.1 | Création | |
