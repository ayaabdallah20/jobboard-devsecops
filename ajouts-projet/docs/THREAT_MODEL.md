# Modèle de menace (STRIDE) — JobBoard

Chaque vulnérabilité volontaire de l'application est rattachée à une catégorie
STRIDE et au Top 10 OWASP.

| Vuln. | Faille | STRIDE | OWASP |
|-------|--------|--------|-------|
| V1 | Injection SQL (recherche d'offres) | Tampering | A03 Injection |
| V2 | IDOR / contrôle d'accès cassé | Elevation of Privilege | A01 Broken Access Control |
| V3 | XSS stocké (offres, bios) | Tampering / Information Disclosure | A03 Injection |
| V4 | Upload de fichier non sécurisé | Elevation of Privilege | A08 Software & Data Integrity |
| V5 | Authentification faible (MD5, rôle client) | Spoofing / Denial of Service | A07 Auth Failures |
| V6 | Mauvaise configuration / fuite de secrets | Information Disclosure / Repudiation | A05 Security Misconfiguration |

## Catégories STRIDE
- **Spoofing** : usurpation d'identité (jeton volé/forgé) → V5.
- **Tampering** : altération de données/requêtes → V1, V3.
- **Repudiation** : actions non traçables (journaux exposant des secrets) → V6.
- **Information Disclosure** : fuite d'informations → V3, V6.
- **Denial of Service** : indisponibilité (force brute non limitée) → V5.
- **Elevation of Privilege** : élévation de privilèges → V2, V4.

Chaque faille est démontrée (captures dans le rapport), corrigée sur la branche
`correction-securite`, puis re-testée (pipeline + DAST).
