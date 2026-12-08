# AWS FinOps Budget Alerts (Terraform + CLI Starter en Español)

Plantilla ligera en **Terraform** para desplegar alertas automáticas de presupuesto y detección de anomalías de coste en **Amazon Web Services (AWS)** en menos de 5 minutos, evitando sorpresas en la factura mensual.

> Mantenido por [OnlineExpansions](https://onlineexpansions.com/) — Especialistas en [Infraestructura Cloud en AWS y DevOps](https://onlineexpansions.com/infraestructura-cloud-en-aws/) y [Auditoría FinOps para reducir la factura de AWS](https://onlineexpansions.com/auditoria-finops-como-reducir-factura-aws-empresas/).

---

## Qué despliega `main.tf`

1. **AWS Budgets (`aws_budgets_budget`):** Presupuesto mensual configurable (por defecto `100 USD`) con alertas al **50%**, **80%** y **100%** del gasto real y al **100%** del gasto previsto (*forecasted*).
2. **AWS Cost Anomaly Detection (`aws_ce_anomaly_monitor` + `aws_ce_anomaly_subscription`):** Detecta picos anómalos diarios por servicio (EC2, NAT Gateway, RDS, S3, transferencia de datos) antes de fin de mes.

---

## Uso Rápido

```bash
export TF_VAR_alert_email="tu-email@tuempresa.com"
export TF_VAR_monthly_limit_usd="150"

terraform init
terraform plan
terraform apply
```

> **Seguridad:** Ninguna credencial ni cuenta AWS va embebida en el código. Utiliza tu perfil local de `aws configure` o roles IAM OIDC.

---

## Recursos Relacionados

- [Servicios de Infraestructura Cloud AWS y DevOps en España](https://onlineexpansions.com/infraestructura-cloud-en-aws/)
- [Guía práctica de Auditoría FinOps en AWS](https://onlineexpansions.com/auditoria-finops-como-reducir-factura-aws-empresas/)
- [Cuánto cuesta alojar una web o app en AWS](https://onlineexpansions.com/infraestructura-cloud-pymes-ahorro-estabilidad/)

## Licencia

GPLv3 — Autor: Santiago Galán ([onlineexpansions.com](https://onlineexpansions.com)).
