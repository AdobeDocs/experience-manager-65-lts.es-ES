---
title: Entrega HTTP2 de contenido
description: Obtenga información sobre cómo HTTP/2 mejora la forma en que los exploradores y servidores se comunican, lo que permite una transferencia de información más rápida y, al mismo tiempo, reduce la cantidad de potencia de procesamiento necesaria.
contentOwner: Rick Brough
products: SG_EXPERIENCEMANAGER/6.5/ASSETS
topic-tags: dynamic-media
content-type: reference
role: User, Admin
feature: Publishing,Configuration
solution: Experience Manager, Experience Manager Assets
exl-id: 7576e0e3-b05a-483b-9d38-316ddf0d5816
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
  - id: d09181b5-a36a-43de-ba01-36641440bc43
    internal-label: Experience Manager Assets
feature_v2:
  - id: da0dfbce-df02-4f8b-b32d-a4e3b1d05085
    internal-label: Configuration
  - id: f59890ff-de81-47d5-9ef8-7ab2dd10c6c3
    internal-label: Authoring and publishing content
subfeature_v2:
  - id: f901afa4-5613-4581-add5-219fa5f03fb5
    internal-label: Publishing
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: d74a0ca06e91959f1df22afe233214d51dd18eb0
workflow-type: tm+mt
source-wordcount: '758'
ht-degree: 3%
---
# Entrega de contenido HTTP/2 {#http-delivery-of-content}

Adobe anuncia la disponibilidad del envío de contenido HTTP/2 con el beneficio general de mejorar el rendimiento.

>[!NOTE]
>
>Esta función requiere que utilice la CDN estándar incluida con Adobe Experience Manager Dynamic Media. Esta función no admite ninguna otra CDN personalizada.

## ¿Qué es HTTP/2? {#what-is-http}

HTTP/2 mejora la forma en que los exploradores y servidores se comunican. Permite una transferencia de información más rápida al tiempo que reduce la cantidad de potencia de procesamiento necesaria.

El siguiente sitio web describe HTTP/2 y sus ventajas de forma breve y sencilla:

[Lo que debe saber sobre HTTP/2](https://www.engadget.com/2015-02-24-what-you-need-to-know-about-http-2.html)

## ¿Cuáles son las principales ventajas de pasar a HTTP/2 para la entrega de contenido? {#what-are-the-key-benefits-of-moving-to-http-for-content-delivery}

La mejora del rendimiento puede variar considerablemente. Se basa en factores como el código del sitio web, el uso de Dynamic Media y el dispositivo, la pantalla y la ubicación del consumidor.

Las propias pruebas de Adobe arrojaron los siguientes resultados:

* En el caso de las imágenes, el tiempo de respuesta mejoró entre un 7 % y un 28 % en función del dispositivo y el explorador. Las mejoras de rendimiento más notables se obtuvieron en dispositivos iOS.
* Para los espectadores, el rendimiento del tiempo de carga mejoró hasta un 15 %.

Ver también [Introducción a HTTP/2](https://techdocs.akamai.com/tutorials/docs/introducing-http-2)

## ¿Puedo cambiar a HTTP/2? {#am-i-eligible-to-switch-over-to-http}

Para utilizar HTTP/2, debe cumplir los siguientes requisitos:

* Utilice HTTPS seguro para las solicitudes de medios enriquecidos.
* Utilice la CDN (red de distribución de contenido) incluida en Adobe como parte de la licencia de Dynamic Media.
* Utilice un dominio específico (non-company-h.assetsadobe#.com).

  Si ya tiene un dominio dedicado, puede solicitar activar esta función a través de Asistencia al cliente de Adobe.

  Si no tiene un dominio dedicado, Adobe tiene previsto programar la transición a HTTP/2 en 2018.

## ¿Cuál es el proceso para habilitar HTTP/2 en mi cuenta de Dynamic Media? {#what-is-the-process-for-enabling-http-for-my-dynamic-media-account}

La solicitud se inicia para habilitar HTTP/2; no se realiza automáticamente.

1. Para habilitar HTTP/2, inicie una solicitud de asistencia al cliente de Adobe. Ver [Abrir un ticket de asistencia](https://experienceleague.adobe.com/es?support-solution=General&lang=en&support-tab=home#support).

   1. Proporcione la siguiente información en su solicitud de soporte:

      1. Nombre del contacto principal, correo electrónico, teléfono.
      1. Todos los dominios que deben transferirse a HTTP/2.
      1. Compruebe que utiliza HTTPS seguro para solicitudes de medios enriquecidos.
      1. Compruebe que utiliza la CDN a través de Adobe y que no tiene una relación directa con el proveedor de CDN.
      1. Compruebe que utiliza un dominio dedicado. Si utiliza Dynamic Media, debe utilizar un dominio dedicado.

   1. Atención al cliente le añade a la lista de espera de clientes HTTP/2 en el momento en que se recibieron las solicitudes.
   1. Cuando Adobe esté listo para administrar su solicitud, el Servicio de atención al cliente se pondrá en contacto con usted para coordinar la transición y establecer una fecha objetivo.
   1. Se le notifica una vez finalizada y puede verificar que la transición a HTTP/2 se ha realizado correctamente.

      Dado que el explorador no proporciona esta información, es necesario descargar una extensión.

      Para Firefox y Chrome, hay una extensión llamada &quot;HTTP/2 e indicador SPDY&quot;. Los navegadores solo admiten HTTP/2 de forma segura, por lo que es necesario llamar a una dirección URL con https para verificarla. Si se admite HTTP/2, la extensión lo indica con un símbolo Flash azul y un encabezado &quot;X-Firefox-Spray&quot;: &quot;h2&quot;.

## ¿Cuándo puedo esperar que se realice la transición a HTTP/2? {#when-can-i-expect-to-be-transitioned-over-to-http}

Las solicitudes se procesan en el orden en que el servicio de atención al cliente las recibe.

>[!NOTE]
>
>Puede haber un retraso significativo porque la transición a HTTP/2 implica borrar la caché. Por lo tanto, solo se pueden gestionar unas pocas transiciones de cliente a la vez.

## ¿Cuáles son los riesgos de pasar a HTTP/2? {#what-are-the-risks-with-moving-to-http}

La transición a HTTP/2 borra la caché en la CDN porque implica pasar a una nueva configuración de CDN.

El contenido no almacenado en caché visita directamente los servidores de origen de Adobe hasta que se vuelve a crear la caché. Como tal, Adobe tiene previsto gestionar varias transiciones de clientes a la vez, de modo que se mantenga un rendimiento aceptable al extraer solicitudes del origen.

## ¿Cómo puede verificar si una dirección URL o sitio web está activado con HTTP/2? {#how-can-you-verify-whether-a-url-or-website-is-activated-with-http}

Dado que el explorador no indica este hecho, es necesario descargar una extensión.

Para Firefox y Chrome, hay una extensión llamada &quot;HTTP/2 e indicador SPDY&quot;. Los navegadores solo admiten http/2 de forma segura, por lo que es necesario llamar a una dirección URL con https para verificarla. Si http/2 es compatible, la extensión lo indica con un símbolo Flash azul y un encabezado `X-Firefox-Spdy`: `h2`.
