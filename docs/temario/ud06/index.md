---
hide:
  - navigation
---

# UD6 · Infraestructura como Código (IaC) y despliegue seguro de entornos

## Objetivos y criterios de evaluación

Esta unidad desarrolla el **[RA6](../../guia/resultados-aprendizaje/ra6.md)** (*Crea o, en su caso, configura entornos de revisión y/o producción, mediante ficheros de parámetros y creando flujos de trabajo, siguiendo procedimientos, estándares y políticas de seguridad digital, para validar el despliegue.*, **14 %** del módulo) cubriendo `CE6a`–`CE6e`.

---

## 1. Infraestructura como Código (IaC / SDH) y entornos parametrizados

La **Infraestructura como Código (IaC)** y el hardware definido por software (**SDH**) permiten describir servidores, redes, almacenamiento y controles de seguridad mediante archivos declarativos versionados (`OpenTofu`/`Terraform`, `Docker Compose`, manifiestos `Kubernetes`). Emplear las mismas plantillas con ficheros de parámetros diferenciados (`staging.tfvars` vs `prod.tfvars`) garantiza reproducibilidad y elimina el *ClickOps* manual.

<iframe class="anatomy-embed" src="../../assets/ud06/iac-flujo-entornos.html" loading="lazy"></iframe>

## 2. Seguridad por entorno, provisión y verificación post-despliegue

Cada entorno define explícitamente sus roles IAM (separando credenciales de revisión y producción), cifrado en tránsito/reposo y aislamiento de red. Tras el despliegue (`plan` → auditoría `Trivy config` → `apply`), una batería de **pruebas post-despliegue** verifica acceso a recursos autorizados, bloqueo de puertos privados y salud de los servicios.

<iframe class="anatomy-embed" src="../../assets/ud06/verificacion-postdespliegue-iac.html" loading="lazy"></iframe>

---

## Actividades y recursos de la unidad

- **Boletín práctico:** [Boletín UD6](../../ejercicios/ud06.md)
  - [Ejercicio 1 · Definición IaC parametrizada (staging/prod), seguridad y verificación](../../ejercicios/ud06.md#ex1-plantilla-iac-entornos-verificacion) (`CE6a`, `CE6b`, `CE6c`, `CE6d`, `CE6e`)
- **Manual complementario:** [Laboratorio IaC y DevSecOps: OpenTofu, Ansible, Trivy y GitHub Actions](../../recursos/manuales/iac-opentofu-ansible-trivy.md)
- **Vídeo recomendado:** [UD6 · Infraestructura como Código (IaC) y despliegue seguro de entornos](../../recursos/videos.md#ud06-video)
