
El servicio expone los siguientes métodos SOAP para interactuar con la información de los Pokémon. Cada operación espera una solicitud SOAP con el nombre del Pokémon y devuelve la información correspondiente en una respuesta SOAP.


El endpoint para acceder a los servicios es:

`http://{host}:{port}/ws/pokemon`

Consulta por curl:

 ```bash 
curl --header "content-type: text/xml" -d @request.xml http://localhost:8080/ws/pokemon
 ```
Métodos Disponibles

- ### **getPokemonAbilities**
   - Descripción: Obtiene las habilidades del Pokémon dado su nombre.
   - Request: `GetPokemonAbilitiesRequest`
   - Response: `GetPokemonAbilitiesResponse`

   **Request:**
   ```xml
   <soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:pok="http://bankaya.com/soap/pokemon/v1">
      <soapenv:Header/>
      <soapenv:Body>
         <pok:getPokemonAbilitiesRequest>
            <pok:pokemonName>pikachu</pok:pokemonName>
         </pok:getPokemonAbilitiesRequest>
      </soapenv:Body>
   </soapenv:Envelope>
   ```

- ### **getPokemonBaseExperience**
   - Descripción: Obtiene la experiencia base del Pokémon.
   - Request: `GetPokemonBaseExperienceRequest`
   - Response: `GetPokemonBaseExperienceResponse`

   **Request:**
   ```xml
   <soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:pok="http://bankaya.com/soap/pokemon/v1">
      <soapenv:Header/>
      <soapenv:Body>
         <pok:getPokemonBaseExperienceRequest>
            <pok:pokemonName>pikachu</pok:pokemonName>
         </pok:getPokemonBaseExperienceRequest>
      </soapenv:Body>
   </soapenv:Envelope>
   ```

- ### **getPokemonHeldItems**
   - Descripción: Obtiene los objetos que un Pokémon puede tener.
   - Request: `GetPokemonHeldItemsRequest`
   - Response: `GetPokemonHeldItemsResponse`

   **Request:**
   ```xml
   <soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:pok="http://bankaya.com/soap/pokemon/v1">
      <soapenv:Header/>
      <soapenv:Body>
         <pok:getPokemonHeldItemsRequest>
            <pok:pokemonName>pikachu</pok:pokemonName>
         </pok:getPokemonHeldItemsRequest>
      </soapenv:Body>
   </soapenv:Envelope>
   ```

- ### **getPokemonId**
   - Descripción: Obtiene el ID del Pokémon.
   - Request: `GetPokemonIdRequest`
   - Response: `GetPokemonIdResponse`

   **Request:**
   ```xml
   <soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:pok="http://bankaya.com/soap/pokemon/v1">
      <soapenv:Header/>
      <soapenv:Body>
         <pok:getPokemonIdRequest>
            <pok:pokemonName>pikachu</pok:pokemonName>
         </pok:getPokemonIdRequest>
      </soapenv:Body>
   </soapenv:Envelope>
   ```

- ### **getPokemonName**
   - Descripción: Obtiene el nombre del Pokémon.
   - Request: `GetPokemonNameRequest`
   - Response: `GetPokemonNameResponse`

   **Request:**
   ```xml
   <soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:pok="http://bankaya.com/soap/pokemon/v1">
      <soapenv:Header/>
      <soapenv:Body>
         <pok:getPokemonNameRequest>
            <pok:pokemonName>pikachu</pok:pokemonName>
         </pok:getPokemonNameRequest>
      </soapenv:Body>
   </soapenv:Envelope>
   ```

- ### **getPokemonLocationAreaEncounters**
   - Descripción: Obtiene las áreas donde se puede encontrar al Pokémon.
   - Request: `GetPokemonLocationAreaEncountersRequest`
   - Response: `GetPokemonLocationAreaEncountersResponse`

   **Request:**
   ```xml
   <soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:pok="http://bankaya.com/soap/pokemon/v1">
      <soapenv:Header/>
      <soapenv:Body>
         <pok:getPokemonLocationAreaEncountersRequest>
            <pok:pokemonName>pikachu</pok:pokemonName>
         </pok:getPokemonLocationAreaEncountersRequest>
      </soapenv:Body>
   </soapenv:Envelope>
   ```
En caso de que exista un error, la respuesta se muestra de esta forma:

   **Error Response:**

   ```xml
<SOAP-ENV:Envelope xmlns:SOAP-ENV="http://schemas.xmlsoap.org/soap/envelope/">
   <SOAP-ENV:Header/>
   <SOAP-ENV:Body>
      <SOAP-ENV:Fault>
         <faultcode>SOAP-ENV:Server</faultcode>
         <faultstring xml:lang="en">[Fault Reason]</faultstring>
         <detail>
            <ErrorDetail xmlns="http://bankaya.com/soap/pokemon/v1">
               Error occurred while invoking SOAP service: [Fault Reason]
            </ErrorDetail>
         </detail>
      </SOAP-ENV:Fault>
   </SOAP-ENV:Body>
</SOAP-ENV:Envelope>
   ```
