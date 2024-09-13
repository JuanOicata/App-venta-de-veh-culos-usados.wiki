## Almacenar un destino de viaje

### Identificación

| Campo            | Información                                                                                               |
|------------------|----------------------------------------------------------------------------------------------------------|
| **Autor**        | El usuario puede ingresar los datos solicitados para el registro de usuario tales como: Nombre, Cedula y una contraseña|                                                  |
| **Nombre**       | Registro de usuarios                                                                                |
| **Descripción**  |  |
| **Datos entrada**| N/A                                                                                                       |
| **Datos salida** |              |
| **Actor**        | Usuario                                                                                                   |
| **Requerimiento base** | RQ-04                                                                                               |
| **Precondiciones** |                                                                                    |
| **Postcondiciones** | N/A                                                                                                   |
| **Mockup**       | N/A                                                                                                       |

---

### Flujo

| Actor   | Sistema                                                                                       |
|---------|------------------------------------------------------------------------------------------------|
| 1. Hace click sobre el auto elegido | 2. Se consulta en la persistencia los datos del álbum  |
|         | 3. Se carga en la pantalla la información del álbum y sus canciones                             |

---

### Excepciones

| Paso                                                                                           | Solución                              |
|------------------------------------------------------------------------------------------------|---------------------------------------|
| Al consultar la información se obtiene una abrupta desconexión de la persistencia | Generar un mensaje en un popup |


Poner registro de usuarios y catalogo de vehiculos


