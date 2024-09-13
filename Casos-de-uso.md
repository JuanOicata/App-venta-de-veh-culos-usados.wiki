## Almacenar un destino de viaje

### Identificación

| Campo            | Información                                                                                               |
|------------------|----------------------------------------------------------------------------------------------------------|
| **Autor**        |                                                                                       |
| **Nombre**       | Ver información del álbum                                                                                 |
| **Descripción**  |  |
| **Datos entrada**| N/A                                                                                                       |
| **Datos salida** |              |
| **Actor**        | Usuario                                                                                                   |
| **Requerimiento base** | RQ01                                                                                               |
| **Precondiciones** | Existencia del álbum                                                                                   |
| **Postcondiciones** | N/A                                                                                                   |
| **Mockup**       | N/A                                                                                                       |

---

### Flujo

| Actor   | Sistema                                                                                       |
|---------|------------------------------------------------------------------------------------------------|
| 1. Hace click sobre el nombre del álbum | 2. Se consulta en la persistencia los datos del álbum  |
|         | 3. Se carga en la pantalla la información del álbum y sus canciones                             |

---

### Excepciones

| Paso                                                                                           | Solución                              |
|------------------------------------------------------------------------------------------------|---------------------------------------|
| Al consultar la información se obtiene una abrupta desconexión de la persistencia | Generar un mensaje en un popup |


Poner registro de usuarios y catalogo de vehiculos


