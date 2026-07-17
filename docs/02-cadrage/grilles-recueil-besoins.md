# Grilles de recueil des besoins (ateliers de cadrage)

> **Objet** : questionnaires prêts à l'emploi pour animer les ateliers de cadrage et ne
> **rien oublier** dès le premier passage. Les réponses alimentent directement le
> [dossier de cadrage](dossier-de-cadrage.md) (exigences EXG, règles métier RM, flux FLX).
>
> **Principe** : une question sans réponse claire = une action nommée avec une échéance,
> jamais un « on verra plus tard » implicite.

---

## 1. Méthode d'animation des ateliers

**Avant** (J-5) :
- envoyer l'ordre du jour + la grille de questions + la liste des documents à apporter
  (exports, procédures existantes, classeurs Excel actuels, organigramme) ;
- vérifier que les **bons référents** seront présents (celui qui fait le travail, pas
  seulement son responsable).

**Pendant** (2 h max par atelier) :
- dérouler la grille, reformuler chaque règle métier avec un **exemple chiffré** ;
- montrer le produit en standard dès que possible (« voilà comment le standard le fait —
  est-ce que ça vous va ? ») : la démo tue les spécifications imaginaires ;
- noter en séance dans le tableau EXG/RM (vidéo-projeté) : le client voit ce qui est écrit.

**Après** :
- CR sous 48 h (= extrait mis à jour du dossier de cadrage, pas un document de plus) ;
- validation client sous 5 jours ouvrés (règle annoncée au kick-off).

**Planning type des ateliers** :

| Atelier | Thème | Participants client |
|---|---|---|
| A1 | Organisation, périmètre, utilisateurs & rôles | CP + sponsor + RH/organisation |
| A2..An | Processus métier (1 atelier par grand processus) | Référents métier |
| A-DATA | Reprise de données & référentiels | Référent données |
| A-TECH | Intégrations, SSO, hébergement, sécurité | DSI |
| A-REST | Restitution du dossier de cadrage | Tous |

---

## 2. Grille générique (tous produits)

### 2.1 Organisation & contexte

- Quelles entités / sites / services sont concernés ? Effectifs par site ?
- Y a-t-il des différences de fonctionnement entre sites ? (si oui : lesquelles —
  c'est là que se cachent les surprises)
- Langues de travail ? Utilisateurs sans poste informatique ? sans adresse mail ?
  (fréquent en atelier/production — impacte comptes, notifications, formation)
- Qui décide en cas de désaccord entre référents ?

### 2.2 Processus actuel

- Comment faites-vous **aujourd'hui** ? (outil, Excel, papier — demander les fichiers)
- Qu'est-ce qui marche bien (à conserver) / mal (à corriger) ?
- Quels documents produisez-vous en sortie (rapports, exports réglementaires) ?
  → récupérer un exemplaire de chaque : ce sont les futurs modèles d'édition.

### 2.3 Utilisateurs, rôles, habilitations

- Qui crée / consulte / valide / administre ? → remplir la grille d'habilitations du
  dossier de cadrage §7.
- Des données confidentielles entre services ou entre sites ? (cloisonnement)
- Comment arrivent et partent les utilisateurs ? (lien annuaire / RH → flux éventuel)

### 2.4 Notifications & relances

| Question | Réponse type attendue |
|---|---|
| Quels événements doivent notifier qui ? | tableau événement → destinataires |
| Par quel canal ? | mail (via quel expéditeur ? voir [catalogue SI](../03-technique/catalogue-annuaire-si.md) §messagerie), Teams… |
| Relances automatiques : délai, escalade N+1 ? | ex. J+7 puis J+14 au N+1 (→ RM-xxx) |
| Digest hebdomadaire plutôt que mail à l'acte ? | limite la fatigue notification |

### 2.5 Reporting & indicateurs

- Quels indicateurs pilotez-vous ? Qui les consulte, à quelle fréquence, sous quelle forme
  (écran, export, envoi automatique, Power BI existant) ?
- Exports réglementaires ou groupe attendus ? Format imposé ?

### 2.6 Volumétrie & cycle de vie

- Volumes actuels et croissance (enregistrements/an, pièces jointes, photos) ;
- Durées de conservation / archivage / purge attendues.

### 2.7 SI existant (à dérouler avec la DSI — atelier A-TECH)

- Cartographie rapide : ERP ? SIRH / paie ? GTA ? annuaire (AD / Entra ID / Google) ?
  messagerie ? GED ? BI ? CRM ? MES/supervision ?
  → pour chaque système en lien avec le projet : éditeur, produit, **version**, hébergement
  (on-prem/SaaS), intégrateur en charge, existence d'un environnement de test.
- SSO souhaité ? Politique de mots de passe / MFA imposée ?
- Charte / questionnaire sécurité à remplir ? Processus d'homologation d'un nouveau SaaS ?
- Contraintes réseau : proxy, filtrage sortant, VPN, plages IP à déclarer ?
- → faire remplir la [fiche de connexion DSI](../modeles/fiche-connexion-dsi.md) et une
  [fiche de flux](../modeles/fiche-flux-integration.md) par échange envisagé.

---

## 3. Grilles par produit Synappli

> Questions **en plus** de la grille générique. Les items « paramétrage type » donnent la
> liste de ce qu'il faudra initialiser ; les « intégrations typiques » pointent vers les
> catalogues techniques.

### 3.1 Pilotaction (pilotage de plans d'actions)

**Questions clés**
- D'où viennent les actions ? (audits, réunions, CSSCT, revues de direction, remontées
  terrain…) — chaque origine devient-elle un type d'action avec son circuit ?
- Cycle de vie d'une action : statuts, qui peut passer de l'un à l'autre, validation de
  clôture (preuve exigée ?) → RM à formaliser.
- Priorisation : échelle utilisée (P1/P2/P3 ? criticité calculée ?).
- Multi-plans (un plan par site ? par thème ?) et consolidation groupe ?
- Échéances : règles de relance et d'escalade précises (délais, destinataires).
- Indicateurs : taux de réalisation, retards par service, charge par responsable ?

**Paramétrage type** : types d'action, origines, statuts, priorités, catégories/thèmes,
modèles de plans, périmètres (site/service), rôles.

**Intégrations typiques** : annuaire/SSO (responsables d'action = utilisateurs → 
[catalogue annuaire](../03-technique/catalogue-annuaire-si.md)) ; SIRH pour l'organigramme ;
messagerie pour notifications ; BI pour consolidation ; import initial des plans Excel.

**Pièges connus** : responsables d'action non utilisateurs (sous-traitants ? intérim ?) ;
actions « orphelines » à la reprise (responsable parti) ; double saisie avec un outil
qualité existant si le périmètre n'est pas tranché.

### 3.2 DUERP (document unique d'évaluation des risques professionnels)

**Questions clés**
- Découpage en **unités de travail** : lequel ? (par métier, par zone, par site — demander
  la liste, c'est LA structure du DUERP). Qui la maintient ?
- Méthode de cotation : critères (gravité, fréquence/exposition, maîtrise, probabilité),
  échelles (1–4 ? 1–5 ?), formule (produit ? pondération ?), seuils de priorité
  → RM avec exemples chiffrés obligatoires.
- Bibliothèque de risques : partez-vous de l'existant (reprendre l'ancien DUERP) ou d'un
  référentiel de dangers standard ?
- Pénibilité / facteurs C2P suivis ? Suivi AT/MP alimentant l'évaluation ?
- Plan d'actions de prévention : lien avec Pilotaction si les deux produits sont vendus ?
- Cycle réglementaire : mise à jour annuelle (≥ 11 salariés) / à chaque évolution ;
  qui valide ? consultation du CSE ? conservation des **versions successives**
  (obligation : versions conservées 40 ans) ; dépôt / mise à disposition.
- Qui a accès au DUERP ? (obligation de mise à disposition : salariés, CSE, médecine du
  travail, inspection) — sensibilité des données (voir ci-dessous).

**Paramétrage type** : sites/unités de travail, familles de dangers, grilles de cotation,
seuils, modèles d'édition (DUERP consolidé par établissement, annexes), rôles (préventeur,
RH, managers, CSE en consultation).

**Intégrations typiques** : SIRH/paie pour effectifs et affectation aux unités de travail
([catalogue SIRH/Paie](../03-technique/catalogue-sirh-paie.md)) ; SSO ; export PDF/GED.

**Vigilance RGPD** : les données de santé (inaptitudes, restrictions, AT) sont sensibles —
minimiser, cloisonner, voir [04-securite-rgpd.md](../04-securite-rgpd.md).

### 3.3 GMAO (gestion de maintenance assistée par ordinateur)

**Questions clés**
- **Arborescence des équipements** : niveaux (site > bâtiment > ligne > machine > organe ?),
  codification existante (plaques, codes ERP, QR codes à générer ?), volumétrie.
- Types d'interventions : correctif, préventif, amélioratif, réglementaire (VGP,
  contrôles périodiques) — circuits différents ?
- Préventif : gammes existantes ? déclenchement calendaire ou par **compteur**
  (heures machine, cycles — d'où viennent les relevés : manuel, supervision/MES ?).
- Demandes d'intervention : qui peut demander (production ? tous ?), circuit de
  validation, priorités (échelle + délais cibles par priorité → RM).
- Stocks & achats de pièces : gérés dans la GMAO ou dans l'ERP ? (question structurante →
  sens des flux, voir [catalogue ERP](../03-technique/catalogue-erp.md)) ; valorisation ;
  seuils de réappro.
- Sous-traitance : prestataires, contrats, plans de prévention ?
- Coûts : main-d'œuvre (taux horaire ?), pièces, sous-traitance — restitution attendue
  (par équipement, par ligne) ; export vers la compta ?
- Mobilité : techniciens sur tablette/mobile ? zones sans réseau (→ hors-ligne) ?
- Indicateurs : MTBF, MTTR, taux de préventif, backlog…

**Paramétrage type** : arborescence, familles/criticités d'équipements, types et statuts
d'OT, priorités, gammes et plans de préventif, magasins/emplacements, unités, équipes,
calendriers.

**Intégrations typiques** : ERP (articles, stocks, demandes d'achat, immobilisations —
Sage, SAP, EBP, Divalto… voir catalogue), supervision/MES pour compteurs
([catalogue SI](../03-technique/catalogue-annuaire-si.md) §industriel), SSO, GED plans machines.

**Pièges connus** : reprise d'un historique GMAO précédent (qualité douteuse — trancher la
profondeur reprise) ; codification équipements incohérente entre sites ; si le client a
SAP PM ou l'équivalent dans son ERP : clarifier ce qui reste dans l'ERP.

### 3.4 ISO 9001 / qualité (SMQ)

**Questions clés**
- Cartographie des processus : existante ? pilotes de processus nommés ?
- Gestion documentaire : où vivent les documents (GED, SharePoint, réseau) — la
  documentation reste-t-elle là-bas (lien) ou migre-t-elle dans l'outil ? circuit de
  rédaction/vérification/approbation, diffusion contrôlée, périodicité de revue.
- Non-conformités / réclamations clients : sources (production, clients, fournisseurs,
  audits), circuit 8D/PDCA ?, lien CAPA avec le plan d'actions.
- Audits : programme, check-lists, constats → actions.
- Revues de direction, indicateurs qualité (objectifs par processus).
- Fournisseurs : évaluation/cotation ? (lien achats/ERP)
- Multi-référentiels : 14001, 45001, IATF… dès maintenant ou plus tard ?

**Paramétrage type** : processus, types de documents et circuits d'approbation, types de
NC et gravités, grilles d'audit, échelles d'évaluation fournisseurs, indicateurs.

**Intégrations typiques** : GED/SharePoint, CRM (réclamations), ERP (fournisseurs, lots),
SSO, messagerie.

---

## 4. Synthèse de sortie d'atelier (à vérifier avant de clore)

- [ ] Toutes les questions de la grille ont une réponse **ou** une action datée
- [ ] Chaque règle métier a un exemple chiffré (RM-xxx)
- [ ] Les écarts au standard sont classés PAR / SPE / NC avec porteur de décision
- [ ] Les documents sources ont été collectés (exports, modèles, procédures)
- [ ] Les flux évoqués ont une fiche FLX initiée
- [ ] Le CR est envoyé sous 48 h avec la date limite de retour
