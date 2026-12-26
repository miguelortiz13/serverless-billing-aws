# Documentación

Orden de trabajo: cada documento se apoya en el anterior.

| # | Documento | Estado |
|---|---|---|
| 1 | [Visión](00-vision.md) | Pendiente |
| 2 | [Requisitos](01-requisitos.md) | Pendiente |
| 3 | [Dominio y contratos](02-dominio-y-contratos/README.md) | Pendiente |
| 4 | [Patrones de acceso a DynamoDB](02-dominio-y-contratos/patrones-de-acceso.md) | Pendiente |
| 5 | [Arquitectura y diagramas](03-arquitectura/README.md) | Pendiente |
| 6 | [ADRs](adr/README.md) | Pendiente |
| 7 | [Seguridad](04-seguridad.md) | Pendiente |
| 8 | [Observabilidad](05-observabilidad.md) | Pendiente |
| 9 | [Costos](06-costos.md) | Pendiente |
| 10 | [Revisión Well-Architected](07-well-architected.md) | Pendiente |
| 11 | Backlog | Pendiente (herramienta por decidir) |
| — | [Runbooks](runbooks/README.md) | Fase 7 |

## Qué se reutiliza de otros repos

| Pieza | Origen | Para qué |
|---|---|---|
| `security-baseline.yml` | [github-workflows](https://github.com/miguelortiz13/github-workflows) `@v0.5.0` | Gitleaks desde el primer commit |
| Plantilla de PR, `dependabot.yml`, `CODEOWNERS` | github-workflows / terraform-modules-iac | Mismo flujo de PR que los demás proyectos |
| Formato de ADR (Nygard) e índice | cloudops-copilot, electronic-billing | Mismo registro de decisiones |
| Módulos `aws/account`, `aws/budget` | [terraform-modules-iac](https://github.com/miguelortiz13/terraform-modules-iac) | Fase 0: cuenta propia y alerta de presupuesto |
| Módulo `github/repository-baseline` | terraform-modules-iac | Protección de rama y environments del repo |
| Estándares `proyectos.md`, `nombres-y-etiquetas.md`, `costos.md` | terraform-modules-iac/docs/standards | Hoy están escritos para Azure: decide qué se traduce a AWS (ADR) |
