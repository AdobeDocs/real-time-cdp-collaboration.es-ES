---
title: Cuentas principales y secundarias
description: Cree una cuenta secundaria en Real-Time CDP Collaboration seleccionando una principal durante la configuración.
badgeBeta: label="Beta" type="Informative"
hide: true
source-git-commit: a4472f168be02d0206a0ccf650eb5f550d17dfaf
workflow-type: tm+mt
source-wordcount: '551'
ht-degree: 1%
---

# Cuentas principales y secundarias {#parent-and-child-accounts}

Para conectar una cuenta nueva a una existente en Real-Time CDP Collaboration, seleccione un padre durante la configuración.

## Relaciones de cuenta {#account-relationship-concepts}

Al crear una cuenta secundaria, Collaboration la conecta automáticamente a la cuenta principal seleccionada. El padre y el hijo describen la relación entre las cuentas, no sus funciones como anunciantes o editores.

En una configuración típica de red de medios comerciales, la red utiliza una cuenta de editor como principal. Las marcas utilizan las cuentas de anunciante como elementos secundarios.

## Requisitos previos {#prerequisites}

Confirme que su organización tiene acceso a la creación de cuentas secundarias. Esta función solo está disponible para las organizaciones seleccionadas.

Asegúrese de que puede abrir el flujo de trabajo de configuración de la cuenta en Collaboration. Para obtener instrucciones generales de acceso, vea la [descripción general del control de acceso](/help/guide/permissions/overview.md).

Identifique una cuenta existente de Collaboration en su organización para utilizarla como la principal. Puede seleccionar cualquier tipo de colaborador, sujeto a las [limitaciones conocidas](#known-limitations).

## Crear una cuenta secundaria {#create-a-child-account}

Abra [flujo de trabajo de configuración de cuenta](/help/guide/setup/onboard-account.md#set-up-account). En **[!UICONTROL Detalles]**, escriba un **[!UICONTROL nombre de cuenta]** y seleccione el **[!UICONTROL Rol]** y el **[!UICONTROL Sector]**.

A continuación, seleccione la cuenta que identificó de **[!UICONTROL Cuenta principal]**.

![El paso Detalles de Configurar cuenta muestra una cuenta existente seleccionada en el campo Cuenta principal.](../../assets/setup/create-child-account/select-parent-account.png)

No es necesario configurar las claves de coincidencia. El paso **[!UICONTROL Claves de coincidencia]** desaparece después de seleccionar un elemento principal. Al crear la cuenta secundaria, la secundaria hereda las claves de coincidencia y los casos de uso de la principal.

Complete los demás detalles necesarios de la cuenta y, a continuación, seleccione **[!UICONTROL Completar]**. Un cuadro de diálogo de confirmación confirma que la cuenta secundaria se creó correctamente.

![La ficha Mi cuenta muestra el nuevo perfil de cuenta secundaria y la notificación de la cuenta creada correctamente.](../../assets/setup/create-child-account/child-account-created.png)

## Buscar la conexión principal {#find-the-account-connection}

Para encontrar la conexión con la cuenta principal, cambie primero a la cuenta secundaria.

A continuación, abre **[!UICONTROL Connect]** y selecciona **[!UICONTROL Mis conexiones]**. Busque el padre por el nombre de cuenta seleccionado durante la configuración.

![La ficha Mis conexiones de la cuenta secundaria muestra la tarjeta de la cuenta principal con el estado Activo y la acción Ver conexión.](../../assets/setup/create-child-account/parent-account-in-my-connections.png)

Select **[!UICONTROL Ver conexión]** para abrir los detalles de conexión. Para obtener más información, vea [Ver una conexión](/help/guide/connect/manage-connections.md#view-connection).

## Buscar una cuenta secundaria {#view-and-filter-accounts}

Para buscar una cuenta secundaria por nombre, cambie primero a su cuenta principal.

A continuación, abre **[!UICONTROL Connect]** y selecciona **[!UICONTROL Mis conexiones]**. En **[!UICONTROL Conexiones existentes]**, busque la cuenta secundaria.

![La sección Conexiones existentes en la cuenta principal muestra la tarjeta de cuenta secundaria con el estado Activo y la acción Ver conexión.](../../assets/setup/create-child-account/child-account-in-existing-connections.png)

Select **[!UICONTROL Ver conexión]** para abrir los detalles de conexión.

## Limitaciones conocidas {#known-limitations}

Al crear una cuenta secundaria o administrar su relación, se aplican los límites siguientes:

* No puede utilizar una cuenta secundaria como la principal de otra cuenta secundaria.
* Cada cuenta secundaria solo puede tener una cuenta principal.
* No puede convertir una cuenta existente en una cuenta secundaria asignándola a una principal.
* No se puede quitar la relación principal de una cuenta secundaria.

## Próximos pasos {#next-steps}

Después de crear una cuenta secundaria, puede conceder acceso a las audiencias de la cuenta principal a través de una conexión elegible. Si la subvención permite la creación de audiencias, también puede utilizar las audiencias compartidas para crear nuevas audiencias en la cuenta secundaria. Si su organización tiene acceso a la activación directa, puede configurarla por separado.

* [Conceder acceso a las audiencias de la cuenta principal](/help/guide/setup/virtual-audience-access.md#share-an-audience)
* [Búsqueda y uso de audiencias compartidas](/help/guide/setup/virtual-audience-access.md#find-and-use-shared-audiences)
* [Comprobar requisitos previos de activación directa](/help/guide/destinations/direct-audience-activation.md#prerequisites)
* [Configuración y administración de destinos](/help/guide/destinations/manage-destinations.md)
