# Processus de déploiement d'un projet chez le client

> **Objet** : décrire le processus standard Synappli pour déployer une application
> (Pilotaction, DUERP, GMAO, ISO 9001, …) chez un client, de la signature jusqu'au
> passage en exploitation courante.
> **Objectif** : industrialiser les déploiements, sécuriser les délais et **réduire les
> allers-retours** avec le client grâce à un cadrage exhaustif dès le départ.

---

## 1. Principes directeurs

1. **Tout ce qui est décidé est écrit, tout ce qui est écrit est validé.**
   Chaque atelier produit un compte-rendu ; chaque phase se termine par un PV de validation signé.
2. **Un seul référentiel documentaire par projet client** (voir arborescence §8) : pas de
   décisions dans les mails ou les couloirs.
3. **Le standard d'abord** : on cherche à couvrir le besoin par le paramétrage standard du
   produit. Tout développement spécifique est identifié, chiffré et validé à part.
4. **Gel de périmètre après cadrage** : toute nouvelle demande passe par le processus de
   gestion des demandes de changement (§7).
5. **La technique se cadre en même temps que le fonctionnel** : la fiche de connexion DSI
   et les fiches de flux sont initiées dès le kick-off, pas au moment de développer.
6. **Le client est acteur** : ses responsabilités (qualité des données, disponibilité des
   référents, environnement de test, validation dans les délais) sont contractualisées dès
   le kick-off.

---

## 2. Vue d'ensemble des phases

```mermaid
flowchart LR
    A[0. Avant-vente\n& transfert] --> B[1. Cadrage]
    B --> C[2. Conception\n& paramétrage]
    C --> D[3. Réalisation\nintégrations & reprise]
    D --> E[4. Recette\nVABF]
    E --> F[5. Formation]
    F --> G[6. Mise en production\n& VSR]
    G --> H[7. Run / MCO\nsupport & évolutions]
```

| # | Phase | Livrables clés | Jalon de sortie (« gate ») |
|---|-------|----------------|-----------------------------|
| 0 | Avant-vente & transfert | Proposition signée, fiche de transfert avant-vente → projet | Réunion de transfert faite, périmètre vendu compris par l'équipe projet |
| 1 | Cadrage | [Dossier de cadrage](02-cadrage/dossier-de-cadrage.md), fiches de flux, [fiche connexion DSI](modeles/fiche-connexion-dsi.md), planning détaillé | **PV de cadrage signé** = gel du périmètre |
| 2 | Conception & paramétrage | Environnement client paramétré, spécifications des développements spécifiques, maquettes | Specs spécifiques validées ; paramétrage revu avec les référents |
| 3 | Réalisation | Intégrations développées et testées, reprise de données à blanc réussie | Tests internes OK, environnement de recette prêt, cahier de recette livré |
| 4 | Recette (VABF) | Cahier de recette exécuté, anomalies corrigées, PV de VABF | **PV VABF signé** (réserves listées et planifiées) |
| 5 | Formation | Supports, sessions réalisées, feuilles d'émargement | Référents et utilisateurs formés, quiz/validation des acquis |
| 6 | Mise en production | Reprise finale, bascule, checklist go-live, hypercare | **PV de VSR signé** après période de vérification (ex. 30 jours) |
| 7 | Run / MCO | Dossier d'exploitation à jour, transfert au support | Projet clôturé, bilan projet réalisé |

> Le détail opérationnel des phases 4 à 7 est dans
> [05-recette-golive-mco.md](05-recette-golive-mco.md).

---

## 3. Détail des phases amont

### Phase 0 — Avant-vente & transfert

Le déploiement se joue en partie **avant** la signature : plus l'avant-vente qualifie,
moins le cadrage réserve de surprises.

- À collecter dès l'avant-vente (et à transmettre à l'équipe projet) :
  - produit(s) vendu(s), modules, nombre d'utilisateurs, sites concernés ;
  - SI existant du client (ERP, SIRH/paie, annuaire, messagerie) et intégrations promises ;
  - modèle d'hébergement vendu (SaaS mutualisé / dédié / on-premise) ;
  - contraintes annoncées (DSI exigeante, charte sécurité, date impérative, appel d'offres) ;
  - engagements pris (délais, spécifiques, reprise de données) — **tout engagement oral doit
    être écrit dans la fiche de transfert**.
- Réunion de transfert avant-vente → chef de projet : 1 h, checklist ci-dessus, remise de la
  proposition et des comptes-rendus d'avant-vente.

### Phase 1 — Cadrage

C'est la phase qui conditionne tout le reste. Elle suit la méthode détaillée dans
[02-cadrage/](02-cadrage/) :

1. **Kick-off** (réunion de lancement, 1 h 30) : présentation mutuelle des équipes, rappel du
   périmètre vendu, méthode, planning macro, responsabilités du client, calendrier des
   ateliers. Envoi en amont : ordre du jour + [fiche connexion DSI](modeles/fiche-connexion-dsi.md)
   à faire remplir par la DSI cliente + liste des données à préparer.
2. **Ateliers de cadrage** (fonctionnels + technique) avec les
   [grilles de recueil des besoins](02-cadrage/grilles-recueil-besoins.md).
3. **Rédaction du dossier de cadrage** (modèle : [dossier-de-cadrage.md](02-cadrage/dossier-de-cadrage.md)),
   incluant exigences numérotées, règles métier, grille d'habilitations, liste des flux.
4. **Restitution & validation** : relecture commune, corrections, **PV de cadrage signé**.

Règle de délai : compte-rendu d'atelier envoyé sous **48 h**, retour client attendu sous
**5 jours ouvrés** (sans retour à échéance + relance : le CR est réputé validé, et c'est dit
au kick-off).

### Phase 2 — Conception & paramétrage

- Paramétrage de l'environnement client à partir du dossier de cadrage (référentiels,
  rôles, notifications, écrans, règles métier).
- Spécifications courtes pour chaque développement spécifique retenu
  (une page par spécifique : besoin, règle, maquette, critères d'acceptation) — validées par
  le client avant développement.
- Initialisation technique en parallèle : ouverture de l'environnement
  ([checklist hébergement](03-technique/hebergement.md)), comptes de service et accès
  ([gestion des connexions](03-technique/connexions-et-authentification.md)), tests de
  connectivité avec les systèmes du client.

### Phase 3 — Réalisation

- Développement des intégrations sur la base des [fiches de flux](modeles/fiche-flux-integration.md)
  validées, en commençant par les tests de bout en bout sur les environnements de test client.
- Reprise de données : au moins **un essai à blanc complet** avant la recette
  (méthode : [reprise-de-donnees.md](02-cadrage/reprise-de-donnees.md)).
- Tests internes (fonctionnels + intégrations + performance si volumétrie significative)
  **avant** de livrer en recette : la recette client ne doit pas découvrir nos bugs.

---

## 4. Gouvernance et rôles

### 4.1 Rôles côté Synappli

| Rôle | Responsabilités |
|------|-----------------|
| **Chef de projet (CP)** | Pilotage global, planning, budget, comités, PV, gestion des changements. Point de contact unique du client. |
| **Consultant fonctionnel** | Ateliers, dossier de cadrage, paramétrage, cahier de recette, formation. |
| **Référent technique / dev** | Fiches de flux, intégrations, reprise de données, dossier technique. |
| **Responsable hébergement / exploitation** | Ouverture des environnements, sauvegardes, supervision, mise en production. |
| **Support (run)** | Prend le relais après le PV de VSR. Présent à la réunion de transfert projet → support. |

Sur un petit projet, une même personne peut cumuler plusieurs rôles — mais les
responsabilités restent identifiées.

### 4.2 Rôles à exiger côté client

| Rôle client | Pourquoi c'est indispensable |
|-------------|------------------------------|
| **Sponsor** | Arbitre, débloque, porte le projet en interne. |
| **Chef de projet client** | Interlocuteur unique, mobilise les référents, fait valider dans les délais. |
| **Référents métier** (par processus/site) | Répondent aux ateliers, fournissent les règles métier, recettent. |
| **Contact DSI** | Remplit la fiche de connexion, ouvre les flux réseau, crée les comptes de service, valide la sécurité. |
| **Référent données** | Extrait et nettoie les données à reprendre. |

⚠️ Si le client ne nomme pas de contact DSI au kick-off alors que des intégrations sont au
périmètre : **risque majeur**, à tracer au registre des risques et à escalader au sponsor.

### 4.3 RACI simplifié

R = Réalise, A = Approuve, C = Consulté, I = Informé

| Activité | CP Synappli | Consultant | Tech Synappli | CP client | Référents métier | DSI client |
|---|---|---|---|---|---|---|
| Dossier de cadrage | A | R | C | A | C | C |
| Fiche connexion DSI | I | I | A | C | I | R |
| Fiches de flux | A | C | R | I | C | C/A |
| Paramétrage | I | R | C | C | C | I |
| Reprise de données (extraction/nettoyage) | I | C | C | A | C | R* |
| Reprise de données (chargement) | I | C | R | I | C | I |
| Cahier de recette | A | R | C | A | R (exécution) | I |
| Mise en production | A | C | R | A | I | C |

\* ou référent données désigné.

### 4.4 Instances

| Instance | Fréquence | Participants | Contenu |
|----------|-----------|--------------|---------|
| Point projet | Hebdomadaire (30 min, visio) | CP des deux côtés (+ invités selon sujets) | Avancement, actions, blocages, décisions courantes |
| Comité de pilotage (COPIL) | Mensuel ou aux jalons | Sponsors + CP | Jalons, risques, arbitrages, demandes de changement |
| Atelier | Selon planning de cadrage | Consultant + référents | Recueil / validation |
| Comité de suivi (run) | Trimestriel après VSR | CP/CSM + client | Usage, incidents, roadmap, évolutions |

---

## 5. Plannings types

Durées indicatives **calendaires**, à ajuster à la disponibilité réelle du client (c'est
presque toujours le facteur limitant).

| Gabarit | Exemple | Cadrage | Conception/param. | Réalisation | Recette | Formation + Go-live | Total |
|---------|---------|---------|-------------------|-------------|---------|---------------------|-------|
| **S** — standard, mono-site, sans intégration | DUERP PME 80 salariés | 1–2 sem. | 1–2 sem. | — | 1 sem. | 1 sem. | **4–6 sem.** |
| **M** — multi-sites ou 1–2 intégrations simples | GMAO 2 sites + import pièces ERP | 3–4 sem. | 2–3 sem. | 3–4 sem. | 2 sem. | 2 sem. | **3–4 mois** |
| **L** — groupe, SSO, plusieurs flux, reprise lourde | ISO 9001 groupe + SSO + SIRH + GED | 4–6 sem. | 4 sem. | 6–8 sem. | 3–4 sem. | 3–4 sem. | **5–7 mois** |

Jalons incompressibles quel que soit le gabarit : PV de cadrage, PV de VABF, PV de VSR.

---

## 6. Registre des risques types (et parades)

| Risque | Signal | Parade |
|--------|--------|--------|
| Référents client indisponibles | Ateliers reportés 2 fois | Escalade sponsor via COPIL ; replanification globale actée par écrit |
| DSI absente du cadrage | Fiche connexion non rendue à J+15 | Blocage explicite du jalon cadrage ; le planning intégrations ne démarre pas |
| Données de reprise de mauvaise qualité | 1er essai à blanc > 20 % de rejets | Responsabilité client rappelée ; atelier qualité de données ; décaler la bascule plutôt que charger du faux |
| Périmètre qui gonfle (« scope creep ») | Demandes hors dossier de cadrage | Processus de changement §7, systématique et sans exception |
| Spécifique sous-estimé | Chiffrage dépassé en réalisation | Specs d'une page validées avant dev ; re-chiffrage à la validation des specs |
| Environnement de test client indisponible (ERP sandbox…) | Pas de sandbox annoncée | Identifié dès la fiche connexion DSI ; stratégie de tests dégradée validée (données anonymisées, fenêtre sur la prod, etc.) |
| Charte sécurité client découverte tardivement | Questionnaire sécurité reçu en phase 3 | Question posée systématiquement au kick-off (voir [04-securite-rgpd.md](04-securite-rgpd.md), dossier de réponse prêt à l'emploi) |

---

## 7. Gestion des demandes de changement (anti allers-retours)

Après le PV de cadrage, **toute** demande nouvelle ou modifiée suit ce circuit :

1. La demande est enregistrée (fiche courte : besoin, demandeur, justification).
2. Analyse d'impact Synappli : périmètre, charge, délai, coût.
3. Décision en COPIL (ou par échange écrit signé pour les petites demandes) :
   **acceptée (avenant)** / **reportée en évolution post-VSR** / **refusée**.
4. Le dossier de cadrage et le planning sont mis à jour si acceptée.

Ce circuit est présenté au kick-off : il protège le client (coûts maîtrisés) autant que
Synappli (délais tenables). Les demandes reportées alimentent la roadmap d'évolutions du
run — rien n'est « perdu ».

---

## 8. Arborescence documentaire type d'un projet client

À créer à l'ouverture de chaque projet (espace projet interne) :

```
CLIENT-XXXX/
├── 00-contrat/               (proposition, bon de commande, DPA, avenants)
├── 01-cadrage/
│   ├── dossier-de-cadrage-vX.md      (copie du modèle, complétée)
│   ├── comptes-rendus-ateliers/
│   └── pv-cadrage-signe.pdf
├── 02-technique/
│   ├── dossier-technique-vX.md
│   ├── fiche-connexion-dsi.md        (remplie par la DSI cliente)
│   └── flux/FLX-001-....md           (une fiche par flux)
├── 03-donnees/               (mapping de reprise, fichiers d'essai — attention RGPD, voir §sécurité)
├── 04-recette/               (cahier de recette, anomalies, PV VABF)
├── 05-formation/             (supports adaptés, émargements)
├── 06-production/            (checklist go-live, PV VSR, dossier d'exploitation)
└── 07-run/                   (comités de suivi, demandes d'évolution)
```

Conventions :
- exigences numérotées `EXG-001…`, règles métier `RM-001…`, flux `FLX-001…`,
  anomalies de recette `ANO-001…` — les identifiants assurent la **traçabilité
  besoin → spécification → test** ;
- versions de documents `v0.x` en travail, `v1.0` à la signature, incrément ensuite ;
- un document validé n'est jamais modifié silencieusement : nouvelle version + historique.

---

## 9. Checklist express du chef de projet

- [ ] Fiche de transfert avant-vente reçue et relue
- [ ] Espace projet créé (arborescence §8), modèles copiés
- [ ] Kick-off planifié, fiche connexion DSI envoyée
- [ ] Ateliers planifiés avec les bons référents
- [ ] Dossier de cadrage rédigé, **PV de cadrage signé**
- [ ] Fiches de flux validées par la DSI cliente
- [ ] Environnement(s) ouvert(s), accès et comptes de service en coffre
- [ ] Specs des spécifiques validées avant développement
- [ ] Essai à blanc de reprise réussi
- [ ] Cahier de recette livré, **PV VABF signé**
- [ ] Formations réalisées et émargées
- [ ] Checklist go-live déroulée, **PV VSR signé**
- [ ] Transfert au support fait, bilan de projet rédigé
