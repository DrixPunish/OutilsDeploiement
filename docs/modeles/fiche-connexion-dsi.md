# Fiche de connexion DSI — MODÈLE (à faire remplir par la DSI du client)

> **Mode d'emploi** : envoyer cette fiche au contact DSI du client **dès le kick-off**
> (elle conditionne le planning des intégrations). Une fiche par client ; les détails par
> flux vivent ensuite dans les [fiches de flux](fiche-flux-integration.md).
> Ton employé : c'est un document **à destination du client** — rester simple et
> pédagogue, proposer un créneau d'aide au remplissage (30 min) avec notre référent
> technique.

---

**Client** : ……………… **Rempli par** : ……………… (fonction : ………………) **Date** : ………………

## 1. Vos contacts

| Rôle | Nom | Mail | Téléphone |
|---|---|---|---|
| Contact DSI principal du projet | | | |
| Suppléant / exploitation | | | |
| RSSI / référent sécurité (si distinct) | | | |
| DPO / référent RGPD | | | |
| Prestataire infogérance éventuel (société, contact) | | | |

## 2. Votre environnement de travail

| Question | Réponse |
|---|---|
| Messagerie / bureautique | Microsoft 365 ☐ — Google Workspace ☐ — Autre : ……… |
| Annuaire | Active Directory ☐ — Entra ID ☐ — les deux (synchronisés) ☐ — Autre : ……… |
| Souhaitez-vous le SSO (connexion avec vos comptes) ? | Oui ☐ Non ☐ — Si oui, qui peut configurer une application dans votre annuaire ? ……… |
| Tous les utilisateurs prévus ont-ils un compte annuaire + une adresse mail ? | Oui ☐ Non ☐ (préciser : ouvriers, intérim…) |
| Navigateurs / postes particuliers (tablettes atelier, zéro client…) | |
| Accès mobile hors site prévu ? | Oui ☐ Non ☐ |

## 3. Vos systèmes concernés par le projet

> Une ligne par système susceptible d'échanger avec l'application (ERP, paie/SIRH, GTA,
> GED, supervision…). En cas de doute, listez : nous trierons ensemble.

| Système (usage) | Éditeur & produit | Version | Hébergement (chez vous / cloud éditeur / infogéré) | Qui l'administre (interne / prestataire) | Environnement de test disponible ? |
|---|---|---|---|---|---|
| ex. ERP / gestion | Sage 100 | V16 | Serveur interne | Revendeur X | Copie de base possible |
| ex. Paie | Silae (via cabinet Y) | — | Cloud éditeur | Cabinet Y | Non |
| | | | | | |

## 4. Réseau et sécurité

| Question | Réponse |
|---|---|
| Filtrez-vous les accès sortants (proxy, pare-feu applicatif) ? | Oui ☐ Non ☐ — impact : nos URL/IP à autoriser |
| Pouvez-vous recevoir des connexions entrantes (ex. dépôt sur votre SFTP) ? | Oui ☐ Non ☐ — sinon nous fournissons le point d'échange |
| Disposez-vous d'un VPN site-à-site / bastion pour des accès techniques ? | |
| Avez-vous une **charte / politique sécurité** applicable aux prestataires SaaS ? | Oui ☐ (nous la transmettre) Non ☐ |
| Un questionnaire sécurité devra-t-il être rempli par Synappli ? | Oui ☐ Non ☐ — circuit et délai : ……… |
| Processus interne de validation d'un nouveau SaaS (homologation, DPO…) et délai typique | |
| Exigences particulières (MFA imposé, plages IP, journalisation, réversibilité…) | |

## 5. Création des accès techniques

> Pour chaque échange retenu, nous demanderons un **compte de service dédié, au moindre
> privilège** (jamais de compte d'une personne). Détails par flux dans les fiches dédiées.

| Question | Réponse |
|---|---|
| Qui crée les comptes de service sur vos systèmes (interne / prestataire) ? Délai typique ? | |
| Comment préférez-vous échanger les secrets (coffre partagé, lien sécurisé) ? | |
| Vos comptes de service ont-ils une politique d'expiration ? (nous la suivrons) | |

## 6. Données

| Question | Réponse |
|---|---|
| Qui peut extraire les données pour la reprise (voir liste fournie par le chef de projet) ? | |
| Contraintes sur les transferts de fichiers (taille, outils imposés) ? | |
| Exigences de localisation des données (France / UE) au-delà de notre standard ? | |

## 7. Calendrier DSI

| Question | Réponse |
|---|---|
| Fenêtres de gel / périodes chargées à éviter (clôtures, inventaires, migrations en cours) | |
| Une migration/montée de version d'un système listé en §3 est-elle prévue dans les 12 mois ? | |
| Disponibilité de votre équipe pour les ateliers techniques (jours/semaines) | |

---

**À réception**, le référent technique Synappli :
1. vérifie la complétude et planifie si besoin les 30 min d'aide au remplissage ;
2. reporte les éléments dans le [dossier technique](../03-technique/dossier-technique.md)
   et pré-remplit les [fiches de flux](fiche-flux-integration.md) ;
3. identifie les alertes planning (compte de service > 2 semaines, homologation
   sécurité, absence d'environnement de test) et les remonte au chef de projet →
   [registre des risques](../01-processus-deploiement.md#6-registre-des-risques-types-et-parades).
