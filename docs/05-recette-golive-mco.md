# Recette, mise en production et maintien en condition opérationnelle

> **Objet** : dernières phases du [processus de déploiement](01-processus-deploiement.md) —
> organiser la recette (VABF), la formation, le go-live (VSR) puis le passage en
> exploitation courante (support, évolutions). Contient les modèles de PV et les
> checklists.

---

## 1. Recette (VABF — vérification d'aptitude au bon fonctionnement)

### 1.1 Principes

- La recette **se prépare au cadrage** : le cahier de recette dérive des exigences
  (EXG-xxx) et règles métier (RM-xxx) du dossier de cadrage — traçabilité 1 exigence ≥ 1
  cas de test. Pas de « testez et dites-nous ».
- Elle s'exécute **par le client** (référents métier), sur l'**environnement de recette**,
  avec **données reprises réalistes** (essai à blanc chargé) et flux de test actifs.
- Durée bornée au planning (ex. 2 semaines), avec un point d'avancement à mi-parcours.

### 1.2 Cahier de recette — modèle de cas de test

| ID | Exigence liée | Scénario (pas à pas) | Données d'entrée | Résultat attendu | Résultat obtenu | Statut | Testeur / date |
|---|---|---|---|---|---|---|---|
| T-001 | EXG-001, RM-001 | 1. Créer une action échéance J-8… 2. Lancer le traitement de relance… | action « Test retard » | Statut « En retard », mail reçu par responsable + N+1 | | OK / KO / Réserve | |

Couvrir aussi systématiquement : les **intégrations** (un cas par flux FLX, y compris un
cas d'erreur), les **habilitations** (un cas par rôle : ce que je ne dois PAS voir), les
**éditions/exports**, les **notifications**, la **reprise de données** (§ [reprise](02-cadrage/reprise-de-donnees.md) §6).

### 1.3 Gestion des anomalies

| Sévérité | Définition | Engagement pendant la recette |
|---|---|---|
| **S1 bloquante** | Empêche de dérouler la recette, pas de contournement | Correction prioritaire — objectif < 2 j ouvrés |
| **S2 majeure** | Fonction importante KO, contournement pénible | Correction avant fin de recette |
| **S3 mineure** | Gêne limitée, contournement simple | Corrigée avant VSR ou planifiée |
| **S4 cosmétique / demande** | Confort, ou… **nouvelle demande déguisée** | Requalifiée : évolution → [processus de changement](01-processus-deploiement.md#7-gestion-des-demandes-de-changement-anti-allers-retours) |

Suivi dans un tableau unique partagé (ANO-xxx : description, étapes de repro, sévérité,
statut, correction, re-test). La distinction **anomalie** (écart au dossier de cadrage) /
**évolution** (hors dossier) est rappelée en réunion de lancement de recette — c'est la
principale source de friction si elle n'est pas posée d'avance.

### 1.4 Critères et PV de VABF

**Entrée en recette** : tests internes passés, données chargées, cahier livré, testeurs
formés à minima (session de prise en main 1 h).
**Sortie (signature VABF)** : 100 % des cas exécutés, 0 anomalie S1/S2 ouverte, S3
listées avec date de correction.

> **Modèle PV de VABF** — Projet, version testée, période de recette, synthèse des tests
> (exécutés/OK/KO), réserves (liste S3 + engagements datés), décision : *prononcée /
> prononcée avec réserves / ajournée*, signatures client & Synappli.

## 2. Formation et conduite du changement

- **Plan de formation** par population : administrateurs (paramétrage, comptes),
  référents/utilisateurs clés (processus complet), utilisateurs finaux (leurs seuls cas
  d'usage — 1 h suffit souvent), consultation. Sessions sur l'environnement de recette
  avec les **données du client** (pas de démo générique).
- Supports remis : guide express par profil (2-4 pages, personnalisé aux libellés du
  client), vidéos courtes si disponibles ; feuilles d'émargement archivées (exigence
  qualité et, chez certains clients, OPCO).
- Conduite du changement côté client (à provoquer, pas à subir) : communication interne
  de lancement (modèle fourni au sponsor), relais = référents formés, période de double
  saisie **explicitement bornée** si inévitable (sinon la refuser : personne ne tient
  deux outils longtemps).

## 3. Mise en production

### 3.1 Checklist go-live

**J-15 → J-7**
- [ ] PV VABF signé, réserves S3 planifiées
- [ ] Date de bascule + fenêtre de gel validées (compatibles activité client)
- [ ] Formations réalisées (taux de présence vérifié avec le sponsor)
- [ ] Prod ouverte ([checklist hébergement §10](03-technique/hebergement.md)), SSO prod testé
- [ ] Flux configurés en prod (comptes/secrets prod ≠ recette, au coffre)
- [ ] Plan de bascule détaillé partagé (qui fait quoi, quand, contacts)

**J-2 → J0 (bascule)**
- [ ] Gel des saisies côté client (ancien système / fichiers)
- [ ] Extraction finale + chargement production (même mécanique que l'essai à blanc)
- [ ] Contrôles post-chargement (comptages, échantillon) contresignés par le référent données
- [ ] Activation des flux en prod + première exécution supervisée
- [ ] Smoke tests : connexion (SSO), un cas métier par module, notifications, éditions
- [ ] Communication d'ouverture envoyée par le client (modèle fourni)

**J+1 → J+30 (hypercare puis VSR)**
- [ ] Hypercare 1–2 semaines : canal direct référents ↔ équipe projet, suivi quotidien
      des flux et des erreurs, correction rapide
- [ ] Ancien système passé en lecture seule (date d'extinction actée)
- [ ] Suivi hebdo des indicateurs d'adoption (connexions, volumes créés) partagé au sponsor

### 3.2 VSR (vérification de service régulier)

Période contractuelle (ex. 30 jours) où l'application fonctionne en conditions réelles.
Critères de sortie : pas de S1/S2 récurrente, flux stables (taux d'échec < seuil), usage
effectif. **PV de VSR signé = fin de projet** → transfert au support (réunion de transfert
projet → support : dossier technique à jour, particularités client, réserves restantes).

## 4. Run / MCO

### 4.1 Support

| Sévérité | Exemple | GTI (prise en compte) | GTR cible |
|---|---|---|---|
| S1 | Application inaccessible, perte de données | 2 h ouvrées (1 h dédié) | 8 h ouvrées (4 h dédié) |
| S2 | Fonction majeure KO, flux en échec | 4 h ouvrées | 2 j ouvrés |
| S3 | Anomalie contournable | 1 j ouvré | version suivante planifiée |
| S4 | Question, demande d'évolution | 1 j ouvré | traitée en roadmap / devis |

- Canal unique (portail/mail support), demandeurs habilités = admins/référents client
  (les utilisateurs finaux passent par leur référent — à poser dès le contrat).
- Base de connaissance alimentée par les tickets récurrents du client (et par produit).
- La page de statut et les fenêtres de maintenance sont rappelées dans le mail de
  bienvenue support.

### 4.2 Vie courante du client

- **Comité de suivi** (trimestriel ou semestriel selon taille) : usage, incidents
  marquants, réserves/évolutions en cours, roadmap produit, opportunités (nouveaux
  modules — relais commercial).
- **Évolutions** : toute demande passe par la qualification (correctif ? paramétrage ?
  évolution spécifique ? roadmap produit ?) — les demandes reportées du projet (§changements)
  sont réexaminées ici.
- **Montées de version** : notes de version, tests de non-régression sur les flux du
  client (les intégrations sont LE point fragile des upgrades — re-tester chaque FLX),
  information préalable des admins.
- **Revue annuelle technique** : comptes de service/rotations
  ([connexions §8](03-technique/connexions-et-authentification.md)), volumétrie/purges,
  contacts à jour, sauvegardes testées.

### 4.3 Fin de contrat

Dérouler la [réversibilité](03-technique/hebergement.md#7-sla-et-réversibilité-cadre-contractuel)
+ l'[offboarding des connexions](03-technique/connexions-et-authentification.md#8-cycle-de-vie-dune-connexion) ;
attestation de destruction ; bilan interne (raisons du départ → amélioration continue).

## 5. Bilan de projet (interne, systématique)

30 minutes d'équipe après chaque VSR : ce qui a marché / pas marché, charge réelle vs
vendue, allers-retours subis et leur cause (question manquante dans les
[grilles](02-cadrage/grilles-recueil-besoins.md) ? à y ajouter !), fiches
éditeur/catalogues à mettre à jour ([ERP](03-technique/catalogue-erp.md),
[SIRH](03-technique/catalogue-sirh-paie.md)…). **C'est cette boucle qui fait progresser le
kit de déploiement.**
