---
title: Preguntas frecuentes
description: Preguntas frecuentes sobre AEM 6.5 LTS.
solution: Experience Manager
feature: Release Information
role: User,Admin,Developer
exl-id: d18c9dc3-fdcc-4558-b9b6-ecf1ce61048a
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
feature_v2:
  - id: ed762d86-a04b-452b-a08f-86359bb8ff27
    internal-label: Configuration and operations
subfeature_v2:
  - id: c21ccc2b-e0c8-4853-bf41-f12259ed93f8
    internal-label: Release information
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
source-git-commit: 82ce00b2fc8e8cb0acef68aa1485e91e2936f018
workflow-type: tm+mt
source-wordcount: '547'
ht-degree: 60%
---
# Preguntas frecuentes sobre AEM 6.5 LTS {#faq}

Esta página está diseñada para responder algunas preguntas frecuentes acerca de AEM 6.5 LTS.

## ¿Cuál es el propósito de la versión 6.5 LTS de AEM?

Adobe está comprometido con la seguridad y la estabilidad de las aplicaciones que proporciona. La compatibilidad a largo plazo (LTS) de AEM 6.5 proporciona la base para futuras actualizaciones de AEM 6.5. En particular, AEM 6.5 LTS incluye compatibilidad con Oracle Java 17 y Java 21, y es la rama de AEM que recibe nuevas funciones e innovaciones de AEM.

## Soy cliente On-Premise, ¿qué sucede si no actualizo a AEM 6.5 LTS?

AEM 6.5 LTS incluye importantes actualizaciones de seguridad y estabilidad, incluida la compatibilidad con Oracle Java 17 y Java 21. Se recomienda que las organizaciones planifiquen una actualización a 6.5 LTS. Adobe seguirá siendo compatible con AEM 6.5 hasta el 28 de febrero de 2027. Consulte la [hoja de ruta](https://experienceleague.adobe.com/es/docs/experience-manager-release-information/aem-release-updates/update-releases-roadmap#aem65) para obtener más información.

## ¿Se ven afectadas mis personalizaciones e integraciones existentes si actualizo a AEM 6.5 LTS?

Aunque AEM 6.5 LTS tiene como objetivo mantener la compatibilidad con versiones anteriores, se han eliminado algunas funciones y artefactos heredados.
Es esencial revisar las [notas de la versión](/help/release-notes/release-notes.md#deprecated-and-removed-features) y usar la [herramienta AEM Analyzer](/help/sites-deploying/aem-analyzer.md) para evaluar el impacto en sus personalizaciones e integraciones.

## ¿Cómo puedo garantizar el éxito de la transición a AEM 6.5 LTS?

Para garantizar una transición correcta, se recomienda hacer lo siguiente:

* Revisar meticulosamente las [notas de la versión](/help/release-notes/release-notes.md) y la documentación.
* Usar [AEM Analyzer](/help/sites-deploying/aem-analyzer.md) para evaluar la complejidad de la actualización.
* Planear y asignar tiempo y recursos suficientes para el proceso de actualización.
* Participar en las sesiones de habilitación y soporte de Adobe para obtener instrucciones y asistencia.

## ¿Qué son los paquetes de servicio de AEM 6.5 LTS?

Los Service Packs de AEM 6.5 LTS son una actualización acumulativa que incluye todas las correcciones y mejoras realizadas en AEM 6.5 LTS desde su lanzamiento inicial. Se recomienda aplicar el Service Pack más reciente para garantizar que la instancia de AEM esté actualizada con las últimas funciones y parches de seguridad.

## Actualmente estoy en AEM 6.5, ¿puedo actualizar directamente al Service Pack AEM 6.5 LTS sin actualizar a la versión AEM 6.5 LTS GA?

Sí, puede actualizar directamente de AEM 6.5 a cualquier Service Pack AEM 6.5 LTS. Se recomienda revisar las [notas de la versión](/help/release-notes/release-notes.md) y la sección [Actualización a AEM 6.5 LTS](/help/sites-deploying/upgrade.md).

## Actualmente estoy en AEM 6.5 LTS GA, ¿necesito hacer algún cambio de código para actualizar a los Service Packs AEM 6.5 LTS?

No, no es necesario realizar ningún cambio de código para actualizar de los Service Pack AEM 6.5 LTS a AEM 6.5 LTS. Sin embargo, siempre se recomienda revisar las [notas de la versión](/help/release-notes/release-notes.md) y probar las personalizaciones e integraciones en un entorno de ensayo antes de aplicar el Service Pack a la instancia de producción.

## Quiero crear una nueva configuración de AEM 6.5 LTS, ¿puedo empezar directamente con el paquete de servicio de AEM 6.5 LTS?

Sí, puede configurar directamente un nuevo paquete de servicio AEM 6.5 LTS sin configurar la compilación de AEM 6.5 LTS GA. Se recomienda revisar las [notas de la versión](/help/release-notes/release-notes.md) y la sección [Instalación independiente personalizada](/help/sites-deploying/custom-standalone-install.md) para obtener más detalles.
