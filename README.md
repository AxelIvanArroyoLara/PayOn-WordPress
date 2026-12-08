# PayOn para WordPress

**PayOn — Paga y activa.**

PayOn es una infraestructura modular que conecta pagos digitales mediante CoDi, a través de Pey, con la activación de máquinas automáticas y servicios físicos. Este repositorio corresponde al entregable independiente de PayOn para el WordPress Bounty de Hackatón México 2026.

## Objetivo

Definir y desarrollar un plugin instalable de WordPress para integrar cobros CoDi, gestionar productos o servicios y contemplar la activación de dispositivos automáticos. La integración con WooCommerce considera tanto el checkout clásico como los bloques de Checkout; su alcance definitivo dependerá de los requisitos del bounty.

WordPress ofrecerá la experiencia de compra y se comunicará con una API independiente. No será responsable de controlar directamente máquinas ni de ejecutar acciones físicas.

## Problema y propuesta de valor

Los comercios que ofrecen productos o servicios asociados a dispositivos físicos necesitan vincular el resultado de un pago digital con la entrega o activación correspondiente. PayOn propone separar la experiencia de compra, la confirmación del pago y la comunicación con los dispositivos en componentes modulares.

El plugin busca acercar esta capacidad a sitios WordPress y WooCommerce, mientras que los servicios externos se ocupan de la integración con Pey y CoDi y de coordinar los eventos de activación. Esta separación permite evolucionar cada componente sin convertir WordPress en el sistema de control físico.

## Arquitectura preliminar

El siguiente diagrama representa una propuesta inicial, no una arquitectura desplegada ni un contrato definitivo entre componentes.

```mermaid
flowchart LR
    Comprador[Comprador]
    WC[WordPress y WooCommerce]
    Plugin[Plugin PayOn]
    API[Amazon API Gateway]
    Lambda[AWS Lambda<br/>dominio y handlers]
    Pey[Pey y CoDi]
    DB[(Amazon DynamoDB)]
    Secrets[AWS Secrets Manager]
    Activacion[Servicio de activación<br/>de dispositivos]

    Comprador --> WC
    WC --> Plugin
    Plugin <-->|API REST sobre HTTPS| API
    API --> Lambda
    Lambda <-->|solicitud y resultado de pago| Pey
    Lambda <--> DB
    Lambda -. credenciales .-> Secrets
    Lambda -->|evento autorizado| Activacion
```

## Stack tecnológico previsto

- **Plugin:** PHP, WordPress Plugin API y WordPress REST API.
- **Comercio electrónico:** WooCommerce, con evaluación de checkout clásico y bloques modernos.
- **Pagos:** API de Pey para operaciones relacionadas con CoDi.
- **Backend:** Python y AWS Lambda, expuesto mediante Amazon API Gateway.
- **Persistencia y secretos:** Amazon DynamoDB y AWS Secrets Manager.
- **Infraestructura:** AWS CDK con TypeScript.
- **Calidad:** pruebas para los componentes del plugin, backend e infraestructura, según se concrete la implementación.

## Estructura del repositorio

```text
plugin/payon/                 Plugin instalable de WordPress
├── includes/                 Componentes compartidos del plugin
├── admin/                    Administración y configuración
├── public/                   Integración y experiencia pública
├── integrations/woocommerce/ Adaptadores para WooCommerce
├── blocks/                   Integración con bloques de WooCommerce
└── assets/                   Recursos estáticos del plugin
backend/                      Servicios independientes en Python
├── domain/                   Reglas y modelos del dominio
├── handlers/                 Entradas y manejadores de solicitudes
├── integrations/pey/         Adaptación de la API de Pey
└── security/                 Controles de seguridad del backend
infrastructure/cdk/           Definición de infraestructura con AWS CDK
contracts/                    Contratos entre plugin, API y servicios
tests/                        Pruebas automatizadas
scripts/                      Herramientas de desarrollo y mantenimiento
docs/                         Documentación técnica y funcional
```

Los directorios aún sin contenido se conservan mediante archivos `.gitkeep`. La estructura es preliminar y puede ajustarse a los requisitos definitivos del bounty.

## Funcionalidades previstas

- Configuración del plugin y conexión con los servicios de PayOn.
- Inicio y consulta del estado de pagos CoDi a través de Pey.
- Vinculación del resultado del pago con productos o servicios.
- Compatibilidad por definir con checkout clásico y bloques de WooCommerce.
- Comunicación con un backend independiente para coordinar eventos de activación.
- Registro y seguimiento de estados relevantes para soporte y operación.

Estas funcionalidades son objetivos de diseño; no están implementadas en el estado inicial del repositorio.

## Independencia respecto a PayOn Core

Este entregable se desarrolla como un plugin autónomo con backend e infraestructura propios. No debe depender directamente del código fuente de `payon-core`. Las integraciones con pagos y servicios externos se realizarán mediante contratos y APIs explícitos, por definir. Esto permite instalar y evolucionar el entregable de WordPress de forma independiente.

El backend coordinará los procesos que requieren interacción con Pey y con los servicios de activación. WordPress no tendrá conexión directa ni responsabilidad de control sobre el hardware.

## Consideraciones de seguridad

- Mantener credenciales y secretos fuera del repositorio y de la configuración pública de WordPress; el diseño de backend contempla AWS Secrets Manager.
- Proteger las comunicaciones externas con HTTPS y validar las respuestas antes de cambiar el estado de una compra.
- Verificar autenticidad, integridad y actualidad de las notificaciones de pago antes de procesarlas; los mecanismos concretos quedan pendientes de los contratos de Pey.
- Diseñar el procesamiento de eventos para tolerar reintentos sin duplicar pagos ni activaciones.
- Aplicar las capacidades, nonces, validación y sanitización apropiadas en las operaciones de WordPress.
- Limitar permisos y datos intercambiados a lo estrictamente necesario, y evitar registrar información sensible.
- Mantener separada la autorización de pagos de cualquier instrucción dirigida a dispositivos físicos.

## Estado inicial

Este repositorio se encuentra en fase de estructura y definición preliminar. Incluye documentación y directorios de trabajo, pero no contiene código funcional, dependencias instaladas ni infraestructura desplegada. Los contratos, flujos de pago, requisitos de WooCommerce y criterios de activación deberán confirmarse antes de iniciar la implementación.
