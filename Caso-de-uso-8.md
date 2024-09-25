| Campo            | Información                                                                                              |
|------------------|----------------------------------------------------------------------------------------------------------|
| **Autor**        | Juan/Esteban                                                                                             |    
| **Nombre**       | Actualizar Inventario                                                                                         |
| **Descripción**  | Cuando un comprador finaliza la compra de un vehículo, el sistema actualiza automáticamente el inventario de vehículos, eliminando el vehículo comprado de la lista de vehículos disponibles para la venta. |              
| **Datos entrada**| numero de tarjeta y contraseña                                                                           |                                                          
| **Datos salida** | Notificación de compra                                                                                   |
| **Actor**        | Comprador, Sistema                                                                                                |
| **Requerimiento base** | RQ-05                                                                                              |
| **Precondiciones** |El comprador ha seleccionado un vehículo y ha finalizado el proceso de compra.                                            |                                                                            
| **Postcondiciones** | El vehículo comprado ya no aparece disponible en la plataforma para otros compradores.
El inventario de vehículos en venta del vendedor se actualiza automáticamente.                          |
| **Mockup**       | N/A (pa´despues)                                                                                         |

**Flujo**
---

| Actor            | Sistema|
|------------------|--------|
| 1.El comprador selecciona un vehículo que desea comprar y procede con la compra.|2.El sistema valida los datos de la compra y procesa el pago.        |       
| |3.El sistema actualiza el inventario de vehículos disponibles, removiendo el vehículo vendido de la lista de búsqueda visible para otros compradores.| 