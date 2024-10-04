| Campo            | Información                                                                                              |
|------------------|----------------------------------------------------------------------------------------------------------|
| **Autor**        | Vendedor                                                                                                     |    
| **Nombre**       | Registrar Vehículo                                                                                   |
| **Descripción**  | El vendedor puede registrar un vehículo para ponerlo a la venta dando la info como Marca, Modelo, Año, Kilometraje, Precio, Descripción, y carga una foto del vehículo.     |
| **Datos entrada**| Marca, Modelo, Año, Kilometraje, Precio, Descripción, y una foto            |                                                          
| **Datos salida** | N/A            |
| **Actor**        | Usuario                                                                                                  |
| **Requerimiento base** | RQ-02                                                                                              |
| **Precondiciones** |El usuario debe estar registrado en la app                                                |                                       
| **Postcondiciones** |El vehículo estará registrado en la app                                                                 |
| **Mockup**       | ![image](https://github.com/user-attachments/assets/3babeb0b-7611-4bef-a89d-a0406cb4f16c)                                                                                        |

**Flujo**
---

| Actor            | Sistema|
|------------------|--------|
| 1.El vendedor selecciona la opción "Registrar vehículo".  | 3.El sistema valida los datos y registra el vehículo.    |       
| 2.Introduce la información del vehículo (marca, modelo, año, kilometraje, precio, fotos, etc.). |4.El sistema confirma que el vehículo ha sido publicado para su venta. |

**Excepciones**

| Paso    | Solución|
|------------------|--------|
|1. El usuario intenta registrar un vehículo, pero no proporciona algunos de los datos obligatorios (Marca, Modelo, Año, Kilometraje, Precio, Descripción o foto).                 |1. El vehículo no es registrado hasta que se completen todos los campos requeridos.       |
|   |  |
