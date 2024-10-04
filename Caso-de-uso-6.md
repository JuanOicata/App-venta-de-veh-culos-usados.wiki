| Campo            | Información                                                                                              |
|------------------|----------------------------------------------------------------------------------------------------------|
| **Autor**        | Juan/Esteban                                                                                             |    
| **Nombre**       | Eliminar Vehiculo                                                                                        |
| **Descripción**  | El vendedor puede eliminar un vehículo previamente registrado de la lista de vehículos a la venta.       |
| **Datos entrada**|             |                                                          
| **Datos salida** | N/A            |
| **Actor**        | Vendedor                                                                                                 |
| **Requerimiento base** | RQ-07                                                                                              |
| **Precondiciones** |El vendedor ha registrado un vehículo y ha iniciado sesión.                                             |                                       
| **Postcondiciones** |El vehículo ya no está disponible en la plataforma.                                                    |
| **Mockup**       | ![image](https://github.com/user-attachments/assets/4504852b-3397-4012-b4a1-2cdd5c9853ad)                                                                                         |

**Flujo**
---

| Actor            | Sistema|
|------------------|--------|
| 1.El vendedor selecciona el vehículo que desea eliminar. |        |       
| 2.Confirma la eliminación del vehículo. |3.El sistema elimina el vehículo de la lista de disponibles. |

**Excepciones**

| Paso    | Solución|
|------------------|--------|
|1.El sistema no encuentra el vehículo que el vendedor intenta eliminar (puede haber sido previamente eliminado o no registrado correctamente).               |1. El vehículo no es eliminado, y la operación no se completa.        |
|2. El sistema detecta que el vehículo que el vendedor intenta eliminar está involucrado en una transacción pendiente (por ejemplo, está en proceso de ser comprado).   |2. El vehículo no es eliminado, y se mantiene en la lista hasta que se finalice o cancele la transacción..  |
