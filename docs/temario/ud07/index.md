---
hide:
  - navigation
---

# UD7 · Automatización de configuración, monitorización, capacidad y respuesta a eventos

## Objetivos y criterios de evaluación

Esta unidad desarrolla el **[RA7](../../guia/resultados-aprendizaje/ra7.md)** (*Instala en su caso el software de automatización y gestión de paquetes y dependencias, y de administración de la configuración del software, creando flujos de mantenimiento y despliegue sobre las plataformas.*, **14 %** del módulo) cubriendo `CE7a`–`CE7g`.

---

## 1. Automatización de configuración, mantenimiento y reglas de servicio

La gestión manual de decenas de servidores resulta inviable y propensa a errores. Herramientas como **Ansible** (gestión declarativa sin agentes sobre SSH), gestores de paquetes (`apt`/`uv`) y políticas de contenedorización automatizan instalación, endurecimiento de seguridad, cuotas de consumo y parches de forma **idempotente** y verificable (`--check --diff`).

<iframe class="anatomy-embed" src="../../assets/ud07/ansible-mantenimiento-sla.html" loading="lazy"></iframe>

## 2. Capacity planning, documentación operativa y acciones automáticas ante fallos

El ciclo DevOps se completa recogiendo métricas de rendimiento (`Prometheus`/cAdvisor) para elaborar informes de **capacity planning**, manteniendo **documentación de despliegue y runbooks** en el propio repositorio y configurando **acciones automáticas basadas en eventos** (reinicio por *healthcheck*, autoescalado horizontal, limpieza preventiva o alerta con enlace al runbook).

<iframe class="anatomy-embed" src="../../assets/ud07/capacity-planning-eventos.html" loading="lazy"></iframe>

---

## Actividades y recursos de la unidad

- **Boletín práctico:** [Boletín UD7](../../ejercicios/ud07.md)
  - [Ejercicio 1 · Playbook Ansible idempotente, informe de capacidad y runbook de auto-remediación](../../ejercicios/ud07.md#ex1-ansible-capacity-autoremediacion) (`CE7a`, `CE7b`, `CE7c`, `CE7d`, `CE7e`, `CE7f`, `CE7g`)
- **Manual complementario:** [Laboratorio IaC y DevSecOps: OpenTofu, Ansible, Trivy y GitHub Actions](../../recursos/manuales/iac-opentofu-ansible-trivy.md)
- **Vídeo recomendado:** [UD7 · Automatización de configuración, monitorización, capacidad y respuesta a eventos](../../recursos/videos.md#ud07-video)
