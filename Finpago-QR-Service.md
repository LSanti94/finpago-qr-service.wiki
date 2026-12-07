# Finpago QR Service

Microservicio crítico de producción encargado del procesamiento de pagos QR en Colombia.

---

##  Descripción

`finpago-qr-service` es un microservicio desarrollado en Python que gestiona:

- Validación de pagos QR
- Autorización de transacciones
- Integración con backend financiero
- Registro y auditoría de eventos

Este servicio forma parte de la arquitectura central de Finpago.

---

##  Arquitectura

Arquitectura basada en:

- Python 3.x
- GitHub Actions (CI/CD)
- Azure (infraestructura)
- Base de datos gestionada en Azure
- Integración con Key Vault para secretos