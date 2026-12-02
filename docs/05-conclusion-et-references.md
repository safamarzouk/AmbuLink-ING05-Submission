# Conclusion générale et références

## 1. Conclusion générale

La sécurisation des échanges de données de santé représente un enjeu majeur pour les plateformes numériques et les établissements de soins. Les informations médicales étant particulièrement sensibles, leur transmission et leur utilisation nécessitent des mécanismes adaptés afin de préserver leur confidentialité, leur intégrité et leur authenticité.

Dans le cadre du sujet ING-05 proposé par AmbuLink, ce travail a permis d'identifier et d'analyser cinq risques principaux liés à l'échange d'un dossier médical entre une plateforme de santé et une clinique :

1. L'interception et la divulgation des données pendant leur transmission.
2. L'accès non autorisé aux dossiers médicaux.
3. La mauvaise identification du patient ou du destinataire.
4. La modification ou l'altération des informations médicales.
5. L'exposition des données médicales pendant leur stockage.

Pour chaque risque, des scénarios de menace et des mesures de protection adaptées ont été étudiés. Ces mesures reposent notamment sur TLS, mTLS, OpenID Connect, OAuth 2.0, SMART on FHIR, les contrôles d'accès, les signatures numériques et les mécanismes de traçabilité.

Le travail a également permis d'illustrer l'utilisation du standard HL7 FHIR R4 à travers une ressource Patient au format JSON utilisant exclusivement des données fictives. Cette ressource a été soumise à un validateur compatible avec FHIR R4 (4.0.1) et a obtenu un résultat valide, sans erreur ni avertissement.

Enfin, l'expérience acquise dans le cadre d'un précédent projet académique consacré à la sécurité des architectures SDN a permis d'identifier deux perspectives d'amélioration complémentaires : l'utilisation de la blockchain pour renforcer la vérifiabilité des événements d'audit et le chiffrement homomorphe CKKS pour certains traitements de données médicales numériques.

Ces perspectives nécessitent une étude de faisabilité, une adaptation et une validation spécifiques avant toute intégration dans une architecture de santé réelle.

Ce travail constitue ainsi une étude technique et une première illustration de l'utilisation de HL7 FHIR pour représenter des données de santé, accompagnées de propositions visant à renforcer la sécurité de leurs échanges.

## 2. Limites du travail

Le présent travail repose sur une analyse des risques, des recommandations techniques et un exemple de ressource Patient.

Il ne constitue pas une implémentation complète d'une plateforme d'échange médical et ne permet pas de conclure que les mécanismes proposés sont déjà déployés chez AmbuLink.

Les principales limites sont les suivantes :

- Aucun accès à l'infrastructure interne ou au serveur FHIR d'AmbuLink n'a été utilisé pour cette étude.
- Les mécanismes de sécurité présentés sont des mesures proposées et n'ont pas été testés dans un environnement de production AmbuLink.
- La validation effectuée porte sur la structure de base de l'exemple Patient FHIR R4 et non sur un profil métier spécifique.
- Les perspectives liées à la blockchain et au chiffrement homomorphe nécessitent une implémentation et des tests complémentaires.
- La disponibilité des services et la résistance aux attaques par déni de service nécessitent une étude spécifique complémentaire.

## 3. Références bibliographiques et techniques

Les références suivantes ont servi de base à l'étude des standards, protocoles et mécanismes de sécurité abordés dans ce travail.

### 3.1. Standard HL7 FHIR

1. HL7 International, *FHIR Release 4 (R4) – Version 4.0.1*.
   https://hl7.org/fhir/R4/

2. HL7 International, *FHIR Security*.
   https://hl7.org/fhir/R4/security.html

3. HL7 International, *Patient Resource – FHIR R4*.
   https://hl7.org/fhir/R4/patient.html

4. HL7 International, *Provenance Resource – FHIR R4*.
   https://hl7.org/fhir/R4/provenance.html

5. HL7 International, *AuditEvent Resource – FHIR R4*.
   https://hl7.org/fhir/R4/auditevent.html

6. HL7 International, *Digital Signatures – FHIR R4*.
   https://hl7.org/fhir/R4/signatures.html

7. HL7 International, *FHIR Validation*.
   https://hl7.org/fhir/R4/validation.html

### 3.2. Authentification et autorisation

8. OpenID Foundation, *OpenID Connect Core 1.0*.
   https://openid.net/specs/openid-connect-core-1_0.html

9. IETF, *RFC 9700 – Best Current Practice for OAuth 2.0 Security*, 2025.
   https://www.rfc-editor.org/rfc/rfc9700.html

10. IETF, *RFC 7662 – OAuth 2.0 Token Introspection*.
    https://www.rfc-editor.org/rfc/rfc7662.html

11. HL7 International, *SMART App Launch – Scopes and Launch Context*.
    https://hl7.org/fhir/smart-app-launch/scopes-and-launch-context.html

12. HL7 International, *SMART App Launch Implementation Guide*.
    https://hl7.org/fhir/smart-app-launch/

### 3.3. Sécurité des communications

13. IETF, *RFC 8446 – The Transport Layer Security (TLS) Protocol Version 1.3*, 2018.
    https://www.rfc-editor.org/rfc/rfc8446.html

14. IETF, *RFC 9325 – Recommendations for Secure Use of TLS and DTLS*, 2022.
    https://www.rfc-editor.org/rfc/rfc9325.html

### 3.4. Sécurité des API

15. OWASP Foundation, *OWASP API Security Top 10 – API1:2023 Broken Object Level Authorization*.
    https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/

### 3.5. Cryptographie

16. NIST, *FIPS PUB 180-4 – Secure Hash Standard (SHS)*.
    https://csrc.nist.gov/pubs/fips/180-4/upd1/final

17. TenSEAL, *TenSEAL – A Library for Homomorphic Encryption Operations on Tensors*.
    https://github.com/OpenMined/TenSEAL

18. HashiCorp, *Vault Documentation*.
    https://developer.hashicorp.com/vault/docs

---

**Fin du document.**