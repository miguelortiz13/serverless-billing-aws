# serverless-billing-aws

Proyecto de aprendizaje: facturación serverless en AWS con buenas prácticas de cloud engineering.

```
API Gateway → Lambda → SQS (+DLQ) → Lambda worker → DynamoDB
CloudWatch (alarmas + dashboard) · Terraform · GitHub Actions + OIDC · agente IA que resume errores
```

**Estado:** fase de diseño. Todavía no hay infraestructura.

- Documentación y orden de trabajo: [docs/README.md](docs/README.md)
- Decisiones: [docs/adr/](docs/adr/README.md)
