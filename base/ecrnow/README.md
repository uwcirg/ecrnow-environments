# eCRNow config

Host files mounted into the eCRNow container at `/config` (and `/secret` for the keystore).

## Required / recommended artifacts

Place the following under this directory before connecting to a real EHR or enabling validation:

| Path | Purpose |
|------|---------|
| `kars/` | eRSD / KAR PlanDefinition bundles (download from [AIMS eRSD](https://ersd.aimsplatform.org/); free account required) |
| `schematron/CDAR2_IG_PHCASERPT_R2_STU1.1_SCHEMATRON.sch` | eICR CDA R1.1 schematron (also in upstream `documents/app-artifacts/`) |
| `schemas/CDA_SDTC.xsd` (and related XSDs) | CDA schema validation (sample kit in eCRNow Keycloak zip under `documents/eCRNowDeploymentsWithKeyCloak/`) |
| `secret/ecr-now.p12` (or `.jks`) | SMART Backend Services keystore; set `jwks.keystore.password` in `dev/ecrnow.env` |

## Notes

- Do not commit large eRSD JSON bundles or private keystores.
- `bsa-output/` and `custom-queries/` are writable runtime directories.
- For Release 3.x+, `ersd.file.location` is set to `/config/dummy.json` in compose; put operational eRSD content in `kars/`.
