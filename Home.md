# Entidad personal:
![](https://image.ibb.co/e3YxrG/ECP_driver_car.png)

# API Rest
![](https://image.ibb.co/b8h1Jw/api_architecture_simulation_analysis.png)

## METODOS API
### Crear un nuevo conductor `POST /drivers` 
> Se le debe pasar un id y un coche no nulo.

`POST /drivers BODY={id, Car}`

Parámetros | Respuesta correcta :white_check_mark: | Respuestas fallidas  :x:
--|--|--
`id: int` Identificador del conductor | `CREATED (201)` | `BAD_REQUEST(400)`<br>`{"error"="DriverIDInvalidException"}`  <br>`{"error"="CarNullException"}`<br>`{"error"="DriverIdRepeatedExcepcion"}`<br>`{"error"="RequestInvalidException"}`

### Obtener un conductor determinado `GET /drivers/{id}`  
`GET /drivers/55`

Parámetros | Respuesta correcta :white_check_mark: | Respuestas fallidas  :x:
--|--|--
-- | `OK (200) {"id"=55,"reference"="null", "phone"="null", "Car"={"id": "22", "model": "Ford Focus", "registration": "AJGM"}}` | `BAD_REQUEST(400)`<br> `{"error"="DriverIdNotFoundException"}`<br>`{"error"="RequestInvalidException"}`

### Actualizar telefono de un conductor `PATH/drivers/{id}`  
`PATH/drivers/2 BODY={phone}` 

Parámetros | Respuesta correcta :white_check_mark: | Respuestas fallidas  :x:
--|--|--
`phone: long` Telefono del conductor | `OK (200)` | `BAD_REQUEST(400)`<br> `{"error"="DriverIdNotFoundException"}`<br>`{"error"="PhoneInvalidException"}`<br>`{"error"="RequestInvalidException"}`
### Actualizar referencia de un conductor `PATH/drivers/{id}`  
`PATH/drivers/2 BODY={reference}` 

Parámetros | Respuesta correcta :white_check_mark: | Respuestas fallidas  :x:
--|--|--
`reference: int` Referecnia del conductor | `OK (200)` | `BAD_REQUEST(400)`<br> `{"error"="DriverIdNotFoundException"}`<br>`{"error"="ReferenceInvalidException"}`<br>`{"error"="RequestInvalidException"}`

### Obtener lista de los conductores expertos `GET /drivers/experts`  
`GET /drivers/experts`

Parámetros | Respuesta correcta :white_check_mark: | Respuestas fallidas  :x:
--|--|--
-- | `OK (200) {[{"id"=55,"reference"="null", "phone"="null", "Car"={"id": "22", "model": "Ford Focus", "registration": "AJGM"}}, {"id"=56,"reference"="FRRQ", "phone"="null", "Car"={"id": "8", "model": "Kia Picanto", "registration": "MDCA"}}, {"id"=24,"reference"="null", "phone"="665129745", "Car"={"id": "11", "model": "Ferrari F11", "registration": "TTRQ"}}]}` | `BAD_REQUEST(400)`<br>`{"error"="RequestInvalidException"}`

### Eliminar un coche `DELETE /cars/4`  
`DELETE /cars/4`

Parámetros | Respuesta correcta :white_check_mark: | Respuestas fallidas  :x:
--|--|--
-- | `OK (200)`|`BAD_REQUEST(400)`<br> `{"error"="CarIdNotFoundException"}`<br>`{"error"="RequestInvalidException"}`

### Eliminar un conductor`DELETE /cars/4`  
`DELETE /drivers/34`

Parámetros | Respuesta correcta :white_check_mark: | Respuestas fallidas  :x:
--|--|--
-- | `OK (200)`|`BAD_REQUEST(400)`<br> `{"error"="DriverIdNotFoundException"}`<br>`{"error"="RequestInvalidException"}`

