---
title: Configurar el acceso a funciones basadas en cuentas
description: Obtenga información sobre cómo crear una función para una cuenta específica en Adobe Real-Time CDP Collaboration. Asigne usuarios a la función para que cada equipo pueda acceder a la cuenta correcta.
hide: true
source-git-commit: c618aa226a03333f2480b3c403069b2e3c4b5c64
workflow-type: tm+mt
source-wordcount: '309'
ht-degree: 2%
---

# Configurar el acceso a funciones basado en cuentas

Utilice el acceso a funciones basadas en cuentas en Adobe Real-Time CDP Collaboration para restringir los usuarios a cuentas específicas. Cree una función personalizada, asóciela a una o varias cuentas de Collaboration y asigne usuarios a la función.

## Antes de empezar

Necesita la función **[!UICONTROL Collaboration Manager]** para crear cuentas y administrar permisos. La función concede acceso a todas las cuentas de Collaboration existentes y futuras de la organización. Ese acceso incluye los datos, las audiencias, las conexiones y los flujos de trabajo asociados con esas cuentas.

## Crear una función específica de la cuenta

Cree una cuenta de Collaboration independiente cuando un equipo o una marca necesiten administrar su trabajo por separado. A continuación, cree una función para la cuenta.

1. Cree una cuenta de Collaboration para el equipo.
1. Abra el área de trabajo **[!UICONTROL Permisos]**.
1. Select **[!UICONTROL Crear rol]**.
1. Introducir un nombre de función.
1. Select **[!UICONTROL Collaboration]** de la lista desplegable de productos.
1. Select utiliza la cuenta de Collaboration a la que los usuarios deben acceder.
1. Asigne los permisos de recursos de Collaboration que necesita el equipo.
1. Guarde la función.

## Asignar usuarios a la función

Agregue las personas que necesiten acceder a la cuenta.

1. Abra la nueva función.
1. Select **[!UICONTROL Agregar usuarios]**.
1. Busque y seleccione los usuarios que desea agregar.
1. Seleccione **[!UICONTROL Guardar]**.

La función personalizada concede acceso solo a las cuentas de Collaboration asociadas con esa función.

## Ejemplo: Restringir el acceso por equipo

Una liga deportiva gestiona tres equipos en una organización de Collaboration. Cree una cuenta y una función personalizadas independientes para cada equipo:

| cuenta de Collaboration | Función personalizada |
| --- | --- |
| Equipo 1 | Usuarios del equipo 1 |
| Equipo 2 | Usuarios de Equipo 2 |
| Equipo 3 | Usuarios de Equipo 3 |

Asigne usuarios a la función de su equipo. Por ejemplo, el rol Usuarios del equipo 1 concede acceso a la cuenta Equipo 1, no a Equipo 2 o Equipo 3.
