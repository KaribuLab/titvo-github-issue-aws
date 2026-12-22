# GitHub security issues

Findings optionally carry `acceptance: { reason, accepted_by, expires_on }` (strings).
Upstream deterministic repository policy supplies acceptance and enforces expiry.
The issue preserves every finding and original severity, adding acceptance details
and separate active/accepted counts when present. Severity counts remain totals.
No acceptance preserves existing output. New acceptance text uses escaped Mustache
tags; existing evidence interpolation is unchanged.

`accepted_by` declares a responsible party, not an authenticated approver.
Repository review governs approval; model content must not authorize acceptance.

Run `npm test` and `./node_modules/.bin/tsc --noEmit --incremental false`.

## Despliegue a staging

El workflow `.github/workflows/deploy-to-staging.yml` despliega el componente en el ambiente staging
cuando hay un push a la rama `staging` (o a mano con `workflow_dispatch`). Es una copia de
`deploy-to-aws.yml` (producción, `main`); sólo cambian:

- `AWS_REGION=us-east-1` (producción: `us-east-2`).
- `AWS_STAGE=staging`: los recursos quedan como `*-staging` y leen `/tvo/security-scan/staging/infra/...`.

Usa los mismos secretos de organización que producción: `AWS_TITVO_LAMBDA_ROLE_TO_ASSUME` (rol OIDC) y
`AWS_TITVO_ACCOUNT_ID`. Requiere que la infraestructura base de staging ya esté desplegada.

