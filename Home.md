Este proyecto pretende ser un ejemplo de arquitectura de un API-Rest simulado para comprender las capas que intervienen y la organización de los diferentes tipos de test, con integración continua y control de la calidad del código. La api rest gestionara conductores y sus coches.

# Fases del Ejercicio
**Fase 0: Preparación del proyecto**

    Creación del proyecto base. Nombre del proyecto: APAW-ECP2-***, siendo *** el nombre y apellido del alumno
    Se subirá a GitHub y se conectara con Travis-CI para la integración continua y con Sonarcloud para el análisis del código

**Fase 1 (+3): Definición del API Rest e implementación del dispatcher con los DTOs**

    Definición de los recursos en la wiki. Se detallarán las peticiones con los valores enviado y devueltos, los estados devueltos con sus códigos y las posibles excepciones provocadas
    Copia del paquete http para la simulación de http, se puede localizar en este mismo repositorio
    Programación de los Test de Funcionalidad
    Programación del Dispatcher. Dependiendo de los recursos, devolverá valores fijos para pasar los test

**Fase 2 (+3): Desarrollo de los paquetes resources & resources.exception**

    Implementación de los paquetes de los recursos y las excepciones.
    Se realizará el control de datos de las diferentes peticiones con las excepciones necesarias para aquellos casos de error
    Se conectará el Dispatcher con los diferentes métodos de las clases de recursos. Los recursos devolverán valores fijos para superar los test

**Fase 3 (+4): Desarrollo de los paquetes controllers, entities & daos**

    Implementación de las entidades con algún test unitario
    Implementación de los daos. Se podrán copiar de este mismo repositorio
    Ampliación de los DTOs para que se construyan a partir de entidades con sus test unitarios
    Programación de los controladores con sus test de integración
    Conectar el paquete de recursos con el paquete de controladores y superar los test de funcionalidad

Repetir las Fases 1 a Fase 3, hasta que haya un mínimo de seis peticiones diferentes


# Entidad personal:
![](https://image.ibb.co/e3YxrG/ECP_driver_car.png)

# Arquitectura API Rest
![](https://image.ibb.co/b8h1Jw/api_architecture_simulation_analysis.png)

# Metodos API Rest
## * Crear un nuevo conductor `POST /drivers` 

`POST /drivers BODY={id, phone}`

Parámetros | Respuesta correcta :white_check_mark: | Respuestas fallidas  :x:
--|--|--
`id: int` Identificador del conductor <br>`phone: long` Telefono del conductor | `CREATED (201)` | `BAD_REQUEST(400)`<br>`{"error":"DriverIdInvalidException"}`<br>`{"error":"DriverPhoneInvalidException"}` <br>`{"error":"FieldNullOrEmptyException"}`<br>`{"error":"RequestInvalidException"}`

## * Obtener un conductor determinado `GET /drivers/{id}`  
`GET /drivers/55`

Parámetros | Respuesta correcta :white_check_mark: | Respuestas fallidas  :x:
--|--|--
-- | `OK (200) {"id":"55","phone": "665129266","reference":"null","level":"BEGINNER", "Car"="null"}` | `BAD_REQUEST(400)`<br> `{"error":"DriverIdNotFoundException"}`<br>`{"error":"RequestInvalidException"}`

## * Actualizar telefono de un conductor `PATH/drivers/{id}`  
`PATH/drivers/2 BODY={phone}` 

Parámetros | Respuesta correcta :white_check_mark: | Respuestas fallidas  :x:
--|--|--
`phone: long` Telefono del conductor | `OK (200)` | `BAD_REQUEST(400)`<br> `{"error":"DriverIdNotFoundException"}`<br>`{"error":"DriverIdInvalidException"}`<br>`{"error":"DriverPhoneInvalidException"}`<br>`{"error":"RequestInvalidException"}`
## * Obtener un coche determinado `GET /cars/{id}`  
`GET /cars/55`

Parámetros | Respuesta correcta :white_check_mark: | Respuestas fallidas  :x:
--|--|--
-- | `OK (200) {"id":"55","model":"Renault Megane", "registration":"1184CPL"}` | `BAD_REQUEST(400)`<br> `{"error":"CarIdNotFoundException"}`<br>`{"error":"RequestInvalidException"}`

## * Crear un nuevo coche `POST /cars` 

`POST /cars BODY={id, model, registration}`

Parámetros | Respuesta correcta :white_check_mark: | Respuestas fallidas  :x:
--|--|--
`id: int` Identificador del vehiculo| `CREATED (201)` | `BAD_REQUEST(400)`<br>`{"error":"CarIdInvalidException"}`  <br>`{"error":"FieldNullOrEmptyException"}`<br>`{"error":"RequestInvalidException"}`


## * Eliminar un conductor `DELETE /drivers/4`  
`DELETE /drivers/34`

Parámetros | Respuesta correcta :white_check_mark: | Respuestas fallidas  :x:
--|--|--
-- | `OK (204)`|`BAD_REQUEST(400)`<br> `{"error":"DriverIdNotFoundException"}`<br>`{"error":"RequestInvalidException"}`

