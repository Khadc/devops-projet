# Politique de sécurité

## Versions maintenues

Seule la dernière release publiée sur ce dépôt reçoit des correctifs de
sécurité.

## Signaler une faille

Ne décrivez jamais une faille dans une issue publique.
Utilisez l'onglet **Security** → **Report a vulnerability** de ce dépôt.
Nous répondons sous 72 heures.

## Contrôles automatiques

| Contrôle | Outil | Quand | Bloquant |
| --- | --- | --- | --- |
| Secrets | Secret scanning et push protection de GitHub ; gitleaks (job `secrets`) | À chaque push (GitHub) ; à chaque PR et push sur `main` (CI), sur tout l'historique | Oui : push refusé par GitHub ; `secrets` est un check obligatoire et bloque le déploiement |
| Dépendances | `npm audit --audit-level=high` (job `ci`) ; `dependency-review` ; alertes et mises à jour de sécurité Dependabot | `npm audit` à chaque PR et push ; `dependency-review` à chaque PR ; Dependabot dès qu'une faille est publiée | Oui pour `npm audit` et `dependency-review` (checks obligatoires, seuil haute) ; non pour Dependabot, qui alerte et ouvre une PR de correction |
| Analyse du code | CodeQL, jeu de règles `security-extended` | À chaque PR vers `main` et à chaque push sur `main` | Oui : le ruleset refuse la fusion d'une PR avec une alerte de sécurité de gravité haute ou plus |
| Durcissement | `helmet`, `express-rate-limit` (100 requêtes par minute et par IP, sauf `/health`), corps JSON limité à 10 ko, `x-powered-by` désactivé ; tests associés ; contrôle des en-têtes dans le test de fumée | Tests à chaque PR et push ; test de fumée à chaque déploiement en staging et en production | Oui : un test en échec bloque la PR ; un test de fumée en échec arrête le déploiement |
| Provenance | SBOM CycloneDX (`npm sbom`) publiée avec le paquet ; attestation de provenance (`actions/attest-build-provenance`) ; permissions minimales des workflows ; action gitleaks épinglée sur un commit | À chaque build sur `main` | Non : l'attestation se vérifie avec `gh attestation verify app.zip --repo Khadc/devops-projet` |
