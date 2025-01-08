# **Equipo 4: Carlos Baquero Villena y Aitor Rodríguez Dueñas**

**Leyenda de Equipos**:

- Equipo 1: Antonio Rodríguez Ruiz y Álvaro González Frías
- Equipo 2: María García Cáceres y Manuel Sánchez Jiménez
- Equipo 3: Álvaro Bernal Caunedo y Adrián Romero Flores
- Equipo 4: Carlos Baquero Villena y Aitor Rodríguez Dueñas
- Equipo 5: Daniel Arriaza Arriaza y Rafael González Castillero

## **Nivel de Acabado**
|         Tipo              | Nivel |
|-------------------------------|----------|
| Microservicio (Pareja [Staff & Alert]) |    Avanzado - 10|
| Aplicación Completa | Avanzado - 10   |
---
## **Descripción del Microservicio de Staff 👨‍⚕️**
El microservicio de Staff se encarga de la creación y gestión de los doctores de las clínicas.

### **Descripción de la API de Staff**
Documentación de la [API de Staff](https://github.com/FIS2425/staff-svc/blob/main/openapi.yaml).
### **Endpoints - Staff**

| Método | Path                                             | Descripción                                           |
|--------|--------------------------------------------------|-------------------------------------------------------|
| POST   | `/staff/register`                                | Registrar un nuevo doctor                            |
| GET    | `/staff/{doctorId}`                              | Obtener un doctor por ID                             |
| PUT    | `/staff/{doctorId}`                              | Actualizar la especialidad de un doctor              |
| DELETE | `/staff/{doctorId}`                              | Eliminar un doctor                                   |
| GET    | `/staff/clinic/{clinicId}/speciality/{speciality}`| Obtener doctores por especialidad en una clínica     |
| GET    | `/staff/me`                                      | Obtener el doctor autenticado                       |

## **Descripción del Microservicio de Alert❗**
El microservicio de Alert se encarga del envío de correos de la clínica.

### **Descripción de la API**
Documentación de la [API de Alert](https://github.com/FIS2425/alert-svc/blob/main/openapi.yaml).

### **Endpoints - Alert**

| Método | Path                        | Descripción                              |
|--------|-----------------------------|------------------------------------------|
| POST   | `/alert/alert-appointment`  | Enviar alerta de una cita médica         |
---
## **Justificación**
### Microservicio Básico
|          Criterio                                                    | Cumplido |        Evidencia       |
|----------------------------------------------------------------------|----------|------------------------|
| API REST implementando métodos GET, POST, PUT y DELETE               |    ✔️   | [API](https://github.com/FIS2425/staff-svc/blob/main/openapi.yaml)|
| Mecanismo de autenticación                                           |    ✔️   | [Middleware de Auth](https://github.com/FIS2425/staff-svc/blob/main/src/middleware/verifyAuth.js)|
| Frontend que permita operaciones de la API                           |    ✔️   | [Frontend](https://github.com/FIS2425/frontend)|
| Despliegue accesible desde la nube                                   |    ✔️   | [Frontend](https://github.com/FIS2425/frontend) y [API-gateway](https://github.com/FIS2425/api-gateway)|
| API accesible en una dirección bien versionada                       |    ✔️   | [OPENAPI.YAML](https://github.com/FIS2425/staff-svc/blob/main/openapi.yaml) y [SWAGGER](https://cloudmedix-api.duckdns.org/docs)|
| Documentación completa de operaciones, peticiones y respuestas       |    ✔️   | [OPENAPI.YAML](https://github.com/FIS2425/staff-svc/blob/main/openapi.yaml) |
| Persistencia con MongoDB u otra base de datos no SQL                 |    ✔️   | [MONGO](https://github.com/FIS2425/staff-svc/blob/main/src/config/index.js)           |
| Validación de datos antes de almacenarlos (e.g., Mongoose)           |    ✔️   | [Schema validado](https://github.com/FIS2425/staff-svc/blob/main/src/schemas/Doctor.js) y validado con [JOI](https://github.com/FIS2425/staff-svc/blob/main/src/utils/validation.js)|
| Código fuente gestionado con GitHub y uso de integración continua    |    ✔️   | [Repo en Github](https://github.com/FIS2425/staff-svc) y [Actions(CI)](https://github.com/FIS2425/staff-svc/actions)          |
| Imagen Docker definida                                               |    ✔️   | [Imagen de Docker Staff](https://hub.docker.com/r/cloudmedix/staff) y [Imagen Docker Alert](https://hub.docker.com/r/cloudmedix/alert)|
| Pruebas de componente con Jest o similar                             |    ✔️   | [Tests de controlador](https://github.com/FIS2425/staff-svc/blob/main/tests/unit/controllers/staff.test.js) y [test de schemas](https://github.com/FIS2425/staff-svc/blob/main/tests/unit/schemas/doctor.test.js)          |
| Pruebas de integración con la base de datos                          |    ✔️   | [Test de Integración](https://github.com/FIS2425/staff-svc/blob/main/tests/integration/db.test.js)           |

### Microservicio Avanzado
|          Criterio                                                    | Cumplido |        Evidencia       |
|----------------------------------------------------------------------|----------|------------------------|
| Frontend con rutas y navegación                                      |    ✔️   | [Frontend](https://github.com/FIS2425/frontend/blob/develop/src/App.jsx)|
| Pruebas en la interfaz de usuario                                    |       |            |
| Patrón materialized view para mantener estado                        |       |            |
| Cachés o mecanismos de optimización de acceso a datos                |      | |
| Consumo de API externa o almacenamiento en la nube                   |    ✔️   | [SendGrid](https://github.com/FIS2425/alert-svc/blob/8d00bf4040474ac19e1e31e69b208a4aff37056c/src/controllers/alertController.js#L2)           |
| Mecanismo de autenticación basado en JWT o equivalente               |    ✔️ |  [Middleware de Auth](https://github.com/FIS2425/staff-svc/blob/main/src/middleware/verifyAuth.js)|
| Implementación del patrón "circuit breaker"                          |    ✔️   | [Opossum](https://github.com/FIS2425/alert-svc/blob/8d00bf4040474ac19e1e31e69b208a4aff37056c/src/controllers/alertController.js#L3C1-L3C38)           |
| Microservicio adicional con arquitectura serverless                  |    ✔️   | [Alert con Knative](https://github.com/FIS2425/alert-svc/blob/main/kubernetes/alert-svc-service.yaml)           |
| Gestión de capacidad como throttling o feature toggles               |   ✔️   |  [Feature Toggle](https://github.com/FIS2425/staff-svc/blob/cb2fc8304a642b64f169e449c50169b5dfce087e/src/controllers/doctorController.js#L8C1-L67C6)          |
| Otras extensiones acordadas con el profesor                          |       |            |

### App Básica
|          Criterio                                                    | Cumplido |        Evidencia       |
|----------------------------------------------------------------------|----------|------------------------|
| Interacción completa entre los microservicios                       |    ✔️   | [Microservicios](https://github.com/FIS2425)           |

### App Avanzada
|          Criterio                                                    | Cumplido |        Evidencia       |
|----------------------------------------------------------------------|----------|------------------------|
| Frontend común que integre los microservicios                       |    ✔️   | [Frontend](https://github.com/FIS2425/frontend)           |
| Pruebas de integración automatizadas con otros microservicios       |       |           |
| Uso de API Gateway con funcionalidad avanzada                       |    ✔️   | [Api-Gateway](https://github.com/FIS2425/api-gateway)           |
| Comunicación asíncrona con sistema de cola de mensajes              |    ✔️   | [Logger](https://github.com/FIS2425/logger-svc)           |
| Mecanismo para deshacer transacciones distribuidas                  |    ✔️   | [Staff+Auth](https://github.com/FIS2425/staff-svc/blob/77b3671996d7593d9038ae06bb3cae17e52e078c/src/controllers/doctorController.js#L76-L117)           |

### Hasta 5 ptos
|          Criterio                                                    | Cumplido |        Evidencia       |
|----------------------------------------------------------------------|----------|------------------------|
| Interacción completa entre los microservicios                       |    ✔️   | [Microservicios](https://github.com/FIS2425)           |
| CA de la aplicación con > 2 planes y con API externa                      |    ✔️   | [CA](https://github.com/FIS2425/docs/tree/main/agreement)|
| Doc de Resumen del microservicio                     |    ✔️   | [Esta wiki](https://github.com/FIS2425/docs/wiki/Equipo-4-%E2%80%90-Carlos-Baquero-y-Aitor-Rodr%C3%ADguez)           |
| Vídeo del microservicio o app funcionando                       |    ✔️   | Final de la wiki en [DEMO](https://github.com/FIS2425/docs/wiki/Equipo-4-%E2%80%90-Carlos-Baquero-y-Aitor-Rodr%C3%ADguez#demo)           |
| Presentación de 30 minutos por grupo                       |    ✔️   | Se realiza en clase [ppt](https://www.canva.com/design/DAGbb5Fw5jU/TlBWQMOB_KBxOjySXxj6xQ/edit).          |


### Hasta 7 ptos
|          Criterio                                                    | Cumplido |        Evidencia       |
|----------------------------------------------------------------------|----------|------------------------|
| App Básica                      |    ✔️   | Sección de arriba           |
| 3 microservicios avanzados                     |    ✔️   | Cumplimos [6](https://github.com/FIS2425/docs/wiki/Equipo-4-%E2%80%90-Carlos-Baquero-y-Aitor-Rodr%C3%ADguez/#microservicio-avanzado)         |


### Hasta 9 ptos
|          Criterio                                                    | Cumplido |        Evidencia       |
|----------------------------------------------------------------------|----------|------------------------|
| 20 pruebas implementadas                       |    ✔️   | [Testing de Staff](https://github.com/FIS2425/staff-svc/tree/main/tests) y [Testing de Alert](https://github.com/FIS2425/alert-svc/tree/main/tests/unit)           |
| API REST con OPENAPI                     |    ✔️   | [Staff](https://github.com/FIS2425/staff-svc/blob/main/openapi.yaml) y [Alert](https://github.com/FIS2425/alert-svc/blob/main/openapi.yaml)           |
| 5 microservicios avanzados                     |    ✔️   | Cumplimos [6](https://github.com/FIS2425/docs/wiki/Equipo-4-%E2%80%90-Carlos-Baquero-y-Aitor-Rodr%C3%ADguez/#microservicio-avanzado)          |
| 3 de app avanzada                     |    ✔️   | Cumplimos [4](https://github.com/FIS2425/docs/wiki/Equipo-4-%E2%80%90-Carlos-Baquero-y-Aitor-Rodr%C3%ADguez/#app-avanzada)           |


### Hasta 10 ptos
|          Criterio                                                    | Cumplido |        Evidencia       |
|----------------------------------------------------------------------|----------|------------------------|
| Feature Toggle                       |    ✔️   | [StaffController](https://github.com/FIS2425/staff-svc/blob/cb2fc8304a642b64f169e449c50169b5dfce087e/src/controllers/doctorController.js#L8C1-L67C6)           |
| 6 microservicios avanzados                       |    ✔️   | Cumplimos [6](https://github.com/FIS2425/docs/wiki/Equipo-4-%E2%80%90-Carlos-Baquero-y-Aitor-Rodr%C3%ADguez/#microservicio-avanzado)          |
| 4 app avanzada                       |    ✔️   | Cumplimos [4](https://github.com/FIS2425/docs/wiki/Equipo-4-%E2%80%90-Carlos-Baquero-y-Aitor-Rodr%C3%ADguez/#app-avanzada)|

---
## **Clockify Tracking**
  - **Carlos Baquero Villena:**
[clockify carlos](https://app.clockify.me/shared/677d6e13385de95e563f91bd) 
  - **Aitor Rodríguez Dueñas:**
[clockify aitor](https://app.clockify.me/shared/677d6dc7ebf9ce23b4dde56e)
---
## **DEMO**
- **Link:** [Insert a link to the video showing the microservice in action]

---
