# Contributions personnelles et perspectives d'amélioration

## 1. Introduction

Dans le cadre de ce travail sur la sécurisation des échanges de données de santé, plusieurs mécanismes complémentaires peuvent être envisagés afin de renforcer la traçabilité des opérations et la confidentialité des informations médicales.

Ces perspectives s'appuient sur des technologies étudiées et mises en œuvre dans le cadre d'un précédent Projet de Fin d'Année (PFA) consacré à la sécurisation des architectures SDN par la blockchain et le chiffrement homomorphe.

L'objectif est d'étudier comment certains principes de cette expérience peuvent être adaptés au contexte d'AmbuLink, sans prétendre que ces extensions sont déjà intégrées à sa plateforme.

Deux axes sont retenus :

- L'utilisation de la blockchain pour renforcer la traçabilité et la vérifiabilité des événements de sécurité.
- L'utilisation du chiffrement homomorphe pour permettre certains traitements sur des données médicales sans les déchiffrer préalablement.

## 2. Référence au projet académique réalisé

**Intitulé du PFA :** Sécurité du SDN par Blockchain et Chiffrement Homomorphe.

Ce projet avait pour objectif de concevoir une architecture SDN multicouche reposant sur une approche Zero Trust afin de sécuriser les échanges de données entre plusieurs entités du secteur médical.

Les principales technologies utilisées étaient :

| Technologie | Utilisation dans le PFA |
|---|---|
| NS-3 | Simulation de l'architecture SDN et des échanges réseau |
| Blockchain simulée | Participation à la décision d'autorisation des flux avec les états ALLOW/DENY |
| CKKS | Chiffrement homomorphe des métadonnées |
| TenSEAL | Mise en œuvre du chiffrement homomorphe CKKS |
| HashiCorp Vault | Gestion sécurisée des clés par nœud |
| HTML5 / JavaScript | Tableau de bord de supervision |

Ce projet a permis d'étudier la complémentarité entre les mécanismes de contrôle d'accès, la protection cryptographique des informations et la supervision de l'architecture.

Les deux perspectives suivantes proposent d'adapter certains de ces principes au scénario d'échange de données médicales étudié dans le présent travail.

## 3. Première perspective – Blockchain pour la traçabilité des événements de sécurité

### 3.1. Problématique

Lorsqu'un dossier médical est consulté, modifié ou transmis entre plusieurs établissements, il est important de conserver une trace fiable des opérations réalisées.

Les mécanismes FHIR AuditEvent et Provenance permettent de représenter respectivement les événements liés à la sécurité et l'origine des ressources.

Cependant, la protection de ces journaux contre les modifications non autorisées reste une exigence importante.

Une modification ou une suppression non détectée d'un événement pourrait compliquer l'investigation d'un incident et remettre en question la fiabilité des informations de traçabilité.

### 3.2. Solution proposée

Une blockchain permissionnée pourrait être étudiée comme mécanisme complémentaire de vérification de l'intégrité des journaux d'audit.

Le principe consiste à conserver les événements détaillés hors de la blockchain, dans un système de journalisation sécurisé, puis à enregistrer sur la blockchain leurs empreintes cryptographiques.

Chaque événement peut être représenté par un enregistrement contenant notamment :

- Un identifiant technique de l'événement.
- Le type d'opération réalisée.
- La date et l'heure de l'événement.
- L'identifiant pseudonymisé du système ou de l'acteur concerné.
- L'empreinte cryptographique de l'enregistrement d'audit.

Une empreinte SHA-256 peut être calculée à partir d'une représentation canonique de l'événement.

Cette empreinte est ensuite enregistrée dans un registre distribué permissionné.

Lors d'une vérification ultérieure, l'empreinte de l'événement conservé hors chaîne est recalculée et comparée à celle enregistrée dans la blockchain.

Une différence indique que le contenu vérifié ne correspond plus à l'empreinte initialement enregistrée.

### 3.3. Enchaînement proposé

1. Un professionnel réalise une opération sur une ressource médicale.
2. Le système génère un événement d'audit, par exemple avec FHIR AuditEvent.
3. L'événement détaillé est conservé dans un stockage sécurisé.
4. Une empreinte cryptographique est calculée.
5. Cette empreinte est enregistrée dans la blockchain permissionnée.
6. Lors d'un audit, l'intégrité de l'événement est vérifiée par comparaison des empreintes.

### 3.4. Architecture conceptuelle

**Système de santé → FHIR AuditEvent → Stockage sécurisé des journaux → Calcul SHA-256 → Blockchain permissionnée**

La blockchain ne stocke pas les dossiers médicaux ni les données personnelles directement. Elle conserve uniquement les empreintes nécessaires à la vérification.

### 3.5. Apports attendus

- Détection des modifications apportées aux événements déjà enregistrés.
- Renforcement de la vérifiabilité de l'historique des opérations.
- Conservation d'une preuve cryptographique de l'empreinte enregistrée.
- Facilitation des audits de sécurité.
- Amélioration de la confiance entre les établissements participant aux échanges.

### 3.6. Limites et précautions

La blockchain ne garantit pas, à elle seule, que l'événement initialement enregistré est véridique.

Elle ne protège pas non plus automatiquement le système de stockage hors chaîne ni les clés utilisées pour signer ou valider les transactions.

Il est donc nécessaire de prévoir :

- Une authentification des systèmes autorisés à soumettre des événements.
- Une protection des clés cryptographiques.
- Une synchronisation fiable des horodatages.
- Une politique de conservation des journaux.
- Des contrôles d'accès au registre.
- Une gouvernance définissant les établissements autorisés à participer.

Les empreintes doivent être construites de manière à limiter les risques de divulgation indirecte d'informations personnelles.

Cette approche constitue un complément aux mécanismes FHIR AuditEvent et Provenance et ne les remplace pas.

## 4. Deuxième perspective – Chiffrement homomorphe CKKS pour la protection des données pendant leur traitement

### 4.1. Problématique

Le chiffrement classique protège principalement les données lorsqu'elles sont stockées ou transmises.

Cependant, lorsqu'une application doit effectuer un calcul sur des données chiffrées de manière classique, elle doit généralement les déchiffrer avant de réaliser le traitement.

Cette étape peut créer une exposition temporaire des informations médicales dans l'environnement de traitement.

Il est donc intéressant d'étudier des mécanismes permettant de réaliser certains calculs directement sur des données chiffrées.

### 4.2. Solution proposée

Le chiffrement homomorphe permet d'effectuer certaines opérations mathématiques sur des données chiffrées sans devoir les déchiffrer au préalable.

Le schéma CKKS (Cheon-Kim-Kim-Song) est particulièrement adapté aux calculs approximatifs sur des valeurs numériques.

Dans le contexte d'AmbuLink, il pourrait être étudié pour effectuer certains traitements statistiques sur des mesures médicales numériques, sans exposer directement les valeurs individuelles au composant chargé du calcul.

Par exemple, une clinique pourrait envisager de calculer une moyenne sur un ensemble de mesures médicales chiffrées, sous réserve que le calcul soit compatible avec les capacités du schéma et les exigences de précision.

### 4.3. Enchaînement proposé

1. Les mesures médicales numériques sont extraites des ressources concernées.
2. Les valeurs sont préparées et chiffrées avec CKKS.
3. Les données chiffrées sont transmises au composant de traitement.
4. Le calcul autorisé est effectué directement sur les données chiffrées.
5. Le résultat chiffré est retourné au système autorisé.
6. Le résultat est déchiffré par le détenteur autorisé de la clé secrète.

### 4.4. Technologies envisagées

| Technologie | Rôle proposé |
|---|---|
| CKKS | Chiffrement homomorphe des valeurs numériques |
| TenSEAL | Bibliothèque Python permettant d'utiliser CKKS |
| HashiCorp Vault | Gestion et protection des clés cryptographiques |
| HL7 FHIR | Représentation structurée des données médicales échangées |

L'utilisation de TenSEAL et de Vault dans cette perspective s'appuie sur l'expérience acquise dans le PFA.

Leur intégration dans une architecture AmbuLink nécessiterait toutefois une adaptation et une validation spécifiques.

### 4.5. Apports attendus

- Réduction de l'exposition des valeurs médicales pendant certains traitements.
- Possibilité de réaliser des calculs sur des données chiffrées.
- Protection supplémentaire des informations numériques sensibles.
- Complémentarité avec les mécanismes classiques de chiffrement et de contrôle d'accès.

### 4.6. Limites et précautions

Le chiffrement CKKS repose sur des calculs approximatifs. Il peut introduire des erreurs numériques qui doivent être évaluées selon le type de données et la précision clinique nécessaire.

Il présente également des coûts de calcul et de mémoire supérieurs à ceux de traitements classiques.

Son utilisation doit donc être limitée aux opérations compatibles avec le schéma, notamment certains calculs arithmétiques et statistiques.

Il ne permet pas automatiquement :

- De chiffrer et de traiter toutes les ressources FHIR sans adaptation.
- De réaliser des traitements complexes arbitraires.
- De garantir l'exactitude clinique des résultats.
- De remplacer l'authentification et le contrôle d'accès.
- De supprimer les risques liés à la gestion des clés.

Une étude de faisabilité doit être menée avant toute intégration dans un environnement de santé réel.

## 5. Correspondance entre les perspectives et les risques identifiés

Les deux perspectives complètent les mesures de sécurité présentées dans le document précédent.

| Perspective | Risque concerné | Contribution attendue |
|---|---|---|
| Blockchain et empreintes cryptographiques | Risque 4 – Modification ou altération des informations médicales | Renforcement de la vérifiabilité des événements d'audit |
| Chiffrement homomorphe CKKS | Risque 5 – Exposition des données pendant leur stockage et leur traitement | Réduction de l'exposition des données pendant certains calculs |

Ces technologies ne remplacent pas les mécanismes fondamentaux de sécurité.

La blockchain complète les mécanismes de journalisation et de traçabilité, tandis que CKKS constitue une protection complémentaire pour certains traitements numériques.

## 6. État des réalisations et perspectives

Il est important de distinguer les travaux effectivement réalisés dans le PFA des adaptations proposées pour le contexte AmbuLink.

| Élément | Réalisé dans le PFA | Adaptation envisagée pour AmbuLink |
|---|---|---|
| Blockchain | Simulation de décisions d'autorisation ALLOW/DENY dans une architecture SDN | Registre permissionné pour vérifier les empreintes des événements d'audit |
| CKKS / TenSEAL | Chiffrement homomorphe de métadonnées | Traitement de certaines mesures médicales numériques chiffrées |
| HashiCorp Vault | Gestion sécurisée des clés par nœud | Adaptation de la gestion des clés aux composants de l'architecture |
| Intégration FHIR | Non réalisée dans le cadre du PFA | Étude d'intégration avec les ressources et événements FHIR |

Les extensions proposées nécessitent une conception, une implémentation et des tests spécifiques avant de pouvoir être considérées comme des fonctionnalités opérationnelles.

## 7. Conclusion

L'expérience acquise dans le cadre du PFA consacré à la sécurité des architectures SDN par blockchain et chiffrement homomorphe constitue une base intéressante pour proposer des améliorations à la sécurisation des échanges de données de santé.

L'utilisation d'une blockchain permissionnée pour vérifier les empreintes des événements d'audit pourrait renforcer la traçabilité des opérations.

De son côté, le chiffrement homomorphe CKKS pourrait permettre certains traitements statistiques sur des mesures médicales numériques sans exposition préalable des valeurs individuelles en clair.

Ces deux perspectives sont complémentaires aux mécanismes standards de HL7 FHIR et aux mesures classiques de sécurité. Leur intérêt dépend toutefois de leur faisabilité, de leurs performances et de leur adaptation aux exigences de protection des données de santé.