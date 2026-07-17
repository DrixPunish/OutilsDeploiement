# Catalogue d'intégration — SIRH, Paie, GTA

> **Objet** : nos applications (DUERP en tête, mais aussi Pilotaction, GMAO, ISO 9001)
> ont besoin du **référentiel salariés et de l'organisation** (qui travaille où, sur quel
> poste). Ce catalogue recense les solutions RH/paie courantes en France et les façons
> réalistes de s'y connecter.
>
> ⚠️ Comme pour les ERP : capacités **dépendantes de la version/l'offre souscrite** —
> à valider avec la DSI/RH et, très souvent en paie, avec **le cabinet d'expertise
> comptable** qui opère l'outil. Vigilance RGPD renforcée : voir §6.

---

## 1. Données typiquement échangées

| Donnée | Utilisation chez nous | Sensibilité |
|---|---|---|
| Matricule, nom, prénom | Identification, rattachement | Personnelle |
| E-mail professionnel | Compte utilisateur, notifications | Personnelle |
| Établissement / service / équipe | Affectation aux unités de travail (DUERP), périmètres | Personnelle |
| Poste / emploi / métier | Unités de travail, exposition aux risques | Personnelle |
| Date d'entrée / de sortie | Activation & désactivation des accès, effectifs | Personnelle |
| Type de contrat (CDI/CDD/intérim) | Effectifs DUERP, populations exposées | Personnelle |
| Manager (N+1) | Circuits de validation, escalades | Personnelle |
| Absences / AT-MP | Statistiques prévention (si module concerné) | **Sensible (santé)** |

**Minimisation** : ne synchroniser que les champs réellement nécessaires au besoin validé
au cadrage — jamais « tout l'export paie » (qui contient salaires, NIR, IBAN…). Le NIR et
les données de rémunération sont **interdits** dans nos flux sauf besoin légal explicite.

## 2. Les 3 patterns qui couvrent 95 % des cas

1. **API du SIRH** (quand elle existe et que l'offre du client l'inclut) : sync
   quotidienne des salariés actifs + sorties. Le plus propre.
2. **Export planifié → SFTP → import** : le standard de fait du monde paie. Fichier CSV
   convenu (colonnes du §1), généré par le SIRH/cabinet chaque nuit/semaine, déposé sur
   SFTP (le nôtre ou celui du client), importé automatiquement avec rapport d'anomalies.
3. **Annuaire plutôt que SIRH** : si le client a un Entra ID/AD bien tenu (services,
   managers à jour), le **provisioning SCIM/SSO** couvre le besoin « utilisateurs » sans
   toucher à la paie — voir [catalogue annuaire & SI](catalogue-annuaire-si.md). Souvent
   la meilleure réponse pour Pilotaction/ISO/GMAO ; le DUERP, lui, a souvent besoin des
   **effectifs complets** (y compris non-utilisateurs : ouvriers sans compte, intérim) →
   SIRH/paie nécessaire.

## 3. Tableau récapitulatif des solutions courantes

| Solution | Type / cible | Intégration réaliste | Remarques |
|---|---|---|---|
| **Silae** | Paie (via cabinets comptables surtout) — très répandu PME FR | API pour éditeurs partenaires ; sinon exports fichiers via le cabinet | Passer par le cabinet : c'est lui qui opère |
| **PayFit** | Paie SaaS TPE/PME | Intégrations catalogue + API partenaire limitée ; exports CSV | Vérifier l'offre ; export manuel récurrent à éviter → planifié |
| **ADP** (Decidium…) | Paie/SIRH externalisée PME→GC | **ADP API Central** (REST, OAuth2 + certificat) via ADP Marketplace ; sinon exports planifiés | Processus d'accès formalisé côté ADP, prévoir le délai |
| **Sage Paie / Sage BC Paie** | Paie PME | Exports fichiers (états paramétrables) ; pas d'API tierce généralisée | Passer par le gestionnaire de paie |
| **Cegid Payroll / Cegid RH** | Paie/SIRH ETI | API selon offre ; exports planifiés sinon | Identifier la ligne de produit exacte |
| **Nibelis** | Paie/RH SaaS PME/ETI | Connecteurs standards + exports ; API selon offre | |
| **Lucca** | SIRH modulaire (Poplee, Figgo, Timmi, Cleemy…) | **API REST publique bien documentée**, clés API par périmètre | Un des meilleurs terrains d'intégration SIRH FR |
| **Eurécia** | SIRH PME | API REST disponible selon offre | |
| **Factorial, Combo, Skello…** | RH/planning TPE-PME | API REST généralement disponibles | Skello/Combo = planning : utile pour affectations |
| **Kelio (Bodet)** | GTA + SIRH | API REST Kelio + exports ; très répandu en industrie | Bon candidat pour temps/présence (GMAO, effectifs par zone) |
| **Horoquartz (eTemptation)** | GTA | Interfaces fichiers, WS selon version | Projets d'interface via Horoquartz fréquents |
| **SAP SuccessFactors** | SIRH GC/ETI | **OData v2** (Employee Central), Integration Center (exports planifiés), OAuth2 | Passer par l'équipe SIRH du client ; périmètre de champs à autoriser |
| **Workday** | SIRH GC | Web services SOAP, REST, **RaaS** (rapport custom exposé en endpoint) ; compte d'intégration ISU | Gouvernance forte, délais ; RaaS = voie pragmatique |
| **Cegid Talentsoft** | Talent/SIRH | API REST | |
| **HR Access / Pléiades** (Sopra) | SIRH GC secteur public/privé | Interfaces fichiers historiques, WS selon contrat | Via l'infogérant |

## 4. Fiches — points spécifiques

### 4.1 Silae (cas le plus fréquent en PME)

- Le client n'opère souvent **pas lui-même** Silae : c'est son **cabinet comptable**.
  L'interlocuteur du flux est donc le cabinet (accord du client à formaliser).
- Options : ① API éditeur ouverte aux partenaires logiciels (notre statut à instruire une
  fois pour toutes chez Silae, réutilisable pour tous les clients) ; ② export périodique
  convenu avec le cabinet (CSV des salariés actifs par établissement) déposé sur SFTP.
- Bien cadrer : périmètre multi-établissements, sorties de salariés (les radiés doivent
  désactiver l'accès/l'effectif chez nous), délai de mise à jour accepté (mensuel suit le
  rythme paie — suffisant pour un DUERP, souvent trop lent pour des comptes utilisateurs).

### 4.2 La DSN comme source de secours

Tout employeur produit une **DSN mensuelle** (norme structurée). Quand aucun export SIRH
n'est possible, un dépôt du fichier DSN peut alimenter le référentiel salariés
(identités, contrats, établissements).

- ✅ Avantage : existe partout, format normalisé, à jour mensuellement.
- ⚠️ Inconvénients : contient **beaucoup trop** de données (rémunérations, NIR…) →
  si cette voie est retenue, **filtrage à la source impossible** : traiter le fichier dans
  une zone cloisonnée, n'extraire que les champs du §1, purger le fichier brut
  immédiatement, le documenter au registre RGPD. Fréquence mensuelle seulement.
- À réserver aux cas sans alternative, avec accord écrit du client (DPO en copie).

### 4.3 SIRH « maison » ou Excel RH

Réalité fréquente en PME : pas de SIRH, un classeur Excel tenu par la RH.
- Mettre en place le **modèle de fichier pivot** (§1) et un **import manuel assisté**
  (glisser-déposer avec rapport d'anomalies) à fréquence convenue, plutôt qu'une fausse
  automatisation fragile.
- Prévoir la règle de rapprochement (matricule sinon e-mail sinon nom+prénom+date) et le
  comportement sur les sorties (désactivation, jamais suppression).

## 5. Questions à poser (RH + DSI + éventuel cabinet)

- [ ] Quel outil de paie ? Quel SIRH (si distinct) ? Quelle GTA ? Qui les **opère** ?
- [ ] Multi-établissements / multi-sociétés ? Tous dans le même outil ?
- [ ] L'offre souscrite inclut-elle **API ou exports planifiés** ? Qui peut les configurer ?
- [ ] Fréquence de mise à jour nécessaire (comptes : quotidien ; effectifs DUERP : mensuel acceptable ?)
- [ ] Comment identifie-t-on de façon **stable** un salarié (matricule paie ? e-mail ?) —
      attention homonymes et multi-contrats.
- [ ] Intérimaires / sous-traitants présents sur site : dans quel système ? (souvent nulle
      part → prévoir saisie locale chez nous)
- [ ] Qui est le **DPO** / référent RGPD à associer à la validation du flux ?
- [ ] Environnement de test ou jeu de données anonymisé disponible ?

## 6. Règles RGPD propres aux flux RH

- Base contractuelle : le flux figure au **DPA** et au registre (voir
  [04-securite-rgpd.md](../04-securite-rgpd.md)) ; le client (responsable de traitement)
  valide la liste **exacte** des champs.
- Minimisation (§1), pas de NIR ni de rémunération, données santé (AT/MP, inaptitudes)
  uniquement si le module le justifie, avec habilitations dédiées.
- Sorties de salariés propagées (désactivation) ; purge des fichiers d'échange après
  intégration (rétention courte paramétrée, ex. 30 jours pour rejeu).
- Chiffrement en transit (SFTP/HTTPS), fichiers jamais échangés par e-mail.
