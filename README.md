# Sécurisation des échanges de données de santé – HL7 FHIR

**Sujet : ING-05 – Échange sécurisé des données de santé**  
**Entreprise : AmbuLink**  
**Auteure : Safa Marzouk**  
**Établissement : ENET'Com – Sfax**  
**Année universitaire : 2026–2027**

---

## Présentation du projet

Ce dépôt présente une étude technique consacrée à la sécurisation de l'échange d'un dossier médical entre une plateforme de santé et une clinique, dans le cadre du sujet ING-05 proposé par AmbuLink.

Le travail s'appuie sur le standard **HL7 FHIR R4 (4.0.1)**, qui facilite l'interopérabilité entre les systèmes d'information de santé grâce à une représentation structurée des données médicales et à des interfaces d'échange standardisées.

L'objectif est d'identifier les principaux risques associés à ces échanges et d'étudier les mécanismes techniques permettant de protéger les informations médicales.

## Objectifs

- Identifier et analyser cinq risques de sécurité liés à l'échange de données médicales.
- Étudier les mécanismes de protection de la confidentialité et de l'intégrité.
- Examiner les solutions d'authentification et de contrôle d'accès.
- Étudier l'identification fiable du patient et du destinataire.
- Présenter les mécanismes de traçabilité des opérations.
- Illustrer l'utilisation de HL7 FHIR R4 avec une ressource Patient au format JSON.
- Présenter des perspectives d'amélioration issues d'un précédent projet académique.

## Risques de sécurité étudiés

| N° | Risque | Principales mesures étudiées |
|---|---|---|
| 1 | Interception et divulgation pendant la transmission | HTTPS, TLS, mTLS et certificats numériques |
| 2 | Accès non autorisé aux dossiers médicaux | OpenID Connect, OAuth 2.0, SMART on FHIR, RBAC, ABAC et ReBAC |
| 3 | Mauvaise identification du patient ou du destinataire | Identifiants FHIR, référentiels d'identité et rapprochement des identités |
| 4 | Modification ou altération des informations médicales | Validation FHIR, signatures numériques, Provenance et AuditEvent |
| 5 | Exposition des données pendant leur stockage | Chiffrement au repos, gestion des clés et contrôle des accès |

Les mécanismes présentés sont des recommandations techniques et ne constituent pas une description des protections effectivement déployées chez AmbuLink.

## Structure du dépôt

```text
AmbuLink-ING05-Submission/
│
├── README.md
│
├── docs/
│   ├── 01-introduction.md
│   ├── 02-security-risks.md
│   ├── 03-fhir-validation.md
│   ├── 04-personal-perspectives.md
│   └── 05-conclusion-et-references.md
│
├── examples/
│   └── patient-fhir-r4.json
│
└── evidence/
    └── fhir-r4-validation.png
```

## Exemple HL7 FHIR R4

Un exemple de ressource `Patient` a été créé au format JSON conformément à la structure de base de HL7 FHIR R4 (4.0.1).

**Fichier :** [`examples/patient-fhir-r4.json`](examples/patient-fhir-r4.json)

Les informations utilisées sont entièrement fictives et ne correspondent à aucun patient réel.

### Résultat de la validation

La ressource a été soumise à un validateur compatible avec HL7 FHIR R4 (4.0.1).

| Vérification | Résultat |
|---|---|
| Syntaxe JSON | No problems |
| Structure FHIR R4 | No problems |
| Erreurs | 0 |
| Avertissements | 0 |
| Résultat global | Valid |

### Preuve de validation

![Capture de validation de la ressource Patient FHIR R4](evidence/fhir-r4-validation.png)

La validation porte sur la structure de base de la ressource. Elle ne garantit pas sa conformité à un profil métier spécifique ni son acceptation par un serveur FHIR particulier.

## Contributions personnelles et perspectives

Ce travail s'appuie également sur une expérience académique acquise dans le cadre d'un PFA consacré à la sécurisation des architectures SDN par blockchain et chiffrement homomorphe.

Deux perspectives d'adaptation sont présentées :

**1. Blockchain pour la traçabilité**

Étudier l'utilisation d'une blockchain permissionnée pour conserver les empreintes cryptographiques des événements d'audit et renforcer leur vérifiabilité.

**2. Chiffrement homomorphe CKKS**

Étudier l'utilisation de CKKS avec TenSEAL pour permettre certains traitements statistiques sur des mesures médicales numériques chiffrées.

Ces perspectives sont des propositions d'adaptation au contexte AmbuLink. Elles ne sont pas présentées comme des fonctionnalités déjà intégrées ou déployées dans sa plateforme.

Pour plus de détails : [`docs/04-personal-perspectives.md`](docs/04-personal-perspectives.md).

## Organisation de la documentation

| Document | Description |
|---|---|
| [01 – Introduction](docs/01-introduction.md) | Contexte, problématique, objectifs et périmètre |
| [02 – Analyse des risques](docs/02-security-risks.md) | Étude détaillée des cinq risques et des mesures de protection |
| [03 – Validation FHIR](docs/03-fhir-validation.md) | Exemple Patient, validation et preuve |
| [04 – Perspectives personnelles](docs/04-personal-perspectives.md) | Blockchain, CKKS et lien avec le PFA |
| [05 – Conclusion et références](docs/05-conclusion-et-references.md) | Synthèse, limites et références techniques |

## Périmètre et limites

Ce dépôt présente une analyse technique, un exemple FHIR et des perspectives d'amélioration.

Il ne constitue pas une implémentation complète d'une plateforme d'échange médical.

Aucune intégration avec l'infrastructure interne d'AmbuLink n'est revendiquée. Les mesures de sécurité proposées nécessiteraient une implémentation et des tests dans l'environnement cible.

Toutes les données présentes dans les exemples sont fictives.

## Technologies et standards abordés

- **Interopérabilité :** HL7 FHIR R4, API REST, JSON.
- **Sécurité des communications :** HTTPS, TLS, mTLS.
- **Authentification et autorisation :** OpenID Connect, OAuth 2.0, SMART on FHIR.
- **Contrôle d'accès :** RBAC, ABAC, ReBAC.
- **Traçabilité :** FHIR AuditEvent, Provenance.
- **Cryptographie :** SHA-256, signatures numériques, CKKS.
- **Gestion des clés :** HashiCorp Vault.
- **Chiffrement homomorphe :** TenSEAL.

---

## Auteur

**Safa Marzouk**  
ENET'Com – Sfax  
Génie des Télécommunications – Option Cybersécurité  
Année universitaire 2026–2027