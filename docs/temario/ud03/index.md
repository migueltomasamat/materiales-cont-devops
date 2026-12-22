---
hide:
  - navigation
---

# UD3 · Modelos de despliegue en nube: pública, privada, híbrida y multinube

## Objetivos y criterios de evaluación

Esta unidad desarrolla el **[RA3](../../guia/resultados-aprendizaje/ra3.md)** (*Selecciona el modelo de implementación o despliegue de infraestructura de nube más apropiado en función de las necesidades de funcionalidad, seguridad digital, escalabilidad o costes, valorando las opciones disponibles en el mercado.*, **14 %** del módulo) cubriendo `CE3a`–`CE3f`.

---

## 1. Modelos de despliegue: nube pública, privada e híbrida

Según la propiedad física de los recursos y su grado de compartición, las infraestructuras se clasifican en **nube pública** (multi-inquilino gestionada por un proveedor externo), **nube privada** (recursos dedicados en exclusiva, locales o alojados) y **nube híbrida** (interconexión segura entre entorno privado y nube pública para combinar control y elasticidad).

<iframe class="anatomy-embed" src="../../assets/ud03/modelos-despliegue-cloud.html" loading="lazy"></iframe>

## 2. Nube híbrida frente a multinube y retos de gobernanza

Mientras la **nube híbrida** une infraestructura privada con una nube pública, un entorno **multinube** emplea simultáneamente dos o más proveedores públicos para reducir dependencia (*vendor lock-in*) o aprovechar servicios diferenciales. Ambos escenarios exigen **gobernanza unificada**: federación de identidades (SSO/OIDC), Infraestructura como Código (`OpenTofu`), estándares portables (`OCI`/`Kubernetes`), observabilidad centralizada y disciplina **FinOps**.

<iframe class="anatomy-embed" src="../../assets/ud03/gobernanza-multinube.html" loading="lazy"></iframe>

---

## Actividades y recursos de la unidad

- **Boletín práctico:** [Boletín UD3](../../ejercicios/ud03.md)
  - [Ejercicio 1 · Selección de modelo de despliegue y plan de gobernanza](../../ejercicios/ud03.md#ex1-seleccion-modelo-despliegue) (`CE3a`, `CE3b`, `CE3c`, `CE3d`, `CE3e`, `CE3f`)
- **Manual complementario:** [Laboratorio IaC y DevSecOps: OpenTofu, Ansible, Trivy y GitHub Actions](../../recursos/manuales/iac-opentofu-ansible-trivy.md)
- **Vídeo recomendado:** [UD3 · Modelos de despliegue en nube: pública, privada, híbrida y multinube](../../recursos/videos.md#ud03-video)
