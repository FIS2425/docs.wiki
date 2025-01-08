# **Equipo 5: Daniel Arriaza Arriaza y Rafael González Castillero**

**Leyenda de Equipos**:

- Equipo 1: Antonio Rodríguez Ruiz y Álvaro González Frías
- Equipo 2: María García Cáceres y Manuel Sánchez Jiménez
- Equipo 3: Álvaro Bernal Caunedo y Adrián Romero Flores
- Equipo 4: Carlos Baquero Villena y Aitor Rodríguez Dueñas
- Equipo 5: Daniel Arriaza Arriaza y Rafael González Castillero

## **Nivel de acabado**

| Categoria | Nivel de Acabado |    1-10   |
| --------- | ---------------- | --------- |
| [Microservicio Clinical History](https://github.com/FIS2425/history-svc/tree/main) | Avanzado | 10 |
| Aplicación Completa | Avanzado | 10 |

## Descripción de la aplicación

**CloudMedix** es una aplicación de consultoría médica diseñada para gestionar de manera eficiente los procesos relacionados con una clínica o sistema de salud mediante una arquitectura basada en microservicios. Cada microservicio tiene una funcionalidad específica, como la autenticación de usuarios, gestión de pagos, notificaciones, historial clínico, turnos laborales, y citas médicas.

La aplicación permite a los usuarios realizar operaciones críticas como programar citas, gestionar datos de pacientes y personal, y procesar pagos, garantizando modularidad, escalabilidad y facilidad de mantenimiento. Además, incluye un sistema de registro de eventos para el monitoreo y auditoría de las operaciones realizadas.

## Descomposición en microservicios

Nuestro equipo ha sido el responsable de implementar los microservicios de **_clinical history_**.

| Nombre del Microservicio     | Puerto | Descripción                                                     | Pareja asociada                         |
|------------------------------|--------|-----------------------------------------------------------------|-----------------------------------------|
| Auth Service                | 3001   | Servicio de autenticación y gestión de sesiones.               | Antonio Rodríguez y Álvaro González     |
| Payment Service             | 3003   | Servicio de procesamiento de pagos.                            | María García y Manuel Sánchez           |
| Alert Service               | 3004   | Servicio de notificación y alertas.                            | Carlos Baquero y Aitor Rodríguez        |
| Clinical History Service    | 3005   | Servicio de gestión del historial clínico de pacientes.        | **Daniel Arriaza y Rafael González** [Enlace al microservicio](https://github.com/FIS2425/history-svc)        |
| Patient Service             | 3006   | Servicio de gestión de datos de pacientes.                     | María García y Manuel Sánchez           |
| Staff Service               | 3007   | Servicio de gestión de datos de personal.                      | Carlos Baquero y Aitor Rodríguez        |
| Clinic Service              | 3003   | Servicio de gestión de información de clínicas.                | María García y Manuel Sánchez           |
| Event Logger                | 3009   | Servicio de registro de eventos del sistema.                   | Antonio Rodríguez y Álvaro González     |
| Work Shift Service          | 3011   | Servicio de gestión de turnos laborales del personal.          | Álvaro Bernal y Adrián Romero           |
| Appointment Service         | 3012   | Servicio de programación de citas médicas.                     | Álvaro Bernal y Adrián Romero           |

![image](https://github.com/user-attachments/assets/868fcdd7-5a30-4475-9fde-0e275f1987e9)

## Customer Agreement

El Customer Agreement de la aplicación CloudMedix se encuentra disponible en nuestro repositorio de documentación: [Enlace al Customer Agreement](https://github.com/FIS2425/docs/wiki)

## **Descripción del API Rest**
**Descripción general**
El **API REST de Clinical History Service** está diseñado para gestionar el historial de cada paciente. Este microservicio está preparado para que un paciente pueda ver su historial, y que un administrador de la clínica o un doctor puedan acceder y modificar dicho historial. El historial clínico contiene la información médica relevante de cada paciente, como las condiciones médicas, alergias,los tratamientos que debe seguir y archivos (analíticas e imágenes médicas). Asimismo, es posible generar un resumen en formato PDF de su historial, con información identificativa del paciente y el historial de citas médicas, además de la información de su historial clínico.

## **Endpoints principales**

Documentación generada: [openapi.md](https://github.com/FIS2425/history-svc/blob/main/openapi.md)

## **Microservicio básico**

**Criterio**|**Cumplido**|**Evidencia**|
| --- | --- | --- |
|API REST: GET, POST, PUT y DELETE|[ ✅ ]|[API](https://github.com/FIS2425/history-svc/blob/main/openapi.md)|
|Autenticación|[ ✅ ]|Middlewares: [Verify Token](https://github.com/FIS2425/history-svc/blob/main/src/middleware/verifyToken.js) & [Verify Auth](https://github.com/FIS2425/history-svc/blob/main/src/middleware/verifyAuth.js)|
|Frontend|[ ✅ ]| [Frontend](https://github.com/FIS2425/frontend/tree/main) |
|Desplegado y accesible|[ ✅ ] |[API Gateway](https://cloudmedix-api.duckdns.org/docs#/Clinical%20Histories) & [Frontend](https://cloudmedix.netlify.app/) |
|Versionado|[ ✅ ]|[API doc](https://github.com/FIS2425/history-svc/blob/develop/openapi.yaml)|
|Documentación de la API|[ ✅ ]|[Doc](https://github.com/FIS2425/history-svc/blob/develop/openapi.md)|
|MongoDB|[ ✅ ]|[Conexión](https://github.com/FIS2425/history-svc/blob/main/src/config/index.js)|
|Validación de los datos|[ ✅ ]|Ej: [Validación condiciones clínicas](https://github.com/FIS2425/history-svc/blob/main/src/models/CurrentCondition.js) |
|Github Actions|[ ✅ ]|[Actions](https://github.com/FIS2425/history-svc/actions)|
|Docker|[ ✅ ]|[Imagen Docker](https://github.com/FIS2425/history-svc/pkgs/container/history-svc)|
|Pruebas de componente|[ ✅ ]|[Pruebas](https://github.com/FIS2425/history-svc/tree/develop/tests/unit)|
|Pruebas de integración con la BDD|[ ✅ ]|[Pruebas](https://github.com/FIS2425/history-svc/blob/develop/tests/integration/db.test.js) & [Workflow](https://github.com/FIS2425/history-svc/blob/develop/.github/workflows/test.yml)|

### **Microservicio Avanzado**

**Característica**|**Cumplido**|**Evidencia**|
| :-: | :-: | :-: |
|Frontend con rutas y navegación|[ ✅ ]| [Frontend](https://github.com/FIS2425/frontend/tree/main) |
|Pruebas en interfaz de usuario| | |
|Materialized view para otros microservicios| | |
|Cachés u optimización de acceso a datos|[ ✅ ]|[Caché de usuarios](https://github.com/FIS2425/history-svc/blob/develop/src/controllers/clinicalHistoryController.js#L452-L471)|
|Consumo de API externa|[ ✅ ]|[Azure Blob Storage](https://github.com/FIS2425/history-svc/blob/develop/src/controllers/fileController.js)|
|Autenticación JWT|[ ✅ ]|Middlewares: [Verify Token](https://github.com/FIS2425/history-svc/blob/main/src/middleware/verifyToken.js) & [Verify Auth](https://github.com/FIS2425/history-svc/blob/main/src/middleware/verifyAuth.js)|
|Circuit breaker|[ ✅ ]|[CircuitBreaker](https://github.com/FIS2425/history-svc/blob/develop/src/controllers/clinicalHistoryController.js#L405-481)|
|Serverless adicional|[ ]||
|Gestión de capacidad (throttling, toggles)|[ ]||
|* Uso y configuración de Azure Blob Storage & Multer (File Upload Management)| [ ✅ ]|[Azure Blob Storage](https://github.com/FIS2425/history-svc/blob/develop/src/controllers/fileController.js) & [Multer Middleware](https://github.com/FIS2425/history-svc/blob/develop/src/middleware/uploadMiddleware.js)
### **Aplicación Básica[](#aplicación-básica)**
[](#aplicación-básica)

|<a name="user-content-aplicación-básica"></a>**Criterio**|**Cumplido**|**Evidencia**|
| :-: | :-: | :-: |
|Integración completa entre microservicios|[ ✅ ]| [Microservicios](https://github.com/FIS2425) |

### **Aplicación Avanzada[](#aplicación-avanzada)**
[](#aplicación-avanzada)

|<a name="user-content-aplicación-avanzada"></a>**Característica**|**Cumplido**|**Evidencia**|
| :-: | :-: | :-: |
|Frontend común que integre los frontends de microservicios|[ ✅ ]|[Frontend](https://github.com/FIS2425/frontend/tree/main)|
|Pruebas de integración entre microservicios en CI/CD|[ ]||
|Uso de un API Gateway avanzado|[ ✅ ]| [API Gateway](https://github.com/FIS2425/api-gateway) |
|Sistema de comunicación asíncrona|[ ✅ ]| Ej: [Logger](https://github.com/FIS2425/logger-svc) |
|Mecanismo de deshacer transacciones distribuidas|[ ✅ ]| Ej: [Subir archivo](https://github.com/FIS2425/history-svc/blob/develop/src/controllers/fileController.js#L48-L121)|

### **Hasta 5 puntos**


|<a name="user-content-hasta-5-puntos"></a>**Criterio**|**Cumplido**|**Evidencia**|
| :-: | :-: | :-: |
|Microservicio mínimo|[ ✅ ]| [Microservicio básico](https://github.com/FIS2425/docs/wiki/Equipo-5:-Daniel-Arriaza-Arriaza-y-Rafael-Gonz%C3%A1lez-Castillero#microservicio-basico)|
|CA de la aplicación con > 2 planes y con API externa|[ ✅ ]| [Customer Agreement](https://github.com/FIS2425/docs/tree/main/agreement) |
|Doc de Resumen del microservicio|[ ✅ ]| [Wiki](https://github.com/FIS2425/docs/wiki/Equipo-5:-Daniel-Arriaza-Arriaza-y-Rafael-Gonz%C3%A1lez-Castillero#descripción-del-api-rest) |
|Vídeo del microservicio o app funcionando|[ ✅ ]| [Demo de Clinical History](https://github.com/FIS2425/docs/wiki/Equipo-5:-Daniel-Arriaza-Arriaza-y-Rafael-González-Castillero#enlace-al-vídeo)|
|Presentación de 30 minutos por grupo|[ ✅ ]| [Presentación](https://www.canva.com/design/DAGbb5Fw5jU/TlBWQMOB_KBxOjySXxj6xQ/edit?utm_content=DAGbb5Fw5jU&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton) |
### **Hasta 7 puntos[](#hasta-7-puntos)**
[](#hasta-7-puntos)

|<a name="user-content-hasta-7-puntos"></a>**Criterio**|**Cumplido**|**Evidencia**|
| :-: | :-: | :-: |
|Aplicación básica|[ ✅ ]| [Aplicación básica](https://github.com/FIS2425/docs/wiki/Equipo-5:-Daniel-Arriaza-Arriaza-y-Rafael-Gonz%C3%A1lez-Castillero#aplicacion-basica) |
|3 Microservicio avanzado|[ ✅ ]|[Microservicio avanzado](https://github.com/FIS2425/docs/wiki/Equipo-5:-Daniel-Arriaza-Arriaza-y-Rafael-Gonz%C3%A1lez-Castillero#microservicio-avanzado)|
### **Hasta 9 puntos[](#hasta-9-puntos)**
[](#hasta-9-puntos)

|<a name="user-content-hasta-9-puntos"></a>**Criterio**|**Cumplido**|**Evidencia**|
| :-: | :-: | :-: |
|20 pruebas implementadas (escenarios positivos y negativos)|[ ✅ ]|[Pruebas](https://github.com/FIS2425/history-svc/blob/main/tests)|
|API-REST con OpenAPI|[ ✅ ]|[Doc](https://github.com/FIS2425/history-svc/blob/main/openapi.yaml)|
|5 Microservicio avanzado|[ ✅ ]|[Microservicio avanzado](https://github.com/FIS2425/docs/wiki/Equipo-5:-Daniel-Arriaza-Arriaza-y-Rafael-Gonz%C3%A1lez-Castillero#microservicio-avanzado)|
|3 Aplicación avanzada|[ ✅ ]|[Aplicación avanzada](https://github.com/FIS2425/docs/wiki/Equipo-5:-Daniel-Arriaza-Arriaza-y-Rafael-Gonz%C3%A1lez-Castillero#aplicación-avanzada)|
### **Hasta 10 puntos[](#hasta-10-puntos)**
[](#hasta-10-puntos)

|<a name="user-content-hasta-10-puntos"></a>**Criterio**|**Cumplido**|**Evidencia**|
| :-: | :-: | :-: |
|Feature toggles|[ ✅ ]|Ej: [Creación de Staff](https://github.com/FIS2425/staff-svc/blob/77b3671996d7593d9038ae06bb3cae17e52e078c/src/controllers/doctorController.js#L54-L75)|
|6 Microservicio avanzado|[ ✅ ]|[Microservicio avanzado](https://github.com/FIS2425/docs/wiki/Equipo-5:-Daniel-Arriaza-Arriaza-y-Rafael-Gonz%C3%A1lez-Castillero#microservicio-avanzado)*|
|4 Aplicación avanzada|[ ✅ ]|[Aplicación avanzada](https://github.com/FIS2425/docs/wiki/Equipo-5:-Daniel-Arriaza-Arriaza-y-Rafael-Gonz%C3%A1lez-Castillero#aplicación-avanzada)|

## **Clockify**
[Clockify Rafael González Castillero](https://app.clockify.me/shared/677d7657060a2a4e14175b5f)

[Clockify Daniel Arriaza Arriaza](https://app.clockify.me/shared/677d72d6385de95e563fa2db)

## **Enlace al vídeo**
[Clinial History Demo](https://youtu.be/9lxvgC7kk58)