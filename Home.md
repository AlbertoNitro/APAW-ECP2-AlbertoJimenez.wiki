# Entidad personal:
![](https://image.ibb.co/e3YxrG/ECP_driver_car.png)

# API Rest
![](https://image.ibb.co/b8h1Jw/api_architecture_simulation_analysis.png)

## METODOS API
### Crear un nuevo conductor `POST /drivers` 
> Se le debe pasar un id y un coche no nulo.

`POST /drivers BODY={id, Car}`

 Entrada | Respuesta | Respuestas fallidas
--|--|--
`id: int` Identificador del conductor | `CREATED (201)` | `BAD_REQUEST(400)`<br>`{"error"="DriverIDInvalidException"}`  <br>`{"error"="CarNullException"}`<br>`{"error"="DriverIDRepeatedExcepcion"}`<br>`{"error"="RequestInvalidException"}`

### Conseguir un conductor determinado `GET /drivers/{id}`  
`GET /drivers/55`

Parámetros | Respuesta | Respuestas fallidas
--|--|--
-- | `OK (200) {"id"=55,"reference"="null", "phone"="null", "Car"={"id": "22", "model": "Ford Focus", "registration": "AJGM"}}` | `BAD_REQUEST(400)`<br> `{"error"="DriverIDNotFoundException"}`<br>`{"error"="RequestInvalidException"}`

### Actualizar telefono de un conductor `PATH/drivers/{id}`  
`PATH/drivers/2 BODY={phone}` 

Parámetros | Respuesta | Respuestas fallidas
--|--|--
-- | `OK (200)` | `BAD_REQUEST(400)`<br> `{"error"="DriverIdNotFoundException"}`<br>`{"error"="PhoneInvalidException"}`<br>`{"error"="RequestInvalidException"}`
### Actualizar referencia de un conductor `PATH/drivers/{id}`  
`PATH/drivers/2 BODY={reference}` 

Parámetros | Respuesta | Respuestas fallidas
--|--|--
-- | `OK (200)` | `BAD_REQUEST(400)`<br> `{"error"="DriverIdNotFoundException"}`<br>`{"error"="RequestInvalidException"}`


### Lista de los votos de un tema `GET /themes/{id}/votes`  
Ejemplo: `GET /themes/2/votes`

Parámetros | Respuesta | Respuestas fallidas
--|--|--
-- | `OK (200) {{"id"=2,"name"="Informática"},[3,5,7]}}` | `BAD_REQUEST(400)`<br> `{"error"="ThemeIdNotFoundException"}`<br>`{"error"="RequestInvalidException"}`

### Vota un tema `POST /themes`  
Ejemplo: `POST /votes  {1:4}`

Entrada | Respuesta | Respuestas fallidas
--|--|--
`themeId: int` id del tema <br>`vote: int` voto | `CREATED (201)`|`BAD_REQUEST(400)`<br> `{"error"="ThemeIdNotFoundException"}`<br>` {"error"="VoteInvalidException"}`

### Lista de los votos `GET /votes`  

Parámetros| Respuesta 
--|--
-- | `OK (200) [{"themeName"="Informática","voteValue"=3},{"themeName"="Ocio","voteValue"=10}]`
