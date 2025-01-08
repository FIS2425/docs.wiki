¡Bienvenido a la wiki de los microservicios **Auth Service** y **Logger Service**! Este microservicio forma parte del proyecto **CloudMedix**, un sistema cloud diseñado para la gestión de consultoría médica.

A continuación se detalla toda la información requerida en relación al **Equipo 1**, formado por **Antonio Rodríguez** y **Álvaro González**.

## Nivel de acabado

| Categoria | Nivel de Acabado |    1-10   |
| --------- | ---------------- | --------- |
| Microservicio Individual (Auth + Logger) | Avanzado | 10 |
| Aplicación Completa | Avanzado | 10 |

## Descripción de la aplicación

**CloudMedix** es una aplicación de consultoría médica diseñada para gestionar de manera eficiente los procesos relacionados con una clínica o sistema de salud mediante una arquitectura basada en microservicios. Cada microservicio tiene una funcionalidad específica, como la autenticación de usuarios, gestión de pagos, notificaciones, historial clínico, turnos laborales, y citas médicas.

La aplicación permite a los usuarios realizar operaciones críticas como programar citas, gestionar datos de pacientes y personal, y procesar pagos, garantizando modularidad, escalabilidad y facilidad de mantenimiento. Además, incluye un sistema de registro de eventos para el monitoreo y auditoría de las operaciones realizadas.

## Descomposición en microservicios

Nuestro equipo ha sido el responsable de implementar los microservicios de **_authorization_** y **_logger_**.

| Nombre del Microservicio     | Puerto | Descripción                                                     | Pareja asociada                         |
|------------------------------|--------|-----------------------------------------------------------------|-----------------------------------------|
| Auth Service                | 3001   | Servicio de autenticación y gestión de sesiones.               | **Antonio Rodríguez y Álvaro González** [Enlace al microservicio](https://github.com/FIS2425/authorization-svc)  |
| Payment Service             | 3003   | Servicio de procesamiento de pagos.                            | María García y Manuel Sánchez           |
| Alert Service               | 3004   | Servicio de notificación y alertas.                            | Carlos Baquero y Aitor Rodríguez        |
| Clinical History Service    | 3005   | Servicio de gestión del historial clínico de pacientes.        | Daniel Arriaza y Rafael González        |
| Patient Service             | 3006   | Servicio de gestión de datos de pacientes.                     | María García y Manuel Sánchez           |
| Staff Service               | 3007   | Servicio de gestión de datos de personal.                      | Carlos Baquero y Aitor Rodríguez        |
| Clinic Service              | 3003   | Servicio de gestión de información de clínicas.                | María García y Manuel Sánchez           |
| Event Logger                | 3009   | Servicio de registro de eventos del sistema.                   | **Antonio Rodríguez y Álvaro González** [Enlace al microservicio](https://github.com/FIS2425/logger-svc)    |
| Work Shift Service          | 3011   | Servicio de gestión de turnos laborales del personal.          | Álvaro Bernal y Adrián Romero           |
| Appointment Service         | 3012   | Servicio de programación de citas médicas.                     | Álvaro Bernal y Adrián Romero           |

![image](https://github.com/user-attachments/assets/868fcdd7-5a30-4475-9fde-0e275f1987e9)

## Customer Agreement

El Customer Agreement de la aplicación CloudMedix se encuentra disponible en nuestro repositorio de documentación: [Enlace al Customer Agreement](https://github.com/FIS2425/docs/wiki)

## Descripción del API REST

### Authorization

Disponible en: [Enlace a la documentación de Authorization](https://github.com/FIS2425/authorization-svc/blob/main/openapi.md)

### Logger

El microservicio del logger se encarga de gestionar y almacenar todos los logs de los diferentes microservicios. Su API REST consta de los siguientes endpoints:

- **`GET /logs`**: obtiene una lista las peticiones cuyos logs han sido almacenados en AWS S3, ordenadas de la más reciente a la más antigua. Requiere autenticación de administrador.

- **`GET /logs/{requestId}`**: obtiene los logs almacenados en AWS S3 de un una petición específica. Requiere autenticación de administrador.


## Justificación de los requisitos

### Microservicio Básico

| Criterio                          | Cumplido | Evidencia                                                                                                            |
| --------------------------------- | -------- | -------------------------------------------------------------------------------------------------------------------- |
| API REST: GET, POST, PUT y DELETE | ✅    | [API](https://github.com/FIS2425/authorization-svc/blob/main/openapi.md)                                             |
| Autenticación                     | ✅    | [Código fuente](https://github.com/FIS2425/authorization-svc/tree/main/src)                      |
| Frontend                          | ✅    | [Frontend](https://github.com/FIS2425/frontend/tree/main)                                                                                                               |
| Desplegado y accesible            | ✅    | A través de nuestra [custom API-Gateway](https://cloudmedix-api.duckdns.org) y Frontend                                    |
| Versionado                        | ✅    | [API YAML](https://github.com/FIS2425/authorization-svc/blob/main/openapi.yaml)                                         |
| Documentación de la API           | ✅    | [API](https://github.com/FIS2425/authorization-svc/blob/main/openapi.md)                                             |
| MongoDB                           | ✅    | [Conexión](https://github.com/FIS2425/authorization-svc/blob/main/src/config/index.js)                                 |
| Validación de los datos           | ✅    | [Validación con mongoose](https://github.com/FIS2425/authorization-svc/blob/main/src/schemas/User.js) [Validación con zod](https://github.com/FIS2425/authorization-svc/blob/main/src/validators/userValidator.js)                           |
| GitFlow                           | ✅    | [GitHub](https://github.com/FIS2425/authorization-svc/tree/main)                                                                 |
| Github Actions                    | ✅    | [Actions](https://github.com/FIS2425/authorization-svc/actions/workflows/test.yml)                                     |
| Docker                            | ✅    | [Auth](https://hub.docker.com/r/cloudmedix/authorization) [Logger](https://hub.docker.com/r/cloudmedix/logger)                                     |
| Pruebas de componente             | ✅    | [Pruebas](https://github.com/FIS2425/authorization-svc/blob/main/tests/unit/controllers/userController.test.js) |
| Pruebas de integración con la BBDD | ✅    | [Pruebas](https://github.com/FIS2425/authorization-svc/blob/main/tests/integration/controllers/userController.test.js) 

### Microservicio Avanzado

| Característica                              | Cumplido | Evidencia                                                                                                   |
|---------------------------------------------|----------|-------------------------------------------------------------------------------------------------------------|
| Frontend con rutas y navegación             | ✅        |    [Frontend](https://github.com/FIS2425/frontend/tree/main)                                                                                                          |
| Pruebas en interfaz de usuario              |          |                                                                                                             |
| Materialized view para otros microservicios |          |                                                                                                             |
| Cachés u optimización de acceso a datos     | ✅        |     [Almacenar tokens en Redis](https://github.com/FIS2425/authorization-svc/blob/main/src/utils/generateTokens.js)                                                                                                        |
| Consumo de API externa                      |          |                                                                                                             |
| Autenticación JWT                           | ✅        |     [Generar JWT](https://github.com/FIS2425/authorization-svc/blob/main/src/utils/generateTokens.js)                                                                                                        |
| Circuit breaker                             |          |                                                                                                             |
| Serverless adicional                        |          |                                                                                                             |
| Gestión de capacidad (throttling, toggles)  |          |                                                                                                             |
| Two-factor authentication (2FA)             | ✅        |     [2FA](https://github.com/FIS2425/authorization-svc/blob/main/src/controllers/userController.js) (funciones `enable2FA` y `verify2FA`)                                                                                                        |
| Recolección de logs con Kafka               | ✅        |      [Kafka](https://github.com/FIS2425/logger-svc/blob/main/src/config/index.js)                                                                                                       |
| Almacenamiento de logs en AWS S3            | ✅        |      [AWS S3](https://github.com/FIS2425/logger-svc/blob/main/src/utils/uploadLogs.js)                                                                                                       |

### Aplicación Básica

| Criterio                                     | Cumplido | Evidencia |
|---------------------------------------------|----------|-----------|
| Integración completa entre microservicios   | ✅      |    [Microservicios](https://github.com/FIS2425)       |

### Aplicación Avanzada

| Criterio                                     | Cumplido | Evidencia |
|---------------------------------------------|----------|-----------|
| Frontend común que integre los frontends de microservicios | ✅      |      [Frontend](https://github.com/FIS2425/frontend)     |
| Pruebas de integración entre microservicios en CI/CD |       |           |
| Uso de un API Gateway avanzado              | ✅      |     [API Gateway](https://github.com/FIS2425/api-gateway)      |
| Sistema de comunicación asíncrona           | ✅      |     E.j [Logger](https://github.com/FIS2425/logger-svc)      |
| Mecanismo de deshacer transacciones distribuidas | ✅     |     E.j [Creacion de staff con usuario](https://github.com/FIS2425/staff-svc/blob/77b3671996d7593d9038ae06bb3cae17e52e078c/src/controllers/doctorController.js#L76-L117)        |

### Hasta 5 puntos
| Criterio                                             | Cumplido | Evidencia |
| ---------------------------------------------------- | -------- | --------- |
| Microservicio básico                                 | ✅    |  [Microservicio básico](https://github.com/FIS2425/authorization-svc/wiki/Auth-Service-Wiki#microservicio-básico)         |
| CA de la aplicación                                  | ✅    | [Customer Agreement](https://github.com/FIS2425/docs/tree/main/agreement)      |
| Doc de Resumen del microservicio                     | ✅    | [Wiki](https://github.com/FIS2425/authorization-svc/wiki)         |
| Vídeo del microservicio o app funcionando            | ✅        | Explicacion técnica y demo de [Auth](https://uses0-my.sharepoint.com/:v:/g/personal/antrodrui2_alum_us_es/ERLMCmjgdONItK2zfPEoof4BPgi-l7pMTY9M4SkMu2cItQ) y [Logger](https://uses0-my.sharepoint.com/:v:/g/personal/antrodrui2_alum_us_es/Ebcsqz50q6VIhUktQ0bZeFYB0SaMSxe24ACiiZmcpQzx5g?). [Demo grupal](https://www.youtube.com/watch?v=Ns71X0MOA94)|
| Presentación                                         | ✅         | [Presentacion](https://www.canva.com/design/DAGbb5Fw5jU/TlBWQMOB_KBxOjySXxj6xQ/edit?utm_content=DAGbb5Fw5jU&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton) |

### Hasta 7 puntos
| Criterio                                                               | Cumplido | Evidencia |
| ---------------------------------------------------------------------- | -------- | --------- |
| Aplicación básica                                                      | ✅    |   [Aplicación básica](https://github.com/FIS2425/authorization-svc/wiki/Auth-Service-Wiki#aplicación-básica)        |
| 3 características del microservicio avanzado                           | ✅    |   [Microservicio avanzado](https://github.com/FIS2425/authorization-svc/wiki/Auth-Service-Wiki#microservicio-avanzado)        | 

### Hasta 9 puntos
| Criterio                                                    | Cumplido | Evidencia                                                                                                            |
|-------------------------------------------------------------|----------|----------------------------------------------------------------------------------------------------------------------|
| 20 pruebas implementadas (escenarios positivos y negativos) | ✅        |    [Tests](https://github.com/FIS2425/authorization-svc/tree/main/tests)                                                                                                                  |
| API-REST con OpenAPI                                        | ✅        |    [API YAML](https://github.com/FIS2425/authorization-svc/blob/main/openapi.yaml)                                                                                                                  |
| 5 características del microservicio avanzado                | ✅        |    [Microservicio avanzado](https://github.com/FIS2425/authorization-svc/wiki/Auth-Service-Wiki#microservicio-avanzado)                                                                                                                  |
| 3 características de la aplicación avanzada                 | ✅        |    [Aplicación avanzada](https://github.com/FIS2425/authorization-svc/wiki/Auth-Service-Wiki#aplicacion-avanzada)                                                                                                                    |

### Hasta 10 puntos
| Criterio                 | Cumplido | Evidencia |
| ------------------------ | -------- | --------- |
| Feature toggles          | ✅      | E.j [Creación de Staff](https://github.com/FIS2425/staff-svc/blob/77b3671996d7593d9038ae06bb3cae17e52e078c/src/controllers/doctorController.js#L54-L75) |
| 6 Microservicio avanzado | ✅    | [Microservicio avanzado](https://github.com/FIS2425/authorization-svc/wiki/Auth-Service-Wiki#microservicio-avanzado)          |
| 4 Aplicación avanzada    | ✅        |    [Aplicación avanzada](https://github.com/FIS2425/authorization-svc/wiki/Auth-Service-Wiki#aplicacion-avanzada)

### Extra

| Criterio                 | Cumplido | Evidencia |
| ------------------------ | -------- | --------- |
| Extra: Permission Toggle | ✅      | Toggle de permisos mediante [configuracion](https://github.com/FIS2425/authorization-svc/blob/8584afbb06d1f21a4b0599037f4c114fb5a6141c/populators/Role.js#L18-L89) |

### Clockify (Grupal)

[Enlace al report](https://github.com/FIS2425/docs/blob/main/report.pdf)