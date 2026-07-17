# Sécurité & RGPD dans les déploiements

> **Objet** : ce que Synappli doit garantir et documenter à chaque déploiement — posture
> RGPD (nous sommes **sous-traitant**), mesures de sécurité, et dossier de réponse
> standard aux exigences des DSI clientes. Complète
> [connexions](03-technique/connexions-et-authentification.md) et
> [hébergement](03-technique/hebergement.md).

---

## 1. Posture RGPD : Synappli sous-traitant (art. 28)

Pour les données personnelles hébergées dans nos applications, **le client est responsable
de traitement, Synappli est sous-traitant**. Conséquences opérationnelles :

| Obligation | Mise en œuvre Synappli |
|---|---|
| **DPA** (accord de traitement) signé avec chaque client | Annexé au contrat — modèle standard maintenu par la direction ; pas de déploiement sans DPA signé |
| Registre des traitements de sous-traitance | Une entrée par produit ; tenu à jour par le référent RGPD |
| **Sous-traitants ultérieurs** (hébergeur, emailing, supervision…) | Liste publiée/annexée au DPA, information préalable en cas de changement |
| Localisation & transferts | Hébergement UE ([hébergement §2](03-technique/hebergement.md)) ; pas de transfert hors UE sans garanties (CCT) — vigilance sur les outils annexes (support, analytics) |
| Instructions documentées | Nous ne traitons que pour fournir le service ; toute demande exotique du client (ex. « envoyez-nous un extract sur telle boîte perso ») est refusée poliment et tracée |
| Assistance au responsable de traitement | Droits des personnes (§4), notification de violation (§5), audits (droit d'audit encadré au DPA) |
| Fin de contrat | Restitution + destruction certifiée ([réversibilité](03-technique/hebergement.md#7-sla-et-réversibilité-cadre-contractuel)) |

## 2. Cartographie des données par produit

À valider et affiner au cadrage de chaque projet (dossier de cadrage §8) :

| Produit | Données personnelles typiques | Sensibilité particulière |
|---|---|---|
| **Pilotaction** | Identité pro des responsables d'action, échéances, commentaires | Faible — attention aux commentaires libres (consignes de rédaction) |
| **DUERP** | Effectifs par unité de travail, expositions ; parfois AT/MP, inaptitudes, restrictions | **Données de santé potentielles** → minimisation stricte, habilitations dédiées, AIPD à envisager (§6) |
| **GMAO** | Identité pro des techniciens, temps d'intervention, géolocalisation éventuelle (mobile) | Temps/géoloc = surveillance potentielle des salariés → cadrer finalités, en informer les IRP côté client |
| **ISO 9001** | Identité pro, signatures d'approbation, audités | Faible |
| Flux SIRH/paie | Voir [catalogue SIRH/Paie §1 et §6](03-technique/catalogue-sirh-paie.md) | NIR/rémunérations **interdits** dans nos flux |

Règles transverses : durées de conservation paramétrées par client ; comptes désactivés et
anonymisation sur demande ; champs libres = pas de consigne du type « notez les problèmes
médicaux » (à verrouiller dans la formation des utilisateurs).

## 3. Mesures techniques et organisationnelles (TOM)

Liste de référence (celle qu'on annexe au DPA et qu'on décline dans les réponses DSI) :

**Techniques**
- chiffrement en transit (TLS 1.2+) et au repos (bases, documents, sauvegardes) ;
- isolation des tenants ; environnements séparés ; données de prod jamais en dev ;
- authentification : MFA disponible, SSO (OIDC/SAML), politique de mots de passe
  conforme CNIL/ANSSI, verrouillage sur échecs ;
- habilitations par rôles (moindre privilège), revue périodique des accès internes ;
- journalisation : connexions, actions d'administration, accès aux données sensibles —
  horodatée, centralisée, protégée en intégrité ;
- sauvegardes chiffrées testées, PRA ([hébergement §5](03-technique/hebergement.md)) ;
- développement sécurisé : revue de code, gestion des dépendances/CVE, tests (OWASP),
  séparation des secrets ([connexions §4](03-technique/connexions-et-authentification.md)) ;
- pentest périodique par un tiers + correction planifiée des constats.

**Organisationnelles**
- accès internes nominatifs, MFA, offboarding immédiat des sortants ;
- accès aux données clients par le support : sur besoin, tracé, expliqué au client
  (mode « impersonation » journalisé si la fonction existe) ;
- sensibilisation sécurité de l'équipe (phishing, manipulation de données clients) ;
- gestion des incidents documentée (§5) ; assurance cyber ;
- postes de travail chiffrés, gestionnaire de mots de passe imposé.

## 4. Droits des personnes

Les demandes (accès, rectification, effacement…) arrivent **au client** ; notre rôle :
- fournir les fonctions (export des données d'une personne, anonymisation) ;
- assister sous un délai convenu au DPA si la fonction ne suffit pas ;
- ne **jamais** répondre directement à un salarié du client — le renvoyer vers son
  employeur (nous ne sommes pas responsables de traitement).

## 5. Violation de données — réflexe 72 h

En cas d'incident touchant des données personnelles (fuite, perte, accès non autorisé) :

1. **Contenir** (couper l'accès concerné, conserver les preuves) ;
2. **Qualifier** : données, clients, volumes concernés ;
3. **Notifier chaque client concerné sans délai indu** (engagement DPA — le client a
   72 h pour la CNIL, il a besoin de nous vite) : fait connus, périmètre, mesures prises ;
4. Journal d'incident, post-mortem, plan d'action.

Le circuit interne (qui décide, qui rédige, modèle de notification) est tenu par le
référent sécurité — à tester une fois par an (exercice sur table).

## 6. AIPD (analyse d'impact)

L'AIPD incombe au client responsable de traitement, mais nous devons **l'alimenter**
(description du traitement, TOM, sous-traitants). Cas où la question se pose chez nos
clients : DUERP avec données de santé/AT, géolocalisation ou mesure d'activité des
techniciens (GMAO mobile). Tenir prêt un « kit AIPD » par produit (description standard +
TOM) pour répondre en jours et non en semaines.

## 7. Dossier de réponse aux exigences sécurité des clients

Les DSI envoient questionnaires et chartes (parfois 200 lignes). Préparer **une fois** un
dossier standard, maintenu à jour, pour répondre en 48 h :

- présentation de l'architecture et de l'hébergement (+ certifications hébergeur) ;
- TOM (§3) ; politique de sauvegarde/PRA avec RPO/RTO ; SLA support ;
- DPA type + liste des sous-traitants ultérieurs ;
- synthèse des pentests (lettre de l'auditeur, sans détails exploitables) ;
- assurance cyber (attestation) ;
- contacts sécurité/DPO, processus incident.

Règles : ne jamais répondre « oui » à une exigence non tenue (ex. rotation 90 j, SIEM
export) — chiffrer l'écart, le négocier ou le refuser explicitement ; toute dérogation
acceptée est notée au [DAT §10](03-technique/dossier-technique.md) avec son porteur.

## 8. Checklist conformité par déploiement

- [ ] DPA signé (avant toute donnée réelle chez nous — y compris fichiers de reprise !)
- [ ] Catégories de données validées au cadrage ; champs sensibles identifiés
- [ ] Flux RH conformes ([catalogue SIRH/Paie §6](03-technique/catalogue-sirh-paie.md)) : minimisation, purge des fichiers d'échange
- [ ] Durées de conservation paramétrées
- [ ] Habilitations revues avec le client (cloisonnement des données sensibles)
- [ ] Questionnaire sécurité client traité ; dérogations tracées au DAT
- [ ] Fichiers de reprise stockés dans l'espace projet sécurisé, purgés après bascule
- [ ] Environnement de recette purgé/recyclé en fin de projet
- [ ] Client informé du canal de notification d'incident et de la page de statut
