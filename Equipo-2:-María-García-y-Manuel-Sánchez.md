# **Equipo 2: María García Cáceres y Manuel Sánchez Jiménez**

**Leyenda de Equipos**:

- Equipo 1: Antonio Rodríguez Ruiz y Álvaro González Frías
- Equipo 2: María García Cáceres y Manuel Sánchez Jiménez
- Equipo 3: Álvaro Bernal Caunedo y Adrián Romero Flores
- Equipo 4: Carlos Baquero Villena y Aitor Rodríguez Dueñas
- Equipo 5: Daniel Arriaza Arriaza y Rafael González Castillero

## **Nivel de acabado**
| Categoría                          | Nivel de Acabado | 1-10 |
|------------------------------------|------------------|------|
| Microservicios Individuales (Patient + Payment)|    Avanzado     |  10 |
| Aplicación Completa                |        Avanzado          |   10   |


## **Descripción del API Rest**
**Descripción general**

El **API REST de Payment Service** está diseñado para gestionar pagos, planes y crear clínicas. 
La información relativa a este microservicio se encuentra disponible en [Documentacion](https://github.com/FIS2425/payment-svc/blob/develop/openapi.yaml).

El **API REST de Patient Service** está diseñado para gestionar pacientes. 
La información relativa a este microservicio se encuentra disponible en [Documentacion](https://github.com/FIS2425/patient-svc/blob/develop/openapi.yaml).


## **Endpoints principales**

| Method | Path                         | Description                              |
|--------|------------------------------|------------------------------------------|
| DELETE | /deleteClinic/{id}           | Delete a clinic by ID                    |
| GET    | /clinics                     | Retrieve all clinics                     |
| GET    | /clinics/{id}                | Get a clinic by ID                       |
| POST   | /clinics                     | Register a new clinic                    |
| PUT    | /clinics/{id}                | Update a clinic by ID                    |
| GET    | /patients/                   | Retrieve all patients                    |
| POST   | /patients/                   | Register a new patient                   |
| DELETE | /patients/{id}               | Delete a patient by ID                   |
| GET    | /patients/{id}               | Get patient by ID                        |
| PUT    | /patients/{id}               | Update a patient by ID                   |
| GET    | /payments                    | Retrieve all payments                    |
| POST   | /payments                    | Process a payment                        |
| GET    | /payments/{id}               | Get a payment by ID                      |
| GET    | /payments/clinic/id          | Retrieve all payments by clinic ID       |
| GET    | /plans                       | Retrieve all plans                       |
| GET    | /plans/{id}                  | Retrieve a plan by ID                    |


## **Requisitos del microservicio**

**Criterio**|**Cumplido**|**Evidencia**|
| --- | --- | --- |
|API REST: GET, POST, PUT y DELETE|[✅]|[API](https://github.com/FIS2425/payment-svc/blob/develop/openapi.md)|
|Autenticación|[✅]|[Middleware](https://github.com/FIS2425/authorization-svc/tree/main/src)|
|Frontend|[✅]|[Frontend](https://github.com/FIS2425/frontend/tree/main)|
|Desplegado y accesible|[✅] |[Aplicacion](https://cloudmedix.netlify.app/)|
|Versionado|[✅]|[API YAML](https://github.com/FIS2425/payment-svc/blob/develop/openapi.yaml)|
|Documentación de la API|[✅]|[API](https://github.com/FIS2425/payment-svc/blob/develop/openapi.md)|
|MongoDB|[✅]|[Conexión](https://github.com/FIS2425/payment-svc/blob/develop/src/config/index.js)|
|Validación de los datos|[✅]|[Validación](https://github.com/FIS2425/payment-svc/blob/develop/src/schemas/Clinic.js)|
|GitFlow|[✅]|[Github](https://github.com/FIS2425/payment-svc/tree/develop)|
|Github Actions|[✅]|[Actions](https://github.com/FIS2425/payment-svc/actions)|
|Docker|[✅]|[Imagen](https://hub.docker.com/r/cloudmedix/payment)|
|Pruebas de componente|[✅]|[Pruebas](https://github.com/FIS2425/paymentsvc/blob/develop/tests/integration/controllers/clinicController.test.js)|
|Pruebas de integración con la BDD|[ ✅ ]|[Pruebas](https://github.com/FIS2425/patient-svc/blob/develop/tests/unit/controllers/patientController.test.js)|

### **Microservicio Avanzado**

**Característica**|**Cumplido**|**Evidencia**|
| :-: | :-: | :-: |
|Frontend con rutas y navegación|[✅]|Ver imagen al final de la página|
|Pruebas en interfaz de usuario|[✅]|[ Prueba](https://github.com/FIS2425/frontend/blob/feature/add-UI-tests/src/__tests__/patientTest.test.js)||
|Materialized view para otros microservicios|[ ]||
|Cachés u optimización de acceso a datos|[ ]|[]()|
|Consumo de API externa|[✅]|[Stripe](https://github.com/FIS2425/payment-svc/blob/develop/src/controllers/paymentController.js)|
|Autenticación JWT|[✅]|[Middleware](https://github.com/FIS2425/patient-svc/blob/develop/src/middleware/verifyAuth.js)|
|Circuit breaker|[✅]|[CircuitBreaker](https://github.com/FIS2425/patient-svc/blob/develop/src/controllers/patientController.js)|
|Serverless adicional|[ ]||
|Gestión de capacidad (throttling, toggles)|[ ]||


### **Aplicación Básica**

|**Criterio**|**Cumplido**|**Evidencia**|
| :-: | :-: | :-: |
|Integración completa entre microservicios|[✅]|[Microservicios](https://github.com/FIS2425)|


### **Aplicación Avanzada**
|**Criterio**|**Cumplido**|**Evidencia**|
| :-: | :-: | :-: |
|Frontend común que integre los frontends de microservicios|[✅]|[Frontend](https://github.com/FIS2425/frontend)|
|Pruebas de integración entre microservicios en CI/CD|[]||
|Uso de un API Gateway avanzado|[✅]|[Api gateway](https://github.com/FIS2425/api-gateway)|
|Sistema de comunicación asíncrona|[✅]|[Logger](https://github.com/FIS2425/logger-svc)|
|Mecanismo de deshacer transacciones distribuidas|[✅]| [Creacion de staff con usuario](https://github.com/FIS2425/staff-svc/blob/77b3671996d7593d9038ae06bb3cae17e52e078c/src/controllers/doctorController.js#L76-L117)|
|Customer Agreement documentado|[✅]|[Customer Agreement](https://github.com/FIS2425/docs/tree/main/agreement)|


### **Hasta 5 puntos**
|**Criterio**|**Cumplido**|**Evidencia**|
| :-: | :-: | :-: |
|Microservicio mínimo|[✅]|Mostrado previamente|
|CA de la aplicación con > 2 planes y con API externa|[✅]| [Enlace](https://github.com/FIS2425/docs/tree/main/agreement) |
|Doc de Resumen del microservicio|[✅]|Contenido de esta wiki|
|Vídeo del microservicio o app funcionando|[✅]|[Enlace al vídeo](https://www.youtube.com/watch?v=6V593DxvsIc)|
|Presentación de 30 minutos por grupo|[✅]|Realizada en clase|


### **Hasta 7 puntos**
|**Criterio**|**Cumplido**|**Evidencia**|
| :-: | :-: | :-: |
|Aplicación básica|[✅ ]|Mostrado previamente|
|3 Microservicio avanzado|[✅]|Mostrado previamente|


### **Hasta 9 puntos**
|**Criterio**|**Cumplido**|**Evidencia**|
| :-: | :-: | :-: |
|20 pruebas implementadas (escenarios positivos y negativos)|[✅]|[Pruebas](https://github.com/FIS2425/payment-svc/blob/develop/tests/integration/controllers/clinicController.test.js) y [pruebas](https://github.com/FIS2425/patient-svc/blob/develop/tests/unit/controllers/patientController.test.js)|
|API-REST con OpenAPI|[✅]|[Doc](https://github.com/FIS2425/patient-svc/blob/develop/openapi.yaml) y [doc](https://github.com/FIS2425/payment-svc/blob/develop/openapi.yaml) |
|5 Microservicio avanzado|[✅]|Mostrado previamente|
|3 Aplicación avanzada|[✅]|Mostrado previamente|

### **Hasta 10 puntos**
|**Criterio**|**Cumplido**|**Evidencia**|
| :-: | :-: | :-: |
|Feature toggles|[ ✅]| [Creación de Staff](https://github.com/FIS2425/staff-svc/blob/77b3671996d7593d9038ae06bb3cae17e52e078c/src/controllers/doctorController.js#L54-L75) |
|6 Microservicio avanzado|[✅]|Mostrado previamente|
|4 Aplicación avanzada|[✅]|Mostrado previamente|

## **Clockify**
[Report](https://github.com/FIS2425/docs/blob/main/report.pdf)
## **Enlace al vídeo**
https://youtu.be/6V593DxvsIc

## **Imagen**
![image](https://github.com/user-attachments/assets/fcb5620c-1ddf-4ea5-88da-2a371f1b9568)

