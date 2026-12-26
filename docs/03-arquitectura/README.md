# Arquitectura

Fuentes en [diagramas/](diagramas/): `.drawio` con la librería de íconos AWS, exportados a `.png`.
Secuencias y estados en Mermaid, aquí mismo.

## 1. Contexto (C4 nivel 1)
<!-- diagramas/contexto.drawio -->

## 2. Arquitectura AWS
<!-- diagramas/arquitectura-aws.drawio: región, cuenta, flujos, DLQ -->

## 3. Secuencia: camino feliz

```mermaid
sequenceDiagram
    participant Cliente
    %% Completa
```

## 4. Secuencia: fallo hasta la DLQ y la alerta

```mermaid
sequenceDiagram
    participant Worker
    %% Completa: reintentos → DLQ → alarma → SNS → agente IA
```

## 5. CI/CD con OIDC

```mermaid
flowchart LR
    GH[GitHub Actions]
    %% Completa: token OIDC → STS → rol → Terraform
```
