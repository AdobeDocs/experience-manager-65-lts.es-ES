---
title: Preparación del contenido para su traducción
description: Aprenda a preparar el contenido para la traducción en Adobe Experience Manager.
contentOwner: Guillaume Carlino
feature: Language Copy
solution: Experience Manager, Experience Manager Sites
role: Admin
exl-id: 3db57dbc-757d-44be-8d32-ea5bc1f02fc8
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
  - id: c45915cf-e157-4af7-a80d-97b905bcb3a5
    internal-label: Experience Manager Sites
feature_v2:
  - id: d9d38edd-df1b-480c-8f5e-72b62576f390
    internal-label: Site and page features
subfeature_v2:
  - id: e15a4109-ae5d-497d-b301-31149e35aed4
    internal-label: Language Copy Wizard
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 2f93bd97c50f837a12b0d9dbd08d3545c1695a3a
workflow-type: tm+mt
source-wordcount: '780'
ht-degree: 36%
---
# Preparación del contenido para su traducción{#preparing-content-for-translation}

Por lo general, los sitios web multilingües ofrecen contenido en varios idiomas. El sitio es creado en un idioma y luego traducido a otros idiomas. Por lo general, los sitios multilingües constan de ramas de páginas, donde cada rama contiene las páginas del sitio en un idioma diferente.

El sitio de muestra de Geometrixx incluye varias ramas de idioma y utiliza la siguiente estructura:

```xml
/content
    |- geometrixx
             |- en
             |- fr
             |- de
             |- es
             |- it
             |- ja
             |- zh
```

Cada rama de idioma de un sitio se denomina copia de idioma. La página raíz de una copia de idioma, conocida como raíz de idioma, identifica el idioma del contenido en la copia de idioma. Por ejemplo, `/content/geometrixx/fr` es la raíz del idioma para la copia de idioma en francés. Las copias de idioma deben usar una [raíz de idioma configurada correctamente](/help/sites-administering/tc-prep.md#creating-a-language-root) para que el idioma correcto se dirija cuando se realicen traducciones de un sitio de origen.

La copia de idioma para la que creó originalmente el contenido del sitio es el maestro de idioma. El maestro de idiomas es la fuente que se traduce a otros idiomas.

Siga estos pasos para preparar su sitio para la traducción:

1. Cree la raíz de idioma del maestro de idioma. Por ejemplo, la raíz de idioma del sitio de demostración de Geometrixx en inglés es /content/geometrixx/en. Asegúrese de que la raíz del idioma esté configurada correctamente según la información de [Creación de una raíz de idioma](/help/sites-administering/tc-prep.md#creating-a-language-root).
1. Cree el contenido del maestro de idioma.
1. Cree la raíz de idioma de cada copia de idioma para su sitio. Por ejemplo, la copia en francés del sitio de muestra de Geometrixx es /content/geometrixx/fr.

Después de preparar el contenido para la traducción, puede crear automáticamente las páginas que faltan en las copias de idioma y en los proyectos de traducción asociados. (Consulte [Creación de un proyecto de traducción](/help/sites-administering/tc-manage.md).) Para obtener una descripción general del proceso de traducción de contenido en AEM, consulte [Traducción de contenido para sitios web multilingües](/help/sites-administering/translation.md).

## Creación de una raíz de idioma {#creating-a-language-root}

Cree una raíz de idioma como la página raíz de una copia de idioma que identifique el idioma del contenido. Después de crear la raíz del idioma, puede crear proyectos de traducción que incluyan la copia de idioma.

Para crear la raíz de idioma, cree una página y utilice un código de idioma ISO como valor para la propiedad Nombre. El código de idioma debe tener uno de los siguientes formatos:

* `<language-code>`El código de idioma admitido es un código de dos letras como se define en ISO-639-1, por ejemplo, `en`.

* `<language-code>_<country-code>` o `<language-code>-<country-code>`El código de país admitido es un código de dos letras en minúsculas o mayúsculas, tal como se define en la norma ISO 3166, por ejemplo, `en_US`, `en_us`, `en_GB`, `en-gb`.

>[!NOTE]
>
>Para las instalaciones de AEM que se ejecutan en Java 17 o Java 21, la asignación de configuración regional de Java predeterminada utiliza `he` para hebreo, `yi` para yiddish y `id` para indonesio en lugar de los códigos heredados `iw`, `ji` y `in`. Es posible que no se encuentren diccionarios de i18n existentes que utilicen códigos heredados.
>
>Use los códigos actuales para raíces de idioma y diccionarios i18n: reemplace `iw` por `he`, `ji` por `yi` y `in` por `id`.
>
>Si necesita conservar los códigos heredados como solución de compatibilidad, establezca la propiedad del sistema Java `java.locale.useOldISOCodes` en `true` al iniciar AEM, con el argumento JVM `-Djava.locale.useOldISOCodes=true`. La propiedad es de solo lectura al inicio del tiempo de ejecución de Java; cambiarla mientras se ejecuta AEM no tiene ningún efecto.

Puede utilizar cualquiera de los dos formatos, según la estructura que haya elegido para el sitio global.  Por ejemplo, la página raíz de la copia en francés del sitio de Geometrixx tiene `fr` como propiedad Nombre. La propiedad Name se utiliza como nombre del nodo de página en el repositorio y, por lo tanto, determina la ruta de la página. (http://localhost:4502/content/geometrixx/fr.html)

El siguiente procedimiento utiliza la interfaz de usuario táctil para crear una copia de idioma de un sitio web. Para obtener instrucciones que usan la IU clásica, vea [Crear una raíz de idioma con la IU clásica](/help/sites-administering/tc-lroot-classic.md).

1. Vaya a Sitios.
1. Haga clic en el sitio para el que desea crear una copia de idioma.

   Por ejemplo, para crear una copia de idioma del sitio de Geometrixx Outdoors, debe hacer clic en Sitio de Geometrixx Outdoors.

1. Haga clic en Crear y, a continuación, en Crear página.

   ![chlimage_1-21](assets/chlimage_1-21a.png)

1. Seleccione la plantilla de página y haga clic en Siguiente.
1. En el campo Nombre, escriba el código de país con el formato `<language-code>` o `<language-code>_<country-code>`, por ejemplo, `en`, `en_US`, `en_us`, `en_GB`, `en_gb`. Escriba un título para la página.

   ![chlimage_1-22](assets/chlimage_1-22a.png)

1. Haga clic en Crear. En el cuadro de diálogo de confirmación, haga clic en **Listo** para volver a la consola Sitios o en **Abrir** para abrir la copia de idioma.

## Ver el estado de las raíces de los idiomas {#seeing-the-status-of-language-roots}

La IU táctil optimizada proporciona un panel Referencias que muestra una lista de las raíces de idioma que se han creado.

![chlimage_1-23](assets/chlimage_1-23a.png)

El siguiente procedimiento utiliza la IU táctil optimizada para abrir el panel Referencias de una página.

1. En la consola Sitios, seleccione una página del sitio y haga clic en **Referencias**.

   ![chlimage_1-24](assets/chlimage_1-24a.png)

1. En el panel Referencias, haga clic en **Copias de idioma**. El panel Copias de idioma muestra las copias de idioma del sitio web.
