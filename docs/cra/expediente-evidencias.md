# Expediente de evidencias — ReportAudit 1.0.0

- Repositorio: https://github.com/bernisl/reportaudit-lab
- Versión: v1.0.0
- Fecha: 2026-11-29
- Responsable: Bernardino Sánchez Lorca

> Índice de evidencias frente a la Cyber Resilience Act (Reglamento (UE) 2024/2847).
> No es una declaración de conformidad: dice qué está demostrado y cómo comprobarlo.

| # | Requisito | Referencia | Evidencia en ReportAudit | Enlace | Cómo lo verifica un tercero |
|---|---|---|---|---|---|
| 1 | Sin vulnerabilidades explotables conocidas al publicar | Anexo I, Parte I, 2.a | Checks SAST y SCA en verde en el commit de v1.0.0; Grype y Trivy «después»; VEX | https://github.com/bernisl/reportaudit-lab/actions/runs/46281822490 · [grype-despues.txt](../evidencias/grype-despues.txt) · [trivy-despues.txt](../evidencias/trivy-despues.txt) · [reportaudit.openvex.json](../evidencias/reportaudit.openvex.json) | Abrir la ejecución de Actions del commit `8aa5361` (4 jobs en verde); `grype sbom:reportaudit-sbom.cdx.json` sobre el SBOM de la Release → «No vulnerabilities found» |
| 2 | Configuración segura por defecto | Anexo I, Parte I, 2.b | PR de auditoría (yaml.safe_load, secretos fuera del código); hotspots revisados | https://github.com/bernisl/reportaudit-lab/pull/21 · https://sonarcloud.io/project/issues?id=bernisl_reportaudit-lab | Pestaña *Files changed* del PR #21: `yaml.safe_load`, `os.environ.get`; en SonarQube Cloud (rama main), 0 vulnerabilidades abiertas |
| 3 | Protección frente a accesos no autorizados | Anexo I, Parte I, 2.d | Credenciales en variables de entorno; regla propia de Gitleaks; push protection | https://github.com/bernisl/reportaudit-lab/pull/23 · [.gitleaks.toml](../../.gitleaks.toml) · [gitleaks-historial.json](../evidencias/gitleaks-historial.json) | `gitleaks git . -c .gitleaks.toml -v --redact` → «no leaks found»; Settings → Advanced Security → Push protection *Enabled* (solo propietario) |
| 4 | Identificar y documentar los componentes (SBOM) | Anexo I, Parte II, 1 | SBOM CycloneDX atestado en la Release v1.0.0 | https://github.com/bernisl/reportaudit-lab/releases/tag/v1.0.0 | `gh attestation verify reportaudit-1.0.0.tar.gz --repo bernisl/reportaudit-lab --predicate-type https://cyclonedx.org/bom` → «Verification succeeded!» |
| 5 | Corregir las vulnerabilidades sin demora | Anexo I, Parte II, 2 | Dependabot activo; PR de dependencias fusionado; puerta SCA obligatoria | https://github.com/bernisl/reportaudit-lab/pull/20 · https://github.com/bernisl/reportaudit-lab/pull/27 | Security → Dependabot: 0 alertas abiertas; el PR #27 (cerrado sin fusionar) muestra *SCA - pip-audit* en rojo con werkzeug 3.0.1 |
| 6 | Pruebas y revisiones periódicas | Anexo I, Parte II, 3 | Pipeline en cada PR; Scorecard semanal | https://github.com/bernisl/reportaudit-lab/actions/workflows/cadena-suministro.yml · https://github.com/bernisl/reportaudit-lab/actions/runs/46282898962 | Pestaña Actions: una ejecución por PR; `scorecard.yml` con `cron: "30 6 * * 1"`; https://scorecard.dev/viewer/?uri=github.com/bernisl/reportaudit-lab |
| 7 | Información sobre vulnerabilidades corregidas | Anexo I, Parte II, 4 | Borrador de aviso del simulacro (en un caso real, se publicaría con la versión corregida) | https://github.com/bernisl/reportaudit-lab/security/advisories/GHSA-4jjh-4g4p-x7ff (visible solo para colaboradores) | Como colaborador: Security → Advisories → GHSA-4jjh-4g4p-x7ff (CWE-89, `< 1.0.0`, corregida en `1.0.0`) |
| 8 | Política de divulgación coordinada | Anexo I, Parte II, 5 | SECURITY.md y canal privado activado | https://github.com/bernisl/reportaudit-lab/blob/main/SECURITY.md · https://github.com/bernisl/reportaudit-lab/security/policy | Pestaña Security → Policy; el botón *Report a vulnerability* es visible para cualquier visitante |
| 9 | Dirección de contacto para vulnerabilidades | Anexo I, Parte II, 6 | SECURITY.md → Report a vulnerability | https://github.com/bernisl/reportaudit-lab/security/advisories/new | Abrir el enlace con cualquier cuenta de GitHub: muestra el formulario privado |
| 10 | Distribución segura de las actualizaciones | Anexo I, Parte II, 7 | Release firmada: SHA256SUMS y procedencia Sigstore | https://github.com/bernisl/reportaudit-lab/releases/tag/v1.0.0 | `gh release download v1.0.0 --repo bernisl/reportaudit-lab && sha256sum -c SHA256SUMS && gh attestation verify reportaudit-1.0.0.tar.gz --repo bernisl/reportaudit-lab` |
| 11 | Período de soporte declarado | Art. 13.8 | SECURITY.md → Supported versions | https://github.com/bernisl/reportaudit-lab/blob/main/SECURITY.md#supported-versions | Leer la tabla: 1.x con soporte de seguridad hasta 2031-10-31 (5 años) |
| 12 | Trazabilidad: cada cambio nace de un Issue y entra por un PR revisado | Buena práctica (no es un requisito literal) | Milestone «Lab 1 - Secure supply chain» con sus Issues cerrados; PRs aprobados; protección de main | https://github.com/bernisl/reportaudit-lab/milestone/1 · https://github.com/bernisl/reportaudit-lab/pulls?q=is%3Apr+is%3Aclosed | Milestone al 100 %; cada PR enlaza su Issue (`Closes`/`Refs`). Trabajo individual: los PRs no tienen aprobación de un segundo revisor |

## Lo que este expediente todavía no incluye
La evaluación de riesgos documentada, la documentación técnica completa del Anexo VII, la declaración UE
de conformidad y el marcado CE. Los estudiaste en la Práctica 2.
