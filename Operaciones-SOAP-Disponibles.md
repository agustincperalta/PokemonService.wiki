
El servicio expone los siguientes métodos SOAP para interactuar con la información de los Pokémon. Cada operación espera una solicitud SOAP con el nombre del Pokémon y devuelve la información correspondiente en una respuesta SOAP.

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
         <pok:GetPokemonAbilitiesRequest>
            <pok:pokemonName>Pikachu</pok:pokemonName>
         </pok:GetPokemonAbilitiesRequest>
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
         <pok:GetPokemonBaseExperienceRequest>
            <pok:pokemonName>Pikachu</pok:pokemonName>
         </pok:GetPokemonBaseExperienceRequest>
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
         <pok:GetPokemonHeldItemsRequest>
            <pok:pokemonName>Pikachu</pok:pokemonName>
         </pok:GetPokemonHeldItemsRequest>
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
         <pok:GetPokemonIdRequest>
            <pok:pokemonName>Pikachu</pok:pokemonName>
         </pok:GetPokemonIdRequest>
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
         <pok:GetPokemonNameRequest>
            <pok:pokemonName>Pikachu</pok:pokemonName>
         </pok:GetPokemonNameRequest>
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
         <pok:GetPokemonLocationAreaEncountersRequest>
            <pok:pokemonName>Pikachu</pok:pokemonName>
         </pok:GetPokemonLocationAreaEncountersRequest>
      </soapenv:Body>
   </soapenv:Envelope>
   ```

### Nota:
Todos los métodos SOAP aceptan como parámetro un String que corresponde al nombre del Pokémon, encapsulado en la solicitud correspondiente (por ejemplo, `GetPokemonAbilitiesRequest`).

### Ejemplo de Solicitud SOAP

```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:poke="http://bankaya.com/soap/pokemon/v1">
   <soapenv:Header/>
   <soapenv:Body>
      <poke:GetPokemonAbilitiesRequest>
         <poke:pokemonName>Pikachu</poke:pokemonName>
      </poke:GetPokemonAbilitiesRequest>
   </soapenv:Body>
</soapenv:Envelope>
```