# Laboratorio IaC y DevSecOps: OpenTofu, Ansible, Trivy y GitHub Actions

## Validación previa de código, IaC y contenedores

```bash
# 1. Validar formato y plan de Infraestructura como Código (OpenTofu/Terraform)
tofu fmt -check
tofu validate
tofu plan -out=tfplan

# 2. Escaneo de vulnerabilidades en imagen y dependencias (Trivy)
trivy fs --severity HIGH,CRITICAL .
trivy image --severity HIGH,CRITICAL mi-app:1.0.0
```

## Principios de automatización repetible

- Toda configuración de entorno (staging/producción) reside en archivos declarativos versionados en Git.
- Ninguna credencial o secreto se almacena en claro en el repositorio: usa gestores de secretos y roles temporales (OIDC).

[&larr; Volver a Manuales prácticos](index.md)
