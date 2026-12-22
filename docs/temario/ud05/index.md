---
hide:
  - navigation
---

# UD5 · Repositorios de código e infraestructura, calidad y seguridad DevSecOps

## Objetivos y criterios de evaluación

Esta unidad desarrolla el **[RA5](../../guia/resultados-aprendizaje/ra5.md)** (*Crea el acceso a los repositorios de código de infraestructura y/o servicios, comprobando las herramientas de gestión y de validación de la calidad y seguridad de las modificaciones de código fuente previas al despliegue.*, **14 %** del módulo) cubriendo `CE5a`–`CE5g`.

---

## 1. Herramientas de contenedores, acceso RBAC y seguridad de repositorios

La preparación profesional de entornos comienza en los **repositorios de código de aplicación e infraestructura**: definición de perfiles con mínimo privilegio (**RBAC**), autenticación segura (claves SSH, MFA, firmas GPG, tokens OIDC de corta vida) y protección de ramas estables. Las herramientas de despliegue abarcan motores OCI (`Docker`/`Podman`), empaquetado (`Helm`), orquestación (`Kubernetes`) y *GitOps* (`ArgoCD`).

<iframe class="anatomy-embed" src="../../assets/ud05/devsecops-repositorios-calidad.html" loading="lazy"></iframe>

## 2. Validación de calidad, seguridad estática (SAST) y dependencias (SCA)

Antes de desplegar cualquier cambio (y de forma periódica programada), el pipeline ejecuta **linters** (`Ruff`, `Hadolint`), **análisis de calidad** (`SonarQube`, pruebas + cobertura), **escaneo de secretos** (`Gitleaks`), **SAST** (`Semgrep`/`CodeQL`) y **SCA / escaneo de imágenes** (`Trivy`, `Dependabot`) documentando las evidencias en formato estándar (`SARIF`).

<iframe class="anatomy-embed" src="../../assets/ud05/clasificacion-herramientas-devsecops.html" loading="lazy"></iframe>

---

## Actividades y recursos de la unidad

- **Boletín práctico:** [Boletín UD5](../../ejercicios/ud05.md)
  - [Ejercicio 1 · Política de accesos RBAC y pipeline de calidad/SAST/SCA](../../ejercicios/ud05.md#ex1-politica-repo-devsecops) (`CE5a`, `CE5b`, `CE5c`, `CE5d`, `CE5e`, `CE5f`, `CE5g`)
- **Manual complementario:** [Laboratorio IaC y DevSecOps: OpenTofu, Ansible, Trivy y GitHub Actions](../../recursos/manuales/iac-opentofu-ansible-trivy.md)
- **Vídeo recomendado:** [UD5 · Repositorios de código e infraestructura, calidad y seguridad DevSecOps](../../recursos/videos.md#ud05-video)
