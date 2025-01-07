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

## **Descripción del API Rest**
**Descripción general**
El **API REST de Clinical History Service** está diseñado para gestionar el historial de cada paciente. Este microservicio está preparado para que un paciente pueda ver su historial, y que un administrador de la clínica o un doctor puedan acceder y modificar dicho historial. El historial clínico contiene la información médica relevante de cada paciente, como las condiciones médicas, alergias,los tratamientos que debe seguir y archivos (analíticas e imágenes médicas). Asimismo, es posible generar un resumen en formato PDF de su historial, con información identificativa del paciente y el historial de citas médicas, además de la información de su historial clínico.

## **Endpoints principales**

Documentación generada: [openapi.md](https://github.com/FIS2425/history-svc/blob/main/openapi.md)

## **Requisitos del microservicio**

**Criterio**|**Cumplido**|**Evidencia**|
| --- | --- | --- |
|API REST: GET, POST, PUT y DELETE|[ ✅ ]|[API]([openapi.md](https://github.com/FIS2425/history-svc/blob/main/openapi.md))|
|Autenticación|[ ✅ ]|Middlewares: [Verify Token](https://github.com/FIS2425/history-svc/blob/main/src/middleware/verifyToken.js) & [Verify Auth](https://github.com/FIS2425/history-svc/blob/main/src/middleware/verifyAuth.js)|
|Frontend|[ ✅ ]|Captura de una vista|
|Desplegado y accesible|[ ✅ ] |(meter url)|
|Versionado|[ ✅ ]|[API doc](meter url)|
|Documentación de la API|[ ✅ ]|[Doc](meter url)|
|MongoDB|[ ✅ ]|[Conexión](meter url)|
|Validación de los datos|[ ✅ ]|[Validación](meter url)|
|GitFlow|[ ✅ ]|[Github](meter url)|
|Github Actions|[ ✅ ]|[Actions](meter url)|
|Docker|[ ✅ ]|[Imagen](meter url)|
|Pruebas de componente|[ ✅ ]|[Pruebas](meter url)|
|Pruebas de integración con la BDD|[ ✅ ]|[Pruebas](meter url)|

### **Microservicio Avanzado**

**Característica**|**Cumplido**|**Evidencia**|
| :-: | :-: | :-: |
|Frontend con rutas y navegación|[ ✅ ]|Captura de una vista|
|Pruebas en interfaz de usuario|[ ]||
|Materialized view para otros microservicios|[ ]|[]|
|Cachés u optimización de acceso a datos|[ ✅ ]|[]()|
|Consumo de API externa|[ ✅ ]|[Azure](meter url)|
|Autenticación JWT|[ ✅ ]|[Middleware](meter url)|
|Circuit breaker|[ ✅ ]|[CircuitBreaker](meter url)|
|Serverless adicional|[ ]||
|Gestión de capacidad (throttling, toggles)|[ ]||
### **Aplicación Básica[](#aplicación-básica)**
[](#aplicación-básica)

|<a name="user-content-aplicación-básica"></a>**Criterio**|**Cumplido**|**Evidencia**|
| :-: | :-: | :-: |
|Integración completa entre microservicios|[ ✅ ]||

### **Aplicación Avanzada[](#aplicación-avanzada)**
[](#aplicación-avanzada)

|<a name="user-content-aplicación-avanzada"></a>**Característica**|**Cumplido**|**Evidencia**|
| :-: | :-: | :-: |
|Frontend común que integre los frontends de microservicios|[ ✅ ]||
|Pruebas de integración entre microservicios en CI/CD|[ ]||
|Uso de un API Gateway avanzado|[ ✅ ]||
|Sistema de comunicación asíncrona|[ ✅ ]||
|Mecanismo de deshacer transacciones distribuidas|[ ✅ ]||

### **Hasta 5 puntos**


|<a name="user-content-hasta-5-puntos"></a>**Criterio**|**Cumplido**|**Evidencia**|
| :-: | :-: | :-: |
|Microservicio mínimo|[ ✅ ]|Mostrado previamente|
|CA de la aplicación con > 2 planes y con API externa|[ ✅ ]|Enlace|
|Doc de Resumen del microservicio|[ ✅ ]|Contenido en la wiki|
|Vídeo del microservicio o app funcionando|[ ✅ ]|Enlace al vídeo|
|Presentación de 30 minutos por grupo|[ ✅ ]|Enlace al pdf|
### **Hasta 7 puntos[](#hasta-7-puntos)**
[](#hasta-7-puntos)

|<a name="user-content-hasta-7-puntos"></a>**Criterio**|**Cumplido**|**Evidencia**|
| :-: | :-: | :-: |
|Aplicación básica|[ ✅ ]|Mostrado previamente|
|3 Microservicio avanzado|[ ✅ ]|Mostrado previamente|
### **Hasta 9 puntos[](#hasta-9-puntos)**
[](#hasta-9-puntos)

|<a name="user-content-hasta-9-puntos"></a>**Criterio**|**Cumplido**|**Evidencia**|
| :-: | :-: | :-: |
|20 pruebas implementadas (escenarios positivos y negativos)|[ ✅ ]|[Pruebas](https://github.com/FIS2425/appointment-svc/blob/main/tests/unit/controllers/appointmentController.test.js)|
|API-REST con OpenAPI|[ ✅ ]|[Doc](https://github.com/FIS2425/appointment-svc/blob/main/openapi.yaml)|
|5 Microservicio avanzado|[ ✅ ]|Mostrado previamente|
|3 Aplicación avanzada|[ ✅ ]|Mostrado previamente|
### **Hasta 10 puntos[](#hasta-10-puntos)**
[](#hasta-10-puntos)

|<a name="user-content-hasta-10-puntos"></a>**Criterio**|**Cumplido**|**Evidencia**|
| :-: | :-: | :-: |
|Feature toggles|[ ✅ ]||
|6 Microservicio avanzado|[ ✅ ]|Mostrado previamente|
|4 Aplicación avanzada|[ ✅ ]|Mostrado previamente|
## **Clockify**
[Informe Clockify Rafa](https://app.clockify.me/shared/677d7657060a2a4e14175b5f)

[Informe Clockify Dani](https://app.clockify.me/shared/677d72d6385de95e563fa2db)

## **Enlace al vídeo**
