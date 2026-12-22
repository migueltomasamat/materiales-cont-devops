---
hide:
  - navigation
---

# UD4 · Modelos de servicio en la nube: IaaS, PaaS, SaaS y Serverless

## Objetivos y criterios de evaluación

Esta unidad desarrolla el **[RA4](../../guia/resultados-aprendizaje/ra4.md)** (*Reconoce los principales modelos de servicio en la arquitectura de nube en función de los recursos requeridos para alcanzar objetivos y necesidades a cubrir.*, **14 %** del módulo) cubriendo `CE4a`–`CE4e`.

---

## 1. IaaS, PaaS, SaaS y Serverless

Los modelos de servicio en la nube se diferencian por el nivel de abstracción y el reparto de responsabilidades entre proveedor y organización:

| Modelo | Gestiona el proveedor | Gestiona la organización | Ejemplo típico |
| :--- | :--- | :--- | :--- |
| **IaaS** | Hardware, red física, virtualización | SO, parches, runtime, contenedores, app y datos | VMs, redes VPC, discos de bloque |
| **PaaS** | Hasta runtime y middleware | Código/imagen, configuración, identidades y datos | App platforms, bases de datos gestionadas |
| **Serverless** | Infraestructura y escalado a cero | Código/contenedor *stateless*, eventos y datos | AWS Lambda, Google Cloud Run, Azure Functions |
| **SaaS** | Toda la pila de la aplicación | Usuarios, permisos, configuración y datos | Correo corporativo, CRM, GitHub |

<iframe class="anatomy-embed" src="../../assets/ud04/iaas-paas-saas-serverless.html" loading="lazy"></iframe>

<iframe class="anatomy-embed" src="../../assets/ud04/arquitectura-serverless-contenedores.html" loading="lazy"></iframe>

---

## Actividades y recursos de la unidad

- **Boletín práctico:** [Boletín UD4](../../ejercicios/ud04.md)
  - [Ejercicio 1 · Arquitectura mixta IaaS / PaaS / Serverless / SaaS](../../ejercicios/ud04.md#ex1-comparativa-modelos-servicio) (`CE4a`, `CE4b`, `CE4c`, `CE4d`, `CE4e`)
- **Manual complementario:** [Laboratorio IaC y DevSecOps: OpenTofu, Ansible, Trivy y GitHub Actions](../../recursos/manuales/iac-opentofu-ansible-trivy.md)
- **Vídeo recomendado:** [UD4 · Modelos de servicio en la nube: IaaS, PaaS, SaaS y Serverless](../../recursos/videos.md#ud04-video)
