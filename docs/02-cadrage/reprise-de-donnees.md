# Reprise de données — méthode et modèle de mapping

> **Objet** : cadrer la migration des données existantes du client (Excel, ancien
> logiciel, ERP…) vers l'application Synappli. La reprise est la première cause de
> dérapage des déploiements : cette méthode borne les responsabilités et impose des
> essais à blanc.

---

## 1. Principes et responsabilités

| Étape | Responsable | Détail |
|---|---|---|
| Inventaire des données à reprendre | Synappli (anime) + client | Atelier A-DATA du cadrage |
| Extraction depuis les systèmes sources | **Client** (ou son intégrateur) | Synappli fournit les formats pivots |
| **Nettoyage / mise en qualité** | **Client** | Doublons, valeurs manquantes, référentiels — personne d'autre ne peut arbitrer |
| Transformation & chargement | Synappli | Outillage d'import, contrôles, rapports de rejets |
| Recette des données chargées | Client | Vérification par échantillon + comptages |

Règles d'or :
1. **On ne reprend pas tout par défaut.** Chaque jeu de données a un coût ; trancher au
   cadrage la profondeur d'historique utile (ex. interventions GMAO : 2 ans suffisent
   souvent ; DUERP : reprendre l'évaluation en vigueur + archiver les PDF des versions
   antérieures plutôt que les re-saisir).
2. **Charger des données fausses coûte plus cher que retarder la bascule.** Un essai à
   blanc avec > 20 % de rejets = alerte au COPIL, pas un forcing.
3. **Pas de données personnelles réelles hors des environnements prévus** (voir
   [04-securite-rgpd.md](../04-securite-rgpd.md)) : fichiers échangés via l'espace
   sécurisé du projet, jamais par mail ; anonymisation pour les jeux d'essai si possible.

## 2. Démarche en 6 étapes

```mermaid
flowchart LR
    A[1. Inventaire] --> B[2. Mapping]
    B --> C[3. Extraction<br/>client]
    C --> D[4. Nettoyage<br/>client]
    D --> E[5. Essais à blanc<br/>n itérations]
    E --> F[6. Chargement final<br/>à la bascule]
    E -->|rejets| D
```

1. **Inventaire** — remplir le tableau §8.1 du dossier de cadrage : donnée, source,
   volumétrie, historique, responsable.
2. **Mapping** — pour chaque jeu de données, remplir le modèle §3 ci-dessous :
   correspondance champ source → champ cible, transformations, valeurs par défaut.
   Le mapping est **validé par le référent métier** (pas seulement la DSI).
3. **Extraction** — le client extrait au format pivot fourni (voir §4).
4. **Nettoyage** — le client corrige à la source ou dans le fichier pivot. Synappli
   fournit la liste des contrôles qui seront appliqués (§5) pour que le client puisse
   auto-vérifier avant livraison.
5. **Essais à blanc** — chargement complet sur l'environnement de recette, rapport de
   rejets ligne à ligne renvoyé au client, itération jusqu'à un taux de rejet accepté
   (cible : 0 rejet bloquant). **Au moins un essai à blanc complet est obligatoire avant
   la recette** ; la recette client se fait sur données reprises réalistes.
6. **Chargement final** — rejouer la même mécanique sur la production à la bascule, avec
   gel des saisies côté client entre l'extraction finale et le go-live (fenêtre à
   planifier dans la [checklist go-live](../05-recette-golive-mco.md)).

## 3. Modèle de mapping (un tableau par jeu de données)

**Jeu de données** : ex. Équipements — **Source** : Sage 100 / Excel — **Cible** : GMAO, objet « Équipement »

| Champ cible | Obligatoire | Champ source | Transformation / règle | Valeur par défaut | Exemple |
|---|---|---|---|---|---|
| Code équipement | Oui | `AR_Ref` | Trim, majuscules, unicité | — | POMPE-001 |
| Libellé | Oui | `AR_Design` | Tronqué à 120 car. | — | Pompe de relevage n°1 |
| Site | Oui | (constante par fichier) | Doit exister dans le référentiel Sites | — | Colmar |
| Famille | Oui | `Famille` | Table de correspondance (onglet MAP_FAMILLES) | « À classer » (⚠ à éviter) | Pompes |
| Date de mise en service | Non | `DateMES` | Format ISO `AAAA-MM-JJ` | vide | 2019-05-12 |

**Tables de correspondance** : chaque champ « liste » (famille, statut, priorité, unité…)
a son onglet de correspondance valeurs source → valeurs cible, validé par le métier.

## 4. Formats pivots — conventions

- CSV **UTF-8** (avec BOM accepté), séparateur `;`, ou Excel `.xlsx` (un onglet par objet,
  en-têtes ligne 1, pas de cellules fusionnées, pas de mise en forme porteuse de sens).
- Dates `AAAA-MM-JJ`, heures `HH:MM`, décimales avec `.` ou `,` (préciser), booléens `OUI/NON`.
- Une colonne = un champ cible du mapping ; colonnes inconnues ignorées (signalées).
- Nommage : `CLIENT_objet_AAAAMMJJ_vN.csv` (ex. `DUPONT_equipements_20260315_v2.csv`).
- Les pièces jointes (photos, plans, PDF) : arborescence de dossiers dont le chemin est
  référencé dans une colonne du fichier pivot.

## 5. Contrôles appliqués au chargement

Communiquer cette liste au client dès l'envoi des formats pivots :

- unicité des clés (codes, matricules) — doublon = rejet ;
- champs obligatoires non vides ;
- valeurs de listes présentes dans les tables de correspondance ;
- références croisées (ex. l'équipement pointe un site existant) ;
- formats (dates, numériques, mails) ;
- longueurs maximales ;
- cohérences métier spécifiques (ex. date de clôture ≥ date de création).

Chaque chargement produit un **rapport** : lignes chargées / rejetées / avertissements,
motif par ligne. Le rapport est archivé dans `03-donnees/` de l'espace projet.

## 6. Recette des données reprises

Le client valide sur l'environnement de recette :
- **comptages** globaux (source vs cible) par objet ;
- **échantillon** : 10–20 enregistrements par objet vérifiés champ à champ, dont les cas
  tordus connus (accents, très longs libellés, plus ancien historique…) ;
- **navigation métier** : les liens (équipement → interventions, unité de travail →
  risques…) fonctionnent.

Un PV « données reprises conformes » (ou intégré au PV de VABF) trace cette validation.

## 7. Spécificités par produit

| Produit | À reprendre en priorité | Points d'attention |
|---|---|---|
| **Pilotaction** | Plans et actions en cours (les soldées : selon besoin d'historique) | Responsables partis → réaffecter avant chargement ; harmoniser les statuts |
| **DUERP** | Unités de travail, évaluation en vigueur (risques + cotations), plan de prévention en cours | Anciennes versions : archiver en PDF joint plutôt que re-saisir ; revoir la cotation si l'échelle change |
| **GMAO** | Équipements (arborescence), pièces & stocks initiaux, plans de préventif, contrats | Historique d'interventions : limiter la profondeur ; inventaire physique des stocks avant bascule (stock initial juste) |
| **ISO 9001** | Processus, documents en vigueur (avec métadonnées : version, approbateur, date de revue), NC ouvertes, audits planifiés | Documents obsolètes : ne pas les migrer ; conserver la preuve d'approbation d'origine |
