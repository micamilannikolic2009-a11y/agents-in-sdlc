---
title: "Lección 12 - Publicar el sitio con GitHub Pages"
description: "Usa la aplicación GitHub Copilot para configurar un flujo de trabajo de Pages, revisar su pull request y comprobar el Space Quiz publicado."
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

Da al Space Quiz una presencia pública mediante su publicación con GitHub Pages. Copilot puede preparar el flujo de trabajo y orientar el despliegue, pero tú eres responsable de revisar los cambios y confirmar que el sitio esté activo.

En esta lección vas a:

- pedir a Copilot que configure un despliegue con GitHub Pages.
- revisar el flujo de trabajo y la pull request antes de fusionarla.
- seguir el despliegue y comprobar el sitio publicado.

## Escenario

El Space Quiz ya está en un repositorio de GitHub, pero sus usuarios necesitan una forma sencilla de probarlo. Publicar el sitio de un único archivo con GitHub Pages lo hace disponible desde una URL pública sin añadir un servidor ni una dependencia de tiempo de ejecución.

## Pide a Copilot que prepare el despliegue

> [!WARNING]
> Crear una pull request puede confirmar y enviar código. Revisa la configuración de aprobaciones y el repositorio de destino antes de enviar esta petición. Con **Approve all**, no debes esperar un aviso de confirmación independiente.

En la sesión de Copilot App para `space-quiz`, envía esta petición:

```plaintext
Prepare a GitHub Pages deployment for this repository. Create a GitHub Actions workflow that builds the website if needed and deploys it to GitHub Pages after changes reach the default branch. Add a README describing the app and how to run it locally if one does not already exist. Create a pull request with these changes and report its link and any required Pages settings or permissions. Do not merge, enable auto-merge, change Pages settings, or deploy. Stop and wait for my review.
```

## Revisa el flujo de trabajo y la pull request

1. Confirma que el README se añade solo si el repositorio todavía no tiene uno.
2. Revisa los cambios de la pull request, incluidos los pasos de compilación y despliegue del flujo de trabajo, los activadores y los permisos.
3. Confirma que el flujo de trabajo se despliega desde la rama predeterminada, no desde una pull request sin fusionar.
4. Solicita las correcciones necesarias y revisa el diff actualizado. Espera a que superen las comprobaciones requeridas de la pull request antes de autorizar la fusión.

## Autoriza la fusión y el despliegue

> [!WARNING]
> La siguiente petición autoriza al agente a fusionar la pull request revisada, cambiar la configuración de Pages del repositorio y publicar el sitio. Envíala solo después de completar la revisión y confirmar el repositorio y la pull request. La configuración de aprobaciones puede permitir estas acciones sin otro aviso de confirmación.

Reemplaza `<PR_NUMBER>` por el número de la pull request que revisaste y, después, envía esta petición independiente:

```plaintext
I have reviewed pull request <PR_NUMBER> in this repository and authorize its merge and deployment. Enable GitHub Pages using GitHub Actions, merge that pull request only after required checks pass, and monitor the deployment until it succeeds. Report the final URL of the live website. If you lack permission to enable Pages or merge, tell me exactly what I need to approve or do; do not report success until the site is live.
```

![Diagrama de tres etapas: una pull request fusionada de space-quiz; una ejecución correcta de GitHub Actions que muestra los pasos Build website, Upload artifact y Deploy to Pages; y el Space Quiz activo en yourname.github.io/space-quiz/.](../../../_images/first-steps-app-pages-deploy.svg)

## Comprueba el despliegue

1. Sigue la ejecución del despliegue de GitHub Actions hasta que termine correctamente.
2. Abre la URL indicada y confirma que el Space Quiz se carga.

Si el agente no puede habilitar Pages ni fusionar la pull request, sigue las instrucciones específicas que te proporcione. No consideres completa la tarea hasta que el despliegue termine correctamente y el sitio activo se cargue.

## Resumen y próximos pasos

Tu Space Quiz ya está disponible como sitio activo y has comprobado el despliegue en lugar de confiar únicamente en el informe del agente. Continúa con la [Lección 13: Repaso y próximos pasos][next-lesson].

[next-lesson]: ../13-review/
