# Sécurisation des échanges de données de santé – HL7 FHIR

## 1. Contexte général

La transformation numérique du secteur de la santé favorise les échanges d'informations médicales entre les différents acteurs du système de soins, notamment les hôpitaux, les cliniques, les laboratoires et les plateformes numériques de santé.

Ces échanges facilitent la coordination des soins et permettent aux professionnels de santé d'accéder aux informations nécessaires à la prise en charge des patients. Cependant, les dossiers médicaux contiennent des données particulièrement sensibles, telles que l'identité des patients, leurs antécédents médicaux, leurs diagnostics, leurs traitements, leurs allergies et les résultats de leurs examens.

La circulation de ces informations entre différents systèmes informatiques soulève donc des enjeux importants de sécurité. Une interception, une divulgation, une modification non autorisée ou une erreur d'identification peut compromettre la confidentialité des patients et affecter la qualité de leur prise en charge.

Il est ainsi essentiel de mettre en place des mécanismes permettant de protéger les données médicales tout au long de leur cycle de vie : transmission, accès, traitement et stockage.

## 2. Présentation du sujet

Ce travail s'inscrit dans le cadre du sujet de Projet de Fin d'Études proposé par AmbuLink :

**ING-05 – Échange sécurisé des données de santé (HL7 FHIR).**

Le sujet porte sur la sécurisation de l'envoi du dossier médical d'un patient vers une clinique destinataire.

Le standard **HL7 FHIR (Fast Healthcare Interoperability Resources)** est un standard d'interopérabilité qui définit une représentation structurée des informations de santé sous forme de ressources. Ces ressources peuvent être échangées entre différentes applications au moyen d'interfaces standardisées, notamment des API REST.

FHIR facilite ainsi la communication entre les systèmes de santé, mais ne garantit pas à lui seul la sécurité des échanges. Des mécanismes complémentaires doivent être mis en place pour protéger les informations médicales et contrôler leur utilisation.

Dans ce travail, la version de référence retenue pour les exemples est **HL7 FHIR R4 (4.0.1)**.

## 3. Problématique

Comment garantir que le dossier médical d'un patient transmis à une clinique reste confidentiel, intègre, correctement identifié et accessible uniquement aux personnes et aux systèmes autorisés ?

Cette problématique implique de prendre en considération plusieurs situations :

- L'interception des données pendant leur transmission.
- L'accès aux dossiers médicaux par des utilisateurs non autorisés.
- La confusion entre patients ou entre établissements destinataires.
- La modification ou l'altération des informations médicales.
- L'exposition des données pendant leur stockage et leur traitement.

La sécurisation de cet échange nécessite donc une combinaison de mécanismes techniques et organisationnels adaptés aux différents risques identifiés.

## 4. Objectifs du travail

L'objectif principal est d'identifier les risques de sécurité associés à l'envoi d'un dossier médical à une clinique et de proposer des mesures de protection adaptées.

Les objectifs spécifiques sont :

- Identifier et analyser cinq risques majeurs liés à cet échange.
- Comprendre les scénarios d'attaque ou d'erreur pouvant compromettre les données médicales.
- Proposer des mécanismes adaptés pour assurer la confidentialité et l'intégrité des informations.
- Définir des mécanismes d'authentification et de contrôle d'accès appropriés.
- Garantir la bonne identification du patient et du destinataire.
- Étudier les mécanismes de traçabilité des opérations sensibles.
- Illustrer l'utilisation de HL7 FHIR R4 à travers un exemple de ressource Patient utilisant exclusivement des données fictives.
- Vérifier la conformité structurelle de cet exemple à l'aide d'un validateur compatible avec HL7 FHIR R4.

## 5. Périmètre de l'étude

L'étude se concentre sur un scénario d'échange entre une plateforme de santé et une clinique destinataire.

Elle couvre les cinq dimensions suivantes :

1. **Confidentialité pendant la transmission :** protéger les informations médicales contre leur interception et leur divulgation.
2. **Contrôle des accès :** empêcher les consultations et les opérations non autorisées sur les dossiers médicaux.
3. **Identification :** garantir la correspondance entre le patient, son dossier et l'établissement destinataire.
4. **Intégrité et authenticité :** détecter et prévenir les modifications non autorisées des informations médicales.
5. **Stockage et traitement :** limiter l'exposition des données sensibles et assurer la protection des opérations associées.

L'étude porte sur l'analyse des risques et la proposition de mécanismes de protection. Elle ne constitue pas un audit de l'infrastructure interne d'AmbuLink et ne prétend pas décrire les mécanismes effectivement déployés sur sa plateforme.

## 6. Démarche adoptée

La démarche suivie est organisée en plusieurs étapes.

### Étape 1 – Compréhension de HL7 FHIR

Étudier le rôle du standard FHIR dans l'interopérabilité des systèmes de santé et comprendre la structure d'une ressource Patient.

### Étape 2 – Identification et analyse des risques

Identifier cinq risques associés à l'envoi d'un dossier médical à une clinique, puis étudier pour chacun les scénarios possibles, les conséquences et les mesures de protection adaptées.

### Étape 3 – Étude des mécanismes de sécurité

Examiner les mécanismes permettant de sécuriser les échanges, notamment TLS, OAuth 2.0, OpenID Connect, SMART on FHIR, les contrôles d'accès et les mécanismes de traçabilité.

### Étape 4 – Illustration avec une ressource Patient

Créer un exemple JSON de ressource Patient conforme à la structure de base de HL7 FHIR R4, en utilisant exclusivement des données fictives.

### Étape 5 – Vérification de la ressource

Soumettre l'exemple à un validateur compatible avec HL7 FHIR R4 et effectuer une vérification complémentaire de sa syntaxe JSON.

### Étape 6 – Perspectives personnelles

Présenter des pistes d'amélioration inspirées d'un projet académique antérieur portant sur la sécurité des architectures SDN, notamment le chiffrement homomorphe CKKS et la blockchain pour la traçabilité.

Ces pistes sont présentées comme des perspectives d'adaptation au contexte d'AmbuLink et non comme des fonctionnalités déjà développées ou déployées dans sa plateforme.

## 7. Organisation du travail

Le dépôt est organisé en plusieurs parties complémentaires :

- **Introduction :** présentation du contexte, de la problématique et des objectifs.
- **Analyse des risques :** étude détaillée des cinq risques et des mesures de protection proposées.
- **Validation FHIR :** présentation de l'exemple Patient, de la procédure de validation et de ses résultats.
- **Perspectives personnelles :** présentation du lien avec le PFA et des améliorations envisageables.
- **Conclusion et références :** synthèse du travail et sources techniques utilisées.

## 8. Précautions et limites

Toutes les données utilisées dans les exemples sont fictives et ne correspondent à aucun patient réel.

Les mécanismes de sécurité présentés constituent des mesures proposées dans le cadre de cette étude. Leur efficacité dépend de leur implémentation correcte et de leur configuration dans l'environnement concerné.

La validation structurelle d'une ressource FHIR ne garantit pas, à elle seule, sa conformité à un profil métier spécifique, la véracité des informations médicales ou son acceptation par une plateforme particulière.

Enfin, les perspectives personnelles relatives au chiffrement homomorphe et à la blockchain sont distinguées des travaux effectivement réalisés dans le cadre de ce dossier.

---

**Auteure :** Safa Marzouk  
**Établissement :** ENET'Com – Sfax  
**Spécialité :** Génie des Télécommunications – Option Cybersécurité  
**Année universitaire :** 2026–2027