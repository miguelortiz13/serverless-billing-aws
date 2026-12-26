# Dominio y contratos

## Entidad factura

| Campo | Tipo | Obligatorio | Sensible | Notas |
|---|---|---|---|---|
| | | | | |

## Estados

```mermaid
stateDiagram-v2
    [*] --> ESTADO_INICIAL
    %% Completa los estados y las transiciones (¿quién provoca cada una?)
```

## Contratos

- API: [openapi.yaml](openapi.yaml)
- Mensaje en SQS: [esquema-mensaje.json](esquema-mensaje.json)

## Ejemplo de punta a punta
<!-- Escribe a mano: request → mensaje en SQS → ítem final en DynamoDB. -->

## Idempotencia
<!-- ¿Qué identifica una factura como "la misma"? ¿Dónde y cómo se garantiza? -->
