---
hide:
  - navigation
---

# Guía didáctica

## Presentación

El módulo profesional **Metodología DevOps: preparación de entornos de despliegue (`5165`)** aborda el paso de metodologías tradicionales a **Ágil + DevOps + CI/CD**, la comparativa **on-premise frente a nube**, la selección de modelos de despliegue (**pública, privada, híbrida y multinube**) y modelos de servicio (**IaaS, PaaS, SaaS, Serverless**), el gobierno de repositorios con validación de calidad y seguridad de código y dependencias (**SAST/SCA**), la provisión de entornos mediante **Infraestructura como Código (IaC)** y la automatización de configuración, monitorización y respuesta a eventos.

## Características del módulo profesional

| Característica | Detalle |
| :--- | :--- |
| **Código oficial** | `5165` — Metodología Devops: preparación de entornos de despliegue |
| **Curso de especialización** | Curso de Especialización en Implementación y Gestión de Infraestructuras en Contenedores (Grado Superior · Nivel Máster de FP) |
| **Normativa de referencia** | RD 144/2026 (`BOE-A-2026-4672`) |
| **Duración básica estatal** | 60 horas (7 créditos ECTS) |
| **Atribución docente** | Cuerpo de Profesores de Enseñanza Secundaria · Especialidad Informática |

## Metodología y entregas

Prácticas reproducibles con contenedores OCI (`Docker`/`Podman`), **OpenTofu/Terraform**, **Ansible**, escáneres de seguridad (`Trivy`, `SonarQube`, `Semgrep`) y pipelines CI/CD declarativos. Toda infraestructura se versiona en Git y se valida antes de desplegar.

!!! info "Gestión de entregas, plazos y avisos de grupo"
    Las entregas evaluables, plazos concretos, pruebas y avisos específicos de cada grupo se gestionan a través de **Aules**.

## Contenidos del módulo profesional

| Unidad | Título | RA asociado | Peso del RA | Boletín |
| :---: | :--- | :---: | :---: | :---: |
| **UD1** | [Metodologías de desarrollo: Waterfall, Ágil, DevOps y CI/CD en contenedores](../temario/ud01/index.md) | [RA1](resultados-aprendizaje/ra1.md) | 15 % | [Boletín UD1](../ejercicios/ud01.md) |
| **UD2** | [Infraestructura física on-premise frente a infraestructura y arquitectura en la nube](../temario/ud02/index.md) | [RA2](resultados-aprendizaje/ra2.md) | 15 % | [Boletín UD2](../ejercicios/ud02.md) |
| **UD3** | [Modelos de despliegue en nube: pública, privada, híbrida y multinube](../temario/ud03/index.md) | [RA3](resultados-aprendizaje/ra3.md) | 14 % | [Boletín UD3](../ejercicios/ud03.md) |
| **UD4** | [Modelos de servicio en la nube: IaaS, PaaS, SaaS y Serverless](../temario/ud04/index.md) | [RA4](resultados-aprendizaje/ra4.md) | 14 % | [Boletín UD4](../ejercicios/ud04.md) |
| **UD5** | [Repositorios de código e infraestructura, calidad y seguridad DevSecOps](../temario/ud05/index.md) | [RA5](resultados-aprendizaje/ra5.md) | 14 % | [Boletín UD5](../ejercicios/ud05.md) |
| **UD6** | [Infraestructura como Código (IaC) y despliegue seguro de entornos](../temario/ud06/index.md) | [RA6](resultados-aprendizaje/ra6.md) | 14 % | [Boletín UD6](../ejercicios/ud06.md) |
| **UD7** | [Automatización de configuración, monitorización, capacidad y respuesta a eventos](../temario/ud07/index.md) | [RA7](resultados-aprendizaje/ra7.md) | 14 % | [Boletín UD7](../ejercicios/ud07.md) |

## Contenidos mínimos

| Unidad / RA | Contenidos mínimos exigibles |
| :---: | :--- |
| **UD1 · [RA1](resultados-aprendizaje/ra1.md)** *(15 %)* | Waterfall (fases y organización), metodologías ágiles (Scrum/Kanban), herramientas de gestión de proyectos, integración y despliegue continuos (CI/CD) en DevOps y despliegue en contenedores. |
| **UD2 · [RA2](resultados-aprendizaje/ra2.md)** *(15 %)* | Concepto de nube vs on-premise, modelo de negocio Cloud (CapEx vs OpEx, pago por uso), beneficios comparados, diferencia entre infraestructura y arquitectura de nube, componentes hardware/software (hipervisores, SDN, SDS, orquestación) y servidores/redes/almacenamiento. |
| **UD3 · [RA3](resultados-aprendizaje/ra3.md)** *(14 %)* | Nube pública, nube privada, nube híbrida (propiedad y uso compartido), criterios de elección pública vs privada, diferenciación híbrida vs multinube y retos de administración y gobernanza. |
| **UD4 · [RA4](resultados-aprendizaje/ra4.md)** *(14 %)* | Estructura y funcionamiento de SaaS, PaaS, IaaS y Serverless (FaaS/CaaS sin gestión de nodos), modelo de responsabilidad compartida y comparativa de alcance y casos de uso. |
| **UD5 · [RA5](resultados-aprendizaje/ra5.md)** *(14 %)* | Herramientas de despliegue en contenedores, clasificación de herramientas de calidad y seguridad (linters, SAST, SCA, secretos, escaneo contenedores), habilitación de accesos/perfiles RBAC, seguridad del repositorio, validación de calidad y escaneo periódico de código y dependencias. |
| **UD6 · [RA6](resultados-aprendizaje/ra6.md)** *(14 %)* | Ficheros declarativos IaC y SDH (`OpenTofu`/`Terraform`), flujos de despliegue con credenciales seguras, definiciones técnicas de control y seguridad por entorno (roles, cifrado, redes), provisión real/simulada en plataforma y verificación post-despliegue. |
| **UD7 · [RA7](resultados-aprendizaje/ra7.md)** *(14 %)* | Instalación de herramientas de automatización y gestión de paquetes/dependencias, flujos de mantenimiento (`Ansible`), verificación de idempotencia, reglas de seguridad/SLA/consumo, métricas y capacity planning, documentación en repositorios y acciones automáticas ante fallos. |

## Bibliografía recomendada

| Portada | Título | Autor/es | Editorial | Año | ISBN |
| :---: | :--- | :--- | :--- | :---: | :--- |
| [![Portada Kubernetes: Up and Running (3rd ed.)](../assets/bibliografia/k8s-up-running-2022.svg){ .book-cover-thumb }](../recursos/bibliografia/k8s-up-running-2022.md) | [**Kubernetes: Up and Running (3rd ed.)**](../recursos/bibliografia/k8s-up-running-2022.md) | Brendan Burns, Joe Beda, Kelsey Hightower y Lachlan Evenson | O'Reilly Media | 2022 | `978-1-098-11019-2` |
| [![Portada Docker Deep Dive](../assets/bibliografia/docker-deep-dive-2023.svg){ .book-cover-thumb }](../recursos/bibliografia/docker-deep-dive-2023.md) | [**Docker Deep Dive**](../recursos/bibliografia/docker-deep-dive-2023.md) | Nigel Poulton | Nigel Poulton Ltd. | 2023 | `978-1-916-58525-6` |
| [![Portada Site Reliability Engineering](../assets/bibliografia/sre-google-2016.svg){ .book-cover-thumb }](../recursos/bibliografia/sre-google-2016.md) | [**Site Reliability Engineering**](../recursos/bibliografia/sre-google-2016.md) | Betsy Beyer, Chris Jones, Jennifer Petoff y Niall Richard Murphy | O'Reilly Media | 2016 | `978-1-491-92911-7` |

## Evaluación

### Resultados de aprendizaje

| RA | Resultado de aprendizaje | Unidad | Peso en el módulo |
| :---: | :--- | :---: | :---: |
| [**RA1**](resultados-aprendizaje/ra1.md) | [Reconoce las metodologías de desarrollo de software, contraponiendo las metodologías tradicionales y las ágiles.](resultados-aprendizaje/ra1.md) | [UD1](../temario/ud01/index.md) | **15 %** |
| [**RA2**](resultados-aprendizaje/ra2.md) | [Evalúa la localización de la infraestructura física de tecnologías de la información (TI), diferenciando entre su ubicación en instalaciones propias (on premise) y en la nube (cloud).](resultados-aprendizaje/ra2.md) | [UD2](../temario/ud02/index.md) | **15 %** |
| [**RA3**](resultados-aprendizaje/ra3.md) | [Selecciona el modelo de implementación o despliegue de infraestructura de nube más apropiado en función de las necesidades de funcionalidad, seguridad digital, escalabilidad o costes, valorando las opciones disponibles en el mercado.](resultados-aprendizaje/ra3.md) | [UD3](../temario/ud03/index.md) | **14 %** |
| [**RA4**](resultados-aprendizaje/ra4.md) | [Reconoce los principales modelos de servicio en la arquitectura de nube en función de los recursos requeridos para alcanzar objetivos y necesidades a cubrir.](resultados-aprendizaje/ra4.md) | [UD4](../temario/ud04/index.md) | **14 %** |
| [**RA5**](resultados-aprendizaje/ra5.md) | [Crea el acceso a los repositorios de código de infraestructura y/o servicios, comprobando las herramientas de gestión y de validación de la calidad y seguridad de las modificaciones de código fuente previas al despliegue.](resultados-aprendizaje/ra5.md) | [UD5](../temario/ud05/index.md) | **14 %** |
| [**RA6**](resultados-aprendizaje/ra6.md) | [Crea o, en su caso, configura entornos de revisión y/o producción, mediante ficheros de parámetros y creando flujos de trabajo, siguiendo procedimientos, estándares y políticas de seguridad digital, para validar el despliegue.](resultados-aprendizaje/ra6.md) | [UD6](../temario/ud06/index.md) | **14 %** |
| [**RA7**](resultados-aprendizaje/ra7.md) | [Instala en su caso el software de automatización y gestión de paquetes y dependencias, y de administración de la configuración del software, creando flujos de mantenimiento y despliegue sobre las plataformas.](resultados-aprendizaje/ra7.md) | [UD7](../temario/ud07/index.md) | **14 %** |
| **Total** | **7 resultados de aprendizaje** | **7 UDs** | **100 %** |

### Criterios de evaluación

Utiliza el filtro por **RA** o el buscador para consultar los **41 criterios de evaluación** oficiales (`RD 144/2026`).

<div class="ce-filter-widget" data-ce-filter-widget>
  <div class="ce-filter-controls">
    <div class="ce-filter-pills" role="group" aria-label="Filtrar criterios por Resultado de Aprendizaje">
      <button type="button" class="ce-pill is-active" data-ra="ALL" aria-pressed="true">Todos (41)</button>
      <button type="button" class="ce-pill" data-ra="RA1" aria-pressed="false">RA1 (15 %)</button>
      <button type="button" class="ce-pill" data-ra="RA2" aria-pressed="false">RA2 (15 %)</button>
      <button type="button" class="ce-pill" data-ra="RA3" aria-pressed="false">RA3 (14 %)</button>
      <button type="button" class="ce-pill" data-ra="RA4" aria-pressed="false">RA4 (14 %)</button>
      <button type="button" class="ce-pill" data-ra="RA5" aria-pressed="false">RA5 (14 %)</button>
      <button type="button" class="ce-pill" data-ra="RA6" aria-pressed="false">RA6 (14 %)</button>
      <button type="button" class="ce-pill" data-ra="RA7" aria-pressed="false">RA7 (14 %)</button>
    </div>
    <div class="ce-filter-row">
      <input type="search" class="ce-search-input" placeholder="Buscar por código (ej. CE1a) o palabra clave..." aria-label="Buscar criterio de evaluación" />
      <div class="ce-summary" aria-live="polite">
        <span class="ce-badge">Criterios: <strong data-ce-count>41</strong></span>
        <span class="ce-badge">Peso en RA: <strong data-ce-ra-sum>—</strong></span>
        <span class="ce-badge">Peso global: <strong data-ce-global-sum>100,00 %</strong></span>
      </div>
    </div>
  </div>
  <div class="ce-ra-banner" hidden></div>
  <div class="ce-table-wrap">
    <table class="ce-table">
      <thead>
        <tr>
          <th>RA</th>
          <th>Código</th>
          <th>Criterio de evaluación</th>
          <th class="num">Peso en RA</th>
          <th class="num">Peso global</th>
        </tr>
      </thead>
      <tbody>
        <tr data-ra="RA1" data-peso-ra="20.00" data-peso-global="3.00"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra1/">RA1</a></td><td class="ce-code">CE1a</td><td>Se ha identificado la metodología de desarrollo en cascada (Waterfall), describiendo su organización y fases.</td><td class="num">20 %</td><td class="num">3,00 %</td></tr>
        <tr data-ra="RA1" data-peso-ra="20.00" data-peso-global="3.00"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra1/">RA1</a></td><td class="ce-code">CE1b</td><td>Se han identificado las principales metodologías ágiles de desarrollo, describiendo su filosofía y organización, en contraposición a las metodologías tradicionales.</td><td class="num">20 %</td><td class="num">3,00 %</td></tr>
        <tr data-ra="RA1" data-peso-ra="20.00" data-peso-global="3.00"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra1/">RA1</a></td><td class="ce-code">CE1c</td><td>Se han descrito diferentes herramientas de gestión de proyectos de desarrollo, en aplicación de las metodologías tradicionales y ágiles.</td><td class="num">20 %</td><td class="num">3,00 %</td></tr>
        <tr data-ra="RA1" data-peso-ra="20.00" data-peso-global="3.00"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra1/">RA1</a></td><td class="ce-code">CE1d</td><td>Se ha reconocido el uso y aplicación de la integración y despliegue continuos propios de Devops como parte de las metodologías ágiles de desarrollo.</td><td class="num">20 %</td><td class="num">3,00 %</td></tr>
        <tr data-ra="RA1" data-peso-ra="20.00" data-peso-global="3.00"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra1/">RA1</a></td><td class="ce-code">CE1e</td><td>Se ha descrito el proceso de despliegue en contenedores de aplicaciones, explicando el desarrollo e integración continuas (CI/CD) como parte de una metodología.</td><td class="num">20 %</td><td class="num">3,00 %</td></tr>
        <tr data-ra="RA2" data-peso-ra="17.00" data-peso-global="2.55"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra2/">RA2</a></td><td class="ce-code">CE2a</td><td>Se ha definido el concepto de infraestructura de nube, diferenciándolo del de infraestructura propia (on premise).</td><td class="num">17 %</td><td class="num">2,55 %</td></tr>
        <tr data-ra="RA2" data-peso-ra="17.00" data-peso-global="2.55"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra2/">RA2</a></td><td class="ce-code">CE2b</td><td>Se ha descrito el funcionamiento de la infraestructura de nube, vinculándolo con su modelo de negocio.</td><td class="num">17 %</td><td class="num">2,55 %</td></tr>
        <tr data-ra="RA2" data-peso-ra="17.00" data-peso-global="2.55"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra2/">RA2</a></td><td class="ce-code">CE2c</td><td>Se han analizado los beneficios de la infraestructura de nube con respecto a la infraestructura propia (on premise).</td><td class="num">17 %</td><td class="num">2,55 %</td></tr>
        <tr data-ra="RA2" data-peso-ra="17.00" data-peso-global="2.55"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra2/">RA2</a></td><td class="ce-code">CE2d</td><td>Se ha diferenciado entre la infraestructura de nube y la arquitectura de nube, relacionándolos con los recursos de computación y la ejecución de aplicaciones web.</td><td class="num">17 %</td><td class="num">2,55 %</td></tr>
        <tr data-ra="RA2" data-peso-ra="16.00" data-peso-global="2.40"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra2/">RA2</a></td><td class="ce-code">CE2e</td><td>Se ha determinado el conjunto de componentes hardware y software básico de la infraestructura en la nube, relacionándolo con el aprovisionamiento de recursos virtuales y la implementación de cargas de trabajo en la nube.</td><td class="num">16 %</td><td class="num">2,40 %</td></tr>
        <tr data-ra="RA2" data-peso-ra="16.00" data-peso-global="2.40"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra2/">RA2</a></td><td class="ce-code">CE2f</td><td>Se han caracterizado los componentes de la infraestructura de nube, especificando lo relativo a servidores, redes, almacenamiento y software.</td><td class="num">16 %</td><td class="num">2,40 %</td></tr>
        <tr data-ra="RA3" data-peso-ra="17.00" data-peso-global="2.38"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra3/">RA3</a></td><td class="ce-code">CE3a</td><td>Se ha descrito el modelo de nube pública, esquematizándolo y relacionándolo con la propiedad de los recursos y su uso compartido.</td><td class="num">17 %</td><td class="num">2,38 %</td></tr>
        <tr data-ra="RA3" data-peso-ra="17.00" data-peso-global="2.38"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra3/">RA3</a></td><td class="ce-code">CE3b</td><td>Se ha descrito el modelo de nube privada, esquematizándolo y relacionándolo con la propiedad de los recursos y su uso compartido.</td><td class="num">17 %</td><td class="num">2,38 %</td></tr>
        <tr data-ra="RA3" data-peso-ra="17.00" data-peso-global="2.38"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra3/">RA3</a></td><td class="ce-code">CE3c</td><td>Se ha descrito el modelo de nube híbrida, esquematizándolo y relacionándolo con la propiedad de los recursos y su uso compartido.</td><td class="num">17 %</td><td class="num">2,38 %</td></tr>
        <tr data-ra="RA3" data-peso-ra="17.00" data-peso-global="2.38"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra3/">RA3</a></td><td class="ce-code">CE3d</td><td>Se ha diferenciado entre nubes públicas y privadas, valorando la configuración más adecuada en función de las necesidades de una organización.</td><td class="num">17 %</td><td class="num">2,38 %</td></tr>
        <tr data-ra="RA3" data-peso-ra="16.00" data-peso-global="2.24"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra3/">RA3</a></td><td class="ce-code">CE3e</td><td>Se ha diferenciado entre servicios de nube híbrida y entornos multinube, identificando requisitos y casos de uso específicos.</td><td class="num">16 %</td><td class="num">2,24 %</td></tr>
        <tr data-ra="RA3" data-peso-ra="16.00" data-peso-global="2.24"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra3/">RA3</a></td><td class="ce-code">CE3f</td><td>Se han analizado entornos híbridos y de multinube, identificando sus respectivas necesidades de administración y gobernanza.</td><td class="num">16 %</td><td class="num">2,24 %</td></tr>
        <tr data-ra="RA4" data-peso-ra="20.00" data-peso-global="2.80"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra4/">RA4</a></td><td class="ce-code">CE4a</td><td>Se ha descrito el software como servicio (Software as a Service, en adelante SaaS), identificando su estructura y explicando su funcionamiento.</td><td class="num">20 %</td><td class="num">2,80 %</td></tr>
        <tr data-ra="RA4" data-peso-ra="20.00" data-peso-global="2.80"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra4/">RA4</a></td><td class="ce-code">CE4b</td><td>Se ha descrito la Plataforma como servicio (Plattform as a Service, en adelante PaaS), identificando su estructura y explicando su funcionamiento.</td><td class="num">20 %</td><td class="num">2,80 %</td></tr>
        <tr data-ra="RA4" data-peso-ra="20.00" data-peso-global="2.80"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra4/">RA4</a></td><td class="ce-code">CE4c</td><td>Se ha descrito la Infraestructura como servicio (Infraestructure as a Service, en adelante IaaS), identificando su estructura y explicando su funcionamiento.</td><td class="num">20 %</td><td class="num">2,80 %</td></tr>
        <tr data-ra="RA4" data-peso-ra="20.00" data-peso-global="2.80"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra4/">RA4</a></td><td class="ce-code">CE4d</td><td>Se ha descrito el servicio de arquitectura sin servidor (en adelante, Serverless), identificando su estructura y explicando su funcionamiento.</td><td class="num">20 %</td><td class="num">2,80 %</td></tr>
        <tr data-ra="RA4" data-peso-ra="20.00" data-peso-global="2.80"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra4/">RA4</a></td><td class="ce-code">CE4e</td><td>Se han comparado los principales servicios en la arquitectura de nube, identificando el alcance de cada uno de ellos.</td><td class="num">20 %</td><td class="num">2,80 %</td></tr>
        <tr data-ra="RA5" data-peso-ra="15.00" data-peso-global="2.10"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra5/">RA5</a></td><td class="ce-code">CE5a</td><td>Se han enumerado herramientas relacionadas con el despliegue en contenedores, describiendo sus objetivos, características y funcionamiento.</td><td class="num">15 %</td><td class="num">2,10 %</td></tr>
        <tr data-ra="RA5" data-peso-ra="15.00" data-peso-global="2.10"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra5/">RA5</a></td><td class="ce-code">CE5b</td><td>Se han clasificado las herramientas de validación de calidad y seguridad del código y dependencias de librerías externas o integraciones, describiendo sus características y aplicaciones.</td><td class="num">15 %</td><td class="num">2,10 %</td></tr>
        <tr data-ra="RA5" data-peso-ra="14.00" data-peso-global="1.96"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra5/">RA5</a></td><td class="ce-code">CE5c</td><td>Se ha habilitado el acceso a los recursos y herramientas para desplegar y/o gestionar los entornos de producción definidos en la arquitectura, definiendo personas usuarias y perfiles que permitan y limiten.</td><td class="num">14 %</td><td class="num">1,96 %</td></tr>
        <tr data-ra="RA5" data-peso-ra="14.00" data-peso-global="1.96"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra5/">RA5</a></td><td class="ce-code">CE5d</td><td>Se ha configurado el acceso a un código fuente para ser gestionado a través de herramientas, identificando los parámetros de seguridad y políticas de acceso, a través de las personas usuarias y/o grupos asignados.</td><td class="num">14 %</td><td class="num">1,96 %</td></tr>
        <tr data-ra="RA5" data-peso-ra="14.00" data-peso-global="1.96"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra5/">RA5</a></td><td class="ce-code">CE5e</td><td>Se han validado unas modificaciones del código fuente, ejecutando pruebas de calidad mediante herramientas específicas y documentándolas.</td><td class="num">14 %</td><td class="num">1,96 %</td></tr>
        <tr data-ra="RA5" data-peso-ra="14.00" data-peso-global="1.96"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra5/">RA5</a></td><td class="ce-code">CE5f</td><td>Se han ejecutado comprobaciones de parámetros de seguridad del código, mediante herramientas específicas y de forma periódica.</td><td class="num">14 %</td><td class="num">1,96 %</td></tr>
        <tr data-ra="RA5" data-peso-ra="14.00" data-peso-global="1.96"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra5/">RA5</a></td><td class="ce-code">CE5g</td><td>Se han validado, con anterioridad al despliegue, las dependencias del código de librerías externas o integraciones, usando herramientas de comprobación para verificar la seguridad y funcionalidad e integración con el resto de los componentes del aplicativo.</td><td class="num">14 %</td><td class="num">1,96 %</td></tr>
        <tr data-ra="RA6" data-peso-ra="20.00" data-peso-global="2.80"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra6/">RA6</a></td><td class="ce-code">CE6a</td><td>Se han creado ficheros de definición de infraestructura como código y SDH (Software Define Hardware), usando el lenguaje propio de la plataforma de despliegue.</td><td class="num">20 %</td><td class="num">2,80 %</td></tr>
        <tr data-ra="RA6" data-peso-ra="20.00" data-peso-global="2.80"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra6/">RA6</a></td><td class="ce-code">CE6b</td><td>Se han creado flujos de trabajo para el despliegue del entorno hardware, usando las credenciales proporcionadas y aplicando las configuraciones definidas.</td><td class="num">20 %</td><td class="num">2,80 %</td></tr>
        <tr data-ra="RA6" data-peso-ra="20.00" data-peso-global="2.80"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra6/">RA6</a></td><td class="ce-code">CE6c</td><td>Se han configurado unas definiciones técnicas de uso de control y de seguridad digital para cada entorno, especificando roles de acceso del usuario, roles de acceso del código, acceso al almacenamiento, acceso a las API (Application Programming Interface), entre otros recursos.</td><td class="num">20 %</td><td class="num">2,80 %</td></tr>
        <tr data-ra="RA6" data-peso-ra="20.00" data-peso-global="2.80"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra6/">RA6</a></td><td class="ce-code">CE6d</td><td>Se ha creado la infraestructura definida en los ficheros al efecto dentro de la plataforma, usando las credenciales facilitadas, para su posterior integración en los flujos de trabajo.</td><td class="num">20 %</td><td class="num">2,80 %</td></tr>
        <tr data-ra="RA6" data-peso-ra="20.00" data-peso-global="2.80"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra6/">RA6</a></td><td class="ce-code">CE6e</td><td>Se ha verificado la infraestructura creada después del despliegue, comprobando que se obtiene acceso a todos los recursos de infraestructura.</td><td class="num">20 %</td><td class="num">2,80 %</td></tr>
        <tr data-ra="RA7" data-peso-ra="15.00" data-peso-global="2.10"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra7/">RA7</a></td><td class="ce-code">CE7a</td><td>Se han instalado herramientas de automatización y gestión de paquetes y dependencias en la infraestructura seleccionada.</td><td class="num">15 %</td><td class="num">2,10 %</td></tr>
        <tr data-ra="RA7" data-peso-ra="15.00" data-peso-global="2.10"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra7/">RA7</a></td><td class="ce-code">CE7b</td><td>Se han creado los flujos para mantenimiento, usando las herramientas para la automatización de la administración de la configuración del software y servicios de los sistemas desarrollados.</td><td class="num">15 %</td><td class="num">2,10 %</td></tr>
        <tr data-ra="RA7" data-peso-ra="14.00" data-peso-global="1.96"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra7/">RA7</a></td><td class="ce-code">CE7c</td><td>Se han verificado los flujos para mantenimiento, probando que las acciones automatizadas generan los resultados esperados.</td><td class="num">14 %</td><td class="num">1,96 %</td></tr>
        <tr data-ra="RA7" data-peso-ra="14.00" data-peso-global="1.96"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra7/">RA7</a></td><td class="ce-code">CE7d</td><td>Se han aplicado reglas de seguridad digital, niveles de servicio y consumo definidas en el proyecto, como configuraciones dentro de las herramientas de despliegue, para parametrizar la ejecución de los contenedores.</td><td class="num">14 %</td><td class="num">1,96 %</td></tr>
        <tr data-ra="RA7" data-peso-ra="14.00" data-peso-global="1.96"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra7/">RA7</a></td><td class="ce-code">CE7e</td><td>Se han recogido en las herramientas de monitorización las métricas para elaborar informes de rendimiento y planificación (capacity plan), anticipar el crecimiento y facilitar la gestión de los recursos.</td><td class="num">14 %</td><td class="num">1,96 %</td></tr>
        <tr data-ra="RA7" data-peso-ra="14.00" data-peso-global="1.96"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra7/">RA7</a></td><td class="ce-code">CE7f</td><td>Se ha redactado documentación sobre el uso de los despliegues de código e imágenes de contenedores, almacenándola en los repositorios de código.</td><td class="num">14 %</td><td class="num">1,96 %</td></tr>
        <tr data-ra="RA7" data-peso-ra="14.00" data-peso-global="1.96"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra7/">RA7</a></td><td class="ce-code">CE7g</td><td>Se han incorporado en las herramientas desplegadas acciones automáticas basadas en eventos disparados por errores tales como fallos de trabajo y acceso y estado de finalización.</td><td class="num">14 %</td><td class="num">1,96 %</td></tr>
        <tr class="ce-empty-row" hidden>
          <td colspan="5">No hay criterios de evaluación que coincidan con el filtro seleccionado.</td>
        </tr>
      </tbody>
      <tfoot>
        <tr>
          <td colspan="3">Total visible</td>
          <td class="num" data-ce-foot-ra>—</td>
          <td class="num" data-ce-foot-global>100,00 %</td>
        </tr>
      </tfoot>
    </table>
  </div>
</div>

### Instrumentos de evaluación

| Instrumento | Descripción | Ficha |
| :--- | :--- | :---: |
| [**Pruebas objetivas**](instrumentos/pruebas-objetivas.md) | Pruebas prácticas individuales y supuestos técnicos evaluando los criterios oficiales del módulo | [Ver detalle](instrumentos/pruebas-objetivas.md) |
| [**Actividades entregables**](instrumentos/actividades-entregables.md) | Boletines prácticos, laboratorios reproducibles, informes técnicos y repositorios entregados en Aules/GitHub | [Ver detalle](instrumentos/actividades-entregables.md) |
| [**Observación directa**](instrumentos/observacion-directa.md) | Seguimiento continuo en el aula de la metodología de trabajo, seguridad, depuración y rigor técnico | [Ver detalle](instrumentos/observacion-directa.md) |
| [**Exposiciones y defensa**](instrumentos/exposiciones.md) | Defensa técnica oral y demostración en vivo de los resultados, arquitecturas y evidencias generadas | [Ver detalle](instrumentos/exposiciones.md) |

## Contacto del profesor

| Campo | Información |
| :--- | :--- |
| **Docente** | Miguel Ángel Tomás Amat |
| **Centro** | IES Poeta Paco Mollà (Petrer) |
| **Correo electrónico** | `migueltomas.informatica@iespacomolla.es` |
| **GitHub** | [github.com/migueltomasamat](https://github.com/migueltomasamat) |
| **Tutorías y avisos de grupo** | Consultar horarios y convocatorias actualizadas en **Aules** |
