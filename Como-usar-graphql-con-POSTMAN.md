**POST**
```sh
  URL/prestador 
```

**body**
``` json
{
  "query": "{ allPrestadores(rut: \"RUT\") {rut nombres apellidoPaterno apellidoMaterno} }"
}
```

**Content-Type** <br>
```sh 
  application/json 
```

**Parámetros Aceptados**
- rut
- nombres
- apellidoPaterno
- apellidoMaterno
- sexo
- fechaNacimiento
- titulos
- especialidades
- habilitadoras
- vigencia
- codigoBusqueda
- regionPrestador
- comunaPrestador
- searchRegionTrabajo
- telefonos
- direccion
- email
- estado
- data