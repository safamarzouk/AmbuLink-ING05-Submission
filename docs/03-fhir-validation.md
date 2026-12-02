# Validation de la ressource Patient – HL7 FHIR R4

## 1. Objectif

Cette étape consiste à vérifier que l'exemple de ressource Patient fourni dans ce projet respecte la structure de base du standard HL7 FHIR R4 (4.0.1).

L'objectif est de s'assurer que le fichier JSON est correctement formaté et que sa structure est reconnue par un validateur compatible avec cette version de FHIR.

Toutes les données utilisées dans cet exemple sont fictives.

## 2. Ressource utilisée

**Fichier :** `examples/patient-fhir-r4.json`

**Type de ressource :** `Patient`

**Identifiant logique :** `patient-demo-001`

**Identifiant métier fictif :** `DEMO-2026-001`

La ressource contient des informations fictives permettant d'illustrer la représentation d'un patient selon le standard FHIR.

## 3. Version du standard

La version retenue pour cet exemple est HL7 FHIR R4 (4.0.1).

Cette version définit la structure des ressources et les règles de base permettant leur échange entre les systèmes d'information de santé.

## 4. Validation avec un validateur FHIR

Le fichier JSON a été soumis à un validateur web compatible avec HL7 FHIR R4 (4.0.1).

Les résultats affichés lors de la validation sont les suivants :

| Vérification | Résultat |
|---|---|
| Version FHIR | R4 (4.0.1) |
| Syntaxe JSON | No problems |
| Structure FHIR R4 | No problems |
| Erreurs | 0 |
| Avertissements | 0 |
| Informations | 0 |
| Résultat global | Valid |

Ces résultats indiquent que la ressource respecte les règles de base vérifiées par le validateur.

## 5. Preuve de validation

La capture d'écran suivante présente le résultat obtenu avec le validateur FHIR.

![Résultat de validation de la ressource Patient – HL7 FHIR R4](../evidence/fhir-r4-validation.png)

**Résultat observé : 0 erreur et 0 avertissement.**

## 6. Vérification complémentaire locale

Une vérification complémentaire peut être réalisée localement avec PowerShell à l'aide de `ConvertFrom-Json`.

Cette vérification permet notamment de contrôler :

- La lecture correcte du fichier JSON.
- La présence de `resourceType = Patient`.
- La récupération de l'identifiant logique.
- La lecture de l'identifiant métier.
- L'extraction des informations principales du patient.

Cette opération permet de vérifier la syntaxe JSON et l'accessibilité des champs attendus.

Elle ne constitue pas une validation complète du standard HL7 FHIR.

## 7. Limites de la validation

La validation obtenue concerne la structure de base de la ressource Patient selon HL7 FHIR R4 (4.0.1).

Elle ne garantit pas automatiquement :

- La conformité à un profil métier spécifique ou à un guide d'implémentation particulier.
- L'exactitude ou la véracité des informations médicales.
- L'identité réelle du patient.
- L'acceptation de la ressource par un serveur FHIR particulier.
- La sécurité de la transmission ou du stockage des données.

Une validation complémentaire peut être nécessaire lorsque des profils spécifiques ou des règles métier sont imposés par le système destinataire.

## 8. Conclusion

L'exemple de ressource Patient a obtenu un résultat valide lors de sa soumission au validateur compatible avec HL7 FHIR R4 (4.0.1), sans erreur ni avertissement.

Cette validation constitue une première vérification de la conformité structurelle de l'exemple proposé et illustre l'utilisation de HL7 FHIR pour représenter des informations de santé de manière standardisée.