# Analyse des risques de sécurité – Échange de données de santé (HL7 FHIR)

## 1. Introduction

L'échange d'un dossier médical entre une plateforme de santé et une clinique implique la circulation et le traitement d'informations particulièrement sensibles.

Ces informations doivent être protégées contre les accès non autorisés, les interceptions, les erreurs d'identification et les modifications malveillantes.

L'analyse suivante présente cinq risques associés à ce scénario. Pour chacun, les actifs concernés, les menaces, les conséquences, les mesures de protection et les tests de sécurité envisagés sont précisés.

Les mesures décrites constituent des recommandations techniques. Elles ne signifient pas que ces mécanismes sont déjà déployés dans l'infrastructure d'AmbuLink.

## 2. Analyse détaillée des cinq risques

### 2.1. Risque 1 – Interception et divulgation des données médicales pendant leur transmission

#### Description du risque

Lors de l'envoi d'un dossier médical depuis une plateforme de santé vers une clinique, les données peuvent transiter par différents réseaux et équipements intermédiaires.

Si les communications ne sont pas correctement sécurisées, un attaquant ayant accès au réseau peut intercepter les échanges et tenter de consulter les informations médicales transmises.

Ce risque concerne notamment les données personnelles et médicales contenues dans les ressources HL7 FHIR : identité du patient, antécédents, diagnostics, traitements et résultats d'examens.

#### Scénario de menace

Un attaquant connecté à un réseau compromis tente d'intercepter les communications entre la plateforme de santé et la clinique.

En l'absence de chiffrement approprié, il peut récupérer le contenu des échanges. Il peut également tenter une attaque de type Man-in-the-Middle (MITM), consistant à s'interposer entre les deux systèmes pour observer ou modifier les communications.

#### Actifs concernés

- Données personnelles et médicales du patient.
- Ressources FHIR échangées.
- Communications entre la plateforme et la clinique.
- Identité des systèmes communicants.

#### Conséquences possibles

- Divulgation d'informations médicales confidentielles.
- Atteinte à la vie privée du patient.
- Exposition de données personnelles sensibles.
- Modification des données si les mécanismes d'intégrité sont insuffisants.

#### Mesures de protection

**A. Utilisation de HTTPS et TLS**

Toutes les communications avec les API FHIR doivent utiliser HTTPS.

TLS 1.3 doit être privilégié. TLS 1.2 peut être accepté lorsque sa configuration respecte les recommandations de sécurité actuelles, notamment la RFC 9325.

Les protocoles SSLv2, SSLv3, TLS 1.0 et TLS 1.1 doivent être désactivés.

TLS protège la confidentialité et l'intégrité des données pendant leur transmission sur une connexion sécurisée.

**B. Vérification des certificats numériques**

Le client doit vérifier le certificat présenté par le serveur afin de confirmer son identité.

Cette vérification comprend notamment :

- La validité de la chaîne de certification.
- La correspondance entre le nom du serveur et le certificat.
- La période de validité.
- La confiance accordée à l'autorité de certification.

Un certificat invalide, expiré ou non approuvé doit entraîner le refus de la connexion.

**C. Utilisation de mTLS lorsque nécessaire**

Pour les communications entre systèmes de santé, Mutual TLS (mTLS) peut être utilisé.

Contrairement à une connexion TLS classique, mTLS permet au client et au serveur de présenter chacun un certificat afin de vérifier mutuellement leur identité.

Cette approche renforce l'authentification des systèmes communicants.

**D. Sécurisation des équipements intermédiaires**

Lorsque les données traversent des proxys, des passerelles API ou d'autres services intermédiaires, chaque liaison doit être sécurisée.

Les points de terminaison TLS doivent être identifiés et les services intermédiaires ne doivent accéder aux données en clair que lorsque cela est nécessaire.

Il faut souligner que TLS protège une connexion entre deux terminaisons. Si une passerelle déchiffre les données avant de les retransmettre, la protection de la première connexion ne garantit pas automatiquement leur confidentialité sur l'ensemble du parcours.

Lorsqu'une garantie d'intégrité persistante est nécessaire au-delà de ces intermédiaires, une signature numérique adaptée peut être envisagée.

#### Tests de sécurité

| Test | Résultat attendu |
|---|---|
| Accéder à l'API en HTTP non sécurisé | Refus de la connexion ou redirection HTTPS sans transmission de données sensibles en HTTP |
| Présenter un certificat serveur expiré | Connexion refusée |
| Présenter un certificat non approuvé | Connexion refusée |
| Présenter un certificat client non approuvé en mTLS | Connexion refusée |
| Vérifier le trafic réseau pendant un échange | Contenu applicatif illisible |

#### Évaluation du risque

- Vraisemblance : Élevée.
- Impact : Critique.
- Risque résiduel attendu : Faible si les communications et les certificats sont correctement configurés.

#### Responsable de la protection

Administrateur de la plateforme et administrateur de l'infrastructure réseau.

---

### 2.2. Risque 2 – Accès non autorisé aux dossiers médicaux

#### Description du risque

Un utilisateur peut être correctement authentifié sans pour autant être autorisé à consulter tous les dossiers médicaux.

Une mauvaise configuration des permissions ou une vérification insuffisante des autorisations au niveau des ressources FHIR peut permettre à un professionnel d'accéder aux informations d'un patient qui ne relève pas de sa prise en charge.

Ce risque concerne également l'utilisation abusive de jetons d'accès OAuth 2.0 volés, expirés ou destinés à une autre application.

#### Scénario de menace

Un professionnel de santé disposant d'un compte valide tente de consulter le dossier d'un patient qui ne lui est pas attribué.

Il peut également modifier l'identifiant d'une ressource Patient dans une requête API pour essayer d'obtenir les informations d'un autre patient.

Cette situation correspond notamment à une vulnérabilité de type BOLA (Broken Object Level Authorization).

Un autre scénario concerne un attaquant qui récupère un jeton d'accès valide et tente de l'utiliser pour accéder à des ressources au-delà des autorisations accordées.

#### Actifs concernés

- Ressources Patient et autres ressources médicales.
- Comptes des professionnels de santé.
- Jetons d'accès OAuth 2.0.
- Permissions et relations entre professionnels, patients et établissements.

#### Conséquences possibles

- Consultation non autorisée de dossiers médicaux.
- Divulgation de données personnelles.
- Modification ou suppression de ressources.
- Utilisation frauduleuse d'un compte ou d'un jeton d'accès.
- Atteinte à la confidentialité et à la confiance des patients.

#### Mesures de protection

**A. Authentification avec OpenID Connect**

OpenID Connect (OIDC) doit être utilisé pour vérifier l'identité de l'utilisateur.

Il constitue une couche d'identité construite au-dessus d'OAuth 2.0 et permet à l'application de recevoir des informations relatives à l'utilisateur authentifié.

Il est important de distinguer les deux mécanismes :

- OpenID Connect : authentification et informations d'identité.
- OAuth 2.0 : délégation et autorisation d'accès aux ressources.

OAuth 2.0 seul ne constitue pas un protocole d'authentification de l'utilisateur.

**B. Autorisation avec OAuth 2.0 et SMART on FHIR**

OAuth 2.0 permet de déléguer les autorisations d'accès aux ressources médicales.

SMART on FHIR complète cette approche en définissant un cadre d'autorisation adapté aux applications de santé.

Le processus peut être organisé comme suit :

1. L'application découvre les paramètres d'autorisation exposés par le serveur FHIR.
2. Le professionnel est redirigé vers le serveur d'autorisation.
3. Il s'authentifie et autorise l'application.
4. L'application utilise le flux Authorization Code avec PKCE pour obtenir un jeton d'accès.
5. Les scopes SMART définissent les catégories de ressources et les opérations demandées.
6. Le serveur FHIR vérifie le jeton et les permissions effectives avant de traiter chaque requête.

Pour les applications interactives concernées, Authorization Code avec PKCE est recommandé. Le flux Implicit ne doit pas être utilisé pour les nouvelles applications.

**C. Contrôle d'accès combiné : RBAC, ABAC et ReBAC**

Les scopes SMART ne suffisent pas à garantir que l'utilisateur peut accéder à un patient particulier.

Il est nécessaire de compléter ces autorisations par des contrôles adaptés au contexte.

Trois approches peuvent être combinées :

- **RBAC (Role-Based Access Control) :** les permissions dépendent du rôle attribué à l'utilisateur, par exemple médecin, infirmier ou administrateur.
- **ABAC (Attribute-Based Access Control) :** la décision dépend d'attributs tels que l'établissement, le service, la finalité de l'accès ou la sensibilité des données.
- **ReBAC (Relationship-Based Access Control) :** la décision prend en compte les relations entre le professionnel, le patient et l'équipe de soins.

Le consentement du patient doit également être pris en compte lorsque le cadre juridique et le contexte de traitement l'exigent.

Ces mécanismes sont complémentaires et ne doivent pas être considérés comme interchangeables.

**D. Vérification des autorisations au niveau de chaque ressource**

Le serveur FHIR doit vérifier les droits effectifs pour chaque ressource demandée.

Cette vérification doit également être appliquée :

- Aux requêtes de recherche FHIR.
- Aux résultats contenant plusieurs ressources.
- Aux opérations de lecture, création, modification et suppression.
- Aux références entre ressources lorsque leur consultation expose des informations supplémentaires.

Il ne suffit pas de vérifier que l'utilisateur possède un rôle autorisé.

Le serveur doit notamment s'assurer que le professionnel possède une relation ou une autorisation valable pour le patient concerné.

Cette approche contribue à prévenir les attaques BOLA.

**E. Validation stricte des jetons OAuth 2.0**

Avant d'autoriser l'accès à une ressource, le serveur doit vérifier la validité du jeton présenté.

Pour un jeton JWT signé, les vérifications doivent notamment porter sur :

- La signature cryptographique et la confiance accordée à la clé utilisée.
- L'émetteur (`iss`).
- Le destinataire (`aud`).
- La date d'expiration (`exp`).
- La date de début de validité (`nbf`), lorsqu'elle est présente.
- Les scopes et les permissions.
- Le contexte d'accès associé à la demande.

Pour les jetons opaques, le serveur peut utiliser un mécanisme d'introspection auprès du serveur d'autorisation.

La présence d'un format JWT valide ou d'une date d'expiration future ne suffit donc pas à autoriser une requête.

**F. Gestion de la durée de vie et de la révocation**

Les jetons d'accès doivent avoir une durée de validité limitée.

Un mécanisme de révocation doit être prévu lorsqu'un jeton est compromis ou lorsque les autorisations d'un utilisateur changent.

Pour les JWT autonomes, une stratégie adaptée est nécessaire, car leur validation locale ne garantit pas automatiquement la prise en compte immédiate d'une révocation.

Les jetons doivent également être protégés contre leur exposition dans les journaux, les URL et les messages d'erreur.

Lorsque le contexte le justifie, des mécanismes de liaison du jeton au client, comme mTLS ou DPoP, peuvent réduire les possibilités de réutilisation frauduleuse.

#### Tests de sécurité

| Test | Résultat attendu |
|---|---|
| Utilisateur possédant les autorisations nécessaires | Accès autorisé |
| Utilisateur sans rôle suffisant | Accès refusé |
| Consultation d'un patient hors périmètre | Accès refusé |
| Accès depuis un établissement non autorisé | Accès refusé |
| Modification de l'identifiant Patient dans une requête | Accès refusé |
| Jeton avec signature invalide | Accès refusé |
| Jeton provenant d'un émetteur non approuvé | Accès refusé |
| Jeton destiné à une autre API | Accès refusé |
| Jeton expiré ou révoqué | Accès refusé |
| Scopes insuffisants | Accès refusé |
| Réutilisation d'un jeton lié à un autre client | Rejet lorsque le mécanisme de liaison est appliqué |
| Échange d'un code d'autorisation sans le vérificateur PKCE correspondant | Échange refusé |

#### Évaluation du risque

- Vraisemblance : Élevée.
- Impact : Critique.
- Risque résiduel attendu : Faible à modéré, selon la qualité de l'application des politiques d'accès et de la gestion des jetons.

#### Responsable de la protection

Administrateur de la plateforme, responsable de la gestion des identités et administrateur du serveur FHIR.

---

### 2.3. Risque 3 – Mauvaise identification du patient ou du destinataire

#### Description du risque

Lors d'un échange entre plusieurs établissements de santé, une erreur d'identification peut conduire à associer un dossier médical au mauvais patient ou à transmettre des informations à une clinique non prévue.

L'utilisation d'un identifiant technique FHIR ne suffit pas, à elle seule, à garantir l'identité réelle d'un patient.

Les systèmes de santé peuvent utiliser des référentiels d'identification différents, ce qui augmente le risque de doublons, de collisions ou de correspondances incorrectes.

#### Scénario de menace

Une plateforme reçoit une demande de transmission d'un dossier médical.

En raison d'un identifiant mal renseigné, d'un doublon ou d'une correspondance incorrecte entre deux référentiels, le dossier d'un patient est associé à une autre personne.

Un autre scénario consiste à transmettre les informations vers un établissement dont l'identité n'a pas été correctement vérifiée.

#### Actifs concernés

- Identité du patient.
- Identifiants métier et logiques.
- Ressources Patient.
- Référentiels d'identité.
- Identité de la clinique destinataire.

#### Conséquences possibles

- Divulgation du dossier d'un patient à une autre personne.
- Erreur dans la prise en charge médicale.
- Association incorrecte des diagnostics et traitements.
- Violation de la confidentialité.
- Perte de confiance dans les échanges entre établissements.

#### Mesures de protection

**A. Utilisation structurée des identifiants FHIR**

La ressource Patient doit utiliser le champ `identifier` pour représenter les identifiants métier.

Chaque identifiant doit comporter :

- `identifier.system` : le système ou l'autorité qui attribue l'identifiant.
- `identifier.value` : la valeur de l'identifiant.

Il faut distinguer :

- `Patient.id` : identifiant logique de la ressource dans le serveur FHIR.
- `Patient.identifier` : identifiant métier utilisé pour reconnaître le patient dans un système donné.

Un identifiant ne doit donc pas être interprété indépendamment de son système d'attribution.

**B. Vérification de l'autorité émettrice**

Le système doit vérifier l'origine et la fiabilité du référentiel qui a attribué l'identifiant.

Les règles de correspondance entre les systèmes d'identification doivent être définies avant tout rapprochement.

**C. Mise en place de règles de rapprochement des identités**

Lorsque plusieurs établissements utilisent des identifiants différents, un mécanisme de rapprochement des identités peut être envisagé, par exemple un Master Patient Index (MPI).

Ce mécanisme doit prendre en compte plusieurs attributs disponibles et autorisés, afin d'identifier les correspondances possibles.

Il doit notamment prévoir :

- La détection des doublons.
- La gestion des identifiants multiples.
- La gestion des fusions et corrections d'identités.
- La détection des correspondances ambiguës.
- Une validation humaine lorsque le niveau de confiance est insuffisant.

Une correspondance automatique ne doit pas être considérée comme fiable lorsque plusieurs patients peuvent correspondre aux mêmes informations.

**D. Vérification du destinataire**

Avant l'envoi, la plateforme doit vérifier l'identité de la clinique destinataire et s'assurer que celle-ci est autorisée à recevoir le dossier.

Cette vérification peut s'appuyer sur les informations d'identification de l'organisation, ses certificats et les autorisations définies dans le processus d'échange.

**E. Vérification avant transmission**

Une dernière vérification doit confirmer la correspondance entre le patient sélectionné, le dossier concerné et l'établissement destinataire.

En cas d'ambiguïté ou d'incohérence, la transmission doit être suspendue jusqu'à clarification.

#### Tests de sécurité

| Test | Résultat attendu |
|---|---|
| Utiliser un identifiant métier inconnu | Identification refusée |
| Présenter deux patients avec des identifiants ambigus | Vérification complémentaire requise |
| Utiliser deux identifiants provenant de systèmes différents | Correspondance vérifiée avec leur système d'origine |
| Associer un dossier au mauvais patient | Transmission bloquée |
| Envoyer un dossier à une clinique non autorisée | Transmission refusée |
| Présenter une correspondance d'identité incertaine | Validation humaine requise |

#### Évaluation du risque

- Vraisemblance : Moyenne.
- Impact : Critique.
- Risque résiduel attendu : Faible à modéré selon la qualité des référentiels et des règles de rapprochement.

#### Responsable de la protection

Responsable de la gestion des identités patients et administrateur de la plateforme d'échange.

---

### 2.4. Risque 4 – Modification ou altération des informations médicales

#### Description du risque

Les informations médicales peuvent être modifiées volontairement ou accidentellement pendant leur transmission, leur traitement ou leur stockage.

Une modification non autorisée d'un diagnostic, d'une prescription ou d'un résultat d'examen peut affecter la prise en charge du patient.

Il est également possible qu'une ressource soit structurellement valide au format FHIR tout en contenant des informations falsifiées ou incorrectes.

Il est donc nécessaire de distinguer la conformité structurelle, l'intégrité cryptographique, l'authenticité de l'émetteur et l'exactitude clinique.

#### Scénario de menace

Un attaquant ayant obtenu un accès non autorisé à un système tente de modifier une ressource Observation ou Condition.

Il peut également remplacer une ressource par une autre ou modifier une information médicale de manière à ce que le document reste syntaxiquement valide et conforme à la structure FHIR.

#### Actifs concernés

- Ressources médicales FHIR.
- Diagnostics, traitements et résultats d'examens.
- Historique des versions.
- Identité des auteurs et systèmes producteurs.
- Journaux de sécurité.

#### Conséquences possibles

- Modification de données médicales.
- Prise de décision clinique sur des informations incorrectes.
- Perte de confiance dans les dossiers échangés.
- Difficulté à identifier l'origine d'une modification.
- Altération de l'historique des opérations.

#### Mesures de protection

**A. Validation structurelle et métier FHIR**

Chaque ressource doit être vérifiée conformément à la version FHIR utilisée et, lorsque cela est défini, au profil métier applicable.

La validation peut notamment contrôler :

- La structure JSON.
- Les types de données.
- Les cardinalités.
- Les codes et systèmes de codage.
- Les contraintes des profils FHIR.
- Les règles métier complémentaires.

Il est important de préciser qu'une ressource FHIR valide n'est pas nécessairement exacte sur le plan médical.

La validation FHIR ne permet pas, à elle seule, de détecter une falsification sémantiquement valide.

**B. Protection de l'intégrité des données**

TLS protège l'intégrité des données pendant leur transmission sur une connexion sécurisée.

Pour détecter une modification persistante au-delà d'un canal de communication, une empreinte cryptographique SHA-256 peut être calculée et comparée à une valeur de référence protégée.

Cependant, une empreinte seule ne garantit pas l'authenticité : un attaquant capable de modifier simultanément la ressource et son empreinte pourrait contourner ce contrôle.

Une signature numérique peut donc être envisagée lorsqu'une preuve cryptographique de l'origine et de l'intégrité est nécessaire.

**C. Utilisation des signatures numériques**

La signature doit porter sur une représentation précisément définie des données médicales.

Sa mise en œuvre nécessite notamment :

- Une représentation stable et non ambiguë du contenu signé.
- Un algorithme de signature approprié.
- Un certificat ou une clé publique de vérification fiable.
- Une gestion du cycle de vie des certificats.
- Des mécanismes de vérification de validité et de révocation.

HL7 FHIR R4 prévoit notamment l'utilisation de signatures dans le contexte de Provenance.

Le format exact, le contenu signé et les conditions de vérification doivent être définis dans le profil et l'architecture retenus.

**D. Utilisation de FHIR Provenance**

La ressource Provenance permet de documenter l'origine d'une ressource et les agents ou activités associés à sa création, sa modification ou sa transmission.

Elle peut notamment contribuer à identifier l'auteur d'une opération et la version concernée.

Lorsqu'elle est utilisée avec une signature, elle peut également contribuer à vérifier l'authenticité et l'intégrité du contenu signé.

**E. Journalisation des événements avec AuditEvent**

FHIR AuditEvent permet de représenter les événements liés à l'utilisation et à la sécurité du système.

Il peut notamment servir à enregistrer :

- Les consultations de ressources.
- Les créations et modifications.
- Les accès refusés.
- Les opérations administratives.
- Les événements de sécurité.

Les journaux doivent être protégés contre les modifications non autorisées, avec des accès limités et une politique de conservation adaptée.

Il faut distinguer les trois mécanismes :

- **Provenance :** décrit l'origine et les activités associées à une ressource.
- **AuditEvent :** décrit les événements liés à l'utilisation et à la sécurité du système.
- **Historique REST FHIR (`_history`) :** permet de consulter les versions successives d'une ressource lorsque cette fonctionnalité est prise en charge par le serveur.

Ces mécanismes sont complémentaires et ne garantissent pas automatiquement une conservation exhaustive ou inviolable des informations.

**F. Vérification de l'exactitude clinique**

Les contrôles techniques ne remplacent pas la validation médicale.

La cohérence des diagnostics, prescriptions et résultats doit être vérifiée selon les règles métier applicables et, lorsque cela est nécessaire, par un professionnel habilité.

#### Tests de sécurité

| Test | Résultat attendu |
|---|---|
| Soumettre un JSON mal formé | Validation refusée |
| Soumettre une ressource non conforme au profil applicable | Erreur de validation signalée |
| Modifier une ressource après calcul de son empreinte | Différence détectée |
| Modifier un contenu signé | Vérification de signature échouée |
| Présenter un certificat de signature non fiable | Signature non approuvée |
| Consulter l'origine d'une modification | Informations Provenance disponibles si enregistrées |
| Consulter un événement d'accès | Événement AuditEvent disponible si journalisé |
| Consulter une version précédente | Historique disponible si pris en charge par le serveur |

#### Évaluation du risque

- Vraisemblance : Moyenne.
- Impact : Critique.
- Risque résiduel attendu : Faible à modéré selon les contrôles d'intégrité, de signature et de gouvernance des modifications.

#### Responsable de la protection

Administrateur du serveur FHIR, responsable de la sécurité et professionnels habilités pour la validation métier.

---

### 2.5. Risque 5 – Exposition des données médicales pendant leur stockage

#### Description du risque

Les dossiers médicaux peuvent être exposés lorsqu'ils sont enregistrés dans des bases de données, des espaces de stockage ou des sauvegardes insuffisamment protégés.

Une mauvaise gestion des permissions, une configuration incorrecte du stockage ou une fuite de clés cryptographiques peut permettre à un attaquant d'accéder aux informations médicales.

Ce risque concerne également les copies de sauvegarde, qui doivent bénéficier d'un niveau de protection équivalent à celui des données originales.

#### Scénario de menace

Un attaquant exploite une mauvaise configuration d'une base de données ou un compte disposant de privilèges excessifs pour accéder aux dossiers médicaux stockés.

Il peut également récupérer une sauvegarde insuffisamment protégée ou accéder aux données à la suite d'une compromission du système de gestion des clés.

#### Actifs concernés

- Bases de données médicales.
- Ressources FHIR stockées.
- Sauvegardes.
- Clés cryptographiques.
- Comptes et permissions d'administration.

#### Conséquences possibles

- Divulgation de dossiers médicaux.
- Exposition de données personnelles sensibles.
- Compromission de plusieurs dossiers à la suite d'un accès privilégié.
- Utilisation frauduleuse des clés cryptographiques.
- Perte de confidentialité des données stockées.

#### Mesures de protection

**A. Chiffrement des données au repos**

Les bases de données, les espaces de stockage et les sauvegardes contenant des informations médicales doivent être chiffrés.

Le chiffrement doit être configuré avec des algorithmes et des paramètres cryptographiques reconnus.

Les données ne doivent pas être accessibles en clair à partir d'un support de stockage récupéré sans les mécanismes de déchiffrement autorisés.

**B. Gestion sécurisée des clés cryptographiques**

Les clés utilisées pour protéger les données doivent être séparées des données chiffrées.

Leur gestion doit prévoir :

- Un stockage sécurisé.
- Un accès limité aux composants autorisés.
- Une séparation des responsabilités.
- Une rotation périodique adaptée.
- Des mécanismes de révocation et de remplacement.
- Une protection contre leur exposition dans les journaux ou les fichiers de configuration.

Une solution de gestion centralisée des clés ou un HSM peut être envisagé selon les exigences de l'architecture.

**C. Contrôle des accès aux bases de données**

Les comptes techniques doivent disposer uniquement des permissions nécessaires à leurs fonctions.

Il convient notamment de :

- Limiter les privilèges des comptes applicatifs.
- Séparer les comptes d'administration et les comptes de service.
- Restreindre les accès aux bases de données.
- Désactiver les comptes inutilisés.
- Protéger les interfaces d'administration.
- Surveiller les accès inhabituels.

**D. Protection des sauvegardes**

Les sauvegardes doivent être chiffrées et accessibles uniquement aux personnes et services autorisés.

Il faut également prévoir :

- Des contrôles d'intégrité des sauvegardes.
- Une politique de conservation.
- Une séparation des accès.
- Des tests périodiques de restauration.
- Une protection contre la suppression ou la modification non autorisée.

**E. Protection des environnements de traitement**

Les systèmes qui déchiffrent ou manipulent les données médicales doivent être protégés par des contrôles d'accès et une séparation des privilèges.

Les données doivent être exposées uniquement aux composants qui en ont besoin.

Les journaux techniques ne doivent pas contenir de données médicales complètes, de secrets ou de clés cryptographiques.

#### Tests de sécurité

| Test | Résultat attendu |
|---|---|
| Accéder à une base de données sans autorisation | Accès refusé |
| Accéder à une sauvegarde sans les permissions nécessaires | Accès refusé |
| Examiner les permissions d'un compte applicatif | Privilèges limités aux opérations nécessaires |
| Vérifier le stockage des clés | Clés séparées des données chiffrées |
| Tenter d'accéder aux données stockées sans autorisation | Données protégées et accès refusé |
| Restaurer une sauvegarde de test | Restauration réussie et intégrité vérifiée |
| Rechercher des données médicales dans les journaux techniques | Absence de données sensibles non nécessaires |

#### Évaluation du risque

- Vraisemblance : Moyenne.
- Impact : Critique.
- Risque résiduel attendu : Faible à modéré selon la qualité du chiffrement, de la gestion des clés et des contrôles d'accès.

#### Responsable de la protection

Administrateur des bases de données, administrateur de l'infrastructure et responsable de la gestion des clés cryptographiques.

---

## 3. Synthèse du registre des risques

Le tableau suivant résume les cinq risques identifiés et les principales mesures de protection proposées.

| N° | Risque | Actifs principaux | Vraisemblance | Impact | Mesures principales |
|---|---|---|---|---|---|
| 1 | Interception pendant la transmission | Communications et ressources FHIR | Élevée | Critique | HTTPS, TLS, mTLS, certificats |
| 2 | Accès non autorisé | Dossiers, comptes et jetons | Élevée | Critique | OIDC, OAuth 2.0, SMART, RBAC, ABAC, ReBAC |
| 3 | Mauvaise identification | Patient, identifiants et destinataire | Moyenne | Critique | Référentiels fiables, rapprochement d'identités, vérification du destinataire |
| 4 | Modification des informations | Ressources FHIR et historiques | Moyenne | Critique | Validation, signatures, Provenance, AuditEvent |
| 5 | Exposition pendant le stockage | Bases de données, sauvegardes et clés | Moyenne | Critique | Chiffrement au repos, gestion des clés, moindre privilège |

Les évaluations de vraisemblance et d'impact constituent une appréciation qualitative préliminaire. Elles ne reposent pas sur des mesures statistiques ou un audit d'une infrastructure réelle.

Le risque résiduel dépend de la mise en œuvre effective des mesures proposées et de leur vérification dans l'environnement concerné.

## 4. Disponibilité : limite du périmètre étudié

La disponibilité constitue également un objectif essentiel de la sécurité des échanges de données de santé.

Des menaces telles que les attaques par déni de service (DoS), la saturation des recherches ou des exports FHIR, les ransomwares, les pannes de réseau ou l'indisponibilité d'une clinique peuvent empêcher l'accès aux informations nécessaires à la prise en charge des patients.

Ces menaces nécessiteraient une analyse spécifique portant notamment sur la protection contre les attaques DoS, la limitation des requêtes, la redondance des services, les sauvegardes et les procédures de reprise après incident.

La présente analyse étant limitée aux cinq risques principaux liés à la confidentialité, à l'accès, à l'identification, à l'intégrité et au stockage, la disponibilité n'est pas développée comme un sixième risque.

Elle constitue néanmoins un axe complémentaire à prendre en compte dans une étude de sécurité plus complète.

## 5. Limites et distinction des perspectives personnelles

Les mesures de protection présentées dans ce document sont des recommandations techniques. Leur présence dans cette analyse ne signifie pas qu'elles sont déjà implémentées ou vérifiées dans l'infrastructure d'AmbuLink.

Les technologies de chiffrement homomorphe CKKS, de gestion de clés avec HashiCorp Vault et de blockchain ne sont pas considérées ici comme des protections directement déployées.

Elles seront présentées séparément dans le document consacré aux perspectives personnelles, en lien avec les travaux réalisés dans le cadre du PFA.

Cette séparation permet de distinguer les mécanismes fondamentaux nécessaires à la sécurisation des échanges de santé des pistes d'amélioration issues d'une expérience académique antérieure.

## Références techniques

1. HL7 FHIR R4 – Security : https://hl7.org/fhir/R4/security.html
2. HL7 FHIR R4 – Provenance : https://hl7.org/fhir/R4/provenance.html
3. HL7 FHIR R4 – AuditEvent : https://hl7.org/fhir/R4/auditevent.html
4. HL7 FHIR R4 – Signatures : https://hl7.org/fhir/R4/signatures.html
5. HL7 FHIR R4 – Validation : https://hl7.org/fhir/R4/validation.html
6. SMART App Launch – Scopes and Launch Context : https://hl7.org/fhir/smart-app-launch/scopes-and-launch-context.html
7. OpenID Connect Core 1.0 : https://openid.net/specs/openid-connect-core-1_0.html
8. OAuth 2.0 Security Best Current Practice – RFC 9700 : https://www.rfc-editor.org/rfc/rfc9700.html
9. OAuth 2.0 Token Introspection – RFC 7662 : https://www.rfc-editor.org/rfc/rfc7662.html
10. TLS 1.3 – RFC 9846 : https://www.rfc-editor.org/rfc/rfc9846.html
11. Recommendations for Secure Use of TLS and DTLS – RFC 9325 : https://www.rfc-editor.org/rfc/rfc9325.html
12. OWASP API Security – Broken Object Level Authorization : https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/