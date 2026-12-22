---
hide:
  - navigation
---

# UD1 · Metodologías de desarrollo: Waterfall, Ágil, DevOps y CI/CD en contenedores

## Objetivos y criterios de evaluación

Esta unidad desarrolla el **[RA1](../../guia/resultados-aprendizaje/ra1.md)** (*Reconoce las metodologías de desarrollo de software, contraponiendo las metodologías tradicionales y las ágiles.*, **15 %** del módulo) cubriendo `CE1a`–`CE1e`.

---

## 1. De Waterfall a las metodologías ágiles y DevOps

El desarrollo **en cascada (*Waterfall*)** organiza el proyecto en fases secuenciales estrictas (análisis, diseño, implementación, pruebas, despliegue y mantenimiento). Frente a su rigidez ante cambios, las **metodologías ágiles** (*Scrum*, *Kanban*) entregan incrementos funcionales breves con validación continua. **DevOps** extiende esa agilidad hacia operaciones mediante **Integración Continua (CI)** y **Despliegue Continuo (CD)**.

<iframe class="anatomy-embed" src="../../assets/ud01/waterfall-agil-devops.html" loading="lazy"></iframe>

## 2. Herramientas de gestión y despliegue en contenedores

Herramientas como Jira, GitHub Projects o GitLab vinculan requisitos y tareas directamente con ramas Git y pipelines CI/CD que empaquetan cada cambio en una **imagen de contenedor inmutable (OCI)**, probada, escaneada y desplegada de forma idéntica en desarrollo, preproducción y producción.

<iframe class="anatomy-embed" src="../../assets/ud01/herramientas-gestion-devops.html" loading="lazy"></iframe>

---

## Actividades y recursos de la unidad

- **Boletín práctico:** [Boletín UD1](../../ejercicios/ud01.md)
  - [Ejercicio 1 · Comparativa metodológica y diseño de pipeline CI/CD en contenedores](../../ejercicios/ud01.md#ex1-comparativa-waterfall-agil-devops) (`CE1a`, `CE1b`, `CE1c`, `CE1d`, `CE1e`)
- **Manual complementario:** [Laboratorio IaC y DevSecOps: OpenTofu, Ansible, Trivy y GitHub Actions](../../recursos/manuales/iac-opentofu-ansible-trivy.md)
- **Vídeo recomendado:** [UD1 · Metodologías de desarrollo: Waterfall, Ágil, DevOps y CI/CD en contenedores](../../recursos/videos.md#ud01-video)
