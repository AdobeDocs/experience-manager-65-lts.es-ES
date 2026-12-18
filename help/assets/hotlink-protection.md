---
title: Activar la protección de vínculos interactivos en Dynamic Media
description: Información sobre cómo activar la protección de vínculos interactivos en Dynamic Media.
contentOwner: Rick Brough
topic-tags: dynamic-media
products: SG_EXPERIENCEMANAGER/6.5/ASSETS
content-type: reference
role: User, Admin
feature: Configuration
solution: Experience Manager, Experience Manager Assets
exl-id: 56eb956e-c6a8-464b-980a-28e0dab0da7c
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
  - id: d09181b5-a36a-43de-ba01-36641440bc43
    internal-label: Experience Manager Assets
feature_v2:
  - id: da0dfbce-df02-4f8b-b32d-a4e3b1d05085
    internal-label: Configuration
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: d74a0ca06e91959f1df22afe233214d51dd18eb0
workflow-type: tm+mt
source-wordcount: '195'
ht-degree: 3%
---
# Configuración de la protección de los vínculos interactivos de Dynamic Media {#activating-hotlink-protection-in-dynamic-media}

Los vínculos interactivos se dan cuando un sitio web de terceros utiliza código HTML para mostrar una imagen del sitio web. El ancho de banda se consume cada vez que se solicita la imagen porque el explorador del visitante accede a ella directamente desde el servidor. La protección de vínculos interactivos *protection* es un método para evitar que otros sitios web se vinculen directamente a imágenes, CSS o JavaScript en sus páginas web. Esta configuración ayuda a reducir el uso innecesario del ancho de banda en la cuenta de Dynamic Media.

[Atención al cliente de Experience Manager](https://experienceleague.adobe.com/es?support-solution=Experience+Manager?lang=es#support) puede configurar un filtro de referente en el nivel CDN (red de distribución de contenido) para que el contenido de Dynamic Media solo se ofrezca a los sitios web de su lista de sitios web permitidos para el dominio.

>[!NOTE]
>
>Esta función requiere que utilice la CDN estándar incluida con Adobe Experience Manager Dynamic Media. Esta función no admite ninguna otra CDN personalizada. Para activar la protección de los vínculos interactivos, un administrador debe enviar un ticket a Asistencia al cliente de Adobe para solicitar el cambio de configuración a su cuenta de Dynamic Media. La activación de la protección de los vínculos interactivos no supone ningún coste adicional.
